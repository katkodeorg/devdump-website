# Rails XML and YAML parameter parsing (CVE-2013-0156)

Rails parsed XML request bodies by default and honoured a type attribute that could ask for YAML or a Ruby Symbol. YAML can build arbitrary Ruby objects, so a single POST could reach code execution on almost any Rails app.

## Affected

Ruby on Rails, all versions before 2.3.15, 3.0.19, 3.1.10 and 3.2.11 (the advisory: "Versions Affected: ALL versions").

## Story

On 8 January 2013 Aaron Patterson announced Rails 3.2.11, 3.1.10, 3.0.19 and 2.3.15, with two security fixes and a request to update immediately. The advisory for CVE-2013-0156 listed every Rails version as affected and warned that the weaknesses let attackers bypass authentication, inject SQL, execute arbitrary code or cause a denial of service. Parts of the issue had already been disclosed publicly, and eight people were credited with reporting it.

What made it alarming was the absence of preconditions. Patrick McKenzie (Kalzumeus) summed it up for startup founders: the bugs let attackers execute code on virtually every Rails application, needing nothing more than for it to be on the Internet. Rapid7's HD Moore wrote the next day that, if researchers' claims of command execution held up, thousands of production sites were at risk, and Rapid7 soon published Metasploit scanner and exploit modules.

It was the start of a rough month. Later in January a second Rails patch followed (CVE-2013-0333); McKenzie describes the two bugs as XML that could include YAML and JSON parsing that Rails had implemented with YAML, and the same insight was used to compromise rubygems.org through YAML in gem metadata. The lesson spread well beyond Ruby: turning untrusted bytes into live objects is a code execution risk.

## How it worked

Rails let clients send parameters as XML as well as form data, and parsed XML request bodies by default. To be convenient, the XML parser honoured a `type` attribute on each element and cast the value to that type, using a table in `ActiveSupport::XmlMini`: `integer`, `date`, `boolean` and so on. Two entries were not safe for user data: `symbol`, which turned the text into a Ruby Symbol, and `yaml`, which called `YAML::load` on it.

YAML is a data format, but Ruby's YAML loader can also rebuild objects of arbitrary classes with chosen instance variables. So a parameter typed as YAML could become an object of almost any class loaded in the app. Rapid7 explained how that turns into impact: a Symbol or crafted object passed into a `find_by` query could change the SQL, and some classes run code when they are initialised or when the app calls methods on them, which public research turned into remote code execution. NVD describes it as object injection through improper restriction of casts of string values (CWE-20).

The app did not need to accept XML on purpose. Any controller action was reachable, because the parameter parser ran before the controller code ever looked at the input.

## Timeline

- 2013-01-06: Jeremy Kemper commits the fix: Safe XML params parsing, no symbols or YAML.
- 2013-01-08: Rails 3.2.11, 3.1.10, 3.0.19 and 2.3.15 are released with fixes for CVE-2013-0155 and CVE-2013-0156.
- 2013-01-09: Rapid7 (HD Moore) explains the impact; a Metasploit scanner and exploit module follow.
- 2013-01-13: NVD publishes CVE-2013-0156.
- 2013-01: Later in the month a second Rails fix, CVE-2013-0333, ships, and rubygems.org is compromised through YAML in gem metadata.
- 2013-01-31: Patrick McKenzie publishes What The Rails Security Issue Means For Your Startup.

## Impact

Almost every Internet-facing Rails application was exploitable without authentication until patched, because the vulnerable parser ran on every request whether or not the app used XML. The advisory lists authentication bypass, SQL injection, code execution and denial of service as possible outcomes; NVD adds memory and CPU exhaustion through nested XML entity references.

Public exploit tooling appeared within days, and McKenzie argued that a six-hour window between a patch and the next business day was enough for an automated scanner on a botnet to try substantially every Rails app on the Internet. McKenzie warned that forgotten apps were the biggest risk: old internal tools, staging servers and installed products such as Redmine that nobody owned. The bug also made YAML loading a recognised attack surface, which led quickly to the related JSON bug and the rubygems.org compromise.

## Fix

Upgrade to Rails 3.2.11, 3.1.10, 3.0.19 or 2.3.15; patches in git-am format were provided for each series. The fix makes `Hash.from_xml` refuse `symbol` and `yaml` types and adds `from_trusted_xml` for code that parses its own trusted XML.

The advisory gave workarounds for apps that could not upgrade at once. Apps that did not need XML parameters should remove the XML parser from the default parameter parsers. Apps that needed XML should delete the `symbol` and `yaml` entries from the XML cast table and consider lowering the REXML entity expansion limit. Separately, any app that had enabled the YAML parameter parser (on by default only in Rails 1.1.0) had to disable it, because the advisory said there is no fix for YAML object injection.

## Detection

Exposure was a version check, but finding every Rails app was the real work: McKenzie's advice was to keep an inventory of every application and its stack, and to have someone follow each stack's security announcements.

For attacks, defenders could look for requests with an XML content type sent to endpoints that normally receive form data or JSON, and for `type` attributes naming `yaml` or `symbol` in request bodies. After the fix, such requests raise `DisallowedType`, which shows up as server errors in logs. Rapid7 shipped a Metasploit scanner module so teams could test their own apps. A server that ran a vulnerable version on the Internet during the exploit window had to be treated as possibly compromised.

## Lessons

- Never deserialize untrusted data with a loader that can build arbitrary objects. Use safe loaders that return only plain data types.
- Convenience features in parsers (type attributes, auto-casting) become attack surface when they run on every request by default.
- Turn off input formats you do not use. Most apps never needed XML parameters, and removing the parser closed the hole.
- Keep an inventory of every app you run. The forgotten staging server or internal tool is the one that gets compromised.
- One new exploit technique gets reapplied quickly. After a bug class lands, expect related bugs in nearby code paths.

## Sources

- [Rails security list: Multiple vulnerabilities in parameter parsing in Action Pack (CVE-2013-0156)](https://groups.google.com/g/rubyonrails-security/c/61bkgvnSGTQ)
- [Rails blog: Rails 3.2.11, 3.1.10, 3.0.19, and 2.3.15 have been released](https://rubyonrails.org/2013/1/8/Rails-3-2-11-3-1-10-3-0-19-and-2-3-15-have-been-released)
- [NVD: CVE-2013-0156](https://nvd.nist.gov/vuln/detail/CVE-2013-0156)
- [Rails fix commit: Safe XML params parsing (CVE-2013-0156)](https://github.com/rails/rails/commit/43109ecb986470ef023a7e91beb9812718f000fe)
- [Rapid7 (HD Moore): Serialization Mischief in Ruby Land](https://www.rapid7.com/blog/post/2013/01/09/serialization-mischief-in-ruby-land-cve-2013-0156/)
- [Patrick McKenzie: What The Rails Security Issue Means For Your Startup](https://www.kalzumeus.com/2013/01/31/what-the-rails-security-issue-means-for-your-startup/)
