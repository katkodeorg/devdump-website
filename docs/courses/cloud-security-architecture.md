# Cloud security architecture: guardrails, serverless, attack paths

Design cloud estates that survive one stolen credential: landing zones, SCPs, RCPs and data perimeters, Azure and Google guardrails, IAM escalation paths, confused deputies, serverless and workforce access.

Security · Advanced · 13 lessons · about 175 minutes · https://devdump.katkode.com/courses/cloud-security-architecture

Why it matters: AWS appears in 45% of postings, cloud security in 8 of 10 cloud-role ads asks for multi-account and IAM path reasoning; CCSP (all six domains), AWS Security Specialty and AZ-500. Existing cloud-security-iam is the single Core course.

Prerequisites: [Cloud security and IAM](https://devdump.katkode.com/courses/cloud-security-iam.md), [Container and Kubernetes security](https://devdump.katkode.com/courses/container-kubernetes-security.md)

## What you will learn

- Design an AWS landing zone whose accounts, OUs and locked backups contain the blast radius of one stolen credential
- Predict how SCPs combine down an organization tree and write deny-list guardrails with tested exemptions
- Build a data perimeter with RCPs, SCPs and endpoint policies, and map it to Azure Policy and Google organization policy
- Classify IAM privilege escalation paths, find them with graph tools and remove the cheapest edge
- Explain the confused deputy and fix cross-account and cross-service trust with external IDs and source conditions
- Secure serverless functions against event injection, over-broad execution roles and secrets in configuration
- Replace long-lived human credentials with Identity Center, phishing-resistant MFA, PIM and tested break-glass access
- Trace equivalent escalation routes in Azure and Google Cloud and prioritise CNAPP findings by attack path

## Lesson 1: Code Spaces 2014: why one account is one blast radius

On Tuesday 17 June 2014, Code Spaces, a company that hosted Git and Subversion code repositories for its customers on AWS, came under a DDoS attack (distributed denial of service: many machines flooding a server at once). The company said this happened often and was normally handled quietly. This time, someone also had access to its Amazon EC2 control panel and left messages asking to be contacted. The contact turned into an extortion demand: pay a large fee and the attack stops.

When staff changed passwords to take the panel back, the intruder "had already created a number of backup logins to the panel" and began deleting things. By the time Code Spaces regained control, in the company's words, the intruder had "removed all EBS snapshots, S3 buckets, all AMI's, some EBS instances and several machine instances".

Three of those names need a gloss. **EBS** (Elastic Block Store) volumes are the virtual disks attached to EC2 servers, and an **EBS snapshot** is a point-in-time copy of one, the usual way to back them up. An **AMI** (Amazon Machine Image) is the template a server is launched from.

The company's summary: "most of our data, backups, machine configurations and offsite backups were either partially or completely deleted", over about 12 hours. Its statement ended by saying Code Spaces would not be able to operate beyond that point and would cease trading.

The intruder never needed to break into a single server: the company said no machine access had been achieved. One console login was enough, because the production data and every copy of it sat behind the same login, in one AWS account.

**Animation: One login, one account, every copy of the data**
1. Code Spaces kept servers, disks, snapshots, images and backups in one AWS account. Every one of them is managed through the same control plane.
2. The intruder holds a console login. Before staff react, they create extra logins, so changing one password does not lock them out.
3. Deletion is an ordinary API call. Snapshots, buckets, images and instances go in the same session, because one identity could reach all of them.
4. The redesign: copies go to a separate backup account into a locked vault. The workload account can send copies but holds no identity that can delete them.
5. The same stolen login now fails at the backup account: it is not an identity there, and a compliance-mode lock refuses early deletion even to that account's root user.

**Blast radius** is engineers' name for this: how far the damage from one failure or one stolen credential can spread. In the Code Spaces design, the blast radius of one console login was the whole company.

Cloud security architecture is the discipline of deciding, before anything goes wrong, where those radii end. You already know the parts from the cloud security and IAM course: accounts, policies, roles and logs. This course is about arranging them so that the failure of any single part is survivable. It asks three questions, and the lessons follow them:

1. **Where are the walls?** Accounts and organizations (lessons 1 and 2).
2. **What can nobody do, even an administrator?** Guardrails: SCPs, RCPs, data perimeters, Azure Policy and Google organization policies (lessons 3 to 5).
3. **Who can become whom?** Privilege escalation paths, cross-account trust, serverless functions and human access (lessons 6 to 10), then Azure and Google Cloud in depth and posture tooling (lessons 11 to 13).

> **key:** Design as if any one credential will be stolen tomorrow. The test of an architecture is not "can an attacker get in?" but "what can one stolen login destroy or read?" Keep the data and its last good copy behind different identities, in different accounts.

**What the fix looks like today.** AWS Backup can copy backups into a vault in a different account (cross-account backup). On top of that, **AWS Backup Vault Lock** gives a vault **WORM** storage (write-once, read-many: data can be added but not changed or removed). In AWS's words, in a locked vault, "if any user (including the root user) attempts to delete a backup or change the lifecycle properties", AWS Backup denies the operation.

Vault Lock has two modes. In **governance mode**, users with enough IAM permissions can remove the lock. In **compliance mode**, there is a cooling-off period (AWS enforces at least 72 hours), and once the lock date passes, the vault and its lock "cannot be changed or deleted by any user or by AWS"; backups stay until their retention ends. That is exactly the property Code Spaces lacked: a copy that no login, however powerful, can delete early.

```
# Run in the BACKUP account, not the workload account.
# Lock the vault in compliance mode: changeable for 3 days, then immutable.
aws backup put-backup-vault-lock-configuration \
    --backup-vault-name org-backups \
    --min-retention-days 35 \
    --max-retention-days 365 \
    --changeable-for-days 3
```
*Setting --changeable-for-days is what puts the lock in compliance mode; AWS requires 3 or more because of the 72-hour cooling-off period. Test retention values first: after the lock date they cannot be changed.*

**Defender view.**

- *Prevent:* MFA on every console login, no long-lived administrator keys, workloads and backups in separate accounts, a compliance-mode vault for the last good copy.
- *Detect:* in CloudTrail (the AWS audit log), watch for new users and login profiles (`CreateUser`, `CreateLoginProfile`, `CreateAccessKey`) followed by bursts of destructive calls such as `DeleteSnapshot`, `DeleteBucket` or `DeregisterImage`. The Code Spaces intruder's first move, creating backup logins, is exactly the persistence pattern from the leaked-key response lesson of the cloud security and IAM course.
- *Respond:* contain from an identity the attacker cannot reach (a break-glass role in another account, lesson 10), and restore from the vault they cannot touch.

**Quiz:** Which single change would most likely have preserved Code Spaces' customer data?
A. Copies of backups in a separate account, in a vault locked in compliance mode
B. Stronger DDoS protection in front of the servers
C. More EC2 instances spread across Regions in the same account
D. Changing the console password faster once the intruder was noticed

*Answer:* A. Copies of backups in a separate account, in a vault locked in compliance mode. The loss came from one identity being able to delete everything, including backups. A copy in another account, locked against early deletion, survives any login in the workload account. Regions in the same account are reachable by the same account's logins; faster password changes failed because the intruder had already made extra logins.

**Quiz:** A backup vault is locked in compliance mode and its lock date has passed. An administrator signed in as that account's root user tries to delete a backup that is still inside its retention period. What happens?
A. The deletion succeeds, because root bypasses all IAM policy
B. The deletion succeeds only if MFA is used
C. AWS Backup denies it; not even the root user or AWS can remove the lock or delete early
D. The deletion is queued until the 72-hour cooling-off period ends

*Answer:* C. AWS Backup denies it; not even the root user or AWS can remove the lock or delete early. AWS's documentation says AWS Backup denies deletion attempts by any user, including the root user, and that after the grace time a compliance-mode lock cannot be changed or deleted by any user or by AWS. The 72-hour cooling-off happens before the lock date, not after.

## Lesson 2: Landing zones: an account layout that contains failure

Picture a 40-person company that has run everything in one AWS account for three years. The new security engineer is asked to "fix the account structure". Where do the logs go? Which account runs the security tools? Where do developers experiment? Who may touch the account that pays the bill?

The answer has a name. The documentation of AWS Control Tower (AWS's service for setting up and governing a multi-account environment) defines a **landing zone** as "a well-architected, multi-account environment that's based on security and compliance best practices": the container that holds all your organizational units (OUs, folders of accounts), accounts, users and resources. Recall from the cloud security and IAM course that **AWS Organizations** groups accounts under one management account and that SCPs attach to OUs. A landing zone is the decision about which OUs and accounts to create, and what each may do.

AWS's whitepaper *Organizing Your AWS Environment Using Multiple Accounts* recommends a set of OUs and says you might not need all of them at first:

- **Foundational OUs**, owned by a central platform team: the **Security OU** and the **Infrastructure OU** (shared networking and other common services).
- **Workloads OU**: the business applications, usually split into production and non-production.
- **Sandbox OU**: experimentation, with limited access to internal networks.
- **Procedural OUs**, such as **Suspended** (accounts frozen for security or policy reasons), **Policy Staging** (to test new organization policies before they spread), Exceptions, Transitional and Deployments.

The whitepaper's reasoning is blast radius again: the isolation of an account means a misconfiguration or malicious activity in one account "can be contained and prevented from impacting workloads in other accounts".

Two accounts in the Security OU do most of the security work (AWS Control Tower created both automatically up to landing zone version 3.3; version 4.0 lets you define your own structure):

- **Log Archive**: "a consolidation point for log data" from every account: CloudTrail API logs, change records from AWS Config (the service that records every configuration change) and other security-relevant logs. Teams in each account read their own logs short term; the authoritative copy lives here, where workload administrators cannot delete it.
- **Security Tooling** (also called **Audit**): the home of the security services. The organization makes this account the **delegated administrator** (a member account allowed to run a service for the whole organization) for Security Hub CSPM (posture checks), GuardDuty (threat detection), Macie (finds sensitive data in S3), Inspector (vulnerability scanning), Detective (investigation) and IAM Access Analyzer, so findings from every account arrive here, and it gets view-only access into all accounts for investigations.

**Animation: A small landing zone, and where failure stops**
1. The organization root has four OUs. Each account is its own security boundary; the management account sits beside the tree, not inside an OU.
2. Every account sends CloudTrail and Config logs to Log Archive. Workload administrators can write logs there but cannot delete the archive.
3. A developer's key in the Sandbox is stolen. The thief controls one experimental account; Prod, Network and the logs are other accounts with no trust toward it.
4. The management account is the exception: SCPs do not restrict its users and roles. Keep it empty of workloads and give very few people access.

**The management account is special, so keep it boring.** AWS Organizations' best practices say to use it "only for tasks that require the management account", to avoid deploying workloads there, and to limit access to the few admins who change the organization. The reason is stated plainly: SCPs "do not work to restrict any users or roles in the management account". Control Tower's documentation says the same about its controls: the root user and administrators in the management account "can perform work that controls would otherwise deny", on purpose, so the account can never lock itself out.

So the most powerful account is also the one your guardrails cannot reach. Delegated administration exists to keep daily work out of it: security tools run from Security Tooling, not from the management account.

```
# From the management account: build the OU skeleton once
aws organizations create-organizational-unit --parent-id r-a1b2 --name Security
aws organizations create-organizational-unit --parent-id r-a1b2 --name Infrastructure
aws organizations create-organizational-unit --parent-id r-a1b2 --name Workloads
aws organizations create-organizational-unit --parent-id r-a1b2 --name Sandbox

# Make the Security Tooling account (here 222233334444) the GuardDuty
# administrator for the whole organization, so findings land there
aws guardduty enable-organization-admin-account --admin-account-id 222233334444
```
*IDs are placeholders. In practice teams create this skeleton with AWS Control Tower or infrastructure as code rather than by hand, so the layout itself is reviewed and versioned.*

**The other clouds use the same shape.** Microsoft's Cloud Adoption Framework describes an **Azure landing zone** as two parts: a **platform landing zone** ("the centralized foundation that establishes governance, security, and shared resources") and **workload landing zones** where application teams deploy "within the guardrails of the platform landing zone". Its reference architecture puts security and management, identity and connectivity in their own subscriptions, under management groups (you met management groups and subscriptions in the cloud security and IAM course).

In **Google Cloud** the organization resource sits on top, folders play the role of OUs, and projects are the isolation unit. Organization policies set on a folder are inherited by every project below it, as lesson 5 shows.

> **warn:** Common mistake: "our security tooling runs in the management account because it can see everything there." That puts your most targeted tools in the one account no SCP protects. Delegate administration to a Security Tooling account and keep the management account for organization tasks only.

**Quiz:** Where should the organization's authoritative CloudTrail logs be stored?
A. In each workload account, so its admins can manage them
B. In a Log Archive account in the Security OU, which workload administrators cannot change
C. In the management account, which SCPs cannot restrict
D. In the Sandbox account, where storage is cheapest

*Answer:* B. In a Log Archive account in the Security OU, which workload administrators cannot change. AWS's whitepaper describes the Log Archive account as the consolidation point for every account's logs. Logs in the account they describe can be deleted by whoever compromises that account; the management account should hold no workloads or data.

**Quiz:** A platform engineer wants to run a small automation Lambda in the management account because it already has broad permissions. What is the main security problem?
A. Lambda functions cannot run in a management account
B. The function would be billed twice
C. Delegated administrators would lose access to GuardDuty
D. SCPs do not restrict users and roles in the management account, so a bug or stolen credential there escapes every guardrail

*Answer:* D. SCPs do not restrict users and roles in the management account, so a bug or stolen credential there escapes every guardrail. AWS's best practices keep workloads out of the management account precisely because SCPs do not apply to it. Anything running there with broad permissions is a path around every organization guardrail.

## Lesson 3: Service control policies in depth: inheritance and exemptions

Think of an office tower with a guard at the street door, another at the floor lobby and a lock on each suite. To reach a suite you need a yes at every door on the way, and a single "no entry" sign at any door stops you. A **service control policy** (SCP: an organization policy that sets the most an account's users and roles may do) works the same way along the path from the organization root, through each OU, down to the account.

You met SCPs in the cloud security and IAM course as an upper limit that grants nothing. This lesson is about how several of them combine, how to write ones that do not break production, and how to exempt the few identities that must step over them.

AWS's evaluation rules for SCPs, from the Organizations user guide:

1. **An Allow is needed at every level.** For an action to be permitted in Account B, "a SCP that allows the permission or service should be attached to Root, the Production OU, and to Account B itself." A level with no matching Allow denies it.
2. **A Deny at any level wins** for everything beneath that level.
3. **FullAWSAccess** is an AWS managed SCP that allows everything; AWS attaches it to every root, OU and account when SCPs are enabled. If it is removed and nothing replaces it at some level, everything below that level is blocked.

This gives two strategies. A **deny list** keeps FullAWSAccess everywhere and adds Deny statements for what must never happen; AWS's published examples use this style. An **allow list** replaces FullAWSAccess with policies naming only the services you use, so new services stay off until approved, at the cost of more maintenance.

**Animation: A simplified SCP evaluator walking one path**
1. The path has three levels. Root keeps FullAWSAccess; the Prod OU allows everything but denies creating IAM users; the account allows only S3 and IAM.
2. s3:GetObject: no Deny matches at any level, and each level has an Allow that matches (`*`, `*`, `s3:*`). It passes the SCPs.
3. iam:CreateUser: Root allows it, but the Prod OU has an explicit Deny. Every account in that OU is blocked, whatever the account-level SCP says.
4. ec2:RunInstances: nothing denies it, but the account-level SCP allows only `s3:*` and `iam:*`. No Allow at that level means deny.

The evaluator is a teaching model, not AWS's code: real evaluation checks for explicit denies across all policies first, matches action names case-insensitively, evaluates conditions, and only then combines the result with identity and resource policies. Passing the SCPs only means the action is not ruled out; something must still grant it.

**Predict:** A team attaches an SCP to the organization root that contains only a Deny for `organizations:LeaveOrganization`, and in the same change detaches FullAWSAccess from the root to "keep things tidy". What happens to the member accounts?

*Answer:* Everything stops. AWS's documentation walks through exactly this case: when the root has only a Deny statement and no Allow, member accounts lose all access, because SCPs need an explicit Allow at every level in the path. A deny-only SCP must sit alongside FullAWSAccess (or another Allow), never replace it. This is why AWS recommends testing SCPs in a separate OU first.

**Exemptions without a Principal element.** SCPs do not support `Principal` or `NotPrincipal`; they apply to every user and role in the affected accounts, including the root user, but not to service-linked roles. To let one platform role step over a guardrail, put the exemption in a condition on the global key `aws:PrincipalArn` (the ARN of the role or user making the call). AWS's own example SCPs do exactly this with an `ArnNotLike` test.

Common guardrails in AWS's published examples: deny actions outside approved Regions (with a list of global services left out), deny member accounts leaving the organization, deny changes to security services and logging, deny creating IAM users, access keys and login profiles, and deny changes to platform-owned roles. The second code block below protects the roles your platform team relies on, so an account administrator cannot edit them to escalate.

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOutsideApprovedRegions",
    "Effect": "Deny",
    "NotAction": ["iam:*", "organizations:*", "sts:*", "support:*",
                  "route53:*", "cloudfront:*", "kms:*"],
    "Resource": "*",
    "Condition": {
      "StringNotEquals": {"aws:RequestedRegion": ["eu-west-1", "eu-central-1"]},
      "ArnNotLike": {"aws:PrincipalArn": "arn:aws:iam::*:role/BreakGlassAdmin"}
    }
  }]
}
```
*Simplified from AWS's region-control example, which exempts a longer list of global services. NotAction means: deny every action except these. The two conditions are ANDed, so the break-glass role is never denied.*

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ProtectPlatformRoles",
    "Effect": "Deny",
    "Action": ["iam:AttachRolePolicy", "iam:DetachRolePolicy",
               "iam:PutRolePolicy", "iam:DeleteRolePolicy",
               "iam:UpdateAssumeRolePolicy", "iam:UpdateRole",
               "iam:PutRolePermissionsBoundary",
               "iam:DeleteRolePermissionsBoundary",
               "iam:DeleteRole", "iam:TagRole", "iam:UntagRole",
               "sts:AssumeRole"],
    "Resource": "arn:aws:iam::*:role/platform-*",
    "Condition": {
      "ArnNotLike": {"aws:PrincipalArn": "arn:aws:iam::*:role/platform-pipeline"}
    }
  }]
}
```
*Simplified from AWS's example that denies modifications to specific IAM roles. Only the pipeline role may change, tag or assume roles named platform-*; an account administrator cannot.*

**Rolling out without breaking production.** AWS's examples come with a warning: do not attach SCPs "without thoroughly testing the impact", ideally first in a separate organization or a Policy Staging OU. Use the service last accessed data in IAM to see which services accounts actually use before writing an allow list.

**Defender view.** An SCP denial appears in the caller's error message: AWS documents the form "is not authorized to perform: codecommit:ListRepositories with an explicit deny in a service control policy", and "because no service control policy allows" for the implicit case. In CloudTrail these are failed calls with an AccessDenied error code. A burst of SCP denials from one role is worth a look: it is either a broken deployment or someone probing what the guardrails block.

> **key:** SCPs combine by intersection down the tree: an Allow is needed at every level, and a Deny at any level wins. Prefer deny-list SCPs on top of FullAWSAccess, exempt only named platform or break-glass roles through `aws:PrincipalArn`, and test every change in a staging OU first.

**Quiz:** The Root and the Workloads OU keep FullAWSAccess. The Test OU under Workloads has FullAWSAccess plus a Deny on `ec2:*`. Account D is in the Test OU and has FullAWSAccess attached directly. Can a role in Account D call `ec2:RunInstances` if its identity policy allows it?
A. Yes, because Account D's own SCP allows everything
B. Yes, because SCPs never apply to EC2
C. No, because the Deny attached to the Test OU applies to every account below it
D. No, because the role also needs an Allow in the management account

*Answer:* C. No, because the Deny attached to the Test OU applies to every account below it. This is AWS's layered-deny scenario: a Deny at any level of the path applies to all accounts beneath it, and an Allow lower down cannot override it.

**Quiz:** You need every role in member accounts to be blocked from disabling GuardDuty, except the security team's automation role. Which SCP technique fits?
A. A Deny statement with an ArnNotLike condition on aws:PrincipalArn naming the automation role
B. A Deny with "Principal" set to everything except the automation role
C. Removing FullAWSAccess from the Security OU
D. An Allow statement listing only the automation role

*Answer:* A. A Deny statement with an ArnNotLike condition on aws:PrincipalArn naming the automation role. SCPs do not support Principal or NotPrincipal, so exemptions go in a condition on aws:PrincipalArn, which is how AWS's own example SCPs exempt privileged roles. An SCP Allow cannot name principals and grants nothing.

## Lesson 4: Resource control policies and the data perimeter

SCPs limit what **your** identities can do. They say nothing about strangers. Suppose a developer in your Prod account writes a bucket policy that, by mistake, grants read access to an account outside your company. The stranger's request is checked against their own account's SCPs, not yours. Your SCPs never run.

A **resource control policy** (RCP) closes that gap. AWS introduced RCPs as the resource-side twin of SCPs: "Use an SCP when you need to limit permissions of IAM principals within your organization's member accounts. Use an RCP when you need to restrict IAM principals that are external to your organization accounts making requests to access resources within your organization's member accounts."

How RCPs behave, from the AWS Organizations guide:

- Like SCPs, an RCP **grants nothing**; effective access is the intersection of the RCPs, the SCPs and the identity or resource policies.
- An RCP applies to resources in member accounts **whoever** the caller is, including root users and principals from other organizations.
- You can only write `Deny` statements, with `"Principal": "*"`, and narrow them with conditions. An AWS managed policy, **RCPFullAWSAccess**, is attached everywhere and cannot be detached, so existing access keeps working until you add a Deny.
- RCPs do not apply to the management account's resources, to service-linked roles, or to AWS managed KMS keys.
- They cover a list of services that keeps growing, including S3, STS (so they can guard role trust), KMS, SQS and Secrets Manager.

**The data perimeter.** AWS describes a **data perimeter** as "a set of preventive controls" that help ensure "only your trusted identities access your trusted resources from expected networks". Three perimeters, each enforced from two sides:

- **Identity perimeter**: only trusted identities can access my resources (an RCP on resources), and only trusted identities are allowed from my network (VPC endpoint policies).
- **Resource perimeter**: my identities can access only trusted resources (an SCP using `aws:ResourceOrgID`), and only trusted resources can be reached from my network (VPC endpoint policies).
- **Network perimeter**: my identities can act only from expected networks (an SCP), and my resources can be accessed only from expected networks (an RCP).

"Trusted" is defined by you: principals and resources in your organization, plus AWS services acting for you and named partners. You built one piece of this in the cloud security and IAM course: the SCP that stopped stolen instance credentials working outside their VPC is a network perimeter control.

**Animation: Which policy type enforces which perimeter (1 = default control)**
1. Rows are the three perimeters, columns the policy type that carries the control. Each perimeter is enforced from two sides; AWS's default examples follow this grid.
2. Identity perimeter: an RCP on your resources rejects callers from outside the organization, and VPC endpoint policies reject outside identities on your networks.
3. Resource perimeter: an SCP stops your identities using resources outside your organization (such as a stranger's bucket for exfiltration), backed by endpoint policies.
4. Network perimeter: an SCP limits where your identities may call from, and an RCP limits where your resources may be reached from.

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "EnforceOrgIdentities",
    "Effect": "Deny",
    "Principal": "*",
    "Action": ["s3:*", "sqs:*", "kms:*", "secretsmanager:*", "sts:AssumeRole"],
    "Resource": "*",
    "Condition": {
      "StringNotEqualsIfExists": {
        "aws:PrincipalOrgID": "o-a1b2c3d4e5",
        "aws:PrincipalAccount": "444455556666"
      },
      "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
    }
  }]
}
```
*Simplified from AWS's identity_perimeter_rcp.json example. Deny when the caller is outside the organization AND is not the named partner account AND is not an AWS service principal. Keys inside one operator, and the operators themselves, are ANDed.*

Reading the conditions: `aws:PrincipalOrgID` is the organization ID of the calling principal; `aws:PrincipalAccount` lets one partner account through; `aws:PrincipalIsAWSService` is true when an AWS **service principal** (such as `cloudtrail.amazonaws.com` delivering logs to your bucket) makes the call. AWS's whitepaper notes that service principals are "not part of your AWS organization like IAM roles are", so without that exemption your own log delivery would break. The `IfExists` suffix means: if the key is present, run the test; if it is absent, count the condition as true. So a request that carries no principal organization at all, such as an anonymous one, still matches the Deny.

Two terms from the grid above: `aws:ResourceOrgID` is the organization of the account that owns the resource being called, and a VPC endpoint policy is a resource policy on an endpoint that limits who and what can be reached through it.

The sequence below follows three requests to a bucket whose policy has the developer's mistake in it.

**Animation: A bucket policy mistake meets an identity perimeter RCP**
1. A stranger's account was granted s3:GetObject by a mistaken bucket policy. On its own, that policy would allow the read.
2. S3 includes the bucket owner's RCPs in the decision. The caller's PrincipalOrgID is not yours and it is not an AWS service, so the Deny matches.
3. The stranger gets a generic AccessDenied: S3 names the policy type only for callers in your own account or organization. The bucket policy is still wrong, but it can no longer leak data.
4. A role in your own organization makes the same call. Its PrincipalOrgID matches, the RCP does not apply, and normal policy evaluation decides.
5. CloudTrail's service principal delivers logs. aws:PrincipalIsAWSService is true, so the exemption keeps your logging working.

> **warn:** RCPs can break things you did not know depended on outside access: a partner's integration, a third-party monitoring tool, an AWS feature using a service principal. AWS "strongly recommends" not attaching RCPs to the root without testing; review IAM Access Analyzer's external access findings and CloudTrail AccessDenied errors first, then roll out OU by OU.

**Defender view.** Before writing an RCP, list what is shared today: IAM Access Analyzer's external access findings report each resource policy granting access to principals outside your zone of trust. After rollout, watch AccessDenied errors in CloudTrail (for S3 object reads this needs data event logging, which is off by default). Callers inside your organization see the text "with an explicit deny in a resource control policy"; outsiders get only a generic Access Denied, so search by error code and calling account, not by message. A spike of denials from an unknown account means the perimeter just stopped someone, and the resource policy that would have let them in still needs fixing.

**Quiz:** A bucket policy in a member account grants read access to an account in a different organization. Which control stops that outside account reading objects, even though the bucket policy allows it?
A. An SCP attached to your organization root
B. A permissions boundary on the bucket owner's roles
C. Nothing: a resource policy that allows access always wins
D. An RCP denying access when aws:PrincipalOrgID is not your organization

*Answer:* D. An RCP denying access when aws:PrincipalOrgID is not your organization. SCPs limit your own principals; the outsider's request is not subject to your SCPs. An RCP applies to resources in your member accounts whoever the caller is. Permissions boundaries limit identities, not resources.

**Quiz:** An identity perimeter RCP omits the aws:PrincipalIsAWSService exemption. What is the most likely first symptom?
A. Root users in member accounts can no longer sign in
B. AWS services that use service principals, such as CloudTrail delivering logs to a bucket, start failing
C. The management account's buckets become public
D. Nothing changes, because RCPs do not apply to S3

*Answer:* B. AWS services that use service principals, such as CloudTrail delivering logs to a bucket, start failing. Service principals are not members of your organization, so a PrincipalOrgID test denies them unless exempted. AWS's whitepaper uses CloudTrail log delivery as the example. RCPs do not apply to the management account at all.

## Lesson 5: The same guardrails in Azure Policy and Google organization policy

Recall the 2023 Microsoft AI research exposure from the cloud security and IAM course: a public GitHub README linked an **account SAS** token (shared access signature, a signed URL) that gave full control over a whole storage account and stayed valid until 2051. The token was signed with the storage account key. Azure RBAC (who may do what) never came into it: whoever held the URL had access.

So ask an architect's question: which organization-wide setting would have made that token useless, whatever any one researcher did? In Azure, rules about how resources may be **configured** belong to **Azure Policy**, which plays the configuration-guardrail part of what SCPs do in AWS: it decides what resources may look like, not what people may call.

How Azure Policy works, from Microsoft Learn:

- A **policy definition** is a rule written as `if` (conditions on resource properties) and `then` (an **effect**). An **initiative** groups definitions.
- An **assignment** applies a definition at a scope: a management group, subscription, resource group or single resource, inherited below it. Microsoft notes that even when the assignment sits on a management group, only resources at subscription or resource group level are evaluated.
- Effects include `audit` (record non-compliance), `deny` (reject the create or update), `modify` and `append` (change the request), `auditIfNotExists` and `deployIfNotExists` (check or deploy a related resource), `denyAction` and `disabled`.
- For a create or update, `disabled` is checked first, then `append` and `modify`, then `deny`; the `IfNotExists` effects run after the resource provider succeeds.
- When several assignments apply, Microsoft calls the result "cumulative most restrictive": any matching `deny` blocks the request.

```
{
  "if": {
    "allOf": [
      {"field": "type", "equals": "Microsoft.Storage/storageAccounts"},
      {"anyOf": [
        {"field": "Microsoft.Storage/storageAccounts/allowSharedKeyAccess",
         "exists": "false"},
        {"field": "Microsoft.Storage/storageAccounts/allowSharedKeyAccess",
         "equals": "true"}
      ]}
    ]
  },
  "then": {"effect": "[parameters('effect')]"}
}
```
*Simplified from the built-in definition "Storage accounts should prevent shared key access" (its effect parameter allows Audit, Deny or Disabled). The property is unset by default, and an unset value permits Shared Key, so the rule matches both missing and true.*

Why that one property matters for the Microsoft case: Microsoft's documentation says an account SAS or service SAS "is authorized with Shared Key and isn't permitted on a request to Blob Storage" when `AllowSharedKeyAccess` is false. A **user delegation SAS**, signed with Microsoft Entra credentials, still works, and it is the kind Microsoft recommends. With the policy assigned as Deny at a management group, nobody below it can create a storage account that accepts account SAS tokens for blobs. Accounts that already exist are only marked non-compliant, so they still need remediating.

A second guardrail limits lifetime. A **SAS expiration policy** on a storage account sets an upper limit on how long any SAS may be valid. Its default action, **Log**, allows out-of-policy tokens but records their use; the **Block** action denies them. A 2051 expiry under a one-day limit with Block set would simply be refused. Microsoft's own advice is to start with Audit or Log, find the applications still using Shared Key, move them to Entra authorization, then switch to Deny and Block.

**Animation: A Deny assignment on shared key access, from creation to use**
1. A researcher creates a storage account and leaves Shared Key access on. The request goes through Azure Resource Manager, the API every Azure change passes through.
2. Azure Policy evaluates assignments inherited from the management group. The built-in rule matches and its effect is Deny.
3. Deny stops the request before it reaches the resource provider and returns 403 (Forbidden). Nothing was created, so there is nothing to clean up later.
4. The researcher sets AllowSharedKeyAccess to false and the account is created. Data is shared with a user delegation SAS signed through Entra ID.
5. Someone tries an old-style account SAS against Blob Storage. It depends on the account key, so the storage service refuses it.

**Google Cloud: the Organization Policy Service.** Google's equivalent sets **constraints** on the organization, a folder or a project. A list constraint allows or denies a set of values (for example, which locations may hold resources); a boolean constraint is on or off. Google's docs: when a policy is set on a resource, "all descendants of that resource inherit the organization policy by default", and a descendant can override it only if the policy allows that. Changes can take up to 15 minutes to be enforced.

For organizations created on or after May 3, 2024, Google enforces a **security baseline** of constraints at creation, including:

- `iam.managed.disableServiceAccountKeyCreation` and `iam.disableServiceAccountKeyUpload`: no long-lived service account keys.
- `iam.automaticIamGrantsForDefaultServiceAccounts`: default service accounts do not get the broad Editor role.
- `iam.allowedPolicyMemberDomains`: only identities from your own organization or Workspace customer can be granted roles.
- `storage.uniformBucketLevelAccess`: no per-object ACLs on buckets.

```
# policy.yaml: block service account key creation for the whole organization
name: organizations/123456789012/policies/iam.managed.disableServiceAccountKeyCreation
spec:
  rules:
  - enforce: true

# Apply it, then check what is actually in force
gcloud org-policies set-policy policy.yaml
gcloud org-policies describe iam.managed.disableServiceAccountKeyCreation \
    --organization=123456789012 --effective
```
*The format follows Google's boolean-constraint example. Older organizations, created before the baseline, need these set by hand; the effective view shows what a project really inherits.*

Two more Google controls complete the mapping:

- **IAM deny policies** let you write "deny rules that prevent certain principals from using certain permissions, regardless of the roles they're granted", and IAM checks them before allow policies. That is the closest Google equivalent to an SCP's Deny.
- **VPC Service Controls** draw a **service perimeter** around projects and services such as Cloud Storage and BigQuery. Google says the perimeter helps against "clients using stolen OAuth or service account credentials" and "prevents reading data from or copying data to a resource outside the perimeter": the same goals as AWS's data perimeter in lesson 4.

The rough mapping: AWS SCP and Google IAM deny policy limit what principals can do; AWS RCP and VPC endpoint policies, and Google VPC Service Controls, guard the data; Azure Policy and Google organization policy constrain how resources may be configured (Azure has no general customer-written deny on principals; its deny assignments are created by Azure itself).

> **key:** Identity rules (RBAC, IAM) say who may act. Configuration guardrails (Azure Policy, Google organization policy, AWS SCPs used as preventive controls) say what no one may build, such as storage that accepts account keys or service accounts with downloadable keys. Set them high in the hierarchy, start in audit mode, then deny.

**Quiz:** Which single organization-wide setting would have made the Microsoft researchers' account SAS unusable for reading blobs?
A. Azure Policy denying storage accounts that allow Shared Key access, so AllowSharedKeyAccess is false
B. An Azure RBAC role assignment of Storage Blob Data Reader
C. A SAS expiration policy with the default Log action
D. Moving the storage account to a different region

*Answer:* A. Azure Policy denying storage accounts that allow Shared Key access, so AllowSharedKeyAccess is false. An account SAS is authorized with Shared Key, and Microsoft documents that it is not permitted on Blob requests when AllowSharedKeyAccess is false. RBAC does not govern SAS tokens; the Log action only records out-of-policy SAS use and still allows it.

**Quiz:** A Google Cloud project owner wants to create a downloadable key for a service account. The organization was created in June 2024 and nobody has changed its policies. What happens?
A. The key is created, because project owners have every permission
B. The key is created but expires after 15 minutes
C. Creation is blocked by the baseline constraint disabling service account key creation, inherited from the organization
D. Only VPC Service Controls can block it

*Answer:* C. Creation is blocked by the baseline constraint disabling service account key creation, inherited from the organization. Organizations created on or after May 3, 2024 get the security baseline, which includes iam.managed.disableServiceAccountKeyCreation. Organization policy constraints apply regardless of the IAM roles a project owner holds. The 15 minutes is how long policy changes can take to propagate.

**Quiz:** In Azure, two policy assignments apply to the same subscription: one audits storage accounts that allow public network access, the other denies them. A new storage account with public access is submitted. What happens?
A. It is created and marked non-compliant, because audit runs first
B. It is denied: layered assignments are cumulative most restrictive
C. The newer assignment wins
D. Azure asks the creator to choose an effect

*Answer:* B. It is denied: layered assignments are cumulative most restrictive. Each assignment is evaluated independently and a matching deny blocks the request; Microsoft describes the result of layering as cumulative most restrictive. Deny is evaluated before audit for create and update requests.

## Lesson 6: IAM privilege escalation: the classes behind Rhino's 21 methods

Start with Dana, a developer whose role cannot read the payroll bucket. Dana's role may, however, create a new version of the managed policy attached to it. A new version can say anything, including `"Action": "*"`. So Dana can read payroll, and everything else, after one API call.

That is **privilege escalation** in IAM: using the permissions you have to obtain permissions you were not meant to have. The cloud security and IAM course warned that IAM write actions are administrator rights in disguise. This lesson turns that warning into a map.

In 2018 Spencer Gietzen of Rhino Security Labs, a penetration testing company, published **21 AWS IAM privilege escalation methods**, "which allow an attacker to escalate from a compromised low-privilege account to full administrative privileges". The post credits earlier research by Asaf Hecht and the team at CyberArk, a privileged-access security company, on "AWS Shadow Admins": principals that are not called administrators but can make themselves one. It shipped with a scanner, aws_escalate.py, and previewed **Pacu**, Rhino's open source AWS exploitation framework, "aptly named after a type of Piranha in the Amazon".

Twenty-one methods are hard to remember. Five classes are not, and every method on the list belongs to one of them.

**1. Rewrite your own permissions.** `iam:CreatePolicyVersion` on a policy you hold: Rhino notes a flag sets the new version as default without needing `iam:SetDefaultPolicyVersion`. `iam:SetDefaultPolicyVersion` alone: roll back to an older, broader version still stored. `iam:AttachUserPolicy`, `AttachGroupPolicy`, `AttachRolePolicy`, the inline `iam:PutUserPolicy`, `PutGroupPolicy`, `PutRolePolicy`, and `iam:AddUserToGroup` on a more powerful group.

**2. Take over another principal's credentials.** `iam:CreateAccessKey` on another user (if they have fewer than two keys), `iam:CreateLoginProfile` (give a user a console password) and `iam:UpdateLoginProfile` (change it).

**3. Rewrite who may assume a role.** `iam:UpdateAssumeRolePolicy` plus `sts:AssumeRole`: edit a powerful role's trust policy to trust yourself, then assume it.

**4. Pass a powerful role to compute you control.** `iam:PassRole` lets you hand a role to an AWS service (the cloud security and IAM course introduced it). Combined with a way to run your code there, you borrow that role: `ec2:RunInstances` with an instance profile; `lambda:CreateFunction` plus `lambda:InvokeFunction`, or plus `lambda:CreateEventSourceMapping` so a stream from DynamoDB (AWS's NoSQL database) triggers it; `glue:CreateDevEndpoint` (AWS Glue, a data-processing service); `cloudformation:CreateStack` (CloudFormation, AWS's infrastructure-as-code service); and AWS Data Pipeline (a data-movement service, now closed to new customers).

**5. Change what already runs as a role.** `lambda:UpdateFunctionCode` on a function with a powerful execution role, or `glue:UpdateDevEndpoint` to add your SSH key to an existing Glue endpoint. Nothing new is created, which makes this class quieter; newer paths such as `ssm:SendCommand` on an instance with a powerful role fit here too.

AWS states the principle behind class 4 in its PassRole documentation: make sure "a user doesn't pass a role where the role has more permissions than you want the user to have".

**Animation: Five ways a narrow principal becomes an administrator**
1. A principal with a narrow-looking policy. Each box on the right is a class of escalation; any one edge reaching Admin is enough.
2. Class 1: the principal edits its own policies (new policy version, older version, attach or put a policy, join a group). The change applies to itself immediately.
3. Class 2: it creates a key or console password for a more powerful user, then signs in as that user.
4. Class 3: it edits a powerful role's trust policy to trust itself, then assumes the role.
5. Class 4: it passes an existing powerful role to new compute (EC2, Lambda, Glue, CloudFormation) and runs its own code there with that role.
6. Class 5: it changes the code or keys of compute that already runs as a powerful role, and waits for the next invocation.
7. The defence cuts edges, not boxes: scope PassRole and IAM writes by resource, require permissions boundaries, and deny edits to platform roles with an SCP.

**Predict:** A user's only IAM permission is `iam:CreatePolicyVersion` on the one customer managed policy attached to that user. Is this user an administrator?

*Answer:* Effectively, yes. Rhino's method 1: the user writes a new version of their own policy granting any action on any resource, and sets it as the default in the same call, without needing `iam:SetDefaultPolicyVersion`. One narrow-sounding permission on the wrong resource is full control. A scanner that only looks for `AdministratorAccess` would miss it, which is why the next lesson treats permissions as a graph.

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DevSelfService",
    "Effect": "Allow",
    "Action": ["iam:PassRole", "lambda:CreateFunction",
               "lambda:InvokeFunction", "iam:CreatePolicyVersion"],
    "Resource": "*"
  }]
}
```
*VULNERABLE: a developer policy that looks like routine Lambda work. PassRole on any role plus CreateFunction and InvokeFunction is Rhino's method 15; CreatePolicyVersion on any policy is method 1.*

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassOnlyAppRolesOnlyToLambda",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/app-lambda-*",
      "Condition": {"StringEquals": {"iam:PassedToService": "lambda.amazonaws.com"}}
    },
    {
      "Sid": "ManageOwnFunctions",
      "Effect": "Allow",
      "Action": ["lambda:CreateFunction", "lambda:UpdateFunctionCode",
                 "lambda:InvokeFunction"],
      "Resource": "arn:aws:lambda:eu-west-1:111122223333:function:app-*"
    },
    {
      "Sid": "CreateRolesOnlyInsideTheBoundary",
      "Effect": "Allow",
      "Action": ["iam:CreateRole", "iam:PutRolePolicy", "iam:AttachRolePolicy"],
      "Resource": "arn:aws:iam::111122223333:role/app-lambda-*",
      "Condition": {"StringEquals": {"iam:PermissionsBoundary":
        "arn:aws:iam::111122223333:policy/app-boundary"}}
    }
  ]
}
```
*FIXED: PassRole only for `app-lambda-*` roles and only to Lambda; functions only named `app-*`; new roles only with the app-boundary permissions boundary attached. CreatePolicyVersion is gone.*

**Why the fix works.** Each statement removes a class 4 or class 1 edge. `iam:PassedToService` (a condition key that "applies to only the PassRole action") stops the developer handing app roles to EC2 or CloudFormation. The `Resource` on PassRole means the powerful platform roles cannot be passed at all. The `iam:PermissionsBoundary` condition means any role the developer creates or edits carries the boundary, so its effective permissions can never exceed `app-boundary`, however broad its own policy. Protect the boundary policy itself (the developer must not be able to edit it or remove it from a role), add the lesson 3 SCP that protects `platform-*` roles, and class 3 edits on them are denied too.

Rhino's own top recommendation is the same idea: fully use the `Resource` element, including policy variables such as `${aws:username}`, so self-service actions like creating access keys or a login profile apply only to the caller.

**Defender view.**

- *Detect:* every method is a control plane call, so CloudTrail records it. Alert on `CreatePolicyVersion`, `SetDefaultPolicyVersion`, `Attach*Policy`, `Put*Policy`, `AddUserToGroup`, `CreateAccessKey` and `CreateLoginProfile` for another user, `UpdateAssumeRolePolicy`, and `UpdateFunctionCode` outside your pipeline. GuardDuty raises `PrivilegeEscalation:IAMUser/AnomalousBehavior` (default severity Medium) when "an API commonly used to obtain high-level permissions" is invoked in an anomalous way.
- *Prevent:* resource-scoped IAM writes, PassRole with `iam:PassedToService`, permissions boundaries for delegated role creation, SCPs protecting platform roles and denying IAM users and keys.
- *Respond:* treat the escalated principal and everything it could reach as compromised; revert policy versions and trust policies, and remove new keys, login profiles and functions.

**Quiz:** A role has `iam:PassRole` on `*`, `lambda:CreateFunction` and `lambda:CreateEventSourceMapping`, but not `lambda:InvokeFunction`. Is there an escalation path?
A. No, because without InvokeFunction the function can never run
B. Only if the role also has iam:AttachRolePolicy
C. No, because Lambda refuses roles with administrator permissions
D. Yes: pass a powerful role to a new function and let an event source such as a DynamoDB stream trigger it

*Answer:* D. Yes: pass a powerful role to a new function and let an event source such as a DynamoDB stream trigger it. This is Rhino's method 16: an event source mapping invokes the function without the attacker calling InvokeFunction. The fix is scoping PassRole by resource and iam:PassedToService, not removing one invoke permission.

**Quiz:** Which change most directly closes Rhino's method 2, rolling a policy back with `iam:SetDefaultPolicyVersion`?
A. Turning on MFA for the user
B. Adding a permissions boundary that allows iam:*
C. Deleting old, broader policy versions and not granting SetDefaultPolicyVersion on policies the principal holds
D. Renaming the policy

*Answer:* C. Deleting old, broader policy versions and not granting SetDefaultPolicyVersion on policies the principal holds. The impact of method 2 depends on what the inactive versions allow, so delete stale broad versions and do not let principals choose the default version of their own policies. A boundary allowing iam:* limits nothing here. CloudGoat's iam_privesc_by_rollback scenario lets you practise spotting this.

## Lesson 7: Graphing attack paths: role chains, PMapper and Access Analyzer

Real escalations rarely take one step. An intern's user may assume a CI reader role; that role may pass a role to a Lambda function; the function's role may assume a deployer role; the deployer may attach a policy to itself. No single policy in that chain looks like an administrator. Together, they are one.

Two IAM terms first. **Role chaining** is, in AWS's words, "when you use a role to assume a second role". AWS limits a chained session to a maximum of one hour, regardless of the roles' own settings. An **attack path** is a sequence of such steps from a starting principal to something valuable. Finding them by reading policies one at a time does not scale; finding them is a graph search.

**The model.** Make every user and role a **node**. Draw a directed **edge** from A to B whenever A can become B, or act with B's permissions: B's trust policy lets A assume it; A can pass B to compute A controls; A can create credentials for B; A can edit B's policies or trust. Then "can the intern become an administrator?" is a reachability question, answered by breadth-first search (BFS: explore all one-step neighbours, then all two-step ones, and so on).

The code below does exactly that on a toy account. Its edges are written by hand; real tools derive them from every policy in the account.

**Animation: Breadth-first search for a path to admin**
1. Each key lists the principals that node can become, and why. user/analyst has no edges at all.
2. BFS starts at user/intern with an empty path, then follows its only edge: the CI reader role's trust policy lets the intern assume it.
3. From ci-reader, PassRole plus CreateFunction reaches the lambda-ops role; from there role chaining reaches the deployer.
4. The deployer can attach a policy to itself, which is administrator. The search returns the four steps it took.
5. user/analyst has no outgoing edges, so the queue empties and the function returns None.

**Animation: Cutting one edge breaks the whole path**
1. The same toy account as a graph. Every edge is individually reasonable; the path through all of them is an intern becoming administrator.
2. Scope ci-reader's PassRole to app roles passed only to Lambda (lesson 6). The edge to lambda-ops disappears.
3. Nothing downstream changed, yet the intern can no longer reach admin. Defenders fix paths at their cheapest edge, not by rewriting every role.

**Tools that build the graph for you** (use them only on accounts you own or are authorised to test):

- **PMapper** (Principal Mapper), from the security consultancy NCC Group and its author Erik Steringer, "models the different IAM Users and Roles in an account as a directed graph", which "enables checks for privilege escalation and for alternate paths": for example, a user who cannot read an S3 object "but could launch an EC2 instance that can read the S3 object".
- **Cloudsplaining**, from Salesforce, scans policies for least-privilege violations and groups risky actions as privilege escalation, resource exposure, data exfiltration, infrastructure modification and credentials exposure, in an HTML report.
- **pathfinding.cloud**, created and curated by Seth Art at Datadog, a monitoring and security company, documents cloud IAM escalation paths with detection notes and browser labs.

Defenders read their output as a to-do list: each path ends at an edge you can remove.

```
# Build the graph for one account (read-only IAM access is enough)
pmapper --profile audit graph create

# Who can create IAM users, directly or through another principal?
pmapper --profile audit query 'who can do iam:CreateUser'

# Every privilege escalation path, skipping principals that are already admins
pmapper --account 111122223333 query -s 'preset privesc *'

# Draw admins, escalation paths and inter-principal access as an SVG
pmapper --account 111122223333 visualize --filetype svg
```
*Commands from PMapper's README with placeholder profile and account. Each result names the principal, the target and the edge to fix. PMapper has had no code changes since 2022, so it misses newer policy types such as RCPs; cross-check with Access Analyzer.*

**AWS's own analysis.** IAM Access Analyzer produces three kinds of findings. **External access** findings flag resource policies that grant access to principals outside your **zone of trust** (the organization or account you chose). **Internal access** findings report "a possible access path between an IAM role or user within your organization and your specified resources", computed with automated reasoning over all the policies. **Unused access** findings list roles not used in the usage window, credentials not used, and permissions unused in that window. Internal and unused access analysis are charged (per resource monitored and per role or user analyzed); external access findings are free. Unused permissions are the cheapest edges to remove: nobody will notice they are gone.

Commercial **CNAPP** tools (cloud-native application protection platforms, lesson 13) build the same kind of graph across clouds. Microsoft's Defender for Cloud, for instance, describes attack path analysis that finds "attack paths that start outside your organization and lead to critical targets".

> **key:** Least privilege is a property of the graph, not of one policy. Ask "who can reach this role or this data, through any chain?", fix the cheapest edge on each path, and rerun the analysis after every IAM change.

**Quiz:** A role is reached through role chaining and the caller requests a session of 4 hours (DurationSeconds 14400). What happens?
A. The request fails, because chained sessions are limited to one hour
B. The session lasts 4 hours if the role's maximum session duration allows it
C. The session is silently capped at 12 hours
D. Role chaining is not allowed at all

*Answer:* A. The request fails, because chained sessions are limited to one hour. AWS documents that role chaining limits the session to a maximum of one hour regardless of the roles' maximum session duration, and that asking for more than an hour with role chaining makes the operation fail.

**Quiz:** PMapper reports that a CI role can reach admin in three hops. Which response best fits the graph view?
A. Delete every role on the path and recreate them
B. Add MFA to the CI role
C. Ignore it, because each individual policy looks narrow
D. Remove or scope the cheapest edge on the path, such as an unused PassRole, then rerun the query to confirm no path remains

*Answer:* D. Remove or scope the cheapest edge on the path, such as an unused PassRole, then rerun the query to confirm no path remains. A path disappears when any one edge does, so fix the edge that is cheapest to remove (often an unused or over-broad permission) and verify with a new query. MFA does not apply to a role used by a pipeline.

## Lesson 8: Cross-account trust and the confused deputy

The name comes from a 1988 paper by Norm Hardy, a computer scientist, about events some eleven years earlier at Tymshare, a commercial time-sharing company. A Tymshare compiler, (SYSX)FORT, had a special licence to write files in its own home directory, so it could record usage statistics. A user who knew the name of the billing file in that directory gave it to the compiler as the place to write debugging output. The operating system saw that the compiler had the licence and let it overwrite the billing file.

The compiler was a **deputy**: a program acting for someone else while holding authority of its own. It was **confused** because it used its own authority on a request from a user who had none. Hardy's point: the compiler's code was correct; it became wrong when it was given authority that callers could steer.

**The cloud version** is AWS's Example Corp scenario. Example Corp is a vendor that monitors AWS costs for many customers. Each customer creates a role whose trust policy trusts Example Corp's account, and hands Example Corp the role's ARN. Example Corp's software assumes each customer's role to read their bills.

A role ARN is not a secret. Suppose another Example Corp customer, Mallory, learns or guesses your role's ARN and registers it as their own. When Example Corp runs Mallory's job, it assumes **your** role, with its own perfectly valid credentials, and shows Mallory your data. Example Corp is now the confused deputy: its authority (being trusted by your role) was steered by someone who has none.

**Animation: Example Corp as a confused deputy, then with an external ID**
1. Mallory registers with the vendor and supplies your role's ARN instead of their own. The vendor has no way to tell the ARN is not Mallory's.
2. The vendor assumes the role with its own account's credentials. Your trust policy only checks the vendor's account, so STS says yes.
3. The vendor reads your account and shows the result to Mallory, who never held any permission of their own.
4. Fixed: your trust policy now requires ExternalId 12345, the ID the vendor assigned you. For Mallory's job, the vendor always sends Mallory's ID, 67890.
5. The condition fails and STS refuses. Mallory cannot change the external ID the vendor sends, so knowing your ARN is no longer enough.

```
# Your role trusts the vendor's account. The vendor assumes roles for many customers.
VENDOR = "999988887777"
trust_old = {"principal": VENDOR}                          # no external ID check
trust_new = {"principal": VENDOR, "external_id": "12345"}  # your ID at the vendor

def sts_assume_role(trust, caller_account, external_id):
    if caller_account != trust["principal"]:
        return "AccessDenied"
    if "external_id" in trust and external_id != trust["external_id"]:
        return "AccessDenied"
    return "credentials for YOUR account"

# The vendor's own records: customer, the role ARN they registered, their external ID
customers = {
    "you":     ("arn:aws:iam::111122223333:role/ExampleRole", "12345"),
    "mallory": ("arn:aws:iam::111122223333:role/ExampleRole", "67890"),  # your ARN!
}

for trust_name, trust in [("old trust", trust_old), ("new trust", trust_new)]:
    for who, (role_arn, ext_id) in customers.items():
        result = sts_assume_role(trust, VENDOR, ext_id)
        print(f"{trust_name}: job for {who:8} {result}")
```
*A model of the trust check, not AWS's code. Output:
old trust: job for you      credentials for YOUR account
old trust: job for mallory  credentials for YOUR account
new trust: job for you      credentials for YOUR account
new trust: job for mallory  AccessDenied*

**The external ID**, precisely, from AWS's documentation:

- It is a value in the role's trust policy, checked through the condition key `sts:ExternalId`. Its "primary function" is to prevent the confused deputy problem.
- It must be **unique per customer and controlled by the vendor**: "you get it from Example Corp and you don't come up with it on your own". The vendor always sends the ID of the customer whose job it is running.
- It is **not a secret**: "The external ID for a role can be seen by anyone with permission to view the role." Its strength comes from the vendor controlling which ID goes with which job.
- Vendors should test each customer's role both with and without the correct ID, and refuse to store a role ARN that can be assumed without it.

The trust policy below is the customer's side.

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ExampleCorpCostMonitoring",
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::999988887777:root"},
    "Action": "sts:AssumeRole",
    "Condition": {"StringEquals": {"sts:ExternalId": "12345"}}
  }]
}
```
*The vendor's account is the principal (the root ARN here means the account, not its root user). Real external IDs are long unique values such as GUIDs; 12345 follows AWS's simplified example.*

**Cross-service confused deputy.** AWS services act as deputies too. A bucket policy that lets the service principal `cloudtrail.amazonaws.com` write logs, with no condition, accepts CloudTrail logs from any account whose admin knows the bucket name. AWS's fix is a set of condition keys that say on whose behalf the service is acting: `aws:SourceArn` (a specific resource, such as your trail), `aws:SourceAccount`, `aws:SourceOrgID` and `aws:SourceOrgPaths`. AWS recommends using them "wherever an AWS service principal is granted permission to access one of your resources".

A serverless case: when S3 invokes a Lambda function, the source is a bucket whose ARN contains no account ID. The Lambda documentation warns you "could delete a bucket and another account could create a bucket with the same name", so the function's resource policy should also require `aws:SourceAccount`. Inside your organization, resource policies can grant access by `aws:PrincipalOrgID` instead of listing accounts, so a new account joins the trust automatically and outsiders never do.

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "CloudTrailWriteOnlyForOurTrail",
    "Effect": "Allow",
    "Principal": {"Service": "cloudtrail.amazonaws.com"},
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::org-trail-logs/AWSLogs/111122223333/*",
    "Condition": {
      "StringEquals": {
        "s3:x-amz-acl": "bucket-owner-full-control",
        "aws:SourceArn": "arn:aws:cloudtrail:eu-west-1:111122223333:trail/org-trail"
      }
    }
  }]
}
```
*Pattern from AWS's cross-service confused deputy example: the service principal may write only on behalf of one named trail. Without the SourceArn test, anyone's CloudTrail could deliver into this bucket.*

**Defender view.**

- *Find:* IAM Access Analyzer's external access findings include roles whose trust policies let principals outside your zone of trust assume them. Review every such role: is the account a known vendor, and does the trust require an external ID?
- *Prevent:* require `sts:ExternalId` for every third-party role, add source conditions to every service principal grant, and back them with an organization-wide RCP; AWS's identity perimeter example has a statement for exactly this, keyed on `aws:SourceOrgID`.
- *Detect:* `AssumeRole` calls on vendor roles in CloudTrail at unusual times, or from a vendor you have stopped using, mean the trust outlived the relationship. Remove trust when a contract ends.

**Quiz:** A vendor asks you to create a cross-account role and suggests you choose the external ID yourself, "any value you like". What is wrong with that?
A. Nothing; any external ID works the same
B. The external ID must be generated and controlled by the vendor, unique per customer, or another customer could register the same value
C. External IDs must be kept secret, so the vendor should never see it
D. External IDs only work for roles in the same account

*Answer:* B. The external ID must be generated and controlled by the vendor, unique per customer, or another customer could register the same value. AWS says the external ID must be unique among the vendor's customers and controlled by the vendor, not the customer. If customers choose it, two could pick the same value and the deputy is confused again. AWS also says the ID is not a secret.

**Quiz:** A Lambda function's resource policy lets `s3.amazonaws.com` invoke it with `aws:SourceArn` set to `arn:aws:s3:::uploads-bucket`, and nothing else. The bucket is later deleted. What risk does AWS's documentation describe?
A. Another account could create a bucket with the same name and trigger the function; adding aws:SourceAccount closes this
B. None, because bucket ARNs are unique forever
C. The function is deleted automatically with the bucket
D. S3 will start invoking the function with administrator rights

*Answer:* A. Another account could create a bucket with the same name and trigger the function; adding aws:SourceAccount closes this. Bucket ARNs contain no account ID, and a deleted bucket name can be created again by someone else. The Lambda docs recommend aws:SourceAccount (the --source-account option) for S3 triggers.

## Lesson 9: Serverless: execution roles, event injection and function secrets

A photo app resizes every uploaded image with a small function. There is no server to patch and nothing runs between uploads. It is tempting to conclude there is nothing to secure. But the function still runs code, holds a role, is triggered by data that strangers control, and needs a database password.

**Serverless** means you hand the provider code and it runs the servers; **FaaS** (function as a service) is the form where you hand over single functions, such as AWS Lambda, Azure Functions and Google's Cloud Run functions. In shared responsibility terms (the cloud security and IAM course), this moves the line further toward the provider than IaaS. Microsoft's shared responsibility page lists Azure Functions among PaaS services, and says that whatever the service model you always keep your data, endpoints, accounts and access management. For AWS Lambda's managed runtimes, "Lambda takes on the operational burden of patching the runtime versions" by default; functions deployed as container images must be rebuilt from updated base images by you.

**Animation: Who secures what (0 provider, 0.5 shared, 1 customer)**
1. Rows from Microsoft's shared responsibility page. Moving right, the provider takes over more layers. FaaS such as Lambda sits near PaaS: no operating system for you to patch.
2. The bottom two rows never move: in every model the customer owns accounts, access control and data. That is where serverless breaches happen.
3. Applications are shared in PaaS and SaaS: the provider runs the stack, you own configuration, code security and access controls. A function's code is yours.

**The execution role.** A Lambda function's **execution role** is an IAM role that "grants the function permission to access AWS services and resources", and "Lambda automatically assumes your execution role when you invoke your function". The temporary credentials are handed to your code as environment variables named `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN`. So any code that runs inside the function, including code an attacker injects, holds the role.

When the console creates a role for you it attaches only `AWSLambdaBasicExecutionRole`, which allows writing logs. The risky pattern is the opposite: one broad role shared by every function "to keep things simple". Give each function its own role with only the actions and resources it uses, and remember lesson 6: `lambda:UpdateFunctionCode` on a function is a path to its role.

**Who may invoke it.** A function also has a **resource-based policy** saying who can call it. For AWS services, add source conditions (lesson 8): for an S3 trigger, `aws:SourceAccount` as well as the bucket ARN. A **function URL** gives a function its own HTTPS endpoint, with an `AuthType` of either `AWS_IAM` (callers must be signed IAM principals) or `NONE`, where "Lambda doesn't perform any authentication before invoking your function". `NONE` suits a public webhook, but then the code is the only control. IAM Access Analyzer flags functions with public or cross-account access, at no charge.

**Event injection.** The OWASP Top 10: Serverless Interpretation (2018, from OWASP, the Open Worldwide Application Security Project) points out that functions are triggered by storage events, streams, database changes and notifications, so "we should no longer consider input coming directly from the API calls as the sole attack surface", and if a function is triggered by email or a database "there is nowhere to put a Firewall". An S3 object key is chosen by whoever uploads the file.

**Animation: Command injection through an S3 object key**
1. An upload triggers the function. The event carries the object key, URL-encoded as S3 always sends it, and the uploader chose that name.
2. unquote_plus decodes it. The key now contains a semicolon, which a shell reads as "end of command, start the next one".
3. The bug: the key is pasted into a command string run with shell=True. The shell sees two commands.
4. Both commands ran. Here the second one is a harmless echo, but it runs with the function's role credentials in its environment.

```
import re
import subprocess
from urllib.parse import unquote_plus

SAFE_KEY = re.compile(r"(?!.*\.\.)[A-Za-z0-9_][A-Za-z0-9/_.-]{0,199}\.jpg")

def handler(event, context):
    key = unquote_plus(event["Records"][0]["s3"]["object"]["key"])
    if not SAFE_KEY.fullmatch(key):          # allow list, not a block list
        return f"rejected key {key!r}\n"
    # No shell: the key is one argument and is never parsed as a command
    out = subprocess.run(["echo", "resizing", key],
                         capture_output=True, text=True)
    return out.stdout

for k in ["cat.jpg%3B+echo+INJECTED", "uploads/cat.jpg"]:
    event = {"Records": [{"s3": {"object": {"key": k}}}]}
    print(handler(event, None), end="")
```
*FIXED. Output:
rejected key 'cat.jpg; echo INJECTED'
resizing uploads/cat.jpg*

**Why the fix works.** Passing a list to `subprocess.run` without `shell=True` runs the program directly: the key is a single argument and no shell ever parses it, so `;`, `|` or `$()` mean nothing. The allow-list regular expression rejects any key that is not a plain path ending in `.jpg`, including keys that start with a dash (which a tool would read as an option) or contain `..`, which also protects the image tool from odd file names. You met both rules in the injection attacks course; serverless only changes where the input comes from. A third layer limits the damage if a bug remains: the execution role can read the uploads bucket and write the thumbnails bucket, nothing else. OWASP's guidance says the same: "the impact of a successful injection attack will lean on the permission the vulnerable function has".

**Secrets in functions.** Lambda environment variables are encrypted at rest with a KMS key, by default an AWS managed key. They are still readable configuration: `GetFunctionConfiguration` returns them (AWS notes they are omitted from CloudTrail logs), so anyone allowed to read the function's configuration can read them. AWS's docs say that with a customer managed key, "only users in your account with access to the KMS key can view or manage environment variables". AWS recommends Secrets Manager "instead of environment variables" for database credentials, API keys and tokens; the function fetches the secret at run time with its role, for example through the AWS Parameters and Secrets Lambda extension.

**Other clouds.** In Google Cloud, Compute Engine and services built on it use the Compute Engine default service account unless you attach another, and Google warns that default service accounts may hold the broad Editor role (lesson 12). Azure Functions use managed identities, covered in the cloud security and IAM course.

**Defender view.**

- *Prevent:* one least-privilege role per function, source conditions on every resource policy, `AWS_IAM` function URLs unless public by design, no secrets in environment variables, input validation for every event source.
- *Detect:* in CloudTrail, `UpdateFunctionCode`, `UpdateFunctionConfiguration`, `AddPermission` and `CreateFunctionUrlConfig` from anyone other than your deployment pipeline. GuardDuty Lambda Protection monitors Lambda network activity logs and raises findings when traffic suggests malicious code in a function. Access Analyzer flags functions that became public.
- *Respond:* redeploy the function from source, revoke the execution role's sessions (the cloud security and IAM course showed how) and rotate any secret the function could read.

> **key:** Serverless removes servers, not responsibility. A function is code plus a role plus its triggers: validate every event as untrusted input, give each function only the role it needs, and keep secrets in a secret store rather than in configuration.

**Quiz:** An attacker achieves code execution in a Lambda function through an injection bug. What can their code do with AWS?
A. Nothing, because Lambda functions have no credentials
B. Only read the function's own logs
C. Anything the function's execution role allows, using the credentials Lambda places in the function's environment
D. Act as the AWS account's root user

*Answer:* C. Anything the function's execution role allows, using the credentials Lambda places in the function's environment. Lambda assumes the execution role on invocation and exposes its temporary credentials as environment variables. The role's permissions set the blast radius, which is why each function needs its own least-privilege role.

**Quiz:** A function URL is configured with AuthType NONE and a resource-based policy allowing public invocation. Which statement is true?
A. Lambda still checks for an IAM signature before running the code
B. Anyone on the internet can invoke it, so the function's code is the only control
C. AuthType NONE only allows calls from inside the same VPC
D. IAM Access Analyzer cannot see function URLs

*Answer:* B. Anyone on the internet can invoke it, so the function's code is the only control. With NONE, AWS says Lambda performs no authentication before invoking the function; the resource policy must allow public access, and then anyone can call it. Access Analyzer reports public and cross-account access to functions.

**Quiz:** A team stores the database password as a Lambda environment variable, encrypted with the default AWS managed key. Who can read it?
A. Only the function itself
B. Nobody, because environment variables are encrypted
C. Only the AWS account root user
D. Any principal allowed to read the function's configuration, since GetFunctionConfiguration returns the variables

*Answer:* D. Any principal allowed to read the function's configuration, since GetFunctionConfiguration returns the variables. Encryption at rest does not hide values from callers allowed to read the configuration. AWS recommends Secrets Manager for credentials; a customer managed key at least restricts viewing to users who can use that key.

## Lesson 10: Human access: LastPass 2022, Identity Center and break-glass

LastPass, a password manager company, disclosed two linked incidents in 2022. In the first, a software engineer's corporate laptop was compromised, and the attacker took source code (14 of 200 repositories) and internal scripts that held secrets. LastPass's March 2023 update says the threat actor then "pivoted", and from August 12 to October 26, 2022 worked on the cloud storage environment.

The backups in Amazon S3 were encrypted, and the attacker needed both AWS access keys and LastPass's own decryption keys, which were kept in only two places. One was a restricted set of shared folders in a LastPass vault used by DevOps engineers. So the attacker targeted "one of the four DevOps engineers who had access to the decryption keys".

How, in LastPass's words: by "targeting the DevOps engineer's home computer and exploiting a vulnerable third-party media software package, which enabled remote code execution capability and allowed the threat actor to implant keylogger malware". The keylogger captured the engineer's master password "as it was entered, after the employee authenticated with MFA". The attacker then exported the vault entries and shared folders, which "contained encrypted secure notes with access and decryption keys needed to access the AWS S3 LastPass production backups".

Detection was hard because the actions used valid credentials of a senior engineer, which "made it difficult for investigators to differentiate between threat actor activity and ongoing legitimate activity". In the end, LastPass says, "AWS GuardDuty Alerts informed us of anomalous behavior as the threat actor attempted to use Cloud Identity and Access Management (IAM) roles to perform unauthorized activity."

**Animation: LastPass incident 2, and where each control would cut the chain**
1. The chain as LastPass described it: a home computer, a keylogger, the engineer's vault, long-lived AWS keys and decryption keys in secure notes, then the S3 backups.
2. Endpoint: Microsoft lists endpoints among the responsibilities the customer always keeps. A personal machine with vulnerable software could reach corporate secrets.
3. Long-lived keys: access keys stored as notes work for whoever copies them. Identity Center sessions are temporary and require a fresh sign-in with MFA.
4. With roles from Identity Center instead of stored keys, the note holds nothing reusable, and an SCP can forbid creating IAM users and access keys at all.
5. A network perimeter (lesson 4) adds a last check: even valid keys fail from outside expected networks. LastPass later applied tighter IP restrictions.

What LastPass changed afterwards includes, among other steps: they "enabled a policy that prevents the creation and use of long-lived development IAM users", rotated production service IAM user keys and applied tighter IP restrictions, deleted obsolete IAM users, and enabled "Microsoft's conditional access PIN-matching multifactor authentication".

The architecture lesson is about **workforce identity**: how people, not workloads, get into cloud accounts. Notice what MFA did and did not do here. The engineer did use MFA; the keylogger stole a password typed after it, and the real prize was not a session but long-lived keys stored as text. MFA protects sign-ins. It cannot protect a credential that never needs a sign-in. The fix is to stop having such credentials.

**AWS IAM Identity Center** (named AWS Single Sign-On until July 26, 2022) connects your workforce directory, an external identity provider (IdP) such as Entra ID or Okta or its own user store, to every account in the organization.

Access is granted with **permission sets**: "a template that you create and maintain that defines a collection" of policies. When you assign a permission set to a group for an account, Identity Center "creates corresponding IAM Identity Center-controlled IAM roles in each account" and lets the assigned users assume them through the AWS access portal or CLI. Sessions last 1 hour by default (1 to 12 hours allowed). Nobody holds an access key.

Identity Center's own directory has MFA on by default; with an external IdP, the IdP enforces MFA. AWS recommends **phishing-resistant MFA** "such as passkeys and security keys", FIDO-based authenticators that resist "phishing, man-in-the-middle, and replay attacks" (FIDO and passkeys were covered in the authentication and identity attacks course).

**Animation: An engineer reaches the Prod account with no stored key**
1. The engineer opens the AWS access portal, which sends them to the company IdP to sign in.
2. The IdP checks the password and a passkey. The passkey signs a challenge bound to the real site, so a look-alike page gets nothing usable.
3. Identity Center shows only the accounts and permission sets assigned to the engineer's groups. They choose ReadOnly in Prod.
4. Identity Center returns temporary credentials for the role it created in Prod for that permission set. The engineer calls Prod with them until the session expires.
5. Nothing persistent was issued. When the engineer leaves, disabling them in the IdP ends every future session in every account.

**Root and break-glass.** With **centralized root access**, the organization deletes member accounts' root credentials; new accounts "have no root user credentials by default", and root-only tasks run from the management account or a delegated administrator.

**Break-glass** access is the planned, emergency-only way in when normal sign-in fails. AWS recommends an emergency configuration that federates designated users directly into accounts if Identity Center is disrupted, set up and tested in advance. Microsoft's guidance for Entra ID: two or more cloud-only emergency accounts, passwordless phishing-resistant sign-in (passkey or certificate), excluded from Conditional Access policies (Entra's sign-in rules that block or demand extra checks) that could block them, an alert on every use, and a functional check at least every 90 days. For everyday admin rights, Entra **PIM** (Privileged Identity Management) makes roles "eligible" rather than permanent: users activate them just in time, for a limited period, with MFA, justification or approval.

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "NoLongLivedHumanCredentials",
    "Effect": "Deny",
    "Action": ["iam:CreateUser", "iam:CreateAccessKey",
               "iam:CreateLoginProfile", "iam:UpdateLoginProfile",
               "iam:CreateServiceSpecificCredential"],
    "Resource": "*",
    "Condition": {
      "ArnNotLike": {"aws:PrincipalArn": "arn:aws:iam::*:role/BreakGlassAdmin"}
    }
  }]
}
```
*Simplified from AWS's example SCP denying critical IAM user actions. Attached to the Workloads and Sandbox OUs, it makes Identity Center roles the only way in for people. LastPass adopted a policy with the same goal for its development environment.*

> **warn:** "We have MFA, so stolen passwords do not matter" is the misconception LastPass disproves. MFA protects the sign-in it guards. Long-lived access keys, keys stored in notes and anything readable from an already compromised device are outside its reach. Remove standing credentials, require phishing-resistant MFA, and treat engineer endpoints as part of production.

**Quiz:** According to LastPass, at what point did the keylogger capture the DevOps engineer's master password?
A. Before the engineer completed MFA, so MFA would have stopped it
B. From a phishing page imitating the vault
C. As it was typed, after the engineer had authenticated with MFA
D. From a database backup in S3

*Answer:* C. As it was typed, after the engineer had authenticated with MFA. LastPass says the keylogger captured the master password as it was entered, after the employee authenticated with MFA. That is why the durable fix is removing long-lived secrets and hardening endpoints, not only adding factors.

**Quiz:** An organization moves all engineers to IAM Identity Center and attaches the NoLongLivedHumanCredentials SCP to every workload OU. A break-glass role is named in the exemption. What still needs to be in place?
A. A tested emergency path that does not depend on Identity Center, with alerts on every use
B. Nothing; break-glass access works automatically
C. Access keys for every engineer as a backup
D. Turning off MFA for the break-glass role so it is always usable

*Answer:* A. A tested emergency path that does not depend on Identity Center, with alerts on every use. AWS recommends setting up and periodically testing emergency access that works if Identity Center is disrupted, and Microsoft recommends alerting on every use of emergency accounts. Spare access keys would recreate the LastPass problem; emergency accounts should use strong, phishing-resistant authentication.

## Lesson 11: Azure in depth: role assignments, Run Command and PIM

A developer has the **Contributor** role on a subscription. Can they make themselves **Owner**? Microsoft's role definitions answer directly. Contributor "grants full access to manage all resources, but does not allow you to assign roles in Azure RBAC". Owner "grants full access to manage all resources, including the ability to assign roles in Azure RBAC". The difference is one family of permissions: writing role assignments, `Microsoft.Authorization/roleAssignments/write`.

So in Azure, the AWS question "who can edit IAM policies?" becomes "who can write role assignments, and at which scope?" Roles that can: Owner, **User Access Administrator** ("Lets you manage user access to Azure resources") and **Role Based Access Control Administrator**. At the tenant level, a Global Administrator can elevate to User Access Administrator over every subscription, as the cloud security and IAM course showed. Entra ID adds another: Microsoft warns an Application Administrator can "add credentials to an application, and use those credentials to impersonate the application's identity".

Microsoft lists the problems with handing out Owner or User Access Administrator just so someone can grant access. The delegate "can assign any role to any user within their scope, including themselves", and can assign Owner or User Access Administrator to others, who can do the same.

The safer pattern is **delegating role assignment management with conditions**: give the Role Based Access Control Administrator role with a condition that limits which roles it may assign and to which principals. Microsoft's example: Dara may add or remove only Backup Contributor or Backup Reader assignments, only for the Marketing and Sales groups; any other assignment fails. It is the Azure counterpart of the AWS permissions boundary trick in lesson 6: the right to grant, without the right to grant yourself everything.

**Animation: Three Azure routes to more privilege**
1. Three starting points a defender should recognise. Each ends with control over more of the subscription than the starting role suggests.
2. Route 1: anyone who can write role assignments at a scope can assign Owner to themselves at that scope.
3. Route 2: Virtual Machine Contributor can use Run Command. Scripts run on the VM as System on Windows, so the caller's code now runs inside the VM.
4. Code on the VM can ask the local metadata endpoint for the VM's managed identity token. If that identity holds Contributor, so does whoever ran the command.
5. Route 3: a Global Administrator elevates to User Access Administrator at the root of all subscriptions, then follows route 1.
6. Defences: PIM makes these roles eligible, not standing; conditions limit what delegates may assign; privileged identities stay off VMs that many people can run commands on.

**Run Command and managed identities, precisely.** Microsoft's documentation says running a command "requires the `Microsoft.Compute/virtualMachines/runCommand/action` permission. The Virtual Machine Contributor role and higher levels have this permission", and that scripts run as System on Windows. A **managed identity** (the cloud security and IAM course) is how code on a VM gets Azure credentials without storing any: the code asks the Azure **Instance Metadata Service** at 169.254.169.254 for a token, as below. That convenience is also the risk. Any code that runs on the VM, whether a bug, a malicious package or a Run Command script, can ask for the same token.

This is Azure's version of AWS's class 5 escalation in lesson 6: control over compute is control over the identity attached to it. Google gives the same warning about service accounts (lesson 12): do not attach a privileged identity to a machine that less trusted people or code can run on.

```
# How legitimate code on an Azure VM gets its managed identity's token.
# The header proves the call came from the VM itself, not through a proxy.
GET http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/ HTTP/1.1
Metadata: true

# Defender's reading: anyone who can run code on this VM can make this call.
# Who holds runCommand/action on the VM = who can act as its identity.
```
*The request is from Microsoft's documentation for acquiring a managed identity token on a VM. Microsoft says the required Metadata header is "a mitigation against server side request forgery (SSRF) attacks", a role like IMDSv2's session token in AWS.*

**Privileged Identity Management (PIM)** is Azure's main control for standing privilege: "just-in-time privileged access", "time-bound access" and the option to "require approval to activate privileged roles". An **eligible** assignment does nothing until the user activates it, with MFA, a justification or an approver. Making Owner and User Access Administrator eligible rather than active removes most standing privilege.

**Defender for Cloud** is Microsoft's **CNAPP** (lesson 13), combining posture management, workload protection and entitlement analysis. Its attack path analysis looks for paths "that start outside your organization and lead to critical targets", the Azure version of the graph search in lesson 7.

**Detection.** In the Azure activity log, alert on role assignment writes for Owner, User Access Administrator or Role Based Access Control Administrator and on Run Command against VMs with privileged identities; in Entra's audit log, on PIM activations of the most powerful roles.

> **key:** In Azure, the keys to escalation are writing role assignments and running code where a privileged identity lives. Make powerful roles eligible through PIM, delegate assignments with conditions instead of Owner, and treat Virtual Machine Contributor on a VM as equal to that VM's managed identity.

**Quiz:** A user holds Virtual Machine Contributor on a VM. The VM has a system-assigned managed identity with Contributor on the subscription. What is the realistic effective privilege of the user?
A. Only managing that VM's configuration
B. Owner on the subscription
C. None, because managed identity tokens cannot be requested from Run Command scripts
D. Contributor on the subscription, because Run Command lets their code request the identity's token on the VM

*Answer:* D. Contributor on the subscription, because Run Command lets their code request the identity's token on the VM. Virtual Machine Contributor includes runCommand/action, so the user's script runs on the VM and can ask the metadata endpoint for the identity's token. Contributor still cannot assign roles, so it is not Owner.

**Quiz:** A team lead needs to let a colleague grant the AcrPull role to the team's managed identities, and nothing else. What does Microsoft recommend instead of giving them User Access Administrator?
A. Give them Owner, since it is the same thing
B. Role Based Access Control Administrator with a condition limiting which roles and principals they can assign
C. Contributor, which can assign AcrPull
D. A Global Administrator account for emergencies

*Answer:* B. Role Based Access Control Administrator with a condition limiting which roles and principals they can assign. Microsoft's guidance is to delegate role assignment management with conditions on the Role Based Access Control Administrator role. User Access Administrator lets the delegate assign any role, even to themselves; Contributor cannot assign roles at all.

## Lesson 12: Google Cloud in depth: service accounts, actAs and impersonation

In Google Cloud, almost every escalation question is a question about **service accounts**, the identities that workloads use. Two permissions matter most, and each has an AWS twin you already know:

- **Attaching** a service account to a resource, such as a VM or a Cloud Run service, needs `iam.serviceAccounts.actAs`, included in the **Service Account User** role (`roles/iam.serviceAccountUser`). Code on that resource can then get the service account's credentials. This is AWS's `iam:PassRole` (lesson 6, class 4).
- **Impersonating** a service account directly, by minting short-lived credentials for it, needs the **Service Account Token Creator** role (`roles/iam.serviceAccountTokenCreator`), which "lets principals create short-lived credentials for a service account". This is AWS's `sts:AssumeRole`.

Google notes some services once skipped the `actAs` check, and "this legacy behavior still exists for some organizations". Also guard `resourcemanager.projects.setIamPolicy` (grant yourself any role: class 1) and `iam.serviceAccountKeys.create` (a long-lived key: class 2).

**The default service account problem.** Compute Engine, and services built on it, run as the Compute Engine default service account unless you choose another. Google says it "might automatically be granted the Editor role on your project", and Editor "lets the service account create and delete resources for most Google Cloud services". Google "strongly" recommends disabling the automatic grant with the constraint `iam.automaticIamGrantsForDefaultServiceAccounts`, which is enforced by default for organizations created on or after May 3, 2024 (lesson 5).

**Granting at the wrong level.** Google's best practices warn that granting Token Creator on a whole project means "the user can impersonate any service account in the Google Cloud project", which "implies that the user can potentially gain access to all resources that those service accounts can access, including resources outside that Google Cloud project". Their advice: manage access to each service account individually, not at the project or folder level.

**Animation: Two Google Cloud routes from a narrow role to Editor**
1. A developer holds a narrow role on the project plus Service Account User on the default compute service account, which (in an older organization) has Editor.
2. Route 1, attach: the developer creates a VM running as the default service account. actAs is exactly the permission that allows this.
3. Code on the VM asks the metadata server for the attached account's credentials and acts with Editor on the project.
4. Route 2, impersonate: Token Creator granted on the whole project lets the developer mint tokens for every service account in it, including ones with access elsewhere.
5. Fixes: no Editor on default service accounts, a dedicated least-privilege account per workload, and actAs or Token Creator granted on one service account, never the project.

```
# Who may use (actAs) or impersonate this service account?
gcloud iam service-accounts get-iam-policy \
    app-runner@shop-prod.iam.gserviceaccount.com

# Project-level bindings: look for roles/iam.serviceAccountUser,
# roles/iam.serviceAccountTokenCreator, and roles/editor on default accounts
gcloud projects get-iam-policy shop-prod --format=json

# Is the baseline in force for this project?
gcloud org-policies describe iam.automaticIamGrantsForDefaultServiceAccounts \
    --project=shop-prod --effective
```
*Read-only audit commands with placeholder names. A binding of Service Account User or Token Creator at project level is a finding: it applies to every service account in the project.*

**Defences, in order of payoff.**

1. Enforce lesson 5's baseline constraints on older organizations.
2. Give each workload its own service account with only the roles it needs, and grant Service Account User and Token Creator on that one account to the people or pipelines that deploy it.
3. Google's advice: don't run code from less protected sources on compute that has a privileged service account attached, because "processes running on that resource can use the metadata server" to get its credentials.
4. Use **IAM deny policies** for permissions nobody should use regardless of roles, and **VPC Service Controls** around sensitive data (lesson 5).

**Detection.** Admin Activity audit logs, which are always written, record IAM policy changes such as new Token Creator or Service Account User bindings. Google's **lateral movement insights** point out a service account in one project that has permission to impersonate a service account in another. **Security Command Center**, Google's "cloud-based risk management solution", gathers posture findings.

> **key:** Google Cloud escalation runs through service accounts: actAs is PassRole and Token Creator is AssumeRole. Remove Editor from default service accounts, grant both roles on individual service accounts only, and never attach a privileged service account to compute that less trusted code can run on.

**Quiz:** Why does Google advise against granting the Service Account Token Creator role at the project level?
A. The user can impersonate every service account in the project and reach whatever those accounts can access, even outside the project
B. It is billed per project
C. It disables Admin Activity audit logs
D. Project-level roles expire after 15 minutes

*Answer:* A. The user can impersonate every service account in the project and reach whatever those accounts can access, even outside the project. Google's best practices say project-level Token Creator lets the user impersonate any service account in the project, potentially reaching all resources those accounts can access, including outside the project.

**Quiz:** Which AWS permission is the closest equivalent of Google Cloud's iam.serviceAccounts.actAs?
A. sts:GetCallerIdentity
B. s3:GetObject
C. iam:PassRole
D. organizations:LeaveOrganization

*Answer:* C. iam:PassRole. actAs lets a principal attach a service account to a resource so that code running there uses its credentials, which is what iam:PassRole does for an AWS service. Impersonation through Token Creator is closer to sts:AssumeRole.

## Lesson 13: CSPM, CIEM and CNAPP, and a full architecture review

A company with 300 AWS accounts and 40 Azure subscriptions cannot review every policy by hand. The cloud security and IAM course introduced **CSPM** (cloud security posture management: continuously comparing live configuration against rules). Three more names come up in every job posting:

- **CWPP** (cloud workload protection platform): protects the running workloads themselves; Microsoft's definition lists "virtual machines (VMs), containers, storage, databases, and serverless functions".
- **CIEM** (cloud infrastructure entitlement management; an entitlement is a granted right): analyses who can access what, the graph from lesson 7. Microsoft's Defender for Cloud describes CIEM as helping organizations "discover, assess, and manage identity and access risks across their multicloud environments".
- **CNAPP** (cloud-native application protection platform): Microsoft calls Defender for Cloud a CNAPP, "a unified solution that combines multiple cloud security tools to protect applications across their entire lifecycle", from code to runtime.

**What the tools do with all those findings.** A single misconfiguration rarely matters on its own. The findings worth waking up for are combinations that form a path: an internet-reachable function, plus an injection bug, plus an execution role that can read a sensitive bucket. That is lesson 9 plus lesson 7. Attack path analysis in CNAPP products, and open source graph tools, rank findings by whether they sit on such a path.

Open source and native options:

- **Prowler**, an open source tool that runs security and compliance checks across AWS, Azure, Google Cloud and Kubernetes.
- **AWS Security Hub CSPM**, which assesses accounts against standards such as AWS Foundational Security Best Practices, aggregated in the Security Tooling account (lesson 2).
- **Google Security Command Center**, and **Microsoft Defender for Cloud**, the native equivalents.

**Animation: Review: one stolen developer key meets every layer of this course**
1. A developer's credential is phished. In the Code Spaces design this would be the end of the story. Follow it through the layers of the finished architecture.
2. Lesson 10: humans hold no access keys. The phished password alone fails the passkey check, and sessions from Identity Center expire within hours.
3. Lessons 3 to 5: if a session is stolen anyway, SCPs stop it creating users, leaving approved Regions or touching platform roles.
4. Lessons 6 to 9: path analysis has already removed the edges from the developer's role to admin, and functions run with narrow roles.
5. Lesson 4: the data perimeter blocks copying data to an outside account or using credentials from unexpected networks.
6. Lessons 1 and 2: every attempt lands in the Log Archive, and the last good copy of the data sits in a locked vault in another account.

**An architecture review checklist** built from this course. For each organization (or tenant):

1. Accounts and OUs separate production, non-production, sandbox, logs, security tooling and backups; the management account has no workloads.
2. Deny-list SCPs (or Azure Policy and Google organization policy) block leaving the organization, unapproved Regions, IAM users and keys, changes to logging and platform roles; each has a tested exemption for break-glass.
3. A data perimeter: RCPs (or VPC Service Controls) keep outside identities away from your data, and SCPs keep your identities away from outside resources.
4. No principal can reach admin through PassRole, policy edits, trust edits or function code changes; verified with a graph tool after every IAM change.
5. Every third-party role requires an external ID; every service principal grant has a source condition.
6. Every function has its own least-privilege role and no secrets in environment variables.
7. People sign in through one IdP with phishing-resistant MFA; no standing admin roles; break-glass is tested and alerted.

**Where this sits in the CCSP.** The Certified Cloud Security Professional exam from ISC2, a nonprofit security certification body, has six domains. In the outline effective August 1, 2026, the average weights are: Cloud Concepts, Architecture and Design 17%; Cloud Data Security 20%; Cloud Platform and Infrastructure Security 17%; Cloud Application Security 16%; Cloud Security Operations 17%; Legal, Risk and Compliance 13%. This course mostly serves domains 1 and 3, with parts of 2 (perimeters, backups), 4 (serverless) and 5 (access, posture).

**Practise legally**, in accounts you own and can delete, or on platforms built for it:

- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat), Rhino Security Labs' "Vulnerable by Design" deployment tool: scenarios such as iam_privesc_by_rollback, iam_privesc_by_attachment, lambda_privesc and vulnerable_lambda map to lessons 6 and 9.
- [flAWS 2](http://flaws2.cloud/), by Scott Piper, with attacker and defender paths.
- [pathfinding.cloud](https://pathfinding.cloud/), browser labs for IAM escalation paths, no cloud account needed.

**Animation: CCSP exam domains, average weight (outline effective August 1, 2026)**
1. ISC2's published weights for the six CCSP domains. Data security is the largest single domain; legal, risk and compliance the smallest.
2. The domains this course covers most deeply: architecture and design, and platform and infrastructure security, together about a third of the exam.

> **key:** A good cloud architecture assumes one credential, one function or one account will fail, and makes sure that failure stays small: walls between accounts, guardrails nobody can lift, no hidden paths to admin, no standing human keys, logs and backups out of reach. Posture tools help you keep it that way; they do not design it for you.

**Quiz:** A CNAPP reports 4,000 findings. Which one should a team fix first?
A. Detailed monitoring is disabled on 600 instances
B. An internet-reachable function with a known injection bug whose execution role can read the customer data bucket
C. Tags are missing on 1,200 resources
D. A sandbox account uses an older instance type

*Answer:* B. An internet-reachable function with a known injection bug whose execution role can read the customer data bucket. Prioritise findings that form an attack path to sensitive data. The function combines exposure, a vulnerability and a privileged identity, which is exactly the toxic combination attack path analysis is built to surface.

**Quiz:** Which of these is a CIEM capability rather than CSPM?
A. Checking that storage encryption is enabled
B. Scanning a container image for vulnerable packages
C. Checking that logging is turned on in every Region
D. Mapping which identities can reach which resources, including through chains of roles

*Answer:* D. Mapping which identities can reach which resources, including through chains of roles. CIEM is about entitlements: who can access what. Encryption and logging checks are posture (CSPM); image scanning is workload protection (CWPP).

## Sources

- [Code Spaces: statement on the June 2014 incident (archived homepage)](https://web.archive.org/web/20140618165208/http://www.codespaces.com/)
- [AWS whitepaper: Organizing Your AWS Environment Using Multiple Accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- [AWS Backup: Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [AWS Organizations: SCP evaluation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html)
- [AWS samples: service control policy examples](https://github.com/aws-samples/service-control-policy-examples)
- [AWS Organizations: Resource control policies (RCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)
- [AWS samples: data perimeter policy examples](https://github.com/aws-samples/data-perimeter-policy-examples)
- [Microsoft Learn: Azure Policy definitions effect basics](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-basics)
- [Microsoft Learn: Prevent Shared Key authorization for an Azure Storage account](https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent)
- [Google Cloud: Manage Google Cloud security baseline constraints](https://cloud.google.com/resource-manager/docs/secure-by-default-organizations)
- [Rhino Security Labs (Spencer Gietzen): AWS IAM Privilege Escalation, Methods and Mitigation (2018)](https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/)
- [NCC Group: Principal Mapper (PMapper)](https://github.com/nccgroup/PMapper)
- [AWS IAM: IAM Access Analyzer findings](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-findings.html)
- [AWS IAM: The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
- [Norm Hardy: The Confused Deputy (1988)](http://www.cap-lore.com/CapTheory/ConfusedDeputy.html)
- [OWASP Serverless Top 10 (Serverless Interpretation)](https://owasp.org/www-project-serverless-top-10/)
- [AWS Lambda: Defining function permissions with an execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
- [LastPass: Incident 2, additional details of the attack (archived March 2023)](https://web.archive.org/web/20230316003812/https://support.lastpass.com/help/incident-2-additional-details-of-the-attack)
- [AWS IAM Identity Center: Manage AWS accounts with permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)
- [Microsoft Learn: Manage emergency access admin accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Microsoft Learn: Delegate Azure role assignment management using conditions](https://learn.microsoft.com/en-us/azure/role-based-access-control/delegate-role-assignments-overview)
- [Google Cloud: Best practices for using service accounts securely](https://cloud.google.com/iam/docs/best-practices-service-accounts)
- [Microsoft Learn: What is Microsoft Defender for Cloud?](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
- [ISC2: CCSP Certification Exam Outline](https://www.isc2.org/certifications/ccsp/ccsp-certification-exam-outline)
