# The Morris Worm (1988)

On 2 November 1988 a self-copying program spread across the young Internet through a sendmail debug feature, a stack overflow in fingerd, trusted-host logins and guessed passwords. Its response led to the creation of the CERT/CC.

## Affected

VAX computers and Sun-3 workstations running 4.2 and 4.3 Berkeley UNIX code (BSD and derivatives). The worm carried its fingerd attack only for VAX, although Seeley notes the Sun-3 finger server was just as vulnerable.

## Story

On the evening of Wednesday 2 November 1988 a program began breaking into computers on the Internet, which then linked about 60,000 hosts. Each copy tried to break into more machines, and within hours systems at universities and laboratories slowed to a crawl. MIT's Eichin and Rochlis record that the Cornell mailer logs show it was tested or launched at 5:01:59pm EST that day, and the earliest report they saw came from Stanford at 9:00pm. Lawrence Livermore National Laboratory (LLNL) cites an estimate that about 6,000 of the roughly 60,000 connected computers were hit.

Teams at Berkeley and MIT captured specimens, decompiled them back to C and exchanged notes by email and phone. At 5:58am on Thursday Keith Bostic of Berkeley posted the first fix: rebuild sendmail without the debug command, and rename the C compiler and linker that the worm needed. According to RFC 1135, the worm was gone from most computers within 48 to 72 hours.

The program did not destroy files, but it consumed so much CPU and network capacity that some sites cut themselves off from the Internet for days. A Cornell University commission named a first-year computer science graduate student, Robert Morris, as its author, and LLNL notes that Morris became the first person convicted under the 1986 Computer Fraud and Abuse Act.

The longer-lasting result was institutional. The Software Engineering Institute (SEI) records that in the aftermath DARPA asked it to set up a computer emergency response team, now the CERT Coordination Center (CERT/CC).

## How it worked

A **worm** is a program that runs on its own and copies a complete working version of itself to other machines, with no human in the loop. This one combined four known weaknesses, all described in RFC 1135 and the contemporary analyses.

1. **sendmail debug mode.** sendmail handled Internet mail. Its non-standard `debug` command, left enabled by default in 4.3BSD and Sun releases, let a remote sender name a program as the recipient of a message, so the body ran as a script. The worm used it to send a small C program, the "grappling hook", which fetched and built the rest of the worm.
2. **fingerd stack overflow.** The finger daemon read the client's request with `gets()`, which has no length limit, into a 512-byte buffer on the stack. Seeley's analysis describes a 536-byte request whose extra bytes overwrote the saved stack frame, so that when the function returned the CPU ran code from the request instead.
3. **Trusted hosts.** `rsh` accepted logins without a password from hosts listed in `/etc/hosts.equiv` or a user's `.rhosts`, trusting the remote machine's network address.
4. **Password guessing.** The world-readable `/etc/passwd` held every user's encrypted password, so the worm could test guesses locally without leaving log entries: no password, the user name, the name doubled or reversed, a built-in 432-word list and the system dictionary. Cracked passwords were then reused with `rexec`.

It found targets in the same trust files, in routing tables and at guessed addresses. It was meant to run only one copy per machine, but Seeley found that one in seven new copies skipped the check entirely, and Eichin and Rochlis document timing flaws in the rest. Machines ended up running many copies at once, which is why the Internet noticed.

## Timeline

- 1988-10-19: Per the NCSC's analysis of Cornell mailer logs, testing of the sendmail attack begins and continues through 28 October.
- 1988-11-02: The worm is tested or launched at 5:01:59pm EST; Stanford reports infection at 9:00pm and an MIT Project Athena workstation is infected at 9:30pm.
- 1988-11-03: At 5:58am EST Keith Bostic of Berkeley posts the first fix: sendmail without debug, and renaming cc and ld.
- 1988-11: Most infected computers are cleaned within 48 to 72 hours, mainly by university computer science staff (RFC 1135).
- 1988: DARPA asks the Software Engineering Institute to set up a computer emergency response team, the CERT/CC.
- 1989-02-06: A Cornell University commission reports to the Provost and names the graduate student it found responsible.
- 1989-12: RFC 1135, "The Helminthiasis of the Internet", reviews the worm, the response and the ethics statements it prompted.
- 1990-06: The 4.3BSD-Reno fingerd source reads requests with fgets and a size limit instead of gets. The date comes from its SCCS version stamp (5.6, 6/1/90), which dates this file revision, not the first fingerd fix.

## Impact

Eichin and Rochlis put the Internet of the time at about 60,000 hosts; LLNL cites an estimate that about 6,000 were hit within hours. Stanford alone reported the worm on most of its campus UNIX machines, about 2,500 boxes.

The damage was lost computing and lost connectivity rather than lost data. Machines running many copies became unusable, the MIT Media Lab cut itself off from the network, and LLNL notes that some organisations wiped their systems or stayed disconnected for as long as a week. LLNL describes damage estimated in the millions of dollars.

The incident also changed policy. RFC 1135 records new ethics statements from the Internet Activities Board, the NSF and others, and the SEI records the founding of the CERT/CC as a neutral coordination centre for incident response.

## Fix

There was no single patch, because there was no single bug. Sites closed each door separately:

- **sendmail**: rebuild without the `debug` command, or patch it to an unusable string (Bostic's first fix).
- **fingerd**: replace `gets()` with a bounded read; later Berkeley code uses `fgets` with `sizeof(line)`. Shutting finger down also worked.
- **Passwords**: require new passwords for accounts the worm could guess. RFC 1135 lists requiring new passwords for all users among the defences, and notes that a tool repeating the worm's password attack was posted so administrators could check the passwords on their systems.
- **Trust**: prune `hosts.equiv` and `.rhosts`.

Stopgaps that blocked the worm's own bootstrap also helped, such as renaming the C compiler and linker, or creating a directory named `/usr/tmp/sh`, which Eichin and Rochlis found simple and effective at stopping it spreading. Full network isolation worked but cut off mail and news, and with them the fixes.

## Detection

The worm was found because it was noisy. Load averages jumped, an early sign at MIT was a "text table full" system log message, and files with odd names appeared in `/usr/tmp`. Its habit of opening and immediately closing telnet connections to probe hosts left error entries in many system logs, which later let analysts date the first attacks.

The defenders' real tool was analysis: capture a specimen, decompile it, and publish what it does. Within a day the community knew the worm renamed itself to look like a shell and what temporary file names to look for.

The broader lesson for detection was that the password-guessing phase left no trace at all, because the guesses were checked against a local copy of the password file. Eichin and Rochlis pointed out that a world-readable password file breaks the principle of least privilege.

## Lessons

- Debug and test features left on in production are attack surface. sendmail's debug command was reported years earlier and still shipped enabled.
- Never read untrusted input with an unbounded function such as gets(). Every copy into a fixed buffer needs the buffer's size.
- Trusting a host by its network address is not authentication. rsh trust let one cracked machine open many others.
- Secrets that any program can read can be attacked offline with no logs. Keep password hashes readable only by what needs them.
- A worm with several independent ways in needs several fixes. Patch each door, then reduce what can be reached at all.
- Coordinated incident response is infrastructure. The CERT/CC exists because the 1988 response ran on personal email and phone calls.

## Sources

- [RFC 1135: The Helminthiasis of the Internet (J. Reynolds, 1989)](https://www.rfc-editor.org/rfc/rfc1135)
- [Eichin and Rochlis (MIT): With Microscope and Tweezers](https://web.mit.edu/eichin/www/virus/main.html)
- [Donn Seeley: A Tour of the Worm](https://www.cs.unc.edu/~jeffay/courses/nidsS05/attacks/seely-RTMworm-89.html)
- [LLNL: The 1988 Morris worm, the internet's first cyberattack](https://st.llnl.gov/news/look-back/1988-morris-worm-internets-first-cyberattack)
- [SEI: Fostering growth in professional cyber incident management (CERT/CC history)](https://www.sei.cmu.edu/history-of-innovation/fostering-growth-in-professional-cyber-incident-management/)
- [4.3BSD fingerd.c (Unix history repository)](https://raw.githubusercontent.com/dspinellis/unix-history-repo/BSD-4_3/usr/src/etc/fingerd.c)
- [4.3BSD-Reno fingerd.c (Unix history repository)](https://raw.githubusercontent.com/dspinellis/unix-history-repo/BSD-4_3_Reno/usr/src/libexec/fingerd/fingerd.c)
