# NotPetya

A wiper disguised as ransomware, pushed through a hijacked update of Ukrainian accounting software in June 2017. It spread with stolen credentials and leaked SMB exploits, and a White House assessment reported by Wired put the damage at over USD 10 billion.

## Affected

Windows networks that ran M.E.Doc tax software or were connected to one that did, including multinationals with Ukrainian offices; machines without MS17-010 were also reachable over SMBv1.

## Story

On 27 June 2017 US-CERT was notified of malware events in multiple countries and sectors. The malware looked like Petya, an older ransomware family: it encrypted files, overwrote the master boot record and showed a ransom note asking for bitcoin. It was soon called NotPetya, because within a day Kaspersky showed that it could not be the ransomware it pretended to be.

The starting point was **M.E.Doc**, tax accounting software that ESET describes as widely used by accounting staff in Ukraine. US-CERT found that the attackers had used a backdoor to compromise M.E.Doc's development environment as far back as 14 April 2017, and ESET concluded they had access to the software's update server and pushed a malicious update that installed automatically, with no user involved. ESET tied the attack to the group it calls TeleBots, which it had linked to the BlackEnergy attackers behind Ukraine's December 2015 power outages.

From Ukrainian networks it travelled further than its authors seem to have expected. ESET found that affected companies outside Ukraine had VPN connections to branches or business partners in Ukraine. Wired's reconstruction follows it into Maersk, Merck, FedEx's TNT Express and hospitals in Pennsylvania.

On 15 February 2018 the White House stated that the Russian military launched the attack, calling it "the most destructive and costly cyber-attack in history"; the same day the UK said its National Cyber Security Centre assessed that the Russian military was almost certainly responsible.

## How it worked

NotPetya combined three ways of moving through a network, as US-CERT lists them; ESET describes the first two and a WMI-based variant of the first.

1. **Stolen credentials plus admin tools.** A lightweight version of the Mimikatz tool takes Windows credentials from memory, and the malware uses them with PsExec or WMIC, standard Windows administration tools, to run itself on other machines. US-CERT calls this the first and, in most cases, most effective method. It works on fully patched machines.
2. **EternalBlue.** The same leaked SMBv1 exploit WannaCry used, with the DoublePulsar backdoor. ESET notes that, unlike WannaCry, NotPetya used it only against addresses in the local network.
3. **EternalRomance.** A second SMBv1 exploit from the same leak. Both are fixed by MS17-010; US-CERT lists CVE-2017-0144 and CVE-2017-0145.

Once on a machine, it encrypted files with a 128-bit AES key and, with administrator rights, modified the master boot record so that a reboot would encrypt the master file table, the index of every file on the disk.

The ransom note was a cover. In earlier Petya versions the installation ID shown to the victim carried what the attackers needed to recover the key. Kaspersky found that in NotPetya the ID is random data from `CryptGenRandom`, so no decryption key could be derived from it, and US-CERT likewise found no relationship between the key and the victim's ID. It behaved as a wiper: paying could not bring the data back.

## Timeline

- 2017-03-14: Microsoft releases MS17-010, which fixes the SMBv1 bugs later used by EternalBlue and EternalRomance.
- 2017-04-14: US-CERT: attackers have a backdoor in M.E.Doc's development environment as far back as this date.
- 2017-05-18: ESET sees the XData ransomware spread in Ukraine right after M.E.Doc runs, a possible rehearsal of the same route.
- 2017-06-27: NotPetya arrives through an M.E.Doc update and spreads worldwide within hours.
- 2017-06-28: Kaspersky shows the installation ID is random, so the malware is a wiper rather than ransomware.
- 2017-06-30: ESET publishes its analysis of the M.E.Doc supply-chain route and the TeleBots group.
- 2017-07-01: US-CERT publishes alert TA17-181A with propagation methods, indicators and mitigations.
- 2018-02-15: The White House states the Russian military launched NotPetya; the UK attributes it to the Russian military the same day.
- 2018-08-22: Wired publishes its reconstruction, including the Maersk recovery and company loss figures.
- 2018-10-11: ESET publishes code evidence linking the TeleBots group to the Industroyer attack on Ukraine's grid.

## Impact

Wired reports a White House assessment, confirmed by former Homeland Security adviser Tom Bossert, of more than USD 10 billion in total damages. Merck told shareholders it lost USD 870 million, FedEx took a USD 400 million hit through TNT Express, and Maersk's chairman estimated USD 250 to 300 million. The UK government said the attack cost organisations across Europe hundreds of millions of pounds.

In Ukraine, Wired counts at least four hospitals in Kyiv, six power companies, two airports, more than 22 banks and practically every federal agency. Maersk, which ran 76 ports, rebuilt 4,000 servers and 45,000 PCs in about 10 days, and its recovery depended on the one domain controller that survived because a power cut had taken it offline in Ghana.

## Fix

MS17-010 closes the EternalBlue and EternalRomance routes, and US-CERT also advised disabling SMBv1 and blocking SMB at the network boundary. But the most effective route used valid credentials, so the controls that matter most are about privilege and reachability:

- apply least privilege and do not hand out administrator rights unless needed;
- use host-based firewalls to block workstation to workstation traffic;
- treat systems with M.E.Doc installed as suspicious and examine them, as US-CERT advised.

Paying was pointless: the ransom email inbox was shut down by its provider, and Kaspersky showed decryption was impossible anyway. Recovery meant rebuilding from backups, and Maersk's near-miss shows that backups must cover identity infrastructure such as domain controllers and be kept where the malware cannot reach them.

## Detection

US-CERT published indicators of compromise and a malware initial findings report, and noted that many WannaCry network rulesets also catch NotPetya's SMB exploitation because the behaviour overlaps.

The credential route is quieter. Watch for remote service creation and remote process execution through PsExec or WMI between workstations that have no business talking to each other, and for one account authenticating to many machines in a short time. Software update channels deserve monitoring too: ESET's telemetry showed the May 2017 XData ransomware being created right after M.E.Doc ran, a warning sign a month before NotPetya.

Network defenders should also check where VPN links to partners and subsidiaries land, since those links carried the infection across borders.

## Lessons

- A trusted auto-update channel is a remote code execution channel. Protect your build and update servers as production systems.
- Patching does not stop credential-based lateral movement. Limit admin rights and block workstation to workstation traffic.
- Partner and branch VPNs extend your network. Filter what crosses them as you would the Internet edge.
- A ransom note does not prove the data is recoverable. Plan recovery as if every disk will be wiped.
- Back up identity infrastructure offline. Maersk's recovery hinged on one domain controller that happened to be offline.

## Sources

- [US-CERT (CISA) TA17-181A: Petya Ransomware](https://www.cisa.gov/news-events/alerts/2017/07/01/petya-ransomware)
- [ESET: TeleBots are back, supply-chain attacks against Ukraine](https://www.welivesecurity.com/2017/06/30/telebots-back-supply-chain-attacks-against-ukraine/)
- [Kaspersky: ExPetr/Petya/NotPetya is a Wiper, Not Ransomware](https://securelist.com/expetrpetyanotpetya-is-a-wiper-not-ransomware/78902/)
- [Wired (Andy Greenberg): The Untold Story of NotPetya](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/)
- [White House: Statement from the Press Secretary on NotPetya (15 February 2018)](https://trumpwhitehouse.archives.gov/briefings-statements/statement-press-secretary-25/)
- [UK Foreign Office: Minister condemns Russia for NotPetya attacks](https://www.gov.uk/government/news/foreign-office-minister-condemns-russia-for-notpetya-attacks)
- [ESET: New TeleBots backdoor, first evidence linking Industroyer to NotPetya](https://www.welivesecurity.com/2018/10/11/new-telebots-backdoor-linking-industroyer-notpetya/)
