# For Judges

5-minute submission walkthrough — read this in your browser, then optionally try the CLI.

## What SBO3L is, in one sentence

**A cryptographically-verifiable trust layer for autonomous AI agents.** Every action your agent takes — pay, swap, store, compute, coordinate — passes through SBO3L's policy boundary first. Output: a self-contained Passport capsule anyone can verify offline.

Tagline: **Don't give your agent a wallet. Give it a mandate.**

## What's running today (live, verifiable)

| Surface | URL |
|---|---|
| Marketing site | https://sbo3l-marketing.vercel.app |
| Try it now (WASM in your browser) | https://sbo3l-marketing.vercel.app/proof |
| Submission landing | https://sbo3l-marketing.vercel.app/submission |
| Mainnet ENS apex (5 records on chain) | https://app.ens.domains/sbo3lagent.eth |
| Sepolia OffchainResolver | https://sepolia.etherscan.io/address/0x87e99508C222c6E419734CACbb6781b8d282b1F6 |
| GitHub Release v1.2.0 (Latest) | https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/releases/tag/v1.2.0 |
| Repo | https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026 |

## The 5-minute demo

### 1. Open the WASM verifier (60 seconds)

1. Open https://sbo3l-marketing.vercel.app/proof
2. Drag-drop [`v2_golden_001_minimal.json`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/test-corpus/passport/v2_golden_001_minimal.json) onto the page
3. **Watch 6 cryptographic checks turn green.**

This is the entire SBO3L pitch in 60 seconds:
- Zero hosted-service trust
- One JSON file
- Six checks
- Your browser does the math (WASM, ~2.4MB binary)

### 2. Tamper a byte (30 seconds)

1. Download a tampered fixture: [`v2_tampered_002_audit_segment_chain_break.json`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/test-corpus/passport/v2_tampered_002_audit_segment_chain_break.json)
2. Drop it into `/proof`
3. **Check #5 (audit_chain) goes red** — proves the verifier catches tamper.

### 3. Resolve mainnet ENS (90 seconds, requires CLI)

```bash
cargo install sbo3l-cli --version 1.2.0
sbo3l agent verify-ens sbo3lagent.eth \
  --rpc-url https://ethereum-rpc.publicnode.com
```

You'll see 5 records on chain, including:
- `sbo3l:policy_hash = e044f13c5acb…` — the canonical policy commitment
- `sbo3l:audit_root = 0x0000…` — genesis (no events anchored yet)

The `policy_hash` byte-matches `sbo3l policy current --hash`. **Mainnet truth.**

### 4. Click through the marketplace (30 seconds)

https://sbo3l-marketing.vercel.app/marketplace — 5 starter policies, each with a signed manifest you can `sbo3l-marketplace adopt`.

### 5. Verify the mainnet Uniswap broadcast (30 seconds)

A real Uniswap V3 swap was broadcast on Ethereum mainnet from the SBO3L deploy wallet — proves the executor path end-to-end on production Ethereum:

- Tx: [`0xed68d1301b479c4229bc89cca5162b56517b80cbaeb654323e05b183000aff0b`](https://etherscan.io/tx/0xed68d1301b479c4229bc89cca5162b56517b80cbaeb654323e05b183000aff0b)
- Block: 25,013,950 · Gas: 139,971 @ 2.19 gwei (~$0.71)
- Swap: 0.005 ETH → 11.5743 USDC via Universal Router
- From: `0xdc7EFA6b4Bd77d1a406DE4727F0DF567e597D231` (deploy wallet)

Same swap-policy guard (token allowlist + slippage cap + treasury recipient) protects this and any future agent-initiated swap.

### 6. Read a per-bounty narrative (60 seconds)

- **KeeperHub:** [`docs/submission/bounty-keeperhub.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/submission/bounty-keeperhub.md)
- **ENS Most Creative:** [`docs/submission/bounty-ens-most-creative.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/submission/bounty-ens-most-creative.md)
- **Uniswap:** [`docs/submission/bounty-uniswap.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/submission/bounty-uniswap.md)

## Want to dig deeper?

| Time you have | Read |
|---|---|
| 10 more minutes | [Quick Start](Quick-Start) + [Concepts](Concepts) |
| 30 more minutes | [`docs/submission/judges-walkthrough.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/submission/judges-walkthrough.md) — the full 30-min reading path |
| 90 more minutes | [Architecture](Architecture) + [Verifiability](Verifiability) + [Compliance and Security](Compliance-and-Security) |

## Common questions

**Q: How is this different from OPA / Casbin / mandate.md?**
A: SBO3L is a **superset**. Allowlist enforcement (like OPA/Casbin) **plus** budget enforcement, **plus** signed PolicyReceipt, **plus** tamper-evident audit chain, **plus** capsule + WASM verifier. See [`docs/proof/competitive-benchmarks.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/proof/competitive-benchmarks.md).

**Q: Why ENS, not a token registry?**
A: ENS is the public, censorship-resistant, human-readable name layer Ethereum already has. We don't need a new registry — just one text record per agent (`sbo3l:policy_hash`) and a single mainnet apex (`sbo3lagent.eth`). See the [trust DNS analogy](Concepts#4-ens-as-the-trust-dns).

**Q: Is this production-ready?**
A: Hackathon-scope demo today. The `⚠ DEV ONLY ⚠` banners on dev-signer mode + unauthenticated mode are real. Production deployment needs V011 encryption-at-rest (~2 weeks engineering) + the procurement playbook in [`docs/compliance/scan-readiness.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/compliance/scan-readiness.md) (~3 months to SOC 2 Type 1).

**Q: How do I verify without trusting SBO3L?**
A: [Verifiability § Manual re-derivation](Verifiability#path-3--manual-re-derivation-cryptography-from-first-principles) — re-derive `request_hash`, `policy_hash`, signatures, and chain links using only standard primitives (Ed25519, SHA-256, JCS).

**Q: What's the production roadmap?**
A: [`docs/win-backlog/09-phase-3.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/win-backlog/09-phase-3.md) lists 8 sub-areas with explicit ACs. [Phase 3 Status](Phase-3-Status) walks through each with current ✅/🟡 status.

## Submission package

Everything we filed for ETHGlobal Open Agents 2026 lives at [`docs/submission/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/docs/submission):

- `README.md` — index
- `judges-walkthrough.md` — 5/30/90-min reading paths
- `live-url-inventory.md` — every public surface, smoke-tested
- `PHASE-3-FINAL-STATUS.md` — per-AC pass/fail
- `HANDOFF-FOR-DANIEL.md` — submission-day checklist
- Per-bounty docs (KeeperHub, ENS, Uniswap)
- `ETHGlobal-form-content.md` — long-form submission text
- `demo-video-script.md` — video outline

## Known production gaps

We're transparent about what's not yet shipped. See:
- [`docs/submission/READY.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/submission/READY.md) — pre-submission gap inventory
- [`docs/proof/user-acceptance-test-2026-05-02.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/proof/user-acceptance-test-2026-05-02.md) — UAT report with bug discoveries

Every gap has a documented workaround. None of them block the core capsule-verification value proposition.

## Thank you

Thanks for reviewing. If anything in the wiki is unclear — open a GitHub Discussion or DM the project lead.
