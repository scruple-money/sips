# Scruple Improvement Proposals (SIPs)

This repository is the home for **Scruple Improvement Proposals (SIPs)**—design documents proposing new protocol features, consensus upgrades, Layer-2 bridges, P2P/RPC standards, or processes for [Scruple (`XSL` / `℈`)](https://github.com/scruple-money/scruple).

> **Important:** Presence of a `Draft` or `Review` SIP in this repository does **not** mean it is scheduled for Mainnet activation. Scruple Mainnet v1.0 consensus rules in [`scruple-money/scruple/SPEC.md`](https://github.com/scruple-money/scruple/blob/master/SPEC.md) remain frozen unless and until a proposal completes full architectural review, Devnet/Testnet soaking, and community activation.

---

## SIP Index

| Number | Layer | Title | Owner | Type | Status |
| --- | --- | --- | --- | --- | --- |
| [SIP-0001](./sip-0001.md) | — | SIP Purpose and Guidelines | Scruple Developers | Process | Active |
| [SIP-0002](./sip-0002.md) | Applications | Post-Quantum Federated eCash Mints Over Native Scruple L1 Settlement (`xsl2:`) | Scruple Developers | Standards Track | Draft |
| [SIP-0003](./sip-0003.md) | Applications | Deterministic One-Way Sub-Seed Derivation (`scruple-subseed-v1`) | Scruple Developers, The Daniel (@dmnyc) | Standards Track | Review |
| [SIP-0118](./sip-0118.md) | Consensus (hard fork) | Native Post-Quantum Eltoo State Channels & BLAKE3 HTLCs (Scruple LN-Symmetry) | Tekkadan (@TekkadanPlays) | Standards Track | Draft |
| [SIP-0300](./sip-0300.md) | Consensus (hard fork) | Hashrate-Escrowed Sidechains & Blind Merged Mining (Scruple Drivechain) | Scruple Developers | Standards Track | Draft |
| [SIP-0301](./sip-0301.md) | Consensus (soft fork) | Stateless Optimistic UTXO Vaults (Lazy Sidechain Peg for Private Payments) | Scruple Developers | Standards Track | Draft |
| [SIP-0302](./sip-0302.md) | Consensus (hard fork) | Post-Quantum Stateless Validity Rollup (INTMAX2-Inspired Coupled Payment Layer) | Scruple Developers | Standards Track | Draft |
| [SIP-0303](./sip-0303.md) | Consensus (hard fork) | Minimal Post-Quantum STARK Vaults (`VaultV3`) & STARK-Verified Shielded Payment Sidechain | Scruple Developers | Standards Track | Draft |

---

## Contributing & Reviewing

1. Read [SIP-0001](./sip-0001.md) for required sections, formatting, status definitions, and numbering rules.
2. Open a Pull Request (or GitHub Issue / Discussion) against `scruple-money/sips` to propose a new SIP or submit architectural review feedback on an existing draft.
3. Keep discussion technical, threat-model driven, and grounded in Scruple’s core invariants: post-quantum security, minimal consensus complexity, bounded hardware requirements, and long-term ossification.
