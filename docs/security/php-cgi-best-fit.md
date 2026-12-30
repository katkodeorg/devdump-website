# PHP-CGI Best-Fit argument injection (CVE-2024-4577)

PHP's 2012 defence against query strings turning into php-cgi command-line options checked for a leading hyphen. On Windows, Best-Fit character conversion turned a soft hyphen into a real one after the check, reviving remote code execution.

## Affected

PHP on Windows as CGI under Apache, or with php-cgi.exe exposed (XAMPP's default): 8.1 before 8.1.29, 8.2 before 8.2.20, 8.3 before 8.3.8, and end-of-life branches; confirmed for Chinese and Japanese locales.

## Story

In 2012 PHP fixed CVE-2012-1823, an argument injection in PHP running as CGI: Apache passes a query string without an `=` to the CGI program as command-line arguments, so a request could hand `php-cgi` options of its choosing. The fix checked whether the decoded query string started with a hyphen and, if so, ignored the command line.

In May 2024 Orange Tsai of DEVCORE found that this check fails on Windows in some locales, because of a character-conversion feature called **Best-Fit**. DEVCORE reported it through PHP's disclosure process on 7 May; PHP developers confirmed it the same day, iterated on fixes, and released PHP 8.3.8, 8.2.20 and 8.1.29 on 6 June 2024. DEVCORE published its alert the same day, warning that XAMPP for Windows was vulnerable by default.

Exploitation followed almost immediately. Imperva reported attacker activity using the bug from as early as 8 June, including web shell upload attempts and attempts to deploy the TellYouThePass ransomware, and CISA added the CVE to its Known Exploited Vulnerabilities catalog on 12 June (NVD). Tsai and co-author splitline later generalised the bug class in the WorstFit research presented at Black Hat Europe 2024.

## How it worked

Windows stores text internally as UTF-16, but programs that use the older "ANSI" APIs receive strings converted to the system's code page. When a character has no exact equivalent in that code page, Windows may substitute a similar-looking one. That substitution is **Best-Fit** mapping.

PHP's advisory gives the critical case: under code pages 932, 936 and 950 (Japanese, Simplified Chinese and Traditional Chinese), the best-fit replacement of the soft hyphen, code point `0xAD`, is the ordinary hyphen `0x2D`.

That breaks the 2012 defence, which compared two views of the same input:

1. `php-cgi` reads the query string from the `QUERY_STRING` environment variable, URL-decodes it, and checks whether the first non-space character is `-`. A soft hyphen is not `-`, so the check passes and option parsing stays on.
2. Separately, Apache passed the same query string on the command line, and on Windows the command line `php-cgi` receives has been converted to the ANSI code page. The soft hyphen arrives as `-`, and PHP parses it as an option.

With control over `php-cgi` options, an attacker can change PHP settings for the request and run PHP code of their choosing, which is what NVD means by "pass options to PHP binary being run". This is **argument injection**: the bug class where data reaches a program's option parser. The root lesson is that the check ran on one representation of the input and the use happened on another.

## Timeline

- 2012: PHP fixes CVE-2012-1823, argument injection in PHP-CGI, with the leading-hyphen check that this bug later bypasses.
- 2024-05-07: Orange Tsai of DEVCORE reports the Best-Fit bypass through PHP's disclosure process; PHP developers confirm it the same day.
- 2024-05-16: PHP developers share a first version of the fix for feedback; a second follows on 18 May.
- 2024-06-06: PHP releases 8.3.8, 8.2.20 and 8.1.29; DEVCORE publishes its security alert, noting XAMPP on Windows is vulnerable by default.
- 2024-06-08: Imperva detects attackers exploiting the bug, later linked to the TellYouThePass ransomware campaign.
- 2024-06-12: CISA adds CVE-2024-4577 to its Known Exploited Vulnerabilities catalog (date from the NVD record).
- 2024: Orange Tsai and splitline present WorstFit at Black Hat Europe 2024, generalising Best-Fit bugs to path traversal and argument injection in many apps.

## Impact

NVD summarises the impact as letting a remote user "reveal the source code of scripts, run arbitrary PHP code on the server, etc." with no authentication. The original report lists Windows regions Japan, China, Hong Kong, Macao, Singapore and Taiwan as affected, and DEVCORE warned that other locales could not be ruled out given the many ways PHP is deployed.

The population was narrower than "all PHP": Windows, Apache, and CGI mode or an exposed `php-cgi.exe`. But it included every default XAMPP for Windows install, a popular way to stand up Apache and PHP quickly. Imperva saw web shell upload attempts and ransomware delivery within two days of the release, and the TellYouThePass operators encrypted files and left a ransom note in the web root.

## Fix

Upgrade to PHP 8.3.8, 8.2.20, 8.1.29 or later. PHP 8.0, 7 and 5 are end of life and received no fix, so those installs need to move to a supported branch.

For systems that could not be upgraded at once, DEVCORE published temporary Apache rewrite rules for the affected locales, and, for XAMPP users who did not need PHP CGI, a change to the Apache configuration that stops exposing `php-cgi.exe`. DEVCORE's longer-term advice was to move off PHP-CGI, which it called an outdated and problematic architecture, to mod_php, FastCGI or PHP-FPM, which do not pass query strings on a command line.

## Detection

Exposure checks come down to configuration: Windows hosts running Apache with an `Action` directive that maps PHP to `php-cgi.exe`, or with the PHP directory or binary reachable under `/cgi-bin/` or a `ScriptAlias`, as in default XAMPP. The system locale matters too, because the confirmed cases need code page 932, 936 or 950.

For attacks, look in web logs for requests to PHP endpoints or `php-cgi.exe` with unusual URL-encoded non-ASCII bytes in the query string. On the host, PHP spawning system tools, for example `mshta.exe` in the TellYouThePass campaign Imperva analysed, or new PHP files appearing in the web root, are strong signs of compromise.

## Lessons

- Check input in the same representation the consumer will use. Validating one encoding and using another is a classic bypass.
- Character conversion is a transformation of untrusted data. Best-Fit, normalisation and case folding can create the very characters you filtered.
- A fix that blocks one spelling of an attack invites bypasses. Prefer designs that never pass request data to an option parser.
- Default developer stacks end up in production. Insecure defaults in bundles like XAMPP become Internet-wide exposure.
- Old architectures keep old bug classes alive. Retire CGI-style command-line handoff where you can.

## Sources

- [PHP security advisory GHSA-3qgc-jrrr-25jv: a bypass of CVE-2012-1823, argument injection in PHP-CGI](https://github.com/php/php-src/security/advisories/GHSA-3qgc-jrrr-25jv)
- [php-src commit 9382673: Fix GHSA-3qgc-jrrr-25jv](https://github.com/php/php-src/commit/938267314835de3c2ed1a3da4f2959f1d2709468)
- [DEVCORE: Security alert, CVE-2024-4577 PHP CGI argument injection vulnerability](https://devco.re/blog/2024/06/06/security-alert-cve-2024-4577-php-cgi-argument-injection-vulnerability-en/)
- [NVD: CVE-2024-4577](https://nvd.nist.gov/vuln/detail/CVE-2024-4577)
- [watchTowr Labs: No way, PHP strikes again! (CVE-2024-4577)](https://labs.watchtowr.com/no-way-php-strikes-again-cve-2024-4577/)
- [Orange Tsai and splitline: WorstFit, unveiling hidden transformers in Windows ANSI](https://blog.orange.tw/posts/2025-01-worstfit-unveiling-hidden-transformers-in-windows-ansi/)
- [Imperva: CVE-2024-4577 quickly weaponized to distribute TellYouThePass ransomware](https://www.imperva.com/blog/update-cve-2024-4577-quickly-weaponized-to-distribute-tellyouthepass-ransomware/)
