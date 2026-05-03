# SBO3L wiki

> **Don't give your agent a wallet. Give it a mandate.**

SBO3L is a cryptographically-verifiable trust layer for autonomous AI agents. Every action your agent takes — pay, swap, store, compute, coordinate — passes through SBO3L's policy boundary first. Output: a self-contained Passport capsule anyone can verify offline, no SBO3L server required.

---

## 🚀 60-second hands-on

Open a terminal. Copy-paste the next 4 lines. You'll see a real signed receipt + offline verification:

```bash
cargo install sbo3l-cli --version 1.2.0
sbo3l agent verify-ens sbo3lagent.eth --network mainnet --rpc-url https://ethereum-rpc.publicnode.com
sbo3l passport verify --path <(curl -s https://b2jk-industry.github.io/SBO3L-ethglobal-openagents-2026/capsule.json)
sbo3l doctor --extended
```

That just resolved a real ENS agent identity (5 records on mainnet), downloaded + cryptographically verified a Passport capsule, and probed **all 7 live SBO3L Sepolia contracts** (OffchainResolver + AnchorRegistry + SubnameAuction + ReputationBond + ReputationRegistry + ERC-8004 IdentityRegistry + ENS Registry). **No API keys. No accounts. No daemon to run.**

🔗 Plus a **real Uniswap V3 mainnet swap** is broadcast on production Ethereum: tx [`0xed68d1…aff0b`](https://etherscan.io/tx/0xed68d1301b479c4229bc89cca5162b56517b80cbaeb654323e05b183000aff0b) — 0.005 ETH → 11.5743 USDC from the SBO3L deploy wallet, gas $0.71 @ 2.19 gwei.

Don't have Rust? Open <https://sbo3l-marketing.vercel.app/proof> — drag-drop a capsule into the WASM verifier, runs entirely in your browser.

---

## 🌐 Live surfaces (click to verify)

| Surface | Where |
|---|---|
| **Marketing site** | <https://sbo3l-marketing.vercel.app> |
| **Try in browser** (WASM verifier) | <https://sbo3l-marketing.vercel.app/proof> |
| **Status truth-table** | <https://sbo3l-marketing.vercel.app/status> |
| **Hosted docs** | <https://sbo3l-docs.vercel.app> |
| **Mainnet ENS apex** | [`sbo3lagent.eth`](https://app.ens.domains/sbo3lagent.eth) (5 records on chain) |
| **Sepolia OffchainResolver** | [`0x87e9…b1f6`](https://sepolia.etherscan.io/address/0x87e99508C222c6E419734CACbb6781b8d282b1F6) |
| **CCIP-Read gateway** | <https://sbo3l-ccip.vercel.app> |
| **GitHub Release** | [v1.2.0](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/releases/tag/v1.2.0) |
| **GitHub Repo** | <https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026> |
| **Upstream PRs filed** | [ENSIP-26](https://github.com/ensdomains/ensips/pull/71) · [Universal Router](https://github.com/Uniswap/universal-router/pull/477) · [KH IP-1 spec](https://github.com/KeeperHub/cli/pull/57) |

---

## 🧭 Architecture in 8 lines

```
   Agent (any framework, NO key)
        │  POST /v1/payment-requests (APRP)
        ▼
   ┌─ SBO3L policy boundary ──────────────────┐
   │ schema → policy → budget → audit → sign  │
   └────────────┬─────────────────────────────┘
                ├─ allow → executor (KeeperHub / Uniswap)
                └─ deny  → never called downstream
        ▼
   Signed Passport capsule  ←─ verifies offline (CLI · WASM · MCP)
```

**Key invariants:**
- Agent crate has **zero signing dependencies** (CI-grep-asserted on `demo-agents/research-agent/`)
- Every decision = signed receipt + hash-chained audit event
- Capsule is self-contained → verifiable without any SBO3L server

---

## 📚 Wiki navigation

### Start here (1-5 min reads)

- **[Quick Start](Quick-Start)** — install + first command (~5 min)
- **[For Judges](For-Judges)** — submission walkthrough with claim → evidence map
- **[FAQ](FAQ)** — what does SBO3L stand for, why ENS, etc.

### Concepts (10-15 min)

- **[Concepts](Concepts)** — Passport capsule, audit chain, policy boundary, ENS as trust DNS
- **[Architecture](Architecture)** — full system design + zone diagram

### Build with SBO3L (developer reference)

- **[CLI Reference](CLI-Reference)** — every `sbo3l` subcommand with examples
- **[SDKs and Integrations](SDKs-and-Integrations)** — Rust crates + Python + TypeScript + 14 framework adapters
- **[Verifiability](Verifiability)** — how to verify a capsule offline (CLI · WASM · manual primitives)

### For operators + auditors

- **[Compliance and Security](Compliance-and-Security)** — SOC 2 / GDPR / HIPAA / PCI-DSS posture + bug bounty + responsible disclosure

---

## 🎯 What problem does SBO3L solve?

When an autonomous AI agent acts on its operator's behalf — sending a payment, calling a tool, executing a smart-contract transaction — three questions arise:

1. **Was the action authorized?** Some pre-agreed policy must have permitted it.
2. **Is there a tamper-evident record?** Auditors, partners, and the operator need cryptographic certainty about what happened.
3. **Can the proof travel?** A capsule should verify offline, anywhere, with no hosted service dependency.

SBO3L answers all three with one artifact:

- A **policy boundary** that approves or denies before any side effect.
- A **hash-chained Ed25519-signed audit log** that records every decision.
- A **self-contained Passport capsule** anyone can verify offline using SBO3L's WASM verifier (or the CLI, or by re-deriving the cryptographic primitives by hand).

---

## 🌍 Why ENS?

Mainnet ENS gives a public, censorship-resistant, human-readable name layer for agent identity. Each agent gets a sub-name (`<agent>.sbo3lagent.eth`) carrying:

- `sbo3l:agent_id` — the agent's logical identifier
- `sbo3l:policy_hash` — the JCS-canonical SHA-256 of the active policy
- `sbo3l:audit_root` — the latest audit-chain head
- `sbo3l:proof_uri` — where to find the capsule mirror
- `sbo3l:endpoint` — the operator's daemon URL

Every capsule pins the `policy_hash` byte-for-byte against the ENS record. **If the daemon ever drifts from its declared policy, offline verification rejects fail-closed.** That's the rebuttal to "anyone can set whatever ENS text record they want" — our `policy_hash` is checked, not just claimed.

See **[Concepts](Concepts)** for the full trust DNS analogy.

---

## 📦 Distribution

**10 crates** on crates.io (`sbo3l-cli`, `sbo3l-core`, `sbo3l-policy`, `sbo3l-storage`, `sbo3l-identity`, `sbo3l-execution`, `sbo3l-server`, `sbo3l-mcp`, `sbo3l-anchor`, `sbo3l-keeperhub-adapter`).

**25+ npm packages** under `@sbo3l/*` — root SDK + 8 framework adapters (LangChain, CrewAI, AutoGen, ElizaOS, Vercel AI, Anthropic, LangGraph, LlamaIndex) + **5 KeeperHub-aware plugins** (langchain-keeperhub, elizaos-keeperhub, vercel-ai-keeperhub for npm + autogen-keeperhub, crewai-keeperhub for PyPI).

**8 PyPI packages** — `sbo3l-sdk`, `sbo3l-langchain`, `sbo3l-langchain-keeperhub`, `sbo3l-crewai`, `sbo3l-crewai-keeperhub`, `sbo3l-autogen-keeperhub`, `sbo3l-llamaindex`, `sbo3l-langgraph`.

**7 Sepolia smart contracts** deployed + ABI-callable (verified via `sbo3l doctor --extended`).

All published under the same `1.2.0` semver, all reproducible from this repo at `main` HEAD.

---

## 📊 By the numbers

- **977/977 tests pass** across 40+ test binaries on 11 crates
- **13/13 demo gates** green end-to-end (~10s wall clock)
- **26 real / 0 mock / 1 skipped** on production-shaped runner
- **5 sponsor live integrations**: KeeperHub (real workflow exec), ENS mainnet (5 records), Sepolia OffchainResolver (CCIP-Read), Uniswap (mainnet broadcast UNI-A1), 0G Storage
- **15 framework integrations** (langchain × {ts, py, kh-ts, kh-py}, crewai × {py, kh-py}, autogen × {py, kh-py}, elizaos × {ts, kh-ts}, vercel-ai × {ts, kh-ts}, llamaindex, langgraph, agno, pydantic-ai)
- **27 examples** in `examples/`
- **50+ documentation files** including 5,000-word Trust DNS Manifesto + 366-line ENSIP-N draft

---

## 📜 License

**MIT.** See [LICENSE](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/blob/main/LICENSE).

## 🙏 Citation

> SBO3L: a cryptographically-verifiable trust layer for autonomous AI agents.
> ETHGlobal Open Agents 2026 submission.
> <https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026>
