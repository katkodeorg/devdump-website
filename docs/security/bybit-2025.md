# Bybit cold wallet theft

Attackers altered the JavaScript of the Safe{Wallet} web app so that Bybit's signers saw a routine transfer but approved a call that replaced their cold wallet's logic. The FBI attributes the roughly USD 1.5 billion theft to North Korea.

## Affected

Bybit's Ethereum cold wallet, a Safe (Gnosis Safe) multisig contract managed through the Safe{Wallet} web interface; the malicious code targeted only that wallet.

## Story

On 21 February 2025 Bybit, a cryptocurrency exchange, moved funds from an Ethereum cold wallet to a warm wallet, as it did routinely. The wallet was a **multisig**: a smart contract that only acts when several authorised signers approve, in Bybit's case at least three. The signers used Safe{Wallet}, a widely used web interface for such wallets. Minutes later the cold wallet was empty. NCC Group puts the loss at more than 401,000 ETH.

The smart contract worked as designed, and no signer's key was stolen. What failed was the web page the signers trusted. Investigators found that malicious JavaScript had been served from the storage bucket behind Safe{Wallet}'s site, and that it activated only for Bybit's wallet. Everyone else saw a normal app.

Sygnia, which examined the signers' machines, cites Mandiant's preliminary report in placing the start on 4 February, when a Safe{Wallet} developer's macOS workstation was compromised, likely through social engineering. On 26 February the FBI stated that North Korea was responsible for the theft of approximately USD 1.5 billion in virtual assets, activity it calls TraderTraitor, and asked exchanges and other services to block transactions linked to the laundering addresses.

## How it worked

The attack had a Web2 half and an on-chain half.

**Web2: change what the signers see.** With a Safe{Wallet} developer's machine compromised, the attackers used that developer's AWS session token to reach Safe{Wallet}'s cloud account. Sygnia reports that an attempt to register a new MFA device failed, so they rode an already active session. On 19 February they modified JavaScript files in the S3 bucket that serves the Safe{Wallet} web app. NCC Group's reading of the code: when it detected that one of Bybit's signers was creating a transaction from the target wallet, it swapped in different transaction data, then put the original data back on screen so that each signer still saw the transfer they expected.

**On-chain: what was actually signed.** A Safe wallet is a small **proxy** contract that stores the address of its logic contract in its first storage slot and forwards every call to it. Safe transactions have an `operation` field: `0` is a normal call, `1` is a **delegatecall**, which runs another contract's code inside the wallet's own storage. The tampered transaction used `operation = 1` to call a contract the attacker had deployed in advance. Its code overwrote slot 0, so the wallet's logic now pointed at the attacker's contract, which had functions to sweep ETH and tokens without any multisig approval.

**Why the signers did not notice.** The signers approved an EIP-712 structured message. NCC Group notes that EIP-712 cannot render nested operations readably, and that hardware wallets which cannot display these messages force blind signing, so the delegatecall looked like opaque data.

## Timeline

- 2025-02-04: Earliest known malicious activity: a Safe{Wallet} developer's macOS workstation is compromised, likely through social engineering (Sygnia, citing Mandiant's preliminary report).
- 2025-02-05: The developer's AWS access is used to enter Safe{Wallet}'s AWS infrastructure.
- 2025-02-19: JavaScript files in the S3 bucket serving the Safe{Wallet} web app are modified to manipulate transactions for one Bybit cold wallet.
- 2025-02-21: Bybit signers approve a routine transfer; the executed transaction replaces the wallet's logic and the funds are drained. Verichains timestamps it at 14:13:35 UTC.
- 2025-02-21: About two minutes after the theft, the malicious code is removed from the Safe{Wallet} files, presumably to cover tracks.
- 2025-02-26: The FBI states that North Korea was responsible for the theft of approximately USD 1.5 billion and publishes laundering addresses to block.
- 2025-03-10: NCC Group publishes a technical reconstruction of both the front-end tampering and the on-chain takeover.

## Impact

The FBI put the theft at approximately USD 1.5 billion in virtual assets, and NCC Group calls it the largest cryptocurrency theft ever recorded, with 401,347 ETH among the assets drained. The FBI reported that the thieves were quickly converting part of the funds to Bitcoin and other assets spread across thousands of addresses on multiple blockchains, and expected further laundering into fiat currency.

Beyond the money, the incident broke an assumption. Multisig wallets exist to make a single compromised person or device insufficient, yet all the signers were deceived at once because they shared one compromised dependency: the web page that built and displayed the transaction.

## Fix

The malicious code was gone from Safe{Wallet}'s files when Sygnia checked on 24 February. According to NCC Group, Safe committed new checks to its client gateway after the attack that verify a proposal's hash and signature match the transaction data before it is passed to the Safe Transaction Service.

The broader fixes NCC Group lists are for wallet operators: use a purpose-built wallet contract with no general delegatecall when you only need transfers; use hardware wallets that can clear-sign EIP-712 messages so the device, not the browser, shows what is being signed; consider pinning the JavaScript that a signing page loads; and run an independent service that checks every proposed transaction against policy before it can be executed. On the Safe{Wallet} side, Sygnia notes that the most significant open question was a full investigation of activity inside its AWS account.

## Detection

Nothing about the theft looked unusual until it happened: the signing page behaved normally for everyone except one wallet, and the code was removed two minutes after use. The forensic trail came from the signers' machines. Sygnia found the tampered JavaScript in their Chrome caches, with response headers showing it was served from Safe{Wallet}'s bucket and last modified on 19 February, and copies of the malicious files in public web archives.

For prevention-level detection, the useful signals are on-chain and in policy: a cold wallet transaction with `operation = 1`, a call to a contract that is not on an allowlist, or a change to the wallet's implementation slot should never be approved without a separate review. On the cloud side, Sygnia reports a failed attempt to add an MFA device, and AWS access from VPN addresses with a user agent naming Kali Linux, a distribution popular with attackers.

## Lessons

- The signing interface is part of the security boundary. If one web page builds what every signer approves, it is a single point of failure.
- Never sign what you cannot read. Clear-signing on a trusted device beats trusting a browser's rendering.
- Remove powerful features you do not need. A cold wallet that only moves funds should not accept arbitrary delegatecalls.
- Developer workstations hold cloud sessions that reach production. Short session lifetimes alone do not stop a token stolen while live.
- Static front-end files are code. Protect who can write to the bucket that serves them, and monitor changes to it.

## Sources

- [FBI (IC3) PSA: North Korea responsible for the Bybit hack](https://www.ic3.gov/PSA/2025/PSA250226)
- [NCC Group: In-depth technical analysis of the Bybit hack](https://www.nccgroup.com/research-blog/in-depth-technical-analysis-of-the-bybit-hack/)
- [Sygnia: Investigation into the Bybit hack, what we know so far](https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/)
- [Verichains: Technical analysis of the Bybit wallet exploit (on-chain)](https://blog.verichains.io/p/technical-analysis-of-the-bybit-hot)
