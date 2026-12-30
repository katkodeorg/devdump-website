# IngressNightmare (ingress-nginx admission controller RCE)

The Kubernetes ingress-nginx admission webhook, reachable without authentication from any pod, turned submitted Ingress objects into NGINX config and test-ran it. Config injection made that test run attacker code, exposing every Secret in the cluster.

## Affected

Kubernetes ingress-nginx controller before v1.11.5 and v1.12.1 with the validating admission webhook enabled (the default); the Kubernetes project said over 40% of Kubernetes administrators use it.

## Story

Ingress-nginx is the Kubernetes project's own ingress controller: it turns Ingress objects, which describe how outside traffic should reach services, into configuration for an NGINX reverse proxy. It is one of the most common ways to expose applications from a cluster.

Between 31 December 2024 and 21 January 2025, Nir Ohfeld, Sagi Tzadik, Ronen Shustin and Hillai Ben-Sasson of Wiz Research reported a set of related bugs to Kubernetes. Several proposed fixes were bypassed during the process before the maintainers settled on removing the risky step entirely. Kubernetes published fixes in ingress-nginx v1.12.1 and v1.11.5 on 24 March 2025, with five CVEs; Wiz named the set IngressNightmare.

The most serious, CVE-2025-1974 (CVSS 9.8), is the one that turns the others into an unauthenticated attack: the Kubernetes Security Response Committee wrote that combined with the configuration injection bugs, "anything on the Pod network has a good chance of taking over your Kubernetes cluster, with no credentials or administrative access required." Wiz estimated about 43% of cloud environments were vulnerable and found over 6,500 clusters exposing the admission controller directly to the Internet. The Kubernetes advisory said there were no known indicators of exploitation at disclosure.

## How it worked

An **admission controller** is a webhook the Kubernetes API server calls to validate objects before storing them. Ingress-nginx ran one to catch broken Ingress objects: it rendered the NGINX configuration the object would produce and ran `nginx -t` on it to see whether NGINX accepted it. Two design facts made that dangerous. Wiz notes the webhook, like many admission controllers, did not require authentication, so anything that could reach it on the pod network could send it requests. And by default the controller's service account can read all Secrets cluster-wide.

The chain, as Wiz and the Kubernetes advisory describe it:

1. **Configuration injection.** Several fields were copied into the NGINX config template without quoting: the `auth-url` annotation (CVE-2025-24514), `auth-tls-match-cn` (CVE-2025-1097) and the mirror settings, including the object's UID (CVE-2025-1098). A crafted value could end the intended directive and add new ones.
2. **Code execution during the test.** `nginx -t` is meant to only check the file, but some directives take effect while it is parsed. Wiz found one that loads a shared library, and showed that an attacker could get a library file onto the pod for it to load. Code then runs inside the controller's pod (CVE-2025-1974).
3. **Escalation.** From there, the controller's credentials read every Secret in every namespace, which often means cluster takeover.

The NVD record classifies CVE-2025-1974 as CWE-653, improper isolation: a validation step ran attacker-influenced config with the controller's full privileges.

## Timeline

- 2024-12-31: Wiz Research reports CVE-2025-1974 and CVE-2025-24514 to Kubernetes; CVE-2025-1097 follows on 2 January.
- 2025-01: Kubernetes proposes fixes; Wiz reports bypasses for several of them, and reports CVE-2025-1098 on 21 January.
- 2025-02-07: Kubernetes releases internal patches for the three configuration injection bugs.
- 2025-02-20: Kubernetes tells Wiz it has removed NGINX configuration validation from the admission controller, resolving CVE-2025-1974.
- 2025-03-10: Kubernetes sends embargo notifications about the five vulnerabilities.
- 2025-03-24: Public disclosure: ingress-nginx v1.12.1 and v1.11.5 released; Kubernetes blog and advisory, Wiz write-up naming IngressNightmare.
- 2026-03: Retirement of ingress-nginx: an update to Wiz's post says maintenance halts in March 2026 with no further security fixes, and recommends moving to Gateway API controllers.

## Impact

NVD and the Kubernetes advisory describe unauthenticated code execution in the context of the ingress-nginx controller for anyone with access to the pod network, leading to disclosure of the Secrets the controller can read, which in the default installation is all Secrets cluster-wide. Datadog describes the next step as stealing the controller's service account token and reading every Secret, and Wiz and Kubernetes both warn this can mean complete cluster takeover.

Reach was wide because of where the bug sat. Kubernetes said over 40% of Kubernetes administrators use ingress-nginx, and Wiz estimated about 43% of cloud environments were vulnerable. Usually the webhook is only reachable inside the cluster, so the attacker first needs a foothold in some pod: Wiz and Datadog point out that a compromised web application or an SSRF bug in any workload is enough. Clusters that exposed the webhook to the Internet, over 6,500 by Wiz's count, were open to anyone.

## Fix

Upgrade ingress-nginx to v1.12.1, v1.11.5 or later, which fix all five CVEs. If you cannot upgrade immediately, Kubernetes advised disabling the validating admission webhook: with Helm, set `controller.admissionWebhooks.enabled=false`; for manual installs, delete the `ingress-nginx-admission` ValidatingWebhookConfiguration and remove `--validating-webhook` from the controller's arguments. Re-enable it after upgrading.

Wiz also recommended network policies so that only the Kubernetes API server can reach the admission webhook, and never exposing it publicly. Longer term, narrow the controller's RBAC role if your setup allows it, and plan a migration: Wiz's updated post says ingress-nginx maintenance halts in March 2026 and recommends moving to the Gateway API.

## Detection

First find out whether you run ingress-nginx at all; the Kubernetes advisory gives a label selector to list its pods across namespaces. Then check its version and whether the admission webhook service is reachable from outside the cluster or from untrusted workloads.

For attempted exploitation, Datadog suggests comparing the controller's admission log events with API server audit logs: every legitimate validation should match a create or update of the same Ingress in the API server's logs. A validation with no matching API event suggests someone talked to the webhook directly. At runtime, Wiz points to unusual review requests and unexpected shared library loads in the controller pod as signals, and any use of the controller's service account to read Secrets it does not normally touch deserves investigation.

## Lessons

- Validation that executes the thing being validated is execution. Run such checks in a sandbox with no credentials, or not at all.
- Templating untrusted values into a config language is injection, just like SQL. Quote or encode every value for the target syntax.
- Internal endpoints are not trusted endpoints. Authenticate webhooks and restrict who can reach them with network policy.
- Least privilege matters most for the components that parse user input; a cluster-wide Secrets role turned a parser bug into takeover.
- When fixes keep getting bypassed, remove the dangerous capability instead of adding more filters.

## Sources

- [Kubernetes advisory issue #131009: CVE-2025-1974 ingress-nginx admission controller RCE escalation](https://github.com/kubernetes/kubernetes/issues/131009)
- [Kubernetes blog: Ingress-nginx CVE-2025-1974, what you need to know](https://kubernetes.io/blog/2025/03/24/ingress-nginx-cve-2025-1974/)
- [NVD: CVE-2025-1974](https://nvd.nist.gov/vuln/detail/CVE-2025-1974)
- [ingress-nginx commit cfe3923: Controller, several security fixes (#13068)](https://github.com/kubernetes/ingress-nginx/commit/cfe3923bd657a82226eb58d3307204a8a8802db4)
- [Wiz Research: CVE-2025-1974, the IngressNightmare in Kubernetes](https://www.wiz.io/blog/ingress-nginx-kubernetes-vulnerabilities)
- [Datadog Security Labs: IngressNightmare overview, detection and remediation](https://securitylabs.datadoghq.com/articles/ingress-nightmare-vulnerabilities-overview-and-remediation/)
