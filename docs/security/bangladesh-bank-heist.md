# Bangladesh Bank SWIFT heist (2016)

In February 2016 attackers inside Bangladesh Bank sent authenticated SWIFT payment orders asking the New York Fed to move close to USD 1 billion. About USD 81 million reached accounts in the Philippines and most of it was never recovered.

## Affected

Bangladesh Bank, the central bank of Bangladesh: its SWIFT Alliance Access terminals and its US dollar account at the Federal Reserve Bank of New York.

## Story

SWIFT is the closed network banks use to send each other payment instructions. Each member bank connects through its own gateway software, and a message that arrives correctly authenticated from a bank's gateway is treated as that bank's instruction.

At about 20:00 Dhaka time on Thursday 4 February 2016, the BBC reports, Bangladesh Bank's systems began sending instructions to the Federal Reserve Bank of New York (FRBNY) to pay out from its US dollar account there. The FBI affidavit later filed in court says the messages "appeared to be authentic and originating from Bangladesh Bank's own computer system" and directed transfers to accounts in the Philippines and Sri Lanka. The attempted theft approached USD 1 billion.

The next morning, Friday 5 February, staff found that the printer that should have produced records of overnight transfers had printed nothing. Friday was the start of the Bangladeshi weekend; by the time staff got the software working and saw dozens of suspicious transactions it was the weekend in New York, and Monday 8 February was the first day of the Lunar New Year, a holiday across Asia, where the money was headed. The BBC describes this as engineering "a clear five-day run" to move the money.

Most of the payments were stopped. Approximately USD 81 million reached four accounts at a Manila bank branch, opened in May 2015 in fictitious names, and was laundered through bank accounts, a money remitter and casino junkets. A USD 20 million transfer to Sri Lanka was stopped by the recipient bank. In June 2018 an FBI special agent's affidavit charged North Korean programmer Park Jin Hyok and alleged that the same group that attacked Sony Pictures in 2014, called the Lazarus Group by private researchers, carried out the heist.

## How it worked

SWIFT itself was not broken. The attackers became Bangladesh Bank, from the inside, for long enough to send real messages.

**Getting in, a year early.** The affidavit describes job-application spear phishing in early 2015 from a "Rasel Ahlam", with a link to a resume archive. At least three Bangladesh Bank computers tried to download it between 29 January and 24 February 2015. In March 2015 the attackers installed a backdoor that disguised its traffic as TLS, so monitoring tools that ignore encrypted traffic would pass it.

**Reaching the payment system.** On 29 January 2016 the attackers moved laterally to **SWIFTLIVE**, the core of the bank's SWIFT environment, running SWIFT Alliance Access, the bank-managed gateway that sends and receives SWIFT messages and keeps local records of them, including printouts. From there they could create, authenticate and send payment orders.

**Hiding the evidence.** BAE Systems analysed custom malware uploaded from Bangladesh and believed linked to the heist. It ran on the Alliance Access server, watched SWIFT messages and changed the local database and the confirmation records so the fraudulent transfers would not show up: it could delete specific transactions and alter balance amounts. To do that it changed two bytes of a database component so a failed check was treated as success, the origin of BAE's title "Two bytes to USD 951m". It also interfered with the printed confirmations. The point is defensive: the bank's own record of what it had sent could no longer be trusted.

**Timing.** Sending on a Thursday night in Dhaka used the gap between the Bangladeshi weekend, New York's working day and the Lunar New Year holiday to delay the moment anyone could recall the money.

## Timeline

- 2014-10: Online reconnaissance of specific banks in Bangladesh begins, per the FBI affidavit.
- 2015-01: Resume-themed spear phishing hits Bangladesh Bank; downloads are attempted from 29 January to 24 February 2015.
- 2015-03: A backdoor disguising its traffic as TLS is installed inside the bank's network.
- 2015-05: Four accounts are opened in fictitious names at a Manila bank branch.
- 2016-01-29: The attackers move laterally to SWIFTLIVE, the core of the bank's SWIFT environment.
- 2016-02-04: Fraudulent payment orders go to the New York Fed starting around 20:00 Dhaka time.
- 2016-02-05: Staff find the transfer printer has printed nothing; the theft is uncovered over the weekend.
- 2016-04-25: BAE Systems publishes analysis of malware built to tamper with SWIFT Alliance Access records.
- 2018-06-08: A criminal complaint against Park Jin Hyok is filed, covering the heist, Sony Pictures and other attacks.

## Impact

The FBI affidavit puts the loss at approximately USD 81 million, with an attempted theft that approached USD 1 billion, and calls it the largest successful cyber-theft from a financial institution to that date. The majority of the USD 81 million had not been recovered when the complaint was filed. Wired reported that Bangladesh Bank managed to halt USD 850 million in other transactions.

The heist changed how banks think about payment endpoints. Wired reported that SWIFT warned members of a second bank in Asia targeted in a similar way and of a "small number of recent cases of fraud" at customer firms. The affidavit says the same group went on to target financial institutions on several continents in 2015 to 2018, with attempted losses well over USD 1 billion.

## Fix

No vendor bug was exploited, so the fixes are architectural and procedural:

- **Isolate the payment environment.** The SWIFT gateway should not be reachable from ordinary workstations where a phishing email can land, and logins to it should need separate credentials and multi-factor authentication.
- **Reconcile against independent records.** The malware edited the bank's local database and printouts, so checks must use data the sender's systems cannot alter, such as statements and confirmations from the correspondent bank.
- **Out-of-band confirmation** for unusual payments, such as large transfers to new beneficiaries, and timing controls around weekends and holidays.
- **Fast recall procedures** across time zones with correspondent banks.

BAE's conclusion was blunt: all institutions running SWIFT Alliance Access and similar systems should seriously review their security.

## Detection

The bank noticed because a routine control broke: the printer that produced overnight transfer records produced nothing, and the SWIFT terminal software then reported a missing or altered file, as Wired described. That is a detection, slowed by the weekend and by staff assuming a routine glitch.

Earlier signals were available, at the concept level:

- Phishing attachments and downloads from external links in early 2015.
- Traffic that claims to be TLS but does not behave like real TLS.
- Logins to the payment server from workstations that never normally touch it, and failed login attempts on it, which the affidavit says forensics later found.
- Integrity monitoring of the gateway software, since its files and running modules were altered.

On the receiving side, the BBC quotes US Congresswoman Carolyn Maloney: the orders were held up at the Fed because one address included the word "Jupiter", also the name of a sanctioned Iranian ship, and most payments were then stopped after review. Automated screening caught what the sender's controls did not.

## Lessons

- If an attacker controls your sending system, your messages are authentic. Protect payment endpoints as if they were the vault.
- Do not reconcile against records the compromised system produces. Use independent confirmations from the counterparty.
- Attackers time fraud for weekends and holidays across time zones. Build recall and approval procedures that work then.
- A year-long dwell time is an opportunity: detecting the 2015 phishing or backdoor would have stopped the 2016 theft.
- Odd glitches in security-relevant systems, like a silent confirmation printer, deserve investigation, not a reboot.

## Sources

- [United States v. Park Jin Hyok: criminal complaint and FBI affidavit (C.D. Cal., June 2018)](https://www.justice.gov/opa/press-release/file/1092091/download)
- [BAE Systems Threat Research (Sergei Shevchenko): Two bytes to 951m](https://baesystemsai.blogspot.com/2016/04/two-bytes-to-951m.html)
- [Kim Zetter (Wired): That Insane, 81M Bangladesh Bank Heist? Here's What We Know](https://www.wired.com/2016/05/insane-81m-bangladesh-bank-heist-heres-know/)
- [Geoff White and Jean H Lee (BBC): The Lazarus heist: How North Korea almost pulled off a billion-dollar hack](https://www.bbc.com/news/stories-57520169)
