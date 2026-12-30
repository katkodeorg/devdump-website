# OMIGOD: no Authorization header, root on Azure Linux VMs

OMI, a management agent Azure silently installed on Linux VMs, ran commands as root for any request that simply left out the Authorization header. Wiz disclosed it in September 2021 and botnets were exploiting it within days.

## Affected

OMI before 1.6.8-1, installed by Azure services such as Log Analytics, Diagnostics and Automation, and by System Center. Remote code execution where OMI ports 5985, 5986 or 1270 were reachable.

## Story

Open Management Infrastructure (OMI) is an open-source project sponsored by Microsoft: in Wiz's description, essentially Windows Management Instrumentation for Linux and Unix. It gathers statistics and applies configuration, and it runs as root. When Azure customers enabled services such as Log Analytics, Azure Diagnostics or Azure Automation on a Linux VM, OMI was deployed onto the VM automatically. Wiz found that most customers had never heard of it.

In June 2021 Nir Ohfeld and colleagues at Wiz Research reported four OMI vulnerabilities to Microsoft. Three were local privilege escalations. The fourth, CVE-2021-38647, was unauthenticated remote code execution as root, which Wiz called "a textbook RCE vulnerability that you would expect to see in the 90's". They named the quartet OMIGOD, "because that was our reaction".

Microsoft shipped the fixed OMI 1.6.8-1 on 8 September 2021 and published the CVEs on Patch Tuesday, 14 September. Wiz noted that a fix commit titled "Enhanced security" had sat in the public GitHub repository since August, a month in which anyone diffing it could see the bug while customers had no patch.

The harder problem was delivery. Customers could not patch an agent they did not know they had, and Wiz's live updates on 14 and 15 September record that the first remediation guidance did not work and that new VMs were still getting vulnerable versions. Within days attackers, including Mirai botnets, were exploiting it.

## How it worked

OMI speaks a management protocol over HTTP. A client sends a command, such as running a shell command through the `ExecuteShellCommand` provider, and passes credentials in the HTTP `Authorization` header. The server runs the request as the authenticated user.

Wiz traced the bug to two details in `Unix/http/http.c`:

- **A default identity of root.** For each new connection the server allocates a zero-filled state structure. Its `authInfo` field, which holds the caller's Unix user and group IDs, therefore starts as uid 0 and gid 0: root.
- **A check that only covered failure.** When a request carried an `Authorization` header, the server authenticated it. When it carried none, the server only checked whether a previous authentication attempt had *failed*. A request that never tried to authenticate had not failed, so it fell through to the code that processes authorised messages, with the default uid 0 still in place.

So a well-formed command with no `Authorization` header ran as root. Remote exploitation needed one of OMI's ports to be reachable; Wiz notes that standalone installs, Azure Configuration Management and System Center Operations Manager exposed them by default, while services such as Log Analytics did not, leaving those VMs open to local privilege escalation only.

The local bugs had the same root: OMI's low-privileged front-end process forwarded some message types to the root back end without checking that authentication had happened, again carrying the root default.

## Timeline

- 2021-06-01: Wiz Research reports all four OMI vulnerabilities to the Microsoft Security Response Center (MSRC).
- 2021-07-16: MSRC confirms the remote code execution bug, CVE-2021-38647; the three privilege escalations are confirmed between 12 and 23 July.
- 2021-08-12: Wiz observes an Enhanced security commit in the public OMI repository that fixes all four bugs, weeks before any release.
- 2021-09-08: Microsoft releases the fixed OMI version 1.6.8-1.
- 2021-09-14: The four CVEs are published on Patch Tuesday; Wiz discloses OMIGOD. Microsoft's first remediation guidance does not work and is corrected the same day.
- 2021-09-16: Researchers report opportunistic exploitation across the internet, including a coin miner and Mirai botnet activity, according to Tenable's summary.
- 2021-09-17: Microsoft announces automatic updates for OMI in affected Azure services, to finish by 22 September; standalone installs still need manual updates.
- 2021-11-03: CISA adds CVE-2021-38647 to its Known Exploited Vulnerabilities catalog.

## Impact

Wiz estimated that thousands of Azure customers and millions of endpoints were affected, and found over 65% of a small sample of Azure tenants unknowingly at risk. Most of those VMs were exposed only to local privilege escalation, because most Azure services deployed OMI without opening its ports. Where the ports were open, CVE-2021-38647 gave an unauthenticated outsider root.

The internet-facing count was argued over. Tenable relays reports of over two million potentially exposed hosts, and Censys's analysis that, because the ports are shared with Windows Remote Management, targeted scans found far fewer: 56 publicly exposed hosts, mostly in Azure. Exploitation started fast anyway. Within days of disclosure Kevin Beaumont reported a test machine running a coin miner, GreyNoise saw around 80 IP addresses exploiting the bug, and Mirai botnet activity was reported. NVD rates it 9.8 of 10.

The lasting impact was on shared responsibility: the vulnerable software was chosen and installed by the cloud provider, yet patching it initially fell to customers who did not know it was there.

## Fix

Upgrade OMI to version 1.6.8-1 or later. Microsoft's guidance:

- For Azure services that deploy OMI as part of the default offering, Microsoft updated the VM extensions transparently, completing in late September 2021. Customers should keep automatic extension updates on.
- Standalone OMI, on-premises installs, System Center agents and some marketplace images needed manual updates; Microsoft listed each affected extension with its fixed version, and published a script to scan a subscription for vulnerable VMs.
- As defence in depth, keep VMs behind a network security group or perimeter firewall and restrict access to the OMI ports, TCP 5985, 5986 and 1270.

Wiz's early updates are a reminder to verify: the first official remediation did not work because Azure Linux machines were not configured with the repository that held the fixed package.

## Detection

First, find the agent. Wiz and Microsoft both stressed that customers should check every Linux VM for an installed OMI package and its version, and Microsoft pointed to Azure Security Center and a scanning script to find affected VMs and extensions.

For exploitation, Microsoft's guidance is that remotely executed commands run under the SCX provider's `ExecuteShellCommand`. With auditd collecting `execve` events, look for commands whose working directory is the SCX temporary directory, or enable verbose SCX logging and look for shell command invocations. Microsoft also published hunting guidance for Azure Sentinel.

On the network, inbound connections to ports 5985, 5986 or 1270 on Linux hosts from the internet are a red flag on their own.

## Lessons

- Initialise security state to deny. A zero-filled struct whose zero means root turns any missed check into full compromise.
- Check for successful authentication, not for the absence of failure. 'Not failed' is not the same as 'authorised'.
- Agents your provider installs are your attack surface too. Inventory what runs on your VMs, whoever put it there.
- Public fix commits disclose the bug. Release the patch, and a way to deploy it, before or with the commit.
- A patch is only a fix once it reaches machines; plan the update path for software customers do not know they run.

## Sources

- [Wiz: Secret Agent Exposes Azure Customers To Unauthorized Code Execution](https://www.wiz.io/blog/secret-agent-exposes-azure-customers-to-unauthorized-code-execution)
- [Wiz: OMIGOD, Critical Vulnerabilities in OMI Affecting Countless Azure Customers (technical write-up)](https://www.wiz.io/blog/omigod-critical-vulnerabilities-in-omi-azure)
- [Microsoft OMI: Enhanced security commit (fix for the four OMIGOD bugs)](https://github.com/microsoft/omi/commit/4ce2cf1cb0aa656b8eb934c5acc3f4d6a6796bfa)
- [Microsoft MSRC: Additional Guidance Regarding OMI Vulnerabilities within Azure VM Management Extensions](https://www.microsoft.com/en-us/msrc/blog/2021/09/additional-guidance-regarding-omi-vulnerabilities-within-azure-vm-management-extensions)
- [NVD: CVE-2021-38647](https://nvd.nist.gov/vuln/detail/CVE-2021-38647)
- [Tenable: CVE-2021-38647 (OMIGOD), critical flaw leaves Azure Linux VMs vulnerable](https://www.tenable.com/blog/cve-2021-38647-omigod-critical-flaw-leaves-azure-linux-vms-vulnerable-to-remote-code-execution)
