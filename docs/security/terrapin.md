# Terrapin: SSH prefix truncation

A man in the middle could silently delete the first encrypted messages of an SSH connection by padding the unencrypted handshake, because SSH's hidden packet counters were never reset when encryption began. It mainly downgraded extension negotiation.

## Affected

SSH connections using chacha20-poly1305@openssh.com or CBC ciphers with -etm@openssh.com MACs, in OpenSSH before 9.6 and dozens of other clients, servers and libraries (PuTTY, libssh, Go x/crypto, Paramiko and more).

## Story

SSH is the protocol administrators use to log in to servers and copy files, and it is supposed to resist an attacker who sits on the network path and can change packets. In 2023 Fabian Baeumer, Marcus Brinkmann and Joerg Schwenk of Ruhr University Bochum showed that it did not fully: an active attacker could remove messages from the start of the encrypted channel without either side noticing. They named it Terrapin, because SSH and terrapins have shells in common.

They contacted OpenSSH and the author of AsyncSSH in October 2023, then 17 more SSH vendors and the German CERT-Bund on 17 November and 12 more a few days later, and published on 18 December 2023, the same day OpenSSH 9.6 shipped a fix. The CVE record now lists more than three dozen affected implementations.

The researchers call it the first practically exploitable prefix truncation attack they know of against a cryptographic network protocol. OpenSSH's release notes judged the practical impact "fortunately very limited"; the main consequence was a downgrade of security extensions. What makes the case worth studying is the design lesson: integrity checks that cover each packet are not the same as integrity of the whole conversation.

## How it worked

Every SSH packet carries an *implicit* sequence number: neither side sends it, but both count packets in each direction (starting at 0) and feed the counter into the MAC or AEAD tag. If a packet is dropped or replayed, the counters disagree and the next tag check fails. That is how SSH's Binary Packet Protocol (BPP) detects deletion.

The gap is the handshake. Before `SSH_MSG_NEWKEYS` nothing is encrypted or authenticated, yet the counters still increase, and they are **not reset** when encryption starts. The final handshake hash covers the negotiated parameters but not every packet, and `SSH_MSG_IGNORE` messages are legal at any time.

So a man in the middle (MitM) can inject one `SSH_MSG_IGNORE` into the unauthenticated handshake, which bumps the receiver's counter by one, and then delete the peer's first encrypted packet. The counters line up again and every later tag verifies. The advisory describes it as injecting a number of ignore messages and removing the same number of messages after the key exchange.

The first message after `NEWKEYS` is often `SSH_MSG_EXT_INFO` (RFC 8308), which negotiates extensions. Deleting it can push clients to weaker RSA signature algorithms for authentication and, in OpenSSH 9.5, disable some keystroke timing countermeasures.

It works fully against ChaCha20-Poly1305, whose only state is the sequence number, and practically against CBC with Encrypt-then-MAC. CTR with EtM is theoretically affected but the damage breaks the connection. AES-GCM is not affected because it does not use the sequence number. The attacker never learns keys or plaintext.

## Timeline

- 2012: CBC with Encrypt-then-MAC (-etm@openssh.com MACs) is added to OpenSSH (Terrapin paper).
- 2013: chacha20-poly1305@openssh.com is added to OpenSSH (Terrapin paper).
- 2023-10-17: The researchers contact OpenSSH and the author of AsyncSSH.
- 2023-11-17: Initial contact with 17 more SSH vendors; findings disclosed to the German CERT-Bund.
- 2023-12-11: Findings disclosed to the distros mailing list.
- 2023-12-18: Public disclosure, CVE-2023-48795 and the oss-security announcement; OpenSSH 9.6 ships strict KEX.
- 2024: The peer-reviewed paper appears at USENIX Security 2024.

## Impact

The researchers' scan found at least 77% of SSH servers on the Internet supported at least one mode that can be exploited in practice, and Ars Technica reports 57% preferred one. NVD lists more than three dozen affected products, from OpenSSH and PuTTY to Go's `x/crypto`, Paramiko, libssh, Dropbear and network appliances.

The direct damage was limited. The attack needs an active MitM, cannot read traffic, and deleting most early messages simply stalls the login. OpenSSH said the most serious impact was disabling part of its keystroke timing obfuscation; the researchers add that client authentication with RSA keys could be downgraded to weaker signature algorithms.

The bigger risk was combination with implementation bugs. Using flaws in AsyncSSH's state machine, the researchers obtained a man-in-the-middle position at the session layer, signing a victim's client into another account without the victim noticing. AsyncSSH had patched those bugs in November 2023.

## Fix

Upgrade both clients and servers to versions with strict KEX (OpenSSH 9.6, PuTTY 0.80, libssh 0.10.6, Go `x/crypto` 0.17.0, Paramiko 3.4.0 and others listed by NVD and the Terrapin site). Strict KEX is a protocol extension signalled in the first KEXINIT. It only takes effect when **both** ends support it, so a patched server still talks to old clients over a vulnerable connection.

With strict KEX, a peer terminates the connection on any unexpected message during the initial key exchange, including `SSH_MSG_IGNORE` and `SSH_MSG_DEBUG`, and resets the packet sequence number to 0 after each `NEWKEYS`. OpenSSH notes either change alone would stop the attack.

As a stop-gap, the researchers suggested disabling `chacha20-poly1305@openssh.com` and the `-etm@openssh.com` MACs in favour of AES-GCM, with a warning that misconfiguration can lock you out of a server.

## Detection

A Terrapin attack leaves no error on either end, so detection is about exposure, not alerts. The researchers released a scanner that checks whether a client or server offers the affected modes and whether it supports strict KEX, without performing a full handshake.

Inventory matters more than usual because the fix is two-sided: list every SSH client, library and embedded server (including network gear and SFTP products) and check versions against vendor advisories. Servers that advertise `kex-strict-s-v00@openssh.com` in their key exchange support the countermeasure.

## Lessons

- Per-packet integrity is not transcript integrity. Authenticate the whole handshake, or a message can be added in one phase and removed in another.
- Reset counters and nonces when keys change, so nothing an attacker did before encryption carries over.
- Do not silently accept no-op messages (ignore, debug) in security-critical phases of a protocol.
- Protocol fixes that need both ends upgraded take years; inventory clients and embedded SSH libraries, not just servers.
- A small protocol weakness becomes serious when combined with a state-machine bug, so test implementations against message drops and reordering.

## Sources

- [Terrapin Attack (Baeumer, Brinkmann, Schwenk): disclosure site and FAQ](https://terrapin-attack.com/)
- [Terrapin Attack: Breaking SSH Channel Integrity By Sequence Number Manipulation (paper PDF)](https://terrapin-attack.com/TerrapinAttack.pdf)
- [USENIX Security 2024: Terrapin paper and talk](https://www.usenix.org/conference/usenixsecurity24/presentation/b%C3%A4umer)
- [oss-security: CVE-2023-48795, Prefix Truncation Attacks in SSH Specification](https://www.openwall.com/lists/oss-security/2023/12/18/3)
- [OpenSSH 9.6 release notes](https://www.openssh.com/txt/release-9.6)
- [openssh-portable commit 1edb00c: implement strict key exchange in ssh and sshd](https://github.com/openssh/openssh-portable/commit/1edb00c58f8a6875fad6a497aa2bacf37f9e6cd5)
- [NVD: CVE-2023-48795](https://nvd.nist.gov/vuln/detail/CVE-2023-48795)
- [Ars Technica: SSH protects the world's most sensitive networks. It just got a lot weaker](https://arstechnica.com/security/2023/12/hackers-can-break-ssh-channel-integrity-using-novel-data-corruption-attack/)
