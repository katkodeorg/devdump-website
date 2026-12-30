# Juniper ScreenOS backdoors (Dual EC and SSH password)

Juniper found unauthorized code in its NetScreen firewall OS: a hidden admin password for SSH and Telnet, and a swapped Dual EC random-number constant that let whoever chose it passively decrypt VPN traffic.

## Affected

ScreenOS 6.2.0r15 to 6.2.0r18 and 6.3.0r12 to 6.3.0r20 (VPN decryption); 6.3.0r17 to 6.3.0r20 (admin password), on NetScreen firewalls and VPN gateways.

## Story

ScreenOS is the operating system of Juniper's NetScreen firewalls, a product line Juniper acquired with NetScreen Technologies, used by companies and government agencies to filter traffic and terminate VPNs. On Thursday 17 December 2015 Juniper announced that an internal code review had found "unauthorized code in ScreenOS that could allow a knowledgeable attacker to gain administrative access to NetScreen devices and to decrypt VPN connections", and shipped patched builds.

Juniper described two independent issues. CVE-2015-7755 was an authentication backdoor in the SSH and Telnet login code. CVE-2015-7756 "may allow a knowledgeable attacker who can monitor VPN traffic to decrypt that traffic", and Juniper gave no further detail.

Outside researchers filled the gap by comparing the vulnerable and fixed firmware. Fox-IT reported finding the hidden password within six hours, and HD Moore of Rapid7 published an analysis on 20 December showing where it sat in the login path. Ralf-Philipp Weinmann, Stephen Checkoway, Matthew Green, Adam Langley and others worked through the second issue in public and found that the patch changed a single elliptic-curve constant used by the Dual EC random number generator. A 2016 paper by Checkoway and colleagues later reconstructed the full history across firmware versions.

The case is a standard reference in the debate over deliberate encryption backdoors: a weakness that only its designer is supposed to be able to use was, it appears, re-keyed by someone else. No government or court document has publicly attributed the unauthorized code, so who did it remains unknown.

## How it worked

**The password backdoor (CVE-2015-7755).** Rapid7's diff of the fixed and unfixed firmware found an extra `strcmp` in the SSH and Telnet administrator authentication function that compared the typed password with a hardcoded string. The string was chosen to look like one of the many debug format strings in the binary. With it, any username logged in with the highest privileges. Rapid7 found it only in the 6.3.0 releases from late 2013 onward, and Juniper confirmed it affected 6.3.0r17 to 6.3.0r20.

**The VPN backdoor (CVE-2015-7756).** Every key a VPN negotiates is only as secret as the random numbers behind it. ScreenOS used `Dual_EC_DRBG`, a NIST generator built on elliptic-curve points P and Q. Whoever knows the secret relationship between P and Q can, from about 30 bytes of raw output, predict all future output. ScreenOS did not use NIST's Q; Juniper had said in 2013 that it used its own Q and that Dual EC output only seeded a second ANSI X9.17 (3DES-based) generator, which should hide the raw output.

The researchers found three problems:

1. The unauthorized change replaced Juniper's Q with a different value, presumably one the intruder generated and so held the secret for (Green: the point changed in 2012).
2. A reseeding bug found by Willem Pinckaers meant the X9.17 stage did not actually mask the Dual EC output; the CCS 2016 paper says Juniper's countermeasures "are never executed".
3. A cluster of other changes, introduced in the same 2008 release that added Dual EC, made the IKE (VPN key exchange) handshake passively exploitable by whoever chose Q, according to the paper.

The paper demonstrated the attack by installing its own Q and passively decrypting a single IKE handshake and its VPN traffic, without observing any other traffic.

## Timeline

- 2008: A ScreenOS release introduces Dual EC together with related changes that later make passive exploitation possible (CCS 2016 paper).
- 2012: Unauthorized code changes the Dual EC point Q; affected 6.3.0r12 and 6.2.0r15 builds date from August and September 2012 (Wired, from release notes).
- 2013: After the Snowden disclosures Juniper states that ScreenOS uses Dual EC with its own points and an X9.17 post-processing stage.
- 2013: The SSH and Telnet password backdoor appears in a late-2013 6.3.0 release; Juniper later confirms 6.3.0r17 to 6.3.0r20 are affected (Rapid7).
- 2015-12-17: Juniper announces unauthorized code found in an internal code review and publishes bulletin JSA10713 and patched builds.
- 2015-12-18: Public firmware diffing locates the changed Dual EC constant; Fox-IT reports finding the backdoor password within six hours.
- 2015-12-20: Rapid7 publishes its analysis of the authentication backdoor, which makes the password public.
- 2015-12-21: CERT/CC publishes VU#640184 covering both CVEs; SANS ISC raises its Infocon to yellow.
- 2016-04-14: Checkoway et al. post A Systematic Analysis of the Juniper Dual EC Incident to the IACR ePrint archive; it later appears at ACM CCS 2016.

## Impact

The admin backdoor gave anyone who knew the password full control of an affected firewall over SSH or Telnet. Once the password was public, every unpatched device with an exposed management port was open to anyone. Rapid7 counted about 26,000 Internet-facing NetScreen devices with SSH open via Shodan.

The VPN backdoor was quieter and worse for confidentiality: a party holding the secret for the swapped Q could decrypt recorded VPN sessions passively, leaving nothing on the device. Juniper said it was not aware of exploitation and that "there is no way to detect that this vulnerability was exploited". Fox-IT's Ronald Prins warned that other agencies that had stored Juniper VPN traffic might also benefit, depending on how the backdoor worked.

The incident also became evidence in the encryption policy debate: Green and others argued it showed how an existing backdoor mechanism can be taken over by a different party.

## Fix

Juniper released patched 6.2.0 and 6.3.0 builds plus rebuilt older releases with a `b` suffix (for example 6.3.0r19b) that removed the unauthorized code; NVD lists 6.3.0r21 and the `b` builds as fixed. Public analysis of the fixed firmware showed the patch set Q back to the original Juniper/NetScreen value rather than removing Dual EC.

There was no workaround for the VPN issue. For the password issue, SANS and CERT/CC advised limiting SSH and Telnet management access to trusted administrative hosts, and disabling Telnet entirely, which is good practice regardless.

Because past VPN traffic may have been decryptable, organisations had to treat traffic and credentials that crossed affected tunnels as potentially exposed.

## Detection

Juniper published what a successful backdoor login looks like in the device logs: a `system` admin logon via SSH followed by a password authentication success for an arbitrary username. Wired notes Juniper warned a skilled attacker would likely delete these entries, so logs shipped off the device were the useful ones.

On the network, Fox-IT released IDS signatures that matched the backdoor password in Telnet sessions and flagged any NetScreen SSH service reachable from the Internet (the SSH password is encrypted, so only exposure could be flagged). Exposure was measured by banner searches.

The VPN issue left no trace at all. The only defence was knowing which firmware each device ran and patching.

## Lessons

- A random number generator is a key generator. If an attacker can predict it, every protocol built on it fails silently.
- Never ship a primitive whose security depends on a secret constant chosen by someone else; prefer generators with verifiable parameters.
- Defence-in-depth claims (a second generator hides the first) must be tested in the shipped code, not argued in a statement.
- Protect the build and source pipeline: unauthorized code reached signed releases and stayed for years.
- Keep management interfaces off the Internet and ship device logs off the box, so a backdoor login is at least visible.
- A backdoor intended for one party can be re-keyed and used by another.

## Sources

- [Juniper JSA10713: Out of Cycle Security Bulletin, ScreenOS (CVE-2015-7755, CVE-2015-7756)](https://kb.juniper.net/JSA10713)
- [CERT/CC VU#640184: Juniper ScreenOS contains multiple vulnerabilities](https://kb.cert.org/vuls/id/640184)
- [NVD: CVE-2015-7755](https://nvd.nist.gov/vuln/detail/CVE-2015-7755)
- [NVD: CVE-2015-7756](https://nvd.nist.gov/vuln/detail/CVE-2015-7756)
- [Rapid7 (HD Moore): CVE-2015-7755, Juniper ScreenOS authentication backdoor](https://www.rapid7.com/blog/post/2015/12/20/cve-2015-7755-juniper-screenos-authentication-backdoor/)
- [Matthew Green: On the Juniper backdoor](https://blog.cryptographyengineering.com/2015/12/22/on-juniper-backdoor/)
- [Adam Langley: Juniper, recording some Twitter conversations](https://www.imperialviolet.org/2015/12/19/juniper.html)
- [Checkoway et al.: A Systematic Analysis of the Juniper Dual EC Incident (CCS 2016)](https://eprint.iacr.org/2016/376)
- [SANS ISC: Infocon Yellow, Juniper backdoor](https://isc.sans.edu/diary/20521)
- [Wired (Kim Zetter): Secret code found in Juniper's firewalls shows risk of government backdoors](https://www.wired.com/2015/12/juniper-networks-hidden-backdoors-show-the-risk-of-government-backdoors/)
