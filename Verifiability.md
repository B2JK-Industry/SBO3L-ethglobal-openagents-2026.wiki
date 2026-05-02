# Verifiability

How to verify a SBO3L Passport capsule. Three paths, same crypto.

## TL;DR

| Want… | Use this |
|---|---|
| Browser drag-drop, zero install | https://sbo3l-marketing.vercel.app/proof |
| CLI on your machine | `sbo3l passport verify --path <capsule>` — auto-runs full crypto on v2 self-contained capsules (exit 2 on tamper); v1 capsules pass structural + emit `--strict` hint |
| Re-derive by hand from primitives | See "Manual verification" below |

## The 6 strict checks

Every v2 capsule embeds `policy.policy_snapshot` and `audit.audit_segment`. The verifier runs all 6 checks with no aux input:

| # | Check | What it asserts |
|---|---|---|
| 1 | **structural** | Schema + cross-field invariants (deny ⇒ no execution, live mode ⇒ evidence, hash agreement, etc.) |
| 2 | **request_hash_recompute** | JCS+SHA-256 of the embedded APRP equals the claimed `request_hash` |
| 3 | **policy_hash_recompute** | JCS+SHA-256 of the embedded policy equals the claimed `policy_hash` |
| 4 | **receipt_signature** | Ed25519 signature on the embedded receipt verifies against the embedded receipt-signer pubkey |
| 5 | **audit_chain** | The embedded audit-bundle's chain segment verifies (signatures + prev-hash linkage) |
| 6 | **audit_event_link** | The bundle's `summary.audit_event_id` matches the capsule's `audit.audit_event_id` and is present in the chain segment |

Source of truth: [`crates/sbo3l-core/src/passport.rs`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/crates/sbo3l-core/src/passport.rs).

v1 capsules pass checks 1 + 2 only; the remaining four show as **SKIPPED** because the capsule doesn't carry the embedded crypto material. That's an honest report — never a fake-OK.

## Path 1 — Browser WASM verifier (zero install)

1. Open https://sbo3l-marketing.vercel.app/proof
2. Drag-drop a `.json` capsule onto the verifier
3. Watch 6 checks render

The WASM binary is `sbo3l_core_bg.wasm` (~2.4MB, signed Apache-2.0 release of the core crate). It loads via `import("/wasm/sbo3l_core.js")` and exposes `verify_capsule_strict_json(json)` returning a structured report.

Try a tampered capsule: download [`v2_tampered_002_audit_segment_chain_break.json`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/test-corpus/passport/v2_tampered_002_audit_segment_chain_break.json), drop it — check 5 (audit_chain) goes red.

## Path 2 — CLI

```bash
cargo install sbo3l-cli --version 1.2.0

# Structural-only (today)
sbo3l passport verify --path capsule.json

# Capsule explanation (human-readable)
sbo3l passport explain --path capsule.json

# Standalone audit chain verify
sbo3l verify-audit --path audit.jsonl --strict-hash --pubkey 0x...
```

> **Behavior (post-#374):** `sbo3l passport verify` auto-promotes to full crypto verification on **v2 self-contained capsules** — runs all 6 checks; tampered capsules exit code 2. **v1 capsules** pass checks 1+2 only (the schema doesn't carry the embedded crypto material), and the CLI emits a hint suggesting re-run with `--strict --receipt-pubkey [--audit-bundle] [--policy]` for full crypto coverage. The WASM verifier on `/proof` and the underlying `sbo3l_core::passport::verify_capsule()` function expose the same code path.

## Path 3 — Manual re-derivation (cryptography-from-first-principles)

If you want to verify a capsule using ONLY standard primitives (no SBO3L code):

### A. Re-derive `request_hash`

```python
import json, hashlib
import canonicaljson  # pip install canonicaljson

capsule = json.load(open("capsule.json"))
canonical = canonicaljson.encode_canonical_json(capsule["request"])
recomputed = hashlib.sha256(canonical).hexdigest()
assert recomputed == capsule["request_hash"], "request_hash mismatch"
```

(JCS = JSON Canonicalization Scheme, RFC 8785.)

### B. Re-derive `policy_hash`

Same pattern, with `capsule["policy"]["policy_snapshot"]` as input.

### C. Verify receipt signature

```python
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey

pubkey_hex = capsule["receipt"]["signer_pubkey"]
sig_hex = capsule["receipt"]["signature"]
# Signed payload is the canonical receipt body (excluding the signature itself)
body = canonicaljson.encode_canonical_json({
    k: v for k, v in capsule["receipt"].items() if k != "signature"
})
pubkey = Ed25519PublicKey.from_public_bytes(bytes.fromhex(pubkey_hex.removeprefix("0x")))
pubkey.verify(bytes.fromhex(sig_hex.removeprefix("0x")), body)
```

### D. Walk the audit chain

For each event in `capsule["audit"]["audit_segment"]`:
1. Recompute `event_hash` = SHA-256(canonical(event_body) || prev_event_hash)
2. Verify Ed25519 signature on `event_hash` against the daemon's pubkey
3. Confirm `event.prev_event_hash` matches the previous row's `event_hash`

The first row's `prev_event_hash` should be the genesis sentinel: `0000…0000` (64 zero hex chars).

### E. Verify against ENS-pinned policy

```bash
# Re-derive locally
sbo3l policy current --hash
# → e044f13c5acb792dd3109f1be3a98536168b0990e25595b3cedc131d02e666cf

# Compare to onchain
cast call 0xF29100983E058B709F3D539b0c765937B804AC15 \
  'text(bytes32,string)(string)' \
  $(cast namehash sbo3lagent.eth) 'sbo3l:policy_hash' \
  --rpc-url https://ethereum-rpc.publicnode.com
# Should print the same hash
```

## What "tamper-evident" means in practice

- Flip ANY byte in ANY audit row → check 5 (audit_chain) fails for that row + every subsequent row.
- Modify the policy → check 3 (policy_hash_recompute) fails.
- Modify the request body → check 2 (request_hash_recompute) fails.
- Forge a signature without the daemon's private key → check 4 (receipt_signature) fails (Ed25519 has 128-bit security against existential forgery).
- Replace the entire chain → ENS `sbo3l:audit_root` byte-mismatch surfaces externally.

## Falsifiability

Every claim above is independently checkable with standard tools (`openssl`, `python-cryptography`, `cast`, etc.). SBO3L doesn't ask you to trust SBO3L — it gives you the bytes and the math.

## See also

- [Concepts](Concepts) — what's a capsule, audit chain, policy boundary
- [`crates/sbo3l-core/src/passport.rs`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/crates/sbo3l-core/src/passport.rs) — verifier source
- [`docs/spec/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/docs/spec) — formal specs (capsule schema, JCS canonicalization, audit format)
