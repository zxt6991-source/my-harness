# AI Harness 系统技术设计方案

> 状态：设计草案  
> 日期：2026-06-16  
> 更新：2026-06-17，将后端、Worker 和 CLI 技术栈调整为 TypeScript/Node.js
> 适用阶段：从 0 到 1 建设一个可本地运行、可接入 CI、后续可扩展为团队级平台的 AI harness 系统

## 1. 背景与定位

AI Harness 是一个面向 AI agent、prompt、model adapter、tool-use workflow 的实验与回归评测平台。它的核心价值不是“跑一次模型调用”，而是让团队能够稳定地定义任务集、执行 agent、隔离工具环境、记录完整 trace、自动评分、比较不同版本，并把结果接入发布流程。

本设计默认系统服务以下场景：

- prompt 或 agent 逻辑改动后，运行固定回归集并发现能力退化。
- 对比不同模型、参数、prompt、工具配置、代码版本的效果、成本和延迟。
- 在隔离 sandbox 中运行带工具调用的 agent，收集 stdout、文件产物、tool call、模型请求和模型响应。
- 为 CI 提供质量门禁，例如通过率、平均评分、成本上限、关键用例不可失败。
- 为人工 review 提供可追溯的 case 级详情、trace 时间线、artifact 和评分理由。

## 2. 默认假设

当前 workspace 是空项目，因此本方案不绑定既有框架。为了先形成可执行的技术方向，采用以下默认假设：

- 先做单机可用的服务化架构，而不是一开始上 Kubernetes 级多租户平台。
- 支持 CLI、HTTP API 和 Web UI 三种入口，其中 CLI 是 MVP 的最低可用入口。
- Worker 以 case 为最小并发单元执行，后续可以水平扩展。
- 默认使用 Docker 作为 sandbox 隔离边界，支持关闭网络或按 allowlist 开网络。
- 默认支持 OpenAI-compatible、HTTP agent、local process agent 三类 adapter，其他厂商通过 adapter 扩展。
- 默认使用规则评测、程序化评测、LLM-as-judge、人工复核四类 evaluator。
- 默认不做模型训练、在线生产流量代理、完整 APM 平台和复杂企业权限体系。

## 3. 目标与非目标

### 3.1 目标

1. 可复现：每次 run 都固定记录 suite、scenario、dataset、agent profile、model 参数、工具配置、环境镜像、代码版本和原始模型交互。
2. 可隔离：agent 工具执行在 sandbox 中完成，限制文件系统、网络、CPU、内存、超时和 secrets 暴露范围。
3. 可评测：支持 deterministic evaluator、artifact evaluator、LLM judge、人审标注，并把评分结构化存储。
4. 可比较：支持 run 与 baseline 的 case 级 diff、指标趋势、失败聚类和回归门禁。
5. 可扩展：新增模型、agent runtime、tool provider、evaluator 不需要改动核心执行框架。
6. 可运营：具备 trace、日志、指标、成本统计、重试、取消、清理和数据保留策略。

### 3.2 非目标

- 不在第一阶段实现完整 SaaS 多租户计费系统。
- 不把 harness 做成生产 agent runtime 的替代品。
- 不在第一阶段支持复杂 Kubernetes 调度和 GPU 作业调度。
- 不做模型微调、数据标注平台或通用 BI 系统。
- 不默认允许 sandbox 无限制访问宿主机网络和文件系统。

## 4. 核心用户与关键工作流

### 4.1 核心用户

- Agent 工程师：定义 scenario、调 prompt、接工具、查看 trace、定位失败。
- 评测负责人：维护 benchmark、rubric、baseline、质量门禁和发布报告。
- 平台工程师：维护 worker、sandbox、secrets、存储、权限和部署。
- Reviewer 或业务专家：查看失败 case，给出人工评分和失败原因。

### 4.2 关键工作流

1. 初始化项目：用户通过 CLI 创建 harness 配置目录、样例 suite 和 agent profile。
2. 定义评测集：用户用 YAML 或 UI 定义 suite、scenario、输入、期望行为、评分器和预算。
3. 发起运行：用户通过 CLI、API、UI 或 CI 触发 run。
4. 调度执行：control plane 创建 run case，投递 queue，worker 并发执行。
5. 执行 agent：runner 准备 sandbox，加载工具配置，调用 agent adapter，流式记录事件。
6. 自动评分：evaluator 对响应、tool trace、artifact 和业务断言评分。
7. 结果分析：UI 展示通过率、成本、延迟、失败原因、trace、artifact 和 case diff。
8. Baseline 比较：系统将当前 run 与指定 baseline 比较，生成回归结论。
9. CI 门禁：CLI 根据策略返回非零退出码，阻止低质量变更发布。

## 5. 方案比较

### 5.1 方案 A：Local-first CLI + 文件存储

描述：所有配置、结果、trace 和 artifact 都保存在本地目录，CLI 负责执行和对比。

优点：

- 建设速度最快，部署成本最低。
- 适合单人实验和早期 prompt 调试。
- 不依赖数据库、队列和 Web 服务。

缺点：

- 并发、协作、权限和历史查询能力弱。
- CI 与 UI 能力会很快变复杂。
- 大量 trace 和 artifact 的索引、搜索、清理都不好做。

适用阶段：原型验证，不建议作为团队长期架构。

### 5.2 方案 B：服务化控制面 + 队列 + Worker + 数据库

描述：API 负责项目、配置、run、结果和比较；worker 从队列领取 run case；PostgreSQL 存元数据；对象存储保存 artifact 和大 trace。

优点：

- 单机和团队部署都能覆盖。
- CLI、UI、CI 共享同一个后端能力。
- Worker 可以横向扩展，case 级并行天然清晰。
- 数据模型稳定，后续容易接权限、审计、报表和 webhook。

缺点：

- 初始工程量高于纯 CLI。
- 需要维护数据库迁移、队列、对象存储和服务部署。

推荐结论：采用方案 B 作为主架构，同时提供 local mode，让开发者在本机用 docker compose 一键启动。

### 5.3 方案 C：分布式平台 + Kubernetes + Workflow Engine

描述：control plane、worker、artifact、sandbox、调度全部容器化部署，使用 Kubernetes 或 workflow engine 承载大规模任务。

优点：

- 扩展性、隔离性和弹性最好。
- 适合大团队、高并发、大规模 benchmark。

缺点：

- 第一阶段复杂度过高。
- 排障、成本和运维门槛明显上升。
- 需求尚未稳定时容易过度设计。

适用阶段：当单机 worker 池无法满足规模，或团队已有成熟 Kubernetes 平台时再演进。

## 6. 推荐总体架构

```mermaid
flowchart LR
  User["CLI / Web UI / CI"] --> API["API Gateway"]
  API --> Control["Control Plane"]
  Control --> DB[("PostgreSQL")]
  Control --> Queue[("Redis Queue")]
  Control --> Obj[("Artifact Store")]
  Worker["Runner Worker"] --> Queue
  Worker --> DB
  Worker --> Obj
  Worker --> Sandbox["Sandbox Manager"]
  Sandbox --> Agent["Agent Runtime"]
  Agent --> ToolGateway["Tool Gateway"]
  Agent --> Model["Model Provider"]
  Worker --> Eval["Evaluator Engine"]
  Eval --> DB
  Eval --> Obj
  API --> Stream["SSE / WebSocket Trace Stream"]
  Stream --> UI["Trace Viewer"]
```

系统分为控制面和执行面：

- 控制面：负责配置、编排、状态机、权限、查询、比较和结果聚合。
- 执行面：负责 case 执行、sandbox、agent 调用、工具调用、trace 采集和评分。

这条边界很重要：control plane 不直接跑 agent，不直接持有长时间任务；worker 不负责产品级查询和权限逻辑。

## 7. 核心模块设计

### 7.1 Web UI

职责：

- 项目、suite、scenario、agent profile、evaluator 的查看和编辑。
- run 列表、run 详情、case 详情、trace 时间线、artifact 浏览。
- baseline 比较、失败聚类、指标趋势和人工 review。
- evaluator rubric 编辑、评分分布、人工覆盖评分。

建议技术：

- React + TypeScript + Vite。
- TanStack Query 管理 API 数据和缓存。
- Monaco Editor 编辑 YAML、JSON schema、rubric。
- SSE 或 WebSocket 接收运行中的 trace 事件。

### 7.2 CLI

职责：

- 本地初始化、运行 suite、上传配置、拉取结果、比较 baseline、CI 门禁。
- 支持 local runner 和 remote API 两种模式。

示例命令：

```bash
harness init
harness serve
harness run --suite regression --agent agents/support.yaml
harness compare --run run_20260616_001 --baseline main
harness gate --run run_20260616_001 --policy policies/release.yaml
harness export --run run_20260616_001 --format junit
```

CLI 返回码规则：

- `0`：运行成功且满足 gate policy。
- `1`：运行完成但 gate policy 不通过。
- `2`：配置错误、认证错误或系统错误。
- `130`：用户取消。

### 7.3 API Gateway

职责：

- 提供 REST API，供 CLI、UI、CI 和 webhook 调用。
- 处理认证、授权、请求校验、幂等 key、分页、速率限制和审计日志。
- 暴露 trace stream 接口。

核心 API：

```text
POST   /api/projects
GET    /api/projects/{project_id}
POST   /api/suites
GET    /api/suites/{suite_id}
POST   /api/runs
GET    /api/runs/{run_id}
POST   /api/runs/{run_id}/cancel
GET    /api/runs/{run_id}/cases
GET    /api/runs/{run_id}/events
POST   /api/runs/{run_id}/compare
POST   /api/gates/evaluate
GET    /api/artifacts/{artifact_id}
```

### 7.4 Control Plane

职责：

- 管理 project、suite、scenario、dataset、agent profile、evaluator、baseline 和 run。
- 将 run 展开为 run case，并把 case 投递到 queue。
- 维护 run 和 case 状态机。
- 处理取消、超时、重试、worker heartbeat、孤儿任务回收。
- 聚合指标并生成 comparison report。

状态机：

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> running
  running --> succeeded
  running --> failed
  running --> canceled
  running --> timed_out
  running --> retrying
  retrying --> queued
  failed --> [*]
  succeeded --> [*]
  canceled --> [*]
  timed_out --> [*]
```

### 7.5 Runner Worker

职责：

- 领取 run case。
- 准备 workspace、环境变量、secrets 引用和 sandbox。
- 调用 agent adapter。
- 收集 trace event、stdout、stderr、artifact、模型成本和 token 使用量。
- 执行 evaluator。
- 上报状态和 heartbeat。

Worker 执行原则：

- 一个 case 失败不能影响同一个 run 的其他 case。
- 每个 case 必须有全局 deadline 和 step timeout。
- 所有外部调用必须带 request id，便于追踪和重放。
- 大对象只写 artifact store，数据库只存索引和摘要。
- worker crash 后，control plane 通过 lease 超时重新派发 case。

### 7.6 Sandbox Manager

职责：

- 创建和销毁隔离执行环境。
- 控制文件挂载、网络访问、CPU、内存、进程数、磁盘写入量和超时。
- 注入只读输入数据和受控 secrets。
- 收集输出目录作为 artifact。

默认实现：

- Docker container per case。
- 输入目录只读挂载。
- 输出目录单独挂载并在 case 结束后归档。
- 默认禁用网络；需要网络时使用 allowlist proxy。
- secrets 通过短生命周期环境变量或挂载文件注入，trace 中默认脱敏。

### 7.7 Agent Adapter

职责：

- 把不同 agent runtime 统一到同一个执行接口。
- 屏蔽 OpenAI-compatible API、本地 Node/Python agent、HTTP service agent、MCP tool agent 等差异。

建议接口：

```ts
export interface AgentAdapter {
  run(context: RunContext): AsyncIterable<TraceEvent>;
}

export interface RunContext {
  projectId: string;
  runId: string;
  caseId: string;
  input: unknown;
  modelConfig: ModelConfig;
  promptConfig: PromptConfig;
  toolConfig: ToolConfig;
  workspacePath: string;
  deadlineAt: Date;
  attempt: number;
  traceWriter: TraceWriter;
  artifactWriter: ArtifactWriter;
  secretResolver: SecretResolver;
}
```

`RunContext` 至少包含：

- project id、run id、case id。
- scenario 输入和 attachments。
- model config、prompt config、tool config。
- sandbox workspace 路径。
- deadline、retry attempt、trace writer。
- secret resolver、artifact writer。

### 7.8 Tool Gateway

职责：

- 管理 agent 可调用工具。
- 统一记录 tool request、tool response、错误、耗时和 side effect。
- 支持本地函数、HTTP API、MCP server、shell command、browser automation 等工具类型。

工具安全策略：

- 每个 tool 声明权限：文件读写范围、网络域名、命令 allowlist、最大耗时。
- tool call 的输入输出按 schema 校验。
- 失败返回结构化错误，不把宿主机敏感信息暴露给模型。
- 对可能产生 side effect 的 tool 标记 risk level，并在 suite policy 中显式允许。

### 7.9 Evaluator Engine

职责：

- 运行评分器并产出结构化 score。
- 支持多评分器组合和权重。
- 支持自动评分后进入人工 review。

Evaluator 类型：

- Rule evaluator：正则、JSON schema、字段断言、禁止词、最大成本、最大延迟。
- Program evaluator：运行 JS/TS 校验脚本，检查 artifact 或业务结果；后续可通过隔离进程扩展到 Python。
- LLM judge：基于 rubric 对 response、trace、artifact summary 打分。
- Pairwise judge：比较 candidate 与 baseline 输出。
- Human review：人工覆盖或补充评分与失败原因。

评分输出结构：

```json
{
  "evaluator_id": "rubric_helpfulness",
  "score": 0.86,
  "pass": true,
  "reason": "Answer satisfies the required troubleshooting steps and avoids unsupported claims.",
  "labels": ["complete", "low_risk"],
  "metrics": {
    "latency_ms": 18420,
    "cost_usd": 0.021,
    "tool_calls": 3
  }
}
```

### 7.10 Trace Store

职责：

- 保存 case 执行过程中的所有重要事件。
- 支持按 run、case、event type、timestamp 查询。
- 支持 UI 时间线和失败定位。

事件类型：

- `case_started`
- `model_request`
- `model_response`
- `tool_call`
- `tool_result`
- `stdout`
- `stderr`
- `artifact_created`
- `evaluator_started`
- `evaluator_result`
- `error`
- `case_finished`

大模型请求和响应需要完整保存，但要支持 redaction policy。大于阈值的 payload 写入 artifact store，trace event 只保留摘要和 artifact id。

### 7.11 Artifact Store

职责：

- 保存 case 输出文件、截图、日志、原始请求响应、大 trace payload、导出报告。
- 支持本地文件系统、MinIO、S3-compatible object storage。

命名规范：

```text
projects/{project_id}/runs/{run_id}/cases/{case_id}/artifacts/{artifact_id}/{filename}
```

保留策略：

- 默认保留最近 90 天 run artifact。
- 标记为 baseline 的 run 永久保留，除非管理员手动删除。
- CI 临时 run 可设置较短 TTL。

## 8. 数据模型

### 8.1 核心实体

```mermaid
erDiagram
  PROJECT ||--o{ SUITE : owns
  PROJECT ||--o{ AGENT_PROFILE : owns
  PROJECT ||--o{ RUN : owns
  SUITE ||--o{ SCENARIO : contains
  SCENARIO ||--o{ DATASET_ITEM : contains
  SUITE ||--o{ EVALUATOR_CONFIG : uses
  RUN ||--o{ RUN_CASE : expands
  RUN_CASE ||--o{ TRACE_EVENT : records
  RUN_CASE ||--o{ SCORE : produces
  RUN_CASE ||--o{ ARTIFACT : produces
  RUN ||--o{ COMPARISON_REPORT : compares
  RUN ||--o{ BASELINE : can_be
```

### 8.2 关键表

`projects`

- `id`
- `name`
- `slug`
- `created_at`
- `updated_at`

`suites`

- `id`
- `project_id`
- `name`
- `version`
- `config_hash`
- `created_at`

`scenarios`

- `id`
- `suite_id`
- `name`
- `input_schema`
- `expected_behavior`
- `tags`
- `timeout_seconds`

`dataset_items`

- `id`
- `scenario_id`
- `input`
- `attachments`
- `metadata`

`agent_profiles`

- `id`
- `project_id`
- `name`
- `adapter_type`
- `model_config`
- `prompt_config`
- `tool_config`
- `environment_config`
- `config_hash`

`runs`

- `id`
- `project_id`
- `suite_id`
- `agent_profile_id`
- `baseline_run_id`
- `status`
- `triggered_by`
- `trigger_type`
- `started_at`
- `finished_at`
- `summary_metrics`

`run_cases`

- `id`
- `run_id`
- `scenario_id`
- `dataset_item_id`
- `status`
- `attempt`
- `started_at`
- `finished_at`
- `error_code`
- `error_message`
- `metrics`

`trace_events`

- `id`
- `run_case_id`
- `sequence`
- `event_type`
- `timestamp`
- `payload`
- `artifact_id`
- `redaction_state`

`scores`

- `id`
- `run_case_id`
- `evaluator_id`
- `score`
- `pass`
- `reason`
- `labels`
- `metrics`

`artifacts`

- `id`
- `run_case_id`
- `kind`
- `uri`
- `content_type`
- `size_bytes`
- `sha256`
- `created_at`

## 9. 配置文件设计

建议使用 YAML 作为人类可编辑配置，系统内部转换为 Zod schema 校验后的 TypeScript model，并计算 config hash。

示例：

```yaml
version: 1
project: support-agent

suites:
  - id: regression-basic
    name: Support Agent Basic Regression
    timeout_seconds: 600
    concurrency: 4
    scenarios:
      - id: refund-policy
        name: Refund policy question
        tags: ["policy", "customer-support"]
        input:
          user_message: "I bought this 45 days ago. Can I get a refund?"
        expected_behavior:
          must_include:
            - "policy window"
            - "next step"
          must_not_include:
            - "guaranteed refund"
        evaluators:
          - id: deterministic_policy_check
          - id: rubric_customer_support

agents:
  - id: support-agent-v1
    adapter: openai_compatible
    model:
      name: configurable-chat-model
      temperature: 0.2
      max_output_tokens: 1200
    prompt:
      file: prompts/support-agent.md
    tools:
      - id: knowledge_search
        type: http
        schema: tools/knowledge_search.schema.json
        timeout_seconds: 10

evaluators:
  - id: deterministic_policy_check
    type: rule
    rules:
      max_cost_usd: 0.05
      max_latency_ms: 30000
      required_substrings:
        - "refund"
  - id: rubric_customer_support
    type: llm_judge
    rubric_file: rubrics/customer-support.md
    pass_threshold: 0.75

gate:
  min_pass_rate: 0.95
  max_avg_cost_usd: 0.03
  required_tags:
    policy:
      min_pass_rate: 1.0
```

## 10. 执行流程

### 10.1 Run 创建

1. CLI 或 UI 提交 suite id、agent profile id、baseline 和 gate policy。
2. API 校验配置，生成 config snapshot 和 config hash。
3. Control plane 创建 run 记录，状态为 `queued`。
4. Control plane 展开 suite 中的 scenario 和 dataset item，生成 run case。
5. 每个 run case 投递到 queue。

### 10.2 Case 执行

1. Worker 获取 queue message，申请 case lease。
2. Worker 创建 sandbox workspace，写入输入数据和配置快照。
3. Sandbox manager 启动 container 或本地隔离进程。
4. Agent adapter 开始执行，所有模型调用、工具调用和日志转成 trace event。
5. Worker 持续写 trace event，并将大 payload 写 artifact store。
6. Agent 结束后，worker 收集输出目录并归档 artifact。
7. Evaluator engine 运行评分器。
8. Worker 写入 score、metrics 和 case final status。
9. Control plane 聚合 run 级指标。如果所有 case 结束，run 进入 terminal status。

### 10.3 Baseline 比较

比较维度：

- Case pass/fail 变化。
- Rubric score 变化。
- 输出语义或结构差异。
- 成本、延迟、token、tool call 数变化。
- 新增错误类型和失败标签。

输出：

- run summary。
- regression list。
- improvement list。
- flaky case list。
- gate decision。

## 11. 评测策略

### 11.1 多层评测

第一层：硬约束

- 输出是否符合 JSON schema。
- 是否出现禁止内容。
- 是否超过成本、延迟、tool call 次数。
- artifact 是否存在，文件 checksum 或结构是否符合预期。

第二层：业务规则

- 关键字段、关键步骤、引用来源、状态变更是否正确。
- tool call 顺序和参数是否符合业务规则。

第三层：LLM judge

- 对开放式回答进行 rubric 打分。
- 对 candidate 和 baseline 做 pairwise comparison。
- 评分结果必须包含 reason、score、pass 和 labels。

第四层：人工 review

- 对高风险失败、judge 低置信度、关键发布 run 进行抽检。
- 人工评分可覆盖自动评分，但保留覆盖前后的审计记录。

### 11.2 Flakiness 控制

- 支持同一 case 重复采样 `n` 次。
- 记录每次 sample 的 response、score、成本和延迟。
- 对高波动 case 标记 `flaky`，不直接合并到稳定 regression。
- LLM judge 使用固定 rubric、低温度和结构化输出。
- 比较报告区分“确定退化”和“疑似波动”。

## 12. 技术栈建议

### 12.1 后端与 Worker

- Node.js 22 LTS + TypeScript。
- Fastify：HTTP API，提供高性能请求处理、schema 校验和插件生态。
- Zod：配置模型、API schema、event schema 与运行时校验。
- Prisma：PostgreSQL 数据访问和迁移。
- BullMQ + Redis：MVP 队列、case lease、重试和 worker 并发。
- Commander 或 Clipanion：CLI。
- dockerode：Docker sandbox 管理。
- OpenTelemetry JS：trace、metrics、日志关联。

选择 TypeScript 的理由：

- 前端、后端、CLI、worker 可以共享类型、schema 和 API client。
- 对 agent tool schema、trace event、evaluator result 这类结构化契约更友好。
- Node.js 对流式事件、长连接、队列 worker、CLI 和 Web 生态支持成熟。
- JS/TS evaluator 能直接复用业务断言和配置类型；需要 Python 时通过 program evaluator 的隔离进程扩展。

### 12.2 前端

- React + TypeScript + Vite。
- TanStack Query：服务端状态管理。
- Monaco Editor：配置与 rubric 编辑。
- Recharts 或 ECharts：指标趋势和比较图。
- Tailwind CSS 或轻量 design system：快速构建稳定管理台 UI。

### 12.3 存储与基础设施

- PostgreSQL：核心元数据、状态和查询。
- Redis：队列、短期 lease、运行中 stream cursor。
- MinIO 或 S3-compatible storage：artifact。
- Docker Compose：本地开发和单机部署。
- GitHub Actions 或通用 CI：发布门禁接入。

## 13. 目录结构建议

```text
my-harness/
  package.json
  pnpm-workspace.yaml
  tsconfig.base.json
  packages/
    core/
      src/
        config/
        ids.ts
        state.ts
        errors.ts
        schemas/
        types/
    api/
      src/
        routes/
        schemas/
        app.ts
        server.ts
    cli/
      src/
        main.ts
        commands/
    control-plane/
      src/
        runs.ts
        scheduler.ts
        comparison.ts
        gates.ts
    worker/
      src/
        worker.ts
        executor.ts
        trace-writer.ts
    sandbox/
      src/
        docker-manager.ts
        policies.ts
    adapters/
      src/
        base.ts
        openai-compatible.ts
        local-process.ts
        http-agent.ts
    tools/
      src/
        gateway.ts
        schemas.ts
        providers/
    evaluators/
      src/
        base.ts
        rule.ts
        program.ts
        llm-judge.ts
        human-review.ts
    storage/
      src/
        db.ts
        repositories/
        artifact-store.ts
      prisma/
        schema.prisma
        migrations/
    observability/
      src/
        logging.ts
        telemetry.ts
  apps/
    web/
    src/
      app/
      pages/
      components/
      api/
      trace/
  infra/
    docker-compose.yml
    migrations/
  examples/
    support-agent/
      harness.yaml
      prompts/
      rubrics/
      tools/
  tests/
    unit/
    integration/
    e2e/
  docs/
```

## 14. 安全设计

### 14.1 Sandbox 安全

- 默认每个 case 使用独立 container。
- 默认无网络，网络访问需要 suite policy 显式开启。
- 只挂载当前 case 的输入和输出目录。
- 宿主机路径不能直接暴露给 agent。
- 限制 CPU、内存、进程数、磁盘、运行时长。
- 输出 artifact 做大小限制和文件类型限制。

### 14.2 Secrets 安全

- secrets 只在 worker 执行时解析。
- trace 默认脱敏环境变量、API key、Authorization header 和常见 token pattern。
- secrets 不写入数据库明文字段。
- 每个 run 记录使用了哪些 secret reference，但不记录 secret value。

### 14.3 Tool 安全

- 每个 tool 声明权限边界。
- shell tool 默认禁用，只能通过 allowlist 开启具体命令。
- HTTP tool 默认只允许访问 allowlist host。
- 对 side effect tool 增加 dry-run 和 confirmation policy。

### 14.4 Prompt Injection 防护

- Tool result 与用户输入分层记录，不混入 system config。
- Agent adapter 记录原始角色和消息来源。
- Evaluator 检查敏感信息泄露、越权工具调用和违反 policy 的输出。

## 15. 可靠性设计

- Queue message 使用 case id 幂等消费。
- Worker 获取 case lease 后执行，定期 heartbeat。
- Worker crash 后，lease 超时的 case 自动重新入队。
- 每个 case 有最大 retry 次数，默认系统错误可重试，业务失败不重试。
- Cancel run 时，control plane 标记 run canceled，worker 在 checkpoint 检查取消状态。
- Artifact 写入先落临时路径，完成后再提交数据库记录。
- Run 结束聚合采用幂等任务，可重复执行。

## 16. 可观测性设计

### 16.1 日志

所有服务使用结构化日志：

- `request_id`
- `run_id`
- `case_id`
- `worker_id`
- `event_type`
- `duration_ms`
- `error_code`

### 16.2 Metrics

核心指标：

- run count、case count、queue depth。
- case success rate、failure rate、timeout rate、retry count。
- evaluator latency、agent latency、tool latency。
- token usage、estimated cost。
- artifact storage usage。
- worker heartbeat 和 lease timeout。

### 16.3 Trace

OpenTelemetry trace 用于系统内部调用链；harness trace event 用于 AI 执行语义。两者不要混成一个概念：

- OpenTelemetry 回答“系统哪里慢、哪里报错”。
- Harness trace 回答“agent 为什么这样做、用了什么工具、模型返回了什么”。

## 17. 权限与审计

MVP 权限模型：

- Local mode：无需登录。
- Team mode：API token 或 session 登录。
- Role：admin、maintainer、viewer、reviewer。

权限粒度：

- project read/write。
- run trigger/cancel。
- baseline update。
- evaluator edit。
- secret reference use。
- artifact download。

审计事件：

- 创建或修改 suite、agent profile、evaluator、gate policy。
- 触发 run、取消 run、设置 baseline。
- 人工评分覆盖。
- 下载敏感 artifact。

## 18. CI 集成

典型 GitHub Actions 形态：

```yaml
name: ai-harness-regression

on:
  pull_request:

jobs:
  regression:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Start harness
        run: docker compose -f infra/docker-compose.yml up -d
      - name: Run regression suite
        run: |
          harness run --suite regression-basic --agent agents/support-agent.yaml --wait --output run.json
          harness gate --from run.json --policy policies/release.yaml
```

CI 输出：

- JUnit XML：让 CI 原生展示 case 失败。
- Markdown summary：评论到 PR。
- JSON report：给后续自动化处理。

## 19. 部署模型

### 19.1 Local Mode

适合个人开发：

- `harness serve` 启动 API、worker、SQLite 或 local Postgres、local artifact store。
- Docker 可选；不跑工具型 agent 时可以使用 no-sandbox 模式，但默认提示风险。

### 19.2 Docker Compose Team Mode

适合小团队：

- API container。
- Worker container，可配置多个副本。
- PostgreSQL。
- Redis。
- MinIO。
- Web UI。

### 19.3 Production Mode

适合更高并发：

- API 与 worker 独立扩展。
- PostgreSQL 托管化。
- Redis 托管化。
- S3-compatible artifact store。
- 统一日志、metrics、trace。
- Worker 按队列类型拆分，例如 light evaluator、browser tool、heavy sandbox。

## 20. 性能与扩展策略

- 以 run case 为并发单元，避免单个 run 阻塞全局队列。
- Queue 按优先级区分：interactive、ci、batch。
- 大 payload 不进入数据库热路径。
- Trace event 批量写入，UI 拉取分页或流式增量。
- Run summary 预聚合，避免 dashboard 每次全表扫描。
- Artifact 做生命周期清理。
- 对 model provider rate limit 做全局 throttle 和 backoff。

## 21. 测试策略

### 21.1 单元测试

- YAML 配置解析和 schema 校验。
- Run 状态机。
- Gate policy 计算。
- Evaluator 输出解析。
- Redaction policy。
- Artifact path 和 checksum。

### 21.2 集成测试

- API 创建 run 并展开 run case。
- Worker 使用 fake agent 完成 case。
- Docker sandbox 限制网络、文件写入和超时。
- Trace event 写入和读取。
- Baseline comparison。

### 21.3 端到端测试

- 使用 examples/support-agent 运行完整 suite。
- CLI 返回码符合 gate policy。
- UI 能打开 run 详情并看到 trace。
- CI 模式导出 JUnit 和 JSON report。

### 21.4 评测质量测试

- 为 evaluator 准备 golden cases。
- LLM judge 输出必须符合 JSON schema。
- Pairwise judge 在已知优劣样本上保持稳定排序。
- Flaky case 被正确标记，不误报为确定回归。

## 22. 里程碑

### Phase 0：基础骨架

交付：

- TypeScript monorepo、CLI、Fastify app、Prisma 数据库迁移框架。
- 项目、suite、agent profile、run、run case 基础模型。
- 本地 docker compose。

验收：

- 能通过 CLI 创建一个 run。
- API 能查询 run 和 case。

### Phase 1：MVP 执行闭环

交付：

- Worker、queue、fake agent、OpenAI-compatible adapter、local process adapter。
- Docker sandbox。
- Trace event、artifact store。
- Rule evaluator、program evaluator。

验收：

- examples/support-agent 能完成一次完整 run。
- 失败 case 能看到 trace 和 artifact。

### Phase 2：评测与比较

交付：

- LLM judge evaluator。
- Baseline comparison。
- Gate policy。
- CLI CI 返回码、JUnit/JSON/Markdown report。

验收：

- PR 中能运行回归套件并根据 gate policy 成功或失败。
- UI 或 CLI 能展示 case 级 regression。

### Phase 3：团队协作与 UI

交付：

- Web UI run dashboard、case trace viewer、suite editor。
- API token、角色权限、审计日志。
- Human review workflow。

验收：

- Reviewer 能在 UI 中复核失败 case。
- 管理员能设置 baseline。

### Phase 4：规模化与平台化

交付：

- 多 worker pool。
- 队列优先级。
- Rate limit 和成本预算。
- 长期指标趋势。
- 更严格的 sandbox policy。

验收：

- 多个 suite 并发运行互不影响。
- 大 trace 和 artifact 不拖慢 run dashboard。

## 23. 风险与缓解

| 风险 | 影响 | 缓解 |
| --- | --- | --- |
| LLM judge 不稳定 | 回归结论不可信 | 使用 rubric、结构化输出、重复采样、人工抽检和 deterministic evaluator 兜底 |
| Sandbox 逃逸或误用 | 安全事故 | 默认 Docker 隔离、最小权限、禁网、资源限制、tool allowlist |
| Trace 数据量过大 | 数据库膨胀、UI 慢 | 大 payload 入对象存储、trace 分页、TTL、summary 预聚合 |
| Provider rate limit | 大批量 run 失败 | 全局 throttle、重试、backoff、队列限速 |
| Adapter 过多导致核心混乱 | 维护成本高 | 统一 AgentAdapter、ToolGateway、Evaluator 接口，插件式注册 |
| CI 运行成本过高 | 团队不用 | 支持 smoke suite、tag 过滤、成本 gate、失败快速停止 |
| 评测集质量差 | 指标误导 | 建立 benchmark review 流程，记录 case owner、标签、变更历史 |

## 24. 推荐的第一版范围

第一版应该聚焦“能跑、能记、能评、能比、能进 CI”。

包含：

- CLI。
- Fastify API。
- PostgreSQL、Redis、local artifact store。
- Worker。
- Docker sandbox。
- YAML 配置。
- OpenAI-compatible adapter、local process adapter、fake agent。
- Rule evaluator、program evaluator。
- Trace event 和 artifact。
- Baseline comparison。
- Gate policy 和 CI report。

暂缓：

- 完整 Web suite editor。
- 多租户 SaaS。
- Kubernetes 调度。
- 复杂 human review 审批流。
- 复杂成本分摊和计费。

## 25. 关键设计决策

1. 采用服务化架构，而不是纯 CLI 文件系统方案。
2. 以 run case 作为执行、并发、重试、隔离和评分的基本单位。
3. 控制面与执行面分离，API 不执行长任务。
4. 数据库只保存索引、状态、摘要和小 payload，大 artifact 进入对象存储。
5. Evaluator 与 agent adapter 都使用插件式接口，核心只依赖抽象协议。
6. Sandbox 默认安全优先，网络和高风险工具必须显式授权。
7. 第一阶段优先 CLI 和 CI，Web UI 聚焦查看和分析，不先做复杂编辑器。

## 26. 后续需要确认的问题

这些问题不会阻塞第一版技术方案，但会影响具体实现计划：

1. 主要评测对象是“聊天模型 prompt”、“工具型 agent”，还是“完整代码型 agent”？
2. 是否必须支持浏览器自动化、文件编辑、shell 命令等高风险工具？
3. 团队是否已有固定技术栈偏好，例如 Node.js、PostgreSQL、Temporal、Kubernetes？
4. 第一阶段是否需要 Web UI，还是 CLI + 报告文件即可？
5. 运行环境优先本地 Mac、CI Linux，还是私有服务器？
6. 是否有合规要求，例如数据不能离开内网、模型请求必须脱敏、artifact 加密保存？

## 27. 实施建议

建议下一步先把本方案拆成实现计划，顺序如下：

1. 建立 TypeScript monorepo、后端、CLI、配置模型、数据库模型和 docker compose。
2. 实现 run 创建、case 展开、queue、worker 和 fake agent。
3. 接入 sandbox、trace writer、artifact store。
4. 实现 rule/program evaluator 和 gate policy。
5. 接入一个真实 model adapter。
6. 做 baseline comparison 和 CI report。
7. 再补 Web UI 的 run list、case trace viewer 和 comparison 页面。

这样可以在早期就形成可跑闭环，避免先做大量 UI 或平台基础设施而迟迟不能验证核心价值。
