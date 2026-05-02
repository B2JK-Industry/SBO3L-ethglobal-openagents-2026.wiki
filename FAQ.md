# FAQ

Common questions. See also [For Judges](For-Judges) for the submission narrative.

## Product

### What does SBO3L stand for?

SBO3L is the brand name (rebranded from "Mandate" 2026-04-29 due to a collision with [mandate.md](https://mandate.md), a closed-source SaaS in the same space with 1500+ installs). Brand pronunciation: just spell out the letters. The lowercase "mandate" remains the generic noun in the tagline ("Don't give your agent a wallet. Give it a mandate.").

### Is this production-ready?

Hackathon-scope demo today. Production deployment needs:
- V011 encryption-at-rest (~2 weeks engineering)
- The procurement playbook in [`docs/compliance/scan-readiness.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/compliance/scan-readiness.md) (~3 months to SOC 2 Type 1)
- Daniel-side cloud signup + Vercel project + KMS provisioning

The `⚠ DEV ONLY ⚠` banners on dev-signer + unauthenticated mode are real — production turns them off.

### How is this different from OPA / Casbin / mandate.md?

SBO3L is a **superset** of allowlist enforcers like OPA/Casbin. It does:
- Allowlist (like OPA/Casbin)
- **Plus** budget enforcement (per-tx + daily + monthly + per-provider USD caps)
- **Plus** signed PolicyReceipt + tamper-evident audit chain
- **Plus** capsule + WASM verifier
- **Plus** compliance audit-control mapping

mandate.md is closed-source proprietary; we couldn't benchmark directly. The criterion benchmark suite at [`benchmarks/competitive/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/benchmarks/competitive) does apples-to-apples for the boundary-check portion against OPA (regorus) + Casbin + in-process baseline.

## ENS

### Why ENS, not a custom registry?

ENS is the public, censorship-resistant, human-readable name layer Ethereum already has. We don't need a new registry — just one text record per agent (`sbo3l:policy_hash`) and a single mainnet apex. See [Concepts](Concepts) for the full trust DNS analogy.

### What's on chain at `sbo3lagent.eth`?

5 records today (Phase 1+2):
- `sbo3l:agent_id`
- `sbo3l:endpoint` — operator's daemon URL
- `sbo3l:policy_hash` — JCS+SHA-256 commitment
- `sbo3l:audit_root` — chain head (genesis until anchored)
- `sbo3l:proof_uri` — capsule mirror URL

Phase 2 also defines `sbo3l:pubkey_ed25519` and `sbo3l:capabilities`. Phase 3 adds `sbo3l:reputation_score`.

### Is the OffchainResolver deployment live?

Yes — `0x87e99508C222c6E419734CACbb6781b8d282b1F6` on Sepolia, with bytecode verified. Source: [`crates/sbo3l-identity/contracts/OffchainResolver.sol`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/crates/sbo3l-identity/contracts).

## Verification

### How do I verify a capsule without trusting SBO3L?

Three paths, same crypto. See [Verifiability](Verifiability):
1. **Browser:** drag-drop into https://sbo3l-marketing.vercel.app/proof (WASM, zero install)
2. **CLI:** `sbo3l passport verify` — auto-runs full crypto on self-contained v2 capsules (exits 2 on tamper); v1 capsules pass structural + emit a hint to re-run with `--strict` for full crypto.
3. **Manual:** re-derive `request_hash` + `policy_hash` + signatures using only standard primitives (Ed25519, SHA-256, JCS canonicalization)

### What's the difference between v1 and v2 capsules?

| | v1 | v2 |
|---|---|---|
| Schema id | `sbo3l.passport_capsule.v1` | `sbo3l.passport_capsule.v2` |
| Embedded `policy_snapshot` | ❌ | ✅ |
| Embedded `audit_segment` | ❌ | ✅ |
| Self-contained verification | only checks 1+2 | all 6 checks |

v1 capsules pass the WASM verifier's checks 1+2 with 4 SKIPPED — that's an honest report, not a fake-OK.

## Security

### Quantum resistance?

**No, and we say so explicitly** in [`SECURITY.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/SECURITY.md). Ed25519 + secp256k1 + SHA-256 are all known-vulnerable to a sufficiently-large quantum computer. Post-quantum migration is on the Phase 4+ roadmap.

We make falsifiable security claims, not aspirational ones.

### How do I report a vulnerability?

[`SECURITY.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/SECURITY.md). Preferred: GitHub Security Advisory (encrypted). Email: `security@sbo3l.dev`. Bounty pool: $10K initial.

## Deployment

### How do I run SBO3L in my agent?

Three options, depending on your stack:
- **Same process (Rust):** `cargo add sbo3l-core sbo3l-policy` — call `PolicyEngine::evaluate` directly
- **HTTP daemon:** run `sbo3l-server`, point your agent at `http://127.0.0.1:8730`, use the SDK of your choice
- **Framework integration:** drop in `@sbo3l/<framework>` (TS) or `sbo3l-<framework>` (Py) — every framework action passes through SBO3L automatically

See [SDKs and Integrations](SDKs-and-Integrations).

### Can I use SBO3L with PHI / cardholder data / EU PII?

- **HIPAA (PHI):** today only with risk acceptance + filesystem-encrypted storage workaround. V011 SQLCipher work closes the gap. See [`docs/compliance/hipaa-gap-analysis.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/compliance/hipaa-gap-analysis.md).
- **PCI-DSS:** SBO3L is **out-of-scope by design** if you keep cardholder data outside the SBO3L deployment (use tokens like `pm_*`). See [`docs/compliance/pci-dss-scope.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/compliance/pci-dss-scope.md).
- **GDPR (EU PII):** SBO3L is structurally minimal — capsules don't carry traditional PII. Customer is the controller; SBO3L is the processor when in SaaS mode. DPA template gap (~1 week with legal). See [`docs/compliance/gdpr-posture.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/compliance/gdpr-posture.md).

## Project

### What's the production roadmap?

[`docs/win-backlog/09-phase-3.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/win-backlog/09-phase-3.md) lists 8 sub-areas (~220h total): anchoring, multi-tenant, marketplace, 10K TPS, token-gated, composition, compliance, operator console.

Per-AC current status: [Phase 3 Status](Phase-3-Status). 4 sub-areas fully MET, 4 PARTIAL, 0 NOT MET.

### How does SBO3L make money?

Hackathon project today; commercial model is post-hackathon. Likely shape: open-source core (Apache-2.0) + commercial managed daemon + compliance-attested SaaS for regulated customers.

### Who's behind it?

Daniel B. (project lead, sole maintainer). For ETHGlobal Open Agents 2026.

### How do I contribute?

[`CONTRIBUTING.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/CONTRIBUTING.md). TL;DR: read [`SECURITY.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/SECURITY.md) before reporting vulns; for features/bugs/docs, open a discussion first.

## See also

- [Home](Home)
- [For Judges](For-Judges)
- [Quick Start](Quick-Start)
