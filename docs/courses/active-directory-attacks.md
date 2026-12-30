# Active Directory and Kerberos attacks

How AD, NTLM and Kerberos work, and how attackers abuse them: relay, Kerberoasting, delegation, forged tickets, DCSync, ACL paths and AD CS, with the logs, fixes and tiering that stop them.

Security · Core · 15 lessons · about 190 minutes · https://devdump.katkode.com/courses/active-directory-attacks

Why it matters: Kerberos, NTLM and AD attack paths behind most ransomware intrusions, with the tiering that stops them.

Prerequisites: [Authentication and identity attacks](https://devdump.katkode.com/courses/authentication-identity-attacks.md), [Privilege escalation and lateral movement](https://devdump.katkode.com/courses/privilege-escalation-lateral-movement.md)

## What you will learn

- Explain how domains, forests, trusts, DCs, LDAP, OUs and GPOs fit together and why privileged groups are the target
- Trace NTLM and Kerberos message by message and explain why a hash or a service key works as a password
- Explain Kerberoasting, AS-REP roasting, delegation abuse, golden and silver tickets and DCSync, and detect each in DC logs
- Audit a domain with read-only PowerShell for SPNs, pre-auth, delegation, replication rights, ACLs and AD CS templates
- Write detections for key events (4768, 4769, 4771, 4776, 4662, 4742) and a Sigma rule for Kerberoasting
- Apply tiering, Protected Users, LAPS and gMSAs, and plan recovery after a domain compromise

## Lesson 1: What Active Directory is: one directory for thousands of machines

The Windows course ended with a first look at domains: instead of every laptop keeping its own accounts, computers **join a domain** and ask a central directory who people are. This lesson opens that directory up, because every attack in this course abuses one part of it.

Tiny example: Contoso has 3,000 employees, 3,200 laptops and 400 servers. Ana joins on Monday. An admin creates **one** account for Ana, adds it to two groups, and by lunchtime Ana can sign in to any laptop, open the finance share and read email. Nobody touched the 3,600 machines. Every one of them asked the directory.

A **directory** is a hierarchical store of information about objects on a network; a **directory service** stores that data and makes it findable. **Active Directory Domain Services** (AD DS, usually just AD, Microsoft's directory service) stores user accounts, computer accounts, groups, printers and servers, plus the rules for finding and securing them.

The pieces you will meet in every lesson:
- **Domain**: a boundary of administration and replication, named like a DNS name (`contoso.com`). It has its own accounts and its own Domain Admins group.
- **Domain controller (DC)**: a server that holds a full, writable copy of the domain's directory and answers sign-in requests (a read-only DC, RODC, keeps a read-only copy for branch offices). Every DC in a domain replicates every change to the others.
- **Directory database**: on each DC the data lives in a file, `ntds.dit` under `%windir%\Ntds` by default.
- **Schema**: the rules that define which object classes and attributes may exist.

- **Forest**: one or more domains that share a schema, a configuration and a **global catalog** (an index of every object in the forest). Domains can form **trees**, a parent and its children such as `contoso.com` and `eu.contoso.com`.
- **Trust**: a relationship that lets accounts from one domain be authenticated in another. Every domain inside an on-premises forest trusts the others through automatic two-way **transitive** trusts (if A trusts B and B trusts C, A trusts C). Separate forests can be linked by a **forest trust**.
- **LDAP** (Lightweight Directory Access Protocol, the Internet standard for reading and writing directories modelled on the X.500 directory standards): how programs query AD, on TCP port 389.
- **OU** (organizational unit): a folder-like container inside a domain. OUs exist to delegate administration and to target policy.
- **GPO** (Group Policy Object): a bundle of settings stored in AD and linked to a site, a domain or an OU; machines and users under that link apply it at startup and sign-in.

**Animation: One forest, two domains, and where the pieces live**
1. A forest holds one or more domains. The first domain is the forest root; eu.contoso.com was added as a child and got an automatic two-way transitive trust.
2. Each domain has domain controllers. Each DC keeps a full copy of its domain's directory in ntds.dit, and changes replicate to every DC in the domain.
3. Inside the domain, OUs group objects. A GPO linked to the Finance laptops OU configures every computer placed there.
4. Ana's laptop talks to a DC: LDAP to look things up, Kerberos to sign in. Whoever controls the DCs controls every answer the laptop gets.

Why attackers care: AD is the one place that decides **who is who** and **who may do what** for thousands of machines. Control a DC, or anything that can write to the directory, and you control everyone who trusts it. Defenders call the DCs and everything that can control them **Tier 0** (lesson 14).

The directory is also readable. By design, any authenticated domain user can query most of it over LDAP, because laptops need to look up users, groups and services. That is convenient for applications and for attackers doing **reconnaissance** (mapping the target), and it is just as useful to you: everything below can be audited from a normal admin workstation with read-only queries.

```
# Read-only: describe the forest and domain you are in (RSAT ActiveDirectory module)
Import-Module ActiveDirectory

Get-ADForest | Select-Object Name, RootDomain, Domains, GlobalCatalogs
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode, PDCEmulator
Get-ADDomainController -Filter * | Select-Object HostName, Site, IsGlobalCatalog, OperatingSystem

# Trusts this domain has with other domains or forests
Get-ADTrust -Filter * | Select-Object Name, Direction, ForestTransitive

# OUs and the GPOs linked to each one
Get-ADOrganizationalUnit -Filter * -Properties gPLink | Select-Object DistinguishedName, gPLink
```
*Audit queries a defender runs first. The ActiveDirectory module ships with RSAT (Remote Server Administration Tools).*

> **warn:** A domain is not a wall. Domains in one forest trust each other automatically, and the Enterprise Admins group of the forest root is an administrator in every domain (next lesson). Plan protection for the whole forest, not one domain at a time.

> **key:** AD is a replicated database of identities and rules. DCs hold it, LDAP reads it, Kerberos and NTLM use it to sign people in, and GPOs push its settings to machines. Every attack in this course either steals proof of an identity or gains the right to write to this database.

**Quiz:** An attacker has a normal domain user account and no admin rights anywhere. What can they usually do with LDAP?
A. Read most of the directory: users, groups, computers, SPNs and many attributes
B. Nothing: LDAP requires Domain Admin rights
C. Write any attribute of any object
D. Only read their own account

*Answer:* A. Read most of the directory: users, groups, computers, SPNs and many attributes. Most of AD is readable by any authenticated user because clients need it. That is why reconnaissance needs no privileges, and why defenders should run the same queries first.

**Quiz:** Contoso links a GPO that turns on detailed audit logging to the OU 'Finance laptops'. Ana's laptop sits in the OU 'Sales laptops'. Does Ana's laptop get the setting?
A. Yes, every GPO applies to every machine in the forest
B. Only after the DC restarts
C. No, unless the same GPO is also linked at the domain, the site or an OU above Sales laptops
D. Yes, because Ana is in the Finance group

*Answer:* C. No, unless the same GPO is also linked at the domain, the site or an OU above Sales laptops. Computer settings apply by where the computer object sits: its site, its domain and its OU chain. Group membership of the user does not move the computer into Finance.

## Lesson 2: Privileged groups, and why so many paths lead to Domain Admins

Microsoft's own guidance names three built-in groups as the most powerful in AD, plus a fourth:
- **Enterprise Admins** (EA): lives only in the forest root domain and can make forest-wide changes, such as adding domains or creating forest trusts. By default it is a member of the built-in Administrators group of **every** domain in the forest.
- **Domain Admins** (DA): one per domain, RID 512 (recall SIDs from the Windows course). It is a member of its domain's Administrators group and of the local Administrators group on **every** domain-joined computer.
- **Administrators** (built-in, BA): the group that actually holds most rights on directory objects and on the DCs.
- **Schema Admins**: can change the schema, the rules for the whole forest.

Tiny example: Ana is added to Domain Admins to fix one printer queue. Ana's account is now an administrator of all 3,600 machines, including every DC.

Below them sit the **operator groups**, built in for delegation: **Account Operators** (administer users and groups), **Backup Operators** (may bypass file security to back up or restore), **Server Operators** and **Print Operators**. They look modest, but Backup Operators, for example, may sign in locally to DCs and back up any file regardless of its permissions, so attackers treat these groups as stepping stones.

**Why paths converge.** Groups **nest**: if group A is a member of group B, every member of A gets B's rights. Nesting is invisible in a quick glance at a group, so an account can be a Domain Admin through three levels of groups nobody remembers creating. Add machines where admins have signed in (their credentials sit in LSASS memory, recall the Windows course) and objects whose permissions let one user change another, and you get many routes that all end at DA. Lesson 11 turns those routes into a graph.

**Animation: Nesting: how Ben becomes an admin of every machine**
1. Ben is in Helpdesk-L2. On its own that group has no special rights.
2. Years ago someone nested Helpdesk-L2 inside IT-Server-Ops to save time.
3. And IT-Server-Ops was nested in Domain Admins. Ben is now effectively a Domain Admin, and no single group page shows it.
4. Domain Admins sits in the domain's Administrators group and every computer's local Administrators group. Ben's phished laptop is now a path to the whole domain.

**AdminSDHolder.** Because people with delegated rights could otherwise grant themselves control over admin accounts, AD protects a fixed list of accounts and groups (Administrators, Domain Admins, Enterprise Admins, Schema Admins, the operator groups, krbtgt and others). A process called **SDProp** runs every 60 minutes by default on the DC holding the PDC emulator role (one DC per domain that plays the part of the old Windows NT primary domain controller, PDC) and resets the permissions on those protected objects to match a template object, `CN=AdminSDHolder,CN=System` in the domain. The flip side: anyone who can edit the AdminSDHolder object can plant a permission that SDProp copies onto every admin account each hour, so its permissions deserve the same monitoring as Domain Admins membership.

**Detection.** Additions to security groups are logged on DCs: for example event **4732** for a member added to a security-enabled local group such as Administrators, **4728** for a global group such as Domain Admins, and **4756** for a universal group such as Enterprise Admins. Alert on any change to the privileged groups and to AdminSDHolder.

```
# Who is really in the privileged groups? -Recursive expands nested groups.
$groups = 'Domain Admins','Enterprise Admins','Schema Admins','Administrators',
          'Account Operators','Backup Operators','Server Operators','Print Operators'
foreach ($g in $groups) {
    try {
        Get-ADGroupMember -Identity $g -Recursive |
            Select-Object @{n='Group';e={$g}}, SamAccountName, objectClass
    } catch {
        Write-Warning "$g not found here (Enterprise and Schema Admins live in the forest root)"
    }
}
```
*Read-only. Run it monthly and diff the output: every name should have a ticket explaining why it is there.*

**Predict:** Microsoft recommends that Domain Admins membership be needed only in 'break glass' situations. Contoso has 41 Domain Admins, most of whom sign in to their own laptops with those accounts every day. Before reading on, how many machines does an attacker need to compromise to get Domain Admin?

*Answer:* Potentially just **one**: any laptop where one of those 41 accounts has signed in interactively. With local admin there, the attacker can read the cached credential material from LSASS (Windows course, lesson 8) and replay it.

That is why the fix is not only fewer admins but **separate accounts**: Ana's daily account reads email; Ana's admin account signs in only to admin systems. Lesson 14 formalises this as tiering.

> **key:** Enterprise Admins, Domain Admins and built-in Administrators each control the domain (EA the whole forest). Nesting hides membership, and every machine an admin signs in to becomes a place to steal that admin. Keep these groups nearly empty and audit them recursively.

**Quiz:** Which statement about Enterprise Admins is correct by default?
A. It exists in every domain
B. It is a member of the built-in Administrators group in every domain of the forest
C. It has no rights outside the schema
D. It is the same group as Domain Admins with a different name

*Answer:* B. It is a member of the built-in Administrators group in every domain of the forest. Enterprise Admins lives in the forest root and is nested into each domain's Administrators group, which is why compromising it gives every domain.

**Quiz:** An attacker adds a permission to the AdminSDHolder object granting their account full control. What happens within about an hour?
A. Nothing, AdminSDHolder is only a template for new domains
B. The DC deletes the attacker's account
C. Windows Defender blocks the change
D. SDProp copies the AdminSDHolder permissions onto protected accounts and groups, so the attacker gains control of them

*Answer:* D. SDProp copies the AdminSDHolder permissions onto protected accounts and groups, so the attacker gains control of them. SDProp resets protected objects to the AdminSDHolder template every 60 minutes by default. A planted entry is copied to every admin account and group, which makes AdminSDHolder a persistence target to monitor.

## Lesson 3: NTLM: challenge and response, and why the hash is enough

Recall from the privilege escalation course (lesson 9): **NTLM** (NT LAN Manager: the authentication family from Windows NT, grown out of the older LAN Manager product) is a **challenge-response** protocol. The server sends a random number, the client proves it knows a secret by transforming that number with the secret, and the secret itself never crosses the wire. Kerberos is preferred in a domain, but Windows still falls back to NTLM, for example when you connect to a share by IP address instead of by name, or in workgroups.

Tiny example: Ana opens `\\10.0.0.20\finance` (an IP address, so no Kerberos). The file server says "prove it: here is 1122334455667788". Ana's PC answers with a 16-byte proof (plus a client blob) computed from Ana's password hash. The file server cannot check the answer itself, so it asks a DC.

**Animation: NTLM with a domain account: three messages plus a DC check**
1. The client opens with NEGOTIATE, listing the features it supports. No secret yet.
2. The server answers with an 8-byte random server challenge. Fresh randomness is what stops an old answer being replayed.
3. The client computes the response from the challenge and the NT hash of Ana's password, which LSASS keeps after sign-in, and sends it with the user name.
4. The server passes the three items to a DC (pass-through authentication). The DC recomputes from its stored hash, compares, and logs event 4776.

The secret both sides use is the **NT hash**: MD4 of the password encoded in UTF-16 (the MS-NLMP specification writes it `MD4(UNICODE(Passwd))`). It has **no salt**, so the same password gives the same hash on every account (recall salts from the authentication course).

- **NTLMv1** splits the NT hash into three DES keys and DES-encrypts the 8-byte challenge with each. DES (the Data Encryption Standard) has 56-bit keys and is long broken, so v1 is far weaker. Microsoft deprecated every NTLM version in June 2024 and removed NTLMv1 from Windows 11 version 24H2 and Windows Server 2025.
- **NTLMv2** first derives a per-user key, `NTOWFv2 = HMAC_MD5(NT hash, uppercase(user) + domain)`, then computes `HMAC_MD5(key, server challenge + client blob)`. The client blob adds a client challenge and a timestamp. HMAC (keyed hash, recall the crypto course) makes the response depend on the whole message.

Both share one property that matters more than the maths: **the only secret input is the stored hash**. The password is never needed.

```
import hmac, hashlib

def ntowf_v2(nt_hash, user, domain):
    # MS-NLMP: NTOWFv2 = HMAC_MD5(NT hash, UNICODE(Uppercase(User) + UserDom))
    data = (user.upper() + domain).encode("utf-16-le")
    return hmac.new(nt_hash, data, hashlib.md5).digest()

def nt_proof(nt_hash, user, domain, server_challenge, blob):
    key = ntowf_v2(nt_hash, user, domain)
    return hmac.new(key, server_challenge + blob, hashlib.md5).digest()

# The DC stores Ana's NT hash, not the password (made-up example value)
stored_nt_hash = bytes.fromhex("0f1e2d3c4b5a69788796a5b4c3d2e1f0")
challenge = bytes.fromhex("1122334455667788")   # 8 random bytes from the server
blob = bytes.fromhex("0101000000000000aabbccddeeff0011")  # simplified client blob

# Client side: computed from the hash LSASS keeps for Ana
response = nt_proof(stored_nt_hash, "ana", "CONTOSO", challenge, blob)
# DC side: recomputes from its own copy and compares
expected = nt_proof(stored_nt_hash, "ana", "CONTOSO", challenge, blob)
print("response :", response.hex()[:16], "...")
print("match    :", hmac.compare_digest(response, expected))
# A new challenge gives a different response, so an old one cannot be replayed
other = nt_proof(stored_nt_hash, "ana", "CONTOSO", bytes.fromhex("8877665544332211"), blob)
print("new chal :", other.hex()[:16], "...")
# output:
# response : 8430bd811dbefb61 ...
# match    : True
# new chal : 1309dd5703bd0029 ...
```
*The NTLMv2 verification step from MS-NLMP, runnable with the Python standard library. The real blob also carries a timestamp and the server's name.*

**Animation: Where the password is (not) used**
1. Everything starts from the stored NT hash. The DC has it in ntds.dit; Ana's PC has it in LSASS after sign-in.
2. The only fresh input comes from the server. It makes each response single-use.
3. NTLMv2 mixes in the user and domain names. Still derived only from the hash.
4. The response. Anyone holding the hash can compute this for any challenge: that is pass the hash.
5. The DC recomputes and compares. It cannot tell whether the client typed a password or replayed a stolen hash.

**Defender view.**
- *Why it matters*: a stolen NT hash works as a password (pass the hash, covered from the defender's side in the privilege escalation course, lesson 9), and NTLMv1 responses captured on the network can be reversed to the hash; a captured NTLMv2 response cannot be passed like a hash, only relayed live (lesson 4) or cracked offline if the password is weak.
- *Prevent*: set **Network security: LAN Manager authentication level** to send NTLMv2 only and refuse LM and NTLM (v1); prefer Kerberos by connecting with names, not IP addresses; put admins in **Protected Users**, which stops NTLM for them (lesson 14); and work toward restricting NTLM with the built-in NTLM auditing and blocking policies (Microsoft plans to disable network NTLM by default in a future Windows Server release).
- *Detect*: DCs log **4776** for every NTLM credential validation of a domain account, with the source workstation; failures carry codes such as `0xC000006A` (bad password). On the target, **4624** shows the authentication package, and for NTLM the package name `NTLM V1` or `NTLM V2`. Hunt for NTLM V1 at all, and for NTLM logons by admin accounts.

```
# On each server (DCs included): which accounts log on here with NTLMv1? (4624 lists the package name)
Get-WinEvent -LogName Security -FilterXPath "*[System[EventID=4624] and EventData[Data[@Name='LmPackageName']='NTLM V1']]" -MaxEvents 200 |
  ForEach-Object {
    $d = @{}; ([xml]$_.ToXml()).Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
    [pscustomobject]@{ Time = $_.TimeCreated; User = $d.TargetUserName; From = $d.WorkstationName; IP = $d.IpAddress }
  }
```
*Read-only. Microsoft's NTLMv1 audit guidance uses 4624 events with Package Name NTLM V1 to find what still depends on it.*

> **key:** NTLM never sends the password, but its proof is computed only from the unsalted NT hash plus a server challenge. So the hash is the password. Move to NTLMv2 only, then to Kerberos, and watch 4776 and the 4624 package name.

**Quiz:** Why does a fresh 8-byte server challenge NOT protect against pass the hash?
A. Because the challenge is sent in plaintext
B. Because the attacker who holds the NT hash can compute a valid response to any new challenge
C. Because 8 bytes is too short
D. Because the DC ignores the challenge

*Answer:* B. Because the attacker who holds the NT hash can compute a valid response to any new challenge. The challenge stops replay of an old response. It does nothing against someone who has the hash itself, because the hash is the only secret input.

**Quiz:** An NTLM sign-in by a domain account to a file server is logged where?
A. 4776 on the DC that validated the credentials, and 4624 on the file server
B. Only on the client
C. Only in the file server's System log
D. Nowhere; NTLM is not audited

*Answer:* A. 4776 on the DC that validated the credentials, and 4624 on the file server. The DC is authoritative for domain accounts and logs 4776 with the source workstation. The file server logs the resulting logon as 4624, which names the NTLM package used.

## Lesson 4: NTLM relay: forwarding someone else's login, and how signing stops it

NTLM proves "the person at the other end knows the hash", but nothing in the basic exchange proves **which server** the client meant to talk to. A machine in the middle can therefore pass the messages along: it receives the server's challenge, hands it to the victim, takes the victim's response and gives it back to the server. The server sees a valid response and logs the attacker in **as the victim**. This is **NTLM relay** (ATT&CK T1557.001 covers the common variant). The attacker never learns the hash; they borrow one live sign-in.

Tiny example: Ana mistypes a share name, `\\fileserv`. DNS has no such host, so Windows falls back to **LLMNR** (Link-Local Multicast Name Resolution) and **NBT-NS** (NetBIOS Name Service; NetBIOS is an old naming and session service for local networks that Windows still supports), which ask the whole local network "who is fileserv?". A rogue machine answers "me", and Ana's PC starts NTLM authentication with it.

**Animation: A relay: the attacker is a middleman for one sign-in**
1. Name resolution falls back to LLMNR or NBT-NS, which anyone on the subnet can answer. The rogue host claims the name.
2. Ana's PC begins NTLM with the rogue host, which opens its own connection to a real server and copies the message.
3. The real server's challenge is handed to Ana's PC unchanged.
4. Ana's PC answers the challenge; the answer is forwarded. The server validates it with the DC and logs the rogue host in as Ana.
5. Without signing, the session is not tied to Ana's key, so the attacker can now send any request with Ana's rights.
6. With SMB signing required, every message must carry a signature made with a session key derived from Ana's secret. The relayer never had it, so its requests fail.

**The fixes all bind the sign-in to something the middleman lacks.**
- **SMB signing**: every SMB message carries a signature (HMAC-SHA256 or AES based) keyed by the session key. Microsoft notes the signature also confirms sender and receiver and prevents relay. DCs require it by default, as does Windows 11 24H2 (Pro and up; Server 2025: outbound); set **Microsoft network server: Digitally sign communications (always)** everywhere.
- **LDAP signing and channel binding** on DCs: reject unsigned LDAP binds and require the TLS channel binding token for LDAPS, so a relayed login cannot be used to write to the directory. With LDAP diagnostic logging on, DCs log event **2889** for clients that bind without signing.
- **EPA** (Extended Protection for Authentication) for web servers: the client folds a **channel binding token** (CBT, a value tied to the TLS connection it actually opened) into its authentication. The relayer's TLS connection to the server has a different CBT, so the server refuses.
- Remove the bait: disable LLMNR and NBT-NS where they are not needed, and reduce NTLM itself.

**Real case: PetitPotam (2021).** Microsoft's advisory KB5005413 describes PetitPotam as "a classic NTLM relay attack" that can be used against domain controllers. The pattern: an attacker **coerces** a server (PetitPotam abuses the MS-EFSR file encryption interface; the printer bug and DFSCoerce do the same through other RPC interfaces), which Microsoft notes can be a domain controller, into authenticating to a machine the attacker controls, then relays that machine-account login to the HTTP enrollment pages of **AD CS** (Active Directory Certificate Services, lesson 12) to request a certificate in the server's name. SpecterOps, a security firm, had documented relay to those pages weeks earlier as ESC8. Microsoft's primary mitigation is to **enable EPA and require HTTPS** on Certificate Authority Web Enrollment and Certificate Enrollment Web Service, and to disable NTLM where possible.

**Detect relay**: a 4624 network logon (type 3) with NTLM whose source IP does not belong to the account's own machine (a computer account logging on from somewhere else is a strong signal), 4776 from unexpected workstations, LLMNR or NBT-NS responses from hosts that are not DNS servers, and 2889 events on DCs.

```
# Is SMB signing required on this server and client? (read-only)
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EncryptData
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature

# Policy-backed registry values (1 = required)
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\LanManServer\Parameters' -Name RequireSecuritySignature
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\LanManWorkstation\Parameters' -Name RequireSecuritySignature

# On a DC: is LDAP signing required? (LDAPServerIntegrity 2 = require signing)
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' -Name LDAPServerIntegrity -ErrorAction SilentlyContinue
```
*Read-only checks. The two RequireSecuritySignature values are the ones behind the 'Digitally sign communications (always)' policies.*

**Predict:** Contoso requires SMB signing everywhere but leaves the AD CS web enrollment page on plain HTTP with NTLM and no EPA. Is the network safe from relay?

*Answer:* No. Relay works **across protocols**: the victim's NTLM response can be forwarded into any service that accepts NTLM without binding it to the channel. SMB signing protects SMB. An HTTP endpoint without EPA, or LDAP without signing and channel binding, is still a landing spot. That is exactly the PetitPotam to AD CS path, which is why Microsoft's fix targets the web enrollment endpoints.

> **key:** Relay borrows a live NTLM sign-in instead of stealing a hash. It is stopped by binding authentication to the session or channel: SMB signing, LDAP signing and channel binding, and EPA on HTTPS. Then remove the bait: LLMNR, NBT-NS and NTLM itself. To respond, isolate the rogue host, review what the relayed identity did on the target, and revoke any certificate issued through a relayed login.

**Quiz:** Why does requiring SMB signing defeat an SMB relay even though the relayed AUTHENTICATE message was valid?
A. Signing encrypts the challenge so it cannot be copied
B. Signing blocks LLMNR
C. Messages after sign-in must be signed with a session key derived from the victim's secret, which the relayer never learns
D. Signing forces Kerberos for every connection

*Answer:* C. Messages after sign-in must be signed with a session key derived from the victim's secret, which the relayer never learns. The relayer can forward the authentication but cannot compute the session key. Without it, it cannot produce valid signatures on the requests it wants to send.

**Quiz:** Which control is Microsoft's primary mitigation for PetitPotam-style relay to AD CS web enrollment?
A. Disable Kerberos on the CA
B. Add the CA to Protected Users
C. Rotate the krbtgt password
D. Enable EPA and require HTTPS on the enrollment services

*Answer:* D. Enable EPA and require HTTPS on the enrollment services. KB5005413 recommends enabling Extended Protection for Authentication and disabling HTTP on the AD CS web enrollment services, so a relayed login fails the channel binding check.

## Lesson 5: Kerberos from zero: KDC, tickets, krbtgt and the PAC

**Kerberos** is the default sign-in protocol in a domain. RFC 4120, the standard for version 5, says the name is adopted from the three-headed dog that guards Hades in Greek myth; the protocol has three parties: the **client**, the **service** and the **KDC** (Key Distribution Center) that both trust. In AD the KDC runs on every DC and uses the directory as its account database.

The core idea: instead of the password travelling to every server, the KDC hands out **tickets**, small encrypted packages that say "this is Ana, valid until 18:00", locked so that only the intended receiver can open them. Every account has a long-term **key** derived from its password, and the KDC knows all of them.

Tiny example: Ana signs in at 08:00 and opens the finance share, the intranet and SQL reports by 08:10. Ana typed the password once. Everything else used tickets.

Two exchanges, then the visit:
- **AS exchange** (Authentication Service): Ana's PC sends **AS-REQ** with **pre-authentication**, a timestamp encrypted with Ana's key, proving Ana knows the password. The KDC answers **AS-REP** with a **TGT** (ticket-granting ticket) and a session key.
- **TGS exchange** (Ticket-Granting Service): to reach a service, the PC sends **TGS-REQ** with the TGT and the service's **SPN** (Service Principal Name, the name a client uses for one instance of a service, such as `MSSQLSvc/sql01.contoso.com:1433`). The KDC answers **TGS-REP** with a **service ticket** for that SPN.
- **AP exchange** (application): the PC presents the service ticket in **AP-REQ** to the server.

The keys are the whole story. The TGT is encrypted with the key of **krbtgt**, the KDC's own account (RFC 4120 reserves the name krbtgt for the ticket-granting service). A service ticket is encrypted with the key of the **account that owns the SPN**.

**Animation: One sign-in and one service visit, message by message**
1. Pre-authentication: Ana's PC encrypts the current time with the key derived from Ana's password. Only someone who knows the password can do this.
2. The KDC decrypts the timestamp, checks it is within the allowed clock skew (typically 5 minutes), and returns a TGT locked with the krbtgt key, plus a session key locked with Ana's key. DC logs 4768.
3. To reach SQL01, the PC presents the TGT and names the SPN. It does not need Ana's password again.
4. The KDC opens the TGT with the krbtgt key, finds who owns the SPN, and returns a service ticket locked with that account's key. DC logs 4769.
5. SQL01 opens the ticket with its own key, reads who Ana is and Ana's groups, and lets Ana in. It did not have to call the DC.

**Animation: Which key locks which piece**
1. Five pieces, and the key behind each. The pre-auth timestamp (PA-TS) and the AS-REP session key are locked with Ana's key, which comes from Ana's password.
2. Every TGT in the domain is locked with one key: krbtgt's. Whoever has that key can mint TGTs for anyone (golden ticket, lesson 9).
3. A service ticket is locked with the key of the account that owns the SPN. If that account is a user with a weak password, the ticket can be cracked offline (Kerberoasting, next lesson).
4. Inside tickets sits the PAC, carrying the user's SIDs and groups. It has a server signature plus signatures made with the krbtgt key, so a holder of the service key alone cannot forge a fully valid PAC.

**The PAC** (Privilege Attribute Certificate, Microsoft's extension defined in MS-PAC) is the authorization part of a Windows ticket: the user's SID, group memberships and related data. The KDC signs it: a **server signature** with the service's key and a **KDC signature** with the krbtgt key, which only the KDC has. Since the 2020 to 2023 hardening updates the KDC also adds a ticket signature and a signature over the full PAC, both with the krbtgt key. A server normally trusts the PAC it can verify with its own key and only goes back to a DC when it needs to validate the KDC signature. Keep this in mind for silver tickets.

**What the DC logs.** On DCs, **Audit Kerberos Authentication Service** produces **4768** (TGT requested, with the pre-authentication type and encryption type) and **4771** (pre-authentication failed; failure code `0x18` means wrong password). **Audit Kerberos Service Ticket Operations** produces **4769** (service ticket requested, with the service name and the ticket encryption type). These three event IDs carry most Kerberos detections in this course.

```
<!-- 4769 on DC01, abridged from Microsoft's sample (Windows Server 2016+ after January 2025 updates) -->
<EventID>4769</EventID>
<Computer>DC01.contoso.local</Computer>
<Data Name="TargetUserName">duser@CONTOSO.LOCAL</Data>      <!-- who asked -->
<Data Name="ServiceName">krbtgt</Data>                        <!-- which SPN owner -->
<Data Name="ServiceSid">S-1-5-21-3114123713-1067509961-1646476345-502</Data>
<Data Name="TicketOptions">0x40810000</Data>
<Data Name="TicketEncryptionType">0x12</Data>                 <!-- 0x12 = AES256 -->
<Data Name="IpAddress">::ffff:172.27.248.104</Data>
<Data Name="Status">0x0</Data>                                 <!-- success -->
<Data Name="ServiceAvailableKeys">AES-SHA1, RC4</Data>
<Data Name="SessionKeyEncryptionType">0x12</Data>
```
*Note RID 502 on the krbtgt SID. Encryption types: 0x11 and 0x12 are AES, 0x17 is RC4-HMAC, 0x1 and 0x3 are DES.*

```
C:\> klist

Current LogonId is 0:0x3e7a1
Cached Tickets: (2)

#0>  Client: ana @ CONTOSO.COM
     Server: krbtgt/CONTOSO.COM @ CONTOSO.COM
     KerbTicket Encryption Type: AES-256-CTS-HMAC-SHA1-96
     ...
#1>  Client: ana @ CONTOSO.COM
     Server: MSSQLSvc/sql01.contoso.com:1433 @ CONTOSO.COM
     KerbTicket Encryption Type: AES-256-CTS-HMAC-SHA1-96
```
*klist (built into Windows) lists your own cached tickets: the TGT (server krbtgt) and one service ticket. Output abridged and illustrative.*

> **key:** Kerberos runs on keys derived from passwords. The TGT is locked with krbtgt's key; each service ticket is locked with the key of the account owning the SPN; the PAC inside carries groups and two signatures. Nearly every Kerberos attack is 'get one of those keys' or 'abuse who may ask for which ticket'.

**Quiz:** SQL01 receives Ana's service ticket. What does it need to read who Ana is?
A. Its own long-term key, because the ticket was encrypted with the SQL service account's key
B. A live call to the DC for every connection
C. Ana's password
D. The krbtgt key

*Answer:* A. Its own long-term key, because the ticket was encrypted with the SQL service account's key. The KDC encrypted the ticket with the key of the account that owns the SPN, so SQL01 decrypts it locally. That is Kerberos' efficiency gain over NTLM pass-through, and the reason a stolen service key is so powerful.

**Quiz:** A DC shows a burst of 4771 events with failure code 0x18 for many different users from one IP. What is the most likely reading?
A. Clock skew on the DC
B. Users whose tickets expired normally
C. Password guessing over Kerberos: wrong passwords in pre-authentication
D. A replication error

*Answer:* C. Password guessing over Kerberos: wrong passwords in pre-authentication. 4771 means pre-authentication failed and 0x18 is KDC_ERR_PREAUTH_FAILED, the wrong password. Many users from one source is the shape of password spraying (lesson 7).

## Lesson 6: Kerberoasting: service tickets that can be cracked offline

Recall from the last lesson: a service ticket is locked with the key of the account that owns the SPN, and that key comes from the account's password. Now add one design fact: **any authenticated user may request a service ticket for any SPN**. The KDC's job is to say who you are; whether you may actually use SQL is the SQL server's decision, made later.

Put together, that is **Kerberoasting** (ATT&CK T1558.003): ask the KDC for tickets for SPNs owned by **user** accounts, carry the tickets away, and guess passwords against them **offline**. Each guess is tested by trying to decrypt the ticket; no traffic reaches the DC, so lockout never triggers and nothing is logged per guess. ATT&CK's references credit the security researcher Tim Medin with presenting it in 2014, in a talk titled "Attacking Kerberos - Kicking the Guard Dog of Hades".

Tiny example: `svc_sql` runs SQL Server and owns `MSSQLSvc/sql01.contoso.com:1433`. Its password, `Summer2019!`, was set by hand seven years ago and never changed. Any of Contoso's 3,000 users can get a ticket encrypted with that password's key.

**Animation: Kerberoasting from the defender's seat**
1. Step 1 is ordinary reconnaissance: an LDAP query for user accounts with a servicePrincipalName. Any user can run it.
2. A normal TGS request. The KDC issues the ticket and logs 4769. If svc_sql still allows RC4, the ticket encryption type is 0x17.
3. The ticket leaves the network. From here on, the DC sees nothing.
4. Guessing is offline: derive a key from each candidate password and try to decrypt. A weak or old password falls; a long random one does not.

**Why RC4 makes it worse.** For the RC4-HMAC encryption type, the Kerberos key *is* the NT hash: RFC 4757 defines it as `MD4(UNICODE(password))`, one fast unsalted hash per guess, the same value NTLM uses. For AES types, RFC 3962 derives the key with PBKDF2 (recall slow password hashing from the crypto course) using a salt and, by default, 4,096 iterations, so each guess costs thousands of hash operations. AES slows cracking a lot; it does **not** rescue `Summer2019!`, because wordlists try such passwords first.

Microsoft's own RC4 remediation guide says the RC4 default "can be abused to carry out an attack method known as Kerberoasting". In November 2022 Microsoft changed the default for accounts without an explicit setting to AES session keys, but service tickets for those accounts could still use RC4. Since April 2026 (KB5073381) DCs assume AES only unless an administrator explicitly allows RC4.

**Real case: Conti.** CISA, FBI and NSA's Conti advisory (AA21-265A) reports that Conti ransomware actors "use Kerberos attacks to attempt to get the Admin hash", mapped to Kerberoasting, alongside Mimikatz for credential theft.

**Animation: Exhausting every password: length versus guessing speed**
1. Illustrative model: an offline rig testing 10 billion guesses per second (an assumption, not a benchmark). 8 random printable characters fall in about 8 days (y = -1.7); 12 take about 1.7 million years.
2. Drag the rate down 1,000 times, the kind of gap a slow salted key derivation creates. 8 random characters now take about 21 years. Slower hashing buys time, length buys far more.
3. Even at 100 trillion guesses per second, 25 random characters stay out of reach (about 10^28 years). Real human passwords are not random, so wordlists beat these curves badly.

**Defender view.**
- *Prevent*: run services as **gMSAs** (group Managed Service Accounts: Windows generates the password and changes it automatically, every 30 days by default, so there is nothing human to guess). Where a user account must own an SPN, give it a long random password (ATT&CK suggests 25+ characters) and rotate it. Allow **AES only** for service accounts. Keep service accounts out of Domain Admins and other privileged groups. Delete SPNs nobody uses.
- *Detect*: on DCs, **4769** where the ticket encryption type is **0x17** for a service whose name does not end in `$` (computer accounts have random, auto-rotated passwords), in a domain that otherwise uses 0x11 and 0x12; one account requesting tickets for many different SPNs in a short window (the main signal once RC4 is gone, because AES tickets can still be cracked, only more slowly); 5136 for an SPN suddenly added to a user account (targeted Kerberoasting, using the write rights of lesson 11); requests for SPNs nobody normally uses.
- *Respond*: reset the targeted service account's password (or move it to a gMSA), then hunt for that account signing in from new places.

```
# User accounts that own an SPN: each one is a Kerberoasting target.
Get-ADUser -LDAPFilter '(&(servicePrincipalName=*)(!(sAMAccountName=krbtgt)))' -Properties servicePrincipalName, pwdLastSet, 'msDS-SupportedEncryptionTypes', memberOf |
  Select-Object SamAccountName,
    @{n='PasswordSet'; e={[datetime]::FromFileTime($_.pwdLastSet)}},
    @{n='EncTypes'; e={$_.'msDS-SupportedEncryptionTypes'}},
    @{n='Groups'; e={$_.memberOf.Count}},
    @{n='SPNs'; e={$_.servicePrincipalName -join '; '}} |
  Sort-Object PasswordSet

# On a DC: RC4 service tickets in the last 500 4769 events, grouped by requester
Get-WinEvent -LogName Security -FilterXPath "*[System[EventID=4769] and EventData[Data[@Name='TicketEncryptionType']='0x17']]" -MaxEvents 500 |
  ForEach-Object {
    $d = @{}; ([xml]$_.ToXml()).Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
    [pscustomobject]@{ Requester = $d.TargetUserName; Service = $d.ServiceName }
  } | Where-Object { $_.Service -notlike '*$' } |
  Group-Object Requester | Sort-Object Count -Descending | Select-Object Count, Name
```
*Read-only. Old PasswordSet dates and EncTypes that still allow RC4 mark the accounts to fix first.*

```
title: Kerberos service ticket with RC4 for a user-owned SPN
id: 7a4c4a8f-2998-46b4-b6b4-62c0f979edc3
status: experimental
description: >
  TGS request (4769) that succeeded with RC4-HMAC (0x17) for a service
  whose account is not a computer account. In an AES-only domain this is
  a strong Kerberoasting signal.
references:
  - https://attack.mitre.org/techniques/T1558/003/
tags:
  - attack.credential-access
  - attack.t1558.003
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4769
    TicketEncryptionType: '0x17'
    Status: '0x0'
  filter_computer_accounts:
    ServiceName|endswith: '$'
  filter_krbtgt:
    ServiceName: 'krbtgt'
  condition: selection and not 1 of filter_*
falsepositives:
  - Legacy applications or appliances that only support RC4
level: medium
```
*A Sigma rule (Sigma: a generic, open signature format for SIEM systems, converted into each SIEM's query language). Modelled on SigmaHQ's public RC4 rule; pair it with a count-based rule on distinct SPNs per requester.*

> **warn:** Moving a service account to AES is not a fix by itself. An AES ticket for `Summer2019!` is still crackable; it only costs more per guess. The fix is a password nobody can guess: a gMSA or a long random secret.

> **key:** Kerberoasting works because any user may request any service ticket and the ticket is locked with a key derived from the service account's password. Remove human passwords from service accounts (gMSA), drop RC4, keep them unprivileged, and alert on RC4 4769s for user-owned SPNs.

**Quiz:** Why is Kerberoasting invisible to account lockout?
A. Service accounts are exempt from lockout policy
B. The guessing happens offline against a ticket the attacker already holds, so no failed sign-in reaches the DC
C. Kerberos has no failure events
D. Lockout only applies to NTLM

*Answer:* B. The guessing happens offline against a ticket the attacker already holds, so no failed sign-in reaches the DC. Requesting the ticket is a single successful 4769. Every guess afterwards is a local decryption attempt on the attacker's own hardware.

**Quiz:** Contoso enforces AES for all service tickets. The svc_backup account (SPN set, password 'Backup2016') still worries you. Why?
A. AES tickets cannot be requested by normal users
B. AES tickets are encrypted with krbtgt instead
C. It does not: AES fully prevents Kerberoasting
D. AES makes each guess slower, but a short dictionary-style password is still cracked quickly from wordlists

*Answer:* D. AES makes each guess slower, but a short dictionary-style password is still cracked quickly from wordlists. AES with PBKDF2 raises the cost per guess, but wordlists try 'Backup2016' style passwords early. The password itself must be long and random, ideally managed by Windows as a gMSA.

## Lesson 7: AS-REP roasting and password spraying against AD

Pre-authentication (lesson 5) makes the client prove it knows the password **before** the KDC replies. Some accounts have it switched off with the userAccountControl flag **DONT_REQ_PREAUTH** (0x400000, shown in the GUI as "Do not require Kerberos preauthentication"), usually for an old application that could not do it.

For those accounts, anyone can send an AS-REQ naming them and receive an AS-REP whose session-key part is encrypted with the account's password-derived key. RFC 4120 itself warns that without pre-authentication "an attacker can send a KRB_AS_REQ message to get known plaintext in order to attack the principal's key". Cracking it offline is **AS-REP roasting** (ATT&CK T1558.004): the same offline guessing as Kerberoasting, but it does not even need a valid domain account if the attacker knows the user name.

Tiny example: `scanner01`, created in 2012 for a document scanner, has pre-auth disabled and the password `Scanner1`. One unauthenticated packet to port 88 later, an attacker holds material to crack at leisure.

**Defender view for AS-REP roasting.**
- *Prevent*: pre-authentication is on by default; find every account with DONT_REQ_PREAUTH and turn it back on, or give the account a long random password if the old system truly needs it.
- *Detect*: **4768** with **Pre-Authentication Type 0** (Microsoft's event guide calls any account using it "a security risk"); changes to the flag show in **4738** (user account changed) as 'Don't Require Preauth' enabled. Note that **4771** is never generated for these accounts, because there is no pre-authentication to fail.

**Password spraying** (ATT&CK T1110.003, recall the authentication course: one common password against many accounts) has a Kerberos flavour in AD. ATT&CK notes attackers spray over LDAP and Kerberos because those attempts are less likely to raise the familiar logon failure **4625**. On DCs the signals are:
- Kerberos: **4771** with failure code **0x18** (wrong password) for many accounts from one source; **4768** failures with **0x6** for user names that do not exist.
- NTLM: **4776** with `0xC000006A` (bad password) or `0xC0000064` (no such user).

**Animation: Failed Kerberos pre-auth per account per hour (illustrative)**
1. A normal morning: a typo here and there. Each cell counts 4771 code 0x18 events for one account in one hour. Illustrative numbers.
2. Brute force looks like this: many failures on a few accounts. Per-account lockout catches it.
3. Spraying looks like this: exactly one failure on every account in the same hour. Lockout never fires; only a count of distinct accounts per source does.

```
# 1. Accounts with Kerberos pre-authentication disabled (DONT_REQ_PREAUTH = 0x400000 = 4194304)
Get-ADUser -LDAPFilter '(userAccountControl:1.2.840.113556.1.4.803:=4194304)' -Properties userAccountControl, pwdLastSet |
  Select-Object SamAccountName, Enabled, @{n='PasswordSet'; e={[datetime]::FromFileTime($_.pwdLastSet)}}

# 2. On a DC: spraying shape in the last 2,000 failed pre-auth events (4771, code 0x18)
Get-WinEvent -LogName Security -FilterXPath "*[System[EventID=4771] and EventData[Data[@Name='Status']='0x18']]" -MaxEvents 2000 |
  ForEach-Object {
    $d = @{}; ([xml]$_.ToXml()).Event.EventData.Data | ForEach-Object { $d[$_.Name] = $_.'#text' }
    [pscustomobject]@{ Source = $d.IpAddress; User = $d.TargetUserName }
  } | Group-Object Source |
  ForEach-Object { [pscustomobject]@{ Source = $_.Name; Failures = $_.Count; DistinctUsers = ($_.Group.User | Sort-Object -Unique).Count } } |
  Sort-Object DistinctUsers -Descending | Select-Object -First 10
```
*Read-only. The matching rule 1.2.840.113556.1.4.803 is LDAP's bitwise AND, used to test one userAccountControl bit.*

**Predict:** A DC shows 400 failed 4771 events (0x18) in ten minutes from 10.0.8.15, each for a different user, then one 4768 success for the user 'ops.backup' from the same address. What happened and what do you do first?

*Answer:* A Kerberos password spray found one account whose password was the sprayed value. First, **contain the account**: reset ops.backup's password and revoke its sessions, then find what it touched (4769 service tickets requested by it, 4624 logons with it). Second, **investigate 10.0.8.15**: it is already inside the network. Third, **fix the root cause** for everyone: a banned-password check and longer passphrases, so the next spray finds nothing.

> **key:** Turning off pre-authentication hands out crackable material to anyone; 4768 with pre-auth type 0 finds it. Spraying hides under per-account lockout; count distinct accounts per source in 4771 and 4776, not failures per account.

**Quiz:** Which event, the DC's usual record of a wrong Kerberos password, is never generated for an account that has DONT_REQ_PREAUTH set?
A. 4768
B. 4771
C. 4769
D. 4624

*Answer:* B. 4771. 4771 means pre-authentication failed. With pre-authentication disabled there is nothing to fail: the KDC simply returns the AS-REP, logged as 4768 with pre-authentication type 0.

**Quiz:** Your SIEM alerts only on 4625 logon failures. Why might a Kerberos password spray against the DCs go unnoticed?
A. Kerberos failures appear as 4771 (and 4768 failures) on DCs, not as 4625
B. Kerberos sprays cannot fail
C. 4625 is only written for successful logons
D. DCs do not log Kerberos at all

*Answer:* A. Kerberos failures appear as 4771 (and 4768 failures) on DCs, not as 4625. Failed Kerberos pre-authentication is logged as 4771 on the DC. ATT&CK notes attackers prefer Kerberos and LDAP sprays for exactly this reason.

## Lesson 8: Delegation: letting a server act as you, and how it goes wrong

Some applications need to reach a second server **as the user**. Ana opens the intranet site; the site must read Ana's reports from SQL with Ana's permissions, not its own. Kerberos solves this "double hop" with **delegation**: the front-end service is allowed to obtain tickets in the user's name.

AD has three kinds, and each trusts something different:
- **Unconstrained delegation** (flag TRUSTED_FOR_DELEGATION, 0x80000): when Ana connects, Ana's PC sends the service a **copy of Ana's TGT**. The service can then ask for a ticket to **any** service as Ana.
- **Constrained delegation** (KCD, Kerberos constrained delegation): the front-end account lists, in **msDS-AllowedToDelegateTo**, the exact SPNs it may reach as a user. It uses the **S4U** extensions (Service for User): **S4U2proxy** gets a ticket to a listed back end. Any service may use **S4U2self** to get a ticket for *any* user to itself, even one who never used Kerberos; **protocol transition** (TRUSTED_TO_AUTH_FOR_DELEGATION) makes that ticket forwardable, so S4U2proxy can pass it on.
- **Resource-based constrained delegation** (RBCD): the **back end** says which front ends may delegate to it, in its own attribute **msDS-AllowedToActOnBehalfOfOtherIdentity**. Microsoft notes the KDC always allows protocol transition for RBCD.

**Animation: What a compromised front end can do in each mode**
1. Unconstrained: Ana's PC forwards a copy of Ana's TGT to WEB01, which keeps it in memory.
2. Whoever controls WEB01 can use Ana's TGT to get tickets to any service, including the DC. A Domain Admin who browses one compromised server hands over the domain.
3. Constrained: WEB01 may only obtain tickets to the SPNs in its msDS-AllowedToDelegateTo list. Compromise still lets it impersonate users to SQL01, so a sensitive back end in that list is still exposed.
4. RBCD: SQL01's own attribute names WEB01. Anyone who can write that attribute on a computer can make an account they control trusted to impersonate users to it.

**How each is abused, conceptually.**
- *Unconstrained*: compromise a server that has it, then wait for, or trick, a privileged account into authenticating to it (coerced authentication, as in the relay lesson). Its forwarded TGT is now usable. Microsoft Defender for Identity (Microsoft's service that watches DCs for identity attacks, lesson 9) gives the example of a Domain Admin browsing an IIS (Internet Information Services, Microsoft's web server) site configured this way.
- *Constrained with protocol transition*: whoever controls the front-end service account can obtain tickets for any user, including admins, to the listed back ends.
- *RBCD*: anyone who can write a computer's RBCD attribute (an ACL problem, lesson 11) decides which accounts may impersonate users to it. A default widens this: any user may join up to **10** computers to the domain (the ms-DS-MachineAccountQuota setting behind the 'Add workstations to domain' right), so ordinary users can own computer accounts. Audit both.

All three end in tickets that say "this is the admin", issued legitimately by the KDC.

**Defender view.**
- *Prevent*: no unconstrained delegation anywhere except DCs; prefer KCD without protocol transition, or RBCD, and keep sensitive services out of delegation lists. Mark every admin account **"Account is sensitive and cannot be delegated"** (flag NOT_DELEGATED, 0x100000) and add admins to **Protected Users**, whose members cannot be delegated with unconstrained or constrained delegation (lesson 14). Set ms-DS-MachineAccountQuota to 0 and let a specific group join computers.
- *Detect*: **4742** (computer account changed) on DCs records 'Trusted For Delegation' and 'Trusted To Authenticate For Delegation' being enabled and changes to AllowedToDelegateTo; Microsoft recommends reviewing each one. Writes to the RBCD attribute appear as **5136** (directory object modified) when Directory Service Changes auditing and a SACL cover it. New computer accounts created by ordinary users are worth a look too.
- *Respond*: remove the unexpected delegation setting, reset the front-end account (or make it a gMSA), and treat admins who used an unconstrained host as exposed.

```
# Computers with UNCONSTRAINED delegation, excluding DCs
# (TRUSTED_FOR_DELEGATION 0x80000 = 524288; SERVER_TRUST_ACCOUNT 0x2000 = 8192 marks DCs)
Get-ADComputer -LDAPFilter '(&(userAccountControl:1.2.840.113556.1.4.803:=524288)(!(userAccountControl:1.2.840.113556.1.4.803:=8192)))' |
  Select-Object Name, DistinguishedName
# Users with unconstrained delegation (should be none)
Get-ADUser -LDAPFilter '(userAccountControl:1.2.840.113556.1.4.803:=524288)' | Select-Object SamAccountName

# CONSTRAINED delegation: who may delegate to what
Get-ADObject -LDAPFilter '(msDS-AllowedToDelegateTo=*)' -Properties 'msDS-AllowedToDelegateTo', userAccountControl |
  Select-Object Name, @{n='ProtocolTransition'; e={($_.userAccountControl -band 0x1000000) -ne 0}},
                      @{n='DelegatesTo'; e={$_.'msDS-AllowedToDelegateTo' -join '; '}}

# RESOURCE-BASED constrained delegation configured on computers
Get-ADComputer -LDAPFilter '(msDS-AllowedToActOnBehalfOfOtherIdentity=*)' -Properties PrincipalsAllowedToDelegateToAccount |
  Select-Object Name, PrincipalsAllowedToDelegateToAccount

# How many computers may an ordinary user join?
Get-ADObject (Get-ADDomain).DistinguishedName -Properties 'ms-DS-MachineAccountQuota' |
  Select-Object 'ms-DS-MachineAccountQuota'
```
*Read-only audit of every delegation setting in the domain.*

> **key:** Delegation lets a service obtain tickets as its users. Unconstrained trusts the server with users' TGTs; constrained trusts it with a list of back ends; RBCD lets the back end decide. Keep admins non-delegable, remove unconstrained delegation, and watch 4742 and 5136 for delegation changes.

**Quiz:** A file server has unconstrained delegation. A Domain Admin opens a share on it. Why is that dangerous if the server is later compromised?
A. The admin's password is written to the share
B. The server becomes a domain controller
C. A forwarded copy of the admin's TGT sits on the server and can be used to request tickets to any service as the admin
D. Unconstrained delegation disables Kerberos encryption

*Answer:* C. A forwarded copy of the admin's TGT sits on the server and can be used to request tickets to any service as the admin. With unconstrained delegation the client forwards its TGT to the service. Whoever controls the server can reuse it until it expires.

**Quiz:** Which control stops an admin account from being impersonated through any kind of Kerberos delegation?
A. Adding an SPN to the admin account
B. Enabling RC4 for the account
C. Moving the account to another OU
D. Setting 'Account is sensitive and cannot be delegated' or adding the account to Protected Users

*Answer:* D. Setting 'Account is sensitive and cannot be delegated' or adding the account to Protected Users. NOT_DELEGATED tells the KDC never to delegate that user's identity, and Protected Users members cannot be delegated with unconstrained or constrained delegation.

## Lesson 9: Forged tickets: golden and silver, and the double krbtgt reset

Lesson 5 showed that the TGT is locked with the krbtgt key and a service ticket with the service account's key. A ticket is just encrypted data; whoever holds the right key can **make one from scratch**, with any user name, any group list in the PAC and any lifetime.

- **Golden ticket** (ATT&CK T1558.001): a forged TGT made with the **krbtgt** key. It lets the holder obtain service tickets as **any** account in the domain. Mimikatz (the credential tool from the Windows course), written by the security researcher Benjamin Delpy, can build golden tickets, as its own README states. The krbtgt key is obtained from a DC: by dumping credentials on it or by DCSync (next lesson).
- **Silver ticket** (T1558.002): a forged **service ticket** made with one service account's key (from Kerberoasting or credential dumping). It only opens that service on that host, but it is presented straight to the service, **never touching the KDC**, so no 4768 or 4769 is written for it.

Tiny example: an attacker who once read the krbtgt key can, months later and from any machine, mint a TGT saying "I am Administrator, member of Domain Admins", even if Administrator's password has been changed since.

**Animation: Why krbtgt must be reset twice**
1. The domain keeps two krbtgt passwords: current and previous (Microsoft: the krbtgt password history is 2), so tickets issued just before a change keep working.
2. The attacker steals K1 and forges golden tickets with it.
3. First reset: K2 becomes current, but K1 moves to 'previous' and is still accepted. Forged tickets keep working.
4. Wait at least the maximum ticket lifetime (10 hours by default) and for replication, so legitimate tickets issued under K1 expire on their own.
5. Second reset: K3 current, K2 previous. K1 is gone from both slots, so every ticket forged with it now fails.

**Detection.** Forged tickets carry what the forger wrote, so look for what real KDC-issued tickets never look like. ATT&CK's analytics include:
- *Golden*: service ticket requests (4769) for an account with no matching TGT issue (4768) on any DC; ticket lifetimes longer than the domain policy; RC4 in a domain that issues AES; account names or group lists that do not match the directory; diamond tickets defeat the first rule, because the attacker starts from a real TGT (so a 4768 exists) and rewrites its PAC with the krbtgt key.
- *Silver*: logons on a server (4624) with Kerberos for which **no DC ever logged a 4769**; service accounts used from hosts where they never run. Because the PAC's KDC signature cannot be made without the krbtgt key, PAC validation against a DC defeats simple silver tickets, but services normally only check the signature made with their own key.
- Microsoft Defender for Identity, a sensor on DCs, raises alerts for suspected golden ticket use.

**Response.** For a golden ticket: reset the krbtgt password **twice**, waiting at least the maximum ticket lifetime between resets (Microsoft's forest recovery guide: 10 hours by default), and ATT&CK suggests routine rotation every 180 days anyway. For a silver ticket: reset that service account's password (better, make it a gMSA). Either way, remove the access that exposed the key in the first place, or the attacker simply steals the new one.

**Real case: Golden SAML and SolarWinds (2020).** In November 2017 Shaked Reiner, a researcher at CyberArk Labs (the research team of the identity security company CyberArk), described **Golden SAML**, a name that echoes the golden ticket: in federated sign-in (SAML, Security Assertion Markup Language, where an identity provider such as AD FS (Active Directory Federation Services) signs statements that cloud apps trust), whoever steals the **token-signing private key** can forge a sign-in for any user to any federated app. In the SolarWinds intrusions, CISA's advisory AA20-352A reports the attackers used escalated AD privileges to compromise the SAML signing certificate and then created "unauthorized but valid tokens" to reach cloud services. CISA's detection hints were about forged token oddities: unusual validity periods and tokens with no matching sign-in. Its advice for this level of compromise: treat the whole identity trust store as compromised, which includes resetting krbtgt twice.

**Predict:** You reset krbtgt once, an hour after discovering a golden ticket, and declare the incident closed. The next morning the attacker is still creating accounts. Why?

*Answer:* After one reset the stolen key is now the **previous** krbtgt key, and the domain still accepts tickets made with it. Only a **second** reset, after waiting out the maximum ticket lifetime and replication, removes it from both slots. And if the attacker still has a path to a DC (a backdoor admin account, a DCSync-capable account), they will simply read the new key: the reset must come after the access is removed.

> **key:** Golden tickets are forged TGTs from the krbtgt key; silver tickets are forged service tickets from one service key and never touch the KDC. Detect mismatches between tickets and the KDC's own logs, and evict with two krbtgt resets after closing the attacker's access.

**Quiz:** Which forged ticket leaves NO 4769 event on any domain controller when used?
A. Golden ticket
B. Silver ticket
C. Both
D. Neither

*Answer:* B. Silver ticket. A silver ticket is a service ticket presented directly to the service. A golden ticket is a TGT, which still has to be exchanged at the KDC for service tickets, producing 4769s.

**Quiz:** Why does Microsoft say to wait about 10 hours between the two krbtgt resets?
A. To let the DC reboot
B. Because the KDC only reads passwords every 10 hours
C. So that legitimate tickets issued under the old key expire (10 hours is the default maximum ticket lifetime) and replication completes, avoiding outages
D. To give the attacker time to leave

*Answer:* C. So that legitimate tickets issued under the old key expire (10 hours is the default maximum ticket lifetime) and replication completes, avoiding outages. Microsoft's guidance ties the wait to the default 10-hour maximum lifetime for user and service tickets. Resetting twice immediately would invalidate everyone's real tickets at once.

## Lesson 10: DCSync: asking a domain controller for every password

DCs keep each other up to date by **replication** over MS-DRSR (the Directory Replication Service Remote Protocol). A DC that has fallen behind asks a partner "send me what changed", and the partner sends objects, including **password hashes**, because every DC needs them to sign users in.

Who may ask is controlled by two **extended rights** (permissions for a special operation rather than reading or writing an attribute) on the domain object:
- **Replicating Directory Changes** (DS-Replication-Get-Changes), rights GUID (globally unique identifier, a 128-bit value that names the right in every forest) `1131f6aa-9c07-11d1-f79f-00c04fc2dcd2`.
- **Replicating Directory Changes All** (DS-Replication-Get-Changes-All), GUID `1131f6ad-9c07-11d1-f79f-00c04fc2dcd2`, which allows replicating **secret** domain data.

**DCSync** (ATT&CK T1003.006) is simply an account holding both rights pretending to be a DC and asking for an account's secrets, such as krbtgt or Administrator. No code runs on the DC and no file is copied. ATT&CK notes that by default Administrators, Domain Admins, Enterprise Admins and DC computer accounts hold these rights, and that the capability is built into Mimikatz. The other route to the same hashes is copying ntds.dit off a DC, for example from a volume shadow copy (ATT&CK T1003.003); Backup Operators can do this, which is why lesson 2 calls them stepping stones.

**Animation: Real replication versus DCSync**
1. Normal: DC02 pulls changes from DC01 over MS-DRSR. Both are DCs, so this is expected traffic between known addresses.
2. DCSync: a workstation, using an account that holds both replication rights, sends the same request for one account.
3. DC01 checks the rights, not whether the caller is really a DC, and returns the keys. With krbtgt, golden tickets follow.

**Real case: Zerologon's last step.** Tom Tervoort, a researcher at the security consultancy Secura, who found Zerologon (lesson 13), describes how, after setting a DC's machine password to a known value, the attack extracted "all user hashes from the domain through the Domain Replication Service (DRS) protocol", including the krbtgt key. A DC's own machine account legitimately holds the replication rights, so taking over that one account was enough.

**Defender view.**
- *Prevent*: audit who holds the two rights on the domain root and remove everyone who is not a DC or a tightly controlled admin group (ATT&CK's first mitigation). Keep Domain Admins tiny and Tier 0 only (lesson 14).
- *Detect*: with **Audit Directory Service Access** enabled and a SACL on the domain object, DCs write **4662** (an operation was performed on an object) with access mask `0x100` (Control Access) and the replication GUIDs in Properties. Alert when the subject is not a DC computer account, after allowing for known holders such as the Microsoft Entra Connect sync account, which needs both rights for password hash sync. On the network, DRS replication requests coming from an address that is not a DC are the same signal; Defender for Identity alerts on suspected DCSync.
- *Respond*: assume every hash in the domain is known: reset krbtgt twice, privileged accounts, and service accounts, then look for persistence.

```
<!-- Illustrative 4662 for a DCSync-style request. Field layout from Microsoft's 4662 sample;
     values are invented. 1131f6ad... = DS-Replication-Get-Changes-All -->
<EventID>4662</EventID>
<Computer>DC01.contoso.local</Computer>
<Data Name="SubjectUserName">svc_backup</Data>        <!-- not a DC$ account: alert -->
<Data Name="SubjectDomainName">CONTOSO</Data>
<Data Name="ObjectServer">DS</Data>
<Data Name="ObjectType">%{19195a5b-6da0-11d0-afd3-00c04fd930c9}</Data>
<Data Name="OperationType">Object Access</Data>
<Data Name="AccessMask">0x100</Data>                  <!-- Control Access -->
<Data Name="Properties">{1131f6ad-9c07-11d1-f79f-00c04fc2dcd2} {19195a5b-6da0-11d0-afd3-00c04fd930c9}</Data>
```
*What to look for: AccessMask 0x100 plus a replication rights GUID, from an account that is not a domain controller.*

```
# Who holds the replication rights on the domain root? (read-only; uses the AD: drive)
Import-Module ActiveDirectory
$dn = (Get-ADDomain).DistinguishedName
$rights = @{
  '1131f6aa-9c07-11d1-f79f-00c04fc2dcd2' = 'Replicating Directory Changes'
  '1131f6ad-9c07-11d1-f79f-00c04fc2dcd2' = 'Replicating Directory Changes All'
}
(Get-Acl "AD:\$dn").Access |
  Where-Object { $_.AccessControlType -eq 'Allow' -and (
    $rights.ContainsKey($_.ObjectType.ToString()) -or
    $_.ActiveDirectoryRights -match 'GenericAll|WriteDacl|WriteOwner' -or
    ($_.ActiveDirectoryRights -match 'ExtendedRight' -and $_.ObjectType -eq [guid]::Empty)) } |
  Select-Object IdentityReference, ActiveDirectoryRights, @{n='Right'; e={$rights[$_.ObjectType.ToString()]}} |
  Sort-Object IdentityReference
```
*Expect DC groups and built-in admin groups. Any user or service account in this list is a DCSync path.*

> **warn:** 4662 is only written if Directory Service Access auditing is on **and** the domain object's SACL asks for it. Many domains have neither, and then DCSync leaves no Security log trace at all. Check before you need it.

> **key:** DCSync abuses a legitimate protocol: anyone with both replication rights can ask a DC for any password hash. Control who holds those rights, audit 4662 with the replication GUIDs, and treat a DCSync as compromise of every account.

**Quiz:** Why does DCSync not need to run any code on the domain controller?
A. It exploits a memory corruption bug remotely
B. It sends a normal replication request over MS-DRSR, which the DC answers for any caller holding the replication rights
C. It copies ntds.dit over SMB
D. It uses Group Policy to run a script

*Answer:* B. It sends a normal replication request over MS-DRSR, which the DC answers for any caller holding the replication rights. Replication is a network protocol DCs use with each other. The DC authorises the request by rights, so an account with both rights gets secrets back over the wire.

**Quiz:** A 4662 shows AccessMask 0x100 with GUID 1131f6ad-9c07-11d1-f79f-00c04fc2dcd2 and subject `DC02$`. Should you page the incident team?
A. Yes, any 4662 with that GUID is DCSync
B. Yes, because DC computer accounts never replicate
C. No, 4662 cannot record replication
D. Probably not: `DC02$` is a domain controller account and replication between DCs is normal; alert on non-DC subjects

*Answer:* D. Probably not: `DC02$` is a domain controller account and replication between DCs is normal; alert on non-DC subjects. Replicating Directory Changes All is exercised by DCs all day. The signal is the same request from an account that is not a DC.

## Lesson 11: ACL abuse and attack paths: the directory as a graph

Every AD object (user, group, computer, GPO, the domain itself) has a security descriptor with a **DACL** (discretionary access control list), just like the NTFS files in the Windows course. The entries grant rights such as:
- **GenericAll**: full control of the object.
- **GenericWrite**: write the object's attributes (for a user, its SPN; for a computer, its RBCD attribute; for either, msDS-KeyCredentialLink, a key to sign in with via PKINIT).
- **WriteDacl** (`WRITE_DAC`, mask 0x40000): change the object's permissions, so grant yourself anything.
- **WriteOwner**: take ownership, and owners may change the DACL.
- **Write the member attribute** of a group: add anyone, including yourself.
- **Reset password** (an extended right): set a user's password without knowing the old one.

Tiny example: the helpdesk group was given "Reset password" on the whole Users container years ago to unlock staff accounts. That container also holds two service accounts that are local admins on every server. Nobody intended "helpdesk controls the servers", but the permission says so.

Each right is an **edge** from one identity to another: "X can control Y". Chain them with group membership ("member of"), local admin rights on computers ("admin to") and signed-in sessions ("has session": an admin's credentials may still be in that machine's memory) and you get **attack paths**: sequences of individually unremarkable permissions from an ordinary user to Domain Admins.

**BloodHound** is an open-source tool, maintained by SpecterOps (a security company), that collects these relationships with a data collector (SharpHound for AD) and stores them as a graph, so shortest paths can be queried. Its documentation says an edge's arrow "always indicates the direction of attack or privilege". Its README is explicit that attackers use it to find paths "while defenders can proactively identify and mitigate these risks". Running it in your own domain, with authorization, is one of the highest-value audits you can do.

**Animation: One attack path, edge by edge**
1. Ben, an ordinary user, is in the Helpdesk group. Harmless on its own.
2. Helpdesk may reset svc_deploy's password: one ACE on the user object.
3. svc_deploy is a local administrator on APP07, granted for a software rollout.
4. A Domain Admin signed in to APP07 interactively last week. Five edges, no exploit, and the path ends in Domain Admins.
5. The defender's move: cut the cheapest edge. Removing the reset right (or keeping admins off APP07) breaks every path that used it.

**GPOs are objects too.** A GPO's settings run on every computer it applies to, so anyone who can edit a GPO linked to an OU of servers can, in effect, run code on all of them. Write access to GPOs, and to the OUs and sites they link to, belongs on the attack-path map.

**Defender view.**
- *Prevent*: map paths to Tier 0 (DCs, Domain Admins, AdminSDHolder, AD CS, the GPOs linked to DCs) and remove the edges nobody needs, starting with those that many users share. Delegate with narrow rights on specific OUs, never on the domain root.
- *Detect*: **5136** (directory object modified) for changes to permissions and group membership on sensitive objects (the event names the attribute changed), with SACLs set; **4724** (an attempt was made to reset an account's password) when one account resets another's; **4732** and related group-change events. Microsoft Defender for Identity also supports **honeytokens**: decoy accounts with attractive names that nobody uses, so any authentication or LDAP query touching them is an alert.

```
# Who has write-style rights on the Domain Admins group and AdminSDHolder? (read-only)
Import-Module ActiveDirectory
$dn = (Get-ADDomain).DistinguishedName
$targets = @("CN=Domain Admins,CN=Users,$dn", "CN=AdminSDHolder,CN=System,$dn")
$risky = 'GenericAll|GenericWrite|WriteDacl|WriteOwner|WriteProperty|ExtendedRight'

foreach ($t in $targets) {
  (Get-Acl "AD:\$t").Access |
    Where-Object { $_.AccessControlType -eq 'Allow' -and $_.ActiveDirectoryRights -match $risky } |
    Select-Object @{n='Object'; e={$t.Split(',')[0]}}, IdentityReference, ActiveDirectoryRights, IsInherited
}
```
*Expect only built-in admin groups and SYSTEM. Anything else is an edge to Tier 0 that needs an owner and a reason.*

> **key:** AD permissions form a graph of who can control what. Attackers chain small rights into paths to Domain Admins; BloodHound shows the same graph to defenders. Remove the edges into Tier 0, then alert on permission, membership and password-reset changes. To respond, revert the change, reset any account whose password, SPN or RBCD attribute was written, and use 5136 history to find what else that subject changed.

**Quiz:** BloodHound shows 2,400 users with a path to Domain Admins, all passing through one group that has GenericAll on a server's computer object. What is the most effective first fix?
A. Reset all 2,400 passwords
B. Remove that group's GenericAll on the computer object (or the sessions that make the server valuable)
C. Disable BloodHound collection
D. Add the 2,400 users to Protected Users

*Answer:* B. Remove that group's GenericAll on the computer object (or the sessions that make the server valuable). Paths share edges. Cutting the one edge most paths pass through removes them all at once, which is why defenders look for chokepoints rather than individual users.

**Quiz:** Which event tells you one account reset another account's password?
A. 4724
B. 4769
C. 4776
D. 4662 with GUID 1131f6aa

*Answer:* A. 4724. 4724 is 'An attempt was made to reset an account's password'. A reset of an admin or service account by an unexpected subject is the ForceChangePassword edge being used.

## Lesson 12: AD CS: when a certificate template hands out admin

Recall from the crypto course: a **certificate** binds a name to a public key and is signed by a **CA** (certificate authority) that others trust. **AD CS** (Active Directory Certificate Services) is Microsoft's CA built into AD. Organisations use it for Wi-Fi, VPN, smart cards and internal HTTPS.

Two facts make it an identity system, not just PKI (public key infrastructure):
- **PKINIT** (Public Key Cryptography for Initial Authentication in Kerberos, RFC 4556) lets a client get a TGT by proving it holds a certificate's private key. A certificate that says "Administrator" and is trusted for client authentication **is** a way to sign in as Administrator.
- Certificates are issued from **templates**: AD objects that say who may enroll, what the certificate may be used for (its **EKUs**, extended key usages, such as Client Authentication), whether a manager must approve, and **who decides the name** inside.

In June 2021 Will Schroeder and Lee Christensen of SpecterOps published "Certified Pre-Owned", cataloguing AD CS abuses and labelling the domain escalation scenarios ESC1 to ESC8; later research has extended the list past ESC15.

**ESC1, the classic misconfiguration** (ESC is short for escalation), needs all of these at once on one template:
1. Low-privileged users (for example Domain Users) have **enrollment rights**.
2. **Manager approval is off** and no authorized signatures are required.
3. The template has an EKU that allows **authentication** (Client Authentication, PKINIT Client Authentication, Smart Card Logon, Any Purpose, or none).
4. The template lets the **requester supply the subject**, including the SAN (subject alternative name), shown in the console as "Supply in request" and stored as the CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT flag.

The fourth item is the crux: during sign-in, AD uses the identity in the certificate's SAN. If the requester can write any SAN, any user can ask for a certificate naming a Domain Admin. Strong certificate mapping (enforced on DCs since 2025, below) does not close this: it requires the target account's SID in the certificate, and the same requester-supplied subject can carry that SID too, as a URL entry in the SAN. The paper notes this flag is often enabled so products can create HTTPS certificates on the fly, and the console shows a warning that is easy to click through.

**ESC8** is the relay from lesson 4: the HTTP enrollment endpoints accept NTLM, so a relayed login can request a certificate as the victim, including a DC's machine account.

**Animation: ESC1: from Domain Users to a certificate that says Administrator**
1. A template copied for web servers lets Domain Users enroll, has Client Authentication in its EKUs and 'Supply in request' turned on.
2. Ben requests a certificate and writes Administrator in the SAN. No manager approves, so the CA signs it. With CA auditing on, the CA logs 4886 and 4887.
3. Ben uses the certificate with PKINIT. The KDC maps the SAN (which now also carries Administrator's SID, as strong mapping requires) to Administrator and issues a TGT. The DC logs 4768 with certificate fields.
4. The certificate stays valid for its lifetime. Resetting Administrator's password does not revoke it: only revoking the certificate does.

**Related real bugs.** In May 2022 Microsoft fixed CVE-2022-26923 (with CVE-2022-26931 and CVE-2022-34691): certificate-based authentication did not account for the trailing `$` of machine names, allowing certificates to map to the wrong account (for example, a computer account whose dNSHostName was set to a DC's could get a certificate for that DC). The fix, described in [KB5014754](https://support.microsoft.com/en-us/topic/kb5014754-certificate-based-authentication-changes-on-windows-domain-controllers-ad2c23b0-15d8-4340-a468-4d4f3b188f16), introduced **strong certificate mapping** (binding a certificate to the account's SID) and moved DCs through compatibility and enforcement phases during 2025.

**Defender view.**
- *Prevent*: audit every published template: who may enroll, which EKUs, whether the enrollee supplies the subject, whether approval is needed. Remove "Supply in request" from authentication templates or require manager approval. Protect the CA servers as Tier 0. Enable EPA and HTTPS (or remove) the web enrollment endpoints.
- *Detect*: on the CA, **4886** (request received) and **4887** (approved and issued); flag requests where the subject or SAN differs from the requester (a SAN supplied inside the request does not appear in the event text, so check the CA database, for example with certutil). On DCs, **4768** includes certificate issuer, serial number and thumbprint fields when a certificate was used. Defender for Identity has alerts for suspicious certificate use over PKINIT and for ESC8-style DC certificate requests.
- *Respond*: revoke every suspicious certificate. The paper's incident response note: certificates "survive user password resets". If a CA's private key may be stolen, the PKI itself must be rebuilt.

```
# Templates where the enrollee supplies the subject (CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT = 0x1)
# and an authentication-capable EKU is present. Read-only.
$cfg = (Get-ADRootDSE).configurationNamingContext
$base = "CN=Certificate Templates,CN=Public Key Services,CN=Services,$cfg"
$authEku = @('1.3.6.1.5.5.7.3.2',       # Client Authentication
             '1.3.6.1.5.2.3.4',         # PKINIT Client Authentication
             '1.3.6.1.4.1.311.20.2.2',  # Smart Card Logon
             '2.5.29.37.0')             # Any Purpose

Get-ADObject -SearchBase $base -LDAPFilter '(objectClass=pKICertificateTemplate)' `
  -Properties 'msPKI-Certificate-Name-Flag', 'msPKI-Enrollment-Flag', 'msPKI-RA-Signature', pKIExtendedKeyUsage |
  Where-Object { ($_.'msPKI-Certificate-Name-Flag' -band 0x1) -ne 0 } |
  Select-Object Name,
    @{n='AuthEKU'; e={ (-not $_.pKIExtendedKeyUsage) -or (@($_.pKIExtendedKeyUsage | Where-Object { $authEku -contains $_ }).Count -gt 0) }},
    @{n='ManagerApproval'; e={ ($_.'msPKI-Enrollment-Flag' -band 0x2) -ne 0 }},
    @{n='SignaturesNeeded'; e={ $_.'msPKI-RA-Signature' }}
# Next step for each hit: check who has Enroll rights on the template's ACL.
```
*Templates with AuthEKU True and ManagerApproval False are ESC1 candidates if low-privileged groups can enroll. The 0x2 bit is CT_FLAG_PEND_ALL_REQUESTS (manager approval).*

> **key:** In AD a certificate trusted for client authentication is a password that survives password resets. ESC1 is a template that lets any user choose the name in the certificate. Audit templates, treat CAs as Tier 0, watch 4886 and 4887 for mismatched subjects, and revoke rather than reset.

**Quiz:** Which single template setting is the crux of ESC1?
A. The certificate is valid for one year
B. The template uses SHA-256
C. The requester may supply the subject alternative name
D. The CA is online

*Answer:* C. The requester may supply the subject alternative name. If the requester writes the SAN, a low-privileged user can request a certificate naming any account. The other conditions (enrollment rights, no approval, an authentication EKU) make it usable.

**Quiz:** An attacker obtained a certificate for ana.adm through ESC1. You reset ana.adm's password. Are you done?
A. Yes, the certificate is tied to the old password
B. Yes, if you also reset krbtgt once
C. No, you must delete the CA
D. No: the certificate still authenticates via PKINIT until it expires or is revoked; revoke it and fix the template

*Answer:* D. No: the certificate still authenticates via PKINIT until it expires or is revoked; revoke it and fix the template. Certified Pre-Owned stresses that certificates survive password resets. Revocation, plus fixing the template so the next request fails, is the response.

## Lesson 13: When the DC itself has the bug: Zerologon, noPac, PrintNightmare

Most of this course abuses design and configuration. Sometimes the domain controller simply has a bug, and then a network foothold can be enough. Three cases every AD defender should know.

**Zerologon (CVE-2020-1472).** Netlogon (MS-NRPC, the Netlogon Remote Protocol) lets computers set up a secure channel with a DC and change their machine-account passwords. Tom Tervoort of Secura found that its authentication function used **AES-CFB8** (AES in 8-bit cipher feedback mode) with an **IV** (initialization vector, the starting block that must be random) fixed at all zeros. With an all-zero IV, for 1 in 256 keys an all-zero plaintext encrypts to all zeros. So a client that sends an all-zero challenge and an all-zero credential is accepted about once every 256 tries, which Secura measured at about **three seconds**. The attack then turned off signing and sealing, set the DC's machine password to empty and replicated every hash out with DRS (lesson 10). No credentials were needed, only network access to a DC.

**Animation: Zerologon: chance at least one all-zero attempt succeeds**
1. Each attempt succeeds with probability 1/256 (about 0.39%). After 256 attempts the chance is 63%; after 1,024 it is 98%; after 2,000 it is 99.96%. Seconds of traffic.

**Timeline and response.** Microsoft's August 11, 2020 updates fixed the DC side and started a two-phase rollout; from **February 9, 2021** DCs enforced secure RPC for every Netlogon connection. Secura published details on September 11, 2020. On September 18 CISA issued [Emergency Directive 20-04](https://www.cisa.gov/news-events/directives/ed-20-04-mitigate-netlogon-elevation-privilege-vulnerability-august-2020-patch-tuesday), giving US federal agencies until September 21 to patch every DC, citing exploit code in the wild. In October CISA's advisory [AA20-283A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-283a) described APT (advanced persistent threat) actors chaining VPN flaws with Zerologon "to compromise all Active Directory (AD) identity services", and CISA's Conti advisory lists Zerologon among the bugs in Conti's leaked playbook.

*Detect*: after the patch, DCs log Netlogon events 5827 and 5828 when they deny vulnerable connections; Defender for Identity has a "Suspected Netlogon privilege elevation attempt" alert. A DC's own machine password changing unexpectedly (4742 on the DC account) also deserves a look.

**noPac (CVE-2021-42278 and CVE-2021-42287, November 2021).** Two bugs that combine into domain user to Domain Admin, explained in Microsoft's Defender for Identity alert description:
1. *42278, sAMAccountName spoofing*: a user could create a computer account (remember the default quota of 10, lesson 8) and rename it to a DC's name **without** the trailing `$`.
2. *42287, the KDC's fallback*: after the attacker gets a TGT for that name and renames the account away, a service ticket request fails to find the account, so the KDC "performs another lookup appending a trailing `$`". That finds the real DC's account, and the ticket is issued with the DC's privileges.

Microsoft's fixes: [KB5008102](https://support.microsoft.com/en-us/topic/kb5008102-active-directory-security-accounts-manager-hardening-changes-cve-2021-42278-5975b463-4c95-45e1-831a-d120004e258e) makes AD validate computer account names (non-admins get blocked, logged as Directory-Services-SAM events **16990** and **16991**), and KB5008380 adds the original requester to the PAC so the KDC can check that the ticket is for the same account that requested the TGT; enforcement became mandatory with the October 11, 2022 updates.

**PrintNightmare (CVE-2021-34527, July 2021)** let authenticated users get code running as SYSTEM through the Print Spooler (Windows course, lesson 15). For AD the lesson was blunt: CISA's [Emergency Directive 21-04](https://www.cisa.gov/news-events/directives/ed-21-04-mitigate-windows-print-spooler-service-vulnerability) ordered agencies to stop and **disable the Print Spooler on all domain controllers**. A DC should run nothing it does not need.

**Animation: Patch to enforcement, in months from August 2020**
1. August 2020: Zerologon fix ships with an initial phase. February 2021 (month 6): enforcement on by default.
2. July 2021 (month 11): PrintNightmare. CISA's directive gives days, not months: disable the spooler on DCs.
3. November 2021 (month 15): noPac fixes ship. October 2022 (month 26): PAC requester enforcement mandatory. Phased rollouts protect old devices but leave a window defenders must close early.

```
# Read-only health checks for these three, run against each DC
$dcs = (Get-ADDomainController -Filter *).HostName
foreach ($dc in $dcs) {
  # PrintNightmare lesson: the spooler should be stopped AND disabled on DCs
  Get-Service -ComputerName $dc -Name Spooler | Select-Object @{n='DC';e={$dc}}, Status, StartType

  # Zerologon: Netlogon denied or allowed vulnerable connections (System log, last 7 days)
  Get-WinEvent -ComputerName $dc -FilterHashtable @{LogName='System'; Id=5827,5828,5829; StartTime=(Get-Date).AddDays(-7)} -ErrorAction SilentlyContinue |
    Select-Object @{n='DC';e={$dc}}, Id, TimeCreated

  # noPac hardening: SAM blocked a non-admin's bad computer account name or type
  Get-WinEvent -ComputerName $dc -FilterHashtable @{LogName='System'; Id=16990,16991; StartTime=(Get-Date).AddDays(-7)} -ErrorAction SilentlyContinue |
    Select-Object @{n='DC';e={$dc}}, Id, TimeCreated, Message
}
```
*Any 16990 or 16991 means someone tried a noPac-style rename. Spooler StartType should be Disabled on every DC. Get-Service -ComputerName needs Windows PowerShell 5.1.*

> **key:** DC bugs turn a foothold into the domain in minutes, so DCs are patched first and fastest, run no extra services, and go to enforcement mode early. Zerologon, noPac and PrintNightmare each have specific events to watch.

**Quiz:** Why did Zerologon succeed after only a few hundred attempts?
A. With an all-zero IV in AES-CFB8, an all-zero input encrypts to all zeros for 1 key in 256, so an all-zero credential is accepted about once every 256 sessions
B. The DC had no password
C. Netlogon used DES
D. The attacker guessed the krbtgt password

*Answer:* A. With an all-zero IV in AES-CFB8, an all-zero input encrypts to all zeros for 1 key in 256, so an all-zero credential is accepted about once every 256 sessions. Each new session key gives an independent 1/256 chance. 256 attempts give about 63% and 1,024 about 98%, a few seconds of traffic.

**Quiz:** In noPac, which mistake turned a renamed computer account into a ticket with a DC's privileges?
A. The KDC trusted any certificate
B. The DC accepted NTLMv1
C. When the account in the TGT could not be found, the KDC looked again with a trailing `$` and found the real DC's account
D. The attacker reset the krbtgt password

*Answer:* C. When the account in the TGT could not be found, the KDC looked again with a trailing `$` and found the real DC's account. Microsoft's alert description: if the requested account cannot be found, the KDC searches again with a trailing `$`. KB5008380 fixed it by recording the original requester in the PAC.

## Lesson 14: Tiered administration, Protected Users and LAPS

Almost every path in this course used the same trick: a powerful credential was present somewhere weak. A Domain Admin signed in to a server; a service account with a human password owned an SPN; a local admin password was the same on every PC. The structural fix is to make powerful credentials **never touch** less trusted systems.

Recall the tiers from the privilege escalation course (lesson 10). Microsoft's **AD tier model** did this in three layers, and its successor, the **enterprise access model**, keeps the idea:
- **Tier 0 / control plane**: whatever controls identity: DCs, AD itself, the accounts and groups that administer them, anything that can manage those systems, the Microsoft Entra Connect server (its sync account holds replication rights for password hash sync), and certificate authorities (Certified Pre-Owned's first recommendation is to treat CAs as Tier 0).
- **Tier 1**: servers and applications (split in the new model into a management plane and a data/workload plane).
- **Tier 2**: workstations and the people using them (split into user access and app access).

The rule Microsoft states is to **enforce hierarchy**: prevent control of higher planes from lower planes. In practice, a Tier 0 admin account signs in only to Tier 0 systems, from a dedicated **PAW** (privileged access workstation, a hardened machine used only for admin work), never to an email laptop.

**Animation: Where may each admin account sign in? (1 = allowed)**
1. No tiering: every admin can sign in anywhere. A Domain Admin's sign-in to a phished workstation leaves Tier 0 credentials in Tier 2 memory.
2. Tiered: each admin account signs in only to its own tier. Lower tiers never hold higher-tier credentials, so compromising them yields nothing above.
3. The forbidden cells are the important ones: Tier 0 credentials must never appear on servers or workstations. Enforce it technically, for example with logon restrictions pushed by Group Policy, not with memos.

**Protected Users** is a global security group (RID 525) whose members get protections Windows applies automatically. On the device: NTLM does not cache the NT hash, Kerberos does not create DES or RC4 keys and does not keep long-term keys after getting the TGT, CredSSP (Credential Security Support Provider, which delegates credentials to a remote host) and WDigest (Windows Digest authentication) do not cache plaintext, and no cached verifier is kept for offline sign-in. At the DC, members **cannot** authenticate with NTLM, use DES or RC4 in pre-authentication, be delegated with unconstrained or constrained delegation, or renew TGTs beyond **four hours**.

Microsoft's cautions: never add service or computer accounts, members must be able to use AES, and test before adding highly privileged accounts, because the mandatory settings can accidentally lock them out.

**Windows LAPS** (Local Administrator Password Solution) rotates each machine's local administrator password, unique per device, backs it up to AD (or Microsoft Entra ID) and lets authorized admins read it. It exists because a shared local admin password lets one compromised PC unlock all the others; on DCs it can also manage the DSRM (Directory Services Restore Mode) password.

**gMSAs** (lesson 6) remove human passwords from services. Together these three remove most of the credentials attackers harvest, and Credential Guard (on by default on eligible Windows 11 22H2 and later Enterprise devices) keeps NTLM hashes and Kerberos TGTs out of reach of an LSASS memory dump.

```
# 1. Privileged users who are NOT in Protected Users (review each before adding)
$protected = Get-ADGroupMember 'Protected Users' -Recursive | Select-Object -ExpandProperty SamAccountName
Get-ADGroupMember 'Domain Admins' -Recursive |
  Where-Object { $_.objectClass -eq 'user' -and $protected -notcontains $_.SamAccountName } |
  Select-Object SamAccountName

# 2. Admin accounts NOT marked sensitive (NOT_DELEGATED = 0x100000 = 1048576)
Get-ADGroupMember 'Domain Admins' -Recursive | Where-Object objectClass -eq 'user' |
  Get-ADUser -Properties userAccountControl |
  Where-Object { ($_.userAccountControl -band 1048576) -eq 0 } | Select-Object SamAccountName

# 3. Where did Domain Admins sign in recently? (4624 on non-DC machines = tier violation)
#    Run on a log collector; shown here against one server.
Get-WinEvent -ComputerName APP07 -FilterHashtable @{LogName='Security'; Id=4624; StartTime=(Get-Date).AddDays(-7)} |
  Where-Object { $_.Properties[5].Value -in (Get-ADGroupMember 'Domain Admins' -Recursive).SamAccountName } |
  Select-Object TimeCreated, @{n='User'; e={$_.Properties[5].Value}}, @{n='LogonType'; e={$_.Properties[8].Value}}
```
*Read-only. In 4624, property index 5 is TargetUserName and 8 is LogonType. Any Domain Admin interactive or RDP logon on APP07 breaks the tier model.*

> **warn:** Tiering fails quietly through agents. A backup, monitoring or patching tool that runs as SYSTEM on DCs, managed from a Tier 1 console, makes that console Tier 0. List everything installed on DCs and everyone who controls it.

> **key:** Keep powerful credentials off weak machines: tier admin accounts, use PAWs, put admins in Protected Users, mark them non-delegable, rotate local admin passwords with LAPS and service passwords with gMSAs.

**Quiz:** A Tier 0 admin uses RDP from a normal workstation to a DC. Why does the tier model forbid this even though the destination is a DC?
A. RDP is never allowed to DCs
B. The admin's credentials are typed and handled on the Tier 2 workstation, so anyone controlling that workstation can capture them
C. DCs cannot accept RDP
D. It only matters for Tier 1

*Answer:* B. The admin's credentials are typed and handled on the Tier 2 workstation, so anyone controlling that workstation can capture them. The source of the session matters as much as the destination. Admin work for Tier 0 should start from a Tier 0 device such as a PAW.

**Quiz:** Which of these is NOT a protection Protected Users applies at the DC?
A. Members cannot authenticate with NTLM
B. Members cannot use DES or RC4 in Kerberos pre-authentication
C. Members' TGTs cannot be renewed beyond four hours
D. Members' passwords are rotated every 30 days automatically

*Answer:* D. Members' passwords are rotated every 30 days automatically. Automatic password rotation is what gMSAs and LAPS do. Protected Users blocks NTLM, weak Kerberos types, delegation and long-lived TGTs.

## Lesson 15: Watching the domain, and recovering after it falls

Every lesson ended with events. Put together, they form the minimum DC audit policy for AD attacks. If a subcategory is off, the event never exists (recall the audit policy from the Windows course).
- **Kerberos Authentication Service**: 4768 (TGT issued, pre-auth type, encryption type, certificate fields), 4771 (pre-auth failed).
- **Kerberos Service Ticket Operations**: 4769 (service ticket, encryption type).
- **Credential Validation**: 4776 (NTLM validation on the DC).
- **Directory Service Access**: 4662 (replication rights used), with SACLs.

- **Directory Service Changes**: 5136 (attribute changes, permissions, RBCD).
- **Computer Account Management** and **User Account Management**: 4742 (delegation flags, DC account changes) and 4738 (pre-auth flag), 4724 (password reset).
- **Security Group Management**: 4732 and related membership changes.
- **Logon**: 4624 on member servers (package, source, tier violations).
And on CAs, 4886 and 4887; in the System log, Netlogon 5827 and 5828 and SAM 16990 and 16991. Forward them all to a SIEM: an attacker with Domain Admin can clear a DC's local log.

**Animation: Event IDs and the attacks they reveal**
1. Eight events cover most of this course. All but 4887 (written by the CA) are written on DCs.
2. Kerberoasting: 4769 with RC4 (0x17) for user-owned SPNs. AS-REP roasting: 4768 with pre-auth type 0. Golden tickets: 4769 without a matching 4768.
3. Spraying: 4771 code 0x18 and 4776 failures, counted as distinct accounts per source. NTLM relay and pass the hash: 4776 from unexpected workstations.
4. DCSync: 4662 with replication GUIDs from a non-DC. Delegation and RBCD abuse: 4742 and 5136. ACL abuse: 5136 on permissions.
5. AD CS abuse: 4887 issued certificates whose subject differs from the requester, then 4768 with certificate fields.

**When the domain has fallen.** Signs that an attacker held Domain Admin, krbtgt or DCSync rights change the job from fixing a host to rebuilding trust. CISA's SolarWinds advisory put it plainly: when administrative credentials or SAML signing are compromised, "simply mitigating individual issues ... will likely not lead to the adversary's removal"; treat the **entire identity trust store** as compromised, and in many cases a full rebuild is the safest action.

A recovery plan, in order:
1. **Contain**: cut the attacker's access paths (remote access, compromised admin workstations) before resetting anything, or they will read the new secrets.
2. **Evict credentials**: reset krbtgt twice with the wait between (lesson 9); reset every privileged and service account, AD CS and AD FS signing material, and local admin passwords (LAPS makes this one step).
3. **Remove persistence**: new accounts, group nesting, AdminSDHolder entries, delegation and RBCD settings, replication rights, GPO changes, rogue certificates and templates.
4. **Rebuild or restore** compromised DCs; if the forest itself is untrustworthy, follow Microsoft's AD forest recovery guide from a backup known to predate the attack.
5. **Harden and watch**: tiering, Protected Users, the audit policy above, and hunting for re-entry.

**Real case: NotPetya and Maersk (2017), recalled from the Windows course.** CISA reported NotPetya's most effective spread was credential theft plus remote execution with those credentials, which is why patched machines still fell. At Maersk the malware destroyed the domain controllers; recovery depended on one DC in Ghana that had been offline during a power cut. The AD lessons: offline, tested backups of AD that the network cannot reach, and a rehearsed forest recovery plan.

**Practise legally.** Only test systems you own or have written permission to test. Build a lab: Orange Cyberdefense's [GOAD](https://github.com/Orange-Cyberdefense/GOAD) (Game Of Active Directory) is a deliberately vulnerable multi-domain AD lab for practising these techniques in isolation; never expose it to the internet. To practise the defender side, hunt recorded attack logs from the [OTRF Security-Datasets](https://github.com/OTRF/Security-Datasets) project, run [BloodHound](https://bloodhound.specterops.io/home) against your lab, and work the investigations on [Blue Team Labs Online](https://blueteamlabs.online/) and [CyberDefenders](https://cyberdefenders.org/). Hack The Box Academy's [Introduction to Active Directory](https://academy.hackthebox.com/course/preview/introduction-to-active-directory) covers the structure. Check each platform's free tier.

**Animation: A domain recovery, simplified (hours from decision)**
1. Hour 0 to 6: cut remote access and isolate compromised admin systems first. Resetting while the attacker is still inside only hands them fresh secrets.
2. Reset krbtgt, then privileged, service and local admin secrets, then krbtgt again after at least the 10-hour default ticket lifetime has passed.
3. In parallel, remove persistence (accounts, ACLs, delegation, certificates, GPOs), then harden and hunt for re-entry. Real recoveries take far longer; the order is the point. Simplified.

> **key:** Audit the DC events that reveal each attack and ship them off the DCs. After a domain compromise, contain first, then evict every credential (krbtgt twice), remove persistence, rebuild what you cannot trust, and keep offline AD backups.

**Quiz:** Your SIEM ingests 4624 and 4625 from DCs only. Which attack in this course would you most likely miss entirely?
A. A password spray over SMB against the DCs themselves, logged as 4625 on the DCs
B. Kerberoasting, which shows up as 4769 service ticket requests
C. A Domain Admin signing in interactively to a DC, logged as 4624
D. None: 4624 covers everything

*Answer:* B. Kerberoasting, which shows up as 4769 service ticket requests. Kerberoasting is a successful 4769 on the DC, under Kerberos Service Ticket Operations. Without that subcategory forwarded, there is nothing to alert on.

**Quiz:** During recovery, why should you remove the attacker's access before resetting krbtgt and admin passwords?
A. If the attacker still controls an admin path or DCSync rights, they will simply read the new secrets
B. Password resets fail while users are signed in
C. krbtgt cannot be reset while the network is up
D. It does not matter which comes first

*Answer:* A. If the attacker still controls an admin path or DCSync rights, they will simply read the new secrets. Resets only help once the attacker cannot reach the new values. CISA's guidance for identity compromise is a full reconstitution, not piecemeal fixes.

## Sources

- [Microsoft Learn: Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Microsoft Learn: Appendix B, privileged accounts and groups in Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/appendix-b--privileged-accounts-and-groups-in-active-directory)
- [Microsoft Learn: Appendix C, protected accounts and groups (AdminSDHolder)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/appendix-c--protected-accounts-and-groups-in-active-directory)
- [RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120)
- [Microsoft Learn: Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [[MS-NLMP]: NTLM v2 authentication](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nlmp/5e550938-91d4-459f-b67d-75d70009e3f3)
- [Microsoft Learn: Overview of SMB signing](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing-overview)
- [Microsoft KB5005413: Mitigating NTLM relay attacks on AD CS (PetitPotam)](https://support.microsoft.com/en-us/topic/kb5005413-mitigating-ntlm-relay-attacks-on-active-directory-certificate-services-ad-cs-3612b773-4043-4aa9-b23d-b87910cd3429)
- [Microsoft Learn: Event 4769, a Kerberos service ticket was requested](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769)
- [Microsoft Learn: Event 4768, a Kerberos authentication ticket (TGT) was requested](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4768)
- [Microsoft Learn: Detect and remediate RC4 usage in Kerberos](https://learn.microsoft.com/en-us/windows-server/security/kerberos/detect-remediate-rc4-kerberos)
- [MITRE ATT&CK T1558.003: Kerberoasting](https://attack.mitre.org/techniques/T1558/003/)
- [MITRE ATT&CK T1003.006: DCSync](https://attack.mitre.org/techniques/T1003/006/)
- [Microsoft Learn: Kerberos constrained delegation overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview)
- [Microsoft Learn: AD forest recovery, resetting the krbtgt password](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-reset-the-krbtgt-password)
- [Microsoft Learn: DS-Replication-Get-Changes-All extended right](https://learn.microsoft.com/en-us/windows/win32/adschema/r-ds-replication-get-changes-all)
- [Schroeder and Christensen (SpecterOps): Certified Pre-Owned, abusing AD CS](https://specterops.io/wp-content/uploads/sites/3/2022/06/Certified_Pre-Owned.pdf)
- [CISA Emergency Directive 20-04: Netlogon (Zerologon), CVE-2020-1472](https://www.cisa.gov/news-events/directives/ed-20-04-mitigate-netlogon-elevation-privilege-vulnerability-august-2020-patch-tuesday)
- [Microsoft KB5008380: Authentication updates (CVE-2021-42287)](https://support.microsoft.com/en-us/topic/kb5008380-authentication-updates-cve-2021-42287-9dafac11-e0d0-4cb8-959a-143bd0201041)
- [Microsoft Learn: Defender for Identity classic security alerts](https://learn.microsoft.com/en-us/defender-for-identity/alerts-mdi-classic)
- [Microsoft Learn: Protected Users security group](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group)
- [Microsoft Learn: Enterprise access model](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model)
- [CISA Alert AA21-265A: Conti ransomware](https://www.cisa.gov/news-events/alerts/2021/09/22/conti-ransomware)
- [CISA Advisory AA20-352A: APT compromise (SolarWinds, SAML token abuse)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a)
