# Try It Now

The fastest paths to actually using SBO3L. Pick the one matching your toolchain.

> **No prior context required.** Everything below produces verifiable output in under 5 minutes — no API keys, no accounts, no hosted SBO3L server to register with.

---

## 🌐 Path 1 — Browser only (60 seconds)

**No install. No terminal. Works on any device.**

1. Open <https://sbo3l-marketing.vercel.app/proof>
2. Drag-drop this sample capsule onto the verifier:
   - Right-click → save: <https://b2jk-industry.github.io/SBO3L-ethglobal-openagents-2026/capsule.json>
   - Then drag the file onto the page
3. Watch the WASM verifier run **6 cryptographic checks** in your browser, no network call after the initial page load.

**What you just saw:** a real signed Passport capsule from a research agent's actual decision. The verifier ran the same Rust code (`sbo3l-core::passport`) compiled to WebAssembly. Your browser is the trust anchor — you don't trust SBO3L's server.

**Try tampering:** open DevTools, modify the capsule JSON in any field, drag-drop again. **Result:** strict crypto check fails with a specific error code (e.g. `request_hash_mismatch`).

---

## 🦀 Path 2 — Rust CLI (3 minutes)

**For developers who want the full surface.**

```bash
# 1. Install (~3 minutes on first run, downloads ~150MB)
cargo install sbo3l-cli --version 1.2.0
sbo3l --version
# → sbo3l 1.2.0

# 2. Resolve a real agent's identity from mainnet ENS
sbo3l agent verify-ens sbo3lagent.eth --network mainnet
# → verdict: PASS, 5 records resolved (agent_id, endpoint, policy_hash, audit_root, proof_uri)

# 3. Download + verify a real capsule
curl -s https://b2jk-industry.github.io/SBO3L-ethglobal-openagents-2026/capsule.json > capsule.json
sbo3l passport verify --path capsule.json
# → passport: structural verify: ok
# → passport: crypto verify:    ok (self-contained, no aux required)

# 4. (Optional) Probe all 7 SBO3L Sepolia contracts in one call
sbo3l doctor --extended
# → 6/6 contracts ok (with default PublicNode RPC)
```

**You just verified a complete agent decision chain end-to-end** — ENS identity → policy hash → signed receipt → audit-chain link → 6/6 cryptographic checks.

---

## 🐍 Path 3 — Python (2 minutes)

```bash
# Install + import
pip install sbo3l-sdk
python3 -c "
from sbo3l_sdk import SBO3LClient

# Mock client (no daemon needed)
client = SBO3LClient.local_mock()
result = client.submit({
    'agent_id': 'demo-agent',
    'task_id': 'demo-001',
    'intent': 'pay',
    'amount': '5.00',
    'token': 'USDC',
    'destination': '0xCAFEBABE...',
    'payment_protocol': 'x402',
    'chain': 'sepolia',
    'provider_url': 'https://example.com',
    'expiry': '2099-01-01T00:00:00Z',
    'nonce': 'demo-nonce-001',
    'risk_class': 'low',
})
print('decision:', result.decision)
print('receipt:', result.receipt[:80] + '...')
"
```

For framework integration, see [SDKs and Integrations](SDKs-and-Integrations) — LangChain, CrewAI, LlamaIndex, LangGraph all have native adapters.

---

## ☁️ Path 4 — TypeScript / Node.js (2 minutes)

```bash
npm install @sbo3l/sdk
node -e "
import('@sbo3l/sdk').then(({ SBO3LClient }) => {
  const client = SBO3LClient.local_mock();
  client.submit({
    agent_id: 'demo-agent',
    task_id: 'demo-001',
    intent: 'pay',
    amount: '5.00',
    token: 'USDC',
    destination: '0xCAFEBABE...',
    payment_protocol: 'x402',
    chain: 'sepolia',
    provider_url: 'https://example.com',
    expiry: '2099-01-01T00:00:00Z',
    nonce: 'demo-nonce-001',
    risk_class: 'low',
  }).then(r => console.log('decision:', r.decision));
});
"
```

Anthropic Claude tool-use? `npm install @sbo3l/anthropic` — see [SDKs and Integrations](SDKs-and-Integrations#anthropic-claude-tool-use).

---

## 🎨 Path 5 — Just see the visualizations

| What | Where |
|---|---|
| **30-second cinematic** explaining the policy boundary | <https://sbo3l-marketing.vercel.app> (auto-plays at top) |
| **Mock playground** — edit a policy in your browser, see decisions instantly | <https://sbo3l-marketing.vercel.app/playground> |
| **Live truth table** — what's live, mock, not-yet | <https://sbo3l-marketing.vercel.app/status> |
| **Roadmap** — hackathon vs production vs future | <https://sbo3l-marketing.vercel.app/roadmap> |
| **KH execution log** — last 20 SBO3L→KeeperHub policy-guarded executions | <https://sbo3l-marketing.vercel.app/kh-fleet> |

---

## 🔬 Path 6 — Reproduce the entire submission from a fresh clone

```bash
git clone https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026.git
cd SBO3L-ethglobal-openagents-2026

# Run the full vertical demo (legit allow + prompt-injection deny + tamper detection + no-key proof)
bash demo-scripts/run-openagents-final.sh
# → 13/13 demo gates pass in ~10 seconds

# Run the production-shaped runner
bash demo-scripts/run-production-shaped-mock.sh
# → Tally: 26 real, 0 mock, 1 skipped

# Run the test suite
cargo test --workspace --tests
# → 943/943 passing
```

If you don't have Rust installed: `curl -sSf https://sh.rustup.rs | sh` (the official installer).

---

## ❓ Got stuck?

| Symptom | Try |
|---|---|
| `cargo install` fails with "linker not found" | Install build essentials: `apt-get install build-essential` (Linux) or `xcode-select --install` (Mac) |
| `sbo3l agent verify-ens` returns RPC error | Use a paid RPC: `--rpc-url https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY` (PublicNode rate-limits) |
| WASM verifier shows "idle" forever | Browser cache issue: hard refresh (Cmd+Shift+R / Ctrl+Shift+F5) |
| `pip install sbo3l-sdk` fails on Python < 3.10 | We require Python 3.10+. Use `pyenv` or `conda` to switch versions |
| Want to ask a question | <https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/discussions> |

---

## ➡️ Next steps

You've verified SBO3L works. To actually integrate:

- **[Quick Start](Quick-Start)** — full daemon walkthrough (~5 min)
- **[Architecture](Architecture)** — understand the policy/budget/audit/sign pipeline
- **[CLI Reference](CLI-Reference)** — every subcommand
- **[SDKs and Integrations](SDKs-and-Integrations)** — wire SBO3L into your framework of choice
- **[Concepts](Concepts)** — capsule, audit chain, ENS as trust DNS
- **[Verifiability](Verifiability)** — verify capsules in 3 different ways

---

*This page is the front door. If something on it doesn't work, that's a P0 bug — please file an issue.*
