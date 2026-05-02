# CLI Reference

Every `sbo3l` subcommand. Generated from `sbo3l 1.2.0`.

## Install

```bash
cargo install sbo3l-cli --version 1.2.0
sbo3l --version  # → sbo3l 1.2.0
```

## Top-level commands

| Command | Purpose |
|---|---|
| `sbo3l aprp` | APRP (Agent Payment Request Protocol) commands |
| `sbo3l verify-audit` | Verify a SBO3L audit hash chain (JSONL) |
| `sbo3l schema` | Print the schema id for a wire format |
| `sbo3l audit` | Verifiable audit export bundle commands |
| `sbo3l doctor` | Operator readiness summary |
| `sbo3l key` | Mock KMS keyring commands |
| `sbo3l policy` | Local active-policy lifecycle |
| `sbo3l passport` | Passport — portable proof capsule commands |
| `sbo3l agent` | Agent ENS lifecycle |

## `sbo3l agent`

Agent ENS lifecycle (T-3-1).

| Subcommand | Purpose |
|---|---|
| `register` | Issue an ENS sub-name `<name>.<parent>` and pre-pack a `multicall(setText × N)` to set every `sbo3l:*` record |
| `verify-ens` | Verify the ENS records of an SBO3L agent (pair to `register`) |
| `reputation-publish` | Compute and publish an agent's reputation score (T-4-6) |

### `sbo3l agent verify-ens <FQDN>`

Resolves all canonical `sbo3l:*` text records for the supplied FQDN via `LiveEnsResolver`.

```bash
sbo3l agent verify-ens sbo3lagent.eth \
  --rpc-url https://ethereum-rpc.publicnode.com
```

Optional flags:
- `--network mainnet|sepolia` (default mainnet)
- `--rpc-url <URL>` — override RPC; default = `SBO3L_ENS_RPC_URL` env var
- `--expected-pubkey 0x<64-hex>` — assert against `sbo3l:pubkey_ed25519`
- `--key-file <path>` — derive expected pubkey from local key (mutex with `--expected-pubkey`)
- `--expected-records '<json>'` — per-record assertions

Exit codes: 0 PASS / 2 FAIL / 1 resolution error.

### `sbo3l agent register <NAME>`

Issue an ENS sub-name + pack the multicall. Default parent: `sbo3lagent.eth` (mainnet).

`--dry-run` prints the calldata; broadcast happens with `--broadcast` (requires funded wallet via `EthSigner`).

### `sbo3l agent reputation-publish`

Compute reputation from local audit history + publish to the on-chain registry. Supports `--multi-chain` flag for cross-chain broadcast.

## `sbo3l passport`

Passport — portable proof capsule commands.

| Subcommand | Purpose |
|---|---|
| `verify` | Run schema + cross-field structural verification |
| `run` | Run an APRP through the offline pipeline + emit a v2 capsule |
| `explain` | Verify + print a concise human (or `--json`) summary |

### `sbo3l passport verify --path <CAPSULE>`

**Structural-only** verification today. Checks schema + cross-field invariants (deny ⇒ no execution, live mode ⇒ evidence, hash agreement, etc.).

> **For full crypto verification**, use the WASM verifier on https://sbo3l-marketing.vercel.app/proof. The CLI's `verify` does not run the cryptographic check suite.

### `sbo3l passport run --aprp <PATH> --out <PATH>`

Run an APRP through the existing offline pipeline (schema → request_hash → policy → budget → audit → signed receipt) and emit one `sbo3l.passport_capsule.v1` JSON to `--out`. `--mode mock` only.

### `sbo3l passport explain --path <CAPSULE>`

Verify a capsule and print a concise summary. Add `--json` for machine output.

## `sbo3l audit`

Verifiable audit export bundle commands.

| Subcommand | Purpose |
|---|---|
| `export` | Export the audit log (JSONL) |
| `verify-bundle` | Verify an audit bundle |
| `anchor` | Publish audit-chain head to AnchorRegistry on Sepolia |
| `verify-anchor` | Read-side mirror of `anchor` — reads from chain |

### `sbo3l audit anchor --network sepolia --broadcast`

Writes the current `audit_root` to the AnchorRegistry contract on Sepolia. Requires funded wallet.

### `sbo3l audit verify-anchor --network sepolia --since '30 days ago'`

Reads back the on-chain anchor history.

## `sbo3l verify-audit`

Verify a SBO3L audit hash chain (JSONL).

```bash
sbo3l verify-audit --path audit.jsonl
sbo3l verify-audit --path audit.jsonl --strict-hash       # full crypto
sbo3l verify-audit --path audit.jsonl --pubkey <hex>      # signature check
```

Flags:
- `--skip-hash` — skip recomputation of `event_hash` (for fixtures with placeholder hashes)
- `--pubkey 0x<64-hex>` — verify each event's signature against this pubkey

## `sbo3l policy`

Local active-policy lifecycle.

| Subcommand | Purpose |
|---|---|
| `current --hash` | Print the current policy's JCS-canonical SHA-256 hash |
| `validate` | Validate policy syntax (YAML or JSON) |

```bash
sbo3l policy current --hash
# → e044f13c5acb792dd3109f1be3a98536168b0990e25595b3cedc131d02e666cf
```

This hash should byte-match the `sbo3l:policy_hash` ENS text record.

## `sbo3l doctor`

Operator readiness summary. Probes daemon binary, SQLite store, signer config, sponsor adapter env vars.

```bash
sbo3l doctor
```

Output: per-check ✅/⚠️/🔴 status + remediation hints.

## `sbo3l key`

Mock KMS keyring commands. For dev signing only — production uses `EthSigner` backends (local-file, AWS KMS, GCP KMS, Phala TEE).

## `sbo3l aprp`

APRP commands — currently `validate` (schema check) + `request-hash` (canonical hash).

```bash
sbo3l aprp request-hash --path aprp.json
# → c0bd2fab4a7d…
```

## `sbo3l schema`

Print the schema id for a wire format (capsule, audit, APRP).

## Daemon binary (`sbo3l-server`)

Installed alongside `sbo3l` when `cargo install sbo3l-cli` runs.

```bash
SBO3L_LISTEN=127.0.0.1:8730 \
SBO3L_DB=/path/to/sqlite.db \
SBO3L_BEARER_TOKEN_HASH='$2y$05$...' \   # bcrypt hash for prod
sbo3l-server
```

Dev mode (banner-warned):
```bash
SBO3L_ALLOW_UNAUTHENTICATED=1 \
SBO3L_SIGNER_BACKEND=dev \
SBO3L_DEV_ONLY_SIGNER=1 \
sbo3l-server
```

See `docs/cli/` in the repo for per-command long-form docs.

## See also

- [Quick Start](Quick-Start) — first 5 minutes
- [SDKs and Integrations](SDKs-and-Integrations) — TS / Py SDKs + 14+ framework adapters
- [`docs/cli/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/docs/cli) — per-command long-form docs
