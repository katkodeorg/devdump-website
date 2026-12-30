# Drupalgeddon 2

Drupal's Form API treated array keys starting with # as instructions to the renderer, and request data could smuggle such keys in. An anonymous visitor could make a default Drupal 7 or 8 site call a PHP function of their choosing.

## Affected

Drupal core 7 before 7.58, 8.x before 8.3.9, 8.4.x before 8.4.6 and 8.5.x before 8.5.1; end-of-life Drupal 6 was also affected.

## Story

Drupal is an open-source content management system (CMS) that Check Point Research describes as used by more than one million sites, including governments, retailers and banks. On 21 March 2018 the Drupal security team took the unusual step of a public service announcement, PSA-2018-001, telling site owners to reserve time on 28 March between 18:00 and 19:30 UTC for a highly critical core release, because exploits might be developed within hours or days of it.

The advisory, SA-CORE-2018-002, landed on 28 March with a risk score of 24 out of 25 and the label remote code execution. Jasper Mattsson reported the bug, and a long list of core maintainers fixed it. The team even shipped patched releases for the unsupported 8.3.x and 8.4.x branches. The advisory said only that the flaw spanned several subsystems with multiple attack paths, and Check Point later wrote that the patch blurred the real attack vectors, possibly on purpose.

The quiet lasted two weeks. On 12 April Check Point Research, with Drupal specialists from Dofinity, published how the bug worked, and Unit 42 records the first public proof of concept on the same day. Automated attacks followed: by May, Unit 42 was cataloguing in-the-wild payloads that dropped web shells, IRC bots and cryptocurrency miners.

## How it worked

Drupal builds pages and forms from **renderable arrays**: nested PHP arrays where keys that start with `#` are properties for the renderer (`#type`, `#markup`, `#prefix`) and keys without it are child elements. Some properties name callbacks the renderer will call, such as `#pre_render`, `#post_render`, `#access_callback` and `#lazy_builder`. That is powerful when the array comes from module code, and dangerous if any of it comes from a request.

PHP parses request parameters with bracket syntax into nested arrays, so a form field that expects a string can arrive as an array with keys of the sender's choosing. Check Point found that on Drupal 8 a field on the anonymous registration form accepted such an array, and that the Form API's AJAX handling would later render that part of the form. Once the renderer reached the injected array, it read a callback property from it and called the PHP function it named, with request data as input. Unit 42 notes that public exploits for Drupal 7 used a different default form and two requests.

The root cause is a data and code mix-up: an internal metadata convention (`#` means "instruction") was reachable from user input. NVD classifies it as improper input validation (CWE-20). Drupal's fix did not chase each form. It removed every `#` key from `$_GET`, `$_POST`, `$_COOKIE` and `$_REQUEST` at the very start of each request, so user input can no longer carry renderer instructions anywhere.

## Timeline

- 2018-03-21: Drupal publishes PSA-2018-001, warning of a highly critical core release on 28 March between 18:00 and 19:30 UTC.
- 2018-03-28: SA-CORE-2018-002 and Drupal 7.58, 8.5.1, 8.4.6 and 8.3.9 are released; CVE-2018-7600 is rated 24 of 25 on Drupal's scale.
- 2018-04-12: Check Point Research and Dofinity publish the root cause; Unit 42 records the first public proof of concept the same day.
- 2018-05-01: Unit 42 publishes an analysis of in-the-wild exploits dropping web shells, bots and cryptocurrency miners.
- 2021-11-03: CISA adds CVE-2018-7600 to its Known Exploited Vulnerabilities catalog.

## Impact

Any unpatched Drupal 7 or 8 site with a default or common configuration could be taken over by an anonymous request, and NVD scores the CVE 9.8. Check Point showed a full path from the bug to an administrator account, a backdoor module and shell commands on the server. Unit 42 estimated the exposure at over one million Drupal sites.

Once proofs of concept were public, mass exploitation was automated. Unit 42's samples included file upload web shells, a Perl IRC shell, a site takeover and several cryptocurrency miners, one of which killed competing miners. Sites that had not patched in the two weeks before the details went public had to be treated as possibly compromised, not just out of date.

## Fix

Upgrade Drupal core: 7.58, or 8.5.1 for Drupal 8 (8.4.6 and 8.3.9 were issued as exceptions for unsupported branches, with the advice to move to 8.5.x). Drupal also named patch commits for sites that could not upgrade immediately. Drupal 6 was end of life, so its users were pointed to long-term support vendors.

The fix is structural: a request sanitizer strips keys that start with `#` from all user input at bootstrap, with a configurable allow list and optional logging of removed keys. Because the patch closed the whole input path, it did not depend on finding every vulnerable form.

## Detection

Exposure was easy to assess: the Drupal version on each site. Drupal's PSA gave owners a week's notice of the release window so they could have people ready to patch on the day.

For attacks, Unit 42 and other vendors shipped network signatures for request bodies containing render properties such as `#post_render`, `#pre_render`, `#access_callback` and `#lazy_builder`, alongside names of dangerous PHP functions. On the host, signs of compromise were unexpected PHP files in the web root, new administrator accounts or modules, web server processes starting downloaders, and miners using the CPU. Drupal 7.58's sanitizer can also log the keys it removes, which turns attempted exploitation into a log line.

## Lessons

- Never let request data reach a structure where some keys mean instructions. Validate the type and shape of input, not just its content.
- Fix the input path, not each sink: stripping dangerous keys at the entry point closed every form at once.
- When a highly critical patch ships for popular software, expect working exploits within days. Plan the patch window before the release.
- Callback-by-name features (render callbacks, dynamic dispatch) turn data confusion into code execution. Keep them away from untrusted input.

## Sources

- [Drupal SA-CORE-2018-002: Drupal core, highly critical, remote code execution](https://www.drupal.org/sa-core-2018-002)
- [Drupal PSA-2018-001: upcoming highly critical security release](https://www.drupal.org/psa-2018-001)
- [NVD: CVE-2018-7600](https://nvd.nist.gov/vuln/detail/CVE-2018-7600)
- [Drupal 7.58 request-sanitizer.inc (the fix)](https://github.com/drupal/drupal/blob/7.58/includes/request-sanitizer.inc)
- [Check Point Research: Uncovering Drupalgeddon 2](https://research.checkpoint.com/2018/uncovering-drupalgeddon-2/)
- [Unit 42: Exploit in the Wild, Drupalgeddon2 analysis of CVE-2018-7600](https://unit42.paloaltonetworks.com/unit42-exploit-wild-drupalgeddon2-analysis-cve-2018-7600/)
