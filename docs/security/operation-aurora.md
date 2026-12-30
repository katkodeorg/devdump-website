# Operation Aurora: an IE zero-day opens Google and dozens of firms (2010)

In January 2010 Google disclosed that attackers had stolen intellectual property after employees were lured to web pages exploiting an unpatched use-after-free in Internet Explorer 6. Google said at least 20 other firms were targeted; source code was a goal.

## Affected

Internet Explorer 6, 7 and 8 on Windows 2000 SP4 to Windows 7 (NVD); the attacks seen used Internet Explorer 6. Google, Adobe and at least 20 other companies were targeted.

## Story

On 12 January 2010 Google published a blog post titled "A new approach to China". In mid-December, it said, it had detected "a highly sophisticated and targeted attack on our corporate infrastructure originating from China that resulted in the theft of intellectual property from Google". At least twenty other large companies in the Internet, finance, technology, media and chemical sectors had been similarly targeted. A primary goal appeared to be the Gmail accounts of Chinese human rights activists; Google said only two accounts appeared to have been accessed, and only account information and subject lines. Google also announced it would stop censoring results on Google.cn, even if that meant shutting it down.

Minutes later Adobe disclosed it had found an attack on 2 January. Security firm iDefense told Wired at least 33 companies were targeted, including financial institutions and defence contractors, and that the attackers were after source code repositories. McAfee named the campaign Operation Aurora, after a folder name found in the malware.

The entry point was a browser bug. Microsoft published Security Advisory 979352 on 14 January for an unpatched Internet Explorer vulnerability, and on 21 January released bulletin MS10-002, crediting Google and Mandiant, Adobe, McAfee and the French government CSIRT for details of "limited, targeted attacks against customers of Internet Explorer 6". Google's post did not attribute the attack to a government, and neither do the other sources used here.

## How it worked

Microsoft calls CVE-2010-0249 the "HTML Object Memory Corruption Vulnerability". The bulletin's description: Internet Explorer "accesses an object that has not been correctly initialized or has been deleted", and doing so "may corrupt memory in such a way that an attacker could execute arbitrary code in the context of the logged-on user". NVD classifies it as a **use-after-free** (CWE-416): the browser frees an object but keeps a pointer to it, and later uses that pointer. Because freed memory gets reused, the stale pointer may end up acting on data the attacker's page influenced. The trigger is a "specially crafted Web page"; the user only has to view it.

The rest of the intrusion, as McAfee and Mandiant described it to Wired, followed a pattern that would become familiar. Wired, describing Mandiant's report, says Google employees received an email that led to the IE6 exploit; McAfee was still working out whether links arrived by email, instant message or social networks. Visiting the page ran the exploit, which downloaded encrypted malware in stages, including a backdoor that other researchers identified as Trojan.Hydraq. The backdoor opened an encrypted channel disguised as an SSL connection, giving the attackers a "beachhead" from which to look for credentials and move toward the systems they wanted, such as source code repositories. iDefense said some companies were also breached with malicious PDF attachments exploiting an Adobe Reader zero-day.

Microsoft's mitigations explain why the exploited version mattered. Data Execution Prevention (DEP), which blocks code from running in memory marked as data, was on by default in Internet Explorer 8 but off by default in earlier versions, and Protected Mode on Windows Vista and later limits what code in the browser can do.

## Timeline

- 2009-12-15: Attacks appear to begin on about this date, though possibly earlier, according to McAfee.
- 2009-12: In mid-December Google detects the attack on its corporate infrastructure.
- 2010-01-02: Adobe discovers an attack on its corporate network systems.
- 2010-01-04: The command-and-control servers shut down and the attacks stop, per McAfee.
- 2010-01-12: Google publishes "A new approach to China"; Adobe discloses its incident minutes later.
- 2010-01-14: Microsoft publishes Security Advisory 979352 on the unpatched Internet Explorer vulnerability.
- 2010-01-21: Microsoft releases bulletin MS10-002, rated Critical, fixing CVE-2010-0249 and seven other IE vulnerabilities.
- 2010-02: Wired reports on a Mandiant report describing the attack pattern as an Advanced Persistent Threat (APT).
- 2026-05-20: CISA adds CVE-2010-0249 to the Known Exploited Vulnerabilities catalog.

## Impact

Google lost intellectual property, and two Gmail accounts of activists had account details and subject lines accessed. Google said at least twenty other large companies were targeted; iDefense told Wired at least 33 were targeted, and Wired later put the total at about 34, across technology, finance and defence, and Adobe confirmed it was hit. Wired reported, citing iDefense, that source code repositories were the target and that the attackers reached them in many cases.

The wider impact was on how companies talked about intrusions. Google's public disclosure was unusual: Wired noted companies had been "loath to admit they've been breached". Its business response, ending censorship on Google.cn, was more unusual still. Mandiant's Kevin Mandia told Wired the same kind of intrusion had quietly hit "thousands of companies", and Mandiant's report described these long-term espionage intrusions, which start with a targeted lure, as Advanced Persistent Threats (APT).

## Fix

Install MS10-002 (21 January 2010), a cumulative Internet Explorer update that Microsoft says "modifies the way that Internet Explorer handles objects in memory". It also fixed seven other IE vulnerabilities.

Before the patch, Microsoft's advisory and bulletin gave workarounds: set the Internet and Local intranet zones to High, which "protects against this vulnerability by disabling scripting", or make them prompt before running Active Scripting and ActiveX; and enable DEP for Internet Explorer 6 and 7, where it was off by default. Upgrading mattered as much as patching: Internet Explorer 8 had DEP on by default, and Protected Mode on Vista and later limits what browser code can change. Microsoft noted ASLR on Vista and later made a reported DEP bypass less reliable than on Windows XP.

## Detection

The Aurora intrusions were found from the inside: Google discovered malware on its systems and, iDefense told Wired, traced it to a server collecting data stolen from many companies. That is why Google could warn others.

The network signals described by McAfee and Mandiant are still the ones to hunt for: workstations opening long-lived encrypted connections to unusual hosts, traffic on the SSL port that does not actually speak TLS, and data staged on an internal server, compressed and sent out in small bursts. McAfee also noted the attack was timed for the holiday period, when security teams are thinly staffed.

Antivirus initially missed the malware; McAfee said the samples it examined were not previously known to any vendor. Indicator sharing between the victims, Microsoft and security vendors, as credited in MS10-002, is what turned one company's investigation into protection for others.

## Lessons

- A use-after-free in a browser turns viewing a page into running code. Memory safety in browsers protects whole companies.
- Old browsers on corporate desktops are attack surface: IE6 lacked default DEP and the sandboxing of newer versions.
- Spear-phishing is the usual first step of espionage. Assume one employee will click, and limit what one workstation can reach.
- Source code repositories are crown jewels. Protect them with strong authentication and monitoring, not only the network perimeter.
- Disclosing an intrusion and sharing indicators helps every other victim find the same attacker.

## Sources

- [Google: A new approach to China (12 January 2010)](https://googleblog.blogspot.com/2010/01/new-approach-to-china.html)
- [Microsoft Security Bulletin MS10-002 (Critical)](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-002)
- [Microsoft Security Advisory 979352](https://learn.microsoft.com/en-us/security-updates/securityadvisories/2010/979352)
- [NVD: CVE-2010-0249](https://nvd.nist.gov/vuln/detail/CVE-2010-0249)
- [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [Wired: Google hack attack was ultra sophisticated, new details show](https://www.wired.com/2010/01/operation-aurora/)
- [Wired: Google hackers targeted source code of more than 30 companies](https://www.wired.com/2010/01/google-hack-attack/)
- [Wired: Report details hacks targeting Google, others](https://www.wired.com/2010/02/apt-hacks/)
