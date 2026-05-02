# Compliance and Security

SBO3L's defensive posture: SOC 2 / GDPR / HIPAA / PCI-DSS readiness + bug bounty + responsible disclosure.

## Why this fits SBO3L's thesis

SBO3L's core proposition is **a cryptographically-verifiable trust boundary**. That architecture is **structurally aligned** with most compliance requirements around audit logging, segregation of duties, and immutable change records.

Concretely, the same hash-chained Ed25519-signed audit log that verifies the `/proof` page also satisfies:

| Framework | Citation | What it satisfies |
|---|---|---|
| **SOC 2** | CC7.2 | System monitoring + audit logging |
| **GDPR** | Art. 30 | Records of processing activities |
| **HIPAA** | §164.312(b) | Audit Controls (exemplary) |
| **PCI-DSS** | Req 10 | Track and monitor all access |

One artifact, four frameworks. See [`docs/compliance/audit-log-as-evidence.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/compliance/audit-log-as-evidence.md) for the full mapping.

## Honest status

| Framework | Status |
|---|---|
| SOC 2 Type 1 | 🟡 readiness map drafted; **NOT audited** |
| GDPR | 🟡 data flow + retention drafted; **DPA template gap** |
| HIPAA | 🟡 gap analysis; **encryption-at-rest gap (V011 work)** |
| PCI-DSS | 🟢 **out-of-scope by design** if customer follows recommended architecture |

Full per-framework analysis: [`docs/compliance/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/docs/compliance) (7 docs).

## Biggest gaps

The single biggest gap across all four frameworks is **encryption at rest**. SBO3L stores the audit log in SQLite without disk encryption today. V011 closes this via SQLCipher (~2 weeks engineering).

Workaround for risk-accepting customers: deploy on filesystem-level encrypted storage (LUKS / dm-crypt / EBS encryption with customer-managed KMS).

The second-biggest gap is **personnel controls** (SOC 2 CC1.x, HIPAA admin safeguards). SBO3L is a small project today; these gaps close as the team scales, not via engineering.

## Security policy + bug bounty

[`SECURITY.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/SECURITY.md) is the canonical disclosure policy.

### Reporting a vulnerability

**Preferred:** open a [GitHub Security Advisory](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/security/advisories/new) (private, encrypted by default).

**Email:** `security@sbo3l.dev` (PGP key pending publication).

**Do NOT** open a public issue, post in chat, or tweet about an unpatched vulnerability.

### Severity tiers

| Severity | Examples | Bounty |
|---|---|---|
| 🔴 Critical | Capsule forgery, audit-chain rewrite preserving linkage, policy bypass producing approved decision over hard cap | $1K – $5K |
| 🟠 High | Auth bypass, idempotency race producing two pipeline runs, MITM swap that masks divergence | $250 – $1K |
| 🟡 Medium | Capsule metadata mis-attribution, dependency confusion, supply-chain workflow misuse, application-layer DoS | $50 – $250 |
| 🟢 Low | Information disclosure not revealing secrets, weak defaults, missing security headers | swag / Hall of Fame |

Initial bounty pool: **$10,000 USD**, funded by the project lead.

### Response SLA

| Stage | Target |
|---|---|
| Acknowledgement | ≤ 24h |
| Triage + severity assignment | ≤ 72h |
| Critical fix shipped | ≤ 7 days |
| Public advisory | once fix is on all release channels |

### Out of scope

| Excluded | Why |
|---|---|
| `SBO3L_ALLOW_UNAUTHENTICATED=1` | Documented `⚠ DEV ONLY ⚠`; banner-warned at startup |
| `local_mock()` sponsor adapters | Test fixtures only |
| Vercel preview URLs | Not the production trust boundary |
| Sepolia testnet records | Test fixtures, not user-facing |
| Quantum attacks against Ed25519/secp256k1/SHA-256 | We don't claim quantum resistance |

Full out-of-scope list: [`docs/security/out-of-scope.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/security/out-of-scope.md).

## Bounty platforms

We're integrating with two complementary platforms:

| Platform | Class | Status |
|---|---|---|
| **HackerOne (OSS tier)** | Web2 / general | Application templates ready; signup pending |
| **Immunefi** | Web3 / crypto / DeFi | Reachout templates ready; signup pending |

See [`docs/security/bounty-platform-integration.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/security/bounty-platform-integration.md) for setup steps + reachout templates.

## Quality infrastructure (tests against bugs)

- **proptest invariants** — APRP roundtrip + JCS canonical hash determinism + SHA-256 byte-flip + audit-chain non-collision (256 cases per PR; 100K nightly). Source: [`crates/sbo3l-core/tests/proptest_invariants.rs`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/crates/sbo3l-core/tests/proptest_invariants.rs).
- **cargo-fuzz harnesses** — 5 targets (APRP parser, capsule deserialize, policy YAML, audit event, canonical JSON). Nightly 50 min total. OSS-Fuzz scaffolding shipped at [`fuzz/oss-fuzz/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/fuzz/oss-fuzz).
- **cargo-mutants** — weekly mutation testing on core/policy/identity. 90%+ kill-rate target. Alive mutations file GH issues.
- **chaos engineering** — 5 scenarios (SIGKILL+restart, storage corruption, sponsor partition, idempotency race, clock skew). All pass. Source: [`scripts/chaos/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/scripts/chaos).
- **supply chain** — `cargo audit` + `npm audit` + cargo-cyclonedx + syft + gitleaks (push + PR + nightly).
- **mainnet anchor health** — `regression-on-main.yml` keeps testing every push.

## Test environment for researchers

We provide a sandbox to attack:

- **Sepolia testnet daemon** — `https://researcher.sbo3l.dev` (reach out for an API token before scanning)
- **Test corpus** — [`test-corpus/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/test-corpus) — golden capsules + intentional-failure capsules + 5 chaos scenarios
- **Local Docker image** — `docker pull sbo3l/researcher-dev:1.2.0` (post-publication)

## Hall of Fame

[`SECURITY.md` Hall of Fame](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/SECURITY.md#hall-of-fame) is empty as of program launch (2026-05-02). Be the first.

## Cryptographic assertions (falsifiable)

We claim:
- ✅ Capsule chain is tamper-evident (SHA-256 + Ed25519, run `sbo3l verify-audit --strict-hash`)
- ✅ Mainnet `policy_hash` matches the offline fixture byte-for-byte
- ✅ Audit chain Ed25519 over canonical bytes is forge-resistant under the standard hardness assumption

We DO NOT claim:
- ❌ Post-quantum security
- ❌ Hardware-secured signing in dev-signer mode (production uses KMS factory backends)
- ❌ Side-channel resistance at the host OS level (we depend on dalek-cryptography + secp256k1 for constant-time primitives)

## See also

- [Concepts](Concepts) — what's a capsule, audit chain
- [`SECURITY.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/SECURITY.md)
- [`SECURITY_NOTES.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/SECURITY_NOTES.md) — internal deployment hardening notes
- [`docs/compliance/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/docs/compliance) — 7 compliance docs
