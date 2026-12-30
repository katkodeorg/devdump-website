# CryptoLocker ransomware

CryptoLocker, which surfaced in 2013, encrypted Windows users' files with public-key cryptography, kept the private key on the attackers' server and gave victims three days to pay. Operation Tovar disrupted its delivery botnet in 2014.

## Affected

Windows XP, Vista, 7 and 8 PCs, plus any file shares, mapped network drives, USB and external drives, and some synced cloud folders the infected user could write to.

## Story

In November 2013 US-CERT, the predecessor of CISA, issued alert TA13-309A about "a malware campaign that surfaced in 2013" and an increasing number of ransomware infections. CryptoLocker, it said, "restricts access to infected computers and demands the victim provide a payment to the attackers in order to decrypt and recover their files."

It arrived mostly by email: phishing messages with malicious attachments, made to look like legitimate businesses or FedEx and UPS tracking notices. Some victims saw it appear after an earlier infection by one of the botnets used by criminals. Brian Krebs reported that one of the most popular uses of the Gameover ZeuS botnet, a peer-to-peer network of hacked Windows PCs, was seeding infected systems with CryptoLocker.

Earlier extortion malware such as the 1989 AIDS Trojan scrambled data with a method whose key shipped inside the program, so analysts could reverse it. CryptoLocker's key design choice was to keep the decryption key off the victim's machine entirely. Without a backup, the only realistic routes back were paying or waiting for law enforcement.

An international operation, Operation Tovar, moved against Gameover ZeuS at the end of May 2014 and was announced on 2 June. Krebs lists the FBI, Europol and the UK's National Crime Agency, several security companies and two universities as participants, and reports that the Justice Department named Evgeniy Mikhailovich Bogachev as the alleged author of ZeuS in a complaint. US-CERT's alert on Gameover ZeuS states that it "has been associated with the CryptoLocker malware."

## How it worked

CryptoLocker is a **malware delivery problem** joined to a **key management design**. Neither part needed a software vulnerability: the user opened an attachment, or a botnet already on the PC installed it.

**Asymmetric encryption.** US-CERT explains it plainly: "Victim files are encrypted using asymmetric encryption. Asymmetric encryption uses two different keys for encrypting and decrypting messages." Anyone can hold the **public key** and encrypt with it, but only the **private key** can decrypt. After infection the malware "connects to the attackers' command and control (C2) server to deposit the asymmetric private encryption key out of the victim's reach." So even a perfect forensic copy of the infected disk does not contain what is needed to decrypt.

**Reach.** The malware could find and encrypt files on shared network drives, USB drives, external hard drives, network file shares and some cloud storage drives. If one computer on a network was infected, mapped network drives could be encrypted too. The blast radius was whatever the logged-in user could write to.

**Pressure.** Victims were told they had **three days** to pay through a third-party method, MoneyPak or Bitcoin. US-CERT noted that some victims said they paid and never received the key.

The defence that works against this design is not decryption but **recovery**: copies of the data the malware cannot reach.

## Timeline

- 2013: CryptoLocker surfaces; US-CERT later describes a campaign that surfaced in 2013 with rising infections.
- 2013-11-05: US-CERT publishes alert TA13-309A, CryptoLocker Ransomware Infections, updated several times that month.
- 2014-06-02: US-CERT publishes TA14-150A on Gameover ZeuS, noting its association with CryptoLocker, as Operation Tovar is announced.
- 2014-06: The Justice Department publishes a complaint naming Evgeniy Mikhailovich Bogachev as the alleged author of ZeuS, per Krebs on Security.
- 2014-08-15: US-CERT updates its alerts to point to a FireEye and Fox-IT portal claiming to decrypt CryptoLocker victims' files.

## Impact

The sources used here give no reliable count of victims or payments, so this case does not quote one. What they do establish is the shape of the harm: home users and organisations lost access to their own documents, network shares multiplied the damage from a single infected PC, and paying did not guarantee recovery.

CryptoLocker also proved a business model. Strong cryptography, a deadline and hard-to-trace payment turned file encryption into reliable extortion, and later families built on the same idea. Gameover ZeuS, which helped distribute it, had separately been implicated in more than USD 100 million of account-takeover theft, according to the Justice Department as quoted by Krebs.

## Fix

There was no patch, because there was no bug to patch. US-CERT's prevention list leads with the control that matters most: "Conduct routine backups of important files, keeping the backups stored offline." It adds up-to-date antivirus, patched systems, and care with unsolicited links and attachments, and references Microsoft's documentation on Software Restriction Policies, which let administrators control which programs may run.

For infected users it advised getting expert help to remove the malware, disconnecting from the network, and changing account passwords afterwards. Operation Tovar disrupted Gameover ZeuS in mid-2014, and in August 2014 US-CERT pointed to a decryption portal from FireEye and Fox-IT, noting it had not evaluated the claim.

## Detection

CryptoLocker announced itself, so the real question was how to catch it before encryption finished. Useful signals, at the concept level:

- Email filtering for attachments that pretend to be parcel notices or invoices, the lure US-CERT describes.
- Endpoint alerts on new executables launching from user-writable folders, and on a process rewriting many files in a short time.
- File server monitoring for a sudden wave of modified or renamed files from one user account, which can trigger disconnecting that account.
- Network monitoring for new outbound connections to unfamiliar servers from desktop machines.

Infections that followed an earlier botnet infection mean the botnet itself was an earlier, missed detection opportunity.

## Lessons

- When the attacker holds the only decryption key off the victim's machine, no forensic skill will recover the data. Plan recovery, not decryption.
- Backups count only if the malware cannot write to them. A mapped drive or always-synced folder is part of the blast radius.
- Least privilege on file shares limits how much one compromised user account can encrypt.
- Ransomware often rides on an earlier infection. Cleaning up botnet malware promptly removes a delivery channel.
- Paying is not a recovery plan: US-CERT noted victims who paid and received nothing.

## Sources

- [US-CERT Alert TA13-309A: CryptoLocker Ransomware Infections](https://www.cisa.gov/news-events/alerts/2013/11/05/cryptolocker-ransomware-infections)
- [US-CERT Alert TA14-150A: GameOver Zeus P2P Malware](https://www.cisa.gov/news-events/alerts/2014/06/02/gameover-zeus-p2p-malware)
- [Krebs on Security: 'Operation Tovar' Targets 'Gameover' ZeuS Botnet, CryptoLocker Scourge](https://krebsonsecurity.com/2014/06/operation-tovar-targets-gameover-zeus-botnet-cryptolocker-scourge/)
