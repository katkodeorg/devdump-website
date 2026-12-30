# Cold boot attacks: disk encryption keys that outlive the power (2008)

Princeton and EFF researchers showed that DRAM keeps its contents for seconds to minutes after power is cut, longer when cooled, so someone holding a running or sleeping laptop could copy its memory and recover disk encryption keys.

## Affected

Software disk encryption that keeps keys in RAM while a disk is mounted: the paper defeated BitLocker, FileVault, TrueCrypt, dm-crypt and Loop-AES. The risk applies to running, screen-locked or sleeping machines.

## Story

Disk encryption was meant to answer a simple worry: if someone steals my laptop, can they read my files? Products such as BitLocker on Windows Vista, FileVault on Mac OS X and dm-crypt on Linux encrypt the whole disk, and the common assumption was that the keys were safe because memory is wiped when the power goes off.

On 21 February 2008 a team of nine researchers, most from Princeton University, with others from the Electronic Frontier Foundation and Wind River Systems and an independent researcher, with J. Alex Halderman as first author and Edward Felten among the authors, released a paper showing that assumption was wrong. Felten wrote on the Freedom to Tinker blog: "Virtually everybody, including experts, will tell you that DRAM contents are lost when you turn off the power. But this isn't so." The paper, "Lest We Remember: Cold Boot Attacks on Encryption Keys", appeared at the 17th USENIX Security Symposium in July 2008.

The team defeated BitLocker, FileVault, TrueCrypt, dm-crypt and Loop-AES, and built a fully automated demonstration against BitLocker. They also recovered a Mac OS X login password and RSA private keys from Apache web servers. In September 2018, researchers at F-Secure showed a new variant that got around the memory-wiping defences that manufacturers had added since, against machines left in sleep mode.

## How it worked

**DRAM** (dynamic RAM), the main memory in a computer, stores each bit as a tiny electric charge that leaks away, so the memory controller constantly refreshes it. Everyone knew the charge leaks; the paper measured how slowly. Most modules kept much of their state "for periods lasting thousands of refresh intervals" without power: typically a low rate of bit errors for several seconds, then rapid decay. Cold slows it dramatically. Spraying the chips with an inverted can of compressed-air duster brought them to about minus 50 degrees Celsius, where typically fewer than 1 percent of bits decayed after 10 minutes without power; in liquid nitrogen the team measured 0.17 percent after 60 minutes.

Software disk encryption needs its key in RAM the whole time the disk is mounted; the paper notes BitLocker keeps its keys there "in scheduled form". So anyone who gets physical access while the machine is running, screen-locked or asleep, can cut power briefly and read memory before it fades: by booting a small imaging program, or, against firmware that wipes memory at boot, by moving the cooled memory modules to another computer. The paper describes these variants; this case file does not go further.

The image has some flipped bits, so the team also wrote algorithms to find and repair keys. Many programs keep a **key schedule**, values precomputed from the key for speed, next to the key itself. That redundancy works like an error-correcting code: with 10 percent of bits decayed, the authors could reconstruct nearly any 128-bit AES key "within a few seconds". A TPM did not help once the key was in memory; with BitLocker's TPM-only mode, they note, a machine stolen while fully powered off was still exposed, because it unlocks the disk at boot without asking anyone.

## Timeline

- 2008-02-21: The Princeton, EFF and Wind River team releases its cold boot research, defeating BitLocker, FileVault and dm-crypt.
- 2008-07: "Lest We Remember: Cold Boot Attacks on Encryption Keys" is presented at the 17th USENIX Security Symposium in San Jose.
- 2018-09-13: F-Secure researchers show a cold boot variant that bypasses firmware memory-overwrite protections on sleeping Windows PCs and Macs.

## Impact

The paper changed what "encrypted laptop" means. The authors pointed out that data breach laws, such as California's 2002 law, offered a safe harbour for encrypted data, and many observers recommended disk encryption to qualify. Their conclusion: "disk encryption on laptops, while beneficial, does not guarantee protection" when a laptop is taken while on, asleep or screen-locked.

No CVE was assigned, because nothing was broken in a single product: the problem was an assumption shared by all of them. The attack needs physical access and works best on a machine that is running or asleep, so it matters most for targeted theft. F-Secure's Olle Segerdahl said in 2018 that it is "the kind of thing that attackers looking for bigger phish, like a bank or large enterprise, will know how to use". The paper also noted forensic investigators could use the same effect to image memory.

## Fix

There is no single patch. The paper's countermeasures, and Microsoft's current BitLocker guidance, all aim to keep keys out of memory whenever an attacker might have the machine.

- **Pre-boot authentication**: with TPM+PIN, BitLocker loads keys into memory only after the PIN, which Microsoft says helps mitigate memory remanence attacks. The paper warned that TPM-only mode unlocks automatically at power-on.
- **Hibernate or shut down, not sleep**: Microsoft recommends disabling standby and hibernating or shutting down before a device leaves its user's control. The paper found sleeping and screen-locking do not protect memory.
- **Wipe memory on reset**: BitLocker uses the TCG Reset Attack Mitigation, the Memory Overwrite Request (MOR) bit. F-Secure's 2018 attack defeated this kind of protection by tampering with firmware settings; Microsoft also recommends a BIOS password and Secure Boot.
- **Hardware**: the paper suggested memory soldered to the board and memory encryption; Tom's Guide reported Macs with Apple's T2 chip were not vulnerable to the 2018 variant.

## Detection

Cold boot attacks leave little to detect: the attacker cuts power and reads memory, and nothing runs on the victim's operating system. Defence is therefore about policy and posture, not alerts.

Audit what you can measure: which encrypted devices use TPM-only protectors instead of TPM+PIN, which allow standby, and which lack firmware passwords and Secure Boot. Physical signs, such as an opened case, a removed battery or reset firmware settings, are the only evidence on the device itself, and Microsoft's guidance notes that soldered memory and the lack of exposed screws or DMA ports raise the cost of an attack. Treat a laptop that was lost while asleep or unlocked as potentially exposed and act on that assumption.

## Lessons

- Physical assumptions are security assumptions. RAM is not erased the instant power goes off.
- Encryption is only as strong as where the key lives. A key in DRAM is readable by anyone who can read DRAM.
- Sleep and screen lock keep keys in memory. Use hibernate or shutdown plus a pre-boot PIN when a device may be lost.
- Precomputed key material adds redundancy that helps attackers repair damaged keys. Wipe what you do not need.
- Firmware protections are part of disk encryption: memory overwrite on reset only helps if firmware settings cannot be changed.

## Sources

- [Halderman et al.: Lest We Remember, Cold Boot Attacks on Encryption Keys (USENIX Security 2008)](https://www.usenix.org/legacy/event/sec08/tech/full_papers/halderman/halderman.pdf)
- [USENIX Security 2008: Lest We Remember (paper page)](https://www.usenix.org/conference/17th-usenix-security-symposium/lest-we-remember-cold-boot-attacks-encryption-keys)
- [Freedom to Tinker (Ed Felten): New research result, cold boot attacks on disk encryption](https://freedom-to-tinker.com/2008/02/21/new-research-result-cold-boot-attacks-disk-encryption/)
- [Microsoft Learn: BitLocker countermeasures](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/countermeasures)
- [Tom's Guide: New cold boot attack unlocks Mac, PC disk encryption (2018)](https://www.tomsguide.com/us/cold-boot-uefi-attack,news-28073.html)
