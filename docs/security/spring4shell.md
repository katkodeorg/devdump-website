# Spring4Shell

Spring's data binding let request parameters set nested properties of an object, and on JDK 9 a new path reached the class loader, around a 2010 blocklist. On Tomcat that meant changing logging settings to write a web shell.

## Affected

Spring Framework 5.3.0 to 5.3.17, 5.2.0 to 5.2.19 and older, Spring MVC or WebFlux, on JDK 9 or later. The known exploit needed a WAR on a standalone container such as Tomcat, not a Spring Boot jar.

## Story

Spring is a widely used application framework for Java web services. Late on Tuesday 29 March 2022, close to midnight GMT, two researchers from Ant Group, codeplutos and meizjm3i, reported a remote code execution flaw to VMware, which maintains Spring. The next day, while the team worked on a fix, full details leaked online: Rapid7 described a Chinese-speaking researcher publishing a GitHub commit with proof-of-concept exploit code, and Palo Alto Networks' Unit 42 saw scanning that same morning.

The confusion was considerable. A different and unrelated Spring bug, in Spring Cloud Function (CVE-2022-22963), had been published on 29 March, and many early reports mixed the two. Spring published an early announcement on 31 March and released Spring Framework 5.3.18 and 5.2.20 the same day, together with CVE-2022-22965, rated 9.8. Apache Tomcat followed with releases that closed the attack path from Tomcat's side.

In practice the published exploit needed several conditions at once, which limited how many systems were exposed, but the bug itself was more general, as the Spring team stressed.

## How it worked

Spring MVC **data binding** fills a Java object from request parameters: a form field called `name` calls `setName()`, and a dotted parameter such as `address.city` walks nested properties by calling `getAddress().setCity()`. This applies to controller parameters annotated `@ModelAttribute`, or with no annotation at all; it does not apply to `@RequestBody` JSON.

Every Java object has a `getClass()` method, so the path `class` is always there, and from a `Class` object more getters lead further. In 2010 CVE-2010-1622 showed that `class.classLoader` could reach the class loader, and Spring's fix in `CachedIntrospectionResults` was a **blocklist**: when introspecting `Class`, skip the `classLoader` and `protectionDomain` properties. Unit 42 notes the risk of that approach: anything not on the list gets through.

JDK 9 added the **Java Platform Module System**, and with it a `getModule()` method on `Class`. Unit 42 explains that this new module property gave another way to obtain the class loader: the path `class.module.classLoader` reached it without touching a blocked property name. On Tomcat, the web application's class loader exposes Tomcat's own objects, and Unit 42 describes the public exploit using it to change Tomcat's log configuration so that the log file became a JSP page containing a web shell in the web root. Requesting that page then ran commands.

That is why the known exploit needed JDK 9 or later, a WAR on standalone Tomcat, and a binding endpoint. NVD assigns CWE-94 (code injection). The class of bug, letting outside input set internal properties, is often called mass assignment.

## Timeline

- 2010: CVE-2010-1622: class.classLoader binding leads to code execution; Spring 2.5.6.SEC02 adds a blocklist for Class properties.
- 2022-03-29: Spring Cloud Function publishes the unrelated CVE-2022-22963; late that night Ant Group researchers report the Spring Framework flaw to VMware.
- 2022-03-30: Details and proof-of-concept code leak online; Unit 42 sees scanning early that day.
- 2022-03-31: Spring publishes an early announcement, releases 5.3.18 and 5.2.20, and CVE-2022-22965 is published.
- 2022-03-31: Spring Boot 2.6.6 and 2.5.12 ship with the fixed framework.
- 2022-04-01: Apache Tomcat 10.0.20, 9.0.62 and 8.5.78 close the attack vector on Tomcat's side.
- 2022-04-13: Spring publishes CVE-2022-22968, a follow-up about the disallowedFields workaround.

## Impact

Unit 42 reported exploitation attempts in the wild and found most traffic came from variations of the public proof-of-concept tools, which would write a web shell onto the server if they succeeded. In its 8 April update Unit 42 said it had not yet confirmed any successful attempt that installed a web shell outside testing activity. The worst case was severe: code execution with the privileges of the application server on any exposed system.

The set of exposed systems was narrower than the panic suggested. Rapid7 noted the exploit did not work against out-of-the-box Spring installations, because the application had to use specific functionality, and the Spring team listed the conditions: JDK 9 or later, a traditional WAR on a standalone servlet container, and data binding on the affected versions. Tomcat, Payara and Glassfish were known to be vulnerable. Spring also warned that "the nature of the vulnerability is more general", so meeting fewer conditions was not proof of safety.

## Fix

Upgrade to Spring Framework 5.3.18 or 5.2.20 or later (Spring Boot 2.6.6 or 2.5.12 or later). Spring's announcement listed workarounds for teams that could not upgrade quickly: upgrade Tomcat to 10.0.20, 9.0.62 or 8.5.78, downgrade to Java 8, or set `disallowedFields` on `WebDataBinder` globally to reject `class.*` and similar paths.

Spring cautioned that the global `disallowedFields` workaround can leave loopholes, for example when a controller sets its own list, and a 13 April follow-up, CVE-2022-22968, concerned the data binding rules behind that workaround. The underlying lesson is to bind only the fields you mean to accept, by using dedicated form objects or an allowlist of fields, rather than letting a framework set any reachable property.

## Detection

Inventory first: find applications that run affected Spring versions on JDK 9 or later and are deployed as WAR files on Tomcat or another standalone container. Software composition analysis or an SBOM answers the version question; the deployment model usually needs a look at the build.

For attacks, useful signals are request parameters beginning with `class.` (the same pattern Spring's workaround rejects), unexpected changes to Tomcat's logging configuration, and new `.jsp` files in the web root, which is where the public exploit wrote its web shell; Unit 42 published the web shell file names it saw. Cloudflare deployed managed WAF rules for CVE-2022-22965 to block attempts while teams patched.

## Lessons

- Do not let a binder set arbitrary properties. Bind into dedicated objects or allowlist the fields you accept.
- Blocklists rot. A platform change (JDK 9 modules) reopened a hole that a 2010 blocklist had closed.
- Fix the type, not the name: the new rule blocks any ClassLoader property, however it is reached.
- Deployment details change exposure. The same code was exploitable as a WAR on Tomcat and not as a Spring Boot jar.
- In a leaked-bug scramble, check which CVE you are reading about. Two unrelated Spring bugs landed the same week.

## Sources

- [Spring: Spring Framework RCE, Early Announcement](https://spring.io/blog/2022/03/31/spring-framework-rce-early-announcement)
- [Spring: CVE-2022-22965 advisory](https://spring.io/security/cve-2022-22965)
- [NVD: CVE-2022-22965](https://nvd.nist.gov/vuln/detail/CVE-2022-22965)
- [Spring Framework commit 002546b: Refine PropertyDescriptor filtering](https://github.com/spring-projects/spring-framework/commit/002546b3e4b8d791ea6acccb81eb3168f51abb15)
- [Unit 42 (Palo Alto Networks): CVE-2022-22965, SpringShell RCE vulnerability analysis](https://unit42.paloaltonetworks.com/cve-2022-22965-springshell/)
- [Rapid7: Spring4Shell zero-day vulnerability in Spring Framework](https://www.rapid7.com/blog/post/2022/03/30/spring4shell-zero-day-vulnerability-in-spring-framework/)
- [Cloudflare: WAF mitigations for Spring4Shell](https://blog.cloudflare.com/waf-mitigations-sping4shell/)
