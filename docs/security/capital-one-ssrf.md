# Capital One breach (SSRF to cloud metadata)

A misconfigured web application firewall on AWS could be made to fetch internal URLs, including the EC2 metadata service, which handed over credentials for an over-permissioned role. Those credentials copied data on about 106 million people from S3.

## Affected

Capital One's AWS environment: a ModSecurity web application firewall on EC2 whose IAM role could list and read S3 buckets. Data from credit card applications made from 2005 to early 2019, in the US and Canada.

## Story

Capital One, a large US bank, was an early and heavy adopter of public cloud. On 17 July 2019 an external security researcher used the bank's Responsible Disclosure Program to report a configuration vulnerability; according to the FBI complaint, cited in an MIT case study, the tip pointed to Capital One data posted on a GitHub page. On 19 July Capital One determined that someone had obtained customer data, in activity that took place on 22 and 23 March 2019.

The FBI arrested Paige Thompson, a former Amazon employee, in July 2019. At trial, prosecutors showed that Thompson had built a tool to scan AWS accounts for misconfigured ones, and used them to download data from more than 30 entities, Capital One among them, and to mine cryptocurrency on victims' servers. In June 2022 a jury convicted Thompson of wire fraud, five counts of unauthorized access to a protected computer, and damaging a protected computer, and acquitted on access device fraud and aggravated identity theft.

The technique was not new. KrebsOnSecurity reported that the root cause was a misconfigured open-source web application firewall that relayed requests to the AWS metadata service, a class of attack known as server-side request forgery. Its fallout shaped cloud security: in November 2019 AWS released a new version of the metadata service, IMDSv2, designed to block exactly this path.

## How it worked

Every EC2 virtual machine can reach the **Instance Metadata Service (IMDS)** at the link-local address `169.254.169.254`. AWS designed it so that only software on the instance can reach it. Among other things it hands out temporary credentials for the **IAM role** attached to the instance, so applications never need hard-coded keys.

**Server-side request forgery (SSRF)** is when an attacker gets a server to make a request on their behalf, to a destination they choose. Because the request comes from the server, it can reach internal resources that outsiders cannot. KrebsOnSecurity's source said Capital One's **ModSecurity** web application firewall (WAF) was misconfigured so that it could be tricked into relaying requests to the metadata service. IMDSv1 needed no session token, so a single relayed request was enough to get an answer.

The second failure was permissions. The credentials belonged to a role the FBI complaint calls "*****-WAF-Role", and Krebs reported that it was allowed to list all S3 buckets and read every file in them. A firewall needs nothing of the kind. According to the MIT reconstruction of the complaint, the attacker used the credentials to list the buckets and then copy data out of them, connecting through Tor and a VPN service to hide their address.

Amazon's position, given to Krebs, was that the intrusion was caused by a misconfigured WAF, "not the underlying infrastructure". Both things were true: the misconfiguration opened the door, and the metadata design let one relayed request become cloud credentials.

## Timeline

- 2019-03-22: The unauthorized access to Capital One data takes place on 22 and 23 March 2019.
- 2019-07-17: An external security researcher reports the configuration vulnerability through Capital One's Responsible Disclosure Program.
- 2019-07-19: Capital One determines that customer data was obtained, fixes the issue and works with law enforcement.
- 2019-07: The FBI arrests Paige Thompson after Capital One alerts it.
- 2019-08-02: KrebsOnSecurity reports the misconfigured WAF, the metadata service and the over-permissioned role.
- 2019-11-19: AWS releases IMDSv2, with session tokens, X-Forwarded-For rejection and a TTL of 1.
- 2020-08-06: The OCC assesses an USD 80 million civil money penalty for inadequate risk assessment before the cloud migration.
- 2022-06-17: A jury convicts Thompson of wire fraud and computer intrusion charges.

## Impact

Capital One says the incident affected about 100 million people in the US and about 6 million in Canada. Most of the data came from credit card applications: names, addresses, phone numbers, email addresses, dates of birth and self-reported income, plus credit scores, limits, balances and fragments of transaction data. It also included about 140,000 US Social Security numbers, about 80,000 linked bank account numbers and about 1 million Canadian Social Insurance Numbers. No card numbers or login credentials were taken, and the government said it believed the data had been recovered with no evidence of fraud.

The costs were regulatory and legal. The OCC fined Capital One USD 80 million for failing to establish effective risk assessment before moving significant IT operations to the public cloud, and the Justice Department notes the bank settled customer lawsuits for USD 190 million.

## Fix

Capital One says it fixed the issue immediately. The platform fix came from AWS in November 2019: IMDSv2 adds three layers. A session must start with an HTTP PUT, and AWS found that the vast majority of WAF products and open WAF misconfigurations do not permit PUT requests; token requests carrying `X-Forwarded-For`, a header proxies add, are refused; and the token response has an IP time-to-live of 1, so it cannot travel past the instance. AWS recommends requiring v2 only, and credentials now carry an `ec2:RoleDelivery` key so IAM policies can reject credentials obtained through v1.

The other fixes are on the customer side. Give each role only the permissions its job needs: a WAF needs no S3 access at all. Configure proxies and WAFs so they cannot forward requests to arbitrary destinations, and block link-local addresses for server-side fetches.

## Detection

Capital One learned about the breach from an outside tip four months after the data was taken. The signals that could have caught it earlier: credentials issued to an instance role being used from outside AWS or through anonymising networks, a WAF role making S3 `List` and `Get` calls it never makes normally, and large reads from many buckets in a short time.

AWS pointed customers to tools for these signals: Access Advisor to find permissions a role never uses, GuardDuty for unusual data movement and credential use, and Macie to find where sensitive data sits. AWS also added CloudTrail fields for how credentials were delivered and a CloudWatch metric counting IMDSv1 calls, so teams can see where v1 is still used.

## Lessons

- Any component that fetches URLs for users is an SSRF risk. Block internal and link-local destinations by default.
- Least privilege limits the blast radius: the firewall's role could read every bucket, so one relayed request exposed everything.
- Require IMDSv2 on every instance. A token obtained with PUT defeats most relayed or forged GET requests.
- Alert when instance credentials are used from outside your network or for calls the role never normally makes.
- Moving to the cloud moves the risks too. The regulator's finding was about risk assessment, not a single bug.

## Sources

- [Capital One: Information on the Capital One cyber incident](https://www.capitalone.com/digital/facts2019/)
- [KrebsOnSecurity: What We Can Learn from the Capital One Hack](https://krebsonsecurity.com/2019/08/what-we-can-learn-from-the-capital-one-hack/)
- [AWS Security Blog: Add defense in depth against open firewalls, reverse proxies, and SSRF (IMDSv2)](https://aws.amazon.com/blogs/security/defense-in-depth-open-firewalls-reverse-proxies-ssrf-vulnerabilities-ec2-instance-metadata-service/)
- [AWS EC2 User Guide: Modify instance metadata options for existing instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-IMDS-existing-instances.html)
- [Novaes Neto, Madnick et al.: A Case Study of the Capital One Data Breach (MIT)](https://web.mit.edu/smadnick/www/wp/2020-16.pdf)
- [OCC: OCC Assesses USD 80 Million Civil Money Penalty Against Capital One](https://www.occ.gov/news-issuances/news-releases/2020/nr-occ-2020-101.html)
- [US Attorney, Western District of Washington: Former Seattle tech worker convicted of wire fraud and computer intrusions](https://www.justice.gov/usao-wdwa/pr/former-seattle-tech-worker-convicted-wire-fraud-and-computer-intrusions)
