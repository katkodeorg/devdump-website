# Shellshock

GNU Bash imported function definitions from environment variables and kept executing whatever followed the function body. Web servers copy HTTP headers into environment variables, so one header could run commands on a server.

## Affected

GNU Bash through 4.3 (the flaw dates to bash 1.03 in 1989). Exposed through Apache mod_cgi and mod_cgid, OpenSSH ForceCommand, DHCP client scripts and anything else that passes outside data to bash in the environment.

## Story

Bash is the Unix shell that Red Hat called "perhaps one of the most installed utilities on any Linux system", and many programs run it in the background without the user ever seeing it. Since 1989 it has had a little-known feature: a shell can export a function to child shells by putting its definition in an environment variable.

On 12 September 2014 Stephane Chazelas reported to bash maintainer Chet Ramey and several Linux distributions that bash would run code placed after such a function definition. Chazelas had not found it in the source code. They had been reflecting on an earlier environment variable bug they found in GNU libc, and reasoned that bash's function import was probably implemented in the simplest possible way, which would be a big hole. It was.

The bug became public as CVE-2014-6271 on 24 September 2014. Within hours researchers showed that the first patch was incomplete: Tavis Ormandy found what became CVE-2014-7169, and the parser kept yielding new bugs. In the end six CVEs were assigned. A design change released on 27 September, putting exported functions in their own namespace, had already made the remaining parser bugs unreachable from ordinary environment variables. NVD rates CVE-2014-6271 at 9.8 (critical).

## How it worked

Bash can **export functions**: `export -f foo` passes the function to child shells. Michal Zalewski described the implementation: any environment variable whose value starts with `() {` was handed to bash's parser just before the main program ran, so the child shell could define the function.

The flaw was that the parser did not stop at the end of the function. In the words of NVD, bash "processes trailing strings after function definitions in the values of environment variables". A value shaped like `() { :; }; <command>` defined an empty function and then ran `<command>`. The variable's name did not matter, only its contents.

That turned a local quirk into a network bug because many programs fill environment variables with data from outside:

- **CGI web servers.** Apache's mod_cgi copies request headers such as `User-Agent` and `Cookie` into variables like `HTTP_USER_AGENT`. If the CGI script is a bash script, or calls `system()` or `popen()` on a system where `/bin/sh` is bash, the header reaches bash.
- **OpenSSH ForceCommand**, used for restricted git and backup accounts, where a remote user could escape the restriction.
- **DHCP clients**, which run shell scripts with values from the DHCP server, typically as root.

Red Hat noted that scripts which keep untrusted data in unexported shell variables were not affected. NVD assigns OS command injection (CWE-78).

## Timeline

- 1989-09-01: Brian Fox releases bash 1.03, which includes function export through environment variables and the flaw with it.
- 2014-09-12: Stephane Chazelas reports the flaw to Chet Ramey and to the Debian, Red Hat, Ubuntu and Mandriva security teams.
- 2014-09-16: Ramey has fixes ready for the current bash and all past versions back to 3.0, under embargo.
- 2014-09-24: Public disclosure as CVE-2014-6271 on oss-security; bash43-025 and patches for older versions are released.
- 2014-09-24: Tavis Ormandy shows the first fix is incomplete; the remaining issue becomes CVE-2014-7169.
- 2014-09-25: Florian Weimer publishes a patch that only imports functions from specially prefixed variable names, an approach Michal Zalewski had suggested.
- 2014-09-26: bash43-026 fixes CVE-2014-7169; Red Hat says the flaw is being actively attacked in the wild.
- 2014-09-27: bash43-027 adopts the prefix approach upstream: exported functions live in BASH_FUNC_name%% variables.
- 2014-10-01: Zalewski publishes CVE-2014-6277 and CVE-2014-6278, parser bugs found with the american fuzzy lop fuzzer; bash43-027 already blocks them.
- 2014-10-05: bash43-030 closes the last of the six Shellshock CVEs.

## Impact

The exposure was broad because bash hides inside other software. Zalewski pointed out that on most Linux systems `/bin/sh` was bash, so PHP, Python, C++ or Java web apps calling `system()` or `popen()` could be vulnerable without any bash script in sight, and DHCP clients on open Wi-Fi networks were at risk from rogue DHCP servers.

Attacks started at once. Cloudflare, writing a week after disclosure, saw attempts mostly in the `User-Agent` and `Referer` headers. Around 83% were reconnaissance, telling an attacker-run server which sites were vulnerable; around 8% tried to take control of the server, for example by downloading and running a remote-access program; others tried data theft or simple denial of service.

## Fix

Upgrade bash to a build with the full upstream patch set (bash43-025 through bash43-030 for 4.3, with matching patches for older series); distributions shipped these as security updates. The important change is bash43-027: since then bash only imports a function from a variable named `BASH_FUNC_<name>%%`, so arbitrary variables such as `HTTP_COOKIE` are never parsed as code. Some vendors chose a different prefix and suffix for the same idea.

Red Hat advised installing the CVE-2014-6271 fix at once rather than waiting for the CVE-2014-7169 patch. Beyond patching, the durable fixes are design ones: do not write CGI scripts in bash, do not pass request data through a shell, and call programs with an argument list instead of through `system()`.

## Detection

Test which bash builds you run, and remember appliances, routers and container images, not just servers. Red Hat's advisory showed a harmless local test that prints a warning on a patched bash.

For attacks, defenders searched web server logs for header values beginning with `() {`, the signature every Shellshock request shares, and web application firewalls blocked that pattern. Cloudflare rolled out WAF rules for paying customers immediately and for all plans a few days later. Outbound connections from web servers to unknown hosts (reconnaissance pings or downloads) were a second signal that a probe had worked.

## Lessons

- Never give data a magic prefix that turns it into code. Bash decided whether to parse a value by looking at the value, not its name.
- Environment variables cross trust boundaries: web servers, SSH and DHCP all fill them with data from outsiders.
- Shelling out exposes you to the shell's parser. Run programs with argument lists, not through system() or a shell.
- Fix the design, not the symptom: the first patch stopped one side effect, while the parser stayed exposed until functions got their own namespace.
- Fuzz any parser that untrusted input can reach. A simple fuzzing job found two more remote code execution bugs within days.

## Sources

- [oss-security: CVE-2014-6271: remote code execution through bash (Florian Weimer)](https://www.openwall.com/lists/oss-security/2014/09/24/10)
- [NVD: CVE-2014-6271](https://nvd.nist.gov/vuln/detail/CVE-2014-6271)
- [Red Hat: Bash specially-crafted environment variables code injection attack](https://www.redhat.com/en/blog/bash-specially-crafted-environment-variables-code-injection-attack)
- [GNU bash 4.3 patch 027 (BASH_FUNC_ prefix for exported functions)](https://ftp.gnu.org/gnu/bash/bash-4.3-patches/bash43-027)
- [GNU bash 4.3 patch 025 (first fix for CVE-2014-6271)](https://ftp.gnu.org/gnu/bash/bash-4.3-patches/bash43-025)
- [Michal Zalewski: Quick notes about the bash bug, its impact, and the fixes so far](https://lcamtuf.blogspot.com/2014/09/quick-notes-about-bash-bug-its-impact.html)
- [Michal Zalewski: Bash bug, the other two RCEs (CVE-2014-6277 and 6278)](https://lcamtuf.blogspot.com/2014/10/bash-bug-how-we-finally-cracked.html)
- [David A. Wheeler: Shellshock (timeline and lessons)](https://www.dwheeler.com/essays/shellshock.html)
- [Cloudflare (John Graham-Cumming): Inside Shellshock](https://blog.cloudflare.com/inside-shellshock/)
