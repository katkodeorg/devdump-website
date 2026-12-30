# BlueKeep: a wormable Remote Desktop bug (2019)

A pre-authentication use-after-free in Windows Remote Desktop Services was serious enough that Microsoft patched Windows XP again and warned of another WannaCry. The worm never came, but mass exploitation did, six months later.

## Affected

Remote Desktop Services on Windows 7, Server 2008 and Server 2008 R2 (supported in 2019), plus Windows XP, Vista, Server 2003 and, per CISA, Windows 2000. Windows 8 and 10 were not affected.

## Story

On 14 May 2019 Microsoft released a fix for CVE-2019-0708, a remote code execution flaw in **Remote Desktop Services**, the Windows component that lets people log in to a machine's desktop over the network using the Remote Desktop Protocol (RDP). Microsoft's Simon Pope wrote that the bug was pre-authentication and required no user interaction, which made it "wormable": malware exploiting it could spread from computer to computer the way WannaCry had in 2017. Microsoft had seen no exploitation, and its Security Update Guide rated exploitation more likely.

Microsoft took the unusual step of publishing fixes for Windows XP and Server 2003, long out of support, in KB4500705. In June CISA's alert AA19-168A added that Windows 2000 was vulnerable too and listed Vista among the old systems Microsoft had patched.

The exposure was large. On 28 May Errata Security reported a scan of the Internet that found 923,671 machines that responded as vulnerable, and many more that could not be tested because they required Network Level Authentication.

The feared worm did not appear. What came instead, in early November 2019, was opportunistic mass exploitation: Kevin Beaumont's RDP honeypots began crashing, and Kryptos Logic's analysis of a crash dump showed exploitation attempts installing a cryptocurrency miner. Kryptos Logic saw no spike in indiscriminate scanning of the kind EternalBlue had produced.

## How it worked

RDP carries more than screen updates. During connection setup the client lists the **virtual channels** it wants, small named data pipes for features such as the clipboard (`cliprdr`), sound (`rdpsnd`) or drive redirection (`rdpdr`). The server driver `termdd.sys` creates a channel structure for each one and keeps a pointer to it in a table.

The Zero Day Initiative's root-cause analysis, by Trend Micro researchers, explains the bug. Windows also creates internal channels, including `MS_T120`, which RDP itself uses; clients are not expected to ask for it. But nothing stopped a client from listing a channel with that name. When it did, the lookup found the existing internal structure and **bound the same pointer into a second slot** of the table.

Now one object had two references. When data sent on that channel made the driver close it, the free routine released the structure and cleared one slot, but not the internal one. Later, when the connection ended, the driver wrote to the structure through the stale pointer. That is a **use-after-free** (CWE-416): code uses memory after it has been given back, and if an attacker can arrange for something else to occupy that memory, they can influence what the kernel does next. Because `termdd.sys` is a kernel driver, the result is code execution with full privileges.

All of this happens while the connection is being set up, **before any login**. Network Level Authentication (NLA) changes that order: the client must authenticate first, so an anonymous attacker or a worm never reaches the vulnerable code. That is why Microsoft and CISA called NLA a partial mitigation.

## Timeline

- 2019-05-14: Microsoft fixes CVE-2019-0708, warns it is wormable and ships updates for out-of-support Windows XP and Server 2003 (KB4500705).
- 2019-05-16: NVD publishes CVE-2019-0708 and assigns CWE-416, use after free.
- 2019-05-28: The Zero Day Initiative publishes a root-cause analysis: an MS_T120 channel bound twice in termdd.sys.
- 2019-05-28: Errata Security reports 923,671 vulnerable machines reachable on the public Internet.
- 2019-06-17: CISA alert AA19-168A confirms Windows 2000 is vulnerable and urges patching, NLA and blocking TCP 3389.
- 2019-11-02: Kevin Beaumont reports that their RDP honeypots are crashing; the next day Kryptos Logic confirms in-the-wild exploitation that installed a cryptocurrency miner.
- 2021-11-03: CISA adds CVE-2019-0708 to its Known Exploited Vulnerabilities catalog.

## Impact

BlueKeep is a case where the impact was mostly risk that did not turn into a catastrophe. Errata Security's May 2019 scan found 923,671 Internet-facing machines that answered as vulnerable, and a further 1,235,448 that could not be tested because they required NLA.

The worm Microsoft warned about never appeared. The first mass exploitation, reported by Kryptos Logic in November 2019, looked like a low-level actor using out-of-the-box penetration testing tools to install a cryptocurrency miner on vulnerable hosts it found; it was noticed because honeypots exposing only port 3389 started crashing. Kryptos Logic noted that mass exploitation for gain is difficult and risky, which may be why weaponisation took so long.

The Zero Day Initiative read Microsoft's decision to patch the long-unsupported Windows XP and Server 2003 as an indication of how severe Microsoft believed the bug to be.

## Fix

**Install the May 2019 update.** Microsoft's guide says it fixes the bug "by correcting how Remote Desktop Services handles connection requests". Windows 7, Server 2008 and Server 2008 R2 received it as normal security updates; Microsoft's customer guidance page (KB4500705) carries the updates for XP, Server 2003 and Vista.

Microsoft's documented workarounds, which reduce risk but do not remove the bug:

- **Enable Network Level Authentication** on Windows 7, Server 2008 and Server 2008 R2. An attacker must then authenticate first, which stops anonymous and wormable attacks, though someone with valid credentials can still reach the bug.
- **Block TCP 3389** at the enterprise perimeter firewall. CISA notes this blocks legitimate remote access and does not stop attacks from inside the network.

CISA adds two broader steps: disable services you do not use, and upgrade end-of-life operating systems rather than relying on emergency patches.

## Detection

Start with exposure: which machines run Remote Desktop, which are reachable from the Internet on TCP 3389, which lack the May 2019 update, and which do not require NLA.

On the network, the Zero Day Initiative's guidance is specific: during connection setup, a client asking for a virtual channel named `MS_T120` is malicious, because legitimate clients never request that internal channel. With TLS-protected RDP, a detection device has to decrypt the traffic first to see the request.

On the host, crashes matter. The first in-the-wild exploitation was spotted because honeypots that only exposed port 3389 started showing blue screens, and the crash dumps revealed the exploit. Unexplained kernel crashes on RDP servers deserve investigation, not just a reboot.

## Lessons

- Pre-authentication code in a kernel driver on a common port is the shape of a wormable bug. Treat it as an emergency.
- Authenticate before parsing complex input. NLA moved the login in front of the vulnerable code.
- Do not expose RDP directly to the Internet. CISA's advice was to block TCP 3389 at the enterprise perimeter.
- Internal objects that clients should never name still need a check. Reserved names must be rejected, not looked up.
- When one object has two owners, freeing it through one must clear the other, or use reference counting.
- Worms are not the only risk: opportunistic exploitation arrived months later against the stragglers.

## Sources

- [Microsoft Security Update Guide: CVE-2019-0708](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2019-0708)
- [MSRC (Simon Pope): Prevent a worm by updating Remote Desktop Services](https://www.microsoft.com/en-us/msrc/blog/2019/05/prevent-a-worm-by-updating-remote-desktop-services-cve-2019-0708)
- [NVD: CVE-2019-0708](https://nvd.nist.gov/vuln/detail/CVE-2019-0708)
- [CISA AA19-168A: Microsoft Operating Systems BlueKeep Vulnerability](https://www.cisa.gov/news-events/cybersecurity-advisories/aa19-168a)
- [Zero Day Initiative: CVE-2019-0708, a comprehensive analysis](https://www.zerodayinitiative.com/blog/2019/5/27/cve-2019-0708-a-comprehensive-analysis-of-a-remote-desktop-services-vulnerability)
- [Errata Security: Almost one million vulnerable to BlueKeep](https://blog.erratasec.com/2019/05/almost-one-million-vulnerable-to.html)
- [Kryptos Logic: BlueKeep exploitation spotted in the wild](https://www.kryptoslogic.com/blog/2019/11/bluekeep-cve-2019-0708-exploitation-spotted-in-the-wild/)
- [Microsoft Support: Customer guidance for CVE-2019-0708 (KB4500705)](https://support.microsoft.com/en-us/servicing/os/windows/2019/05/customer-guidance-for-cve-2019-0708-remote-desktop-services-remote-code-execution-vulnerability-may)
