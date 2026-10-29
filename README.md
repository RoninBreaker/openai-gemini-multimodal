# Multimodal LLM Pipelines across OpenAI Responses API & Google Gemini

Multimodal LLM Pipelines across OpenAI Responses API & Google Gemini — curated by Ronin Breaker (@RoninBreaker) covering openai, gemini, vercel-ai-sdk, ai.

- **Repository**: `RoninBreaker/openai-gemini-multimodal`
- **Skills**: 5 domain-native Agent Skills
- **Stacks**: Python / LLM Evaluation Harness, Schema Grading & CI Quality Gates (1), TypeScript / Google GenAI SDK (`@google/genai`) (1), TypeScript / OpenAI SDK (`openai`) Responses API & Structured Outputs (1), TypeScript / Provider-Agnostic AI Gateway, Circuit Breaker & Cost Guardrails (1), TypeScript / Vercel AI SDK (`ai` — `streamText`, `tool`, `stepCountIs`) (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add RoninBreaker/openai-gemini-multimodal
```

List available skills or install specific skills selectively:

```bash
npx skills add RoninBreaker/openai-gemini-multimodal --list
npx skills add RoninBreaker/openai-gemini-multimodal --skill openai
npx skills add RoninBreaker/openai-gemini-multimodal --skill openai --skill gemini
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`openai`](./skills/openai/SKILL.md) | OpenAI | Frontier Model Providers | TypeScript / OpenAI SDK (`openai`) Responses API & Structured Outputs | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal --skill openai` |
| 2 | [`gemini`](./skills/gemini/SKILL.md) | Gemini | Frontier Model Providers | TypeScript / Google GenAI SDK (`@google/genai`) | [`check-gemini.mjs`](./skills/gemini/scripts/check-gemini.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal --skill gemini` |
| 3 | [`vercel-ai-sdk`](./skills/vercel-ai-sdk/SKILL.md) | Vercel AI SDK | LLM SDKs & Frameworks | TypeScript / Vercel AI SDK (`ai` — `streamText`, `tool`, `stepCountIs`) | [`check-vercel-ai-sdk.mjs`](./skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal --skill vercel-ai-sdk` |
| 4 | [`ai`](./skills/ai/SKILL.md) | AI | AI Engineering Core | TypeScript / Provider-Agnostic AI Gateway, Circuit Breaker & Cost Guardrails | [`check-ai.mjs`](./skills/ai/scripts/check-ai.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal --skill ai` |
| 5 | [`llm`](./skills/llm/SKILL.md) | LLM | AI Engineering Core | Python / LLM Evaluation Harness, Schema Grading & CI Quality Gates | [`check-llm.mjs`](./skills/llm/scripts/check-llm.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal --skill llm` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`openai`](./skills/openai/SKILL.md) | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, refusal detection, data-minimization flags (`store: false`), and request-ID telemetry. | [Architecture](./skills/openai/references/architecture-rules.md) · [Checklist](./skills/openai/references/verification-checklist.md) |
| [`gemini`](./skills/gemini/SKILL.md) | Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enforcement, explicit context caching, token budgeting, and bounded tool loops. | [Architecture](./skills/gemini/references/architecture-rules.md) · [Checklist](./skills/gemini/references/verification-checklist.md) |
| [`vercel-ai-sdk`](./skills/vercel-ai-sdk/SKILL.md) | Production Vercel AI SDK server architecture covering provider-agnostic `streamText` streaming, Zod-validated `tool()` handlers, bounded `stepCountIs` agent loops, abort propagation, and usage telemetry. | [Architecture](./skills/vercel-ai-sdk/references/architecture-rules.md) · [Checklist](./skills/vercel-ai-sdk/references/verification-checklist.md) |
| [`ai`](./skills/ai/SKILL.md) | Production AI engineering architecture covering provider-agnostic model routing, sliding-window circuit breakers, per-tenant tokens and spend budgets, deterministic fallback tiers, and latency telemetry. | [Architecture](./skills/ai/references/architecture-rules.md) · [Checklist](./skills/ai/references/verification-checklist.md) |
| [`llm`](./skills/llm/SKILL.md) | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded citation checks, latency percentile budgets, and fail-closed CI release gates. | [Architecture](./skills/llm/references/architecture-rules.md) · [Checklist](./skills/llm/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
openai-gemini-multimodal/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── openai/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-openai.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/openai/scripts/check-openai.mjs
node skills/openai/scripts/check-openai.mjs --json --cwd .
node skills/openai/scripts/check-openai.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Ronin Breaker. See [LICENSE](./LICENSE).
