# Heartland Payment Systems breach

A crew got into a card payment processor's corporate network through SQL injection, worked its way into the processing network and planted sniffers that copied card data in transit. Prosecutors tied it to data on more than 130 million cards.

## Affected

Heartland Payment Systems, a US card processor, and other targets in the same scheme (7-Eleven, Hannaford and others). Card numbers and expiration dates passing unencrypted through Heartland's processing systems.

## Story

Heartland Payment Systems processes card payments for merchants. In January 2009, after card companies told it that it might have been breached, Heartland announced that intruders had been inside its processing system in 2008.

In August 2009 a federal grand jury in New Jersey indicted Albert Gonzalez of Miami, known online as "segvec" and "soupnazi", with two unnamed co-conspirators. The Justice Department said it was the largest alleged credit and debit card breach ever charged in the United States, covering data on more than 130 million cards. According to the indictment, from October 2006 the group researched the payment systems of target companies, broke in with SQL injection, and sent stolen data to servers in California, Illinois, Latvia, the Netherlands and Ukraine.

Gonzalez was already charged over the TJX breaches and, Wired reported, had been a paid Secret Service informant during much of the time the crimes were committed. In March 2010 Gonzalez was sentenced to 20 years and a day, running alongside a 20-year sentence for the TJX cases; Gonzalez's attorney argued the Heartland intrusions themselves had been carried out by two East European hackers known as "Grigg" and "Annex". In 2018 the Justice Department said two Russian nationals, Vladimir Drinkman and Alexandr Kalinin, were the "Hacker 1" and "Hacker 2" of the 2009 indictment; Drinkman was sentenced to 144 months in prison.

## How it worked

**SQL injection** happens when an application builds a database query by pasting user input into the query text. Input that contains SQL syntax then changes what the query does. The Justice Department described the crew's method this way: they "identified vulnerabilities in SQL databases and used those vulnerabilities to infiltrate a computer network". No public document names the vulnerable application at Heartland, so this case is about what happened after the first bug.

The path, as the court filings and Heartland's chief executive described it:

1. **Entry.** SQL injection gave the crew a foothold on Heartland's corporate network on 26 December 2007. The corporate network was separate from the card processing network.
2. **Persistence.** They installed malware that left a back door, tested it against about 20 antivirus products so it would not be flagged, and made it erase evidence.
3. **Movement.** By May 2008 they had reached the processing network. How they crossed has not been made public.
4. **Collection.** They installed **sniffers**, programs that record network traffic, which captured card data as transactions were being authorised. The data travelled unencrypted inside the network.
5. **Exfiltration and sale.** Data went to servers abroad, and co-conspirator Dmitriy Smilianets sold it, around USD 10 for each American card, to resellers; the end users encoded it onto blank cards.

The lesson is that the injection bug was only the door. The damage came from a flat path to the processing network and from card data that was readable in transit.

## Timeline

- 2006-10: According to the indictment, the crew begins researching the card systems of its targets.
- 2007-08: SQL injection attack on the 7-Eleven network.
- 2007-11: Hannaford Brothers is breached the same way; 4.2 million card numbers are stolen.
- 2007-12-26: The crew breaks into Heartland's corporate network.
- 2008-04-30: An auditor deems Heartland compliant with the Payment Card Industry Data Security Standard (PCI DSS).
- 2008-05: By this point the intruders have reached the card processing network and begin capturing card data.
- 2009-01-20: Heartland announces a breach within its processing system in 2008, after card companies warned it.
- 2009-05: Visa returns Heartland to its list of PCI DSS validated providers; Heartland launches its E3 end-to-end encryption.
- 2009-08-17: Albert Gonzalez and two unnamed co-conspirators are indicted in New Jersey over Heartland, Hannaford, 7-Eleven and others.
- 2010-03-26: Gonzalez is sentenced to 20 years and a day, concurrent with the TJX sentence.
- 2012-06-28: Vladimir Drinkman and Dmitriy Smilianets are arrested in the Netherlands.
- 2018-02-14: Drinkman is sentenced to 144 months and Smilianets to time served; DOJ names Drinkman and Kalinin as Hackers 1 and 2.

## Impact

Prosecutors said the Heartland and Hannaford breaches together involved data on 130 million cards, with Heartland the "vast majority". Heartland itself never said how many cards were taken; Wired noted it processed about 100 million transactions a month for about 250,000 businesses. The data was enough to make counterfeit cards: card numbers and expiration dates, and in about 20% of cases the cardholder's name.

Wired reported that by May 2009 the breach had cost Heartland USD 12.6 million, including fines from Visa and MasterCard, and the company later claimed losses of USD 130 million. In January 2010 Heartland agreed to pay up to USD 60 million into a settlement programme for Visa card issuers. The 2018 sentencing covered a wider scheme that the Justice Department said compromised 160 million card numbers across victims including NASDAQ, 7-Eleven, JCP, Hannaford, Heartland and JetBlue.

## Fix

Heartland removed the intruders, revalidated its PCI DSS compliance (Visa restored it to its list of validated providers on 1 May 2009) and in May 2009 launched E3, an end-to-end encryption product that protects card data from the moment of swipe through its network. Other processors announced similar plans soon after.

For engineers the fixes map onto each stage. Use parameterised queries or prepared statements so input can never change a query's structure, and run database accounts with the least privilege they need. Segment the payment network from the corporate network and watch the paths between them. Encrypt card data in transit inside the network, not only at the edge, so a sniffer captures nothing useful.

## Detection

Heartland did not detect the theft itself; it learned of it in January 2009 from the card companies. Wired reported that Heartland had caught the initial corporate network intrusion but did not realise the attackers stayed for months, and that an April 2008 PCI audit found the company compliant just before card data started leaving.

The crew built its malware to defeat antivirus and to wipe traces, so signatures were never going to be enough. Signals that do work against this pattern: database errors and unusual queries in web logs (the injection), new services or binaries on servers that handle card traffic, network interfaces put into capture mode, and steady outbound transfers to unfamiliar hosts abroad.

## Lessons

- SQL injection is a design bug: build queries with parameters, never by pasting input into SQL text.
- The first bug is only the door. Segmentation decides whether a web foothold becomes access to the crown jewels.
- Encrypt sensitive data inside your own network too. A sniffer on a trusted segment sees whatever travels in clear.
- A compliance audit is a snapshot, not detection. Heartland passed one weeks before the theft began.
- If outsiders tell you about your breach, your monitoring missed months of activity. Measure your own time to detect.

## Sources

- [US DOJ: Alleged International Hacker Indicted for Massive Attack on US Retail and Banking Networks (2009)](https://www.justice.gov/archives/opa/pr/alleged-international-hacker-indicted-massive-attack-us-retail-and-banking-networks)
- [US Attorney, District of New Jersey: Two Russian Nationals Sentenced to Prison for Massive Data Breach Conspiracy (2018)](https://www.justice.gov/usao-nj/pr/two-russian-nationals-sentenced-prison-massive-data-breach-conspiracy)
- [Wired (Kim Zetter): TJX Hacker Charged With Heartland, Hannaford Breaches](https://www.wired.com/2009/08/tjx-hacker-charged-with-heartland/)
- [Wired (Kim Zetter): Hacker Sentenced to 20 Years for Breach of Credit Card Processor](https://www.wired.com/2010/03/heartland-sentencing/)
- [Wikipedia: Heartland Payment Systems](https://en.wikipedia.org/wiki/Heartland_Payment_Systems)
