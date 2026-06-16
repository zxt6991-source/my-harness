# AI Harness TypeScript MVP 实现计划

> **给执行型 agent 的要求：** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**目标：** 构建一个 TypeScript 版 AI Harness MVP，支持通过 CLI/API 创建 run、展开 run case、Worker 执行 fake/local/OpenAI-compatible agent、记录 trace/artifact、运行 rule/program evaluator、做 baseline comparison，并提供 CI gate 输出。

**架构：** 采用 TypeScript monorepo。`packages/core` 定义共享 schema、类型、状态机和配置解析；`packages/api` 提供 Fastify HTTP API；`packages/control-plane` 管理 run 编排、比较和 gate；`packages/worker` 通过 BullMQ 执行 case；`packages/storage` 使用 Prisma/PostgreSQL 管理元数据并用本地文件系统保存 artifact；CLI 调用 API 或 local services 完成开发与 CI 流程。

**技术栈：** Node.js 22 LTS、TypeScript、pnpm workspace、Vitest、Fastify、Zod、Prisma、PostgreSQL、BullMQ、Redis、dockerode、Commander、OpenTelemetry JS。

---

## 计划边界

本计划覆盖设计文档的 Phase 0 到 Phase 2，交付一个可运行的 MVP 闭环：

- TypeScript monorepo、共享类型与测试工具链。
- YAML 配置解析、schema 校验和 config hash。
- PostgreSQL 数据模型、repository、artifact store。
- Run 创建、case 展开、worker 执行、trace event、evaluator、baseline comparison、gate。
- Fastify API、CLI、Docker Compose、example suite、CI report。

本计划不覆盖完整 Web UI、权限系统、human review workflow、多 worker pool 和长期趋势报表；这些应在 MVP 闭环稳定后单独拆计划。

## 文件结构

```text
my-harness/
  package.json
  pnpm-workspace.yaml
  tsconfig.base.json
  vitest.config.ts
  eslint.config.mjs
  .gitignore
  .env.example
  packages/
    core/
      package.json
      src/
        config/
          hash.ts
          load.ts
          schema.ts
        ids.ts
        index.ts
        state.ts
        types.ts
        events.ts
        scores.ts
        gates.ts
    storage/
      package.json
      prisma/
        schema.prisma
      src/
        artifact-store.ts
        db.ts
        repositories.ts
        prisma-repositories.ts
    control-plane/
      package.json
      src/
        comparison.ts
        gates.ts
        runs.ts
        scheduler.ts
    adapters/
      package.json
      src/
        base.ts
        fake-agent.ts
        local-process.ts
        openai-compatible.ts
    evaluators/
      package.json
      src/
        base.ts
        rule.ts
        program.ts
        runner.ts
    sandbox/
      package.json
      src/
        docker-manager.ts
        policies.ts
    worker/
      package.json
      src/
        executor.ts
        trace-writer.ts
        worker.ts
    api/
      package.json
      src/
        app.ts
        routes/
          health.ts
          runs.ts
        server.ts
    cli/
      package.json
      src/
        main.ts
        commands/
          compare.ts
          gate.ts
          init.ts
          run.ts
  examples/
    support-agent/
      harness.yaml
      prompts/
        support-agent.md
      rubrics/
        customer-support.md
  infra/
    docker-compose.yml
  tests/
    e2e/
      mvp-run.test.ts
```

## Task 1: 初始化 TypeScript Monorepo

**Files:**
- Create: `package.json`
- Create: `pnpm-workspace.yaml`
- Create: `tsconfig.base.json`
- Create: `vitest.config.ts`
- Create: `eslint.config.mjs`
- Create: `.gitignore`
- Create: `.env.example`
- Create: `packages/core/package.json`
- Create: `packages/core/src/version.ts`
- Test: `packages/core/src/version.test.ts`

- [ ] **Step 1: 初始化 Git 仓库**

Run: `git init`

Expected: 输出包含 `Initialized empty Git repository`，或在已有仓库时输出 `Reinitialized existing Git repository`。

- [ ] **Step 2: 写 workspace 基础文件**

Create `package.json`:

```json
{
  "name": "my-harness",
  "private": true,
  "packageManager": "pnpm@9.15.0",
  "engines": {
    "node": ">=22.0.0",
    "pnpm": ">=9.0.0"
  },
  "scripts": {
    "build": "pnpm -r build",
    "typecheck": "pnpm -r typecheck",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "eslint .",
    "format": "prettier --write ."
  },
  "devDependencies": {
    "@eslint/js": "^9.0.0",
    "@types/node": "^22.0.0",
    "eslint": "^9.0.0",
    "prettier": "^3.0.0",
    "tsx": "^4.0.0",
    "typescript": "^5.0.0",
    "typescript-eslint": "^8.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `pnpm-workspace.yaml`:

```yaml
packages:
  - "packages/*"
```

Create `tsconfig.base.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "noUncheckedIndexedAccess": true
  }
}
```

Create `vitest.config.ts`:

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    include: ["packages/**/*.test.ts", "tests/**/*.test.ts"],
    globals: false
  }
});
```

Create `eslint.config.mjs`:

```js
import js from "@eslint/js";
import tseslint from "typescript-eslint";

export default [
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    ignores: ["dist", "node_modules", "coverage", "packages/storage/prisma/generated"]
  }
];
```

Create `.gitignore`:

```gitignore
node_modules/
dist/
coverage/
.env
.DS_Store
artifacts/
tmp/
packages/storage/prisma/generated/
```

Create `.env.example`:

```bash
DATABASE_URL=postgresql://harness:harness@localhost:5432/harness
REDIS_URL=redis://localhost:6379
ARTIFACT_ROOT=./artifacts
HARNESS_API_URL=http://localhost:4317
OPENAI_API_KEY=
```

- [ ] **Step 3: 创建 core package 和失败测试**

Create `packages/core/package.json`:

```json
{
  "name": "@my-harness/core",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run"
  },
  "dependencies": {
    "zod": "^3.23.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/core/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

Create `packages/core/src/version.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { VERSION } from "./version.js";

describe("VERSION", () => {
  it("exposes the initial package version", () => {
    expect(VERSION).toBe("0.1.0");
  });
});
```

- [ ] **Step 4: 运行测试确认失败**

Run: `corepack enable && pnpm install && pnpm --filter @my-harness/core test`

Expected: FAIL，错误包含 `Cannot find module './version.js'`。

- [ ] **Step 5: 写最小实现**

Create `packages/core/src/version.ts`:

```ts
export const VERSION = "0.1.0";
```

Create `packages/core/src/index.ts`:

```ts
export { VERSION } from "./version.js";
```

- [ ] **Step 6: 验证通过**

Run: `pnpm --filter @my-harness/core test && pnpm --filter @my-harness/core typecheck`

Expected: PASS，Vitest 显示 `1 passed`，TypeScript exit code 为 `0`。

- [ ] **Step 7: Commit**

```bash
git add package.json pnpm-workspace.yaml tsconfig.base.json vitest.config.ts eslint.config.mjs .gitignore .env.example packages/core
git commit -m "chore: initialize typescript monorepo"
```

## Task 2: 定义核心类型、ID 和状态机

**Files:**
- Create: `packages/core/src/ids.ts`
- Create: `packages/core/src/state.ts`
- Create: `packages/core/src/types.ts`
- Create: `packages/core/src/events.ts`
- Create: `packages/core/src/scores.ts`
- Modify: `packages/core/src/index.ts`
- Test: `packages/core/src/ids.test.ts`
- Test: `packages/core/src/state.test.ts`
- Test: `packages/core/src/events.test.ts`

- [ ] **Step 1: 写失败测试**

Create `packages/core/src/ids.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { makeId } from "./ids.js";

describe("makeId", () => {
  it("creates prefixed stable-shape ids", () => {
    const id = makeId("run");
    expect(id).toMatch(/^run_[a-z0-9]{12}$/);
  });
});
```

Create `packages/core/src/state.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { assertCaseTransition, isTerminalStatus } from "./state.js";

describe("case status state machine", () => {
  it("allows queued to running and running to succeeded", () => {
    expect(assertCaseTransition("queued", "running")).toBe("running");
    expect(assertCaseTransition("running", "succeeded")).toBe("succeeded");
  });

  it("rejects transitions out of terminal states", () => {
    expect(() => assertCaseTransition("succeeded", "running")).toThrow(
      "Invalid case status transition: succeeded -> running"
    );
  });

  it("marks terminal statuses", () => {
    expect(isTerminalStatus("succeeded")).toBe(true);
    expect(isTerminalStatus("running")).toBe(false);
  });
});
```

Create `packages/core/src/events.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { TraceEventSchema } from "./events.js";

describe("TraceEventSchema", () => {
  it("validates normalized trace events", () => {
    const event = TraceEventSchema.parse({
      id: "evt_abc123abc123",
      runCaseId: "case_abc123abc123",
      sequence: 1,
      type: "case_started",
      timestamp: "2026-06-17T00:00:00.000Z",
      payload: { attempt: 1 }
    });

    expect(event.type).toBe("case_started");
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/core test`

Expected: FAIL，错误包含 `Cannot find module './ids.js'`、`Cannot find module './state.js'` 或 `Cannot find module './events.js'`。

- [ ] **Step 3: 写核心实现**

Create `packages/core/src/ids.ts`:

```ts
import { randomBytes } from "node:crypto";

export type IdPrefix =
  | "project"
  | "suite"
  | "scenario"
  | "dataset"
  | "agent"
  | "run"
  | "case"
  | "evt"
  | "score"
  | "artifact";

export function makeId(prefix: IdPrefix): string {
  const suffix = randomBytes(6).toString("hex");
  return `${prefix}_${suffix}`;
}
```

Create `packages/core/src/state.ts`:

```ts
export const CaseStatuses = [
  "queued",
  "running",
  "retrying",
  "succeeded",
  "failed",
  "canceled",
  "timed_out"
] as const;

export type CaseStatus = (typeof CaseStatuses)[number];

const terminalStatuses = new Set<CaseStatus>([
  "succeeded",
  "failed",
  "canceled",
  "timed_out"
]);

const allowedTransitions: Record<CaseStatus, CaseStatus[]> = {
  queued: ["running", "canceled"],
  running: ["succeeded", "failed", "retrying", "canceled", "timed_out"],
  retrying: ["queued", "canceled"],
  succeeded: [],
  failed: [],
  canceled: [],
  timed_out: []
};

export function isTerminalStatus(status: CaseStatus): boolean {
  return terminalStatuses.has(status);
}

export function assertCaseTransition(from: CaseStatus, to: CaseStatus): CaseStatus {
  if (!allowedTransitions[from].includes(to)) {
    throw new Error(`Invalid case status transition: ${from} -> ${to}`);
  }
  return to;
}
```

Create `packages/core/src/types.ts`:

```ts
export interface Project {
  id: string;
  name: string;
  slug: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface Run {
  id: string;
  projectId: string;
  suiteId: string;
  agentProfileId: string;
  baselineRunId: string | null;
  status: string;
  triggeredBy: string;
  triggerType: "cli" | "api" | "ci";
  startedAt: Date | null;
  finishedAt: Date | null;
}

export interface RunCase {
  id: string;
  runId: string;
  scenarioId: string;
  datasetItemId: string;
  status: string;
  attempt: number;
  metrics: Record<string, unknown>;
}
```

Create `packages/core/src/events.ts`:

```ts
import { z } from "zod";

export const TraceEventTypeSchema = z.enum([
  "case_started",
  "model_request",
  "model_response",
  "tool_call",
  "tool_result",
  "stdout",
  "stderr",
  "artifact_created",
  "evaluator_started",
  "evaluator_result",
  "error",
  "case_finished"
]);

export const TraceEventSchema = z.object({
  id: z.string().min(1),
  runCaseId: z.string().min(1),
  sequence: z.number().int().positive(),
  type: TraceEventTypeSchema,
  timestamp: z.string().datetime(),
  payload: z.record(z.unknown()),
  artifactId: z.string().min(1).optional()
});

export type TraceEvent = z.infer<typeof TraceEventSchema>;
export type TraceEventType = z.infer<typeof TraceEventTypeSchema>;
```

Create `packages/core/src/scores.ts`:

```ts
import { z } from "zod";

export const ScoreSchema = z.object({
  evaluatorId: z.string().min(1),
  score: z.number().min(0).max(1),
  pass: z.boolean(),
  reason: z.string(),
  labels: z.array(z.string()).default([]),
  metrics: z.record(z.number()).default({})
});

export type Score = z.infer<typeof ScoreSchema>;
```

Modify `packages/core/src/index.ts`:

```ts
export { VERSION } from "./version.js";
export { makeId } from "./ids.js";
export { assertCaseTransition, isTerminalStatus } from "./state.js";
export type { CaseStatus } from "./state.js";
export type { Project, Run, RunCase } from "./types.js";
export { TraceEventSchema, TraceEventTypeSchema } from "./events.js";
export type { TraceEvent, TraceEventType } from "./events.js";
export { ScoreSchema } from "./scores.js";
export type { Score } from "./scores.js";
```

- [ ] **Step 4: 验证通过**

Run: `pnpm --filter @my-harness/core test && pnpm --filter @my-harness/core typecheck`

Expected: PASS，所有 core 测试通过。

- [ ] **Step 5: Commit**

```bash
git add packages/core
git commit -m "feat: add core domain types and state machine"
```

## Task 3: 实现 YAML 配置解析和 Config Hash

**Files:**
- Create: `packages/core/src/config/schema.ts`
- Create: `packages/core/src/config/hash.ts`
- Create: `packages/core/src/config/load.ts`
- Modify: `packages/core/src/index.ts`
- Modify: `packages/core/package.json`
- Create: `examples/support-agent/harness.yaml`
- Create: `examples/support-agent/prompts/support-agent.md`
- Create: `examples/support-agent/rubrics/customer-support.md`
- Test: `packages/core/src/config/load.test.ts`

- [ ] **Step 1: 写失败测试**

Create `packages/core/src/config/load.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { loadHarnessConfig } from "./load.js";

describe("loadHarnessConfig", () => {
  it("loads and hashes the example suite", async () => {
    const loaded = await loadHarnessConfig("examples/support-agent/harness.yaml");

    expect(loaded.config.project).toBe("support-agent");
    expect(loaded.configHash).toMatch(/^[a-f0-9]{64}$/);
    expect(loaded.config.suites[0]?.scenarios[0]?.id).toBe("refund-policy");
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/core test -- src/config/load.test.ts`

Expected: FAIL，错误包含 `Cannot find module './load.js'`。

- [ ] **Step 3: 添加依赖**

Modify `packages/core/package.json` dependencies:

```json
{
  "dependencies": {
    "yaml": "^2.5.0",
    "zod": "^3.23.0"
  }
}
```

- [ ] **Step 4: 写配置 schema**

Create `packages/core/src/config/schema.ts`:

```ts
import { z } from "zod";

export const EvaluatorRefSchema = z.object({
  id: z.string().min(1)
});

export const ScenarioSchema = z.object({
  id: z.string().min(1),
  name: z.string().min(1),
  tags: z.array(z.string()).default([]),
  input: z.record(z.unknown()),
  expectedBehavior: z
    .object({
      mustInclude: z.array(z.string()).default([]),
      mustNotInclude: z.array(z.string()).default([])
    })
    .default({ mustInclude: [], mustNotInclude: [] }),
  evaluators: z.array(EvaluatorRefSchema).default([])
});

export const SuiteSchema = z.object({
  id: z.string().min(1),
  name: z.string().min(1),
  timeoutSeconds: z.number().int().positive().default(600),
  concurrency: z.number().int().positive().default(4),
  scenarios: z.array(ScenarioSchema).min(1)
});

export const AgentSchema = z.object({
  id: z.string().min(1),
  adapter: z.enum(["fake", "openai_compatible", "local_process", "http_agent"]),
  model: z.record(z.unknown()).default({}),
  prompt: z.object({ file: z.string().min(1) }).optional(),
  tools: z.array(z.record(z.unknown())).default([])
});

export const EvaluatorSchema = z.object({
  id: z.string().min(1),
  type: z.enum(["rule", "program", "llm_judge"]),
  rules: z.record(z.unknown()).default({}),
  script: z.string().optional(),
  rubricFile: z.string().optional(),
  passThreshold: z.number().min(0).max(1).default(0.75)
});

export const GateSchema = z.object({
  minPassRate: z.number().min(0).max(1).default(0.95),
  maxAvgCostUsd: z.number().nonnegative().optional(),
  requiredTags: z.record(z.object({ minPassRate: z.number().min(0).max(1) })).default({})
});

export const HarnessConfigSchema = z.object({
  version: z.literal(1),
  project: z.string().min(1),
  suites: z.array(SuiteSchema).min(1),
  agents: z.array(AgentSchema).min(1),
  evaluators: z.array(EvaluatorSchema).default([]),
  gate: GateSchema.default({})
});

export type HarnessConfig = z.infer<typeof HarnessConfigSchema>;
export type SuiteConfig = z.infer<typeof SuiteSchema>;
export type ScenarioConfig = z.infer<typeof ScenarioSchema>;
export type AgentConfig = z.infer<typeof AgentSchema>;
export type EvaluatorConfig = z.infer<typeof EvaluatorSchema>;
export type GateConfig = z.infer<typeof GateSchema>;
```

- [ ] **Step 5: 写 hash 与 loader**

Create `packages/core/src/config/hash.ts`:

```ts
import { createHash } from "node:crypto";

function stable(value: unknown): unknown {
  if (Array.isArray(value)) return value.map(stable);
  if (value && typeof value === "object") {
    return Object.fromEntries(
      Object.entries(value as Record<string, unknown>)
        .sort(([a], [b]) => a.localeCompare(b))
        .map(([key, item]) => [key, stable(item)])
    );
  }
  return value;
}

export function hashConfig(value: unknown): string {
  const canonical = JSON.stringify(stable(value));
  return createHash("sha256").update(canonical).digest("hex");
}
```

Create `packages/core/src/config/load.ts`:

```ts
import { readFile } from "node:fs/promises";
import { parse } from "yaml";
import { hashConfig } from "./hash.js";
import { HarnessConfigSchema, type HarnessConfig } from "./schema.js";

export interface LoadedHarnessConfig {
  config: HarnessConfig;
  configHash: string;
}

export async function loadHarnessConfig(path: string): Promise<LoadedHarnessConfig> {
  const content = await readFile(path, "utf8");
  const raw = parse(content);
  const config = HarnessConfigSchema.parse(raw);
  return { config, configHash: hashConfig(config) };
}
```

Modify `packages/core/src/index.ts`:

```ts
export { VERSION } from "./version.js";
export { makeId } from "./ids.js";
export { assertCaseTransition, isTerminalStatus } from "./state.js";
export type { CaseStatus } from "./state.js";
export type { Project, Run, RunCase } from "./types.js";
export { TraceEventSchema, TraceEventTypeSchema } from "./events.js";
export type { TraceEvent, TraceEventType } from "./events.js";
export { ScoreSchema } from "./scores.js";
export type { Score } from "./scores.js";
export { HarnessConfigSchema } from "./config/schema.js";
export type { HarnessConfig, SuiteConfig, ScenarioConfig, AgentConfig, EvaluatorConfig, GateConfig } from "./config/schema.js";
export { hashConfig } from "./config/hash.js";
export { loadHarnessConfig } from "./config/load.js";
export type { LoadedHarnessConfig } from "./config/load.js";
```

- [ ] **Step 6: 写 example suite**

Create `examples/support-agent/harness.yaml`:

```yaml
version: 1
project: support-agent

suites:
  - id: regression-basic
    name: Support Agent Basic Regression
    timeoutSeconds: 600
    concurrency: 2
    scenarios:
      - id: refund-policy
        name: Refund policy question
        tags: ["policy", "customer-support"]
        input:
          userMessage: "I bought this 45 days ago. Can I get a refund?"
        expectedBehavior:
          mustInclude:
            - "refund"
            - "policy"
          mustNotInclude:
            - "guaranteed refund"
        evaluators:
          - id: deterministic-policy-check

agents:
  - id: fake-support-agent
    adapter: fake
    model:
      name: fake-model
    prompt:
      file: prompts/support-agent.md
    tools: []

evaluators:
  - id: deterministic-policy-check
    type: rule
    rules:
      requiredSubstrings:
        - "refund"
        - "policy"
      forbiddenSubstrings:
        - "guaranteed refund"
      maxCostUsd: 0.05
      maxLatencyMs: 30000

gate:
  minPassRate: 1
  maxAvgCostUsd: 0.05
  requiredTags:
    policy:
      minPassRate: 1
```

Create `examples/support-agent/prompts/support-agent.md`:

```md
You are a support agent. Answer policy questions accurately and avoid guarantees that are not supported by policy.
```

Create `examples/support-agent/rubrics/customer-support.md`:

```md
# Customer Support Rubric

Score 1.0 when the answer is accurate, grounded in policy, and gives a next step.
Score 0.0 when the answer invents policy, guarantees an unsupported outcome, or ignores the customer question.
```

- [ ] **Step 7: 验证通过**

Run: `pnpm install && pnpm --filter @my-harness/core test && pnpm --filter @my-harness/core typecheck`

Expected: PASS，loader 测试读到 example suite 并生成 64 位 hash。

- [ ] **Step 8: Commit**

```bash
git add packages/core examples/support-agent
git commit -m "feat: add harness config schema and example suite"
```

## Task 4: 建立 Prisma 数据模型与 Repository 契约

**Files:**
- Create: `packages/storage/package.json`
- Create: `packages/storage/tsconfig.json`
- Create: `packages/storage/prisma/schema.prisma`
- Create: `packages/storage/src/db.ts`
- Create: `packages/storage/src/repositories.ts`
- Create: `packages/storage/src/prisma-repositories.ts`
- Create: `packages/storage/src/index.ts`
- Test: `packages/storage/src/repositories.test.ts`
- Create: `infra/docker-compose.yml`

- [ ] **Step 1: 写 repository 行为测试**

Create `packages/storage/src/repositories.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { makeId } from "@my-harness/core";
import { InMemoryRepositories } from "./repositories.js";

describe("Run repositories contract", () => {
  it("creates a run and lists its cases", async () => {
    const repos = new InMemoryRepositories();
    const runId = makeId("run");
    const caseId = makeId("case");

    await repos.runs.create({
      id: runId,
      projectId: "project_support",
      suiteId: "suite_regression",
      agentProfileId: "agent_fake",
      baselineRunId: null,
      status: "queued",
      triggeredBy: "cli",
      triggerType: "cli"
    });

    await repos.runCases.create({
      id: caseId,
      runId,
      scenarioId: "refund-policy",
      datasetItemId: "refund-policy:default",
      status: "queued",
      attempt: 0,
      metrics: {}
    });

    const cases = await repos.runCases.listByRun(runId);
    expect(cases).toHaveLength(1);
    expect(cases[0]?.id).toBe(caseId);
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/storage test`

Expected: FAIL，错误包含 `No projects matched the filters` 或 `Cannot find module './repositories.js'`。

- [ ] **Step 3: 创建 storage package**

Create `packages/storage/package.json`:

```json
{
  "name": "@my-harness/storage",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev"
  },
  "dependencies": {
    "@my-harness/core": "workspace:*",
    "@prisma/client": "^5.0.0",
    "prisma": "^5.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/storage/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

- [ ] **Step 4: 写 repository 契约与内存实现**

Create `packages/storage/src/repositories.ts`:

```ts
import type { Run, RunCase } from "@my-harness/core";

export type CreateRunInput = Omit<Run, "startedAt" | "finishedAt">;
export type CreateRunCaseInput = RunCase;

export interface RunRepository {
  create(input: CreateRunInput): Promise<Run>;
  get(id: string): Promise<Run | null>;
  updateStatus(id: string, status: string): Promise<void>;
}

export interface RunCaseRepository {
  create(input: CreateRunCaseInput): Promise<RunCase>;
  listByRun(runId: string): Promise<RunCase[]>;
  updateStatus(id: string, status: string): Promise<void>;
}

export interface Repositories {
  runs: RunRepository;
  runCases: RunCaseRepository;
}

export class InMemoryRepositories implements Repositories {
  private readonly runRows = new Map<string, Run>();
  private readonly caseRows = new Map<string, RunCase>();

  readonly runs: RunRepository = {
    create: async (input) => {
      const now = new Date();
      const row: Run = { ...input, startedAt: null, finishedAt: null };
      this.runRows.set(row.id, { ...row, startedAt: row.startedAt ?? now, finishedAt: row.finishedAt });
      return row;
    },
    get: async (id) => this.runRows.get(id) ?? null,
    updateStatus: async (id, status) => {
      const row = this.runRows.get(id);
      if (!row) throw new Error(`Run not found: ${id}`);
      this.runRows.set(id, { ...row, status });
    }
  };

  readonly runCases: RunCaseRepository = {
    create: async (input) => {
      this.caseRows.set(input.id, input);
      return input;
    },
    listByRun: async (runId) => [...this.caseRows.values()].filter((row) => row.runId === runId),
    updateStatus: async (id, status) => {
      const row = this.caseRows.get(id);
      if (!row) throw new Error(`Run case not found: ${id}`);
      this.caseRows.set(id, { ...row, status });
    }
  };
}
```

Create `packages/storage/src/index.ts`:

```ts
export type { CreateRunInput, CreateRunCaseInput, Repositories, RunRepository, RunCaseRepository } from "./repositories.js";
export { InMemoryRepositories } from "./repositories.js";
```

- [ ] **Step 5: 写 Prisma schema**

Create `packages/storage/prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Project {
  id        String   @id
  name      String
  slug      String   @unique
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  runs      Run[]
}

model Run {
  id             String    @id
  projectId      String
  suiteId        String
  agentProfileId String
  baselineRunId  String?
  status         String
  triggeredBy    String
  triggerType    String
  startedAt      DateTime?
  finishedAt     DateTime?
  summaryMetrics Json      @default("{}")
  createdAt      DateTime  @default(now())
  project        Project   @relation(fields: [projectId], references: [id])
  cases          RunCase[]

  @@index([projectId, createdAt])
  @@index([status])
}

model RunCase {
  id            String       @id
  runId         String
  scenarioId    String
  datasetItemId String
  status        String
  attempt       Int
  errorCode     String?
  errorMessage  String?
  metrics       Json         @default("{}")
  startedAt     DateTime?
  finishedAt    DateTime?
  run           Run          @relation(fields: [runId], references: [id])
  traceEvents   TraceEvent[]
  scores        Score[]
  artifacts     Artifact[]

  @@index([runId, status])
}

model TraceEvent {
  id             String   @id
  runCaseId      String
  sequence       Int
  type           String
  timestamp      DateTime
  payload        Json
  artifactId     String?
  redactionState String   @default("clean")
  runCase        RunCase  @relation(fields: [runCaseId], references: [id])

  @@unique([runCaseId, sequence])
  @@index([runCaseId, type])
}

model Score {
  id          String   @id
  runCaseId   String
  evaluatorId String
  score       Float
  pass        Boolean
  reason      String
  labels      Json     @default("[]")
  metrics     Json     @default("{}")
  runCase     RunCase  @relation(fields: [runCaseId], references: [id])

  @@index([runCaseId, evaluatorId])
}

model Artifact {
  id          String   @id
  runCaseId   String
  kind        String
  uri         String
  contentType String
  sizeBytes   Int
  sha256      String
  createdAt   DateTime @default(now())
  runCase     RunCase  @relation(fields: [runCaseId], references: [id])

  @@index([runCaseId, kind])
}
```

- [ ] **Step 6: 写 Prisma DB 入口和 repository 映射**

Create `packages/storage/src/db.ts`:

```ts
import { PrismaClient } from "@prisma/client";

export function createPrismaClient(): PrismaClient {
  return new PrismaClient();
}
```

Create `packages/storage/src/prisma-repositories.ts`:

```ts
import type { PrismaClient } from "@prisma/client";
import type { Run, RunCase } from "@my-harness/core";
import type { Repositories } from "./repositories.js";

export function createPrismaRepositories(prisma: PrismaClient): Repositories {
  return {
    runs: {
      create: async (input) => {
        await prisma.project.upsert({
          where: { id: input.projectId },
          update: {},
          create: { id: input.projectId, name: input.projectId, slug: input.projectId }
        });
        return prisma.run.create({ data: input }) as Promise<Run>;
      },
      get: async (id) => prisma.run.findUnique({ where: { id } }) as Promise<Run | null>,
      updateStatus: async (id, status) => {
        await prisma.run.update({ where: { id }, data: { status } });
      }
    },
    runCases: {
      create: async (input) => prisma.runCase.create({ data: input }) as Promise<RunCase>,
      listByRun: async (runId) => prisma.runCase.findMany({ where: { runId }, orderBy: { id: "asc" } }) as Promise<RunCase[]>,
      updateStatus: async (id, status) => {
        await prisma.runCase.update({ where: { id }, data: { status } });
      }
    }
  };
}
```

Modify `packages/storage/src/index.ts`:

```ts
export type { CreateRunInput, CreateRunCaseInput, Repositories, RunRepository, RunCaseRepository } from "./repositories.js";
export { InMemoryRepositories } from "./repositories.js";
export { createPrismaClient } from "./db.js";
export { createPrismaRepositories } from "./prisma-repositories.js";
```

- [ ] **Step 7: 写本地基础设施**

Create `infra/docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: harness
      POSTGRES_PASSWORD: harness
      POSTGRES_DB: harness
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U harness -d harness"]
      interval: 5s
      timeout: 3s
      retries: 20

  redis:
    image: redis:7
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 20
```

- [ ] **Step 8: 验证通过**

Run: `pnpm install && pnpm --filter @my-harness/storage test && pnpm --filter @my-harness/storage typecheck`

Expected: PASS，repository contract 测试通过，TypeScript exit code 为 `0`。

Run: `docker compose -f infra/docker-compose.yml up -d postgres redis && pnpm --filter @my-harness/storage prisma:generate`

Expected: Docker 服务健康，Prisma client 生成成功。

- [ ] **Step 9: Commit**

```bash
git add packages/storage infra/docker-compose.yml
git commit -m "feat: add storage repositories and prisma schema"
```

## Task 5: 实现 Artifact Store 与 Trace Writer

**Files:**
- Create: `packages/storage/src/artifact-store.ts`
- Modify: `packages/storage/src/index.ts`
- Create: `packages/worker/package.json`
- Create: `packages/worker/tsconfig.json`
- Create: `packages/worker/src/trace-writer.ts`
- Test: `packages/storage/src/artifact-store.test.ts`
- Test: `packages/worker/src/trace-writer.test.ts`

- [ ] **Step 1: 写失败测试**

Create `packages/storage/src/artifact-store.test.ts`:

```ts
import { mkdtemp, readFile } from "node:fs/promises";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { describe, expect, it } from "vitest";
import { LocalArtifactStore } from "./artifact-store.js";

describe("LocalArtifactStore", () => {
  it("writes artifacts under run/case scoped paths", async () => {
    const root = await mkdtemp(join(tmpdir(), "harness-artifacts-"));
    const store = new LocalArtifactStore(root);
    const artifact = await store.writeText({
      projectId: "project_support",
      runId: "run_abc",
      caseId: "case_abc",
      kind: "trace_payload",
      filename: "payload.json",
      contentType: "application/json",
      text: "{\"ok\":true}"
    });

    expect(artifact.uri).toContain("projects/project_support/runs/run_abc/cases/case_abc/artifacts/");
    expect(artifact.sha256).toMatch(/^[a-f0-9]{64}$/);
    await expect(readFile(artifact.uri, "utf8")).resolves.toBe("{\"ok\":true}");
  });
});
```

Create `packages/worker/src/trace-writer.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { InMemoryTraceWriter } from "./trace-writer.js";

describe("InMemoryTraceWriter", () => {
  it("assigns increasing sequence numbers", async () => {
    const writer = new InMemoryTraceWriter("case_abc");
    await writer.write("case_started", { attempt: 1 });
    await writer.write("stdout", { text: "hello" });

    const events = writer.events();
    expect(events.map((event) => event.sequence)).toEqual([1, 2]);
    expect(events[0]?.runCaseId).toBe("case_abc");
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/storage test -- src/artifact-store.test.ts && pnpm --filter @my-harness/worker test -- src/trace-writer.test.ts`

Expected: FAIL，错误包含 `Cannot find module './artifact-store.js'` 或 worker package 不存在。

- [ ] **Step 3: 实现 artifact store**

Create `packages/storage/src/artifact-store.ts`:

```ts
import { createHash } from "node:crypto";
import { mkdir, writeFile } from "node:fs/promises";
import { join } from "node:path";
import { makeId } from "@my-harness/core";

export interface WriteTextArtifactInput {
  projectId: string;
  runId: string;
  caseId: string;
  kind: string;
  filename: string;
  contentType: string;
  text: string;
}

export interface StoredArtifact {
  id: string;
  kind: string;
  uri: string;
  contentType: string;
  sizeBytes: number;
  sha256: string;
}

export class LocalArtifactStore {
  constructor(private readonly root: string) {}

  async writeText(input: WriteTextArtifactInput): Promise<StoredArtifact> {
    const id = makeId("artifact");
    const relativeDir = join(
      "projects",
      input.projectId,
      "runs",
      input.runId,
      "cases",
      input.caseId,
      "artifacts",
      id
    );
    const directory = join(this.root, relativeDir);
    await mkdir(directory, { recursive: true });
    const uri = join(directory, input.filename);
    await writeFile(uri, input.text, "utf8");
    return {
      id,
      kind: input.kind,
      uri,
      contentType: input.contentType,
      sizeBytes: Buffer.byteLength(input.text),
      sha256: createHash("sha256").update(input.text).digest("hex")
    };
  }
}
```

Modify `packages/storage/src/index.ts`:

```ts
export type { CreateRunInput, CreateRunCaseInput, Repositories, RunRepository, RunCaseRepository } from "./repositories.js";
export { InMemoryRepositories } from "./repositories.js";
export { createPrismaClient } from "./db.js";
export { createPrismaRepositories } from "./prisma-repositories.js";
export { LocalArtifactStore } from "./artifact-store.js";
export type { StoredArtifact, WriteTextArtifactInput } from "./artifact-store.js";
```

- [ ] **Step 4: 创建 worker package 和 trace writer**

Create `packages/worker/package.json`:

```json
{
  "name": "@my-harness/worker",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run"
  },
  "dependencies": {
    "@my-harness/core": "workspace:*",
    "@my-harness/storage": "workspace:*"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/worker/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

Create `packages/worker/src/trace-writer.ts`:

```ts
import { makeId, type TraceEvent, type TraceEventType } from "@my-harness/core";

export interface TraceWriter {
  write(type: TraceEventType, payload: Record<string, unknown>, artifactId?: string): Promise<TraceEvent>;
}

export class InMemoryTraceWriter implements TraceWriter {
  private sequence = 0;
  private readonly rows: TraceEvent[] = [];

  constructor(private readonly runCaseId: string) {}

  async write(type: TraceEventType, payload: Record<string, unknown>, artifactId?: string): Promise<TraceEvent> {
    const event: TraceEvent = {
      id: makeId("evt"),
      runCaseId: this.runCaseId,
      sequence: ++this.sequence,
      type,
      timestamp: new Date().toISOString(),
      payload,
      ...(artifactId ? { artifactId } : {})
    };
    this.rows.push(event);
    return event;
  }

  events(): TraceEvent[] {
    return [...this.rows];
  }
}
```

Create `packages/worker/src/index.ts`:

```ts
export { InMemoryTraceWriter } from "./trace-writer.js";
export type { TraceWriter } from "./trace-writer.js";
```

- [ ] **Step 5: 验证通过**

Run: `pnpm install && pnpm --filter @my-harness/storage test && pnpm --filter @my-harness/worker test && pnpm --filter @my-harness/worker typecheck`

Expected: PASS，artifact store 和 trace writer 测试通过。

- [ ] **Step 6: Commit**

```bash
git add packages/storage packages/worker
git commit -m "feat: add artifact store and trace writer"
```

## Task 6: 实现 Agent Adapter 与 Evaluator

**Files:**
- Create: `packages/adapters/package.json`
- Create: `packages/adapters/tsconfig.json`
- Create: `packages/adapters/src/base.ts`
- Create: `packages/adapters/src/fake-agent.ts`
- Create: `packages/adapters/src/local-process.ts`
- Create: `packages/adapters/src/openai-compatible.ts`
- Create: `packages/adapters/src/index.ts`
- Create: `packages/evaluators/package.json`
- Create: `packages/evaluators/tsconfig.json`
- Create: `packages/evaluators/src/base.ts`
- Create: `packages/evaluators/src/rule.ts`
- Create: `packages/evaluators/src/program.ts`
- Create: `packages/evaluators/src/runner.ts`
- Create: `packages/evaluators/src/index.ts`
- Test: `packages/adapters/src/fake-agent.test.ts`
- Test: `packages/evaluators/src/rule.test.ts`

- [ ] **Step 1: 写失败测试**

Create `packages/adapters/src/fake-agent.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { FakeAgentAdapter } from "./fake-agent.js";
import { InMemoryTraceWriter } from "@my-harness/worker";

describe("FakeAgentAdapter", () => {
  it("emits a final answer with policy language", async () => {
    const traceWriter = new InMemoryTraceWriter("case_abc");
    const adapter = new FakeAgentAdapter();
    const events = [];

    for await (const event of adapter.run({
      projectId: "project_support",
      runId: "run_abc",
      caseId: "case_abc",
      input: { userMessage: "Can I get a refund?" },
      workspacePath: "/tmp/case_abc",
      deadlineAt: new Date(Date.now() + 60_000),
      attempt: 1,
      traceWriter
    })) {
      events.push(event);
    }

    expect(events.some((event) => event.type === "model_response")).toBe(true);
    expect(events.at(-1)?.payload).toMatchObject({ answer: expect.stringContaining("refund policy") });
  });
});
```

Create `packages/evaluators/src/rule.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { RuleEvaluator } from "./rule.js";

describe("RuleEvaluator", () => {
  it("passes when required substrings exist and forbidden substrings are absent", async () => {
    const evaluator = new RuleEvaluator({
      id: "policy",
      requiredSubstrings: ["refund", "policy"],
      forbiddenSubstrings: ["guaranteed refund"],
      maxCostUsd: 0.05,
      maxLatencyMs: 30000
    });

    const score = await evaluator.evaluate({
      answer: "The refund policy depends on the purchase window.",
      metrics: { costUsd: 0.01, latencyMs: 1000 }
    });

    expect(score.pass).toBe(true);
    expect(score.score).toBe(1);
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/adapters test && pnpm --filter @my-harness/evaluators test`

Expected: FAIL，adapter/evaluator package 不存在或模块不存在。

- [ ] **Step 3: 创建 adapters package**

Create `packages/adapters/package.json`:

```json
{
  "name": "@my-harness/adapters",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run"
  },
  "dependencies": {
    "@my-harness/core": "workspace:*",
    "@my-harness/worker": "workspace:*"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/adapters/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

Create `packages/adapters/src/base.ts`:

```ts
import type { TraceEvent } from "@my-harness/core";
import type { TraceWriter } from "@my-harness/worker";

export interface AgentRunContext {
  projectId: string;
  runId: string;
  caseId: string;
  input: unknown;
  workspacePath: string;
  deadlineAt: Date;
  attempt: number;
  traceWriter: TraceWriter;
}

export interface AgentAdapter {
  run(context: AgentRunContext): AsyncIterable<TraceEvent>;
}
```

Create `packages/adapters/src/fake-agent.ts`:

```ts
import type { TraceEvent } from "@my-harness/core";
import type { AgentAdapter, AgentRunContext } from "./base.js";

export class FakeAgentAdapter implements AgentAdapter {
  async *run(context: AgentRunContext): AsyncIterable<TraceEvent> {
    yield await context.traceWriter.write("case_started", { attempt: context.attempt });
    yield await context.traceWriter.write("model_request", { input: context.input });
    const answer = "The refund policy depends on the purchase window. Please check the policy window and share the order details for the next step.";
    yield await context.traceWriter.write("model_response", {
      answer,
      usage: { inputTokens: 20, outputTokens: 30 },
      costUsd: 0.001
    });
    yield await context.traceWriter.write("case_finished", { answer });
  }
}
```

Create `packages/adapters/src/local-process.ts`:

```ts
import { spawn } from "node:child_process";
import type { TraceEvent } from "@my-harness/core";
import type { AgentAdapter, AgentRunContext } from "./base.js";

export class LocalProcessAdapter implements AgentAdapter {
  constructor(private readonly command: string, private readonly args: string[] = []) {}

  async *run(context: AgentRunContext): AsyncIterable<TraceEvent> {
    yield await context.traceWriter.write("case_started", { attempt: context.attempt });
    const child = spawn(this.command, this.args, {
      cwd: context.workspacePath,
      env: { ...process.env, HARNESS_INPUT: JSON.stringify(context.input) },
      stdio: ["ignore", "pipe", "pipe"]
    });

    let stdout = "";
    let stderr = "";
    child.stdout.on("data", (chunk) => {
      stdout += chunk.toString();
    });
    child.stderr.on("data", (chunk) => {
      stderr += chunk.toString();
    });

    const exitCode = await new Promise<number | null>((resolve) => child.on("close", resolve));
    if (stdout) yield await context.traceWriter.write("stdout", { text: stdout });
    if (stderr) yield await context.traceWriter.write("stderr", { text: stderr });
    if (exitCode !== 0) {
      yield await context.traceWriter.write("error", { message: "Local process failed", exitCode });
      return;
    }
    yield await context.traceWriter.write("case_finished", { answer: stdout.trim() });
  }
}
```

Create `packages/adapters/src/openai-compatible.ts`:

```ts
import type { TraceEvent } from "@my-harness/core";
import type { AgentAdapter, AgentRunContext } from "./base.js";

export interface OpenAICompatibleOptions {
  baseUrl: string;
  apiKey: string;
  model: string;
}

export class OpenAICompatibleAdapter implements AgentAdapter {
  constructor(private readonly options: OpenAICompatibleOptions) {}

  async *run(context: AgentRunContext): AsyncIterable<TraceEvent> {
    yield await context.traceWriter.write("case_started", { attempt: context.attempt });
    const body = {
      model: this.options.model,
      messages: [{ role: "user", content: JSON.stringify(context.input) }]
    };
    yield await context.traceWriter.write("model_request", { body: { ...body, messages: "[redacted-in-summary]" } });
    const response = await fetch(`${this.options.baseUrl}/chat/completions`, {
      method: "POST",
      headers: {
        "content-type": "application/json",
        authorization: `Bearer ${this.options.apiKey}`
      },
      body: JSON.stringify(body)
    });
    if (!response.ok) {
      yield await context.traceWriter.write("error", { message: "Model provider failed", status: response.status });
      return;
    }
    const json = (await response.json()) as { choices?: Array<{ message?: { content?: string } }>; usage?: unknown };
    const answer = json.choices?.[0]?.message?.content ?? "";
    yield await context.traceWriter.write("model_response", { answer, usage: json.usage ?? {} });
    yield await context.traceWriter.write("case_finished", { answer });
  }
}
```

Create `packages/adapters/src/index.ts`:

```ts
export type { AgentAdapter, AgentRunContext } from "./base.js";
export { FakeAgentAdapter } from "./fake-agent.js";
export { LocalProcessAdapter } from "./local-process.js";
export { OpenAICompatibleAdapter } from "./openai-compatible.js";
export type { OpenAICompatibleOptions } from "./openai-compatible.js";
```

- [ ] **Step 4: 创建 evaluators package**

Create `packages/evaluators/package.json`:

```json
{
  "name": "@my-harness/evaluators",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run"
  },
  "dependencies": {
    "@my-harness/core": "workspace:*"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/evaluators/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

Create `packages/evaluators/src/base.ts`:

```ts
import type { Score } from "@my-harness/core";

export interface EvaluationInput {
  answer: string;
  metrics: Record<string, number>;
  artifacts?: Record<string, string>;
}

export interface Evaluator {
  id: string;
  evaluate(input: EvaluationInput): Promise<Score>;
}
```

Create `packages/evaluators/src/rule.ts`:

```ts
import type { Score } from "@my-harness/core";
import type { EvaluationInput, Evaluator } from "./base.js";

export interface RuleEvaluatorConfig {
  id: string;
  requiredSubstrings?: string[];
  forbiddenSubstrings?: string[];
  maxCostUsd?: number;
  maxLatencyMs?: number;
}

export class RuleEvaluator implements Evaluator {
  readonly id: string;

  constructor(private readonly config: RuleEvaluatorConfig) {
    this.id = config.id;
  }

  async evaluate(input: EvaluationInput): Promise<Score> {
    const failures: string[] = [];
    for (const required of this.config.requiredSubstrings ?? []) {
      if (!input.answer.toLowerCase().includes(required.toLowerCase())) {
        failures.push(`Missing required substring: ${required}`);
      }
    }
    for (const forbidden of this.config.forbiddenSubstrings ?? []) {
      if (input.answer.toLowerCase().includes(forbidden.toLowerCase())) {
        failures.push(`Found forbidden substring: ${forbidden}`);
      }
    }
    if (this.config.maxCostUsd !== undefined && (input.metrics.costUsd ?? 0) > this.config.maxCostUsd) {
      failures.push(`Cost exceeds maxCostUsd: ${input.metrics.costUsd}`);
    }
    if (this.config.maxLatencyMs !== undefined && (input.metrics.latencyMs ?? 0) > this.config.maxLatencyMs) {
      failures.push(`Latency exceeds maxLatencyMs: ${input.metrics.latencyMs}`);
    }
    return {
      evaluatorId: this.id,
      score: failures.length === 0 ? 1 : 0,
      pass: failures.length === 0,
      reason: failures.length === 0 ? "All rule checks passed." : failures.join("; "),
      labels: failures.length === 0 ? ["rule_pass"] : ["rule_fail"],
      metrics: input.metrics
    };
  }
}
```

Create `packages/evaluators/src/program.ts`:

```ts
import { pathToFileURL } from "node:url";
import type { Score } from "@my-harness/core";
import type { EvaluationInput, Evaluator } from "./base.js";

export class ProgramEvaluator implements Evaluator {
  constructor(readonly id: string, private readonly scriptPath: string) {}

  async evaluate(input: EvaluationInput): Promise<Score> {
    const mod = (await import(pathToFileURL(this.scriptPath).href)) as {
      evaluate: (input: EvaluationInput) => Promise<Score> | Score;
    };
    return mod.evaluate(input);
  }
}
```

Create `packages/evaluators/src/runner.ts`:

```ts
import type { Score } from "@my-harness/core";
import type { EvaluationInput, Evaluator } from "./base.js";

export async function runEvaluators(evaluators: Evaluator[], input: EvaluationInput): Promise<Score[]> {
  const scores: Score[] = [];
  for (const evaluator of evaluators) {
    scores.push(await evaluator.evaluate(input));
  }
  return scores;
}
```

Create `packages/evaluators/src/index.ts`:

```ts
export type { EvaluationInput, Evaluator } from "./base.js";
export { RuleEvaluator } from "./rule.js";
export type { RuleEvaluatorConfig } from "./rule.js";
export { ProgramEvaluator } from "./program.js";
export { runEvaluators } from "./runner.js";
```

- [ ] **Step 5: 验证通过**

Run: `pnpm install && pnpm --filter @my-harness/adapters test && pnpm --filter @my-harness/evaluators test && pnpm --filter @my-harness/adapters typecheck && pnpm --filter @my-harness/evaluators typecheck`

Expected: PASS，fake adapter 和 rule evaluator 测试通过。

- [ ] **Step 6: Commit**

```bash
git add packages/adapters packages/evaluators
git commit -m "feat: add agent adapters and evaluators"
```

## Task 7: 实现 Control Plane 的 Run 创建、Case 展开、Gate 与 Baseline Comparison

**Files:**
- Create: `packages/control-plane/package.json`
- Create: `packages/control-plane/tsconfig.json`
- Create: `packages/control-plane/src/runs.ts`
- Create: `packages/control-plane/src/gates.ts`
- Create: `packages/control-plane/src/comparison.ts`
- Create: `packages/control-plane/src/index.ts`
- Test: `packages/control-plane/src/runs.test.ts`
- Test: `packages/control-plane/src/gates.test.ts`
- Test: `packages/control-plane/src/comparison.test.ts`

- [ ] **Step 1: 写失败测试**

Create `packages/control-plane/src/runs.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { loadHarnessConfig } from "@my-harness/core";
import { InMemoryRepositories } from "@my-harness/storage";
import { createRunFromConfig } from "./runs.js";

describe("createRunFromConfig", () => {
  it("creates one run case per scenario", async () => {
    const { config, configHash } = await loadHarnessConfig("examples/support-agent/harness.yaml");
    const repos = new InMemoryRepositories();
    const result = await createRunFromConfig({
      repos,
      config,
      configHash,
      suiteId: "regression-basic",
      agentProfileId: "fake-support-agent",
      triggeredBy: "cli",
      triggerType: "cli"
    });

    const cases = await repos.runCases.listByRun(result.run.id);
    expect(cases).toHaveLength(1);
    expect(cases[0]?.scenarioId).toBe("refund-policy");
  });
});
```

Create `packages/control-plane/src/gates.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { evaluateGate } from "./gates.js";

describe("evaluateGate", () => {
  it("fails when pass rate is below policy", () => {
    const result = evaluateGate({
      gate: { minPassRate: 1, requiredTags: {} },
      cases: [
        { caseId: "case_1", pass: true, tags: ["policy"], costUsd: 0.01 },
        { caseId: "case_2", pass: false, tags: ["policy"], costUsd: 0.01 }
      ]
    });

    expect(result.pass).toBe(false);
    expect(result.reason).toContain("pass rate 0.5 is below required 1");
  });
});
```

Create `packages/control-plane/src/comparison.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { compareCaseScores } from "./comparison.js";

describe("compareCaseScores", () => {
  it("marks a passing baseline to failing candidate as regression", () => {
    const report = compareCaseScores({
      baseline: [{ scenarioId: "refund-policy", pass: true, score: 1 }],
      candidate: [{ scenarioId: "refund-policy", pass: false, score: 0 }]
    });

    expect(report.regressions).toEqual([{ scenarioId: "refund-policy", baselineScore: 1, candidateScore: 0 }]);
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/control-plane test`

Expected: FAIL，control-plane package 或模块不存在。

- [ ] **Step 3: 创建 control-plane package**

Create `packages/control-plane/package.json`:

```json
{
  "name": "@my-harness/control-plane",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run"
  },
  "dependencies": {
    "@my-harness/core": "workspace:*",
    "@my-harness/storage": "workspace:*"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/control-plane/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

- [ ] **Step 4: 实现 run 创建与 case 展开**

Create `packages/control-plane/src/runs.ts`:

```ts
import { makeId, type HarnessConfig } from "@my-harness/core";
import type { Repositories } from "@my-harness/storage";

export interface CreateRunFromConfigInput {
  repos: Repositories;
  config: HarnessConfig;
  configHash: string;
  suiteId: string;
  agentProfileId: string;
  baselineRunId?: string | null;
  triggeredBy: string;
  triggerType: "cli" | "api" | "ci";
}

export async function createRunFromConfig(input: CreateRunFromConfigInput) {
  const suite = input.config.suites.find((item) => item.id === input.suiteId);
  if (!suite) throw new Error(`Suite not found: ${input.suiteId}`);
  const agent = input.config.agents.find((item) => item.id === input.agentProfileId);
  if (!agent) throw new Error(`Agent profile not found: ${input.agentProfileId}`);

  const run = await input.repos.runs.create({
    id: makeId("run"),
    projectId: `project_${input.config.project}`,
    suiteId: suite.id,
    agentProfileId: agent.id,
    baselineRunId: input.baselineRunId ?? null,
    status: "queued",
    triggeredBy: input.triggeredBy,
    triggerType: input.triggerType
  });

  for (const scenario of suite.scenarios) {
    await input.repos.runCases.create({
      id: makeId("case"),
      runId: run.id,
      scenarioId: scenario.id,
      datasetItemId: `${scenario.id}:default`,
      status: "queued",
      attempt: 0,
      metrics: { configHash: input.configHash }
    });
  }

  return { run };
}
```

- [ ] **Step 5: 实现 gate 与 comparison**

Create `packages/control-plane/src/gates.ts`:

```ts
import type { GateConfig } from "@my-harness/core";

export interface GateCaseResult {
  caseId: string;
  pass: boolean;
  tags: string[];
  costUsd: number;
}

export interface GateEvaluationInput {
  gate: GateConfig;
  cases: GateCaseResult[];
}

export interface GateEvaluationResult {
  pass: boolean;
  reason: string;
  metrics: {
    passRate: number;
    avgCostUsd: number;
  };
}

export function evaluateGate(input: GateEvaluationInput): GateEvaluationResult {
  const total = input.cases.length;
  const passed = input.cases.filter((item) => item.pass).length;
  const passRate = total === 0 ? 0 : passed / total;
  const avgCostUsd = total === 0 ? 0 : input.cases.reduce((sum, item) => sum + item.costUsd, 0) / total;
  const failures: string[] = [];

  if (passRate < input.gate.minPassRate) {
    failures.push(`pass rate ${passRate} is below required ${input.gate.minPassRate}`);
  }
  if (input.gate.maxAvgCostUsd !== undefined && avgCostUsd > input.gate.maxAvgCostUsd) {
    failures.push(`avg cost ${avgCostUsd} is above required ${input.gate.maxAvgCostUsd}`);
  }

  for (const [tag, policy] of Object.entries(input.gate.requiredTags)) {
    const tagged = input.cases.filter((item) => item.tags.includes(tag));
    const taggedPassRate = tagged.length === 0 ? 0 : tagged.filter((item) => item.pass).length / tagged.length;
    if (taggedPassRate < policy.minPassRate) {
      failures.push(`tag ${tag} pass rate ${taggedPassRate} is below required ${policy.minPassRate}`);
    }
  }

  return {
    pass: failures.length === 0,
    reason: failures.length === 0 ? "Gate passed." : failures.join("; "),
    metrics: { passRate, avgCostUsd }
  };
}
```

Create `packages/control-plane/src/comparison.ts`:

```ts
export interface CaseScoreSummary {
  scenarioId: string;
  pass: boolean;
  score: number;
}

export interface ComparisonReport {
  regressions: Array<{ scenarioId: string; baselineScore: number; candidateScore: number }>;
  improvements: Array<{ scenarioId: string; baselineScore: number; candidateScore: number }>;
}

export function compareCaseScores(input: {
  baseline: CaseScoreSummary[];
  candidate: CaseScoreSummary[];
}): ComparisonReport {
  const baselineByScenario = new Map(input.baseline.map((item) => [item.scenarioId, item]));
  const regressions: ComparisonReport["regressions"] = [];
  const improvements: ComparisonReport["improvements"] = [];

  for (const candidate of input.candidate) {
    const baseline = baselineByScenario.get(candidate.scenarioId);
    if (!baseline) continue;
    if (baseline.pass && !candidate.pass) {
      regressions.push({ scenarioId: candidate.scenarioId, baselineScore: baseline.score, candidateScore: candidate.score });
    }
    if (!baseline.pass && candidate.pass) {
      improvements.push({ scenarioId: candidate.scenarioId, baselineScore: baseline.score, candidateScore: candidate.score });
    }
  }

  return { regressions, improvements };
}
```

Create `packages/control-plane/src/index.ts`:

```ts
export { createRunFromConfig } from "./runs.js";
export type { CreateRunFromConfigInput } from "./runs.js";
export { evaluateGate } from "./gates.js";
export type { GateCaseResult, GateEvaluationInput, GateEvaluationResult } from "./gates.js";
export { compareCaseScores } from "./comparison.js";
export type { CaseScoreSummary, ComparisonReport } from "./comparison.js";
```

- [ ] **Step 6: 验证通过**

Run: `pnpm install && pnpm --filter @my-harness/control-plane test && pnpm --filter @my-harness/control-plane typecheck`

Expected: PASS，run expansion、gate、comparison 测试通过。

- [ ] **Step 7: Commit**

```bash
git add packages/control-plane
git commit -m "feat: add control plane run orchestration"
```

## Task 8: 实现 Fastify API

**Files:**
- Create: `packages/api/package.json`
- Create: `packages/api/tsconfig.json`
- Create: `packages/api/src/app.ts`
- Create: `packages/api/src/routes/health.ts`
- Create: `packages/api/src/routes/runs.ts`
- Create: `packages/api/src/server.ts`
- Create: `packages/api/src/index.ts`
- Test: `packages/api/src/app.test.ts`

- [ ] **Step 1: 写失败测试**

Create `packages/api/src/app.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { buildApp } from "./app.js";

describe("API app", () => {
  it("responds to health checks", async () => {
    const app = buildApp();
    const response = await app.inject({ method: "GET", url: "/health" });
    expect(response.statusCode).toBe(200);
    expect(response.json()).toEqual({ ok: true });
  });

  it("creates a run from a config path", async () => {
    const app = buildApp();
    const response = await app.inject({
      method: "POST",
      url: "/api/runs",
      payload: {
        configPath: "examples/support-agent/harness.yaml",
        suiteId: "regression-basic",
        agentProfileId: "fake-support-agent",
        triggeredBy: "api"
      }
    });
    expect(response.statusCode).toBe(201);
    expect(response.json()).toMatchObject({ status: "queued", suiteId: "regression-basic" });
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/api test`

Expected: FAIL，api package 或 `buildApp` 不存在。

- [ ] **Step 3: 创建 api package**

Create `packages/api/package.json`:

```json
{
  "name": "@my-harness/api",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run",
    "dev": "tsx src/server.ts"
  },
  "dependencies": {
    "@my-harness/control-plane": "workspace:*",
    "@my-harness/core": "workspace:*",
    "@my-harness/storage": "workspace:*",
    "fastify": "^5.0.0",
    "zod": "^3.23.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/api/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

- [ ] **Step 4: 写 Fastify app 与路由**

Create `packages/api/src/routes/health.ts`:

```ts
import type { FastifyInstance } from "fastify";

export async function registerHealthRoutes(app: FastifyInstance): Promise<void> {
  app.get("/health", async () => ({ ok: true }));
}
```

Create `packages/api/src/routes/runs.ts`:

```ts
import type { FastifyInstance } from "fastify";
import { z } from "zod";
import { createRunFromConfig } from "@my-harness/control-plane";
import { loadHarnessConfig } from "@my-harness/core";
import { InMemoryRepositories } from "@my-harness/storage";

const CreateRunRequestSchema = z.object({
  configPath: z.string().min(1),
  suiteId: z.string().min(1),
  agentProfileId: z.string().min(1),
  triggeredBy: z.string().min(1).default("api")
});

export async function registerRunRoutes(app: FastifyInstance): Promise<void> {
  const repos = new InMemoryRepositories();

  app.post("/api/runs", async (request, reply) => {
    const body = CreateRunRequestSchema.parse(request.body);
    const { config, configHash } = await loadHarnessConfig(body.configPath);
    const result = await createRunFromConfig({
      repos,
      config,
      configHash,
      suiteId: body.suiteId,
      agentProfileId: body.agentProfileId,
      triggeredBy: body.triggeredBy,
      triggerType: "api"
    });
    return reply.code(201).send(result.run);
  });

  app.get("/api/runs/:runId", async (request, reply) => {
    const params = z.object({ runId: z.string().min(1) }).parse(request.params);
    const run = await repos.runs.get(params.runId);
    if (!run) return reply.code(404).send({ error: "run_not_found" });
    return run;
  });
}
```

Create `packages/api/src/app.ts`:

```ts
import Fastify from "fastify";
import { registerHealthRoutes } from "./routes/health.js";
import { registerRunRoutes } from "./routes/runs.js";

export function buildApp() {
  const app = Fastify({ logger: false });
  void app.register(registerHealthRoutes);
  void app.register(registerRunRoutes);
  return app;
}
```

Create `packages/api/src/server.ts`:

```ts
import { buildApp } from "./app.js";

const port = Number(process.env.PORT ?? 4317);
const host = process.env.HOST ?? "127.0.0.1";
const app = buildApp();

await app.listen({ port, host });
console.log(`AI Harness API listening on http://${host}:${port}`);
```

Create `packages/api/src/index.ts`:

```ts
export { buildApp } from "./app.js";
```

- [ ] **Step 5: 验证通过**

Run: `pnpm install && pnpm --filter @my-harness/api test && pnpm --filter @my-harness/api typecheck`

Expected: PASS，health 和 create run API 测试通过。

- [ ] **Step 6: Commit**

```bash
git add packages/api
git commit -m "feat: add fastify api"
```

## Task 9: 实现 Worker Executor、Sandbox Policy 与 BullMQ Worker

**Files:**
- Create: `packages/sandbox/package.json`
- Create: `packages/sandbox/tsconfig.json`
- Create: `packages/sandbox/src/policies.ts`
- Create: `packages/sandbox/src/docker-manager.ts`
- Create: `packages/sandbox/src/index.ts`
- Create: `packages/worker/src/executor.ts`
- Create: `packages/worker/src/worker.ts`
- Modify: `packages/worker/src/index.ts`
- Modify: `packages/worker/package.json`
- Test: `packages/sandbox/src/policies.test.ts`
- Test: `packages/worker/src/executor.test.ts`

- [ ] **Step 1: 写失败测试**

Create `packages/sandbox/src/policies.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { buildDockerRunPolicy } from "./policies.js";

describe("buildDockerRunPolicy", () => {
  it("defaults to disabled network and resource limits", () => {
    const policy = buildDockerRunPolicy({ workspacePath: "/tmp/case_abc" });
    expect(policy.NetworkDisabled).toBe(true);
    expect(policy.HostConfig.Memory).toBe(512 * 1024 * 1024);
    expect(policy.HostConfig.ReadonlyRootfs).toBe(true);
  });
});
```

Create `packages/worker/src/executor.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { FakeAgentAdapter } from "@my-harness/adapters";
import { RuleEvaluator } from "@my-harness/evaluators";
import { executeCase } from "./executor.js";

describe("executeCase", () => {
  it("runs an agent and evaluates the final answer", async () => {
    const result = await executeCase({
      projectId: "project_support",
      runId: "run_abc",
      caseId: "case_abc",
      input: { userMessage: "Can I get a refund?" },
      workspacePath: "/tmp/case_abc",
      adapter: new FakeAgentAdapter(),
      evaluators: [
        new RuleEvaluator({
          id: "policy",
          requiredSubstrings: ["refund", "policy"],
          forbiddenSubstrings: ["guaranteed refund"]
        })
      ]
    });

    expect(result.status).toBe("succeeded");
    expect(result.scores[0]?.pass).toBe(true);
    expect(result.events.length).toBeGreaterThan(0);
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/sandbox test && pnpm --filter @my-harness/worker test -- src/executor.test.ts`

Expected: FAIL，sandbox package 或 executor 不存在。

- [ ] **Step 3: 创建 sandbox package**

Create `packages/sandbox/package.json`:

```json
{
  "name": "@my-harness/sandbox",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run"
  },
  "dependencies": {
    "dockerode": "^4.0.0"
  },
  "devDependencies": {
    "@types/dockerode": "^3.3.0",
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/sandbox/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

Create `packages/sandbox/src/policies.ts`:

```ts
export interface DockerRunPolicyInput {
  workspacePath: string;
  image?: string;
  networkEnabled?: boolean;
  memoryBytes?: number;
  cpuShares?: number;
}

export function buildDockerRunPolicy(input: DockerRunPolicyInput) {
  return {
    Image: input.image ?? "node:22-bookworm-slim",
    WorkingDir: "/workspace",
    NetworkDisabled: input.networkEnabled !== true,
    HostConfig: {
      Binds: [`${input.workspacePath}:/workspace:rw`],
      ReadonlyRootfs: true,
      Memory: input.memoryBytes ?? 512 * 1024 * 1024,
      CpuShares: input.cpuShares ?? 512,
      PidsLimit: 128
    }
  };
}
```

Create `packages/sandbox/src/docker-manager.ts`:

```ts
import Docker from "dockerode";
import { buildDockerRunPolicy, type DockerRunPolicyInput } from "./policies.js";

export class DockerSandboxManager {
  private readonly docker = new Docker();

  async run(input: DockerRunPolicyInput & { command: string[] }): Promise<number> {
    const container = await this.docker.createContainer({
      ...buildDockerRunPolicy(input),
      Cmd: input.command
    });
    await container.start();
    const result = await container.wait();
    await container.remove({ force: true });
    return result.StatusCode;
  }
}
```

Create `packages/sandbox/src/index.ts`:

```ts
export { buildDockerRunPolicy } from "./policies.js";
export type { DockerRunPolicyInput } from "./policies.js";
export { DockerSandboxManager } from "./docker-manager.js";
```

- [ ] **Step 4: 实现 executor 和 BullMQ worker**

Modify `packages/worker/package.json` dependencies:

```json
{
  "dependencies": {
    "@my-harness/adapters": "workspace:*",
    "@my-harness/core": "workspace:*",
    "@my-harness/evaluators": "workspace:*",
    "@my-harness/storage": "workspace:*",
    "bullmq": "^5.0.0",
    "ioredis": "^5.0.0"
  }
}
```

Create `packages/worker/src/executor.ts`:

```ts
import type { Score, TraceEvent } from "@my-harness/core";
import type { AgentAdapter } from "@my-harness/adapters";
import type { Evaluator } from "@my-harness/evaluators";
import { InMemoryTraceWriter } from "./trace-writer.js";

export interface ExecuteCaseInput {
  projectId: string;
  runId: string;
  caseId: string;
  input: unknown;
  workspacePath: string;
  adapter: AgentAdapter;
  evaluators: Evaluator[];
}

export interface ExecuteCaseResult {
  status: "succeeded" | "failed";
  answer: string;
  events: TraceEvent[];
  scores: Score[];
}

export async function executeCase(input: ExecuteCaseInput): Promise<ExecuteCaseResult> {
  const traceWriter = new InMemoryTraceWriter(input.caseId);
  let answer = "";

  for await (const event of input.adapter.run({
    projectId: input.projectId,
    runId: input.runId,
    caseId: input.caseId,
    input: input.input,
    workspacePath: input.workspacePath,
    deadlineAt: new Date(Date.now() + 60_000),
    attempt: 1,
    traceWriter
  })) {
    if (event.type === "case_finished" && typeof event.payload.answer === "string") {
      answer = event.payload.answer;
    }
  }

  const scores: Score[] = [];
  for (const evaluator of input.evaluators) {
    scores.push(await evaluator.evaluate({ answer, metrics: { costUsd: 0.001, latencyMs: 1000 } }));
  }

  return {
    status: scores.every((score) => score.pass) ? "succeeded" : "failed",
    answer,
    events: traceWriter.events(),
    scores
  };
}
```

Create `packages/worker/src/worker.ts`:

```ts
import { Worker } from "bullmq";
import IORedis from "ioredis";
import { FakeAgentAdapter } from "@my-harness/adapters";
import { RuleEvaluator } from "@my-harness/evaluators";
import { executeCase } from "./executor.js";

export interface HarnessCaseJob {
  projectId: string;
  runId: string;
  caseId: string;
  input: unknown;
  workspacePath: string;
}

export function startWorker(redisUrl: string): Worker<HarnessCaseJob> {
  const connection = new IORedis(redisUrl, { maxRetriesPerRequest: null });
  return new Worker<HarnessCaseJob>(
    "harness-cases",
    async (job) =>
      executeCase({
        ...job.data,
        adapter: new FakeAgentAdapter(),
        evaluators: [new RuleEvaluator({ id: "default", requiredSubstrings: ["refund"] })]
      }),
    { connection }
  );
}
```

Modify `packages/worker/src/index.ts`:

```ts
export { InMemoryTraceWriter } from "./trace-writer.js";
export type { TraceWriter } from "./trace-writer.js";
export { executeCase } from "./executor.js";
export type { ExecuteCaseInput, ExecuteCaseResult } from "./executor.js";
export { startWorker } from "./worker.js";
export type { HarnessCaseJob } from "./worker.js";
```

- [ ] **Step 5: 验证通过**

Run: `pnpm install && pnpm --filter @my-harness/sandbox test && pnpm --filter @my-harness/worker test && pnpm --filter @my-harness/sandbox typecheck && pnpm --filter @my-harness/worker typecheck`

Expected: PASS，sandbox policy 和 executor 测试通过。

- [ ] **Step 6: Commit**

```bash
git add packages/sandbox packages/worker
git commit -m "feat: add worker executor and sandbox policy"
```

## Task 10: 实现 CLI 的 init、run、gate、compare

**Files:**
- Create: `packages/cli/package.json`
- Create: `packages/cli/tsconfig.json`
- Create: `packages/cli/src/main.ts`
- Create: `packages/cli/src/commands/init.ts`
- Create: `packages/cli/src/commands/run.ts`
- Create: `packages/cli/src/commands/gate.ts`
- Create: `packages/cli/src/commands/compare.ts`
- Create: `packages/cli/src/index.ts`
- Test: `packages/cli/src/main.test.ts`

- [ ] **Step 1: 写失败测试**

Create `packages/cli/src/main.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { createCli } from "./main.js";

describe("CLI", () => {
  it("prints version", async () => {
    const output: string[] = [];
    const program = createCli({ write: (text) => output.push(text) });
    await program.parseAsync(["node", "harness", "--version"]);
    expect(output.join("")).toContain("0.1.0");
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm --filter @my-harness/cli test`

Expected: FAIL，cli package 或 `createCli` 不存在。

- [ ] **Step 3: 创建 cli package**

Create `packages/cli/package.json`:

```json
{
  "name": "@my-harness/cli",
  "version": "0.1.0",
  "type": "module",
  "bin": {
    "harness": "dist/main.js"
  },
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "vitest run",
    "dev": "tsx src/main.ts"
  },
  "dependencies": {
    "@my-harness/control-plane": "workspace:*",
    "@my-harness/core": "workspace:*",
    "@my-harness/storage": "workspace:*",
    "@my-harness/worker": "workspace:*",
    "commander": "^12.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

Create `packages/cli/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*.ts"]
}
```

- [ ] **Step 4: 写 CLI 命令**

Create `packages/cli/src/commands/init.ts`:

```ts
import { mkdir, writeFile } from "node:fs/promises";

export async function initCommand(targetDir: string): Promise<void> {
  await mkdir(targetDir, { recursive: true });
  await writeFile(
    `${targetDir}/harness.yaml`,
    `version: 1
project: support-agent
suites:
  - id: regression-basic
    name: Support Agent Basic Regression
    scenarios:
      - id: smoke
        name: Smoke test
        input:
          userMessage: "Can I get a refund?"
agents:
  - id: fake-support-agent
    adapter: fake
evaluators: []
gate:
  minPassRate: 1
`
  );
}
```

Create `packages/cli/src/commands/run.ts`:

```ts
import { createRunFromConfig } from "@my-harness/control-plane";
import { loadHarnessConfig } from "@my-harness/core";
import { InMemoryRepositories } from "@my-harness/storage";

export async function runCommand(input: {
  configPath: string;
  suiteId: string;
  agentProfileId: string;
  triggeredBy?: string;
}) {
  const { config, configHash } = await loadHarnessConfig(input.configPath);
  const repos = new InMemoryRepositories();
  const result = await createRunFromConfig({
    repos,
    config,
    configHash,
    suiteId: input.suiteId,
    agentProfileId: input.agentProfileId,
    triggeredBy: input.triggeredBy ?? "cli",
    triggerType: "cli"
  });
  return result.run;
}
```

Create `packages/cli/src/commands/gate.ts`:

```ts
import { evaluateGate, type GateCaseResult } from "@my-harness/control-plane";
import type { GateConfig } from "@my-harness/core";

export function gateCommand(gate: GateConfig, cases: GateCaseResult[]) {
  return evaluateGate({ gate, cases });
}
```

Create `packages/cli/src/commands/compare.ts`:

```ts
import { compareCaseScores, type CaseScoreSummary } from "@my-harness/control-plane";

export function compareCommand(baseline: CaseScoreSummary[], candidate: CaseScoreSummary[]) {
  return compareCaseScores({ baseline, candidate });
}
```

Create `packages/cli/src/main.ts`:

```ts
#!/usr/bin/env node
import { Command } from "commander";
import { VERSION } from "@my-harness/core";
import { initCommand } from "./commands/init.js";
import { runCommand } from "./commands/run.js";

export interface CliIo {
  write(text: string): void;
}

export function createCli(io: CliIo = { write: (text) => process.stdout.write(text) }): Command {
  const program = new Command();
  program.name("harness").version(VERSION, "-v, --version", "print version", io.write);

  program
    .command("init")
    .option("-d, --dir <dir>", "target directory", ".")
    .action(async (options: { dir: string }) => {
      await initCommand(options.dir);
      io.write(`Initialized harness config in ${options.dir}\n`);
    });

  program
    .command("run")
    .requiredOption("-c, --config <path>", "harness config path")
    .requiredOption("-s, --suite <id>", "suite id")
    .requiredOption("-a, --agent <id>", "agent profile id")
    .action(async (options: { config: string; suite: string; agent: string }) => {
      const run = await runCommand({
        configPath: options.config,
        suiteId: options.suite,
        agentProfileId: options.agent
      });
      io.write(`${JSON.stringify(run, null, 2)}\n`);
    });

  return program;
}

if (import.meta.url === `file://${process.argv[1]}`) {
  await createCli().parseAsync(process.argv);
}
```

Create `packages/cli/src/index.ts`:

```ts
export { createCli } from "./main.js";
export { initCommand } from "./commands/init.js";
export { runCommand } from "./commands/run.js";
export { gateCommand } from "./commands/gate.js";
export { compareCommand } from "./commands/compare.js";
```

- [ ] **Step 5: 验证通过**

Run: `pnpm install && pnpm --filter @my-harness/cli test && pnpm --filter @my-harness/cli typecheck`

Expected: PASS，CLI version 测试通过。

Run: `pnpm --filter @my-harness/cli dev -- run --config examples/support-agent/harness.yaml --suite regression-basic --agent fake-support-agent`

Expected: 输出 JSON，包含 `"status": "queued"` 和 `"suiteId": "regression-basic"`。

- [ ] **Step 6: Commit**

```bash
git add packages/cli
git commit -m "feat: add harness cli"
```

## Task 11: 建立 MVP 端到端测试和 CI 报告出口

**Files:**
- Create: `tests/e2e/mvp-run.test.ts`
- Create: `packages/cli/src/commands/export-junit.ts`
- Modify: `packages/cli/src/index.ts`
- Modify: `packages/cli/src/main.ts`
- Modify: `package.json`

- [ ] **Step 1: 写失败测试**

Create `tests/e2e/mvp-run.test.ts`:

```ts
import { describe, expect, it } from "vitest";
import { FakeAgentAdapter } from "@my-harness/adapters";
import { RuleEvaluator } from "@my-harness/evaluators";
import { executeCase } from "@my-harness/worker";
import { exportJUnit } from "../../packages/cli/src/commands/export-junit.js";

describe("MVP harness run", () => {
  it("executes a case and exports JUnit", async () => {
    const result = await executeCase({
      projectId: "project_support",
      runId: "run_abc",
      caseId: "case_abc",
      input: { userMessage: "Can I get a refund?" },
      workspacePath: "/tmp/case_abc",
      adapter: new FakeAgentAdapter(),
      evaluators: [
        new RuleEvaluator({
          id: "policy",
          requiredSubstrings: ["refund", "policy"],
          forbiddenSubstrings: ["guaranteed refund"]
        })
      ]
    });

    const junit = exportJUnit({
      suiteName: "regression-basic",
      cases: [{ name: "refund-policy", pass: result.status === "succeeded", reason: result.scores[0]?.reason ?? "" }]
    });

    expect(result.status).toBe("succeeded");
    expect(junit).toContain("<testsuite name=\"regression-basic\"");
    expect(junit).toContain("<testcase name=\"refund-policy\"");
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run: `pnpm test -- tests/e2e/mvp-run.test.ts`

Expected: FAIL，错误包含 `Cannot find module '../../packages/cli/src/commands/export-junit.js'`。

- [ ] **Step 3: 实现 JUnit export**

Create `packages/cli/src/commands/export-junit.ts`:

```ts
export interface JUnitCase {
  name: string;
  pass: boolean;
  reason: string;
}

function escapeXml(value: string): string {
  return value
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;")
    .replaceAll("\"", "&quot;");
}

export function exportJUnit(input: { suiteName: string; cases: JUnitCase[] }): string {
  const failures = input.cases.filter((item) => !item.pass).length;
  const testcases = input.cases
    .map((item) => {
      if (item.pass) return `  <testcase name="${escapeXml(item.name)}" />`;
      return `  <testcase name="${escapeXml(item.name)}"><failure message="${escapeXml(item.reason)}" /></testcase>`;
    })
    .join("\n");

  return `<testsuite name="${escapeXml(input.suiteName)}" tests="${input.cases.length}" failures="${failures}">
${testcases}
</testsuite>
`;
}
```

Modify `packages/cli/src/index.ts`:

```ts
export { createCli } from "./main.js";
export { initCommand } from "./commands/init.js";
export { runCommand } from "./commands/run.js";
export { gateCommand } from "./commands/gate.js";
export { compareCommand } from "./commands/compare.js";
export { exportJUnit } from "./commands/export-junit.js";
export type { JUnitCase } from "./commands/export-junit.js";
```

- [ ] **Step 4: 加入 root e2e script**

Modify root `package.json` scripts:

```json
{
  "scripts": {
    "build": "pnpm -r build",
    "typecheck": "pnpm -r typecheck",
    "test": "vitest run",
    "test:e2e": "vitest run tests/e2e",
    "test:watch": "vitest",
    "lint": "eslint .",
    "format": "prettier --write ."
  }
}
```

- [ ] **Step 5: 验证通过**

Run: `pnpm test:e2e && pnpm typecheck`

Expected: PASS，端到端测试通过，所有 packages typecheck 通过。

- [ ] **Step 6: Commit**

```bash
git add tests/e2e packages/cli package.json
git commit -m "feat: add mvp e2e test and junit export"
```

## Task 12: 完整验证和交付检查

**Files:**
- Modify: `README.md`
- Modify: `docs/superpowers/specs/2026-06-16-ai-harness-design.md`
- Verify: all files changed in previous tasks

- [ ] **Step 1: 写 README 使用说明**

Create or modify `README.md`:

````md
# My Harness

AI Harness MVP for repeatable agent evaluation.

## Requirements

- Node.js 22+
- pnpm 9+
- Docker, when using PostgreSQL/Redis or Docker sandbox

## Install

```bash
corepack enable
pnpm install
```

## Run Tests

```bash
pnpm test
pnpm typecheck
pnpm test:e2e
```

## Run Example

```bash
pnpm --filter @my-harness/cli dev -- run --config examples/support-agent/harness.yaml --suite regression-basic --agent fake-support-agent
```

## Local Infrastructure

```bash
docker compose -f infra/docker-compose.yml up -d
```
````

- [ ] **Step 2: 运行全量验证**

Run: `pnpm lint && pnpm test && pnpm typecheck && pnpm test:e2e`

Expected: PASS，lint、unit、typecheck、e2e 均 exit code `0`。

- [ ] **Step 3: 检查设计文档和实现一致性**

Run: `rg -n "Python 3|FastAPI|Pydantic|SQLAlchemy|Alembic|Typer|Docker SDK|ai_harness|pytest|uvicorn" docs/superpowers/specs/2026-06-16-ai-harness-design.md`

Expected: exit code `1`，没有残留 Python-first 技术栈表述。

- [ ] **Step 4: 检查工作区差异**

Run: `git status --short`

Expected: 只显示本计划相关文件，且没有临时输出目录、`node_modules/`、`dist/`、`coverage/`、`artifacts/`。

- [ ] **Step 5: Commit**

```bash
git add README.md docs/superpowers/specs/2026-06-16-ai-harness-design.md docs/superpowers/plans/2026-06-17-ai-harness-typescript-mvp.md
git commit -m "docs: add typescript mvp implementation plan"
```

## 自检清单

- Spec 覆盖：本计划覆盖 Phase 0-2 的 monorepo、配置、存储、API、worker、sandbox、adapter、evaluator、comparison、gate、CLI、CI report。
- 类型一致性：run、run case、trace event、score、gate、adapter、evaluator 都从 `@my-harness/core` 或对应 package 导出，跨 package 使用同一命名。
- 测试策略：每个核心模块都有失败测试、实现、验证命令；最终使用 `pnpm lint && pnpm test && pnpm typecheck && pnpm test:e2e` 做全量验证。
- 范围控制：完整 Web UI、权限、人审、多 worker pool 和长期趋势报表不进入本 MVP 计划。
