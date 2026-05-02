# Architecture

## High-level

```
   Agent (any framework)
        │
        │  APRP (Agent Payment Request Protocol)
        ▼
   ┌──────────────────────────────────────────────┐
   │              SBO3L daemon                    │
   │                                              │
   │   1. Auth gate (F-1: bearer/JWT)             │
   │   2. Idempotency state machine (F-3)         │
   │   3. Nonce gate (replay defense)             │
   │   4. Policy evaluation (sbo3l-policy)        │
   │   5. Budget commit (atomic with audit)       │
   │   6. Audit append (hash-chained Ed25519)     │
   │   7. Sponsor adapter call                    │
   │   8. Receipt + capsule emission              │
   └──────────────────────────────────────────────┘
        │
        │  Passport capsule (JSON, self-contained)
        ▼
   Anyone (offline): verify against
   ENS-pinned policy_hash + ed25519 sig
```

The boundary is unidirectional: an agent's intent enters as APRP, gets fully decided, and emits a capsule. Side effects (sponsor adapter calls, signed receipts) only happen after the audit row is durably written.

## Workspace layout (9 Rust crates)

| Crate | Purpose |
|---|---|
| `sbo3l-core` | Protocol types, request hashing, error model, signed receipts, capsule schema, WASM verifier |
| `sbo3l-storage` | SQLite store for audit log + idempotency keys + budget state; multi-tenant isolation (V010) |
| `sbo3l-policy` | Policy YAML/JSON parser, evaluator, budget tracker, MEV guard, reputation scoring |
| `sbo3l-identity` | Ed25519 / secp256k1 / EIP-55 address derivation; KMS factory (AWS / GCP / Phala TEE stubs); ENS contract pin module |
| `sbo3l-execution` | Sponsor adapters (KeeperHub, Uniswap, x402, Smart Wallet) |
| `sbo3l-keeperhub-adapter` | Stand-alone KeeperHub HTTP adapter (publishable separately) |
| `sbo3l-server` | Axum HTTP daemon + idempotent request handler + JWT verification + Prometheus metrics + OTel tracing + gRPC alternative |
| `sbo3l-mcp` | Model Context Protocol stdio + HTTP server (Claude Desktop / Cursor / Continue integration) |
| `sbo3l-cli` | `sbo3l` command-line tool (audit verify, capsule verify, ENS resolve, policy hash, agent register, etc.) |

Plus `sbo3l-anchor` (audit-chain anchoring contract bindings) and `sbo3l-marketplace` (CLI for content-addressed policy registry).

## SDKs

| Package | Language | Registry |
|---|---|---|
| `@sbo3l/sdk` | TypeScript | npm |
| `sbo3l-sdk` | Python | PyPI |

Plus 14+ framework adapters across both ecosystems (LangChain TS+Py, AutoGen, CrewAI, ElizaOS, LlamaIndex, Vercel AI, LangGraph, Anthropic, Anthropic Computer Use, OpenAI Assistants, Mastra, Vellum, Agno, Langflow, Inngest, Pydantic AI, Letta, AutoGPT, BabyAGI, SuperAGI, Cohere, Together, Perplexity, ...).

See [SDKs and Integrations](SDKs-and-Integrations) for the full list.

## Apps

| App | Purpose |
|---|---|
| `apps/marketing/` | Astro static site at https://sbo3l-marketing.vercel.app |
| `apps/hosted-app/` | Next.js multi-tenant operator console (`/admin/*`, `/t/[slug]/*`) |
| `apps/ccip-gateway/` | Next.js CCIP-Read gateway for ENSIP-25 resolution |
| `apps/trust-dns-viz/` | Trust topology canvas renderer (≥ 100 agents at 60fps) |
| `apps/observability/` | Read-only metrics dashboard |
| `apps/playground-api/` | Standalone Vercel project for the marketing playground backend |
| `apps/mobile/` | Expo skeleton (react-native, scope-cut) |

## Smart contracts (Sepolia)

| Contract | Address | Purpose |
|---|---|---|
| OffchainResolver | `0x7c6913D52DfE8f4aFc9C4931863A498A4cACA8c3` | ENSIP-25 CCIP-Read for sub-name resolution |
| AnchorRegistry | `0x4C302ba8349129bd5963A22e3c7a38a246E8f4Ac` | Periodic audit-chain head anchoring |
| SBO3LSubnameAuction | `0x5dE75E64739A95701367F3Ad592e0b674b22114B` | English auction for premium subnames |
| SBO3LReputationBond | `0x75072217B43960414047c362198A428f0E9793dA` | Bond + slashing for reputation gating |
| SBO3LReputationRegistry | `0x6aA95d8126B6221607245c068483fa5008F36dc2` | Cross-chain reputation aggregation |

Source: `crates/sbo3l-identity/contracts/`. Foundry tests: `*/test/*.t.sol`.

## Trust topology

Each capsule pins the `policy_hash` byte-for-byte against the agent's ENS `sbo3l:policy_hash` text record. This makes the agent's declared policy verifiable WITHOUT trusting the daemon.

```
┌─────────────────────────────────────────────────────────┐
│ Mainnet ENS                                             │
│   sbo3lagent.eth                                        │
│     ├── sbo3l:policy_hash = e044f13c…                   │
│     ├── sbo3l:audit_root  = 0x0000…0000                 │
│     ├── sbo3l:proof_uri   = github.io/.../capsule.json  │
│     └── sbo3l:endpoint    = http://127.0.0.1:8730/v1    │
└─────────────────────────────────────────────────────────┘
              ▲                              ▲
              │                              │
              │ pins              ┌──────────┴──────────┐
              │                   │ Capsule (JSON)      │
              │                   │   policy_hash       │
   ┌──────────┴──────────┐        │   audit_segment     │
   │ SBO3L daemon        │        │   audit_event_id    │
   │   policy.yml        │ emits  │   request_hash      │
   │   ↓                 │ ──────▶│   receipt + sig     │
   │   policy_hash       │        │                     │
   │   computed at boot  │        │ verifiable offline  │
   └─────────────────────┘        └─────────────────────┘
```

## See also

- [Concepts](Concepts) — capsule, audit chain, policy boundary
- [Verifiability](Verifiability) — how to verify a capsule
- [`docs/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/docs) — full design docs (incl. `docs/spec/`, `docs/win-backlog/`)
