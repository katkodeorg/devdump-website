# BlueBorne

Eight bugs in the Bluetooth stacks of Linux, Android, Windows and iOS let a nearby attacker crash, spy on or take over a device over the air, with no pairing and no click. The Linux one was a kernel stack overflow.

## Affected

Linux kernels from 2.6.32 to 4.13.1 (BlueZ), Android 4.4.4 to 8.0, Windows (CVE-2017-8628) and iOS before version 10 (LEAP); any device with Bluetooth on, including IoT devices.

## Story

In September 2017 the security firm Armis disclosed BlueBorne, a set of eight vulnerabilities found by Ben Seri and Gregory Vishnepolsky in the Bluetooth stacks of every major operating system. The name reflects that the attack travels through the air: a target only needs Bluetooth switched on. It does not need to be discoverable or paired, and the user does not have to accept anything.

Armis' white paper argues that Bluetooth had escaped the scrutiny given to Wi-Fi and TCP/IP because it is so complex: the Bluetooth specification runs to 2,822 pages against about 450 for 802.11, with several layers of fragmentation and many rarely used features. Two common beliefs were also wrong. Devices that are not discoverable still listen for connections, and their addresses can be learned by sniffing their traffic.

The set included remote code execution in the Linux kernel (CVE-2017-1000251) and in Android's Bluetooth service (CVE-2017-0781, CVE-2017-0782), information leaks in BlueZ and Android (CVE-2017-1000250, CVE-2017-0785), a pairing flaw that let an attacker act as a network bridge on Android and Windows (CVE-2017-0783, CVE-2017-8628, which Armis named the "Bluetooth Pineapple") and a bug in Apple's Low Energy Audio Protocol (CVE-2017-14315). Disclosure was coordinated with the vendors: CERT/CC published its note VU#240311 on 12 September 2017, the public disclosure date Red Hat's advisory also gives, and Google's September 2017 Android bulletin carried the Android fixes. Armis traces the Linux flaw to code added in kernel v3.3-rc1, and later found kernels back to v2.6.32 exploitable. Later that year Armis showed the Linux bug taking over an Amazon Echo and a Samsung Gear S3 watch.

## How it worked

Before two Bluetooth devices exchange data on a channel, the **L2CAP** layer (Logical Link Control and Adaptation Protocol, which multiplexes and segments traffic) negotiates options such as the maximum packet size. Each side sends a configuration request, the other replies with a configuration response, and this happens before any authentication.

In Linux, L2CAP lives in the kernel (`net/bluetooth/l2cap_core.c`). When a response arrived with the result *pending*, part of the lockstep process for the Extended Flow Specification feature, `l2cap_config_rsp` passed the peer's options to `l2cap_parse_conf_rsp` together with a 64-byte buffer on the kernel stack. That function walked through every option in the response and wrote a reply option into the buffer for each one. As Armis explains, the size of the output buffer was never passed in, and the peer could repeat options as often as it liked, so it controlled how many bytes were written.

The result is a stack-based buffer overflow (CWE-787, out-of-bounds write) in kernel context, reachable over the air by anyone within radio range who knows the device address. Red Hat notes that kernels built with stack protection turn it into a crash, while builds without it were open to remote code execution in the kernel; Armis says most Linux devices of the time, especially IoT, lacked stack canaries and KASLR.

The Android bugs were in the user-space Bluetooth service: heap overflows in the BNEP (network encapsulation) code, plus an information leak in SDP (service discovery) that revealed memory addresses. Armis notes that the service restarts automatically after a crash, which gives an attacker repeated tries.

## Timeline

- 2017-09-09: Ben Seri of Armis authors the Linux fix, Bluetooth: Properly check L2CAP config option output buffer length.
- 2017-09-12: Coordinated public disclosure: Armis publishes BlueBorne, CERT/CC publishes VU#240311 and Red Hat its advisory; Google's September 2017 Android bulletin carries the Android fixes.
- 2017: Armis' Black Hat Europe paper shows the Linux bug used against an Amazon Echo and a Samsung Gear S3 smartwatch.

## Impact

Armis cites estimates of more than 8.2 billion Bluetooth devices in use, and BlueBorne touched the stacks of nearly all of them: Android (versions 4.4.4 to 8.0 in Google's bulletin), Linux and the systems built on it such as Samsung's Tizen, Windows, and iOS before version 10. Because the target needs no pairing and no user action, Armis describes the Linux bug as wormable: a compromised device could attack the next one in range.

Phones and laptops got patches through normal channels, but CERT/CC warned that Android phones in the US were likely to see delayed updates or none, and many embedded and IoT devices with Linux Bluetooth stacks rarely receive firmware updates. Red Hat rated the Linux flaw Important, noting that its PPC64 builds lacked stack protection and so were exposed to code execution rather than just a crash.

## Fix

Apply the vendor updates: the Linux kernel fix (commit e860d2c, in distribution kernels such as Red Hat's RHSA errata, with a kpatch for RHEL 7.2 and later) and the BlueZ user-space fix for the SDP leak; Android's September 2017 security patch level; Microsoft's update for CVE-2017-8628; iOS 10 or later. Device makers had to ship firmware for embedded products.

Where no patch exists, CERT/CC's workaround is to turn Bluetooth off if it is not needed. On Linux servers that have no use for Bluetooth, Red Hat describes preventing the Bluetooth kernel modules from loading and disabling the `bluetoothd` service, which removes the attack surface entirely.

## Detection

Over-the-air attacks leave little trace on the target, and network monitoring tools do not see Bluetooth radio traffic. Detection is mostly about exposure: inventory which devices run vulnerable kernels or Android patch levels, and which have Bluetooth enabled at all. Red Hat published a script to check whether a system was affected.

On Linux hosts, kernel crash logs (oops) mentioning the L2CAP code, or unexpected `bluetooth` module activity on servers that should not use it, are worth investigating.

## Lessons

- A function that writes into a buffer must be told the buffer's size; the length of the input is not a bound on the output.
- Pre-authentication parsing code in the kernel is remote attack surface, whatever the radio or protocol.
- Rarely used protocol features, like L2CAP's Extended Flow Specification, still ship and still need review and fuzzing.
- Stack canaries and KASLR turn some kernel overflows into crashes; ship them on embedded devices too.
- Turn off radios and unload protocol stacks you do not use; a disabled stack cannot be attacked over the air.

## Sources

- [Armis: BlueBorne technical white paper (Seri and Vishnepolsky)](https://media.armis.com/pdfs/wp-blueborne-bluetooth-vulnerabilities-en.pdf)
- [Armis (Black Hat Europe 2017): BlueBorne, a new class of airborne attacks on Linux and IoT](https://www.blackhat.com/docs/eu-17/materials/eu-17-Seri-BlueBorne-A-New-Class-Of-Airborne-Attacks-Compromising-Any-Bluetooth-Enabled-Linux-IoT-Device-wp.pdf)
- [Linux commit e860d2c: Bluetooth: Properly check L2CAP config option output buffer length](https://github.com/torvalds/linux/commit/e860d2c904d1a9f38a24eb44c9f34b8f915a6ea3)
- [NVD: CVE-2017-1000251](https://nvd.nist.gov/vuln/detail/CVE-2017-1000251)
- [CERT/CC VU#240311: BlueBorne Bluetooth vulnerabilities](https://www.kb.cert.org/vuls/id/240311)
- [Red Hat: BlueBorne, Linux kernel remote denial of service in Bluetooth subsystem](https://access.redhat.com/security/vulnerabilities/blueborne)
- [Android Security Bulletin, September 2017](https://source.android.com/docs/security/bulletin/2017-09-01)
