# AIDS Trojan (PC Cyborg)

In December 1989 thousands of floppy disks offering an AIDS risk questionnaire were posted from London. After about 90 reboots a hidden program scrambled file names and demanded a software lease fee sent to a PO box in Panama.

## Affected

MS-DOS PCs whose users ran INSTALL.EXE from the mailed AIDS Information Introductory Diskette Version 2.0; only the C: drive was affected.

## Story

Between 8 and 12 December 1989, according to Virus Bulletin's January 1990 issue, several thousand copies of an "AIDS Information Introductory Diskette" were posted from London to computer users in the UK, Europe, Africa, Scandinavia, Australia and possibly elsewhere. In the UK the disks went to the subscriber list of *PC Business World* magazine, a list Virus Bulletin says had been obtained by deception; a contemporary technical note by Alan Solomon and colleagues puts that mailing at 7,000 subscribers. The package looked professional and the disk held a genuine interactive questionnaire about the risk of HIV infection.

A printed license on the flyer warned that, if the user broke it, PC Cyborg Corporation "reserves the right to use program mechanisms to ensure termination of the use of these programs", and that these would "adversely affect other program applications". Few recipients read it that way. Virus Bulletin adds that delegates to an October 1988 AIDS congress in Stockholm had been targeted, prompting a World Health Organisation alert, and that French and Italian magazine subscribers were mailed too. Contemporary posts collected in the RISKS Digest show the alarm spreading: an urgent forward from John McAfee said Chase Manhattan Bank and ICL had reported problems, and NIH researchers were warned by flyer.

PC Business World asked Jim Bates to take the program apart. Bates wrote a removal tool (AIDSOUT) and a recovery tool for the scrambled files (CLEARAID), and published the analysis in Virus Bulletin. New Scotland Yard's Computer Crime Unit led the investigation. WatchGuard's modern summary names Joseph Popp as the author and calls the disk the first known ransomware.

## How it worked

Bates found two programs on the disk, both compiled QuickBASIC. `AIDS.EXE` was the questionnaire and contained no malicious code. `INSTALL.EXE` did the damage, in phases Bates called Installation, Counting, Sharing, Triggering and Faking. The four below are the ones that matter for the damage.

**Installation and counting.** The installer created hidden directories and control files on drive C:, rewrote the boot batch file so a hidden program ran at every start, and printed an invoice for "leasing" the software. After that the PC worked normally while a counter went up at each reboot. In Bates's tests it usually triggered after 90 reboots, and lower numbers reported by others suggested a random starting value.

**Triggering.** At the limit the program walked the disk and changed each file's **name**, not its contents. If a file's extension was in a built-in table it was swapped for a matching entry in a parallel table, and the name was substituted character by character from another pair of tables. Files and directories were then marked hidden. System files were skipped so the PC could still boot.

**Faking.** On the next boot the program imitated a DOS prompt, showed that "the lease for a key software package has expired", and pointed the user to a fake `READ.ME`.

This is extortion with **symmetric** obfuscation: the same fixed tables that scrambled the names could unscramble them, and they were inside the program every victim had. As Bates wrote, "restoration can be quite simply achieved once the extension and filename encryption tables are known." Modern ransomware differs precisely there, as the CryptoLocker case shows.

## Timeline

- 1989-12-08: Between 8 and 12 December several thousand AIDS Information disks are posted from London.
- 1989-12-12: An urgent warning from John McAfee about PC Cyborg disks circulates and is collected in RISKS Digest.
- 1989-12-14: Scotland Yard tells the press at least 10,000 copies were sent, as reported in the Los Angeles Times on 15 December.
- 1990-01: Virus Bulletin publishes Jim Bates's technical analysis and offers the full report free; the free AIDSOUT disk is available from CW Communications.

## Impact

Early reports described total data loss: one warning quoted in RISKS said systems that ran the program "had ALL hard disk data DESTROYED". Bates's analysis showed otherwise: the program changed and hid file names but did not alter file contents, so data could be recovered with the right tool.

The damage was still real. Machines became unusable until cleaned, hospitals and research institutes issued alerts, and organisations spent time on analysis and recovery. Virus Bulletin also noted that "profiteers" sold dubious "AIDS clearing" services. No reliable count of payments exists in the sources used here; WatchGuard says no one is reported to have paid except investigators testing what would happen.

## Fix

There was no vendor patch, because there was no bug: the user ran the program. Recovery meant removing the hidden program and restoring names. Jim Bates's **AIDSOUT** removed the Trojan and **CLEARAID** recovered the scrambled names, supplied free of charge from an AIDSOUT office at CW Communications in London, as Virus Bulletin reported.

Virus Bulletin describes the manual route too: switch the PC off and boot from a clean system floppy, so the fake prompt never runs. The files are all still there, hidden and renamed, and can be restored once the substitution tables are known, though it takes special utilities and time.

## Detection

Virus Bulletin's editorial drew the lesson that "virus specific software is useless for tackling unknown threats" and that only checksumming programs revealed the change to the boot batch file. In other words, **integrity monitoring** of startup files caught what signature scanners could not.

Other signs were a new hidden directory tree and control files on C:, a printed invoice during installation, and later the fake DOS prompt. Booting from a known-clean floppy was the reliable way to inspect a suspect disk without the program in control.

## Lessons

- Ransomware began as a social engineering problem: a trusted-looking package and a useful program got users to run the installer themselves.
- If the key that undoes the damage ships inside the malware, defenders can recover without paying. Later ransomware fixed that by using public-key cryptography.
- Signature scanners miss new malware; integrity checks on startup files and known-good baselines caught this one.
- Mailing lists and contact data are an attack surface: the disks reached victims through subscriber lists obtained by deception.
- Early incident reports overstate or misstate damage; wait for a careful technical analysis before deciding on recovery.

## Sources

- [Jim Bates, Trojan Horse: AIDS Information Introductory Diskette Version 2.0 (Virus Bulletin, January 1990)](https://www.virusbulletin.com/uploads/pdf/magazine/1990/199001.pdf)
- [The RISKS Digest, Volume 9 Issue 55 (December 1989 reports on the AIDS disk)](https://catless.ncl.ac.uk/risks/9/55)
- [Alan Solomon, Barry Nielson and Simon Meldrum: AIDSTECH.DOC technical notes on the AIDS disk (Simtel archive)](https://discmaster.textfiles.com/view/10852/Simtel20_Sept92.cdr/msdos/trojanpr/aidstech.arc/AIDSTECH.DOC)
- [WatchGuard: AIDS Trojan ransomware tracker entry](https://www.watchguard.com/wgrd-security-hub/ransomware-tracker/aids-trojan)
