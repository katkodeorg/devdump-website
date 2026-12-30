# ChaosDB: cross-tenant keys from Azure Cosmos DB notebooks

A chain of misconfigurations in the Jupyter Notebook feature of Azure Cosmos DB let Wiz researchers climb from their own notebook container to the primary keys of other customers' databases. Microsoft disabled the feature two days after the August 2021 report.

## Affected

Azure Cosmos DB accounts with the Jupyter Notebook feature enabled (on by default for new accounts from February 2021), exposing each account's primary read-write key. No customer action could have prevented it.

## Story

Azure Cosmos DB is Microsoft's managed NoSQL database. Each account has a primary key that, as Wiz puts it, is the equivalent of the root password: whoever holds it can read, write and delete the account's data from anywhere the account accepts connections. In 2019 Microsoft added a Jupyter Notebook feature that let customers explore their data with code, and Wiz reports it was turned on automatically for new Cosmos DB accounts in February 2021.

In August 2021 Nir Ohfeld and Sagi Tzadik of Wiz Research looked at the notebook container that the feature gave every customer. Running code there was the point of the feature. The question was what that code could reach. Within about a week they had the primary keys of other customers' databases and certificates for parts of Cosmos DB's own infrastructure. They reported it to Microsoft on 12 August, and Wiz saw the feature disabled two days later.

Wiz named it ChaosDB and stressed that, unlike most cloud database leaks, "customers were not at fault". The bug lived entirely in the provider's side of a managed service. Microsoft confirmed that several thousand customers were affected and paid Wiz a 40,000 US dollar bounty. The researchers presented the full chain at Black Hat Europe 2021.

## How it worked

Wiz describes a chain of separate misconfigurations, each harmless-looking alone. Together they turned a sandbox for one customer's code into a view of every customer in the same cluster.

1. **Root inside the notebook.** Notebook code was meant to run as an unprivileged user. Each language had its own host process, and the one for C# ran as root, so any C# code ran as root in the container.
2. **A firewall the tenant could edit.** The rules blocking the container from internal addresses were `iptables` rules inside the container itself. As root they could simply be removed. Wiz's point: such rules must be enforced outside the workload they constrain.
3. **The host's control plane in reach.** With the rules gone, the container could reach the metadata service and WireServer, the Azure endpoint that serves configuration and certificates to VM agents. These belonged to the shared Windows host VM, not to the customer. WireServer handed that host's certificates, including their private keys, to code running in the container.
4. **One certificate, many tenants.** Those certificates authenticated to the regional Service Fabric cluster (Microsoft's orchestrator, comparable to Kubernetes) that managed more than 500 Cosmos DB instances, and decrypted the secrets it stored for each one: every account's primary key and notebook tokens.

The primary keys were the prize: long-lived, full read, write and delete, and usable from the internet against any account that accepted outside connections. Wiz also found that the same certificate authenticated to more than 100 internet-reachable Service Fabric instances in other regions.

## Timeline

- 2019: Microsoft adds the Jupyter Notebook feature to Cosmos DB, according to Wiz.
- 2021-02: The notebook feature is turned on automatically for newly created Cosmos DB accounts, Wiz reports.
- 2021-08-09: Wiz researchers first gain unauthorised access to Cosmos DB accounts through the notebook chain.
- 2021-08-12: Wiz sends its advisory to the Microsoft Security Response Center (MSRC).
- 2021-08-14: Wiz observes that the vulnerable notebook feature has been disabled.
- 2021-08-16: MSRC confirms the behaviour; Wiz sees some obtained credentials revoked.
- 2021-08-17: MSRC awards a 40,000 US dollar bounty for the report.
- 2021-08-23: MSRC confirms that several thousand customers were affected.
- 2021-08-25: Public disclosure; Microsoft notifies potentially affected customers to regenerate their primary keys.
- 2021-11-10: Wiz researchers present the full ChaosDB chain at Black Hat Europe 2021; Wiz publishes the full technical walkthrough the next day, 11 November.

## Impact

Wiz proved full admin access to thousands of companies' Cosmos DB instances (database, notebook environment and notebook storage), among them many Fortune 500 companies, and reached internal storage holding Cosmos DB infrastructure logs and metadata. It also obtained the TLS certificate for the notebook domain, which would have allowed intercepting customers' notebook traffic.

Microsoft says its forensic investigation found no access to customer data by third parties or the researchers beyond the reported activity. It notified the customers whose keys may have been exposed: those actively using the notebook feature or who created an account during the researchers' activity window of 7 to 13 August 2021. Wiz argued that the window of exposure was much longer, since the bug had been exploitable for at least several months, and that many more customers might be at risk.

The broader effect was on how people think about managed services: ChaosDB showed that a provider's own feature, enabled by default, could break tenant isolation without any customer mistake.

## Fix

Microsoft turned off the notebook feature for all customers within about 48 hours of the report and kept it off pending a security redesign, according to Wiz. It revoked some of the exposed internal credentials and asked affected customers to regenerate their primary read-write key; Microsoft states the secondary and read-only keys were not exposed.

Key rotation can break applications that use the key, so Wiz's guidance is a double rotation: move applications to the secondary key, regenerate the primary, then move them onto the new primary. Wiz noted that CISA's guidance recommended regenerating keys for all Cosmos DB accounts.

Longer term, Microsoft and Wiz both point customers away from shared master keys: use role-based access control (RBAC), so access is per identity and auditable, restrict network access with firewall rules, virtual networks or Private Link, and rotate keys on a schedule if keys must be used.

## Detection

Customers had almost nothing to detect with, because the flaw was in Microsoft's infrastructure. What they could do:

- **Find exposed accounts**: Wiz published a way to tell whether an account had notebooks enabled, by looking for a notebook workspace resource in the account's template.
- **Check key use**: Microsoft advised reviewing Cosmos DB diagnostic logs for unusual IP addresses and enabling diagnostic logging and Azure Defender.
- **Track rotation**: Wiz found no API that reports when a key was last rotated, so it tracked progress through the activity log's key regeneration events.

On Microsoft's side, the investigation matched the researchers' activity against internal logs and then searched for similar past activity. MSRC said it was exploring more monitoring to detect unintended data access.

## Lessons

- A feature that runs customer code is a sandbox; every privilege and network rule around it must hold even when the code inside is root.
- Enforce network isolation outside the workload. Firewall rules inside a container its tenant can control do not isolate anything.
- Shared infrastructure credentials are cross-tenant credentials. One certificate that unlocks a whole cluster turns one escape into every customer.
- Long-lived master keys make any leak permanent until rotation. Prefer per-identity access with RBAC, and practise rotating keys.
- Default-on features widen exposure silently; customers who never used notebooks were still affected.

## Sources

- [Wiz: ChaosDB, how we hacked thousands of Azure customers' databases (August 2021)](https://www.wiz.io/blog/chaosdb-how-we-hacked-thousands-of-azure-customers-databases)
- [Wiz: ChaosDB explained, Azure's Cosmos DB vulnerability walkthrough (with disclosure timeline)](https://www.wiz.io/blog/chaosdb-explained-azures-cosmos-db-vulnerability-walkthrough)
- [Microsoft MSRC: Update on Vulnerability in the Azure Cosmos DB Jupyter Notebook Feature](https://www.microsoft.com/en-us/msrc/blog/2021/08/update-on-vulnerability-in-the-azure-cosmos-db-jupyter-notebook-feature)
- [Wiz: ChaosDB, how to discover your vulnerable Azure Cosmos DBs and protect them](https://www.wiz.io/blog/protecting-your-environment-from-chaosdb)
- [Black Hat Europe 2021: ChaosDB, How We Hacked Databases of Thousands of Azure Customers](https://infocondb.org/con/black-hat/black-hat-europe-2021/chaosdb-how-we-hacked-databases-of-thousands-of-azure-customers)
