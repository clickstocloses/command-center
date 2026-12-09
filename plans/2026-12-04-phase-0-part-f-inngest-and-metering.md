# Phase 0 Part F: Inngest Jobs and AI Usage Metering Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Background jobs run through Inngest, every Anthropic call goes through one metered wrapper that records tokens and cost to `usage_events` and enforces each client's monthly budget (alert at 80%, hard stop at 100%), and both are wired to Vercel. Ends with a test job Tom can trigger and watch, and one metered AI call against a tiny prompt.

**Architecture:** Three small modules. `src/config/model-prices.ts` is the one file with prices (PRD section 8). `src/lib/usage/` sums this month's spend per client and decides ok / alert / stopped. `src/lib/anthropic/client.ts` is the only place that talks to Claude: budget check before, usage row after, with the model call injectable so unit tests never hit the API. `src/inngest/` holds the client and functions; `/api/inngest` serves them. Two Inngest functions prove the loop: a test job (no AI) and an AI smoke test (one metered call). The admin dashboard gets a "System checks" panel to trigger them and a spend column per client.

**Tech Stack:** Next.js 16 App Router, `inngest` 4.x (`inngest-cli` via npx for the local dev server), `@anthropic-ai/sdk` 1.x, Supabase (existing `usage_events`, `audit_log`, `clients` tables, no migration), Vitest.

**Status:** Draft, waiting for Tom's go-ahead on the list below.

---

## Needs Tom first

1. **Two npm packages:** `inngest` (background jobs SDK) and `@anthropic-ai/sdk` (the official Claude SDK). No new dev dependencies; the Inngest dev server runs through `npx`.
2. **An Inngest account** (free Hobby tier is enough for Phase 0) at https://app.inngest.com. Task 8 installs Inngest's Vercel integration, which writes `INNGEST_SIGNING_KEY` and `INNGEST_EVENT_KEY` into the Vercel project and syncs the app on every production deploy.
3. **A fresh Anthropic API key.** The old one was exposed and must be rotated first (open item since Part D). Tom creates the new key in the Anthropic Console, pastes it into `.env.local` as `ANTHROPIC_API_KEY`, and Claude adds it to Vercel from stdin (never from a file). Vercel stores it write-only.
4. **Money:** the AI smoke test makes one real Claude call on `claude-haiku-5-5` with about 40 input and 30 output tokens. That is well under a cent per click. Nothing else in this plan spends money. Claude asks before the first real call (Task 5 Step 6) and before the production one (Task 8).
5. **No HighLevel writes.** The hourly token refresh job (Task 4) only renews OAuth tokens, which the app already does on demand. Nothing is sent to or changed in a sub-account.

## Decisions

- **Budgets are per calendar month in UTC.** `usage_events.created_at >= first of this month 00:00 UTC` is "this month". Simple, matches the PRD's "month resets", and no client timezone math. Written up in `docs/decisions/2026-12-04-usage-metering.md`.
- **The alert fires once per client per month.** The first `recordUsage` that lands at or above the alert threshold writes one `usage.alert` audit row and logs loudly. Email and Slack delivery is PRD open question 5 and is not built here; the admin dashboard banner (Task 7) is the visible alert for now.
- **The hard stop is checked before every call, not estimated.** A call that starts under 100% is allowed to finish and is recorded even if it pushes the client over, which matches the PRD's "a run already in progress finishes its current step and then stops". The owner's one-run override is a parameter on the wrapper (`override: true`); the UI for it comes with the first real generator.
- **Prices live in `src/config/model-prices.ts`** with three named tiers: `cheap` (`claude-haiku-5-5`), `standard` (`claude-sonnet-5-5`), `best` (`claude-opus-5-5`). Development and smoke tests use `cheap` (CLAUDE.md "use the cheapest model that works"). Cache prices for Haiku are derived from Anthropic's usual ratios and marked for Tom to confirm against https://claude.com/pricing.
- **No streaming, no thinking configuration, no fallbacks yet.** Current models think adaptively by default, so the wrapper sends no `thinking` field. Streaming and the server-side refusal fallback come with the first long generator, not with a smoke test.
- **Production only on Inngest.** Vercel preview deployments are protected, and Inngest needs a "Protection Bypass for Automation" secret to reach them. That is a later convenience; Phase 0 syncs production only.
- **Local development runs two terminals:** `npm run up` (Supabase and Next.js) and `npm run inngest` (the Inngest dev server at http://localhost:8288). The SDK talks to the dev server automatically when no signing key is set.

## File structure

```
src/config/model-prices.ts                 prices per model, costUsd()           (create)
src/config/model-prices.test.ts                                                   (create)
src/lib/usage/budget.ts                    evaluateBudget, getBudgetStatus, assertBudgetAllows, BudgetExceededError (create)
src/lib/usage/budget.test.ts                                                      (create)
src/lib/usage/record.ts                    recordUsage + once-a-month alert        (create)
src/lib/anthropic/client.ts                createMessage, the only Claude caller  (create)
src/lib/anthropic/client.test.ts                                                  (create)
src/inngest/client.ts                      new Inngest({ id: "command-center" })   (create)
src/inngest/events.ts                      event names                             (create)
src/inngest/functions/test-job.ts          two audit rows with a pause            (create)
src/inngest/functions/ai-smoke-test.ts     one metered Claude call                 (create)
src/inngest/functions/refresh-tokens.ts    hourly HighLevel token renewal          (create)
src/inngest/functions/index.ts             the list the serve route exposes        (create)
src/app/api/inngest/route.ts               serve()                                 (create)
src/app/(admin)/admin/(protected)/actions.ts   runTestJobAction, runAiSmokeTestAction (create)
src/app/(admin)/admin/(protected)/SystemChecks.tsx  panel with the two buttons      (create)
src/app/(admin)/admin/(protected)/page.tsx     spend column, alert banner, panel    (modify)
package.json                               deps + "inngest" script                 (modify)
.env.example                               comments only                           (modify)
docs/decisions/2026-12-04-usage-metering.md                                       (create)
CLAUDE.md                                  Current status, scripts                 (modify, Task 9)
```

---

## Task 1: Install the packages and the dev script

**Files:** `package.json`, `.env.example`

- [ ] **Step 1: Ask Tom** for the yes on the two packages (Needs Tom first, item 1). Stop here until he says go.

- [ ] **Step 2: Install.**

```bash
npm install inngest @anthropic-ai/sdk
```

Expected: `package.json` dependencies gain `"inngest": "^4.27.0"` and `"@anthropic-ai/sdk": "^1.17.0"` (or newer patch versions).

- [ ] **Step 3: Add the dev-server script** to `package.json` `scripts`, after `"test:rls"`:

```json
"inngest": "npx --ignore-scripts=false inngest-cli@latest dev -u http://localhost:3000/api/inngest"
```

- [ ] **Step 4: Annotate `.env.example`.** Replace the three Part F lines with:

```
# Part F: background jobs and AI
# Locally leave the two Inngest keys empty: the SDK then talks to the dev server from `npm run inngest`.
# In Vercel the Inngest integration sets both. ANTHROPIC_API_KEY is the rotated key, server only.
INNGEST_EVENT_KEY=
INNGEST_SIGNING_KEY=
ANTHROPIC_API_KEY=              # server only
```

- [ ] **Step 5: Check and commit.**

```bash
npm run check
git add package.json package-lock.json .env.example
git commit -m "Add Inngest and the Anthropic SDK, plus the Inngest dev-server script"
```

**Tom can test by:** nothing yet.

---

## Task 2: Model prices and the cost function

**Files:**
- Create: `src/config/model-prices.ts`
- Test: `src/config/model-prices.test.ts`

- [ ] **Step 1: Write the failing test.**

```ts
// src/config/model-prices.test.ts
import { describe, expect, it } from "vitest";
import { MODELS, MODEL_PRICES, costUsd } from "./model-prices";

describe("costUsd", () => {
  it("prices a small Haiku call", () => {
    const cost = costUsd(MODELS.cheap, { inputTokens: 1000, outputTokens: 500, cacheWriteTokens: 0, cacheReadTokens: 0 });
    // 1000 * 0.10 / 1M + 500 * 0.50 / 1M
    expect(cost).toBe(0.00035);
  });

  it("prices a million Opus input tokens at the list price", () => {
    const cost = costUsd(MODELS.best, { inputTokens: 1_000_000, outputTokens: 0, cacheWriteTokens: 0, cacheReadTokens: 0 });
    expect(cost).toBe(MODEL_PRICES[MODELS.best].inputPerMillion);
  });

  it("charges cache reads at the cache rate, not the input rate", () => {
    const cached = costUsd(MODELS.standard, { inputTokens: 0, outputTokens: 0, cacheWriteTokens: 0, cacheReadTokens: 1_000_000 });
    expect(cached).toBe(MODEL_PRICES[MODELS.standard].cacheReadPerMillion);
    expect(cached).toBeLessThan(MODEL_PRICES[MODELS.standard].inputPerMillion);
  });

  it("rounds to the six decimals usage_events stores", () => {
    const cost = costUsd(MODELS.cheap, { inputTokens: 1, outputTokens: 0, cacheWriteTokens: 0, cacheReadTokens: 0 });
    expect(cost).toBe(0);
  });

  it("refuses a model with no price", () => {
    expect(() => costUsd("claude-unknown", { inputTokens: 1, outputTokens: 1, cacheWriteTokens: 0, cacheReadTokens: 0 })).toThrow(/No price/);
  });
});
```

- [ ] **Step 2: Run it to see it fail.**

```bash
npx vitest run src/config/model-prices.test.ts
```

Expected: FAIL, cannot find module `./model-prices`.

- [ ] **Step 3: Write the config.**

```ts
// src/config/model-prices.ts
/**
 * US dollars per million tokens. This is the one file Tom updates when Anthropic
 * changes prices (PRD section 8). Source: https://claude.com/pricing, read 2026-12-04.
 * Cache write is 1.25x input and cache read is 0.1x input unless the page says otherwise;
 * the Haiku cache rates below follow that ratio and should be confirmed.
 */
export type ModelPrice = {
  inputPerMillion: number;
  outputPerMillion: number;
  cacheWritePerMillion: number;
  cacheReadPerMillion: number;
};

export const MODELS = {
  cheap: "claude-haiku-5-5",
  standard: "claude-sonnet-5-5",
  best: "claude-opus-5-5",
} as const;

export type ModelId = (typeof MODELS)[keyof typeof MODELS];

export const MODEL_PRICES: Record<ModelId, ModelPrice> = {
  "claude-haiku-5-5": { inputPerMillion: 0.1, outputPerMillion: 0.5, cacheWritePerMillion: 0.125, cacheReadPerMillion: 0.01 },
  "claude-sonnet-5-5": { inputPerMillion: 2, outputPerMillion: 10, cacheWritePerMillion: 2.5, cacheReadPerMillion: 0.1 },
  "claude-opus-5-5": { inputPerMillion: 4, outputPerMillion: 20, cacheWritePerMillion: 5, cacheReadPerMillion: 0.2 },
};

export type TokenUsage = {
  inputTokens: number;
  outputTokens: number;
  cacheWriteTokens: number;
  cacheReadTokens: number;
};

/** What one call cost, rounded to the six decimals `usage_events.cost_usd` stores. */
export function costUsd(model: string, usage: TokenUsage): number {
  const price = MODEL_PRICES[model as ModelId];
  if (!price) throw new Error(`No price for model ${model}. Add it to src/config/model-prices.ts.`);

  const dollars =
    (usage.inputTokens * price.inputPerMillion +
      usage.outputTokens * price.outputPerMillion +
      usage.cacheWriteTokens * price.cacheWritePerMillion +
      usage.cacheReadTokens * price.cacheReadPerMillion) /
    1_000_000;

  return Math.round(dollars * 1_000_000) / 1_000_000;
}
```

- [ ] **Step 4: Run the test again.** Expected: 5 passed.

- [ ] **Step 5: Commit.**

```bash
git add src/config/model-prices.ts src/config/model-prices.test.ts
git commit -m "Add model prices and the cost function"
```

**Tom can test by:** `npx vitest run src/config` shows 5 green tests.

---

## Task 3: Budget status and usage recording

**Files:**
- Create: `src/lib/usage/budget.ts`, `src/lib/usage/record.ts`
- Test: `src/lib/usage/budget.test.ts`

- [ ] **Step 1: Write the failing test for the pure decision.**

```ts
// src/lib/usage/budget.test.ts
import { describe, expect, it } from "vitest";
import { evaluateBudget, monthStart } from "./budget";

const thresholds = { alertThreshold: 0.8, hardStopThreshold: 1 };

describe("evaluateBudget", () => {
  it("is ok below the alert line", () => {
    expect(evaluateBudget({ budgetUsd: 50, spentUsd: 10, ...thresholds })).toEqual({ fraction: 0.2, state: "ok" });
  });

  it("alerts at exactly the alert threshold", () => {
    expect(evaluateBudget({ budgetUsd: 50, spentUsd: 40, ...thresholds }).state).toBe("alert");
  });

  it("stops at the hard stop", () => {
    expect(evaluateBudget({ budgetUsd: 50, spentUsd: 50, ...thresholds }).state).toBe("stopped");
    expect(evaluateBudget({ budgetUsd: 50, spentUsd: 61, ...thresholds }).state).toBe("stopped");
  });

  it("treats a zero budget as stopped", () => {
    expect(evaluateBudget({ budgetUsd: 0, spentUsd: 0, ...thresholds }).state).toBe("stopped");
  });

  it("honours a custom hard stop below 100%", () => {
    expect(evaluateBudget({ budgetUsd: 100, spentUsd: 90, alertThreshold: 0.5, hardStopThreshold: 0.9 }).state).toBe("stopped");
  });
});

describe("monthStart", () => {
  it("is the first of the month at midnight UTC", () => {
    expect(monthStart(new Date("2026-12-04T17:30:00Z"))).toBe("2026-12-01T00:00:00.000Z");
    expect(monthStart(new Date("2026-12-31T23:59:59Z"))).toBe("2026-12-01T00:00:00.000Z");
  });
});
```

- [ ] **Step 2: Run it to see it fail.**

```bash
npx vitest run src/lib/usage/budget.test.ts
```

Expected: FAIL, cannot find module `./budget`.

- [ ] **Step 3: Write budget.ts.**

```ts
// src/lib/usage/budget.ts
import { createSecretSupabase } from "@/lib/supabase/server";

export type BudgetInputs = {
  budgetUsd: number;
  spentUsd: number;
  alertThreshold: number;
  hardStopThreshold: number;
};

export type BudgetState = "ok" | "alert" | "stopped";

export type BudgetStatus = BudgetInputs & {
  fraction: number;
  state: BudgetState;
  monthStart: string;
};

/** Pure. Where a client stands against its monthly budget. A zero budget stops at once. */
export function evaluateBudget(inputs: BudgetInputs): { fraction: number; state: BudgetState } {
  const fraction = inputs.budgetUsd <= 0 ? 1 : inputs.spentUsd / inputs.budgetUsd;
  if (fraction >= inputs.hardStopThreshold) return { fraction, state: "stopped" };
  if (fraction >= inputs.alertThreshold) return { fraction, state: "alert" };
  return { fraction, state: "ok" };
}

/** Budgets reset on the first of the month, UTC. See docs/decisions/2026-12-04-usage-metering.md. */
export function monthStart(now: Date = new Date()): string {
  return new Date(Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), 1)).toISOString();
}

export class BudgetExceededError extends Error {
  constructor(public readonly status: BudgetStatus) {
    super(`Monthly AI budget reached: $${status.spentUsd.toFixed(2)} of $${status.budgetUsd.toFixed(2)}.`);
    this.name = "BudgetExceededError";
  }
}

/** Reads the client's budget and sums this month's usage_events. Server only. */
export async function getBudgetStatus(clientId: string, now: Date = new Date()): Promise<BudgetStatus> {
  const supabase = createSecretSupabase();
  const since = monthStart(now);

  const { data: client, error } = await supabase
    .from("clients")
    .select("monthly_budget_usd, alert_threshold, hard_stop_threshold")
    .eq("id", clientId)
    .single();
  if (error || !client) throw new Error(`Could not load the budget for client ${clientId}: ${error?.message}`);

  const { data: rows, error: usageError } = await supabase
    .from("usage_events")
    .select("cost_usd")
    .eq("client_id", clientId)
    .gte("created_at", since);
  if (usageError) throw new Error(`Could not sum usage for client ${clientId}: ${usageError.message}`);

  const inputs: BudgetInputs = {
    budgetUsd: Number(client.monthly_budget_usd),
    spentUsd: (rows ?? []).reduce((sum, row) => sum + Number(row.cost_usd), 0),
    alertThreshold: Number(client.alert_threshold),
    hardStopThreshold: Number(client.hard_stop_threshold),
  };
  return { ...inputs, ...evaluateBudget(inputs), monthStart: since };
}

/**
 * Runs before every AI call. Throws BudgetExceededError at the hard stop unless
 * `override` is set, which is the owner's one-run escape hatch from PRD section 8.
 */
export async function assertBudgetAllows(clientId: string, options: { override?: boolean } = {}): Promise<BudgetStatus> {
  const status = await getBudgetStatus(clientId);
  if (status.state === "stopped" && !options.override) throw new BudgetExceededError(status);
  return status;
}
```

- [ ] **Step 4: Run the test.** Expected: 7 passed.

- [ ] **Step 5: Write record.ts.** No unit test here: it is two inserts and a select, covered end to end in Task 5.

```ts
// src/lib/usage/record.ts
import { costUsd, type TokenUsage } from "@/config/model-prices";
import { writeAuditLog } from "@/lib/audit/log";
import { createSecretSupabase } from "@/lib/supabase/server";
import { getBudgetStatus } from "./budget";

export type UsageRecord = {
  clientId: string | null;
  runId?: string | null;
  stepKey?: string | null;
  purpose: string;
  model: string;
  usage: TokenUsage;
};

/** Appends one usage_events row and returns what the call cost. Raises the alert the first time a client crosses it in a month. */
export async function recordUsage(record: UsageRecord): Promise<number> {
  const cost = costUsd(record.model, record.usage);

  const { error } = await createSecretSupabase().from("usage_events").insert({
    client_id: record.clientId,
    run_id: record.runId ?? null,
    step_key: record.stepKey ?? null,
    purpose: record.purpose,
    model: record.model,
    input_tokens: record.usage.inputTokens,
    output_tokens: record.usage.outputTokens,
    cache_write_tokens: record.usage.cacheWriteTokens,
    cache_read_tokens: record.usage.cacheReadTokens,
    cost_usd: cost,
  });
  if (error) throw new Error(`Could not record usage: ${error.message}`);

  if (record.clientId) await raiseAlertIfCrossed(record.clientId);
  return cost;
}

async function raiseAlertIfCrossed(clientId: string): Promise<void> {
  const status = await getBudgetStatus(clientId);
  if (status.state === "ok") return;

  const { data: existing } = await createSecretSupabase()
    .from("audit_log")
    .select("id")
    .eq("client_id", clientId)
    .eq("action", "usage.alert")
    .gte("created_at", status.monthStart)
    .limit(1);
  if (existing && existing.length > 0) return;

  // Email and Slack delivery is PRD open question 5. For now: the log, the audit trail and the admin banner.
  console.error(`usage alert: client ${clientId} is at ${(status.fraction * 100).toFixed(0)}% of its monthly AI budget`);
  await writeAuditLog({
    actorType: "system",
    clientId,
    action: "usage.alert",
    after: { spent_usd: status.spentUsd, budget_usd: status.budgetUsd, fraction: status.fraction, state: status.state },
  });
}
```

- [ ] **Step 6: Check and commit.**

```bash
npm run check
git add src/lib/usage
git commit -m "Add monthly budget status, the hard stop and usage recording"
```

**Tom can test by:** `npx vitest run src/lib/usage` shows 7 green tests.

---

## Task 4: The metered Anthropic client

**Files:**
- Create: `src/lib/anthropic/client.ts`
- Test: `src/lib/anthropic/client.test.ts`

- [ ] **Step 1: Write the failing test.** The model call, the budget check and the recorder are all fakes, so this never touches the API or the database.

```ts
// src/lib/anthropic/client.test.ts
import { describe, expect, it, vi } from "vitest";
import type Anthropic from "@anthropic-ai/sdk";
import { BudgetExceededError, type BudgetStatus } from "@/lib/usage/budget";
import { makeCreateMessage, textFrom, usageFromResponse } from "./client";

const okStatus: BudgetStatus = {
  budgetUsd: 50, spentUsd: 1, alertThreshold: 0.8, hardStopThreshold: 1, fraction: 0.02, state: "ok", monthStart: "2026-12-01T00:00:00.000Z",
};
const stoppedStatus: BudgetStatus = { ...okStatus, spentUsd: 50, fraction: 1, state: "stopped" };

function fakeResponse(text: string): Anthropic.Message {
  return {
    id: "msg_test",
    type: "message",
    role: "assistant",
    model: "claude-haiku-5-5",
    content: [{ type: "text", text, citations: null }],
    stop_reason: "end_turn",
    stop_sequence: null,
    usage: { input_tokens: 40, output_tokens: 12, cache_creation_input_tokens: null, cache_read_input_tokens: 8 },
  } as unknown as Anthropic.Message;
}

const call = {
  clientId: "client_1",
  purpose: "unit_test",
  model: "claude-haiku-5-5",
  maxTokens: 100,
  messages: [{ role: "user" as const, content: "hi" }],
};

describe("createMessage", () => {
  it("checks the budget, calls the model, records the usage and returns the text", async () => {
    const callModel = vi.fn().mockResolvedValue(fakeResponse("Connected."));
    const recordUsage = vi.fn().mockResolvedValue(0.00001);
    const createMessage = makeCreateMessage({ callModel, assertBudgetAllows: vi.fn().mockResolvedValue(okStatus), recordUsage });

    const result = await createMessage(call);

    expect(callModel).toHaveBeenCalledWith(expect.objectContaining({ model: "claude-haiku-5-5", max_tokens: 100 }));
    expect(recordUsage).toHaveBeenCalledWith(
      expect.objectContaining({ clientId: "client_1", purpose: "unit_test", usage: { inputTokens: 40, outputTokens: 12, cacheWriteTokens: 0, cacheReadTokens: 8 } }),
    );
    expect(result.text).toBe("Connected.");
    expect(result.costUsd).toBe(0.00001);
    expect(result.stopReason).toBe("end_turn");
  });

  it("does not call the model when the budget is stopped", async () => {
    const callModel = vi.fn();
    const createMessage = makeCreateMessage({
      callModel,
      assertBudgetAllows: vi.fn().mockRejectedValue(new BudgetExceededError(stoppedStatus)),
      recordUsage: vi.fn(),
    });

    await expect(createMessage(call)).rejects.toBeInstanceOf(BudgetExceededError);
    expect(callModel).not.toHaveBeenCalled();
  });

  it("passes the override through to the budget check", async () => {
    const assertBudgetAllows = vi.fn().mockResolvedValue(okStatus);
    const createMessage = makeCreateMessage({ callModel: vi.fn().mockResolvedValue(fakeResponse("ok")), assertBudgetAllows, recordUsage: vi.fn().mockResolvedValue(0) });

    await createMessage({ ...call, override: true });

    expect(assertBudgetAllows).toHaveBeenCalledWith("client_1", { override: true });
  });

  it("records nothing when the model call fails", async () => {
    const recordUsage = vi.fn();
    const createMessage = makeCreateMessage({
      callModel: vi.fn().mockRejectedValue(new Error("boom")),
      assertBudgetAllows: vi.fn().mockResolvedValue(okStatus),
      recordUsage,
    });

    await expect(createMessage(call)).rejects.toThrow("boom");
    expect(recordUsage).not.toHaveBeenCalled();
  });
});

describe("helpers", () => {
  it("treats missing cache counts as zero", () => {
    const usage = usageFromResponse({ input_tokens: 1, output_tokens: 2, cache_creation_input_tokens: null, cache_read_input_tokens: null } as Anthropic.Usage);
    expect(usage).toEqual({ inputTokens: 1, outputTokens: 2, cacheWriteTokens: 0, cacheReadTokens: 0 });
  });

  it("joins only the text blocks", () => {
    expect(textFrom(fakeResponse("a"))).toBe("a");
  });
});
```

- [ ] **Step 2: Run it to see it fail.**

```bash
npx vitest run src/lib/anthropic/client.test.ts
```

Expected: FAIL, cannot find module `./client`.

- [ ] **Step 3: Write the client.**

```ts
// src/lib/anthropic/client.ts
import Anthropic from "@anthropic-ai/sdk";
import type { TokenUsage } from "@/config/model-prices";
import { assertBudgetAllows } from "@/lib/usage/budget";
import { recordUsage } from "@/lib/usage/record";

if (typeof window !== "undefined") {
  throw new Error("src/lib/anthropic/client.ts is server-only. Never import it from a client component.");
}

export type MeteredCall = {
  clientId: string;
  purpose: string;
  model: string;
  messages: Anthropic.MessageParam[];
  maxTokens: number;
  system?: string;
  effort?: "low" | "medium" | "high";
  runId?: string | null;
  stepKey?: string | null;
  /** The owner's one-run pass through the hard stop (PRD section 8). Never set it from client code. */
  override?: boolean;
};

export type MeteredResult = {
  text: string;
  usage: TokenUsage;
  costUsd: number;
  stopReason: Anthropic.Message["stop_reason"];
  response: Anthropic.Message;
};

type Deps = {
  callModel: (params: Anthropic.MessageCreateParamsNonStreaming) => Promise<Anthropic.Message>;
  assertBudgetAllows: typeof assertBudgetAllows;
  recordUsage: typeof recordUsage;
};

let anthropic: Anthropic | undefined;

function defaultCallModel(params: Anthropic.MessageCreateParamsNonStreaming): Promise<Anthropic.Message> {
  if (!process.env.ANTHROPIC_API_KEY) {
    throw new Error("Missing environment variable ANTHROPIC_API_KEY. Copy .env.example to .env.local and fill it in.");
  }
  anthropic ??= new Anthropic();
  return anthropic.messages.create(params);
}

export function usageFromResponse(usage: Anthropic.Usage): TokenUsage {
  return {
    inputTokens: usage.input_tokens,
    outputTokens: usage.output_tokens,
    cacheWriteTokens: usage.cache_creation_input_tokens ?? 0,
    cacheReadTokens: usage.cache_read_input_tokens ?? 0,
  };
}

export function textFrom(response: Anthropic.Message): string {
  return response.content
    .filter((block): block is Anthropic.TextBlock => block.type === "text")
    .map((block) => block.text)
    .join("");
}

/** Builds the metered caller. Tests pass fakes; the app uses `createMessage` below. */
export function makeCreateMessage(deps: Deps) {
  return async function createMessage(call: MeteredCall): Promise<MeteredResult> {
    await deps.assertBudgetAllows(call.clientId, { override: call.override });

    // No `thinking` field: current models think adaptively by default. Effort is the only dial.
    const response = await deps.callModel({
      model: call.model,
      max_tokens: call.maxTokens,
      ...(call.system ? { system: call.system } : {}),
      ...(call.effort ? { output_config: { effort: call.effort } } : {}),
      messages: call.messages,
    });

    const usage = usageFromResponse(response.usage);
    const costUsd = await deps.recordUsage({
      clientId: call.clientId,
      runId: call.runId,
      stepKey: call.stepKey,
      purpose: call.purpose,
      model: call.model,
      usage,
    });

    return { text: textFrom(response), usage, costUsd, stopReason: response.stop_reason, response };
  };
}

/** The one way the app calls Claude: budget check before, usage row after. */
export const createMessage = makeCreateMessage({ callModel: defaultCallModel, assertBudgetAllows, recordUsage });
```

- [ ] **Step 4: Run the test.** Expected: 6 passed. If `tsc` complains about `output_config` or `MessageCreateParamsNonStreaming`, open `node_modules/@anthropic-ai/sdk/resources/messages/messages.d.ts`, use the exact exported names, and note the fix in this plan.

- [ ] **Step 5: Check and commit.**

```bash
npm run check
git add src/lib/anthropic
git commit -m "Add the metered Anthropic client"
```

**Tom can test by:** `npx vitest run src/lib/anthropic` shows 6 green tests.

---

## Task 5: Inngest client, functions and the serve route

**Files:**
- Create: `src/inngest/client.ts`, `src/inngest/events.ts`, `src/inngest/functions/test-job.ts`, `src/inngest/functions/ai-smoke-test.ts`, `src/inngest/functions/refresh-tokens.ts`, `src/inngest/functions/index.ts`, `src/app/api/inngest/route.ts`

- [ ] **Step 1: Client and event names.**

```ts
// src/inngest/client.ts
import { Inngest } from "inngest";

// One app id for local and production. With no INNGEST_SIGNING_KEY set, the SDK
// talks to the dev server started by `npm run inngest`.
export const inngest = new Inngest({ id: "command-center" });
```

```ts
// src/inngest/events.ts
/** Event names. Lowercase dot notation with a slash prefix, as Inngest recommends. */
export const EVENTS = {
  testJob: "admin/test-job.requested",
  aiSmokeTest: "admin/ai-smoke-test.requested",
} as const;
```

- [ ] **Step 2: The test job.** Two steps with a pause, so Tom can watch it move in the Inngest dashboard.

```ts
// src/inngest/functions/test-job.ts
import { writeAuditLog } from "@/lib/audit/log";
import { inngest } from "../client";
import { EVENTS } from "../events";

/** Proves background jobs run: two audit rows with a five second pause between them. */
export const testJob = inngest.createFunction(
  { id: "test-job", retries: 2, triggers: { event: EVENTS.testJob } },
  async ({ event, step }) => {
    const staffId = String(event.data.staffId ?? "unknown");

    await step.run("start", async () => {
      await writeAuditLog({ actorType: "system", actorId: staffId, action: "job.test.started" });
      return { written: true };
    });

    await step.sleep("pause", "5s");

    await step.run("finish", async () => {
      await writeAuditLog({ actorType: "system", actorId: staffId, action: "job.test.finished", after: { event_id: event.id ?? null } });
      return { written: true };
    });

    return { ok: true };
  },
);
```

- [ ] **Step 3: The AI smoke test.** One metered call on the cheap model. A budget stop is a result, not a failure, so it is recorded instead of retried.

```ts
// src/inngest/functions/ai-smoke-test.ts
import { randomUUID } from "node:crypto";
import { MODELS } from "@/config/model-prices";
import { createMessage } from "@/lib/anthropic/client";
import { writeAuditLog } from "@/lib/audit/log";
import { findDashes } from "@/lib/text/dashes";
import { BudgetExceededError } from "@/lib/usage/budget";
import { inngest } from "../client";
import { EVENTS } from "../events";

const SMOKE_PROMPT = "Reply with one short sentence confirming the connection works. Use no dashes of any kind.";

type SmokeOutcome =
  | { ok: true; text: string; costUsd: number; stopReason: string | null }
  | { ok: false; message: string };

/** One real Claude call through the metered client, so the whole chain is proven: budget, call, usage row, audit row. */
export const aiSmokeTest = inngest.createFunction(
  { id: "ai-smoke-test", retries: 1, triggers: { event: EVENTS.aiSmokeTest } },
  async ({ event, step }) => {
    const clientId = String(event.data.clientId);
    const staffId = String(event.data.staffId ?? "unknown");

    // Inngest re-runs the function body between steps, so the id must come from a step to stay stable.
    const runId = await step.run("new-run-id", () => randomUUID());

    const outcome = await step.run("call-claude", async (): Promise<SmokeOutcome> => {
      try {
        const reply = await createMessage({
          clientId,
          runId,
          stepKey: "smoke",
          purpose: "smoke_test",
          model: MODELS.cheap,
          maxTokens: 200,
          messages: [{ role: "user", content: SMOKE_PROMPT }],
        });
        return { ok: true, text: reply.text, costUsd: reply.costUsd, stopReason: reply.stopReason };
      } catch (cause) {
        if (cause instanceof BudgetExceededError) return { ok: false, message: cause.message };
        throw cause;
      }
    });

    await step.run("record", async () => {
      await writeAuditLog({
        actorType: "system",
        actorId: staffId,
        clientId,
        action: outcome.ok ? "job.ai_smoke_test.finished" : "job.ai_smoke_test.blocked",
        after: outcome.ok
          ? { run_id: runId, model: MODELS.cheap, cost_usd: outcome.costUsd, stop_reason: outcome.stopReason, dashes: findDashes(outcome.text).length, reply: outcome.text.slice(0, 200) }
          : { run_id: runId, message: outcome.message },
      });
      return { written: true };
    });

    return outcome;
  },
);
```

- [ ] **Step 4: Hourly token refresh.** The on-demand renewal already exists in `src/lib/ghl/installations.ts`; this calls it ahead of time so no request ever waits on a refresh. Tokens that fail to renew keep their `last_refresh_error` for the admin to see.

```ts
// src/inngest/functions/refresh-tokens.ts
import { getLocationAccessToken } from "@/lib/ghl/installations";
import { createSecretSupabase } from "@/lib/supabase/server";
import { inngest } from "../client";

// Renew anything that expires in the next two hours. getLocationAccessToken handles
// both token sources (own refresh token, or minted from the agency token).
const LOOKAHEAD_MS = 2 * 60 * 60 * 1000;

export const refreshTokens = inngest.createFunction(
  { id: "refresh-ghl-tokens", retries: 1, triggers: [{ cron: "0 * * * *" }] },
  async ({ step }) => {
    const expiring = await step.run("find-expiring", async () => {
      const { data, error } = await createSecretSupabase()
        .from("ghl_installations")
        .select("ghl_location_id")
        .is("uninstalled_at", null)
        .lt("token_expires_at", new Date(Date.now() + LOOKAHEAD_MS).toISOString());
      if (error) throw new Error(`Could not list installations: ${error.message}`);
      return (data ?? []).map((row) => row.ghl_location_id as string);
    });

    const results: Record<string, "renewed" | "failed"> = {};
    for (const locationId of expiring) {
      results[locationId] = await step.run(`renew-${locationId}`, async () => {
        try {
          await getLocationAccessToken(locationId, { force: true });
          return "renewed" as const;
        } catch (cause) {
          // Already written to last_refresh_error by getLocationAccessToken. Keep going for the others.
          console.error("token refresh failed", locationId, cause instanceof Error ? cause.message : cause);
          return "failed" as const;
        }
      });
    }
    return { checked: expiring.length, results };
  },
);
```

- [ ] **Step 5: The function list and the serve route.**

```ts
// src/inngest/functions/index.ts
import { aiSmokeTest } from "./ai-smoke-test";
import { refreshTokens } from "./refresh-tokens";
import { testJob } from "./test-job";

export const functions = [testJob, aiSmokeTest, refreshTokens];
```

```ts
// src/app/api/inngest/route.ts
import { serve } from "inngest/next";
import { inngest } from "@/inngest/client";
import { functions } from "@/inngest/functions";

// Inngest calls this route to discover and run the functions. The signing key
// (set in Vercel by the Inngest integration) authenticates those calls in production.
export const { GET, POST, PUT } = serve({ client: inngest, functions });
```

- [ ] **Step 6: Run it locally.** Terminal 1: `npm run up`. Terminal 2: `npm run inngest`. Open http://localhost:8288/functions. Expected: three functions listed: `test-job`, `ai-smoke-test`, `refresh-ghl-tokens`. If the dev server says "no functions found", check that http://localhost:3000/api/inngest answers (it returns a small JSON with the function count).

- [ ] **Step 7: Check and commit.**

```bash
npm run check
git add src/inngest src/app/api/inngest
git commit -m "Add the Inngest client, three functions and the serve route"
```

**Tom can test by:** http://localhost:8288/functions lists the three functions.

---

## Task 6: Trigger buttons on the admin dashboard

**Files:**
- Create: `src/app/(admin)/admin/(protected)/actions.ts`, `src/app/(admin)/admin/(protected)/SystemChecks.tsx`
- Modify: `src/app/(admin)/admin/(protected)/page.tsx`

- [ ] **Step 1: Server actions.** Staff only, and the smoke test needs `run_generators`.

```ts
// src/app/(admin)/admin/(protected)/actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { hasPermission } from "@/lib/auth/permissions";
import { requireStaff } from "@/lib/auth/staff";
import { inngest } from "@/inngest/client";
import { EVENTS } from "@/inngest/events";

export type CheckState = { message: string; isError: boolean } | null;

export async function runTestJobAction(): Promise<CheckState> {
  const staff = await requireStaff();
  await inngest.send({ name: EVENTS.testJob, data: { staffId: staff.id } });
  revalidatePath("/admin");
  return { message: "Test job queued. It writes two audit rows about five seconds apart.", isError: false };
}

export async function runAiSmokeTestAction(_previous: CheckState, formData: FormData): Promise<CheckState> {
  const staff = await requireStaff();
  if (!hasPermission(staff, "run_generators")) return { message: "You don't have permission to run generators.", isError: true };

  const clientId = String(formData.get("clientId") ?? "");
  if (!clientId) return { message: "Pick a client first.", isError: true };

  await inngest.send({ name: EVENTS.aiSmokeTest, data: { clientId, staffId: staff.id } });
  revalidatePath("/admin");
  return { message: "AI smoke test queued. One small call on the cheap model, under a cent.", isError: false };
}
```

- [ ] **Step 2: The panel.** A client component with the two forms and the last results, which the page passes in.

```tsx
// src/app/(admin)/admin/(protected)/SystemChecks.tsx
"use client";

import { useActionState } from "react";
import { runAiSmokeTestAction, runTestJobAction, type CheckState } from "./actions";

export type CheckResult = { action: string; at: string; detail: string };

type Props = {
  clients: { id: string; name: string }[];
  recent: CheckResult[];
};

export function SystemChecks({ clients, recent }: Props) {
  const [jobState, runTestJob, jobPending] = useActionState(async () => runTestJobAction(), null as CheckState);
  const [smokeState, runSmokeTest, smokePending] = useActionState(runAiSmokeTestAction, null as CheckState);

  return (
    <section className="panel">
      <div className="row" style={{ justifyContent: "space-between" }}>
        <div>
          <h2>System checks</h2>
          <p className="muted">Background jobs and the metered AI call. Watch runs at the Inngest dashboard.</p>
        </div>
      </div>

      <div className="row">
        <form action={runTestJob}>
          <button className="button button-ghost" type="submit" disabled={jobPending}>
            {jobPending ? "Queueing" : "Run test job"}
          </button>
        </form>

        <form action={runSmokeTest} className="row">
          <select className="input" name="clientId" defaultValue={clients[0]?.id ?? ""} aria-label="Client for the smoke test">
            {clients.map((client) => (
              <option key={client.id} value={client.id}>
                {client.name}
              </option>
            ))}
          </select>
          <button className="button" type="submit" disabled={smokePending || clients.length === 0}>
            {smokePending ? "Queueing" : "Run AI smoke test"}
          </button>
        </form>
      </div>

      {[jobState, smokeState].map((state, index) =>
        state ? (
          <p key={index} className={state.isError ? "notice notice-error" : "notice"}>
            {state.message}
          </p>
        ) : null,
      )}

      {recent.length > 0 ? (
        <table className="table">
          <thead>
            <tr>
              <th>When</th>
              <th>What</th>
              <th>Detail</th>
            </tr>
          </thead>
          <tbody>
            {recent.map((row) => (
              <tr key={`${row.action}-${row.at}`}>
                <td className="mono muted">{new Date(row.at).toLocaleString()}</td>
                <td>{row.action}</td>
                <td className="muted">{row.detail}</td>
              </tr>
            ))}
          </tbody>
        </table>
      ) : (
        <p className="muted">No checks run yet.</p>
      )}
    </section>
  );
}
```

- [ ] **Step 3: Wire it into the page.** Add a `RecentChecks` reader to `page.tsx` and render the panel under the client table. Add these imports at the top:

```tsx
import { SystemChecks, type CheckResult } from "./SystemChecks";
```

Add this component at the bottom of the file:

```tsx
// The last ten job rows, read as staff. The audit log is append-only and staff-readable.
async function RecentChecks({ clients }: { clients: { id: string; name: string }[] }) {
  const supabase = await createUserSupabase();
  const { data } = await supabase
    .from("audit_log")
    .select("action, created_at, after")
    .like("action", "job.%")
    .order("created_at", { ascending: false })
    .limit(10);

  const recent: CheckResult[] = (data ?? []).map((row) => {
    const after = (row.after ?? {}) as Record<string, unknown>;
    const detail =
      typeof after.reply === "string"
        ? `${after.reply} ($${Number(after.cost_usd ?? 0).toFixed(6)}, dashes: ${String(after.dashes ?? 0)})`
        : typeof after.message === "string"
          ? after.message
          : "";
    return { action: row.action, at: row.created_at, detail };
  });

  return <SystemChecks clients={clients} recent={recent} />;
}
```

In `ClientTable`, after the closing `</table>` of the `clients.length === 0 ? ... : ...` expression and still inside the fragment, add:

```tsx
      <RecentChecks clients={clients.map((client) => ({ id: client.id, name: client.name }))} />
```

- [ ] **Step 4: Try it.** Both terminals running. Open http://localhost:3000/admin, sign in (code in Mailpit at http://127.0.0.1:54324), click "Run test job". Expected: the green notice, and within ten seconds http://localhost:8288/runs shows `test-job` completed with steps `start`, `pause`, `finish`. Reload the admin page: two rows, `job.test.started` and `job.test.finished`.

- [ ] **Step 5: Check and commit.**

```bash
npm run check
git add "src/app/(admin)/admin/(protected)"
git commit -m "Admin dashboard: system checks panel that triggers the test job and the AI smoke test"
```

- [ ] **Step 6: Ask Tom** for the rotated Anthropic key in `.env.local` and the yes for the first real call (Needs Tom first, items 3 and 4). Then pick "Northside Physio", click "Run AI smoke test". Expected: a row `job.ai_smoke_test.finished` with a one-sentence reply, a cost around $0.000020, and `dashes: 0`. In Studio (http://127.0.0.1:54323), `usage_events` has one row with `purpose = smoke_test`, `model = claude-haiku-5-5`, the token counts and the same cost.

**Tom can test by:** the two buttons on http://localhost:3000/admin and the runs at http://localhost:8288/runs.

---

## Task 7: The hard stop, seen end to end, and the dashboard spend column

**Files:**
- Modify: `src/app/(admin)/admin/(protected)/page.tsx`

- [ ] **Step 1: Prove the stop.** In Studio, run:

```sql
update public.clients set monthly_budget_usd = 0.00001 where ghl_location_id = 'loc_fake_northside';
```

Click "Run AI smoke test" on Northside. Expected: a `job.ai_smoke_test.blocked` row with "Monthly AI budget reached", no new `usage_events` row, and no Anthropic call (the Inngest run shows `call-claude` completing with `ok: false`, not failing). No `usage.alert` row appears either: the alert is raised only when a call is recorded, and nothing was.

Restore the budget:

```sql
update public.clients set monthly_budget_usd = 50 where ghl_location_id = 'loc_fake_northside';
```

- [ ] **Step 2: Prove the alert.** Set the budget to just above what the first smoke test cost (read it from the table, for example `0.000025`), run the smoke test once more. Expected: the call goes through (it starts under the stop), and because the new total is now at or over 80%, one `usage.alert` audit row appears. A third run is blocked. Restore the budget to 50 afterwards.

- [ ] **Step 3: Spend column and banner.** In `page.tsx`, extend the `ClientTable` query with a second read and two new table cells. Add after the clients query:

```tsx
  const { data: usageRows } = await supabase
    .from("usage_events")
    .select("client_id, cost_usd")
    .gte("created_at", monthStart());
  const spend = (usageRows ?? []).reduce<Record<string, number>>((tally, row) => {
    if (row.client_id) tally[row.client_id] = (tally[row.client_id] ?? 0) + Number(row.cost_usd);
    return tally;
  }, {});
```

Import `evaluateBudget` and `monthStart` from `@/lib/usage/budget`. Add `monthly_budget_usd, alert_threshold, hard_stop_threshold` to the clients `select` and to `ClientRow` (all three as `number | string`, since Postgres numerics arrive as strings). Work out each client's state once, right after `spend`:

```tsx
  const budgets = Object.fromEntries(clients.map((client) => [client.id, budgetFor(client, spend[client.id] ?? 0)]));
  const anyAlert = Object.values(budgets).some((budget) => budget.state !== "ok");
```

with this helper at the bottom of the file:

```tsx
function budgetFor(client: ClientRow, spentUsd: number): { state: "ok" | "alert" | "stopped"; label: string } {
  const { state, fraction } = evaluateBudget({
    budgetUsd: Number(client.monthly_budget_usd),
    spentUsd,
    alertThreshold: Number(client.alert_threshold),
    hardStopThreshold: Number(client.hard_stop_threshold),
  });
  const percent = `${Math.round(fraction * 100)}% of $${Number(client.monthly_budget_usd).toFixed(0)}`;
  if (state === "stopped") return { state, label: `Stopped (${percent})` };
  if (state === "alert") return { state, label: `Alert (${percent})` };
  return { state, label: percent };
}
```

Add two columns, `<th>AI spend</th>` and `<th>Budget</th>`, and per row:

```tsx
                <td className="mono">${(spend[client.id] ?? 0).toFixed(4)}</td>
                <td>{budgets[client.id].label}</td>
```

And above the table, a banner when any client is at alert or stopped:

```tsx
      {anyAlert ? (
        <p className="notice notice-error">At least one client is at or past its AI budget alert line. Check the Budget column.</p>
      ) : null}
```

- [ ] **Step 4: Try it.** Reload http://localhost:3000/admin. Expected: Northside shows a spend of a few hundredths of a cent and a percentage; Brightline shows $0.0000 and 0%. Set Northside's budget to `0.00001` again in Studio, reload: "Stopped (…)" and the banner. Restore to 50.

- [ ] **Step 5: Check and commit.**

```bash
npm run check
git add "src/app/(admin)/admin/(protected)/page.tsx"
git commit -m "Admin dashboard: monthly AI spend and budget state per client"
```

**Tom can test by:** the Budget column and banner on http://localhost:3000/admin after Step 4.

---

## Task 8: Vercel wiring

**Files:** none in the repo. Vercel and Inngest settings.

- [ ] **Step 1: Anthropic key in Vercel.** With Tom's rotated key already in `.env.local`:

```bash
grep '^ANTHROPIC_API_KEY=' .env.local | cut -d= -f2- | vercel env add ANTHROPIC_API_KEY production --scope automated-agency-systems
grep '^ANTHROPIC_API_KEY=' .env.local | cut -d= -f2- | vercel env add ANTHROPIC_API_KEY preview --scope automated-agency-systems
```

Expected: "Added Environment Variable" twice. Nothing printed contains the key.

- [ ] **Step 2: Inngest Vercel integration (Tom, in the browser).** Sign in at https://app.inngest.com, then https://app.inngest.com/settings/integrations/vercel/connect, pick the `automated-agency-systems` team and the `command-center` project. Expected: the Vercel project gains `INNGEST_SIGNING_KEY` and `INNGEST_EVENT_KEY` in production (check with `vercel env ls --scope automated-agency-systems`). Preview deploys stay unsynced for now (see Decisions).

- [ ] **Step 3: Ship.** Push the branch, open the pull request, merge after the checks pass (Claude can drive this in the browser once Tom is signed in to GitHub, as in Part E). Vercel deploys `main`; the Inngest integration syncs the app. Expected: https://app.inngest.com/env/production/apps shows `command-center` with three functions.

- [ ] **Step 4: Run both checks in production.** Tom signs in at https://command-center-five-navy.vercel.app/admin and clicks "Run test job", then (after saying yes to one more sub-cent call) "Run AI smoke test" on "Demo Onboarding". Expected: both runs complete at https://app.inngest.com/env/production/runs, and the admin panel shows the rows. The `usage_events` row is in the cloud project (dashboard SQL editor: `select purpose, model, cost_usd from usage_events order by created_at desc limit 3;`).

- [ ] **Step 5: Record.** Nothing HighLevel-specific was learned, so `knowledge/ghl-facts.md` stays as is. Add one line to Claude's memory note for the Vercel project: the two Inngest env vars are managed by the integration and must not be set by hand.

**Tom can test by:** Step 4.

---

## Task 9: Decision note and close out

**Files:**
- Create: `docs/decisions/2026-12-04-usage-metering.md`
- Modify: `CLAUDE.md`, this plan's status line

- [ ] **Step 1: Decision note.**

```markdown
# AI usage metering

**Date:** 2026-12-04
**Status:** decided, implemented in `src/lib/usage/` and `src/lib/anthropic/client.ts`

## What
Every Claude call goes through `createMessage`. It reads the client's budget and this month's spend first, refuses at the hard stop (default 100%), and after the call appends one `usage_events` row with tokens and cost from `src/config/model-prices.ts`. The first row that lands a client at or over the alert line (default 80%) writes one `usage.alert` audit row for the month.

## Choices
- Months are calendar months in UTC. Simple and predictable; no per-client timezone math.
- The stop is checked before a call, never estimated from a guess at the response size. A call that starts under the line finishes and is recorded. That matches the PRD ("finishes its current step and then stops") and keeps the wrapper free of token guessing.
- `override: true` on the call is the owner's one-run pass. No UI yet; the first real generator adds it.
- Alerts are visible in the admin dashboard and the audit log. Email and Slack are PRD open question 5.
- Prices are hand-maintained in one file. Haiku cache rates are derived from Anthropic's usual ratios and should be checked against the pricing page.

## Not done
- Streaming, thinking display and server-side refusal fallbacks: with the first long generator.
- Inngest on preview deployments (needs Vercel protection bypass): when previews need jobs.
```

- [ ] **Step 2: CLAUDE.md.** In "Where the repo actually is", add that `src/inngest/`, `src/lib/anthropic/`, `src/lib/usage/` and `src/config/model-prices.ts` exist. In "Everyday scripts", change the `npm run inngest` row to "Start the Inngest dev server at http://localhost:8288. Run it in a second terminal next to `npm run up`". In "Current status", add a "Part F is done (date)" paragraph (Inngest with three functions, metered Anthropic client, budgets live, production synced) and make "Next up" the Phase 1 ports and the first generator (AI chat prompt), plus the open staff-detection question. Mark this plan's status line Done.

- [ ] **Step 3: Check, commit, ship.**

```bash
npm run check
git add docs/decisions/2026-12-04-usage-metering.md CLAUDE.md plans/2026-12-04-phase-0-part-f-inngest-and-metering.md
git commit -m "Record the usage metering decision and close out Part F"
```

Then the pull request and merge, as in Task 8 Step 3.

**Tom can test by:** CLAUDE.md "Current status" reads Part F done, and Phase 0 is complete.
