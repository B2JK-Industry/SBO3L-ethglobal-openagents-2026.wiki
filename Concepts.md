# Concepts

The four ideas that make SBO3L work.

## 1. The Passport capsule

A **Passport capsule** is a self-contained JSON envelope that proves an agent decision was correctly authorized, executed (or denied), and recorded.

### What's inside (v2 schema)

```jsonc
{
  "schema": "sbo3l.passport_capsule.v2",
  "agent": { "agent_id": "research-agent-01", "ens_name": "...", "resolver": "..." },
  "request": { /* the original APRP — JCS-canonical */ },
  "request_hash": "c0bd2fab4a7d…",  // SHA-256(JCS(request))
  "policy": {
    "policy_snapshot": { /* the policy as evaluated, embedded */ },
    "policy_hash": "e044f13c5acb…"  // SHA-256(JCS(policy_snapshot))
  },
  "decision": "allow" | "deny",
  "deny_code": "policy.budget_exceeded",  // when decision = deny
  "execution": { "executor": "keeperhub", "mode": "live"|"mock", "status": "submitted", "ref": "kh-..." },
  "receipt": { "signature": "0x...", "signer_pubkey": "0x..." },
  "audit": {
    "audit_event_id": "evt-...",
    "audit_segment": [ /* hash-chained signed audit events */ ]
  },
  "checkpoint": { "anchor_ref": "..." }
}
```

### What "self-contained" means

A v2 capsule embeds:
- The full policy snapshot (so the verifier can recompute `policy_hash` from scratch)
- The audit segment (so the verifier can re-walk the chain)
- The receipt + signer pubkey (so the verifier can re-verify the signature)

Anyone with the capsule + standard crypto primitives (Ed25519, SHA-256, JCS canonicalization) can verify all 6 strict checks **without contacting any SBO3L service**.

See [Verifiability](Verifiability) for the 6 checks.

## 2. The hash-chained Ed25519 audit log

Every policy decision (allow OR deny) generates one audit row. Each row contains:

```
seq           : monotonic integer
ts            : timestamp
event_type    : "policy_decision"
actor         : agent_id
subject_id    : task_id
payload_hash  : SHA-256 of canonical event body
prev_event_hash : chain link to previous row
event_hash    : SHA-256 of (payload + prev_event_hash)  // chain_hash_v2
signature     : Ed25519 over event_hash
```

### Why this matters

- **Tamper-evident:** flipping any bit in any row breaks `event_hash` for that row AND all subsequent rows. The strict-hash verifier (`sbo3l verify-audit --strict-hash`) detects this in O(n) time.
- **Forge-resistant:** without the daemon's Ed25519 private key, an attacker cannot extend the chain.
- **Append-only:** the schema is constrained at the SQL level (no `UPDATE` / `DELETE` outside the documented redaction path).
- **Linearizable:** `seq` is strictly ascending; reordering is detectable.

This single artifact satisfies SOC 2 CC7.2, GDPR Art. 30, HIPAA §164.312(b), and PCI-DSS Req 10 by construction. See [Compliance and Security](Compliance-and-Security).

## 3. The policy boundary

The policy boundary is the unidirectional gate every agent action passes through. It composes 5 primitives:

| Primitive | What it enforces |
|---|---|
| **Allowlist** | Recipient address must be in the allowed set |
| **Budget** | Per-tx + daily + monthly + per-provider USD caps; persistent across restart |
| **MEV guard** | Slippage + recipient allowlist + value-cap per swap step |
| **Reputation gate** | Agent's reputation score must clear the threshold |
| **Token gate** | NFT (ERC-721/1155) ownership + AnyOf/AllOf composites + time-window |

Order:
1. Auth gate (F-1) — bearer or JWT
2. Idempotency gate (F-3) — atomic claim before any work runs
3. Nonce gate — replay defense against APRP `nonce` field
4. Policy evaluation — all 5 primitives above; any deny short-circuits
5. Budget commit — atomic with audit append (single rusqlite transaction)
6. Audit append — happens BEFORE any side effect
7. Sponsor adapter call — only if all gates passed
8. Receipt signing + capsule emission

A denied request produces an audit row + capsule with `decision = "deny"`. Side effects (sponsor adapter calls) DO NOT happen.

## 4. ENS as the trust DNS

The hardest problem in agent infrastructure isn't crypto — it's **discovery + revocation**. How do you find an agent's policy? How do you know it hasn't drifted?

SBO3L's answer: use ENS as the agent identity layer.

### The analogy

| DNS world | SBO3L's trust DNS |
|---|---|
| `example.com` | `agent.sbo3lagent.eth` |
| `A` record → IP | `sbo3l:endpoint` → daemon URL |
| `MX` record → mail server | `sbo3l:proof_uri` → capsule mirror |
| `SPF` / `DKIM` → mail auth | `sbo3l:policy_hash` → policy commitment |
| TXT record propagation | ENS text record (one tx) |

### What's on chain today

Mainnet `sbo3lagent.eth` carries 5 SBO3L records:
- `sbo3l:agent_id` = `research-agent-01`
- `sbo3l:endpoint` = `http://127.0.0.1:8730/v1` (operator-side; not a public service)
- `sbo3l:policy_hash` = `e044f13c5acb792dd3109f1be3a98536168b0990e25595b3cedc131d02e666cf`
- `sbo3l:audit_root` = `0x0000…0000` (genesis — no events anchored yet)
- `sbo3l:proof_uri` = capsule mirror at GitHub Pages

Phase 2 also defines `sbo3l:pubkey_ed25519` and `sbo3l:capabilities` for 7 records total. Phase 3 adds `sbo3l:reputation_score`.

### CCIP-Read for sub-names

Sub-names like `research-agent.sbo3lagent.eth` resolve through the OffchainResolver contract on Sepolia (`0x87e99508C222c6E419734CACbb6781b8d282b1F6`) which signs gateway responses with a baked-in Ed25519 key. Any wallet implementing ENSIP-25 sees a signed, tamper-evident text-record response.

(History: the original deploy at `0x7c6913D52DfE8f4aFc9C4931863A498A4cACA8c3` had a malformed gateway URL template — see [`docs/proof/user-acceptance-test-2026-05-02.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/proof/user-acceptance-test-2026-05-02.md) for the bug and the redeploy that fixed it via PRs #383 → #390 → #396 → #410.)

## See also

- [Architecture](Architecture) — the 9-crate system layout
- [Verifiability](Verifiability) — the 6 strict checks
- [`docs/concepts/trust-dns-manifesto.md`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/docs/concepts/trust-dns-manifesto.md) — long-form DNS analogy
- [`docs/spec/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/docs/spec) — formal specs (APRP, capsule schema, interface contracts)
