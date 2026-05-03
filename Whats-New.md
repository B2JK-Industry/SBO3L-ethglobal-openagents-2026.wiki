# What's New — R22 wave (2026-05-03)

The latest cascade landed 15 PRs across 4 dev streams + QA. Here's what changed.

## 🚀 New surfaces shipped

### 5 KeeperHub-aware framework adapters

The "policy-guarded execution" pattern is now a one-line install for the most common AI agent frameworks. Each adapter wraps your framework's tool call → routes through SBO3L policy decision → on Allow, executes via KeeperHub workflow.

| Adapter | Registry | Install |
|---|---|---|
| LangChain (TS) | npm | `npm install @sbo3l/langchain-keeperhub` |
| ElizaOS | npm | `npm install @sbo3l/elizaos-keeperhub` |
| Vercel AI SDK | npm | `npm install @sbo3l/vercel-ai-keeperhub` |
| AutoGen | PyPI | `pip install sbo3l-autogen-keeperhub` |
| CrewAI | PyPI | `pip install sbo3l-crewai-keeperhub` |
| LangChain (Python) | PyPI | `pip install sbo3l-langchain-keeperhub` |

All published at v1.2.0. Each shipped with a runnable demo example in `examples/<framework>-keeperhub-demo/`.

### 0G Storage TS SDK wrapper

```bash
npm install @sbo3l/0g-storage
```

Wraps the 0G Galileo testnet indexer for SBO3L audit bundle uploads. Captures `rootHash` + wraps the bundle in a `live_evidence` envelope. 6 documented invariants, `httpmock` unit tests, gated live integration test.

### Mainnet Uniswap V3 broadcast UNI-A1 (LIVE on Ethereum)

A real Uniswap V3 swap was broadcast on Ethereum mainnet from the SBO3L deploy wallet:

- Tx: [`0xed68d1…aff0b`](https://etherscan.io/tx/0xed68d1301b479c4229bc89cca5162b56517b80cbaeb654323e05b183000aff0b)
- Block 25,013,950 · 0.005 ETH → 11.5743 USDC via Universal Router · Gas $0.71 @ 2.19 gwei
- The swap-policy guard (token allowlist + slippage cap + treasury recipient) is the same primitive that protects any future agent-initiated swap

This proves the SBO3L → Uniswap path end-to-end on **production Ethereum**, not just Sepolia.

### i18n: 5 marketing pages localised

Top 5 marketing pages now available in **Slovak (sk), Korean (ko), Japanese (ja)** in addition to English:

- `/sk/`, `/ko/`, `/ja/` — homepage + try + status + proof + playground
- `cta_full_english` link prompts non-English speakers back to the canonical English version
- 21 locale files with full translations

### PWA + Codex hardening

- Service worker with offline-first caching
- a11y label-in-name compliance
- 7 inline scripts CSP-allowlisted (recomputed sha256 hashes)
- ogImage explicit on all 13 locale pages (no more SVG 404s on social previews)

### Adversarial test fixtures

5 capsule + 4 HTTP adversarial test fixtures landed in `crates/sbo3l-{core,server}/tests/`. These exercise:

- Tampered audit_event_hash (chain break)
- Mismatched policy_hash vs ENS record (drift)
- Schema violation (deny_unknown_fields tripwire)
- Replay attack (same nonce twice)
- Malformed signature (Ed25519 verify failure)

## 📊 Numbers

| Metric | Pre-R22 | Post-R22 | Change |
|---|---|---|---|
| Cargo tests | 881 | **977** | +96 |
| npm packages | 22 | **25+** | +3 (with 3 still in CI queue) |
| PyPI packages | 5 | **8** | +3 (KH plugins) |
| Sponsor live integrations | 4 | **5** | +1 (Uniswap mainnet) |
| Framework integrations | 10 | **15** | +5 (KH plugins) |
| Sepolia contracts | 6 | **7** | +1 (ERC-8004) |

## 🎯 What unlocked / what stayed gated

### Unlocked
- **Real Ethereum mainnet swap** — Uniswap prize position lifted from 2nd → 1st potential
- **PyPI Trusted Publisher** for 3 KH-Python plugins — auto-publish on tag push
- **Multi-framework KH adoption** — composable with Devendra's langchain-keeperhub PyPI work + Bleyle's ElizaOS plugin

### Still gated (Daniel-side)
- **Demo video record + upload** — script + automation ready in `docs/submission/backup-demo-video/`
- **ETHGlobal submission form fill + submit** — draft ready in `SUBMISSION_FORM_DRAFT.md`
- **Mainnet sbo3l.eth apex + 60 subnames** (optional, ~$200 gas, would lift ENS AI Agents from 3rd → 1st)

## 📦 Reproduce

```bash
git clone https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026.git
cd SBO3L-ethglobal-openagents-2026
git log --oneline main -25         # see R22 wave PRs (#472-#503)
cargo test --workspace --tests     # 977/977 pass
bash demo-scripts/run-openagents-final.sh  # 13/13 demo gates green
```

## 🔗 R22 PR list

| PR | Author | Subject |
|---|---|---|
| #472 | Dev 1 | R20 Codex review fixes |
| #473 | QA | UAT R20 truthfulness retraction (docs) |
| #474 | Dev 1 | Codex P1+P2 docs fix (#460 follow-up) |
| #475 | Dev 1 | README 60-second hands-on + badges |
| #476 | Dev 3 | KH fleet — 5 real Passport capsules |
| #477 | Dev 2 | @sbo3l/elizaos-keeperhub (R22-C) |
| #478 | Dev 2 | @sbo3l/vercel-ai-keeperhub (R22-D) |
| #479 | Dev 4 | sigstore/cosign attestation for crates |
| #480 | Dev 1 | @sbo3l/0g-storage TS SDK wrapper |
| #481 | Dev 2 | sbo3l-autogen-keeperhub (R22-B) |
| #483 | Dev 2 | sbo3l-crewai-keeperhub (R22-A) |
| #484 | Dev 4 | Daily upstream-PR nudge runbook |
| #485 | Dev 4 | Backup demo video automation |
| #486 | Dev 4 | Anvil-fork mainnet deploy simulator |
| #487 | Dev 3 | i18n SK + KO + JA |
| #488 | Driver | Cargo fmt drift fix |
| #489 | Dev 1 | Demo-video stitch fix |
| #490 | QA | UAT R22 batch 3 — 6/6 PASS |
| #491 | Dev 3 | PWA recover + ogImage P2 fix |
| #492 | Dev 4 | R21 Codex review — 4 bug fixes |
| #493 | Dev 2 | R22 follow-up — 5 framework narrative |
| #494 | Driver | IMPL_STATUS refresh post-R22 |
| #497 | Driver | UNI-A1 mainnet broadcast pinned in 3 docs |
| #500 | Dev 3 | R22 self-review #2 (a11y + SW + dead code) |
| #501 | Dev 2 | Truthfulness audit fix |
| #503 | Driver | Pages byte-grep allowlist |

## ➡️ Next

Continue to **[For Judges](For-Judges)** for the 5-minute walkthrough, or **[Try It Now](Try-It-Now)** for hands-on paths.
