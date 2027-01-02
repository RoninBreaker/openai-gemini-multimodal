# Openai Gemini Multimodal

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-RoninBreaker%2Fopenai-gemini-multimodal-0A66C2?logo=github)](https://skills.sh/RoninBreaker/openai-gemini-multimodal)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/RoninBreaker/openai-gemini-multimodal)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/RoninBreaker/openai-gemini-multimodal)

Production-ready AI coding agent skills for **Openai Gemini Multimodal** (`openai`, `gemini`, `vercel-ai-sdk`, `ai`, `llm`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add RoninBreaker/openai-gemini-multimodal@openai -y && node .agents/skills/openai/scripts/check-openai.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add RoninBreaker/openai-gemini-multimodal -y && node .agents/skills/openai/scripts/check-openai.mjs --json
npx -y skills add RoninBreaker/openai-gemini-multimodal --skill openai --skill gemini -y && node .agents/skills/openai/scripts/check-openai.mjs --json
```

## Included Skills (5)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`openai`](./skills/openai/SKILL.md)** | Frontier Model Providers | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx -y skills add RoninBreaker/openai-gemini-multimodal@openai -y && node .agents/skills/openai/scripts/check-openai.mjs --json` | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, r... |
| 2 | **[`gemini`](./skills/gemini/SKILL.md)** | Frontier Model Providers | [`check-gemini.mjs`](./skills/gemini/scripts/check-gemini.mjs) | `npx -y skills add RoninBreaker/openai-gemini-multimodal@gemini -y && node .agents/skills/gemini/scripts/check-gemini.mjs --json` | Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enfor... |
| 3 | **[`vercel-ai-sdk`](./skills/vercel-ai-sdk/SKILL.md)** | LLM SDKs & Frameworks | [`check-vercel-ai-sdk.mjs`](./skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs) | `npx -y skills add RoninBreaker/openai-gemini-multimodal@vercel-ai-sdk -y && node .agents/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs --json` | Production Vercel AI SDK server architecture covering provider-agnostic `streamText` streaming, Zod-validated `tool... |
| 4 | **[`ai`](./skills/ai/SKILL.md)** | AI Engineering Core | [`check-ai.mjs`](./skills/ai/scripts/check-ai.mjs) | `npx -y skills add RoninBreaker/openai-gemini-multimodal@ai -y && node .agents/skills/ai/scripts/check-ai.mjs --json` | Production AI engineering architecture covering provider-agnostic model routing, sliding-window circuit breakers, p... |
| 5 | **[`llm`](./skills/llm/SKILL.md)** | AI Engineering Core | [`check-llm.mjs`](./skills/llm/scripts/check-llm.mjs) | `npx -y skills add RoninBreaker/openai-gemini-multimodal@llm -y && node .agents/skills/llm/scripts/check-llm.mjs --json` | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/openai/scripts/check-openai.mjs --json
node skills/openai/scripts/check-openai.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
