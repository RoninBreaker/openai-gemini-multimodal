# Openai Gemini Multimodal

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-RoninBreaker%2Fopenai-gemini-multimodal-0A66C2?logo=github)](https://skills.sh/RoninBreaker/openai-gemini-multimodal)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/RoninBreaker/openai-gemini-multimodal)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/RoninBreaker/openai-gemini-multimodal)

Production-ready AI coding agent skills for **Openai Gemini Multimodal** (`openai`, `gemini`, `vercel-ai-sdk`, `ai`, `llm`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install

Install any individual skill with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add RoninBreaker/openai-gemini-multimodal@openai
```

Or install the complete repository pack:

```bash
npx skills add RoninBreaker/openai-gemini-multimodal
npx skills add RoninBreaker/openai-gemini-multimodal --skill openai --skill gemini
```

## Included Skills (5)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`openai`](./skills/openai/SKILL.md)** | Frontier Model Providers | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal@openai` | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, r... |
| 2 | **[`gemini`](./skills/gemini/SKILL.md)** | Frontier Model Providers | [`check-gemini.mjs`](./skills/gemini/scripts/check-gemini.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal@gemini` | Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enfor... |
| 3 | **[`vercel-ai-sdk`](./skills/vercel-ai-sdk/SKILL.md)** | LLM SDKs & Frameworks | [`check-vercel-ai-sdk.mjs`](./skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal@vercel-ai-sdk` | Production Vercel AI SDK server architecture covering provider-agnostic `streamText` streaming, Zod-validated `tool... |
| 4 | **[`ai`](./skills/ai/SKILL.md)** | AI Engineering Core | [`check-ai.mjs`](./skills/ai/scripts/check-ai.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal@ai` | Production AI engineering architecture covering provider-agnostic model routing, sliding-window circuit breakers, p... |
| 5 | **[`llm`](./skills/llm/SKILL.md)** | AI Engineering Core | [`check-llm.mjs`](./skills/llm/scripts/check-llm.mjs) | `npx skills add RoninBreaker/openai-gemini-multimodal@llm` | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/openai/scripts/check-openai.mjs --json
node skills/openai/scripts/check-openai.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
