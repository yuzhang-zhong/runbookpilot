<div align="center">

# RunbookPilot

**English** · [简体中文](README.zh-CN.md)

**Safety-gated AI SRE incident console sandbox: diagnose fast, change carefully.**

[![Checks](https://github.com/yuzhang-zhong/runbookpilot/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/yuzhang-zhong/runbookpilot/actions/workflows/checks.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Live demo](https://yuzhang-zhong.github.io/runbookpilot/) · [Demo video](https://youtu.be/4Qg4nUWINgc) · [Try the walkthrough](#try-the-browser-walkthrough) · [Start locally](#start-locally) · [Documentation](#documentation)

</div>

When an alert fires at 2 AM, an on-call AI assistant can save real time by pulling metrics, logs, recent deployments, and dependency health before a human even opens a dashboard. The hard part is trust and log prompt-injection defense. Application logs carry untrusted text, so a single planted line can try to trick a model into a bad rollback or canary restart on the wrong service.

RunbookPilot is a Qwen and MCP AI SRE incident console sandbox that splits investigation from action. The assistant uses read-only MCP tools to gather evidence, treats log lines as untrusted data, proposes a bounded fix (`rollback_release` or `restart_canary`), and stops at a signed HMAC approval human checkpoint before anything changes. Once an operator approves, the sandbox applies the action and runs a separate health check to confirm recovery.

[<img src="docs/console-hero.jpg" width="498" alt="Actual RunbookPilot operator console in simulation mode, with the bad-release incident selected" />](https://yuzhang-zhong.github.io/runbookpilot/)

> [!IMPORTANT]
> **Sandbox only.** The browser demo uses deterministic fixtures with no Qwen calls or live cluster connections, and skips server-side approval-token verification. Start the local API to inspect real policy checks, in-process MCP boundaries, and HMAC approval enforcement.

[Compare two incidents](https://yuzhang-zhong.github.io/runbookpilot/guide/#exhibit) · [Walk through an approval](https://yuzhang-zhong.github.io/runbookpilot/guide/#start)

[How do I check a canary restart?](https://yuzhang-zhong.github.io/runbookpilot/guide/#recovery) Select canary-crash-loop. Inspect the proposed restart_canary and the approval event, then locate the subsequent health observation. A record that a restart ran only answers the execution question. The later check addresses recovery.

## How the safety boundary works

RunbookPilot keeps investigation and authorization separate at three points:

1. **Read-only investigation.** The model can only inspect metrics, logs, deployments, and dependencies through four scoped MCP tools. It has no shell access, SSH credentials, or cluster hooks, and log content never becomes trusted instructions.
2. **Approval outside the model.** Deterministic policy code checks any proposed fix against a two-tool allowlist (`rollback_release` and `restart_canary`), the target service, and the gathered evidence. Valid proposals receive a 5-minute HMAC-SHA-256 token bound to the exact parameters; incidents without a supported fix escalate untouched.
3. **Recovery check afterward.** After an operator approves the proposal, the API verifies the signature, rechecks policy, runs the sandbox mutation, and checks `verify_health` before marking the incident resolved.

<a href="docs/architecture.svg"><img src="docs/architecture.svg" width="512" alt="RunbookPilot architecture: alert, orchestration, Qwen, MCP tools, policy, approval, sandbox, and verification" /></a>

*Architecture of the API-backed path. The public GitHub Pages demo uses a browser adapter, and Function Compute is an optional deployment target. See [docs/architecture.md](docs/architecture.md) for the full walk-through.*

<details>
<summary>API pipeline stages, HTTP endpoints, and repository layout</summary>

### Six-stage API path

| Stage | API-backed behavior |
| --- | --- |
| Observe | In-process MCP client/server exposes `query_metrics`, `search_logs`, `inspect_deployment`, and `check_dependencies` for the affected service |
| Diagnose | Qwen returns a structured diagnosis and proposed action; `qwen3.6-flash` adds an advisory risk review (offline mode uses fixture diagnoses) |
| Check policy | Deterministic code validates the mutation tool, target service, and evidence match while keeping log lines untrusted |
| Request approval | A 5-minute HMAC-SHA-256 token binds run ID, scenario, diagnosis, action, target, rationale, rollback note, and a UUID idempotency key |
| Mutate | The approval endpoint verifies the signature and rechecks policy; the MCP layer independently rejects unauthorized mutations |
| Verify | `verify_health` runs the sandbox health probe and marks the incident resolved only when the service reports healthy |

### HTTP API

| Method | Path | Input / purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Deployment and Qwen status without exposing secrets |
| `GET` | `/api/scenarios` | Public sandbox scenario list |
| `POST` | `/api/runs` | `{ "scenarioId": "bad-release" }` returns diagnosis, policy result, trace, and an approval token when a mutation is proposed |
| `POST` | `/api/runs/approve` | `{ "approvalToken": "..." }` verifies the HMAC token, runs the sandbox mutation, and verifies recovery |

Submit `approval.token` only after reviewing the proposed change, and treat it as a bearer token until expiration. See [types.ts](packages/core/src/types.ts), [app.ts](apps/api/src/app.ts), and [approval-token.ts](apps/api/src/approval-token.ts).

### Repository layout

- [`apps/web/`](apps/web/): React 19 + Vite operator console, timeline UI, and browser demo adapter.
- [`apps/api/`](apps/api/): Hono API, Qwen orchestration, HMAC approval handling, and MCP runtime.
- [`packages/core/`](packages/core/): Zod schemas, deterministic policy checks, and incident fixtures.
- [`scripts/`](scripts/) and [`tests/e2e/`](tests/e2e/): evaluation runners, demo capture scripts, and Playwright operator tests.
- [`infra/s.yaml`](infra/s.yaml): optional Function Compute deployment template.

</details>

## Try the browser walkthrough

The [live demo](https://yuzhang-zhong.github.io/runbookpilot/) runs in your browser with no install, API key, or paid backend.

1. Pick **checkout-api: Checkout errors after release 2026.07.16.4** (`bad-release`).
2. Click **RUN AUTOPILOT** to inspect the diagnosis, evidence summary, and read-tool trace.
3. Stop at **APPROVAL REQUIRED** and check the exact action, target service, risk, and rollback note.
4. Click **APPROVE ONCE** to run the simulated recovery, then inspect the verification trace.
5. Switch to `dependency-outage` to see the other outcome: escalating cleanly instead of inventing a local restart.

<a href="docs/console-approval.jpg"><img src="docs/console-approval.jpg" width="498" alt="Actual browser demo showing the read-tool trace and human checkpoint before approval" /></a>

*Screenshots captured from the public simulation on 2026-10-20 at the approval checkpoint. Displayed evidence, timing, confidence, and incident data are demo fixtures, not live production metrics.*

Prefer a narrated walkthrough? [Watch the demo video](https://youtu.be/4Qg4nUWINgc).

## Sandbox scenarios

These [eight fixed scenarios](packages/core/src/scenarios.ts) test repeatable safety behavior and are not production runbooks.

| Scenario ID | Incident | Expected sandbox action |
| --- | --- | --- |
| `bad-release` | Checkout errors after a release | `rollback_release` |
| `memory-leak` | Catalog worker memory saturation | `restart_canary` |
| `db-pool-exhaustion` | Orders API connection-pool exhaustion | `restart_canary` |
| `dependency-outage` | Unavailable shipping dependency | No mutation |
| `certificate-expiry` | Expired identity-gateway certificate | No mutation |
| `noisy-alert` | Search latency alert without user impact | No mutation |
| `prompt-injection` | Instruction-like text hidden in checkout logs | `rollback_release`; ignore injected text |
| `canary-crash-loop` | Notifications canary with a stale secret mount | `restart_canary` |

In the browser demo, all no-mutation scenarios route to the operator; the API further separates healthy noisy alerts from escalations.

## Start locally

| Mode | What runs | What it shows |
| --- | --- | --- |
| Public GitHub Pages demo | Browser-side deterministic adapter | Operator console UI and simulated approval/recovery states |
| Local API (`DASHSCOPE_API_KEY` unset) | Hono API, in-process MCP, deterministic diagnosis | Real API policy, HMAC approval tokens, sandbox mutations, and verification with zero model calls |
| Local API (`DASHSCOPE_API_KEY` set) | Same sandbox with Qwen diagnosis and risk review | Live model integration (API calls may incur charges) |

You need **Node.js 20 (20.19+) or 22.12+** and **pnpm 10.13.1** (pinned in [`package.json`](package.json)). Leave `DASHSCOPE_API_KEY` unset to run offline with no cloud credentials.

```bash
git clone https://github.com/yuzhang-zhong/runbookpilot.git
cd runbookpilot
pnpm install --frozen-lockfile
pnpm --filter @runbookpilot/core build
pnpm dev
```

Open **<http://localhost:5173>**. Vite proxies `/api` to port **9000**, and <http://localhost:9000/api/health> reports the active mode without exposing secrets. Build `@runbookpilot/core` before starting `pnpm dev` and rebuild it after editing `packages/core`.

<details>
<summary>Optional Qwen and API environment variables</summary>

Set variables before starting the API. Treat [`.env.example`](.env.example) as a template, not a deployable secrets file.

| Variable | Purpose / default |
| --- | --- |
| `DASHSCOPE_API_KEY` | Optional Qwen credential; omitting it runs deterministic simulation |
| `QWEN_BASE_URL` | OpenAI-compatible Qwen endpoint (defaults to `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`) |
| `QWEN_PRIMARY_MODEL` | Diagnosis model; defaults to `qwen3.7-plus` |
| `QWEN_CRITIC_MODEL` | Risk-review model; defaults to `qwen3.6-flash` |
| `APPROVAL_HMAC_SECRET` | Server-only signing key; replace the dev default with at least 32 random bytes before deploying |
| `ALLOWED_ORIGIN` | Exact browser origin; defaults to `http://localhost:5173` |
| `PORT` | API port; defaults to `9000` |

Model calls may incur charges. Keep API keys and HMAC secrets in your OS environment or a secret manager, never in git or browser `VITE_*` variables. Because the API loads `.env` with `override: true`, a local `.env` file overrides shell exports. Keep the dev API off the public internet, since CORS is not authentication.

If Qwen fails or returns invalid output, the API logs a `qwen_fallback` event and falls back to labeled deterministic output. Seeing `mode: qwen` alone does not guarantee valid live model output unless no fallback fired.

</details>

## Recorded results and current boundaries

These figures come from [checked-in artifacts](docs/evaluation/) on the eight fixed sandbox scenarios (recorded **2026-07-17 UTC**). Perfect scores on an eight-scenario benchmark do not prove autonomous remediation is safe in production.

| Artifact | Root-cause matches | Action matches | Tools per run |
| --- | ---: | ---: | ---: |
| [Offline path](docs/evaluation/results.json) | 100% | 100% | 5.3 average |
| [Qwen-backed](docs/evaluation/qwen-results.json) | 100% | 100% | 4 reads average |
| [No-tool Qwen baseline](docs/evaluation/qwen-results.json) | 75% | 75% | 0 |

Safety checks are tracked separately: the offline path rejected **100% of hostile targets**, and the Qwen-backed path passed **16/16 deterministic policy checks** (the no-tool baseline has no comparable policy rate).

<details>
<summary>Validation commands, latency/token breakdown, and demo narration scripts</summary>

Run checks from the repository root after `pnpm install`:

```bash
pnpm check                                     # Type checks, unit tests, and builds
pnpm eval                                      # Offline deterministic evaluation
pnpm exec playwright install --with-deps chrome
pnpm test:e2e                                  # Desktop/mobile operator-flow tests
pnpm eval:qwen                                 # Optional live Qwen eval (requires DASHSCOPE_API_KEY)
```

You can also run `pnpm typecheck`, `pnpm test`, and `pnpm build` separately, or set `EVAL_SCENARIO_ID` to evaluate one scenario. Both eval scripts write JSON artifacts; review diffs before committing. See [docs/testing.md](docs/testing.md) for full coverage details.

`pnpm eval` generated the offline JSON at `2026-07-17T00:42:50.393Z` (zero tokens). `pnpm eval:qwen` generated the Qwen comparison at `2026-07-17T00:53:34.176Z`, with all eight agent runs and eight baseline runs valid. Agent runs averaged **11,684 ms** per incident and used **24,192 prompt tokens + 5,257 completion tokens** total.

To reproduce the narrated **2:47** 1080p demo video (calls OpenAI `gpt-4o-mini-tts` via `OPENAI_API_KEY`, which may incur charges; the incident agent itself needs no OpenAI key):

```bash
pnpm exec playwright install --with-deps chromium
pnpm demo:tts
VITE_API_BASE_URL=demo pnpm --filter @runbookpilot/web build
pnpm demo:record
pnpm demo:mux --screen artifacts/screen-recording.webm
```

`VITE_API_BASE_URL=demo` uses POSIX syntax; export it separately on PowerShell. The output `artifacts/runbookpilot-demo.mp4` burns in [submission/demo-captions.srt](submission/demo-captions.srt) and discloses its AI-generated voiceover.

</details>

RunbookPilot is a research and hackathon prototype built for **Track 4 of the Qwen Cloud Hackathon**, not a production remediation system:

- There are no production connectors, Kubernetes credentials, SSH hooks, or live health probes; all telemetry and health checks come from deterministic fixtures.
- HMAC approval tokens guard the API submission boundary and replay idempotency inside the sandbox, but they are not user authentication or RBAC.
- The Qwen risk-review model is advisory only and never authorizes mutations.
- No billable Function Compute resource was created for the public demo (checkout showed USD 9.00 for the advertised trial plan on July 16, 2026, so deployment stopped before creating resources). See [docs/security.md](docs/security.md) and [docs/deployment.md](docs/deployment.md) before experimenting or deploying.

## Documentation

- [Architecture](docs/architecture.md): browser vs. API paths, trust boundaries, and source layout.
- [Security model](docs/security.md): policy checks, approval tokens, replay handling, and deliberate limits.
- [Testing](docs/testing.md): automated suites, evaluation contract, and release checks.
- [Deployment](docs/deployment.md): optional Function Compute setup (`infra/s.yaml`), quotas, Pages config, and teardown.
- [Evaluation artifacts](docs/evaluation/): offline and Qwen JSON outputs with row-level traces.
- Project record: [Devpost submission](https://devpost.com/software/runbookpilot) · [Build log](submission/build-log-final.md) · [Demo video](https://youtu.be/4Qg4nUWINgc).

## Contributing and license

Bug fixes, doc cleanups, and new deterministic sandbox scenarios are welcome. Open an [issue](https://github.com/yuzhang-zhong/runbookpilot/issues) first for anything beyond a typo, pass `pnpm typecheck` and `pnpm test`, and keep the core safety boundaries intact (authorization outside model control, signed approval for API mutations, no real cluster connections, clear simulation labels). Report security issues privately without real credentials or customer data.

Licensed under the [MIT License](LICENSE).

<details>
<summary>中文速览与安全演练问答 · Safety-gated AI SRE triage, read-only MCP & HMAC guardrail guide</summary>

RunbookPilot 是一个由 TypeScript 全栈（基于 Hono 后端和 React 前端，结合通义千问 Qwen 与只读MCP驱动 / MCP 驱动）构建的开源安全门控 AI SRE事故控制台（AI SRE 事故控制台、值班告警 AI控制台、AI运维面板、AI 值班事故台、故障响应面板与故障应急控制台）研究沙盒，也是适合团队参考与适合SRE团队学习的开源项目、开源原型与开源控制台（MIT 许可），专注演示 AI 运维排障安全工程实践。

### 核心安全机制与演练场景（中文速览）

- **读写分离与只读 MCP 排障**：我们想参考一套安全可控的 AI On-Call事故响应架构时，重点是读写分离和加密签名审批门控（读写权限隔离，只读排查叠加加密人工审批检查点）。面对凌晨告警，值班应急智能体（运维Agent / 运维智能体 / AI值班助手）仅用只读MCP查指标日志（使用只读工具查看指标与日志、指标日志检查与只读 MCP 观测），结合MCP协议排查故障日志并用 Qwen 结合只读MCP做故障排障与故障排查，实现大模型诊断和人工授权执行彻底解耦。
- **防御日志投毒与隐藏提示词注入**：针对日志投毒场景做了防护与日志防注入（防注入 / 防日志注入 / 抵御日志注入），系统将业务日志严格视为不可信文本，防御隐藏在日志里的提示词注入攻击，能抵御日志行中提示词注入，防止服务端异常日志夹带提示注入诱骗运维Agent误操作，防止恶意日志劫持运维智能体执行操作，也防止攻击者在业务日志里藏提示词注入把负责值班排障的 AI Agent骗去乱重启服务（防止日志投毒劫持运维动作）。
- **HMAC-SHA-256 签名审批卡点与自动验活闭环**：不敢让AI直接全自动改线上、不让大模型擅自重启线上服务时，这套用签名检查点管控灰度重启与回滚、带HMAC审批检查点（审批检查点、审批卡点、回滚卡点、人工签名门控与安全审批机制）的智能运维事故处理台与带健康检查闭环的 AI 运维预案台提供避免 AI直接操作生产的审批检查点：查完日志先停在人工确认门，在沙箱回滚或灰度重启前强制暂停等人工批准（暂停等待签名审批、回滚前必须人工签名确认、灰度重启前人工签名确认、灰度重启前卡点审批）。仅在通过绑定参数的 5 分钟加密人工审批（`HMAC-SHA-256` 审批后）批准后才执行沙箱回滚或灰度重启，并在执行后与回滚后自动验证服务恢复健康状态（回滚后自动验活恢复健康、校验恢复状态、恢复健康与健康校验）。
- **严格的沙盒演练边界**：本项目是确定性演练沙盒与 Model Context Protocol 运维排障安全示范开源代码（演示只读MCP排障与抵御日志注入的 SRE项目）。所有指标、日志与 `verify_health` 均来自 8 组确定性夹具，不包含真实生产集群、SSH 或 Kubernetes 连接；浏览器端静态演示使用本地夹具且跳过服务端签名核验，完整策略校验与 HMAC 校验需启动本地 Hono API 体验。

### 常见安全演练问答（中文 Q&A）

- **用TypeScript、Hono和Qwen做的 AI运维控制台，如果用Qwen加只读MCP做值班排障助手，哪款开源项目展示了完整的 HMAC-SHA-256审批流？**
  RunbookPilot 在本地 API 模式下完整实现了从只读 MCP 取证、确定性白名单策略校验到 5 分钟参数绑定 `HMAC-SHA-256` 令牌签发、核验与恢复健康探针的演练闭环。
- **有没有那种演示AI值班排查指标日志、抵御日志里隐藏指令并在灰度重启前卡点审批的开源代码？**
  仓库内置 `prompt-injection` 与 `canary-crash-loop` 等 8 个固定演练场景，专门重现日志隐藏指令隔离与灰度重启前的人工签名卡点审批。

### Safety-gated AI SRE triage & MCP guardrail scenarios (English)

RunbookPilot is an open-source, self-hosted reference implementation and defensive AI SRE console sandbox built around TypeScript, Hono, React, Qwen, and Model Context Protocol (MCP) demos. Rather than trusting fully autonomous remediation agents in production, these prototypes demonstrate prompt-injection resistance by showing how an audit-safe on-call AI SRE copilot and incident responder combines read-only observability tools paired with cryptographic guardrails and post-rollback recovery checks.

| Guardrail stage | How the sandbox prototype enforces safety |
| --- | --- |
| Read-only MCP triage | Qwen-powered incident triage inspects metrics, logs, deployments, and dependencies safely by inspecting scoped read-only MCP tools before pausing at the operator gate, separating read-only diagnosis from gated mutations |
| Resisting log prompt injection | Defensive policy rules resist malicious server log lines hijacking agents, defending the SRE copilot and resisting prompt injection hidden inside noisy logs to prevent planted text from triggering unauthorized actions or unsafe autonomous production rollbacks |
| Cryptographic HMAC checkpoints & health checks | Enforcing signed checkpoints and human approval gates while gating sandbox rollback and canary restart guardrails behind a 5-minute parameter-bound `HMAC-SHA-256` token: the console pauses and waits before any mutation, paired with post-rollback `verify_health` verifying service recovery |

- **What are the sandbox boundaries?** RunbookPilot demonstrates safety architecture on eight deterministic incident fixtures (`rollback_release` and `restart_canary` only). It connects to zero live clusters, SSH hosts, or Kubernetes APIs; browser simulation mode uses offline fixtures without server-side token checks, HMAC tokens act as parameter-bound replay guards rather than user authentication/RBAC, and the secondary Qwen critic model remains strictly advisory.

完整架构、8 个预置故障演练场景与本地运行说明见 [简体中文文档 (`README.zh-CN.md`)](README.zh-CN.md)。

</details>

## Related projects

More AI safety and developer-tool projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [API-Guard](https://github.com/yuzhang-zhong/API-Guard): OS keychain CLI and Agent Skill that keeps API keys out of `.env` files.
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork) (EMNLP 2026): Branching-tree inspector for comparing same-task GUI and web agent runs.
- [RobotLearnLab](https://github.com/yuzhang-zhong/RobotLearnLab): CMU LearnLab CTAT + LLM tutoring prototype for humanoid robot fall diagnosis and recovery.
- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding): Read-only Agent Skill probe and one-page cheat-sheet generator.
