# SDKs and Integrations

SBO3L ships native SDKs for **TypeScript** and **Python**, plus 14+ framework adapters across both ecosystems.

## SDKs

### TypeScript

```bash
npm install @sbo3l/sdk@1.2.0
```

```typescript
import { SBO3LClient } from '@sbo3l/sdk';

const client = new SBO3LClient({ baseUrl: 'http://127.0.0.1:8730' });

const capsule = await client.submitPaymentRequest({
  agent_id: 'research-agent-01',
  task_id: 'task-001',
  intent: 'purchase_api_call',
  amount: { value: '10.00', currency: 'USD' },
  // ...
});

if (capsule.decision === 'allow') {
  console.log('Approved. Capsule:', capsule);
} else {
  console.log('Denied:', capsule.deny_code);
}
```

Source: [`sdks/typescript/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/sdks/typescript). Full TypeScript types from `@sbo3l/sdk/types`.

### Python

```bash
pip install sbo3l-sdk==1.2.0
```

```python
from sbo3l_sdk import SBO3LClient

client = SBO3LClient(base_url='http://127.0.0.1:8730')

capsule = client.submit_payment_request({
    'agent_id': 'research-agent-01',
    'task_id': 'task-001',
    'intent': 'purchase_api_call',
    'amount': {'value': '10.00', 'currency': 'USD'},
    # ...
})

if capsule['decision'] == 'allow':
    print(f'Approved: {capsule}')
else:
    print(f'Denied: {capsule["deny_code"]}')
```

Source: [`sdks/python/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/sdks/python). MyPy --strict typed.

## Framework integrations

Every major agent framework has a per-package SBO3L integration that wraps the framework's native action mechanism with SBO3L's policy boundary. **No agent code change needed** — drop in the integration, configure once, every action passes through SBO3L.

### TypeScript (npm `@sbo3l/*` scope)

| Package | Framework |
|---|---|
| `@sbo3l/langchain` | LangChain.js |
| `@sbo3l/autogen` | AutoGen TS |
| `@sbo3l/elizaos` | ElizaOS |
| `@sbo3l/vercel-ai` | Vercel AI SDK |
| `@sbo3l/anthropic` | Anthropic SDK direct |
| `@sbo3l/anthropic-computer-use` | Anthropic Computer Use |
| `@sbo3l/openai-assistants` | OpenAI Assistants API |
| `@sbo3l/mastra` | Mastra |
| `@sbo3l/vellum` | Vellum |
| `@sbo3l/langflow` | Langflow |
| `@sbo3l/inngest` | Inngest workflows |
| `@sbo3l/marketplace` | Marketplace adopt/verify CLI lib |
| `@sbo3l/design-tokens` | Brand tokens |

### Python (PyPI `sbo3l-*` prefix)

| Package | Framework |
|---|---|
| `sbo3l-langchain` | LangChain Python |
| `sbo3l-crewai` | CrewAI |
| `sbo3l-llamaindex` | LlamaIndex |
| `sbo3l-langgraph` | LangGraph |
| `sbo3l-agno` | Agno |
| `sbo3l-pydantic-ai` | Pydantic AI |

Plus 8 more newer adapters (Letta, AutoGPT, BabyAGI, SuperAGI, Cohere, Together, Perplexity, ...) — see the [latest cascade](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/pulls?q=is%3Apr+is%3Amerged+adapter) for the full list.

### Example: LangChain Python

```python
from langchain.agents import AgentExecutor
from sbo3l_langchain import SBO3LCallbackHandler

handler = SBO3LCallbackHandler(
    daemon_url='http://127.0.0.1:8730',
    agent_id='my-research-agent',
    policy_path='./policy.yaml',
)

executor = AgentExecutor(
    agent=...,
    tools=[...],
    callbacks=[handler],  # ← SBO3L policy gate
)

result = executor.invoke({'input': 'Find the cheapest flight to NYC'})
# Every tool call passes through SBO3L; capsules emitted to ./capsules/
```

Each tool invocation is rendered as an APRP, sent to the SBO3L daemon, and only proceeds if the policy boundary approves. Denies surface as a callback event your agent can react to.

### Example: Vercel AI SDK

```typescript
import { generateText } from 'ai';
import { createSbo3lTool } from '@sbo3l/vercel-ai';

const sbo3lTool = createSbo3lTool({
  daemonUrl: 'http://127.0.0.1:8730',
  agentId: 'my-shopping-agent',
});

const result = await generateText({
  model: anthropic('claude-3-5-sonnet'),
  tools: { sbo3l: sbo3lTool },
  prompt: 'Buy me a coffee with my limited budget',
});
```

## Framework demos

Working end-to-end demos in [`examples/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/examples):

- `examples/langchain-py/` — LangChain Python research agent
- `examples/langchain-ts/` — LangChain TypeScript variant
- `examples/autogen/` — AutoGen multi-agent group with shared policy
- `examples/crewai/` — CrewAI research crew
- `examples/elizaos/` — ElizaOS agent character
- `examples/llamaindex/` — LlamaIndex agent
- `examples/vercel-ai/` — Next.js + Vercel AI demo
- `examples/langgraph/` — LangGraph stateful workflow
- `examples/uniswap-agent-{ts,py}/` — Uniswap swap agent

## CI plugins (capsule-verify in your pipeline)

Verify capsules emitted in CI from any pipeline:

- **GitHub Actions:** see `.github/workflows/regression-on-main.yml` — uses `sbo3l verify-audit` on the daemon's audit log post-each-test
- **GitLab CI:** plugin shipped in [`packages/ci-gitlab/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/packages/ci-gitlab)
- **CircleCI:** orb in [`packages/ci-circleci/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/packages/ci-circleci)
- **Jenkins:** shared library in [`packages/ci-jenkins/`](https://github.com/B2JK-Industry/SBO3L-ethglobal-openagents-2026/tree/main/packages/ci-jenkins)

## Rust direct

For Rust services that want SBO3L without HTTP round-trips:

```toml
[dependencies]
sbo3l-core = "1.2.0"
sbo3l-policy = "1.2.0"
```

```rust
use sbo3l_core::aprp::PaymentRequest;
use sbo3l_policy::engine::PolicyEngine;

let request: PaymentRequest = serde_json::from_str(json_body)?;
let engine = PolicyEngine::from_yaml_file("./policy.yaml")?;
let decision = engine.evaluate(&request)?;
```

## See also

- [Quick Start](Quick-Start) — install + first command
- [Architecture](Architecture) — the 9-crate Rust workspace
- [CLI Reference](CLI-Reference) — `sbo3l` command-line tool
