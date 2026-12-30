# Equifax breach (Apache Struts CVE-2017-5638)

Apache Struts 2 turned a bad Content-Type header into an error message and evaluated it as an OGNL expression, running commands on the server. Equifax left one portal unpatched for two months, and attackers took data on about 148 million people.

## Affected

Apache Struts 2.3.5 to 2.3.31 and 2.5 to 2.5.10 using the Jakarta Multipart parser for file uploads (fixed in 2.3.32 and 2.5.10.1). At Equifax: ACIS, an Internet-facing consumer dispute portal.

## Story

Apache Struts is a Java framework for building web applications. On 7 March 2017 the Struts project published bulletin S2-045, rated critical: a malicious `Content-Type` header on a file upload request could lead to remote code execution. It was reported by Nike Zheng and fixed in Struts 2.3.32 and 2.5.10.1. Cisco Talos saw "a high number of exploitation events" the next day, most of them using a public proof of concept.

Equifax, one of the three large US consumer credit reporting agencies, got the US-CERT alert on 8 March. Its threat and vulnerability team emailed it to more than 400 people on 9 March, asking for the patch within 48 hours. But nobody patched the Automated Consumer Interview System (ACIS), a custom-built dispute portal first developed in the 1970s, and two scans in March failed to find the vulnerable Struts there.

On 13 May 2017 attackers came in through ACIS. They stayed 76 days, until Equifax renewed an expired certificate on a traffic monitoring device on 29 July and immediately saw suspicious traffic. Equifax announced the breach on 7 September; the House Oversight Committee's December 2018 report counts 148 million affected consumers and calls the breach "entirely preventable". In February 2020 the US Justice Department charged four members of China's People's Liberation Army (PLA) with the intrusion.

## How it worked

Struts can parse file uploads with the **Jakarta Multipart parser**. When the `Content-Type` header of a request is not a valid multipart type, the parser throws an exception, and Struts turns the exception into an error message for the user. That is where the bug was.

Struts builds messages with `LocalizedTextUtil.findText`, which looks up a translated message by key and accepts a default message to use if the key is missing. The vulnerable code passed the exception's own text, which contained the attacker's `Content-Type` value, as that default. `findText` treats `${...}` inside a message as an expression in **OGNL** (Object-Graph Navigation Language), the expression language Struts uses to reach Java objects. So a header shaped like `Content-Type: ${<ognl-expression>}` was evaluated on the server, and an OGNL expression can call Java classes that start operating system processes. NVD describes "incorrect exception handling and error-message generation during file-upload attempts" that let remote attackers execute arbitrary commands, and assigns CWE-755 (improper handling of exceptional conditions).

No login was needed. The Struts fix stopped passing the exception text as the message itself: it uses a fixed message key and hands the text over only as a message argument.

At Equifax the bug was the door, and the House report lists what made it a disaster: web shells on ACIS, a file holding unencrypted database credentials, access to 48 unrelated databases, about 9,000 queries, and a monitoring device that could not inspect encrypted traffic for 19 months.

## Timeline

- 2017-03-07: Apache Struts publishes S2-045 (CVE-2017-5638) and releases the fix in 2.3.32 and 2.5.10.1.
- 2017-03-08: Cisco Talos reports active exploitation, mostly with a public proof of concept; US-CERT alerts Equifax.
- 2017-03-09: Equifax's vulnerability team emails the alert to over 400 people, asking for patches within 48 hours.
- 2017-03-10: Mandiant later finds the first evidence of the vulnerability being probed on Equifax servers.
- 2017-03-15: Equifax scans 958 external IP addresses for vulnerable Struts and finds nothing; an earlier scan had missed the right directory.
- 2017-05-13: Attackers enter through the unpatched ACIS dispute portal and drop web shells.
- 2017-07-29: Equifax renews a monitoring certificate expired for 19 months and immediately sees suspicious traffic.
- 2017-07-30: Equifax takes ACIS offline, ending the 76-day intrusion.
- 2017-09-07: Equifax announces the breach, initially counting 143 million affected consumers.
- 2017-09-09: The Apache Struts project issues a statement on Equifax and advises patching in hours or days, not months.
- 2018-12: The House Oversight Committee publishes its report: 148 million consumers affected, and the breach was preventable.
- 2020-02-10: DOJ announces charges against four PLA 54th Research Institute members for the intrusion.

## Impact

The House Oversight Committee counts 148 million consumers whose personal information was taken; the Justice Department's indictment speaks of names, birth dates and Social Security numbers for nearly half of all American citizens. According to the House report, the attackers' 9,000 queries found unencrypted personal data 265 times, and they compressed the results and copied them out through web-accessible directories and their web shells.

The response compounded the damage. The House report found Equifax's breach website and call centres were overwhelmed on the day of the announcement. The chief information officer and chief security officer retired on 15 September and the chief executive left on 26 September 2017. The indictment alleges that the four defendants were members of the PLA's 54th Research Institute, a component of the Chinese military, and also charges them with stealing Equifax's data compilations and database designs as trade secrets.

## Fix

Upgrade Struts to 2.3.32 or 2.5.10.1 or later. The S2-045 bulletin also listed workarounds: switch to a different multipart parser, or add a servlet filter that rejects requests whose `Content-Type` does not match `multipart/form-data`; on 2.5.8 to 2.5.10, removing the file upload interceptor from the stack also worked.

The Struts project's own advice after Equifax is the real fix: know which frameworks and versions your products use, follow their security announcements, and be able to ship a fixed release "in terms of hours or a few days, not weeks or months". Assume the presentation layer will be breached, so that it never grants access to all back-end data. For Equifax that meant an accurate inventory of where Struts ran, credentials kept out of plain-text files, and working monitoring of encrypted traffic.

## Detection

Equifax had two chances in March and missed both. The House report says an open-source component scan ran on the root directory instead of the subdirectory where Struts lived, and a McAfee vulnerability scan of 958 external IP addresses also reported nothing. A Snort intrusion detection rule for exploitation attempts was installed on 14 March, but the May intrusion still went unseen.

The breach was finally spotted because a device that inspected encrypted traffic from ACIS had been dead for 19 months with an expired certificate; once renewed, Equifax immediately noticed suspicious traffic. The House report notes Equifax had let more than 300 certificates expire. Detection for this bug class means looking for OGNL expressions such as `${` in request headers, unexpected processes spawned by the Java application server, new files in web directories (web shells), and large outbound transfers.

## Lessons

- Never use outside input as a template. Pass it as a parameter to a fixed message, so no expression language ever sees it.
- A patch you cannot place is a patch you cannot apply. Keep an inventory of which applications embed which library versions.
- Check that your scanners can see the thing they scan for; Equifax's two scans both reported clean.
- Monitoring that silently stops is worse than none. Alert on expired certificates and dead sensors.
- Limit the blast radius: one web app should not hold credentials to 48 unrelated databases.

## Sources

- [Apache Struts Security Bulletin S2-045](https://cwiki.apache.org/confluence/display/WW/S2-045)
- [NVD: CVE-2017-5638](https://nvd.nist.gov/vuln/detail/CVE-2017-5638)
- [Apache Struts commit 3523064: Uses default error key if specified key doesn't exist](https://github.com/apache/struts/commit/352306493971e7d5a756d61780d57a76eb1f519a)
- [Apache Struts Version Notes 2.3.32](https://cwiki.apache.org/confluence/display/WW/Version+Notes+2.3.32)
- [Cisco Talos: Content-Type: Malicious, New Apache Struts2 0-day Under Attack](https://blog.talosintelligence.com/apache-0-day-exploited/)
- [Black Duck: CVE-2017-5638, the Apache Struts vulnerability explained](https://www.blackduck.com/blog/cve-2017-5638-apache-struts-vulnerability-explained.html)
- [US House Committee on Oversight and Government Reform: The Equifax Data Breach (Dec 2018)](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf)
- [Apache Struts PMC: statement on the Equifax security breach](https://blogs.apache.org/foundation/entry/apache-struts-statement-on-equifax)
- [US DOJ: Chinese Military Personnel Charged ... for Hacking into Credit Reporting Agency Equifax](https://www.justice.gov/opa/pr/chinese-military-personnel-charged-computer-fraud-economic-espionage-and-wire-fraud-hacking)
