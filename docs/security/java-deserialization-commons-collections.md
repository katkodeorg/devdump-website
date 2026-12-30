# Java deserialization and the Commons Collections gadget chain

Java programs that read serialized objects from the network rebuild whichever classes the bytes name. Researchers showed that classes in Apache Commons Collections, on countless classpaths, could be chained so that deserializing one object ran a command.

## Affected

Any Java application that deserialized untrusted data with Apache Commons Collections (before 3.2.2 or 4.1) on its classpath; public exploits in 2015 targeted WebLogic, WebSphere, JBoss, Jenkins and OpenNMS.

## Story

In January 2015, at AppSecCali, Gabriel Lawrence and Chris Frohoff gave a talk called Marshalling Pickles about deserializing untrusted data in Python, Ruby and Java. They released ysoserial, a tool that builds Java "gadget chains" from classes in common libraries, including one through Apache Commons Collections that ends in a command being run. FoxGlove Security later wrote that the world did not seem to care.

That changed on 6 November 2015, when FoxGlove Security published working pre-authentication exploits for the latest versions of WebLogic, WebSphere, JBoss, Jenkins and OpenNMS, all of which accepted serialized Java objects somewhere and shipped Commons Collections. Their point was that nobody had connected the library gadget to the products that exposed deserialization, and that no patched version of the library existed yet.

The response came within days. Apache Commons opened COLLECTIONS-580 on 7 November and on 10 November published a statement that the real problem was applications trusting Java serialization, not one library. Oracle issued a Security Alert for WebLogic (CVE-2015-4852) the same day, crediting Matthias Kaiser of Code White. Commons Collections 3.2.2 followed on 18 November and 4.1 on 27 November. Deserialization of untrusted data became a recognised bug class (CWE-502) that kept producing critical bugs for years.

## How it worked

Java **serialization** turns an object graph into bytes, and `ObjectInputStream.readObject()` turns bytes back into objects. The stream names the classes to create, and while rebuilding them Java calls each class's own `readObject` method if it has one. So whoever controls the bytes chooses which classes on the classpath are instantiated and which of their methods run, before the application ever looks at the result.

Java used this everywhere: HTTP parameters and cookies, RMI, JMX and custom protocols, as FoxGlove listed. The missing piece was a dangerous class. Frohoff and Lawrence found that ordinary classes in Commons Collections could be linked into a **gadget chain**: a sequence of legitimate methods that deserialization triggers one after another. The key link was `InvokerTransformer`, which calls any method by name using reflection, so the chain could end in a method call that starts an operating system command. Apache's statement describes it the same way: attackers chain `readObject` methods of classes on the classpath to execute commands.

The library did nothing wrong in normal use; `InvokerTransformer` is a legitimate feature. The vulnerability was the application deserializing untrusted bytes, and the library supplied the gadgets. That is why Apache warned that hardening one library is not enough: other gadgets exist in other libraries.

## Timeline

- 2015-01-28: Gabriel Lawrence and Chris Frohoff present Marshalling Pickles at AppSecCali and release ysoserial with a Commons Collections gadget chain.
- 2015-11-06: FoxGlove Security publishes pre-authentication exploits for WebLogic, WebSphere, JBoss, Jenkins and OpenNMS; no fixed library exists.
- 2015-11-07: Apache Commons opens COLLECTIONS-580, Arbitrary remote code execution with InvokerTransformer.
- 2015-11-10: Apache Commons publishes its statement; Oracle issues a Security Alert for WebLogic, CVE-2015-4852.
- 2015-11-18: Commons Collections 3.2.2 is released with InvokerTransformer deserialization disabled by default.
- 2015-11-27: Commons Collections 4.1 is released with the same change.
- 2021-11-03: CISA adds CVE-2015-4852 to its Known Exploited Vulnerabilities catalog.

## Impact

The bug turned every Java product that accepted serialized objects from the network, and shipped Commons Collections, into a remote code execution target, often before authentication. FoxGlove's exploits ran against the newest versions of major application servers and Jenkins, and FoxGlove noted that a GitHub search for the library returned over 1,300 results. Oracle rated the WebLogic issue remotely exploitable without authentication.

Fixing was slow because Java applications bundle their own copies of libraries: as FoxGlove put it, unlike a shared OpenSSL library, every application server and every deployed application may carry its own jar, so each had to be found and updated. And because the root cause is deserialization itself, new gadget chains in other libraries kept appearing after this one was closed.

## Fix

There were three layers. Library: Commons Collections 3.2.2 and 4.1 refuse to serialize or deserialize `InvokerTransformer` unless a system property re-enables it. Before those releases, FoxGlove's stopgap was to remove the `InvokerTransformer` class from the jar and test thoroughly. Products: vendors had to fix the endpoints that deserialized network data; Oracle's Security Alert urged WebLogic customers to apply its updates as soon as possible.

Application: Apache's statement put the main responsibility on applications. Avoid Java serialization with untrusted peers; if it cannot be avoided, use an `ObjectInputStream` subclass whose `resolveClass` allows only expected classes. OWASP's current advice is to configure serialization filters with a class allowlist and limits on graph depth, references, array length and stream size, and notes that filtering still does not make arbitrary untrusted deserialization safe.

## Detection

Finding exposure meant two inventories: where the application deserializes data it did not create, and which gadget libraries sit on that classpath. FoxGlove searched installed products for the `InvokerTransformer` class to find bundled copies of the library. OWASP lists code patterns to review, such as `ObjectInputStream.readObject`, `XMLDecoder` and older XStream `fromXML`.

On the network, Java serialization streams are recognisable: OWASP notes the hex bytes `AC ED 00 05` at the start, `rO0` when Base64-encoded, and the content type `application/x-java-serialized-object`. Such data arriving from outside, in a cookie, parameter or custom protocol, marks an endpoint to review. Serialization filters can also log rejected classes, which turns an attempted gadget chain into an alert.

## Lessons

- Deserializing untrusted data lets the sender choose which code runs. Prefer data-only formats such as JSON mapped to explicit types.
- Every library on the classpath is attack surface, including ones your code never calls directly.
- If you must deserialize, allow-list the exact classes you expect and bound the input size; a deny list of known gadgets will always be behind.
- Bundled dependencies multiply patch work. Know which jars each deployed application carries, not just which ones you declared.
- A public talk and tool can sit unnoticed for months. Connecting a library bug to the products that expose it is what makes it urgent.

## Sources

- [Frohoff and Lawrence: Marshalling Pickles (AppSecCali 2015) and ysoserial](https://frohoff.github.io/appseccali-marshalling-pickles/)
- [FoxGlove Security: What do WebLogic, WebSphere, JBoss, Jenkins, OpenNMS and your application have in common?](https://foxglovesecurity.com/2015/11/06/what-do-weblogic-websphere-jboss-jenkins-opennms-and-your-application-have-in-common-this-vulnerability/)
- [Apache Commons statement to widespread Java object de-serialisation vulnerability](https://blogs.apache.org/foundation/entry/apache_commons_statement_to_widespread)
- [Apache JIRA COLLECTIONS-580: Arbitrary remote code execution with InvokerTransformer](https://issues.apache.org/jira/browse/COLLECTIONS-580)
- [Commons Collections 3.2.2 InvokerTransformer.java (the fix)](https://github.com/apache/commons-collections/blob/collections-3.2.2/src/java/org/apache/commons/collections/functors/InvokerTransformer.java)
- [Oracle Security Alert for CVE-2015-4852](https://www.oracle.com/security-alerts/alert-cve-2015-4852.html)
- [NVD: CVE-2015-4852](https://nvd.nist.gov/vuln/detail/CVE-2015-4852)
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
