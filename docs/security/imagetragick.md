# ImageTragick

ImageMagick built shell commands for its external helper programs from text found inside image files, without escaping it. Any site that resized uploaded images with ImageMagick could be made to run shell commands by an uploaded picture.

## Affected

ImageMagick before 6.9.3-10 and 7.x before 7.0.1-1 (NVD) with default delegates and policy, and every app that ran untrusted images through it, for example via PHP imagick, Ruby rmagick or paperclip.

## Story

ImageMagick is the open-source image toolkit behind a large share of web image processing: profile pictures, thumbnails, uploads being cropped and resized. Ars Technica noted it supports more than 200 formats and has bindings for PHP, Ruby, Node.js, Python and about a dozen other languages.

In April 2016 a researcher known as Stewie reported a file read bug in a My.Com service to the Mail.Ru Security Team through HackerOne. While researching that report, Nikolay Ermishkin of Mail.Ru found a remote code execution flaw on 28 April and reported it to the ImageMagick developers on 30 April. ImageMagick shipped 6.9.3-9 the same day, but the fix was incomplete, and the developers were told of a bypass on 1 May.

Details were already spreading, and the code-execution bug had surfaced in bug bounty submissions. A group including Ryan Huber decided to go public on 3 May with the site imagetragick.com, a logo and mitigations before a complete patch existed, writing that the vulnerabilities "are available to individuals other than the person(s) who discovered them" and that "the exploit is trivial". The Mail.Ru team's full write-up, posted by Karim Valiev, went to the oss-security list that night, after an exploit had already been posted in a Hacker News thread. Four other CVEs (SSRF, file deletion, file moving and local file read) came out in the same advisory.

## How it worked

ImageMagick hands some formats and protocols to external programs it calls **delegates**. Each delegate is a command template in `delegates.xml`, and ImageMagick fills in placeholders and runs the result with `system()`, which means through a shell. The default `https` delegate called `wget` or `curl` with the URL substituted for the `%M` placeholder inside double quotes.

The disclosure explains the root cause as "insufficient %M param filtering": the value was copied into the command as it was. A URL containing a double quote could close the quoted argument, and the shell would then read the rest of the URL as more commands. This is **command injection**: data crossing into a shell command line without escaping.

Three features made it reachable from an ordinary upload:

- Vector formats such as MVG (ImageMagick's own drawing language) and SVG can reference external files by URL, so the dangerous URL could live inside an image file.
- ImageMagick detects the format from the file's content, not its extension, so a file named `avatar.jpg` that was really MVG was processed as MVG.
- The `identify` tool was affected too, so checking an upload with ImageMagick itself did not protect anything.

NVD lists the EPHEMERAL, HTTPS, MVG, MSL, TEXT, SHOW, WIN and PLT coders as the affected paths.

## Timeline

- 2016-04-21: Stewie's file read report for a My.Com service reaches the Mail.Ru Security Team through HackerOne; My.Com patches it the same day.
- 2016-04-28: Nikolay Ermishkin of Mail.Ru finds the code execution bug while researching that report.
- 2016-04-30: The bug is reported to ImageMagick, which ships 6.9.3-9 with a sanitized %F placeholder for the http and https delegates. The fix is incomplete.
- 2016-05-01: ImageMagick is told the fix can be bypassed.
- 2016-05-02: Limited disclosure to the distros mailing list; ImageMagick commits a second, stricter sanitizer.
- 2016-05-03: Public disclosure at imagetragick.com with policy.xml mitigations; the full advisory follows on oss-security after an exploit appears in a Hacker News thread.
- 2016-05-09: Cloudflare reports payloads seen in the wild against its WAF rule, from reconnaissance probes to attempts to open remote shells.
- 2024-09-09: CISA adds CVE-2016-3714 to its Known Exploited Vulnerabilities catalog (date from the NVD record).

## Impact

Any service that ran ImageMagick on user-supplied images with the default `delegates.xml` and `policy.xml` was exposed to remote command execution as the user running the image processing, which on many sites was the web server. Ars Technica pointed out that many social media and blogging sites and a large number of content management systems relied on ImageMagick, directly or through a library, to resize uploads. Sucuri said it found many popular web applications and SaaS products vulnerable.

Attacks started within days. Cloudflare's WAF telemetry showed payloads that tested whether a site was vulnerable, downloaded files, and tried to open remote shells; at the time Cloudflare said it did not know of a website successfully compromised through the bug, but attempts were clearly widespread. The same advisory also disclosed SSRF (CVE-2016-3718), file deletion (CVE-2016-3715), file moving (CVE-2016-3716) and local file read (CVE-2016-3717) through the same external-file features.

## Fix

Upgrade to ImageMagick 6.9.3-10 or 7.0.1-1 or later. Before those releases existed, the disclosure recommended two mitigations, ideally both:

- Add a `policy.xml` that disables the risky coders (`EPHEMERAL`, `URL`, `HTTPS`, `MVG`, `MSL`, `TEXT`, `SHOW`, `WIN`, `PLT`).
- Check that every upload starts with the magic bytes of the formats you accept before handing it to ImageMagick.

The security researcher lcamtuf argued that this only closed one vector in a library not designed for hostile input: for simple thumbnailing, use libpng, libjpeg-turbo and giflib directly; otherwise sandbox ImageMagick with seccomp-bpf or similar, and name the input format explicitly (for example a `jpg:` prefix) so content sniffing cannot pick an exotic decoder.

## Detection

Exposure was a dependency question: which services pass user uploads to ImageMagick, directly or through bindings such as imagick, rmagick, paperclip or a Node wrapper, and which version and `policy.xml` they run. Content-based checks with ImageMagick's own `identify` were not safe, because identify was vulnerable too.

For attacks, Cloudflare deployed a WAF rule for all customers with its WAF enabled and used it to watch real exploitation attempts. On hosts, the signal is the image worker spawning a shell, `wget` or `curl`, or making unexpected outbound connections, and uploaded "images" whose content is MVG, SVG or MSL text rather than binary image data.

## Lessons

- Never build a shell command by pasting in data. Pass arguments as a list to an exec call, or escape with an allowlist, never a blocklist.
- A file's extension says nothing about how a parser will treat it. Check magic bytes and tell the parser which format to use.
- Image, document and media libraries are full of rarely used decoders. Disable every format you do not need.
- Process untrusted files in a sandbox with no network and no shell, so the next parser bug is contained.
- A rushed first fix is often bypassed. Test a sanitizer against the characters that matter (quotes, backticks) before shipping it.

## Sources

- [ImageTragick disclosure site (imagetragick.com)](https://imagetragick.com/)
- [oss-security: Re: ImageMagick Is On Fire, CVE-2016-3714 (full advisory)](https://www.openwall.com/lists/oss-security/2016/05/03/18)
- [NVD: CVE-2016-3714](https://nvd.nist.gov/vuln/detail/CVE-2016-3714)
- [ImageMagick6 commit 2c04b05: Sanitize input filename for http / https delegates](https://github.com/ImageMagick/ImageMagick6/commit/2c04b05f205b5198f4c01b0c86097cba2b218fcf)
- [ImageMagick6 commit 091b7b4: Second effort to sanitize input string](https://github.com/ImageMagick/ImageMagick6/commit/091b7b46e132cd7b4142e7b81ac7764502c7e08b)
- [lcamtuf: Clearing up some misconceptions around the ImageTragick bug](https://lcamtuf.blogspot.com/2016/05/clearing-up-some-misconceptions-around.html)
- [Cloudflare: Inside ImageTragick, the real payloads being used to hack websites](https://blog.cloudflare.com/inside-imagetragick-the-real-payloads-being-used-to-hack-websites-2/)
- [Ars Technica: Huge number of sites imperiled by critical image-processing vulnerability](https://arstechnica.com/security/2016/05/easily-exploited-bug-exposes-huge-number-of-sites-to-code-execution-attacks/)
