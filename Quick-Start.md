# Quick Start

The first 5 minutes with SBO3L.

## 1. Install the CLI

```bash
cargo install sbo3l-cli --version 1.2.0
sbo3l --version
# → sbo3l 1.2.0
```

If you don't have Rust: https://rustup.rs

Install takes ~3 minutes from clean cache (compiles ~200 deps).

## 2. Verify your first capsule (no daemon needed)

Drop a sample capsule into the WASM verifier in your browser:

1. Open https://sbo3l-marketing.vercel.app/proof
2. Drag-drop any `.json` capsule onto the page
3. Watch 6 cryptographic checks turn green

**Sample capsules:**
- Golden v2: [`v2_golden_001_minimal.json`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/test-corpus/passport/v2_golden_001_minimal.json) → expect 6/6 ✅
- Tampered: [`v2_tampered_002_audit_segment_chain_break.json`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/test-corpus/passport/v2_tampered_002_audit_segment_chain_break.json) → expect ❌ (chain break)

The verifier runs entirely in your browser via WASM — no SBO3L service needed. Source: [`crates/sbo3l-core/src/passport.rs`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/crates/sbo3l-core/src/passport.rs).

## 3. Resolve the live mainnet ENS apex

```bash
sbo3l agent verify-ens sbo3lagent.eth \
  --rpc-url https://ethereum-rpc.publicnode.com
```

Expected output (live values):

```
verify-ens: sbo3lagent.eth  (network: mainnet)
---
  —       sbo3l:agent_id            actual="research-agent-01"
  —       sbo3l:endpoint            actual="http://127.0.0.1:8730/v1"
  —       sbo3l:policy_hash         actual="e044f13c5acb792dd3109f1be3a98536168b0990e25595b3cedc131d02e666cf"
  —       sbo3l:audit_root          actual="0x0000…0000"  (genesis)
  —       sbo3l:proof_uri           actual="https://b2jk-industry.github.io/SBO3L-ethglobal-openagents-2026/capsule.json"
---
  totals: pass=0 fail=0 skip=5 absent=3
  verdict: PASS
```

The `policy_hash` byte-matches the offline fixture you can derive locally:

```bash
sbo3l policy current --hash
# → e044f13c5acb792dd3109f1be3a98536168b0990e25595b3cedc131d02e666cf
```

If those two values differ, the daemon is not running the policy it claims to be running on chain.

## 4. Inspect a capsule structurally

```bash
# Download the live capsule mirror
curl -sLO https://b2jk-industry.github.io/SBO3L-ethglobal-openagents-2026/capsule.json

# Run structural verification
sbo3l passport verify --path capsule.json

# Print a human-readable explanation
sbo3l passport explain --path capsule.json
```

> **Note:** `passport verify` auto-runs the full cryptographic check suite on self-contained v2 capsules (golden = exit 0, tampered = exit 2). v1 capsules pass structural + emit a hint suggesting `--strict --receipt-pubkey` etc. for full crypto. See [Verifiability](Verifiability) for the 6 strict checks.

## 5. Run the demo daemon (optional)

```bash
# In one shell
SBO3L_ALLOW_UNAUTHENTICATED=1 \
SBO3L_SIGNER_BACKEND=dev \
SBO3L_DEV_ONLY_SIGNER=1 \
sbo3l-server

# In another, POST a sample APRP
curl -X POST http://127.0.0.1:8730/v1/payment-requests \
  -H 'Content-Type: application/json' \
  -d @test-corpus/aprp/golden_001_minimal.json
```

The daemon prints a warning banner (`⚠ DEV ONLY ⚠`) at startup. Production deployment requires real signer + auth — see [Architecture](Architecture).

## 6. Read more

- [Concepts](Concepts) — what's a capsule, why does ENS matter, what is the policy boundary?
- [CLI Reference](CLI-Reference) — every `sbo3l` subcommand documented
- [Architecture](Architecture) — the 9-crate Rust workspace + 14+ framework adapters
- [For Judges](For-Judges) — the 5-minute submission walkthrough
