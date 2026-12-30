# checkm8 Boot ROM exploit

A use-after-free in the USB firmware-update code of Apple's SecureROM, the read-only first code an iPhone runs, gave anyone with the device and a cable code execution before iOS loads. Because it is burned into the chip, no update can fix it.

## Affected

Apple devices with A5 to A11 chips (iPhone 4S to iPhone X), plus some iPad, Apple Watch, iPod touch and Apple TV models, per CERT/CC; exploitation needs physical access, a USB cable and DFU mode.

## Story

Every iPhone starts by running SecureROM, a small program Apple writes into read-only memory inside the processor at the factory. It is the hardware root of trust: it checks the signature of the next boot stage before handing over control, and it runs Device Firmware Update (DFU) mode, which receives a signed image over USB when a device must be restored. A bug in SecureROM cannot be patched, because the code cannot be changed after manufacture.

On 27 September 2019 the researcher known as axi0mX published checkm8, an exploit for such a bug, in their open-source ipwndfu tool, calling it a "permanent unpatchable bootrom exploit for hundreds of millions of iOS devices". In an interview Ars Technica published the next day, axi0mX said the last public bootrom exploit had been for the iPhone 4 in 2010. Their earlier alloc8 exploit (2017) worked only on the iPhone 3GS. checkm8 covered A5 to A11 chips, 11 generations of iPhone from the 4S to the X.

According to DSEC's technical analysis, axi0mX found the use-after-free in the USB code while comparing iBoot for an iOS 12 beta with earlier versions, in the summer of 2018; iBoot and SecureROM share most of their code. Jailbreakers built the checkra1n jailbreak on it, and axi0mX pointed out that people investigating a suspected hack could now take a full forensic copy of a phone on the latest iOS. CERT/CC published a vulnerability note in December 2019, and a CVE was published only in 2025.

## How it worked

DFU mode receives an image over USB **control transfers**. Each one has a setup stage (a small packet describing the request and how many bytes will follow), an optional data stage, and a status stage. DSEC's analysis, based on the public description by the researcher littlelailo, describes how SecureROM handles them:

1. When DFU starts it allocates an input/output buffer on the heap and registers a handler.
2. For an upload, the handler checks that the requested length fits the buffer and returns the buffer's address and the length. The USB code keeps both in global variables while data arrives.
3. Each data packet is written through that stored pointer. When all of it has arrived, the image is copied out and the globals are reset.
4. When DFU exits, the buffer is freed. If the image cannot be booted, SecureROM enters DFU again and allocates a new buffer.

The flaw is in the reset. If a transfer is ended without its data stage completing, the global state is not cleared. After DFU exits and restarts, the USB code still holds the address of the **freed** buffer from the previous round and will write incoming data there. That is a use-after-free (CWE-416 in kind, although the CVE record lists CWE-94): data under the host's control lands in heap memory that now belongs to something else.

Public analyses describe a second, minor memory leak that makes the heap layout predictable enough to turn this write into code execution inside SecureROM, before any signature has been checked. From there an attacker controls the boot chain for that session.

## Timeline

- 2010: The last earlier public bootrom exploit targets the iPhone 4, according to axi0mX in the Ars Technica interview.
- 2017: axi0mX releases alloc8, a bootrom exploit that works only on the iPhone 3GS (Ars Technica).
- 2018: axi0mX finds the USB use-after-free while comparing iOS 12 beta iBoot with earlier code, in the summer per DSEC's account of their thread.
- 2019-09-27: checkm8 is published in ipwndfu; CERT/CC lists this as the public date.
- 2019-10-14: CERT/CC records notifying Apple.
- 2019-10-24: DSEC publishes a technical analysis of the DFU use-after-free.
- 2019-12-19: CERT/CC publishes VU#941987: no practical solution, replacing the device is the only guaranteed fix.
- 2025-02-21: CVE-2019-8900 is published in NVD, years after the exploit's release.

## Impact

Hundreds of millions of devices were affected for the rest of their lives: iPhone 4S to iPhone X and certain iPad, Apple Watch, iPod touch and Apple TV models, per CERT/CC. The checkra1n jailbreak built on it supports iPhone 5s to iPhone X on iOS 12 and later, and lists the T2 security chip in Macs (bridgeOS) among its targets.

The limits matter as much as the reach. CERT/CC and axi0mX agree that exploitation needs physical access, a cable and DFU mode; it cannot be used remotely; it does not persist across a reboot; and it does not give access to data protected by the Secure Enclave without the passcode. axi0mX said that on its own it gave forensic firms little, though it might replace one link in an exploit chain they already had, while jailbreakers and incident responders gained a way to inspect a device on the latest iOS instead of staying on an old, vulnerable version.

## Fix

There is no patch. CERT/CC states it is unaware of a practical solution and that replacing the device with one whose chip is not vulnerable is the only guaranteed fix. axi0mX said changes in newer chipsets made checkm8 stop working there.

What limits the damage is the rest of the design:

- **Secure Enclave**: on devices that have one, keys protecting user data stay out of reach without the passcode, so a stolen locked phone is not opened by checkm8 alone.
- **Verified boot on every start**: the exploit lives only in memory, so a normal reboot runs the signed boot chain again.
- **Physical control**: keep devices in your possession, and reboot one that was out of your control before entering the passcode, since CERT/CC notes a reboot overrides changes made during an exploited session.

## Detection

Because the exploit runs before iOS and leaves nothing behind after a reboot, there is no log entry on the device to look for. axi0mX noted that tampering requires someone to hold the phone, connect a cable and put it into DFU mode, which most attackers avoid.

Practical defence is policy: know which devices in a fleet use A5 to A11 chips, plan their replacement for high-risk users, and treat unexplained time in DFU mode or a device returned after being out of its owner's control as suspicious. Rebooting a device returns it to the verified boot chain.

## Lessons

- Code in ROM is forever. Keep the boot ROM as small as possible and push complex parsing such as USB into later stages that can be updated.
- Reset every piece of state on every exit path. A pointer left behind after a buffer is freed is all a use-after-free needs.
- Shared code spreads bugs: a flaw in iBoot that was patched could still live in SecureROM built from the same source.
- Layer your trust. The Secure Enclave kept user data safe even when the first stage of the boot chain fell.
- A boot-level exploit that needs physical access is still serious for anyone whose device can be taken, even briefly, as axi0mX's hotel-room example shows.

## Sources

- [CERT/CC VU#941987: Apple devices vulnerable to arbitrary code execution in SecureROM](https://www.kb.cert.org/vuls/id/941987)
- [NVD: CVE-2019-8900](https://nvd.nist.gov/vuln/detail/CVE-2019-8900)
- [axi0mX: ipwndfu (checkm8 release and supported SoCs)](https://github.com/axi0mX/ipwndfu)
- [Ars Technica: Developer of Checkm8 explains why iDevice jailbreak exploit is a game changer](https://arstechnica.com/information-technology/2019/09/developer-of-checkm8-explains-why-idevice-jailbreak-exploit-is-a-game-changer/)
- [DSEC: Technical analysis of the checkm8 exploit](https://habr.com/en/companies/dsec/articles/472762/)
- [checkra1n: jailbreak based on checkm8](https://checkra.in/)
