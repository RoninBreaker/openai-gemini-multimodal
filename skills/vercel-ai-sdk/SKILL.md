---
name: vercel-ai-sdk
description: "Production Vercel AI SDK server architecture covering provider-agnostic `streamText` streaming, Zod-validated `tool()` handlers, bounded `stepCountIs` agent loops, abort propagation, and usage telemetry."
license: MIT
metadata:
  category: "LLM SDKs & Frameworks"
  version: "2.4.0"
---

# Vercel AI SDK

Production Vercel AI SDK server architecture covering provider-agnostic `streamText` streaming, Zod-validated `tool()` handlers, bounded `stepCountIs` agent loops, abort propagation, and usage telemetry.

## Workspace & Compiler Baseline Check (Step 1)

When this skill is active in an AI coding agent (`Cursor`, `Claude Code`, `Windsurf`, `OpenCode`, `Codex`, or `Cline`), run the bundled `check-vercel-ai-sdk.mjs --json` workspace diagnostic script from the project root as Step 1 before generating, refactoring, or reviewing code:

```console
node .agents/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs --json || node "$HOME/.agents/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs" --json || node "%USERPROFILE%/.agents/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs" --json || node .claude/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs --json || node .cursor/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs --json
```

*(Resolves both project-local installs at `.agents/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs`, `.claude/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs`, `.cursor/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs` and global `-g` installs at `~/.agents/skills/vercel-ai-sdk/`.)*

## When to Use

Apply this skill when working on tasks involving:

- Implementing streaming AI route handlers using the `ai` package (`streamText`, `generateText`, `tool`)
- Bounding multi-step tool-calling loops cleanly with `stopWhen: stepCountIs(n)` and `onStepFinish` telemetry
- Propagating inbound HTTP `request.signal` and `AbortSignal.timeout` deadlines into `streamText` executions
- Validating inbound message arrays and tool `inputSchema` definitions with strict Zod contracts on the server

## Architecture & Implementation Rules

### 1. Strict `streamText` Boundaries, `stepCountIs` Caps & Abort Propagation
- Validate inbound message payloads and cap conversation history length before calling `streamText(...)` so malicious clients cannot smuggle synthetic `system` roles or unbounded message arrays.
- Bound every multi-step tool execution explicitly with `stopWhen: stepCountIs(maxSteps)` and `maxOutputTokens` so looping tool invocations terminate deterministically within budget.
- Combine the inbound HTTP `request.signal` with `AbortSignal.timeout(...)` via `AbortSignal.any(...)` and pass `abortSignal` into `streamText` so client disconnects halt upstream model billing immediately.

### 2. Typed `tool()` Schemas, Provider Abstraction & Deterministic Unit Tests
- Define every AI SDK `tool({ description, inputSchema, execute })` using strict Zod object schemas with bounded ranges and read-only default behavior unless mutations require explicit user confirmation.
- Keep provider factory selection (`@ai-sdk/openai`, `@ai-sdk/anthropic`, `@ai-sdk/google`) isolated in a single server registry module so swapping models never touches route handlers or tool definitions.
- Test `streamText` and `generateText` pipelines offline using `MockLanguageModelV2` from `ai/test` to verify tool execution order, step caps, and error serialization deterministically without live API spend.

### 3. Reference Pattern (`src/ai/vercelStreamHandler.ts`)

```typescript
import { openai } from '@ai-sdk/openai';
import { stepCountIs, streamText, tool, type ModelMessage } from 'ai';
import { z } from 'zod';

const InboundRequestSchema = z.object({
  messages: z
    .array(
      z.object({
        role: z.enum(['user', 'assistant']),
        content: z.string().min(1).max(8000),
      }),
    )
    .min(1)
    .max(24),
});

export interface ServiceStatusLookup {
  getComponentHealth(serviceName: string): Promise<{
    readonly service: string;
    readonly status: 'healthy' | 'degraded' | 'outage';
    readonly errorRatePct: number;
  }>;
}

export interface StreamAuditLogger {
  recordCompletion(entry: {
    readonly stepCount: number;
    readonly inputTokens: number;
    readonly outputTokens: number;
    readonly finishReason: string;
  }): void;
}

export function createOpsStreamHandler(
  statusLookup: ServiceStatusLookup,
  auditLogger: StreamAuditLogger,
  modelId = 'gpt-4.1-mini',
) {
  return async function handlePost(request: Request): Promise<Response> {
    const body: unknown = await request.json().catch(() => null);
    const parsed = InboundRequestSchema.safeParse(body);
    if (!parsed.success) {
      return Response.json(
        { error: 'Invalid chat payload', issues: parsed.error.issues.length },
        { status: 400 },
      );
    }

    const sanitizedMessages: ModelMessage[] = parsed.data.messages.map((m) => ({
      role: m.role,
      content: m.content,
    }));

    const deadlineSignal = AbortSignal.any([
      request.signal,
      AbortSignal.timeout(25_000),
    ]);

    const result = streamText({
      model: openai(modelId),
      system:
        'You are an infrastructure diagnostics assistant. Answer strictly using verified service health tool outputs.',
      messages: sanitizedMessages,
      maxOutputTokens: 1024,
      abortSignal: deadlineSignal,
      stopWhen: stepCountIs(4),
      tools: {
        inspectServiceHealth: tool({
          description: 'Fetch live operational health and error rate for an internal service by slug.',
          inputSchema: z.object({
            serviceName: z.string().regex(/^[a-z0-9-]+$/).max(64),
          }),
          execute: async ({ serviceName }) => {
            return await statusLookup.getComponentHealth(serviceName);
          },
        }),
      },
      onFinish: ({ steps, totalUsage, finishReason }) => {
        auditLogger.recordCompletion({
          stepCount: steps.length,
          inputTokens: totalUsage.inputTokens ?? 0,
          outputTokens: totalUsage.outputTokens ?? 0,
          finishReason,
        });
      },
    });

    return result.toUIMessageStreamResponse({
      onError: () => 'Upstream diagnostics stream failed; retry shortly.',
    });
  };
}
```

## Vercel AI SDK Workspace & Architecture Baseline Check (Baseline CLI)

When implementing, refactoring, or auditing Vercel AI SDK modules, use the bundled read-only workspace inspector to inspect `package.json`, `tsconfig.json`, target `*.ts, *.tsx` files, and Vercel AI SDK architectural gates (`inboundRoleAllowlistZodSchema`, `streamTextStepCountAndComposedAbort`, `typedToolSchemaAndMaskedStreamError`, `noClientSystemRolePassThroughHygiene`) before modifying files:

```console
node .agents/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs --json
```

*(If loaded from `.cursor/skills/vercel-ai-sdk` or `.claude/skills/vercel-ai-sdk`, run the corresponding `scripts/check-vercel-ai-sdk.mjs` path from the workspace root.)*

| Flag | Description |
| :--- | :--- |
| `--json` | Emit structured JSON workspace diagnostics (`vercelAiSdkPackagesReady`, `targetFilesFound`, `inboundRoleAllowlistZodSchema`, `streamTextStepCountAndComposedAbort`, `typedToolSchemaAndMaskedStreamError`, `noClientSystemRolePassThroughHygiene`, `strictPassed`, `recommendations`) |
| `--strict` | Exit with code 1 if `vercelAiSdkPackagesReady`, `targetFilesFound`, `inboundRoleAllowlistZodSchema`, `streamTextStepCountAndComposedAbort`, `typedToolSchemaAndMaskedStreamError`, or `noClientSystemRolePassThroughHygiene` fail (supported alone or combined with `--json` / `--schema`) |
| `--schema` | Print resolved Vercel AI SDK manifest inventory, matched files per gate, and anti-pattern diagnostics |
| `--cwd <dir>` | Inspect a target workspace directory instead of the current working directory |

## Implementation Workflow

1. Inspect Vercel AI SDK `streamText` handlers, Zod `inputSchema` tool contracts, `stepCountIs` limits, and `AbortSignal` wiring before editing. Run `node .agents/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs --json` from the workspace root to inspect active workspace baseline settings in one read-only pass.
2. Implement composable changes following `references/architecture-rules.md`.
3. Add or update deterministic tests covering nominal paths, boundary conditions, and failure states.
4. Verify workspace baseline invariants with `node .agents/skills/vercel-ai-sdk/scripts/check-vercel-ai-sdk.mjs --strict` and walk through `references/verification-checklist.md` before finalizing.

## Additional References

- [Architecture Rules](./references/architecture-rules.md)
- [Verification Checklist](./references/verification-checklist.md)
