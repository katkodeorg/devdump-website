# Cloud detection and incident response

Investigate and contain cloud incidents: CloudTrail, Azure and Google audit logs, data-plane gaps, managed detectors, cloud forensics, identity and SaaS cases (Capital One, SCARLETEEL, Uber, Snowflake).

Security · Advanced · 14 lessons · about 175 minutes · https://devdump.katkode.com/courses/cloud-detection-response

Why it matters: Cloud IR named in cloud and DFIR ads; GCFR/GCLD; SC-200; the existing IR course is host-centric.

Prerequisites: [Cloud security and IAM](https://devdump.katkode.com/courses/cloud-security-iam.md), [Incident response and digital forensics](https://devdump.katkode.com/courses/incident-response-forensics.md)

## What you will learn

- Trace a role session in CloudTrail back to the key, user or workload that started the chain
- Explain which control-plane and data-plane logs AWS, Azure and Google Cloud keep by default, and for how long
- Read GuardDuty findings and write rules for key abuse, persistence and log tampering mapped to ATT&CK
- Preserve evidence from instances, pods and functions in the right order before isolating them
- Contain a stolen Entra or Microsoft 365 session and remove consent grants, MFA methods and mailbox rules
- Hunt a SaaS data platform's own audit views, as Snowflake customers had to in 2024
- Plan containment that stops the attacker without an unplanned production outage

## Lesson 1: Where the evidence lives when there is no server to seize

Saturday, 03:10. An alert says the temporary credentials of a web server's role were just used from an address outside your company. In a data centre you would walk to the rack, pull the server and image its disk. Here there is no rack you may enter, the server was replaced by autoscaling an hour ago, and the attacker never touched its disk at all: everything they did went through the cloud provider's API.

This course is about investigating and containing incidents like that one. The field is often called **cloud detection and response** (CDR): finding attacks in cloud accounts, cloud workloads and SaaS (software as a service) products, then stopping them. It builds directly on two courses you have done. *Cloud security and IAM* taught how identities, roles and keys work. *Incident response and digital forensics* taught the response lifecycle, evidence handling and timelines, mostly on hosts. Here we join them.

**Four places evidence lives.** Every cloud incident leaves traces in some of these, and each needs different tools:

1. **The control plane**: the provider's record of management API calls, such as creating users, changing policies and launching servers. AWS CloudTrail, the Azure activity log and Google Cloud's Admin Activity audit logs. On by default, kept for a limited time.
2. **The data plane**: reads and writes *inside* services, such as fetching an object from a bucket, reading a secret from a vault or running a database query. Usually **off by default**, because the volume is huge.
3. **The workload**: the operating system, containers and memory of the machines you run. This is where host forensics from the IR course still applies.
4. **The identity provider and SaaS apps**: sign-in and audit logs from Microsoft Entra ID, Okta (a cloud identity provider) or Google Workspace, and the audit views inside products such as Snowflake or Salesforce.

**Animation: One intrusion, four kinds of evidence**
1. A simplified intrusion. The attacker exploits a web app on an instance, then uses the instance's role to call the cloud API. Each box is a place a responder can look for evidence.
2. Workload evidence: the exploited process, files and memory on the instance. Host forensics applies, but only while the instance and its disk still exist.
3. Control plane evidence: every management call the stolen role makes (ListBuckets, CreateAccessKey) lands in CloudTrail by default.
4. Data plane evidence: which objects were read. CloudTrail records these GetObject calls only if data events were enabled before the incident.
5. Identity evidence: if the attacker had come in through a stolen employee login instead, the first record would be in the identity provider's sign-in log, before any cloud API call.

**What changes compared with host incident response.**

- **No physical access.** You cannot seize the provider's hardware. You get copies through the same API: disk snapshots, exported logs, memory captured from inside the guest.
- **The attacker uses your tools.** A stolen key calls the same API your engineers call, and the same API can switch logging off. Logs must live where the compromised identity cannot reach them.
- **Things vanish on their own.** Autoscaling terminates instances, containers are replaced on every deploy, serverless functions have no host you can image. Evidence you do not copy in the first hour may never exist again.
- **Credentials, not malware.** Many cloud intrusions involve no malware at all, only valid keys or tokens used from the wrong place. The question "which identity, from where?" replaces "which process?".
- **Some evidence only exists if you turned it on beforehand.** Data events, flow logs, Kubernetes audit logs and most SaaS audit trails must be enabled and retained *before* the incident.

Network evidence in the cloud also looks different. There is no switch to mirror by default; instead you can enable **VPC Flow Logs**, which record one summary line per network flow (who talked to whom, on which port, how many bytes) for each network interface. Here is a parser for one record in AWS's default format.

```
FIELDS = ("version account-id interface-id srcaddr dstaddr srcport dstport "
          "protocol packets bytes start end action log-status").split()

# One synthetic record in the default (version 2) format
line = ("2 111122223333 eni-0a1b2c3d4e5f60718 10.0.1.25 198.51.100.9 "
        "49152 443 6 612340 812345678 1772590200 1772590260 ACCEPT OK")
rec = dict(zip(FIELDS, line.split()))

print(f"{rec['srcaddr']} -> {rec['dstaddr']}:{rec['dstport']}  "
      f"{int(rec['bytes']) / 1e6:.0f} MB in {int(rec['end']) - int(rec['start'])} s")
print("who asked for it?", rec.get("userIdentity", "not in this log"))
```
*Python, synthetic record. Run with python3.*

```
10.0.1.25 -> 198.51.100.9:443  812 MB in 60 s
who asked for it? not in this log
```
*Output*

The flow record tells you that an internal address sent about 812 MB to an outside address over HTTPS in one minute. It cannot tell you which process sent it, which identity it acted for, or what the bytes were, because TLS (Transport Layer Security, the encryption under HTTPS) hides the content and the network layer knows nothing about IAM. You will join flow records with CloudTrail and host evidence to answer those questions. Lesson 3 adds a second surprise: some traffic, including requests to the metadata service, never appears in flow logs at all.

> **warn:** Misconception: "the provider keeps everything, so we can ask for the logs after the incident". The provider keeps only what its defaults keep: for example CloudTrail's 90-day event history of management events. Data events, flow logs and many SaaS audit logs never exist unless you enabled them, and no support ticket can bring them back.

**Quiz:** An attacker copied 40,000 objects from a bucket using a stolen role. Which evidence source can list *which objects* were read?
A. CloudTrail management events, which are on by default
B. CloudTrail data events for that bucket, if they were enabled before the copy
C. VPC Flow Logs, because every object read is a network flow
D. The instance's disk image, because the role lived on that instance

*Answer:* B. CloudTrail data events for that bucket, if they were enabled before the copy. Object reads (GetObject) are data events, which a trail records only if they were enabled. Management events would show the bucket listing, not the objects. Flow logs show bytes between addresses, not object names, and the role's calls may not even come from the instance once its credentials are stolen.

**Quiz:** Last night an autoscaling group terminated the instance that raised an alert and launched a fresh one. What can you still examine about the original instance?
A. Its root disk, because AWS keeps terminated volumes for 30 days
B. Nothing at all, since the instance is gone
C. Control plane records of its API calls, plus flow logs and snapshots if they were already configured
D. Its memory, through the provider's hypervisor

*Answer:* C. Control plane records of its API calls, plus flow logs and snapshots if they were already configured. CloudTrail keeps the management calls made with the instance's role regardless of the instance's fate. A root volume attached at launch is deleted on termination by default, and no cloud provider hands customers a hypervisor memory dump. Anything else survives only if it was being collected already.

> **key:** Cloud incident response reconstructs what identities did through the provider's API, across four evidence layers: control plane, data plane, workload and identity provider. What you can prove is decided before the incident, by which logs were on and where they were kept.

## Lesson 2: Reading CloudTrail like a responder: who really made this call?

A CloudTrail event says: at 02:19 the role `data-admin` called ListBuckets. A role is not a person. Roles are assumed, often by other roles, and the responder's first job is to walk that chain back to the identity that started it: an IAM user's long-term key, a federated employee, or a workload's credentials.

You met CloudTrail's basic fields in *Cloud security and IAM* (lesson 14). This lesson reads the parts that matter when you have to attribute an action: the `userIdentity` block, the links between sessions, errors and timing.

**`userIdentity.type`** says what kind of credential signed the request. AWS's reference lists the values, among them:

- `Root`: the account's root user.
- `IAMUser`: an IAM user's own credentials (an `AKIA` key or a console password).
- `AssumedRole`: temporary credentials from STS (Security Token Service) after assuming a role.
- `AWSService` and `AWSAccount`: a service or another account acting through a role you own.
- `IdentityCenterUser`: a request made on behalf of an IAM Identity Center user (AWS's single sign-on for the workforce).

For an `AssumedRole` event, the nested **`sessionContext`** carries the rest of the story: `sessionIssuer` names the role that was assumed, `attributes.creationDate` is when the session started and `attributes.mfaAuthenticated` says whether MFA was used to get it. If a source identity was set when the chain began, **`sourceIdentity`** names the original user (an IAM user, role, or SAML or OIDC federated user, per AWS) behind the role session.

```
"userIdentity": {
  "type": "AssumedRole",
  "principalId": "AROAEXAMPLEROLEID:s2",
  "arn": "arn:aws:sts::111122223333:assumed-role/data-admin/s2",
  "accountId": "111122223333",
  "accessKeyId": "ASIAEXAMPLE0003",
  "sessionContext": {
    "sessionIssuer": {
      "type": "Role",
      "arn": "arn:aws:iam::111122223333:role/data-admin",
      "userName": "data-admin"
    },
    "attributes": {
      "creationDate": "2026-03-04T02:15:31Z",
      "mfaAuthenticated": "false"
    }
  }
}
```
*Shape from AWS's CloudTrail userIdentity reference; values are synthetic. ARN means Amazon Resource Name.*

**Following the chain.** When a principal calls `AssumeRole`, CloudTrail records that call too, and its `responseElements.credentials.accessKeyId` holds the new `ASIA` key that STS issued. Every later call made with that session carries the same key in `userIdentity.accessKeyId`. So the join is simple: *the key used by event B was issued by AssumeRole event A*. Other STS calls issue keys the same way (AssumeRoleWithSAML, AssumeRoleWithWebIdentity, GetSessionToken, GetFederationToken), so include them in the join. Repeat until you reach a key that no STS call in your logs issued: a long-term `AKIA` key, a federated sign-in, or an instance's credentials.

Do not trust the session name. In `assumed-role/data-admin/s2`, the `s2` part is the `RoleSessionName`, which the caller of AssumeRole chooses. An intruder can call it `nightly-backup`.

**Animation: Walking a role chain back to its origin**
1. 02:11. A long-term key belonging to the IAM user ci-deployer calls GetCallerIdentity from 203.0.113.50, an address this pipeline never uses.
2. 02:13. The same key assumes the role deploy. CloudTrail logs the AssumeRole call, and its response contains the new session key ASIA..02.
3. 02:15. Session ASIA..02 assumes a second role, data-admin. This is role chaining: each hop is a separate AssumeRole event with its own issued key.
4. 02:19. ListBuckets arrives signed by ASIA..03. On its own the event names only data-admin. Joining issued keys to used keys leads back to ci-deployer's long-term key.

```
# Follow a session back to the long-term key that started it (synthetic CloudTrail).
events = [
    {"t": "02:11", "eventName": "GetCallerIdentity", "keyId": "AKIAEXAMPLE0001",
     "user": "user/ci-deployer", "ip": "203.0.113.50"},
    {"t": "02:13", "eventName": "AssumeRole", "keyId": "AKIAEXAMPLE0001",
     "user": "user/ci-deployer", "ip": "203.0.113.50",
     "issued": "ASIAEXAMPLE0002", "role": "role/deploy"},
    {"t": "02:15", "eventName": "AssumeRole", "keyId": "ASIAEXAMPLE0002",
     "user": "assumed-role/deploy/s1", "ip": "203.0.113.50",
     "issued": "ASIAEXAMPLE0003", "role": "role/data-admin"},
    {"t": "02:19", "eventName": "ListBuckets", "keyId": "ASIAEXAMPLE0003",
     "user": "assumed-role/data-admin/s2", "ip": "203.0.113.50"},
]

issued_by = {e["issued"]: e for e in events if e["eventName"] == "AssumeRole"}

def origin(key_id):
    """Walk AssumeRole links backwards until a key nobody issued in these logs."""
    path = [key_id]
    while key_id in issued_by:
        key_id = issued_by[key_id]["keyId"]
        path.append(key_id)
    return path

last = events[-1]
print(last["eventName"], "made by", last["user"])
print("key chain:", " <- ".join(origin(last["keyId"])))
```
*Python, simplified records. Run with python3.*

```
ListBuckets made by assumed-role/data-admin/s2
key chain: ASIAEXAMPLE0003 <- ASIAEXAMPLE0002 <- AKIAEXAMPLE0001
```
*Output*

**Other fields a responder reads.**

- `errorCode`: present when a call failed. A burst of `AccessDenied` from one identity across many services is a classic sign of someone exploring what a stolen credential can do. In SCARLETEEL (lesson 8) the first calls with a stolen role tried to create users and access keys and were all denied.
- `sourceIPAddress` and `userAgent`: where and with what client. For calls AWS makes itself, the address is usually `AWS Internal/#` or a service's DNS name, not an attacker.
- `eventCategory`: `Management` or `Data` (lesson 3 explains why that matters so much).
- `eventID`: a unique ID per event. CloudTrail can deliver the same event more than once, so deduplicate on it.

Timing: AWS says CloudTrail typically delivers logs within an average of about 5 minutes of the API call, and does not guarantee that time. Your detections are therefore minutes behind the attacker, never seconds.

**Predict:** The trust policy of role `deploy` allows any principal in account 111122223333 to assume it. During the incident, 40 different sessions of `deploy` appear in the logs. What is the fastest way to tell which of them belong to the intruder?

*Answer:* Group the sessions by the key that created them. Each `deploy` session was issued by one AssumeRole event, and that event's `userIdentity` shows who asked. Sessions whose chain ends at ci-deployer's key, or at any call from 203.0.113.50, are the intruder's; sessions created by the build system's normal identity from its usual address are not. Session names, as you saw, prove nothing.

> **warn:** Misconception: "the event names the role, so the role's owner did it". A role is a costume many identities can put on. Attribution needs the chain: issued key to used key, back to a long-term credential, a federated sign-in or a workload.

**Quiz:** Which field links a session's actions back to the AssumeRole call that created that session?
A. The RoleSessionName in the assumed-role ARN
B. The eventID of the AssumeRole event
C. The sourceIPAddress, which is copied into every later event
D. The issued access key ID in the AssumeRole response, matched to userIdentity.accessKeyId in later events

*Answer:* D. The issued access key ID in the AssumeRole response, matched to userIdentity.accessKeyId in later events. STS returns a new ASIA key ID in the AssumeRole response, and every call signed with that session shows the same key ID. The session name is chosen by the caller, eventIDs are unique per event, and the source address can change between calls.

**Quiz:** In ten minutes, one role session receives AccessDenied from IAM, EC2, Lambda, Secrets Manager and RDS. Nothing succeeded. What is the best reading?
A. Someone is probing what this credential can do, so treat the credential as possibly stolen and find where it came from
B. Harmless: failed calls cannot hurt anyone
C. A misconfigured SDK retry loop, since attackers never trigger errors
D. AWS throttling, because AccessDenied means too many requests

*Answer:* A. Someone is probing what this credential can do, so treat the credential as possibly stolen and find where it came from. Errors across many unrelated services in a short window match enumeration of a stolen credential's permissions. The failures did no damage, but the credential is in someone's hands, and the next role they find may succeed. AccessDenied is an authorization failure, not throttling.

## Lesson 3: Blind spots: data events, flow logs and traffic you never see

Imagine a library that records every time a card is issued or a shelf is moved, but not which books anyone borrowed. That is a cloud account with default logging. The **control plane** (managing resources) is recorded; most of the **data plane** (using them) is not.

AWS describes data events as "resource operations performed on or in a resource", "often high-volume activities", such as S3 object-level calls and Lambda's Invoke API, and says they "are not logged by default when you create a trail or event data store". They also cost extra. So every organisation makes a choice, usually without noticing, about which reads it will ever be able to prove.

**What stays dark by default, service by service** (each fact from the provider's documentation):

- **S3 object reads and writes** (GetObject, PutObject, ListObjects): data events, off unless enabled per trail or per bucket. ListBuckets, by contrast, is a management event.
- **Lambda invocations** (Invoke): data events, off by default. The function's own output goes to its CloudWatch log group.
- **Kubernetes API activity on EKS**: AWS's managed Kubernetes sends no control plane logs by default; you enable each type (audit, authenticator and others) yourself.
- **Azure resource logs**, such as reading a secret from Key Vault: Microsoft says they "aren't collected by default" and need a diagnostic setting.
- **Google Cloud Data Access audit logs**: disabled by default for every service except BigQuery.

**Animation: Steps of one intrusion that a responder can see**
1. Seven steps of a simplified intrusion, each scored 1 if it leaves any record in the victim's logs. With a default trail only two are visible: ListBuckets and the StopLogging call itself.
2. Turn on S3 and Lambda data events before the incident and three more steps appear: which buckets were listed, which objects were read, which function ran.
3. Two steps stay dark whatever you enable in the trail. The metadata request never leaves the host, and an upload to the attacker's own storage is logged only by the attacker's provider.

```
# What a responder can see of one intrusion, before and after turning logs on.
# Each step: (what happened, which log records it)
steps = [
    ("fetch role credentials from IMDS",  None),  # flow logs skip 169.254.169.254
    ("ListBuckets",                       "mgmt"),
    ("ListObjects on 3 buckets",          "data"),
    ("GetObject x 4,000",                 "data"),
    ("Invoke a Lambda function",          "data"),
    ("StopLogging on the trail",          "mgmt"),
    ("upload to attacker's own storage",  None),  # another provider's logs
]

def visible(enabled):
    return [s for s, log in steps if log in enabled]

for name, enabled in [("default trail", {"mgmt"}),
                      ("with data events", {"mgmt", "data"})]:
    seen = visible(enabled)
    print(f"{name}: {len(seen)} of {len(steps)} steps")
    for s in seen:
        print("   ", s)
```
*Python model of the same seven steps. Run with python3.*

```
default trail: 2 of 7 steps
    ListBuckets
    StopLogging on the trail
with data events: 5 of 7 steps
    ListBuckets
    ListObjects on 3 buckets
    GetObject x 4,000
    Invoke a Lambda function
    StopLogging on the trail
```
*Output*

**Traffic that flow logs skip.** AWS's list of VPC Flow Logs limitations says flow logs do not capture, among other things, traffic to the Amazon DNS server, DHCP, and "traffic to and from 169.254.169.254 for instance metadata". That last one matters: the request that steals an instance's role credentials (the Capital One technique you studied in *Server-side attacks*) leaves no flow record. You see its *effect* later, when the stolen credentials call the API, and you can see it on the host if a runtime sensor (an agent recording process activity) is installed. For DNS, AWS offers separate Route 53 Resolver query logs (Route 53 is AWS's DNS service).

**Activity that is not in your logs at all.** In 2023 Sysdig saw the SCARLETEEL attackers run the ordinary AWS command line tool with its `--endpoint-url` option pointed at a Russian S3-compatible storage service. Sysdig notes those requests "were not logged in the victim's CloudTrail", because they went to someone else's service. From your account the only evidence is network traffic and, on the host, the process that made it.

**Predict:** Your trail has S3 data events enabled only for buckets tagged `sensitive`. The attacker reads 2,000 objects from a bucket someone forgot to tag. What will your investigation be able to say about that bucket?

*Answer:* Only what management events and side channels show: that a session listed buckets, perhaps that it called GetBucketPolicy or similar bucket-level APIs, and how many bytes left the network if flow logs or a NAT gateway's metrics (the managed router that gives private subnets internet access) recorded it. You will not be able to say which objects were read or whether all 2,000 were. In breach notification that usually forces the worst case: assume everything in the bucket was taken.

**Defender view.**

- *Prevent the gap:* enable data events for buckets and functions that hold sensitive data (advanced event selectors can filter to specific resources to control cost); enable EKS audit logs, Azure diagnostic settings and Google Data Access logs for crown-jewel services; keep everything in a separate log account.
- *Detect around it:* GuardDuty's S3 Protection analyses S3 data events even if your trail does not store them; flow logs and DNS query logs show unusual egress; host runtime sensors catch the metadata request.
- *Respond honestly:* when a log was off, say so in the report and scope to the worst case it cannot exclude.

> **warn:** Misconception: "VPC Flow Logs record every packet on the network". They record summaries per flow, aggregated over up to 10 minutes by default (1 minute on Nitro instances), and they skip whole categories of traffic, including the instance metadata service and Amazon DNS.

**Quiz:** Which call would a default CloudTrail trail record?
A. GetObject on a customer export file
B. Invoke on a Lambda function
C. ListBuckets made with a stolen role session
D. A GET to the instance metadata service at 169.254.169.254

*Answer:* C. ListBuckets made with a stolen role session. ListBuckets is a management event, recorded by default. GetObject and Lambda Invoke are data events, off unless enabled. Metadata requests never reach the AWS API or the flow logs; they are answered on the host.

**Quiz:** An attacker on your instance runs the AWS CLI with --endpoint-url pointing at a storage service they own and uploads 50 GB. Where can you find evidence of it?
A. In your CloudTrail data events, as PutObject calls
B. Nowhere, because the CLI hides its traffic
C. In GuardDuty's S3 Protection findings for your buckets
D. In network evidence (flow logs, firewall or proxy logs) and host telemetry showing the process and its connections

*Answer:* D. In network evidence (flow logs, firewall or proxy logs) and host telemetry showing the process and its connections. The requests go to someone else's service, so your provider's API logs never see them. What leaves your network does: flow records show the bytes and destination, and host telemetry shows the process. S3 Protection watches your buckets, not theirs.

## Lesson 4: Capital One 2019 replayed through the logs

You have met Capital One's 2019 breach twice: as an SSRF (server-side request forgery) through a misconfigured web application firewall in *Server-side attacks*, and as an over-broad role in *Cloud security and IAM*. This lesson replays it a third way, as the responder who receives an email on 17 July 2019 and has to work out what happened four months earlier, using only what logs can show.

The dates come from Capital One's own FAQ: the outsider "gained unauthorized access" on **22 and 23 March 2019**; an external researcher reported the configuration vulnerability through Capital One's Responsible Disclosure Program on **17 July 2019**; Capital One determined the intrusion on **19 July 2019**. About 106 million people were affected (100 million in the US, 6 million in Canada).

```
from datetime import date

access_end = date(2019, 3, 23)   # last day of access (Capital One FAQ)
tip        = date(2019, 7, 17)   # report via Responsible Disclosure Program
confirmed  = date(2019, 7, 19)   # Capital One determined the intrusion

print("days from access to tip:      ", (tip - access_end).days)
print("days from tip to confirmation:", (confirmed - tip).days)
```
*Python. Run with python3.*

```
days from access to tip:       116
days from tip to confirmation: 2
```
*Output*

**What the public record says about the commands.** A case study by Nelson Novaes Neto, Stuart Madnick and colleagues at MIT's Cybersecurity Interdisciplinary Systems Laboratory (CISL) summarises the FBI criminal complaint. It describes three commands: one to obtain the credentials of a role named in the complaint as "*****-WAF-Role" (partly redacted) from the metadata service, one to list the buckets, and one (`aws s3 sync`) to copy data, reaching more than 700 buckets. The FBI and Capital One identified access through Tor (anonymity software that relays traffic through volunteer servers; the name comes from the onion routing project it grew out of) and the VPN provider IPredator, and Capital One "checked its computer logs to confirm" the commands ran.

That last sentence is the responder's job. Each command leaves a different kind of record, and some leave none.

**Animation: Capital One 2019 on the responder's clock (days after 22 March)**
1. Days 0 to 1 (22 and 23 March): the access. Credentials are fetched through the firewall, buckets listed and data copied, from Tor and VPN addresses.
2. The control plane log records every management call the WAF role's sessions made in those two days. Nothing turns those records into an alert.
3. Day 117 (17 July): an outsider reports that Capital One data is on a GitHub page. Detection came from outside, 116 days after the last access.
4. Day 119 (19 July): Capital One determines the intrusion. Two days from tip to confirmation is fast; it was possible because the March records still existed.

**Step by step, what each command would leave** (the general AWS behaviour, not a claim about which logs Capital One had enabled):

1. **Credential theft through the firewall.** The request to 169.254.169.254 is answered on the host. No CloudTrail record and no flow record (lesson 3). Only the firewall's or web server's own access log, if kept, shows the odd request.
2. **First use of the role elsewhere.** Every later call is an `AssumedRole` event for the WAF role whose `sourceIPAddress` is a Tor exit or VPN address, not the instance's own address. That mismatch is the strongest single signal in the case.
3. **Listing buckets.** `aws s3 ls` without a bucket calls ListBuckets: a management event, recorded by default.
4. **Copying.** `aws s3 sync` lists each bucket's objects and downloads them: ListObjects and GetObject, data events, recorded only if enabled.

**A side door when data events are off.** If objects are encrypted with SSE-KMS (server-side encryption with keys in AWS KMS, the Key Management Service), every download makes S3 call KMS Decrypt for the reader. KMS calls are management events, and Amazon's [S3 documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) says the encryption context in their `requestParameters` carries `aws:s3:arn`: the object's ARN, or the bucket's ARN when S3 Bucket Keys are enabled. So a trail without data events can still reveal which objects (or at least which buckets) a session decrypted, as long as KMS events were not excluded to save cost.

[Capital One's announcement](https://www.capitalone.com/about/newsroom/capital-one-announces-data-security-incident/) said that "the unauthorized access also enabled the decrypting of data". Encryption at rest did not stop a reader with the right role; it did leave a second trail of who decrypted what.

> **tip:** Today the same pattern would trip two managed GuardDuty findings within minutes: `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` (instance credentials used from an external address, default severity High) and `UnauthorizedAccess:IAMUser/TorIPCaller` or, for list calls such as ListBuckets, `Recon:IAMUser/TorIPCaller` (API calls from a Tor exit node, Medium). Both read CloudTrail management events, which were already being written in 2019.

**Predict:** You are investigating in July 2019. Your trail has management events only, the buckets use SSE-S3 (keys managed by S3 itself, not KMS), and a VPC flow log shows the WAF instance sent about 30 GB to the internet on 23 March. Can you prove which customers' records were taken?

*Answer:* Not object by object. ListBuckets events prove which session enumerated buckets and from where. Without data events or KMS decrypt events, nothing records which objects were read. The flow record is no help either: the stolen credentials were used from Tor and VPN addresses, so the data went from S3 straight to the attacker, not through the instance. You would scope to every bucket the role could read, which is exactly why over-broad roles inflate breach notifications.

**Quiz:** Which single field in the March 2019 CloudTrail events most clearly separated the attacker's activity from the firewall's normal activity?
A. eventName, because ListBuckets is always malicious
B. userIdentity.type, because AssumedRole means an attacker
C. awsRegion, because attackers always use other Regions
D. sourceIPAddress: a role meant for one instance being used from Tor and VPN addresses

*Answer:* D. sourceIPAddress: a role meant for one instance being used from Tor and VPN addresses. The WAF role legitimately produced AssumedRole events every day, and ListBuckets can be routine. What was abnormal was where the session was used from: instance credentials calling the API from Tor exits and a VPN provider. GuardDuty's InstanceCredentialExfiltration finding encodes exactly that.

**Quiz:** Your trail logs management events but excludes KMS events to cut cost, and has no S3 data events. An attacker downloads SSE-KMS encrypted objects. What can you reconstruct?
A. Every object read, from the KMS Decrypt calls
B. Which objects were read, from S3 server access logs that are always on
C. Only bucket-level and management activity; the per-object evidence was excluded twice
D. Nothing, because encrypted downloads are invisible to AWS

*Answer:* C. Only bucket-level and management activity; the per-object evidence was excluded twice. KMS Decrypt calls would have carried the object ARN in their encryption context, but excluding KMS events removed them, and data events were never on. S3 server access logging is opt-in per bucket, not always on. Management events such as ListBuckets remain.

## Lesson 5: Azure and Google Cloud: activity, resource and audit logs

At 03:00 someone creates a new key for a Google Cloud service account, and at 03:05 someone gives a stranger the Owner role on an Azure subscription. Which logs saw these, how long will they keep them, and which reads around them were never recorded?

The idea from lessons 1 to 3 carries over exactly: every provider writes its control plane by default and leaves most of its data plane to you. Only the names, defaults and retention periods differ, and in an incident those details decide what you can prove. *Cloud security and IAM* (lesson 10) mapped the identity concepts; this lesson maps the evidence.

**Azure.** Microsoft separates three log families:

- The **activity log** records management (control plane) operations such as "creating a virtual machine, changing a key vault access policy". It is collected by default, its entries cannot be changed or deleted, and Azure keeps them **90 days**. Microsoft says to create a **diagnostic setting** (a rule that streams logs to a Log Analytics workspace, storage or an event hub) to keep them longer. Activity-log entries are usually available for analysis and alerting "within 3 to 20 minutes".
- **Resource logs** capture data plane operations "within a resource", for example "getting a secret from a key vault or making a request to a database". They "aren't collected by default".
- **Microsoft Entra ID** (Azure's identity service) keeps its own **sign-in** and **audit** logs: 7 days on the free tier, 30 days on P1 or P2. Lesson 11 uses them.

**Google Cloud.** Cloud Audit Logs come in four types:

- **Admin Activity**: calls that change configuration or metadata, such as creating VMs or changing IAM permissions. Google says these "are always written; you can't configure, exclude, or disable them".
- **Data Access**: reads of configuration and user data. "Except for BigQuery, Data Access audit logs are disabled by default."
- **System Event**: changes Google's own systems make to your resources.
- **Policy Denied**: requests refused by a security policy; generated by default.

Retention comes from the [log bucket](https://cloud.google.com/logging/quotas) they land in: the `_Required` bucket keeps Admin Activity and System Event logs **400 days** (not configurable); the `_Default` bucket keeps the rest **30 days** unless you change it. An **aggregated sink** at the organization or folder level routes every project's logs to one central destination, the Google equivalent of an organization trail.

**Animation: The same evidence layers in three clouds**
1. Control plane, by default in all three. Retention differs: AWS CloudTrail event history 90 days, Azure activity log 90 days, Google Admin Activity 400 days in _Required.
2. Data plane, off by default in all three: CloudTrail data events, Azure resource logs through a diagnostic setting, Google Data Access logs (BigQuery excepted).
3. Central collection: an organization trail, a diagnostic setting per subscription, an aggregated sink. Each puts logs where a compromised workload account cannot reach them.

**Querying them.** Azure logs sent to Log Analytics or Microsoft Sentinel (Microsoft's cloud SIEM) are queried in KQL (Kusto Query Language), which you used in *Logging and detection engineering*; the activity log lands in the `AzureActivity` table. Google's logs are filtered with the Logging query language in the console or with `gcloud logging read`. Both queries below look for the two events from the opening (03:00 and 03:05).

```
// KQL: who granted Azure roles in the last 7 days, and from where
AzureActivity
| where TimeGenerated > ago(7d)
| where OperationNameValue =~ "Microsoft.Authorization/roleAssignments/write"
| where ActivityStatusValue in~ ("Success", "Succeeded")
| project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, _ResourceId
```
*KQL against the AzureActivity table (column names from Microsoft's table reference). Not run here.*

```
# Google Cloud: service account keys created in the last 7 days
gcloud logging read \
  'logName:"cloudaudit.googleapis.com%2Factivity" AND
   protoPayload.methodName="google.iam.admin.v1.CreateServiceAccountKey"' \
  --freshness=7d --format=json
```
*gcloud CLI. The log name and method name come from Google's audit logging docs. Not run here.*

> **warn:** Misconception: "the activity log shows who read the secret". It shows who changed the vault's access policy. Reading a secret is a data plane operation that appears only in Key Vault resource logs, and only if a diagnostic setting was sending them before the read.

**Predict:** An Azure subscription has no diagnostic settings. A suspicious role assignment happened 120 days ago and the attacker read secrets from Key Vault the same day. What evidence of either still exists in Azure itself?

*Answer:* Neither. The activity log entry for the role assignment aged out after 90 days, and the Key Vault reads were never collected because resource logs need a diagnostic setting. You might still find traces elsewhere, such as Entra ID sign-in logs exported to a SIEM, or the secrets' later use, but Azure's own record is gone. This is why the first preparation task in every cloud is central export with long retention.

**Quiz:** In Google Cloud, which audit log type cannot be disabled and keeps 400 days by default?
A. Data Access audit logs
B. Admin Activity audit logs
C. Policy Denied audit logs
D. VPC Flow Logs

*Answer:* B. Admin Activity audit logs. Admin Activity logs are always written and land in the _Required bucket, retained 400 days and not configurable. Data Access logs are off by default except for BigQuery, Policy Denied logs can be excluded with filters, and flow logs are a network feature you enable per subnet.

**Quiz:** You need to know whether an attacker read rows from an Azure SQL database last week. Which source could answer it?
A. The Azure activity log, which records all operations
B. Entra ID audit logs, because the database uses Entra authentication
C. Database auditing or resource logs sent through a diagnostic setting, if they were configured before last week
D. Azure keeps data plane logs for 90 days automatically

*Answer:* C. Database auditing or resource logs sent through a diagnostic setting, if they were configured before last week. Reading data is a data plane operation, recorded only by the resource's own logs or auditing when configured. The activity log covers management operations; Entra audit logs record directory changes, not queries.

## Lesson 6: Managed detection: GuardDuty, Defender for Cloud and Google SCC

Writing detections for every cloud API from scratch would take a team years. Each provider therefore sells a managed detector that reads its own logs and raises named findings. You met Amazon GuardDuty briefly in *Cloud security and IAM*. A responder needs more than the name: what the detector reads, what its finding names mean, what it cannot see, and how its alerts join the rest of the evidence.

Start with a finding that arrives at 03:10: `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`. It looks like noise until you know the grammar.

**The grammar of a GuardDuty finding.** AWS documents the format as `ThreatPurpose:ResourceTypeAffected/ThreatFamilyName.DetectionMechanism!Artifact`:

- **ThreatPurpose**: the goal or stage, many of them named after MITRE ATT&CK tactics (CredentialAccess, Discovery, Exfiltration, Persistence, Impact), plus GuardDuty's own (Backdoor, CryptoCurrency, Recon, UnauthorizedAccess, PenTest, Policy). Stealth, an older GuardDuty purpose, is now also an ATT&CK tactic name.
- **ResourceTypeAffected**: what is under attack, such as EC2, S3, Kubernetes or IAMUser (for IAMUser findings AWS says the affected resource is always an access key, which includes a role session's temporary key).
- **ThreatFamilyName**: the behaviour, such as InstanceCredentialExfiltration or CloudTrailLoggingDisabled.
- **DetectionMechanism** (optional): a variant, such as `.OutsideAWS`, or `.Custom` when your own threat list matched.
- **Artifact** (optional): what the malicious tool used, such as `!DNS` in `CryptoCurrency:EC2/BitcoinTool.B!DNS`.

**Animation: Reading a finding name field by field**
1. The finding from 03:10 split at AWS's separators: a colon after the purpose, a slash after the resource, a dot before the mechanism, an optional ! before the artifact.
2. Purpose UnauthorizedAccess: someone is using a credential they should not have. Resource IAMUser: the affected thing is an access key, here the temporary key of an instance role.
3. Family InstanceCredentialExfiltration, mechanism OutsideAWS: credentials issued to an EC2 instance were used from an address outside AWS. No artifact part on this finding.
4. Compare CryptoCurrency:EC2/BitcoinTool.B!DNS: the instance itself is the resource, and the artifact DNS says the evidence was a lookup of a known mining domain.

```
import re

# ThreatPurpose:ResourceTypeAffected/ThreatFamilyName.DetectionMechanism!Artifact
PATTERN = re.compile(
    r"(?P<purpose>[^:]+):(?P<resource>[^/]+)/(?P<family>[^.!]+)"
    r"(?:\.(?P<mechanism>[^!]+))?(?:!(?P<artifact>.+))?")

for name in ["UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS",
             "CryptoCurrency:EC2/BitcoinTool.B!DNS",
             "Stealth:IAMUser/CloudTrailLoggingDisabled"]:
    parts = PATTERN.fullmatch(name).groupdict()
    print({k: v for k, v in parts.items() if v})
```
*Python parser for the documented format. Run with python3.*

```
{'purpose': 'UnauthorizedAccess', 'resource': 'IAMUser', 'family': 'InstanceCredentialExfiltration', 'mechanism': 'OutsideAWS'}
{'purpose': 'CryptoCurrency', 'resource': 'EC2', 'family': 'BitcoinTool', 'mechanism': 'B', 'artifact': 'DNS'}
{'purpose': 'Stealth', 'resource': 'IAMUser', 'family': 'CloudTrailLoggingDisabled'}
```
*Output*

**What GuardDuty reads.** Its *foundational data sources* are CloudTrail management events, VPC Flow Logs and Route 53 Resolver DNS query logs. GuardDuty reads them from its own independent stream, so they need not be enabled in your account, then "discards these logs". It is a detector, not your archive. Optional **protection plans** widen what it sees: S3 Protection (S3 data events; you need not enable them in CloudTrail), EKS Protection (Kubernetes audit logs) and Runtime Monitoring (an agent on hosts and containers).

**Extended Threat Detection** correlates many signals into one **attack sequence** finding, for example `AttackSequence:IAM/CompromisedCredentials` or `AttackSequence:EKS/CompromisedCluster`, looking at activity in a 24-hour rolling window. AWS rates every attack sequence Critical, turns the feature on by default with GuardDuty and charges nothing extra; more protection plans mean more kinds of sequence it can build.

**[Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)** is Azure's equivalent, and also covers AWS and Google Cloud accounts you connect. Microsoft describes it as a CNAPP (cloud-native application protection platform) made of **CSPM** (cloud security posture management: finding misconfigurations) and **CWPP** (cloud workload protection platform: detecting threats on running workloads). Threat detection comes from paid plans: Defender for Servers, Defender for Containers, Defender for Storage (which watches for malware uploads and SAS token misuse) and **Defender for Resource Manager**, which "detects unusual and potentially harmful activity" in resource management operations, the activity log's territory.

**Google Security Command Center** (SCC) includes **[Event Threat Detection](https://cloud.google.com/security-command-center/docs/concepts-event-threat-detection-overview)**, "a built-in service for the Security Command Center Premium tier" that monitors your Cloud Logging stream in near-real time. Like GuardDuty, it can only judge the logs that exist: no Data Access logs, no findings about data reads.

> **warn:** Misconception: "GuardDuty is on, so we would see the attack". GuardDuty learns what is normal and can stop raising a finding once activity from a source becomes routine; its [IAM finding documentation](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html) says the InstanceCredentialExfiltration model may treat continued use from an external source as expected. And without S3 Protection it has no view of object reads at all.

**Predict:** GuardDuty raises `PenTest:IAMUser/KaliLinux` on your production account. Your security team says nobody is testing this week. What does the finding actually prove?

*Answer:* Only that API calls were made with one of your credentials from a machine GuardDuty identified as running Kali Linux, a Linux distribution that, in AWS's words, security professionals and attackers both use. It proves neither that a test is happening nor who the caller is. Treat it as a credential used from an unexpected machine: identify the key, ask its owner, and if nobody can account for the calls, follow the leaked-credential runbook.

**Quiz:** Which part of `Stealth:IAMUser/CloudTrailLoggingDisabled` tells you what kind of AWS resource the finding is about?
A. Stealth
B. CloudTrailLoggingDisabled
C. There is no resource part in this finding
D. IAMUser

*Answer:* D. IAMUser. The resource type sits between the colon and the slash. Stealth is the threat purpose and CloudTrailLoggingDisabled is the threat family; this finding has no detection mechanism or artifact part.

**Quiz:** GuardDuty runs with only its foundational data sources. An attacker with a stolen role downloads 10,000 objects from S3. Which statement is right?
A. GuardDuty will flag the downloads, because it reads S3 traffic from flow logs
B. GuardDuty can still flag the stolen role's management calls (for example from an unusual address), but has no view of the object reads
C. GuardDuty stores the CloudTrail events, so you can investigate the reads later
D. GuardDuty sees nothing, because it needs CloudTrail data events turned on in your trail

*Answer:* B. GuardDuty can still flag the stolen role's management calls (for example from an unusual address), but has no view of the object reads. Foundational sources are management events, flow logs and DNS logs, so anomalies in the role's API calls can still be found. Object reads need S3 Protection. GuardDuty discards the logs after analysis, and S3 Protection does not need your trail's data events.

## Lesson 7: Your own rules: key abuse, persistence and log tampering

Managed detectors look for the unusual. Your own rules should encode the things that are **never** acceptable in your organisation, whatever a machine learning model thinks. Small example: in a well-run AWS organisation, no person creates access keys for *another* IAM user, and nobody stops the organization trail. Each of those is one CloudTrail event, and each deserves an alert every time.

*Logging and detection engineering* taught the method: hypotheses, ATT&CK as a coverage map, Sigma rules, tests and tuning. This lesson applies it to the cloud control plane.

**Cloud techniques worth a rule**, with their current MITRE ATT&CK IDs (ATT&CK is MITRE's public catalogue of attacker behaviour; IDs checked on attack.mitre.org in November 2026):

- **T1078.004 Valid Accounts: Cloud Accounts**: signing in or calling the API with stolen credentials.
- **T1552.005 Cloud Instance Metadata API**: taking a workload's credentials from the metadata service.
- **T1580 Cloud Infrastructure Discovery**: listing instances, buckets and snapshots.
- **T1098.001 Additional Cloud Credentials**: new access keys, service principal secrets or service account keys.
- **T1136.003 Create Account: Cloud Account**: new IAM users or console passwords (`CreateUser`, `CreateLoginProfile`).
- **T1685.002 Disable or Modify Cloud Log**: stopping or narrowing logging. This was T1562.008 until ATT&CK moved it under the Defense Impairment tactic, so older rules carry the old ID.
- **T1578 Modify Cloud Compute Infrastructure**, **T1530 Data from Cloud Storage**, **T1537 Transfer Data to Cloud Account** (for example sharing a disk snapshot with the attacker's own account) and **T1496 Resource Hijacking** (cryptomining on your bill).

```
import json
OURS = {"111122223333", "444455556666"}          # our AWS account IDs
TAMPER = {"StopLogging", "DeleteTrail", "UpdateTrail", "PutEventSelectors"}

def rules(e):
    """Return (ATT&CK id, reason) for each rule a simplified event trips."""
    hits, p = [], e.get("params", {})
    me = e["arn"].split("/")[-1]
    if e["name"] == "CreateAccessKey" and p.get("userName", me) != me:
        hits.append(("T1098.001", f"{me} made a key for {p['userName']}"))
    if e["name"] in TAMPER:
        hits.append(("T1685.002", f"{e['name']} on {p['name']}"))
    if e["name"] == "UpdateAssumeRolePolicy":
        new = set(json.loads(p["policyDocument"])["trustAccounts"]) - OURS
        if new:
            hits.append(("T1098.003", f"role now trusts {sorted(new)}"))
    if e["name"] == "ModifySnapshotAttribute" and p["addAccount"] not in OURS:
        hits.append(("T1537", f"snapshot shared with {p['addAccount']}"))
    return hits

events = [
  {"name": "CreateAccessKey", "arn": "user/ci", "params": {"userName": "ci"}},
  {"name": "CreateAccessKey", "arn": "user/ci", "params": {"userName": "AdminJoe"}},
  {"name": "StopLogging", "arn": "user/AdminJoe", "params": {"name": "org-trail"}},
  {"name": "UpdateAssumeRolePolicy", "arn": "user/AdminJoe", "params":
     {"policyDocument": '{"trustAccounts": ["111122223333", "999988887777"]}'}},
  {"name": "ModifySnapshotAttribute", "arn": "user/AdminJoe",
   "params": {"addAccount": "999988887777"}},
]
for e in events:
    for tid, why in rules(e):
        print(tid.ljust(10), why)
```
*Python, simplified CloudTrail records (real event names, flattened parameters). Run with python3.*

```
T1098.001  ci made a key for AdminJoe
T1685.002  StopLogging on org-trail
T1098.003  role now trusts ['999988887777']
T1537      snapshot shared with 999988887777
```
*Output: the first event (ci creating its own key) trips nothing, the other four each trip one rule.*

**Animation: Tracing one event through the rules**
1. The event: identity ci calls CreateAccessKey with userName AdminJoe. The caller's own name is the last part of its ARN.
2. me becomes ci. The rule compares the target user with the caller.
3. The names differ: ci made a key for someone else, the move SCARLETEEL used to take over an admin (lesson 8). Rule T1098.001 fires.
4. The other rules do not match this event name, so the function returns one hit. Had ci created its own key, userName would equal me and nothing would fire.

**The same idea as a Sigma rule.** Sigma is the vendor-neutral rule format from *Logging and detection engineering*; converters turn it into Splunk, Sentinel or Elastic queries.

```
title: CloudTrail logging stopped or narrowed
status: experimental
logsource:
  product: aws
  service: cloudtrail
detection:
  selection:
    eventSource: cloudtrail.amazonaws.com
    eventName:
      - StopLogging
      - DeleteTrail
      - UpdateTrail
      - PutEventSelectors
  condition: selection
falsepositives:
  - Infrastructure-as-code pipelines that manage the trail (allowlist their role)
level: high
tags:
  - attack.t1685.002
```
*Sigma (YAML). Validate with a Sigma converter in your pipeline before use.*

**Making these rules survive contact with production.**

- **Allowlist by identity and path, not by event.** Your Terraform (infrastructure-as-code) pipeline legitimately calls `UpdateTrail`; allowlist its role and the account it deploys from, never the event name.
- **Watch the protection itself.** A rule cannot fire on events the attacker stopped. An organization trail that member accounts "cannot remove or modify" (AWS's words), delivered to a separate log account, removes the easiest form of T1685.002.
- **Rules miss case variants and new names.** In lesson 8 a single user named `AdminJoe` instead of `adminJoe` let an attacker past a guard policy. Prefer conditions on account IDs, ARNs from a maintained inventory and tags over naming conventions.
- **Expect minutes of delay.** CloudTrail delivers within an average of about 5 minutes, not guaranteed; plan containment knowing the attacker is ahead.

> **warn:** Misconception: "ATT&CK IDs are permanent". MITRE reorganises the matrix: Disable or Modify Cloud Log moved from T1562.008 to T1685.002, and tactics have been renamed. Map rules to IDs, but review the mapping when a new ATT&CK version ships.

**Quiz:** Which of these events is the strongest candidate for an always-alert rule with no machine learning?
A. An IAM user calls ListBuckets
B. A role session calls GetCallerIdentity
C. Any identity outside the security team's break-glass role calls StopLogging on the organization trail
D. An EC2 instance is launched in your main Region

*Answer:* C. Any identity outside the security team's break-glass role calls StopLogging on the organization trail. Stopping the organization trail has almost no legitimate use outside a documented emergency role, so a simple rule is precise. The other three happen constantly in normal operations and need context or baselines to be useful.

**Quiz:** An attacker shares an EBS (Elastic Block Store) disk snapshot of your database server with an AWS account they own. Which ATT&CK technique does this match, and which event shows it?
A. T1537 Transfer Data to Cloud Account; ModifySnapshotAttribute adding another account
B. T1530 Data from Cloud Storage; GetObject on the snapshot
C. T1580 Cloud Infrastructure Discovery; DescribeSnapshots
D. T1098.001 Additional Cloud Credentials; CreateAccessKey

*Answer:* A. T1537 Transfer Data to Cloud Account; ModifySnapshotAttribute adding another account. Sharing a snapshot moves data to another account on the same provider without a byte crossing your network edge, which is what T1537 describes. The sharing is a ModifySnapshotAttribute call that adds create-volume permission for the other account. DescribeSnapshots would be the discovery step before it.

## Lesson 8: SCARLETEEL 2023: from a Kubernetes pod to the AWS account

In February 2023 the Sysdig Threat Research Team (Sysdig sells container and cloud security tools) described an intrusion in a customer environment that it named **SCARLETEEL**. It starts on one container and ends in a second AWS account, and every step leaves evidence in a different place. That makes it the ideal case for this course: for each step ask *what happened*, *which log saw it* and *what would have stopped it*.

A few names first. **Kubernetes** (from the Greek for helmsman or pilot) runs containers across many machines; a **pod** is its smallest unit and a **node** is the machine (here an EC2 instance) a pod runs on. **Terraform** is an infrastructure-as-code tool; its **state file** (`terraform.tfstate`) records the resources it manages and, Sysdig notes, holds all data in plain text, sometimes including secrets.

**The chain, from Sysdig's February 2023 report:**

1. The attacker exploited an internet-facing service in a self-managed Kubernetes cluster on AWS and got a shell in a pod. They started XMRig, a Monero cryptocurrency miner, possibly as a decoy.
2. A script in the pod queried **IMDSv1** (version 1 of the instance metadata service, IMDS) and took the **node's** role credentials. The role was meant to read one bucket but could read "everything in the account".
3. With the role they tried to create users, groups and access keys: all denied. Then they enumerated Lambda functions, downloaded their code (proprietary software) and read **IAM user keys from the functions' environment variables**.
4. With those keys they disabled some CloudTrail logging, and read more than 1 TB from S3, including Terraform state files holding a clear-text access key for a **second AWS account**.
5. In the second account every call failed for lack of permissions except GetCallerIdentity, "which is permitted by default".

**Animation: SCARLETEEL (Feb 2023): which evidence saw each stage**
1. Stage 1 in the pod: exploit, miner, metadata request. Runtime telemetry on the node or container sees the processes; CloudTrail sees none of it, and flow logs record the miner's pool traffic but skip the metadata request.
2. Stages 2 and 3 with the node role: denied CreateUser and CreateAccessKey calls, Lambda listing and GetFunction. All management events, so CloudTrail records them.
3. Stage 4 with stolen IAM user keys: trail changes, then over 1 TB read from S3. Data events were off, so the object reads left no record, and logging changes cut the trail further.
4. Stage 5 in the second account: the Terraform key's calls are all denied except GetCallerIdentity. That account's own CloudTrail shows the attempts.

**SCARLETEEL 2.0 (Sysdig, July 2023).** The same operation came back with better tooling. Its scripts tried IMDSv2 too, but failed from inside containers because the node's hop limit was 1 (AWS notes a container is "an additional network hop"); where IMDSv1 was still allowed, they succeeded. They ran Pacu (an open-source AWS exploitation framework) and peirates (a Kubernetes penetration testing tool), whose `get secrets` requests are exactly what Kubernetes audit logs record when enabled.

Then they tried to create access keys for every admin user. A guard policy blocked key creation for users whose names contained `admin`, but one account was named **`AdminJoe`** with a capital A, and Sysdig reports the policy did not cover it. String matching in IAM policies is case-sensitive (AWS documents `StringLike` as "case-sensitive matching"), so a pattern written for `admin` misses `Admin`. The attacker created a key for AdminJoe and had administrator rights. They created new users (one named `aws_support`), new keys for every user, and launched 42 large instances for mining. Sysdig estimated mining at over USD 4,000 per day had it continued. The burst of instances is what got them caught.

```
# Why a naming-based guard missed one admin (StringLike is case-sensitive)
from fnmatch import fnmatchcase

guard = "*admin*"        # intended: every admin account
for user in ["adminJane", "adminJohn", "AdminJoe"]:
    print(user, "protected" if fnmatchcase(user, guard) else "NOT protected")
```
*Python stand-in for IAM StringLike matching (both case-sensitive with * wildcards). Run with python3.*

```
adminJane protected
adminJohn protected
AdminJoe NOT protected
```
*Output*

**Defender view, step by step.**

- *Prevent:* IMDSv2 with hop limit 1 on nodes, so containers cannot reach the node's credentials, plus per-pod roles (IRSA, IAM roles for service accounts, or EKS Pod Identity) so each pod gets only its own narrow permissions; least-privilege read access (Sysdig's own advice: "Don't underestimate the power of read-only access"); no keys in Lambda environment variables or Terraform state; guards keyed on tags or ARNs, not name spelling.
- *Detect:* runtime alerts for miners and metadata requests from unexpected processes; GuardDuty's `InstanceCredentialExfiltration` when node credentials appear elsewhere; your own rules for CreateAccessKey on another user and trail changes (lesson 7); EKS audit logs for secret reads.
- *Respond:* Sysdig lists what the victim did: disabled and removed users' access keys, secured the vulnerable applications, restricted sensitive buckets and tightened least privilege. Add: revoke the node role's sessions, rotate every secret the attacker could read, and check the second account too.

> **key:** SCARLETEEL crossed three evidence domains: the container (runtime telemetry), the cloud control plane (CloudTrail) and a second account (its own CloudTrail). Data events were off and some logging was disabled, so the investigators could only say the attacker "went through the buckets", not exactly what they read.

**Quiz:** In SCARLETEEL, which control would have stopped the attacker from turning one exploited pod into AWS API access?
A. Encrypting the S3 buckets with KMS
B. Requiring IMDSv2 with a hop limit of 1 and giving pods their own narrowly scoped roles instead of the node's
C. Enabling CloudTrail data events
D. Rotating the Terraform state key every 90 days

*Answer:* B. Requiring IMDSv2 with a hop limit of 1 and giving pods their own narrowly scoped roles instead of the node's. The step from pod to cloud was the node role's credentials from IMDSv1. IMDSv2 with hop limit 1 blocked that from inside containers in SCARLETEEL 2.0, and per-pod roles remove the node role from the pod's reach. Encryption and data events do not stop the theft; rotation would not prevent first use.

**Quiz:** SCARLETEEL 2.0's guard policy denied CreateAccessKey for users matching `*admin*`. What is the most robust replacement?
A. Add `*Admin*` and `*ADMIN*` patterns as well
B. Rename AdminJoe to adminJoe
C. Deny CreateAccessKey for every principal except a small set of identity-management roles, and alert on any key created for a different user
D. Turn on GuardDuty and remove the policy

*Answer:* C. Deny CreateAccessKey for every principal except a small set of identity-management roles, and alert on any key created for a different user. More spelling variants still miss the next naming accident. Denying the action broadly with a short allowlist of roles that may manage keys does not depend on names, and the lesson 7 rule catches anyone who creates a key for someone else. GuardDuty detects; it does not prevent.

## Lesson 9: Compromised instance forensics: protect, snapshot, memory, isolate

GuardDuty reports that instance `i-0abc` is contacting a known mining pool. The tempting fix is one click: terminate it, autoscaling launches a clean replacement, the alert stops. You have also just deleted the root disk (a root volume attached at launch is deleted on termination by default, per AWS's EC2 guide), the memory with the attacker's process, and every clue about how they got in. The same hole is still open on the replacement.

The *Incident response* course taught the order of volatility and acquisition on hosts. AWS's **Security Incident Response Guide** turns that into a specific order for an EC2 instance. Follow it before anyone presses terminate.

**AWS's order for an EC2 instance** (from the guide's "Collect relevant artifacts" section, condensed):

1. **Acquire instance metadata**: instance ID, type, IP addresses, VPC and subnet, Region, AMI (Amazon Machine Image) ID, security groups, launch time.
2. **Enable protections and tags**: termination protection, shutdown behaviour set to stop, `DeleteOnTermination` turned off for attached EBS (Elastic Block Store, AWS's network disks) volumes, and a tag such as `Status=Quarantine` that automation can act on.
3. **Acquire disk**: EBS snapshots of every attached volume.
4. **Acquire memory**: snapshots "only capture data that has been written" to the volume, so capture a memory image with a third-party tool inside the guest (open-source acquisition tools: AVML or LiME on Linux, WinPmem on Windows).
5. **(Optional) live response**, only if disk or memory cannot be acquired otherwise, because it changes the system.
6. **Decommission**: detach from autoscaling groups, deregister from load balancers, swap in an instance profile with minimal or no permissions.
7. **Isolate**, then choose: shut down (AWS recommends this) or keep running in an instrumented sandbox in a forensics account.

AWS stresses: capture memory **before** live response, isolation or shutdown.

One gap in step 2: the EC2 guide says termination protection "does not prevent Amazon EC2 Auto Scaling from terminating an instance when the instance is unhealthy or during scale-in events". For an instance in an autoscaling group, also turn on its scale-in protection and keep `DeleteOnTermination` off, or detach it from the group now rather than at step 6. A miner pegging the CPU can fail health checks and get the instance replaced mid-capture.

**Animation: Preserving and isolating one instance**
1. The compromised instance serves traffic behind a load balancer, belongs to an autoscaling group and holds a role. Terminating it now would destroy disk and memory.
2. Protect first: termination protection, shutdown behaviour stop, DeleteOnTermination off, tag Status=Quarantine. Nothing about the attacker changes yet; only accidental loss is prevented.
3. Acquire: EBS snapshots and a memory image, copied to the forensics account. Encrypted snapshots can be shared only if a customer managed KMS key encrypted them.
4. Decommission: detach from the autoscaling group (so it is not terminated or replaced mid-investigation), deregister from the load balancer, swap the role for one with no permissions.
5. Isolate with a quarantine security group. Careful: tracked connections already open, such as the attacker's session, keep flowing until they time out. A network ACL deny on the subnet breaks them, at the cost of everything else in that subnet.

```
I=i-0abc1234567890def
# 2. Protect: no accidental termination, stop instead of terminate on shutdown
aws ec2 modify-instance-attribute --instance-id $I --disable-api-termination
aws ec2 modify-instance-attribute --instance-id $I \
  --attribute instanceInitiatedShutdownBehavior --value stop
aws ec2 modify-instance-attribute --instance-id $I --block-device-mappings \
  '[{"DeviceName":"/dev/xvda","Ebs":{"DeleteOnTermination":false}}]'
# Termination protection does not stop Auto Scaling; add scale-in protection
aws autoscaling set-instance-protection --instance-ids $I \
  --auto-scaling-group-name web-asg --protected-from-scale-in
aws ec2 create-tags --resources $I --tags Key=Status,Value=Quarantine Key=Case,Value=IR-2026-031
# 3. Disk: one crash-consistent snapshot set of all attached volumes
aws ec2 create-snapshots --instance-specification InstanceId=$I \
  --description "IR-2026-031 evidence" --copy-tags-from-source volume
# 4. Memory: run your prepared in-guest tool (AVML, LiME, WinPmem) here
# 6. Decommission (keep capacity: the group launches a clean replacement)
aws autoscaling detach-instances --instance-ids $I \
  --auto-scaling-group-name web-asg --no-should-decrement-desired-capacity
aws elbv2 deregister-targets --target-group-arn "$TG_ARN" --targets Id=$I
# 7. Isolate: a group with no inbound or outbound rules (default egress rule removed;
#    blocks new connections only)
aws ec2 modify-instance-attribute --instance-id $I --groups sg-0quarantine00000
```
*AWS CLI, defender actions in the guide's order. Placeholder IDs; not run here. Record the time of each command in your case notes.*

**The isolation trap.** AWS's security group documentation says that when you change a rule, "its tracked connections are not immediately interrupted. The security group continues to allow packets until existing connections time out." An attacker's interactive session that is already open can survive the quarantine group. The options: a **network ACL** (stateless subnet firewall) with deny rules, which the same page says "breaks existing connections", though the IR guide warns it affects every resource in the subnet; or stopping the instance once memory is captured. Untracked flows (for example when both directions are allowed to 0.0.0.0/0) are cut immediately.

**Where the evidence goes.** AWS's guidance on forensic environments puts analysis in a dedicated forensics account, in its own isolated VPC with no internet gateway and with flow logs on. Snapshots are shared into it; [AWS notes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modifying-snapshot-permissions.html) you "can't share snapshots that are encrypted with the default AWS managed key", only those encrypted with a customer managed key, which you must share too. Plan your key choice before the incident. In the forensics account you create volumes from the snapshots, attach them to an analysis instance, hash them and work on copies, exactly as in the IR course.

> **warn:** Misconception: "applying the quarantine security group cuts the attacker off". It stops new connections. Existing tracked connections continue until they time out, so verify with flow logs or host telemetry that the session actually ended, and use a network ACL or a stop when it has not.

**Predict:** The team wants to stop (not terminate) the instance first, "to freeze it", and then take snapshots. What is lost, and what is kept?

*Answer:* Stopping keeps EBS volumes, so the disk survives and can be snapshotted afterwards. It destroys memory: running processes, network connections, decrypted keys and any malware that lives only in RAM. Instance store volumes, if any, are lost on stop. Capture memory first, then stop. That is why AWS's order puts memory acquisition before isolation and shutdown.

**Quiz:** Which step must come first if you want the attacker's running process and its network connections as evidence?
A. Acquire a memory image from inside the guest
B. Apply the quarantine security group
C. Stop the instance
D. Detach it from the autoscaling group

*Answer:* A. Acquire a memory image from inside the guest. Memory is the most volatile evidence. Isolation can trigger malware that notices it is offline, and stopping erases RAM entirely. Detaching from the autoscaling group protects the instance from being terminated but does not capture anything.

**Quiz:** Your EBS volumes are encrypted with the default AWS managed key. What happens when you try to share their snapshots with the forensics account?
A. They share normally, because AWS manages the key
B. The share fails: such snapshots cannot be shared, so you must copy them re-encrypted with a customer managed key first
C. They share, but arrive unencrypted
D. They can be shared only publicly

*Answer:* B. The share fails: such snapshots cannot be shared, so you must copy them re-encrypted with a customer managed key first. AWS's EBS documentation says snapshots encrypted with the default AWS managed key cannot be shared; only those under a customer managed key can, and the key must be shared too. Copying a snapshot lets you re-encrypt it under a customer managed key, which costs time during an incident, so choose keys in advance.

## Lesson 10: Containers, serverless and autoscaling: evidence that deletes itself

A compromised pod crashes at 04:00. Kubernetes, doing its job, restarts it; at 04:30 a routine deploy replaces it entirely. The container's writable filesystem, its processes and most of its logs are gone, and nobody touched anything. In the cloud, the platform itself is often the first thing that destroys evidence.

This lesson covers three kinds of short-lived workload: containers on Kubernetes, serverless functions and autoscaled instances. For each: where its evidence lives, how long it lasts, and how to hold on to it without stopping the service.

**Kubernetes.** The cluster's API server can write **audit logs**, which the Kubernetes documentation calls "a security-relevant, chronological set of records documenting the sequence of actions in a cluster": who did what, to which object, from where. They record attacker moves such as reading secrets, creating pods or running `exec` into a container. On Amazon EKS, AWS says control plane logs "aren't sent to CloudWatch Logs" by default; you enable each type (audit, authenticator and others).

Container output is held by the node. Kubernetes says that by default, when a container restarts, the kubelet (the agent on each node) "keeps one terminated container with its logs", readable with `kubectl logs --previous`; when a pod is evicted, its containers and their logs go with it. The container's filesystem layers live on the node's disk, so a snapshot of the **node's** volume is your disk image, and memory capture happens on the node too.

**Animation: How long each piece of pod evidence survives**
1. A pod runs from 00:00. Its stdout logs, writable layer and processes exist while it runs. Audit logs sit in the cluster's log store, if enabled.
2. 04:00, the container crashes and restarts. Memory and processes from before are gone; the kubelet keeps one terminated container's logs.
3. 04:30, a deploy replaces the pod. Its local logs and writable layer go with it. Only the audit log, shipped container logs and any node snapshot taken earlier remain.

**Holding a pod without breaking the service.** Pods are usually run by a **Deployment**, which creates a **ReplicaSet**: the controller that keeps a set number of identical pods running and recognises its pods by their labels. Kubernetes' own [ReplicaSet documentation](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) describes the trick: "You can remove Pods from a ReplicaSet by changing their labels. This technique may be used to remove Pods from service for debugging, data recovery, etc." The controller starts a clean replacement and the relabelled pod keeps running for you. Then:

- Block its traffic with a deny-all **NetworkPolicy** selecting the new label. Kubernetes warns that whether a new policy closes *existing* connections is "implementation defined", the same trap as security groups in lesson 9.
- **Cordon** the node (`kubectl cordon`) so nothing new is scheduled there, snapshot its volumes and capture its memory.
- Revoke whatever the pod could reach: its service account token, its cloud role sessions.

```
# Take the pod out of service; its ReplicaSet launches a replacement
kubectl label pod web-7d9f-x2k -n shop app- quarantine=ir-2026-031
# Deny all traffic to and from pods carrying the quarantine label
kubectl apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: quarantine, namespace: shop}
spec:
  podSelector: {matchLabels: {quarantine: ir-2026-031}}
  policyTypes: [Ingress, Egress]
EOF
# Record state, keep logs, stop new pods landing on the node
kubectl get pod web-7d9f-x2k -n shop -o yaml > pod.yaml
kubectl logs web-7d9f-x2k -n shop --all-containers > logs.txt
kubectl cordon ip-10-0-1-25.ec2.internal
```
*kubectl, defender actions. Removing the app label assumes the ReplicaSet selects on app. The NetworkPolicy does nothing unless the cluster's network plugin enforces policies (on EKS, the VPC CNI's network policy option must be on). Not run here.*

**Serverless.** An AWS Lambda function has no host you can image. Lambda freezes an execution environment between calls and "thaws the environment for reuse", and AWS notes a reset "does not clear the /tmp directory". So a compromised environment can carry state between warm invocations, but you cannot log in to look. Evidence is in: CloudTrail management events such as UpdateFunctionCode and UpdateFunctionConfiguration (new code, new environment variables; AWS notes the logged event name may carry a date and version suffix, such as `UpdateFunctionConfiguration20150331v2`, so match on prefixes); Invoke data events if enabled; the function's CloudWatch log group; and the published code versions. In SCARLETEEL the attacker used GetFunction to download code and read keys from environment variables: both visible in management events.

To stop a function without deleting the evidence, AWS [documents](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html) setting reserved concurrency to 0, which stops the function from processing any events until you remove the limit.

**Autoscaled instances** are covered by lesson 9: detach from the group (or protect from scale-in) before anything else, because a scale-in event terminates an instance with its root volume.

> **warn:** Misconception: "we can investigate the pod later". Restarts, deploys, evictions and autoscaling all destroy local evidence on their own schedule. Ship container logs and audit logs off the cluster continuously, and make "relabel and cordon, then capture" the first move, not "delete and redeploy".

**Quiz:** A compromised pod belongs to a Deployment with 3 replicas. How do you keep it for analysis while the service keeps 3 healthy replicas?
A. Delete the pod and take a snapshot of the replacement
B. Scale the Deployment to 0
C. Change the pod's labels so the ReplicaSet no longer selects it, then isolate it with a NetworkPolicy
D. Restart the node so the pod is preserved on disk

*Answer:* C. Change the pod's labels so the ReplicaSet no longer selects it, then isolate it with a NetworkPolicy. Relabelling removes the pod from its ReplicaSet and from the Service, so a replacement starts automatically and the original keeps running for capture. Deleting or restarting destroys the evidence; scaling to 0 stops the service and kills the pod too.

**Quiz:** Which record would show an attacker who changed a Lambda function's environment variables to add their own API key?
A. An UpdateFunctionConfiguration management event in CloudTrail
B. Only an Invoke data event, if enabled
C. The function's /tmp directory
D. VPC Flow Logs of the function

*Answer:* A. An UpdateFunctionConfiguration management event in CloudTrail. Changing a function's configuration, environment variables included, is a management API call, logged by default (AWS omits the Environment values from the event, so compare published versions to see what was added). Invoke events show calls to the function, not changes to it; /tmp is not reachable by you; flow logs show network flows only.

## Lesson 11: Identity incidents: tokens, consent grants and mailbox rules

Omar in accounts payable typed their password and MFA code into a fake sign-in page on Monday. On Thursday a supplier asks why Omar's mailbox told them to change bank details. There is no malware on Omar's laptop to find. The whole incident happened in the identity provider and in Microsoft 365, and containment means ending sessions and removing what the attacker left behind, not isolating a host.

The example uses Microsoft Entra ID (Microsoft's cloud identity service, formerly Azure AD) and Microsoft 365, the most common case. The same questions apply to Okta or Google Workspace. A separate course, *Microsoft Entra ID and Microsoft 365 security* (not a prerequisite), covers the token internals in depth; here we need only what a responder must act on, and this lesson teaches it in place.

**Three logs answer the first questions.**

- **Entra sign-in logs**: every sign-in, interactive (a person typed credentials) or non-interactive (an app silently refreshed a token), with IP address, location, app, device and MFA result. *When did the attacker first get in, from where?*
- **Entra audit logs**: changes to the directory, such as a new MFA method, a role assignment, or "Consent to application". *What did they change in identity?*
- **The Microsoft 365 Unified Audit Log** (UAL), searched in Microsoft Purview: activity inside Exchange, SharePoint, OneDrive and Teams, such as creating inbox rules. *What did they do with the access?*

Retention decides what you can still answer. [Microsoft lists](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention) 7 days for Entra sign-in and audit logs on the free tier and 30 days on P1 or P2. UAL records under Audit (Standard) are [kept 180 days](https://learn.microsoft.com/en-us/purview/audit-log-retention-policies) (90 days for records before 17 October 2023), and Microsoft notes a UAL entry can take "from 30 minutes up to 24 hours" to appear in search; its newer audit search page says records for Exchange, SharePoint, OneDrive and Teams typically arrive in 60 to 90 minutes, with no guarantee.

**Why resetting the password is not enough.** After sign-in, Entra issues an **access token** (sent to an app; by default it lasts about an hour, Microsoft says) and a **refresh token** (used to get new access tokens without signing in again). A phishing kit that captured the session has both. A password reset stops new sign-ins with the old password, but Microsoft's [emergency guidance](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access) is to disable the account and **revoke sessions** with `Revoke-MgUserSignInSession`, which invalidates the refresh tokens. Access tokens already issued keep working until they expire, except in apps that support **CAE** (continuous access evaluation), which let Entra cut them off early.

Some access survives even that. Microsoft warns that app passwords "aren't automatically revoked when you reset the password". And anything the attacker *created* stays until you remove it.

**Animation: Containing a stolen Microsoft 365 session**
1. Monday: the phishing proxy relays Omar's sign-in and keeps the resulting tokens. The attacker's client now holds a refresh token and an access token.
2. The attacker creates an inbox rule that forwards invoice mail outside and hides replies. This lands in the Unified Audit Log, up to 24 hours later.
3. Thursday: the responder disables Omar's account and revokes Omar's sessions. Refresh tokens stop working; the attacker cannot get new access tokens.
4. But the inbox rule is not a session. It keeps forwarding mail after every reset until someone deletes it, so the responder checks rules, forwarding, MFA methods and app consents.

**Where attackers leave persistence**, following Microsoft's steps for a compromised mailbox:

- **MFA methods and devices**: a new authenticator app registered by the attacker lets them pass MFA after the reset.
- **Application consents**: an **OAuth** consent grant (OAuth is the standard that lets a user grant an app access to their data without giving it their password) gives an attacker-controlled app its own tokens to the mailbox, independent of the password. Look for "Consent to application" in the audit log and check whether `IsAdminConsent` is True, which means tenant-wide access. Remove with `Remove-MgOauth2PermissionGrant` or `Remove-MgServicePrincipalAppRoleAssignment`.
- **Admin roles** newly assigned to the account.
- **Mail forwarding** set on the mailbox (`ForwardingSmtpAddress` non-blank means mail goes to an external address).
- **Inbox rules**, including hidden ones, that forward mail or move it to rarely opened folders. ATT&CK tracks these as T1114.003 Email Forwarding Rule and T1564.008 Email Hiding Rules.

```
# Microsoft Graph and Exchange Online PowerShell, from Microsoft's
# "Responding to a compromised email account" steps. Not run here.
Connect-MgGraph -Scopes "User.ReadWrite.All","User.RevokeSessions.All"
$user = Get-MgUser -Search UserPrincipalName:'omar@corp.example' -ConsistencyLevel Eventual
Update-MgUser -UserId $user.Id -AccountEnabled:$false     # 1. disable
Revoke-MgUserSignInSession -UserId $user.Id                 # 2. revoke refresh tokens

# Exchange: forwarding on the mailbox, then every rule including hidden ones
Get-Mailbox -Identity omar@corp.example | Format-List Forwarding*Address,DeliverTo*
Get-InboxRule -Mailbox omar@corp.example -IncludeHidden |
  Format-List Name,Enabled,RedirectTo,Forward*,Identity
```
*PowerShell. Export rule details to the case file before removing anything.*

> **warn:** Misconception: "we reset the password, so the attacker is out". A reset leaves forwarding rules, registered MFA methods, OAuth consent grants and app passwords in place, and already issued access tokens keep working for up to about an hour in apps without CAE. Disable, revoke, then hunt for each kind of persistence.

**Predict:** The UAL search for New-InboxRule on Omar's mailbox returns nothing for Monday to Thursday, but Get-InboxRule shows a forwarding rule created Monday. How can both be true?

*Answer:* Several ways, and the report should say which was checked: the UAL entry may not have been searchable yet (Microsoft allows up to 24 hours); the rule may have been created through a different interface that logs under another operation name (for example `UpdateInboxRules` when a client such as Outlook changes rules, or `Set-InboxRule`); or auditing for that mailbox action may not have been enabled. The rule object itself, with its creation details, is the evidence that exists. Absence of a log line is not evidence that nothing happened.

**Quiz:** After Omar's account is disabled and Omar's sessions revoked, which attacker foothold is most likely to keep working?
A. The phishing proxy's stolen refresh token
B. A new interactive sign-in with Omar's old password
C. A forwarding rule the attacker created on Omar's mailbox, which keeps sending incoming mail outside
D. The access token, for the next 90 days

*Answer:* C. A forwarding rule the attacker created on Omar's mailbox, which keeps sending incoming mail outside. Revocation invalidates Omar's refresh tokens and disabling blocks new sign-ins. Microsoft notes that disabling sign-in also cuts off an app that reads Omar's data through Omar's consent grant. A mailbox rule is different: it runs on the server whenever mail arrives and keeps forwarding until someone removes it. Access tokens last about an hour, not 90 days.

**Quiz:** Which mailbox setting sends every incoming message to an external address, separately from any inbox rule?
A. ForwardingSmtpAddress
B. DeliverToMailboxAndForward
C. IncludeHidden
D. IsAdminConsent

*Answer:* A. ForwardingSmtpAddress. Microsoft documents that a non-blank ForwardingSmtpAddress forwards mail to an external recipient. DeliverToMailboxAndForward only controls whether a copy also stays in the mailbox; IncludeHidden is a parameter of Get-InboxRule; IsAdminConsent belongs to consent audit records.

## Lesson 12: Uber 2022: from one contractor's login to the cloud consoles

*Logging and detection engineering* used Uber's September 2022 breach to teach correlation rules for MFA fatigue. Here we follow the same intrusion past the login, because it shows how one identity can reach the cloud consoles without touching a single cloud credential directly, and what a cloud responder must do about it.

**What Uber said** (security update, 19 September 2022): a contractor's account was compromised; the attacker had likely bought the contractor's password on the dark web after malware infected the contractor's personal device. Repeated login attempts sent two-factor approval requests until the contractor accepted one. The attacker "then accessed several other employee accounts which ultimately gave the attacker elevated permissions to a number of tools, including G-Suite and Slack". Uber attributed the attack to the group **Lapsus$**, which the US Cyber Safety Review Board (CSRB) later described as a loosely organized, extortion-focused group active from late 2021 into 2022 that included several juveniles.

**How the access spread, from other sources.** The CSRB's review of Lapsus$ lists, among the group's techniques, "privileged credentials embedded in a PowerShell script, stored on a misconfigured network share", citing an analysis of the Uber breach. Contemporary reports filled in the claimed details: GitGuardian (a secrets-detection company) wrote that one script contained credentials for an administrator of Uber's **PAM** (privileged access management) system, Thycotic, and that from there the attacker showed access to AWS, Google Cloud, Google Drive, Slack and other tools. [Ars Technica](https://arstechnica.com/information-technology/2022/09/uber-was-hacked-to-its-core-purportedly-by-an-18-year-old-here-are-the-basics/) reported screenshots showing access to Uber's AWS and G Suite accounts.

These cloud-console details come from the attacker's own screenshots and messages as relayed by researchers and press, not from Uber. Uber said it had "not found that the attacker accessed any customer or user data stored by our cloud providers (e.g. AWS S3)". A responder's report must keep that line between claims and confirmed findings.

**Animation: One identity to many consoles (Uber 2022, as reported)**
1. The entry point: a contractor's identity. Password bought after an infostealer infection; push MFA approved after repeated requests.
2. Inside the network, a PowerShell script on a file share held credentials for an administrator of the PAM vault (as reported by GitGuardian; the CSRB names the technique).
3. A PAM vault stores the credentials for everything privileged. Its administrator can reach each one: cloud consoles, collaboration tools and security tools such as Uber's HackerOne bug bounty console (per GitGuardian).
4. For the cloud responder, every credential the vault held is now suspect, whether or not logs show it used. Uber's response rotated keys to many internal services and forced re-authentication.

**Scoping a breach like this: blast radius.** When an identity, vault or SSO (single sign-on) account falls, the scope is not "what the logs show it touched" but "what it *could* reach". A graph walk over "can reach" relationships (group memberships, SSO app assignments, cloud roles mapped to identity provider (IdP) groups, secrets in vaults) lists everything to check and rotate. The example below is synthetic.

```
# Blast radius of one identity: follow "can reach" edges (synthetic graph).
from collections import deque

CAN_REACH = {
    "contractor (IdP)":    ["VPN", "wiki", "file share"],
    "file share":          ["script with PAM admin password"],
    "script with PAM admin password": ["PAM vault (admin)"],
    "PAM vault (admin)":   ["AWS console", "GCP console", "Slack admin", "build secrets"],
    "AWS console":         ["S3 buckets", "IAM"],
}

def blast_radius(start):
    seen, order, queue = {start}, [], deque([(start, 0)])
    while queue:
        node, hops = queue.popleft()
        order.append((hops, node))
        for nxt in CAN_REACH.get(node, []):
            if nxt not in seen:
                seen.add(nxt)
                queue.append((nxt, hops + 1))
    return order

for hops, node in blast_radius("contractor (IdP)"):
    print(hops, node)
```
*Python, breadth-first search over a synthetic access graph. Run with python3.*

```
0 contractor (IdP)
1 VPN
1 wiki
1 file share
2 script with PAM admin password
3 PAM vault (admin)
4 AWS console
4 GCP console
4 Slack admin
4 build secrets
5 S3 buckets
5 IAM
```
*Output: the hop count is how many steps from the first compromised identity.*

**What Uber did**, in its own words: identified compromised or possibly compromised employee accounts and "either blocked their access to Uber systems or required a password reset"; "disabled many affected or potentially affected internal tools"; "rotated keys (effectively resetting access) to many of our internal services"; "locked down our codebase, preventing any new code changes"; required employees to re-authenticate when tools came back; and added monitoring. Customer-facing services stayed up.

**For the cloud side of such an incident:**

- *Investigate:* CloudTrail `ConsoleLogin` events and IAM Identity Center sign-ins in the window, by which federated identity and from where; Google Admin Activity logs for IAM changes; the PAM vault's own audit log for which secrets were viewed or checked out.
- *Contain:* disable the IdP account and revoke its sessions; for AWS roles reached through SSO, revoke active role sessions (lesson 14); rotate every credential the vault held, starting with cloud administrators.
- *Prevent:* phishing-resistant MFA, or push number matching as an interim step where that is not yet possible, as CISA advised after push-fatigue attacks; no credentials in scripts; PAM administrators as separate, tightly monitored accounts.

> **warn:** Misconception: "the CloudTrail logs show no data access, so the cloud was not affected". If an attacker held a vault administrator account, every stored credential must be treated as exposed. Absence of use in the logs you have narrows the impact; it does not remove the need to rotate.

**Quiz:** A PAM vault administrator account was compromised for three hours. Logs show the attacker viewed 4 of the vault's 300 secrets. What should be rotated?
A. Only the 4 secrets viewed
B. None, if the vault's audit log is complete
C. All 300 secrets, prioritising the 4 viewed and any cloud administrator credentials
D. Only the vault administrator's own password

*Answer:* C. All 300 secrets, prioritising the 4 viewed and any cloud administrator credentials. An administrator could export or reveal secrets in ways the audit trail may not fully capture, and could create persistence. Treat everything reachable as exposed, rotate the confirmed four and the most powerful first, then the rest.

**Quiz:** In your report on an incident like Uber 2022, how should the attacker's screenshots showing an AWS console be described?
A. As confirmed access to customer data in AWS
B. As irrelevant, because screenshots can be faked
C. As proof that S3 data was downloaded
D. As claimed access: evidence that a console session existed, to be confirmed or ruled out against CloudTrail and the IdP's logs

*Answer:* D. As claimed access: evidence that a console session existed, to be confirmed or ruled out against CloudTrail and the IdP's logs. A screenshot is a claim with some weight: it suggests a session existed. The responder checks it against sign-in and API logs and reports what is confirmed separately from what is alleged. Uber, for example, said it had not found access to user data stored with its cloud providers.

## Lesson 13: Snowflake 2024 and SaaS platforms: hunting from the customer's side

*Security operations: alert triage and investigation* showed what Snowflake customers could see in 2024. Now take the responder's seat: Mandiant (Google Cloud's incident response and threat intelligence firm) has just told you that records from your data warehouse are for sale. You have no servers to image and no CloudTrail for this product. What evidence exists, how far back does it go, and what do you do in the first day?

Recall the facts from Mandiant's report on the group it tracks as **UNC5537**: every incident it handled traced to stolen customer credentials, mostly from infostealer malware (some infections dated to November 2020); the affected accounts had no MFA, credentials unrotated for years and no network allow lists. Mandiant and Snowflake notified about 165 potentially exposed organisations. Mandiant found no evidence of a breach of Snowflake's own enterprise environment. In shared-responsibility terms, this was the customer's layer.

**The evidence a SaaS product gives you is whatever it chose to log.** Snowflake exposes views in the `SNOWFLAKE.ACCOUNT_USAGE` schema. Three matter here:

- **LOGIN_HISTORY**: each login attempt with `CLIENT_IP`, `REPORTED_CLIENT_TYPE` (which Snowflake notes "is not authenticated"), `FIRST_AUTHENTICATION_FACTOR`, `SECOND_AUTHENTICATION_FACTOR` (NULL if no MFA was used) and `IS_SUCCESS`. Snowflake documents latency "up to 120 minutes" and retention of 365 days.
- **SESSIONS**: one row per session, including the client environment (application name, OS).
- **QUERY_HISTORY**: every query and command, joined to sessions and logins.

Mandiant's follow-up hunting guide (June 2024) builds its hunts by joining these three, and notes that default retention lets you hunt across the past year.

Snowflake has since closed the main gap: its strong-authentication rollout, enforced per account from August to October 2026, stops human users signing in with a password alone and blocks password sign-in for service users. New password-only rows should now be rare; 2024 history has many.

**What UNC5537 left in those views**, per Mandiant: logins through the web UI, the SnowSQL command line and an attacker utility Mandiant tracks as FROSTBITE, often from Mullvad or Private Internet Access VPN addresses; recon with `SHOW TABLES` and, per the hunting guide, many `SHOW GRANTS` queries to check access before reading; then staging and exfiltration with a fixed pattern: `CREATE TEMPORARY STAGE` (a **stage** is a named location for loading and unloading data files; a temporary one disappears when the session ends), `COPY INTO` the stage with GZIP compression, and `GET` to download the files. Mandiant also published the client application IDs it saw, such as `DBeaver_DBeaverUltimate`, `JDBC 3.13.30` and `SnowSQL 1.2.32`.

The temporary stage is gone, but the queries that created and filled it are still in QUERY_HISTORY. The two hunts below run on a toy copy of the views in SQLite so you can see the logic and its output; in Snowflake you would run them against `SNOWFLAKE.ACCOUNT_USAGE`.

```
-- Toy copies of two ACCOUNT_USAGE views (synthetic rows)
CREATE TABLE login_history (event_timestamp, user_name, client_ip,
  second_authentication_factor, is_success);
CREATE TABLE query_history (start_time, user_name, query_text);
INSERT INTO login_history VALUES
 ('2024-04-02 09:01','ETL_SVC','198.51.100.7',NULL,'YES'),
 ('2024-04-03 09:00','ETL_SVC','198.51.100.7',NULL,'YES'),
 ('2024-04-14 10:04','ETL_SVC','203.0.113.66',NULL,'YES'),
 ('2024-04-14 08:30','ANA','192.0.2.10','DUO','YES');
INSERT INTO query_history VALUES
 ('2024-04-14 10:06','ETL_SVC','SHOW TABLES'),
 ('2024-04-14 10:31','ETL_SVC','CREATE TEMPORARY STAGE crm.public.tmp1'),
 ('2024-04-14 10:33','ETL_SVC','COPY INTO @crm.public.tmp1 FROM (SELECT * FROM crm.public.customers)'),
 ('2024-04-14 10:52','ETL_SVC','GET @crm.public.tmp1 file:///tmp/'),
 ('2024-04-14 11:00','ANA','SELECT count(*) FROM crm.public.customers');
.headers on
-- Hunt 1: password-only logins from an IP this user never used before
SELECT l.event_timestamp, l.user_name, l.client_ip FROM login_history l
WHERE l.is_success = 'YES' AND l.second_authentication_factor IS NULL
  AND NOT EXISTS (SELECT 1 FROM login_history p WHERE p.user_name = l.user_name
    AND p.client_ip = l.client_ip AND p.event_timestamp < l.event_timestamp);
-- Hunt 2: the staging pattern Mandiant described
SELECT start_time, user_name, substr(query_text, 1, 28) AS query
FROM query_history WHERE query_text LIKE 'CREATE TEMP%STAGE%'
   OR query_text LIKE 'COPY INTO @%' OR query_text LIKE 'GET @%';
```
*SQL (SQLite stand-in with synthetic rows). Run with sqlite3 :memory: < hunt.sql*

```
event_timestamp|user_name|client_ip
2024-04-02 09:01|ETL_SVC|198.51.100.7
2024-04-14 10:04|ETL_SVC|203.0.113.66
start_time|user_name|query
2024-04-14 10:31|ETL_SVC|CREATE TEMPORARY STAGE crm.p
2024-04-14 10:33|ETL_SVC|COPY INTO @crm.public.tmp1 F
2024-04-14 10:52|ETL_SVC|GET @crm.public.tmp1 file://
```
*Output. The first login row is a false positive: it is simply the earliest row in the data, so it has no history to compare with.*

**Animation: Hunt 1 row by row: password-only logins from a new IP**
1. Four successful logins. Hunt 1 keeps rows with no second factor whose IP this user never used before.
2. Row 0: ETL_SVC, no MFA, and no earlier rows exist, so the IP is new by default. It is flagged: a false positive caused by the start of the data window.
3. Row 1: same user, same IP (IP-A) as the day before. Not flagged, even though MFA is missing: the hunt looks for change, not for the weakness itself.
4. Row 2: ETL_SVC from IP-B (203.0.113.66), never seen before, password only. Flagged, and the queries that follow from that session staged and downloaded the customers table.
5. Row 3: ANA used a second factor (DUO), so the first condition already excludes it.

**First-day response for a SaaS data platform**, combining Mandiant's guidance with the general method of this course:

1. **Preserve**: export LOGIN_HISTORY, SESSIONS and QUERY_HISTORY for the full retention window now, to your own storage, before anything ages out.
2. **Contain**: disable or reset the affected users, rotate their credentials, enforce MFA, and add a **network policy** (by default Snowflake accepts connections from any device; a network policy's allowed list limits where requests may come from).
3. **Scope**: from the flagged sessions, list every query; the tables in `COPY INTO` and `SELECT` statements are your exposure list.
4. **Look outward**: which laptops held these credentials? Mandiant found infostealer infections on contractor laptops also used for gaming and pirated software, and warns that one such laptop can give access to several organisations.

**The same pattern in other SaaS products.** In August 2025 Google Threat Intelligence [described](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift) UNC6395 using stolen OAuth tokens of the Salesloft Drift integration to export data from many companies' Salesforce instances, then searching the stolen records for AWS keys (`AKIA`), passwords and Snowflake tokens. Salesloft and Salesforce revoked all of the Drift app's access and refresh tokens on 20 August 2025. Google's advice to customers: review the integration's authentication activity and Salesforce's query logs, search your own SaaS data for secrets, and rotate whatever is found. A third-party app's token is an identity; it needs the same logging, scoping and revocation as a user.

> **warn:** Misconception: "the vendor was not breached, so this is the vendor's problem". In both Snowflake 2024 and Salesloft Drift 2025, the evidence, the containment levers (users, network policies, tokens, secrets) and the exposure decision sat with each customer.

**Quiz:** Your Snowflake QUERY_HISTORY shows `CREATE TEMPORARY STAGE`, then `COPY INTO @stage` from the customers table, then `GET @stage` from a session that logged in without MFA from a new IP. The stage no longer exists. What can you conclude?
A. Nothing, because the stage was deleted with the evidence
B. The customers table was very likely staged and downloaded; scope the exposure to it and to anything else that session queried
C. Only that someone ran a backup
D. That Snowflake itself was breached

*Answer:* B. The customers table was very likely staged and downloaded; scope the exposure to it and to anything else that session queried. A temporary stage disappears when its session ends, but the commands that created, filled and downloaded it remain in query history. Together with the new-IP, password-only login, that is the exfiltration pattern Mandiant described.

**Quiz:** Why does Hunt 1 flag the very first login in the data even though it was legitimate?
A. Because the service account had no MFA
B. Because 198.51.100.7 is on a threat list
C. Because the hunt compares with earlier rows, and the first row in the window has no history, so every IP looks new
D. Because SQLite handles NULL differently from Snowflake

*Answer:* C. Because the hunt compares with earlier rows, and the first row in the window has no history, so every IP looks new. "Never seen before" is relative to the data you have. At the start of the retention window everything is new, so baselines need a warm-up period or a separate list of known addresses.

## Lesson 14: Containing without breaking production, and a cloud IR runbook

The stolen credentials belong to the role your checkout service runs as. Revoke every session of that role and checkout fails for every customer until the service refreshes its credentials. Leave them and the attacker keeps reading your data. Cloud containment is mostly this trade-off, made under time pressure, with the attacker using the same identities as production.

AWS's Security Incident Response Guide sorts containment into three kinds, and naming them helps you pick the least disruptive one that works:

- **Source containment**: filter where requests may come *from*: security group rules, bucket policies that allow only your VPC endpoint or addresses, WAF IP sets.
- **Technique and access containment**: limit *what identities can do*: remove permissions, deactivate or delete access keys, revoke temporary credentials.
- **Destination containment**: cut off the *target*: network ACLs, shutdown, an isolation VPC, detaching from autoscaling and load balancers.

**Revoking sessions precisely.** *Cloud security and IAM* showed the console's "Revoke active sessions", which attaches a policy denying every session of the role issued before that moment. The mechanism is the condition key `aws:TokenIssueTime`, "the exact time at which the temporary security credentials were created", which AWS says is present only in requests signed with temporary credentials. The model below shows what that does to an attacker and to production.

```
{
  "Version": "2012-10-17",
  "Statement": {
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {"DateLessThan": {"aws:TokenIssueTime": "2026-03-04T02:40:00Z"}}
  }
}
```
*Inline policy on the role, shape from AWS's revoke-sessions documentation.*

```
from datetime import datetime, timezone
UTC = timezone.utc

# Deny every session of this role issued before the cut-off (aws:TokenIssueTime)
CUTOFF = datetime(2026, 3, 4, 2, 40, tzinfo=UTC)

def decide(session):
    if session["issued"] < CUTOFF:
        return "DENY  (issued before cut-off)"
    return "allow (normal policy evaluation)"

sessions = [
    {"who": "attacker copy of app session", "issued": datetime(2026, 3, 4, 2, 5, tzinfo=UTC)},
    {"who": "app, same session",            "issued": datetime(2026, 3, 4, 2, 5, tzinfo=UTC)},
    {"who": "app, refreshed at 02:41",      "issued": datetime(2026, 3, 4, 2, 41, tzinfo=UTC)},
]
for s in sessions:
    print(f"{s['who']:30} {decide(s)}")
```
*Python model of that Deny condition. Run with python3.*

```
attacker copy of app session   DENY  (issued before cut-off)
app, same session              DENY  (issued before cut-off)
app, refreshed at 02:41        allow (normal policy evaluation)
```
*Output*

Two consequences follow. **Production blips**: the legitimate service is denied too until it gets fresh credentials, which for an instance role can mean waiting for its next scheduled rotation, so pick a moment and agree in advance that the owners restart the service right after the revocation. **The attacker may simply refresh too**: if they still have code running on the instance, they fetch new credentials from the metadata service after the cut-off, and the revocation achieved nothing. So contain the *source* in the same window: patch or isolate the workload, require IMDSv2, rotate the role's trust if needed. Against copied instance credentials, AWS also documents the condition keys `aws:Ec2InstanceSourceVpc` and `aws:Ec2InstanceSourcePrivateIPv4`, which let a policy deny an instance role's credentials used from outside that instance's network without breaking the instance itself.

The same logic applies to IAM users. AWS's guide notes there is no console button to revoke temporary credentials an IAM user created from its long-term key; you attach the same `aws:TokenIssueTime` deny to the user, or delete and recreate the user. Deactivating an access key can be undone; deleting it cannot, so deactivate first, delete after the investigation.

**Animation: A coordinated containment window (minutes after the decision)**
1. Minutes 0 to 10, preserve before anyone acts: export logs, snapshot volumes, capture memory (lessons 9 and 10). The attacker is still active and unaware.
2. Minute 10, all at once: close the source (isolate the workload, IMDSv2), revoke the role's sessions, deactivate stolen keys. Doing them together avoids tipping off the attacker one step at a time.
3. Minutes 10 onward: production sees denied calls until it gets new credentials, which can mean waiting for the next scheduled rotation unless the owners restart it. The owners were warned and restart it at once; the outage is planned. The attacker's retries with the old credentials fail.
4. Minutes 13 onward: hunt for persistence (new users, keys, roles, trust policy edits, Lambda changes, shared snapshots) with the lesson 7 rules, and watch for the attacker's next attempt.

**A cloud IR runbook, all lessons in one list.**

1. **Before**: organization trail and aggregated sinks into a separate log account, long retention, data events and resource logs for sensitive stores, EKS audit logs, SaaS audit exports; GuardDuty, Defender for Cloud or SCC on; responder roles provisioned with least privilege "in advance", as AWS advises, and tested; a forensics account; customer managed KMS keys so snapshots can be shared; rehearsed playbooks.
2. **Detect and scope**: walk identity chains back to their origin (lesson 2), list what each credential could reach, note which logs were off.
3. **Preserve**: logs, snapshots, memory, Kubernetes and SaaS records, before the platform deletes them.
4. **Contain**: source, then access, then destination, in one coordinated window; identity incidents also revoke sessions and remove consents, rules and MFA methods.
5. **Eradicate and recover**: remove every persistence item, rotate everything exposed, rebuild workloads from known-good images.
6. **Report**: separate confirmed findings from claims and from what missing logs prevent you from knowing.

**Practise legally.** Only test cloud accounts and tenants you own or have written permission to test, and use a separate, empty account so mistakes cost nothing real.

- [flAWS 2](http://flaws2.cloud/) by Scott Piper: its Defender path gives you "logs of a previous successful attack" to investigate as an incident responder.
- [Stratus Red Team](https://stratus-red-team.cloud/) by Datadog: "detonate offensive attack techniques against a live cloud environment" (yours), mapped to ATT&CK, such as stopping a trail or sharing an EBS snapshot. Run one, then check whether your lesson 7 rules fired.
- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat), Rhino Security Labs' "Vulnerable by Design" AWS deployment tool: attack your own lab, then reconstruct it from CloudTrail.
- Cloud and Microsoft 365 investigation scenarios on [Blue Team Labs Online](https://blueteamlabs.online/) and [CyberDefenders](https://cyberdefenders.org/); check each platform's free tier.

> **key:** Contain in one coordinated window: close the source, revoke sessions and keys, cut the destination if needed, with production owners ready for the blip. Revocation without closing the source lets the attacker fetch fresh credentials; closing the source without revocation leaves stolen ones working.

**Quiz:** You revoke all sessions of an EC2 instance's role, but the attacker still has a web shell on that instance. What happens next?
A. The attacker is locked out for good, because revocation is permanent
B. The attacker's code fetches new role credentials from the metadata service, issued after the cut-off, and carries on
C. The instance can no longer get any credentials until AWS support resets it
D. The attacker can only read, not write

*Answer:* B. The attacker's code fetches new role credentials from the metadata service, issued after the cut-off, and carries on. The TokenIssueTime deny only blocks sessions issued before the cut-off. The instance keeps receiving fresh credentials at each rotation, and so does any code running on it. Isolate or rebuild the workload in the same window as the revocation.

**Quiz:** An attacker used an IAM user's leaked long-term key to create temporary credentials with GetSessionToken. Which action stops those temporary credentials?
A. Deleting the S3 bucket they read from
B. Rotating the role's trust policy
C. Nothing; temporary credentials cannot be stopped before they expire
D. Attaching an inline policy to the user that denies requests whose aws:TokenIssueTime is before now (or deleting and recreating the user), and deactivating the key

*Answer:* D. Attaching an inline policy to the user that denies requests whose aws:TokenIssueTime is before now (or deleting and recreating the user), and deactivating the key. AWS's guide says there is no console option for revoking an IAM user's temporary credentials; the TokenIssueTime deny on the user, or deleting and recreating the user, does it. Deactivating the key stops new ones. The user is not a role, so trust policies do not apply.

## Sources

- [Sysdig: SCARLETEEL, Terraform, Kubernetes and AWS for data theft (Feb 2023)](https://www.sysdig.com/blog/cloud-breach-terraform-data-theft)
- [Sysdig: SCARLETEEL 2.0 (Jul 2023)](https://www.sysdig.com/blog/scarleteel-2-0)
- [Mandiant: UNC5537 targets Snowflake customer instances (2024)](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion/)
- [Mandiant: Snowflake threat hunting guide (PDF, Jun 2024)](https://services.google.com/fh/files/misc/snowflake-threat-hunting-guide.pdf)
- [Snowflake: LOGIN_HISTORY view](https://docs.snowflake.com/en/sql-reference/account-usage/login_history)
- [Capital One: 2019 cyber incident, what happened](https://www.capitalone.com/digital/facts2019/)
- [Novaes Neto, Madnick et al. (MIT CISL): A case study of the Capital One data breach](https://web.mit.edu/smadnick/www/wp/2020-16.pdf)
- [Uber: Security update, September 2022 (archived)](https://web.archive.org/web/2022/https://www.uber.com/newsroom/security-update/)
- [Cyber Safety Review Board: Review of the attacks associated with Lapsus$ (2023)](https://www.cisa.gov/sites/default/files/2023-08/CSRB_Lapsus%24_508c.pdf)
- [GitGuardian: Uber breach 2022](https://blog.gitguardian.com/uber-breach-2022/)
- [AWS: CloudTrail userIdentity element](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html)
- [AWS: Logging data events with CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [AWS: VPC Flow Logs limitations](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-limitations.html)
- [AWS: Security group connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html)
- [AWS Security Incident Response Guide: Collect relevant artifacts](https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/collect-relevant-artifacts.html)
- [AWS IAM: Revoke IAM role temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html)
- [Amazon GuardDuty: Finding format](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-format.html)
- [Amazon GuardDuty: Extended Threat Detection](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-extended-threat-detection.html)
- [Microsoft: Azure activity log](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log)
- [Google Cloud: Cloud Audit Logs overview](https://cloud.google.com/logging/docs/audit)
- [Microsoft: Responding to a compromised email account](https://learn.microsoft.com/en-us/defender-office-365/responding-to-a-compromised-email-account)
- [Microsoft: Detect and remediate illicit consent grants](https://learn.microsoft.com/en-us/defender-office-365/detect-and-remediate-illicit-consent-grants)
- [Kubernetes: Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [MITRE ATT&CK T1685.002: Disable or Modify Cloud Log](https://attack.mitre.org/techniques/T1685/002/)
