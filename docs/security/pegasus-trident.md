# Pegasus Trident exploit chain

In 2016 a UAE human rights defender got a link that would have silently jailbroken their iPhone with three zero-days and installed spyware Citizen Lab and Lookout identified as NSO Group's Pegasus: the first known iPhone remote jailbreak in a targeted attack.

## Affected

Apple iOS up to 9.3.4 (iPhone 4s and later, iPad 2 and later, iPod touch 5th generation), fixed in iOS 9.3.5; the same WebKit and kernel flaws were patched in Safari and OS X on 1 September 2016.

## Story

Ahmed Mansoor is a human rights defender based in the United Arab Emirates and a recipient of the Martin Ennals Award. On 10 and 11 August 2016, Mansoor received text messages promising "new secrets" about detainees tortured in UAE prisons, each with a link. Having been targeted with commercial spyware before, Mansoor did not click and instead forwarded them to the Citizen Lab at the University of Toronto.

Citizen Lab recognised the domain as part of exploit infrastructure it had already linked to NSO Group, an Israel-based company selling a government-only surveillance product called Pegasus. Researchers opened the link on a factory-reset iPhone 5 running the same iOS 9.3.3 and watched unknown software being remotely implanted. With Lookout, they found a chain of three unknown vulnerabilities, which they named Trident, and reported it to Apple on 15 August. Apple shipped iOS 9.3.5 ten days later.

Citizen Lab wrote that it knew of no previous iPhone remote jailbreak used in the wild in a targeted attack. The report's title points to price: Citizen Lab noted that the exploit broker Zerodium had paid USD 1 million for a similar chain in November 2015. The case put the commercial spyware market, and its use against civil society, into public view.

## How it worked

iOS runs each app, including Safari, in a sandbox, so spyware cannot read other apps' data unless it first breaks out and takes over the kernel. Doing that remotely, from a single web page, takes a chain. Lookout's analysis and its Black Hat Europe talk describe three stages, each using one of the Trident bugs:

1. **Browser (CVE-2016-4657).** The link served a single-use page with obfuscated JavaScript that triggered a memory corruption bug in WebKit, the engine behind Safari. The Lookout researchers describe it as a use-after-free in JavaScriptCore that relies on garbage collector behaviour. It gave code execution inside Safari.
2. **Kernel information leak (CVE-2016-4655).** Kernel address space layout randomisation (KASLR) places the kernel at a random address, so an exploit must first find it. A kernel function returned an unobfuscated kernel address, which let the chain locate the kernel. Apple describes it as a validation issue that could disclose kernel memory.
3. **Kernel memory corruption (CVE-2016-4656).** A memory corruption bug in the 32-bit and 64-bit iOS kernels gave code execution with kernel privileges. Citizen Lab says the chain used it to jailbreak the phone and allow software installation, silently.

The second stage arrived as an encrypted package with keys unique to each download, which Lookout notes made network-based controls ineffective. The third installed Pegasus itself, which per Citizen Lab could use the camera and microphone, record WhatsApp and Viber calls, log chat messages and track location. Lookout says artifacts in the code show the spyware had been in the wild for more than two years, with exploit configuration going back to iOS 7.

## Timeline

- 2015-11: Exploit broker Zerodium acquires an iPhone exploit chain similar to Trident for USD 1 million, per Citizen Lab.
- 2016-08-10: Ahmed Mansoor receives the first suspicious SMS on an iPhone 6 running iOS 9.3.3; a second follows the next day.
- 2016-08-12: Citizen Lab reports the malware to Lookout, and the two analyse it together (Lookout disclosure timeline).
- 2016-08-15: Citizen Lab and Lookout report the vulnerabilities to Apple.
- 2016-08-25: Apple releases iOS 9.3.5 fixing CVE-2016-4655, 4656 and 4657, credited to Citizen Lab and Lookout; both publish their reports.
- 2016-09-01: Apple releases Safari and OS X updates closing the same vulnerabilities for desktop users (Citizen Lab update).
- 2016: Lookout researchers present the chain at Black Hat Europe 2016.

## Impact

The chain worked against the latest iOS at the time, 9.3.4, on every supported iPhone. Had Mansoor clicked, Citizen Lab says the phone would have become "a digital spy in his pocket". Lookout lists data the spyware could take from apps including Gmail, FaceTime, Facebook, WhatsApp, WeChat, Telegram, Calendar and others.

Citizen Lab also linked the same infrastructure to other targets, including the Mexican journalist Rafael Cabrera, and noted this was the third commercial spyware product used against Mansoor, after FinFisher in 2011 and Hacking Team in 2012. Citizen Lab described indicators pointing to a likely government operator but presented them as indicators, not proof, and no government or court document cited here names the operator. The lasting impact was evidence: a captured, working chain showed what government-only spyware could do to a fully updated iPhone.

## Fix

Apple fixed all three bugs in iOS 9.3.5 on 25 August 2016: CVE-2016-4657 and CVE-2016-4656 as memory corruption issues addressed through improved memory handling, and CVE-2016-4655 as a validation issue addressed through improved input sanitisation. Desktop Safari and OS X got matching fixes on 1 September.

The practical advice was the same as for any iOS emergency patch: install updates as soon as they appear, because a chain that needs three zero-days breaks when any one link is fixed. For people at risk, the case also showed the value of not opening unexpected links and of having someone to forward suspicious messages to.

## Detection

The attack was caught by a person, not a product. Mansoor recognised the messages as suspicious because of years of previous targeting, and Citizen Lab recognised the link's domain from infrastructure mapping done during its earlier Stealth Falcon research.

On the device, Lookout notes the infection was silent, with no indication to the user or administrators. Network defences were weak because each stage was encrypted with unique keys and the links were single use. That leaves two practical signals: infrastructure indicators (domains and servers tied to the spyware vendor, as Citizen Lab tracked) and forensic examination of a device by specialists when someone has reason to believe they are a target.

## Lessons

- A remote compromise usually needs a chain: renderer bug, information leak, kernel bug. Every mitigation that forces one more link raises the cost.
- Information leaks are not minor. Defeating KASLR here was a required step, so treat kernel pointer disclosure as a security bug.
- Patch speed matters for all users, not just targets: Apple fixed this in ten days, and that ended this chain for everyone who updated.
- Civil society is a high-value target. Give at-risk users a way to report suspicious messages to people who can analyse them.
- Network inspection cannot see per-download encrypted stages; detection depends on infrastructure intelligence and device forensics.

## Sources

- [Citizen Lab: The Million Dollar Dissident (Marczak and Scott-Railton, 2016)](https://citizenlab.ca/2016/08/million-dollar-dissident-iphone-zero-day-nso-group-uae/)
- [Lookout: Technical Analysis of Pegasus Spyware](https://info.lookout.com/rs/051-ESQ-475/images/lookout-pegasus-technical-analysis.pdf)
- [Apple: About the security content of iOS 9.3.5](https://support.apple.com/en-us/103628)
- [Bazaliy, Hardy and Blaich: Mobile Espionage in the Wild, Pegasus (Black Hat Europe 2016)](https://www.blackhat.com/docs/eu-16/materials/eu-16-Bazaliy-Mobile-Espionage-in-the-Wild-Pegasus-and-Nation-State-Level-Attacks.pdf)
- [NVD: CVE-2016-4657 (WebKit)](https://nvd.nist.gov/vuln/detail/CVE-2016-4657)
- [NVD: CVE-2016-4655 (kernel information leak)](https://nvd.nist.gov/vuln/detail/CVE-2016-4655)
- [NVD: CVE-2016-4656 (kernel memory corruption)](https://nvd.nist.gov/vuln/detail/CVE-2016-4656)
