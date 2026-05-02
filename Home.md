# SBO3L wiki

> **Don't give your agent a wallet. Give it a mandate.**

SBO3L is a cryptographically-verifiable trust layer for autonomous AI agents. Every action your agent takes — pay, swap, store, compute, coordinate — passes through SBO3L's policy boundary first. Output: a self-contained Passport capsule anyone can verify offline.

## Live now

| Surface | Where |
|---|---|
| Marketing site | https://sbo3l-marketing.vercel.app |
| Try it (WASM verifier in your browser) | https://sbo3l-marketing.vercel.app/proof |
| Mainnet ENS apex | [`sbo3lagent.eth`](https://app.ens.domains/sbo3lagent.eth) (5 records on chain) |
| Sepolia OffchainResolver | [`0x87e99508C222c6E419734CACbb6781b8d282b1F6`](https://sepolia.etherscan.io/address/0x87e99508C222c6E419734CACbb6781b8d282b1F6) |
| GitHub Release (Latest) | [v1.2.0](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/releases/tag/v1.2.0) |
| Repo | https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026 |

## Install in 30 seconds

```bash
# Rust CLI (full functionality)
cargo install sbo3l-cli --version 1.2.0
sbo3l --version  # → sbo3l 1.2.0

# Or Python SDK
pip install sbo3l-sdk==1.2.0

# Or TypeScript SDK
npm install @sbo3l/sdk@1.2.0
```

See [Quick Start](Quick-Start) for the first 5 minutes.

## Wiki navigation

### For judges + first-time visitors
- **[For Judges](For-Judges)** — 5-minute submission walkthrough
- **[Quick Start](Quick-Start)** — install + first command
- **[Concepts](Concepts)** — capsule, audit chain, policy boundary, ENS as trust DNS
- **[FAQ](FAQ)** — common questions

### For developers
- **[Architecture](Architecture)** — high-level system design
- **[CLI Reference](CLI-Reference)** — every `sbo3l` subcommand
- **[SDKs and Integrations](SDKs-and-Integrations)** — Rust crates + Python + TypeScript + 14+ framework adapters
- **[Verifiability](Verifiability)** — how to verify a capsule offline (CLI + WASM + manual)

### For operators + compliance teams
- **[Compliance and Security](Compliance-and-Security)** — SOC 2 / GDPR / HIPAA / PCI-DSS posture + SECURITY.md + bug bounty

### Project-level
- **[Phase 3 Status](Phase-3-Status)** — final acceptance criteria pass/fail
- **[Changelog](Changelog)** — release history
- **[Contributing](Contributing)** — how to contribute

## What problem does SBO3L solve?

When an autonomous AI agent acts on its operator's behalf — sending a payment, calling a tool, executing a smart-contract transaction — three questions arise:

1. **Was the action authorized?** Some pre-agreed policy must have permitted it.
2. **Is there a tamper-evident record?** Auditors, partners, and the operator need cryptographic certainty about what happened.
3. **Can the proof travel?** A capsule should verify offline, anywhere, with no hosted service dependency.

SBO3L answers all three with one artifact:

- A **policy boundary** that approves or denies before any side effect.
- A **hash-chained Ed25519-signed audit log** that records every decision.
- A **self-contained Passport capsule** anyone can verify offline using SBO3L's WASM verifier (or the CLI, or by re-deriving the cryptographic primitives by hand).

## Why ENS?

Mainnet ENS gives us a public, censorship-resistant, human-readable name layer for agent identity. Each agent gets a sub-name (`<agent>.sbo3lagent.eth`) carrying:
- `sbo3l:agent_id` — the agent's logical identifier
- `sbo3l:policy_hash` — the JCS-canonical SHA-256 of the active policy
- `sbo3l:audit_root` — the latest audit-chain head
- `sbo3l:proof_uri` — where to find the capsule mirror
- `sbo3l:endpoint` — the operator's daemon URL

Every capsule pins the `policy_hash` byte-for-byte against the ENS record. If the daemon ever drifts from its declared policy, offline verification rejects.

See [Concepts](Concepts) for the full trust DNS analogy.

## License

Apache-2.0. See [LICENSE](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/LICENSE).

## Citation

> SBO3L: a cryptographically-verifiable trust layer for autonomous AI agents.
> ETHGlobal Open Agents 2026 submission.
> https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026
