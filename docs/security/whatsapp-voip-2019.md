# WhatsApp VoIP zero-click: spyware delivered by a missed call (2019)

A buffer overflow in WhatsApp's calling code could be triggered by packets sent while a call was still ringing, so the target did not have to answer. WhatsApp said NSO Group's spyware used it against about 1,400 users, and later won a lawsuit over it.

## Affected

WhatsApp for Android before 2.19.134, WhatsApp Business for Android before 2.19.44, WhatsApp and WhatsApp Business for iOS before 2.19.51, and Windows Phone and Tizen builds before 2.18.348 and 2.18.15 (NVD).

## Story

In early May 2019 WhatsApp found an attack on its voice calling feature and, Wired reports, released a fix on Monday 13 May, as the Financial Times reported the attack. The bug was tracked as CVE-2019-3568: in NVD's words, a buffer overflow in WhatsApp's VoIP (voice over IP) stack that allowed remote code execution "via specially crafted series of RTCP packets sent to a target phone number". WhatsApp told the FT the attack bore "all the hallmarks of a private company known to work with governments to deliver spyware".

What made it notable was how little the victim had to do: nothing. Amnesty International, which reported the flaw was used to spy on a high-risk human rights defender among others, explained that the targeted person "would simply see a missed call on WhatsApp", and that attackers may have called at night and may have erased the calls from the log.

On 29 October 2019 WhatsApp publicly attributed the attack to NSO Group, an Israeli spyware vendor also known as Q Cyber Technologies, and sued it. A WhatsApp spokesperson told Amnesty about 1,400 users had been targeted up to May 2019. Citizen Lab, which helped WhatsApp identify civil-society victims, found more than 100 cases of abusive targeting of human rights defenders and journalists in at least 20 countries. NSO denied involvement in selecting or targeting victims. In May 2025 a jury in WhatsApp's case ordered NSO to pay damages, which Meta called the first victory against illegal spyware in court.

## How it worked

A WhatsApp call starts before anyone answers. The two apps exchange setup traffic so the phone can ring, and media control packets start flowing. **RTCP** (RTP Control Protocol) carries statistics and control messages alongside the audio stream; WhatsApp encrypts it as **SRTCP**. Check Point Research, which compared the patched and unpatched Android apps, found that WhatsApp uses its own SRTCP implementation in native C/C++ code, and confirmed in a debugger that the main RTCP handler runs "even before the WhatsApp voice call is answered".

The patch-diff shows the bug class. The fixed version added a check at the start of that RTCP handler that rejects a length argument above 1,480 bytes, and a second check that the length is still within that limit right before a memory copy, with a new log message calling it a check to avoid a possible overflow. In other words, the unpatched code copied packet data using a length taken from the network without checking it against the buffer size: a **heap-based buffer overflow** (CWE-122), an out-of-bounds write (CWE-787) per NVD.

Wired's sources put the general lesson plainly: "The more complex the data parsing, the more room for error," said Karsten Nohl of Security Research Labs, and call setup has to process untrusted data before the user decides anything. Turning such an overflow into spyware installation took more exploitation work, which this case file does not cover; Amnesty notes the exploit was not always reliable.

## Timeline

- 2019-05: WhatsApp discovers the vulnerability in early May (Wired) and blocks the attack (Amnesty).
- 2019-05-13: WhatsApp releases the patch on Monday 13 May (Wired) as the Financial Times reports the attack; Check Point's patch-diff analysis follows, dated 14 May.
- 2019-05-14: NVD publishes CVE-2019-3568.
- 2019-10-29: WhatsApp publicly attributes the attack to NSO Group, which it sues over the attack; Citizen Lab reports over 100 abuse cases.
- 2022-04-19: CISA adds CVE-2019-3568 to the Known Exploited Vulnerabilities catalog.
- 2025-05-06: A jury in WhatsApp's lawsuit orders NSO to pay damages; Meta publishes deposition transcripts shown in court.

## Impact

WhatsApp had about 1.5 billion users at the time, per Wired and Check Point, and every one on a vulnerable version could be reached by phone number alone. In practice the exploit was used for targeted surveillance: about 1,400 users according to WhatsApp, including, per Citizen Lab, more than 100 human rights defenders and journalists in at least 20 countries.

Citizen Lab describes what NSO's Pegasus spyware does once installed: it collects passwords, contacts, calendar events, messages and calls from messaging apps, and can turn on the camera and microphone and track location. End-to-end encryption does not protect against that, because the spyware reads data on the device itself. Meta said the 2025 trial showed NSO spends "tens of millions of dollars annually" developing installation methods, of which the WhatsApp call path was one.

## Fix

Update WhatsApp: the fixed versions are Android 2.19.134, WhatsApp Business for Android 2.19.44, iOS and WhatsApp Business for iOS 2.19.51, Windows Phone 2.18.348 and Tizen 2.18.15. Check Point's analysis of the Android fix found two new length checks in the SRTCP code, both limiting the packet length to 1,480 bytes, one at the RTCP handler's entry and one right before a memory copy.

WhatsApp also acted on its servers: Amnesty reports it blocked the attack in May, and Wired that it made infrastructure changes so customers could not be targeted with other phone-call bugs.

## Detection

For users, Amnesty suggested looking for missed WhatsApp calls from unknown numbers, especially at night, as possible evidence of failed attempts, and noted a successful infection might crash the app. WhatsApp notified the users it believed were targeted, and Citizen Lab and Amnesty offered help to high-risk people who received those notices.

For fleets, mobile device management that enforces minimum app versions closes the exposure window. Device forensics for spyware such as Pegasus is specialised work; Citizen Lab notes the spyware is designed to evade forensic analysis.

## Lessons

- Code that runs before the user answers, opens or taps is zero-click attack surface. Minimise it and harden it first.
- Check every length taken from a packet against the real buffer size before copying. Do it at the parser's entry and at the copy.
- Custom native implementations of complex protocols deserve fuzzing and memory-safe languages where possible.
- End-to-end encryption protects data in transit, not a compromised endpoint. Spyware reads messages on the device.
- Server-side changes can protect every user before they all update, as WhatsApp did when it blocked the attack in May 2019.

## Sources

- [NVD: CVE-2019-3568](https://nvd.nist.gov/vuln/detail/CVE-2019-3568)
- [Check Point Research: The NSO WhatsApp vulnerability, this is how it happened](https://research.checkpoint.com/2019/the-nso-whatsapp-vulnerability-this-is-how-it-happened/)
- [Wired: How hackers broke WhatsApp with just a phone call](https://www.wired.com/story/whatsapp-hack-phone-call-voip-buffer-overflow/)
- [Citizen Lab: NSO Group / Q Cyber Technologies, over one hundred new abuse cases](https://citizenlab.ca/2019/10/nso-q-cyber-technologies-100-new-abuse-cases/)
- [Amnesty International: NSO Group tools abused WhatsApp to target human rights defenders](https://www.amnesty.org/en/latest/research/2019/10/nso-group-tools-abused-whatsapp-to-target-human-rights-defenders-with-invasive-spyware/)
- [Meta: Winning the fight against spyware merchant NSO (May 2025)](https://about.fb.com/news/2025/05/winning-the-fight-against-spyware-merchant-nso/)
- [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
