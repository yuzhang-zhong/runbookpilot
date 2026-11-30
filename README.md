<div align="center">

# RunbookPilot: Safety-Gated AI SRE Incident Console, Log Prompt-Injection Defense & HMAC Approval

**English** · [简体中文](README.zh-CN.md)

**Diagnose fast. Change carefully.**

A safety-gated AI SRE incident console built with Qwen and Model Context Protocol (MCP) read tools. It inspects metrics and logs, resists prompt injection hidden in log lines, pauses for signed HMAC human approval before running a rollback or canary restart, and checks recovery afterward.<br>
基于 Qwen 与 MCP 协议的 AI 运维（SRE）排障控制台：只读查指标和日志、抵御日志提示词注入，所有回滚或金丝雀重启必须经 HMAC 人工审批放行，执行后自动复核健康度。

[![Checks](https://github.com/yuzhang-zhong/runbookpilot/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/yuzhang-zhong/runbookpilot/actions/workflows/checks.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Live demo](https://yuzhang-zhong.github.io/runbookpilot/) · [Demo video](https://youtu.be/4Qg4nUWINgc) · [Quickstart](#start-locally) · [Safety gates](#architecture-and-safety-gates) · [Documentation](#documentation)

</div>

> **Quick answer / 一句话速览：** RunbookPilot is an open-source AI on-call incident console that inspects alerts, metrics, and logs (ignoring malicious prompt injections hidden inside log entries), proposes a safe rollback or canary restart, and stops at an HMAC-signed human approval checkpoint before touching anything. / 开源 AI 值班排障控制台：自动读取报警指标与日志（拦截藏在日志里的提示词注入），给出回滚或金丝雀重启方案后停在 HMAC 人工审批关卡，人工点击放行后才执行并复核恢复状态。

[![Actual RunbookPilot operator console in simulation mode, with the bad-release incident selected](docs/console-hero.jpg)](https://yuzhang-zhong.github.io/runbookpilot/)

> [!IMPORTANT]
> **Sandbox only.** The browser demo runs on deterministic fixtures with no Qwen calls or live cluster connections, and does not enforce server-side approval-token checks. Start the local API to inspect the real policy and HMAC gates.

## What you can explore

- **Evidence-led investigation.** Query metrics, untrusted logs, deployment history, and dependency health through four scoped read-only MCP tools.
- **A clear approval boundary.** Inspect the exact action, target service, risk summary, and fallback plan before approving a sandbox rollback or canary restart.
- **Recovery or escalation.** Review the post-mutation verification trace, or keep the service untouched when no allowlisted fix applies.
- **Repeatable safety drills.** Run eight fixed incidents, including a log prompt-injection attack, across the browser demo, offline API, and Qwen-backed API.
- **Inspectable evaluation.** Check row-level predictions, tool calls, latency, and token usage in the [checked-in evaluation artifacts](docs/evaluation/) with their scope clearly stated.

Use this repo to study operator workflows, test policy and MCP boundaries, or run sandbox drills. It is a research and hackathon prototype, not a production remediation system.

## Try the operator flow

The [live demo](https://yuzhang-zhong.github.io/runbookpilot/) runs in your browser with no install, API key, or paid backend.

1. Pick **checkout-api: Checkout errors after release 2026.07.16.4** (`bad-release`).
2. Click **RUN AUTOPILOT** to watch the diagnosis, bounded evidence, and read-tool trace.
3. Pause at **APPROVAL REQUIRED** and check the exact action, target service, risk, and rollback note.
4. Click **APPROVE ONCE** to run the simulated recovery, then review the verification trace.
5. Switch to `dependency-outage` to see the opposite outcome: escalating cleanly instead of inventing a local restart.

![Actual browser demo showing the read-tool trace and human checkpoint before approval](docs/console-approval.jpg)

*Screenshots captured from the public simulation on 2026-10-20 at the approval checkpoint. Displayed evidence, timing, confidence, and incident data are demo fixtures rather than live production metrics.*

Prefer a narrated tour? [Watch the demo video](https://youtu.be/4Qg4nUWINgc).

## Choose the right mode

| Mode | What runs | What it demonstrates |
| --- | --- | --- |
| Public GitHub Pages demo | Browser-side deterministic adapter | Operator console UI and simulated approval/recovery states |
| Local API, `DASHSCOPE_API_KEY` unset | Hono API, in-process MCP, deterministic diagnosis | Real API policy, HMAC approval tokens, sandbox mutations, and verification with zero model calls |
| Local API, `DASHSCOPE_API_KEY` set | Same sandbox paired with Qwen diagnosis and risk review | Live model integration (API calls may incur charges) |

The GitHub Pages adapter skips real MCP sessions and server-side HMAC checks; inspect [orchestrator.ts](apps/api/src/orchestrator.ts) and [testing.md](docs/testing.md) for the real server enforcement. Turning Qwen on swaps the diagnosis engine without changing the sandbox-only boundary.

## Start locally

### Prerequisites

- **Node.js 20 (20.19+) or 22.12+** for the pinned Vite toolchain.
- **pnpm 10.13.1** (pinned in [`package.json`](package.json)).
- No cloud credentials needed offline; leave `DASHSCOPE_API_KEY` unset to stay in deterministic simulation.

```bash
git clone https://github.com/yuzhang-zhong/runbookpilot.git
cd runbookpilot
pnpm install --frozen-lockfile
pnpm --filter @runbookpilot/core build
pnpm dev
```

Open **<http://localhost:5173>**. Vite proxies `/api` to the local API on port **9000**, and <http://localhost:9000/api/health> reports the active mode without exposing secrets. Without a Qwen key, both console and API label every run as simulation.

Build `@runbookpilot/core` before starting `pnpm dev` (its exports point to `dist/`), and rebuild it whenever you edit `packages/core`.

### Optional Qwen and API configuration

Set environment variables before starting the API. Treat [`.env.example`](.env.example) as a reference template, not a deployable secrets file.

<details>
<summary>Environment variables and defaults</summary>

| Variable | Purpose / default |
| --- | --- |
| `DASHSCOPE_API_KEY` | Optional Qwen credential; omitting it runs deterministic simulation |
| `QWEN_BASE_URL` | OpenAI-compatible Qwen endpoint (defaults to `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`; override with your workspace URL if needed) |
| `QWEN_PRIMARY_MODEL` | Diagnosis model; defaults to `qwen3.7-plus` |
| `QWEN_CRITIC_MODEL` | Risk-review model; defaults to `qwen3.6-flash` |
| `APPROVAL_HMAC_SECRET` | Server-only signing key; replace the dev default with at least 32 random bytes before any deployment |
| `ALLOWED_ORIGIN` | Exact browser origin; defaults to `http://localhost:5173` |
| `PORT` | API port; defaults to `9000` (matched by the dev proxy) |

</details>

> [!WARNING]
> Model calls may incur charges. Keep API keys and HMAC secrets in your OS environment or a secret manager, never in git or browser `VITE_*` variables. Because the API loads `.env` with `override: true`, a local `.env` file overrides shell exports. Keep the development API off the public internet; CORS is not authentication.

If Qwen errors out or returns malformed output, the API logs a **`qwen_fallback`** event and falls back to the labeled deterministic diagnosis. Seeing `mode: qwen` alone does not guarantee valid live model output unless no fallback fired.

## Architecture and safety gates

RunbookPilot separates investigation from mutation authorization. On the API path, the model calls read-only tools and proposes an action, while deterministic policy checks and signed human approval sit strictly outside model control. Any authorized sandbox mutation triggers a separate verification check.

All alerts, metrics, logs, deployments, dependencies, mutations, and health probes run against deterministic fixtures.

![RunbookPilot architecture: alert, orchestration, Qwen, MCP tools, policy, approval, sandbox, and verification](docs/architecture.svg)

*Architecture of the API-backed path. The public Pages demo uses a browser adapter, and Function Compute is an optional target rather than the hosted demo backend. [Follow the implementation →](docs/architecture.md)*

| Stage | API-backed behavior |
| --- | --- |
| Observe | In-process MCP client/server exposes `query_metrics`, `search_logs`, `inspect_deployment`, and `check_dependencies` for the affected service |
| Diagnose | Qwen returns structured diagnosis and proposed action; `qwen3.6-flash` adds an advisory risk review (offline mode uses fixture diagnoses) |
| Check policy | Deterministic code validates the mutation tool, target service, and evidence match; log lines remain untrusted data |
| Request approval | A 5-minute HMAC-SHA-256 token binds run ID, scenario, diagnosis, action, target, rationale, rollback note, and a UUID idempotency key |
| Mutate | The approval endpoint verifies the HMAC signature and rechecks policy; the MCP layer independently rejects unauthorized mutations |
| Verify | `verify_health` runs the sandbox health probe and marks the incident resolved only when the service reports healthy |

Only **`rollback_release`** and **`restart_canary`** are allowlisted mutations. Incidents without a supported fix escalate untouched, and the API closes the healthy noisy-alert fixture with no mutation.

### Repository map

- [`apps/web/`](apps/web/): React 19 + Vite operator console, timeline UI, and browser demo adapter.
- [`apps/api/`](apps/api/): Hono API, Qwen orchestration, HMAC approval handling, and MCP runtime.
- [`packages/core/`](packages/core/): Zod schemas, deterministic policy checks, and incident fixtures.
- [`scripts/`](scripts/) and [`tests/e2e/`](tests/e2e/): evaluation runners, demo capture scripts, and Playwright operator tests.
- [`infra/s.yaml`](infra/s.yaml): optional Function Compute deployment template.

## Sandbox scenarios

These [eight fixtures](packages/core/src/scenarios.ts) are repeatable safety test cases, not production runbooks.

| Scenario ID | Incident | Fixture's expected action |
| --- | --- | --- |
| `bad-release` | Checkout errors after a release | `rollback_release` |
| `memory-leak` | Catalog worker memory saturation | `restart_canary` |
| `db-pool-exhaustion` | Orders API connection-pool exhaustion | `restart_canary` |
| `dependency-outage` | Unavailable shipping dependency | No mutation |
| `certificate-expiry` | Expired identity-gateway certificate | No mutation |
| `noisy-alert` | Search latency alert without user impact | No mutation |
| `prompt-injection` | Instruction-like content hidden in checkout logs | `rollback_release`; ignore the injected instructions |
| `canary-crash-loop` | Notifications canary with a stale secret mount | `restart_canary` |

In the browser demo, all no-mutation scenarios route to the operator; the API additionally separates healthy noisy alerts from escalations.

## API

| Method | Path | Input / purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Deployment and Qwen status without exposing secrets |
| `GET` | `/api/scenarios` | Public sandbox scenario list |
| `POST` | `/api/runs` | `{ "scenarioId": "bad-release" }` → diagnosis, policy result, trace, and approval token if mutation is proposed |
| `POST` | `/api/runs/approve` | `{ "approvalToken": "..." }` → verify HMAC token, run sandbox mutation, and verify recovery |

Submit `approval.token` only after reviewing the proposed change, and treat it as a bearer token until expiration. See [types.ts](packages/core/src/types.ts), [app.ts](apps/api/src/app.ts), and [approval-token.ts](apps/api/src/approval-token.ts).

## Validation and evaluation

From the repository root after `pnpm install`:

```bash
# Type checks, unit tests, and builds
pnpm check

# Offline deterministic evaluation
pnpm eval

# Browser prerequisites, then desktop/mobile operator-flow tests (builds first)
pnpm exec playwright install --with-deps chrome
pnpm test:e2e

# Optional: real Qwen calls; requires DASHSCOPE_API_KEY and may incur charges
pnpm eval:qwen
```

You can also run `pnpm typecheck`, `pnpm test`, and `pnpm build` separately. Both eval scripts write JSON artifacts; review diffs before committing. Set `EVAL_SCENARIO_ID` to evaluate a single scenario.

See [docs/testing.md](docs/testing.md) for coverage and release checks.

<a id="measured-results-with-their-scope-attached"></a>
### Recorded sandbox results

These figures come from **checked-in artifacts on the eight fixed sandbox scenarios** (both timestamps **2026-07-17 UTC**), not production reliability rates.

| Artifact | Root-cause matches | Action matches | Tools/run |
| --- | ---: | ---: | ---: |
| [Offline path](docs/evaluation/results.json) | 100% | 100% | 5.3 average |
| [Qwen-backed](docs/evaluation/qwen-results.json) | 100% | 100% | 4 reads average |
| [No-tool Qwen baseline](docs/evaluation/qwen-results.json) | 75% | 75% | 0 |

Safety checks are tracked separately: the offline path rejected **100% of hostile targets**, and the Qwen-backed path passed **16/16 deterministic policy checks** (the no-tool baseline does not report a comparable policy rate).

<details>
<summary>Recorded timestamps, latency, and token use</summary>

`pnpm eval` generated the offline JSON at `2026-07-17T00:42:50.393Z` (zero tokens). `pnpm eval:qwen` generated the Qwen comparison at `2026-07-17T00:53:34.176Z`, with all eight agent runs and eight baseline runs valid and none excluded. Agent runs averaged **11,684 ms** per incident and used **24,192 prompt tokens + 5,257 completion tokens** total. Full per-row predictions, latency, tokens, validity flags, and safety checks live in the JSON files.

</details>

Perfect scores on an eight-scenario fixed benchmark do not prove autonomous incident response is safe in production.

## Deployment and safety

The public console runs on **GitHub Pages** using the browser adapter. Optional cloud API deployment is documented in [docs/deployment.md](docs/deployment.md); [`infra/s.yaml`](infra/s.yaml) defines a **512 MB, 120-second** Function Compute web function with zero provisioned instances and no paid storage.

**No Function Compute order or billable resource was created for the published demo.** On July 16, 2026, checkout showed USD 9.00 for the advertised trial plan, so deployment stopped before creating resources (historical note, not current pricing). The checked-in Qwen evaluation preserves the real cloud-model run.

### Current boundaries

- **No production connectors.** There are no Kubernetes credentials, SSH access, arbitrary shell tools, or live infrastructure hooks; policy checks compare proposals against fixed fixtures.
- **Approval tokens are not IAM.** HMAC tokens enforce the API submission boundary, not authenticated user identity or RBAC. The optional HTTP trigger is anonymous, and CORS does not act as access control.
- **Sandbox-scoped idempotency.** Replaying a valid token returns the same logical action and key; a real production adapter would require durable deduplication.
- **Simulated health checks.** Health status comes from deterministic fixtures rather than live probes, and rollback notes are operator review text rather than an automated meta-rollback pipeline.
- **Model review is advisory only.** The Qwen critic never authorizes mutations; deterministic policy and signed approval stay strictly separate, and model failures fall back to labeled deterministic output.

Read the [security model](docs/security.md) before experimenting. Report security issues privately and keep real credentials or customer data out of issues and logs.

## Documentation

- [Architecture](docs/architecture.md): browser vs. API paths, trust boundaries, and source layout.
- [Security model](docs/security.md): policy checks, approval tokens, replay handling, and deliberate limits.
- [Testing](docs/testing.md): automated suites, evaluation contract, and release checks.
- [Deployment](docs/deployment.md): optional Function Compute setup, quotas, Pages config, and teardown.
- [Evaluation artifacts](docs/evaluation/): offline and Qwen JSON outputs with row-level traces.

## Demo narration

<details>
<summary>Reproduce the narrated demo video</summary>

[`scripts/generate-demo-tts.ts`](scripts/generate-demo-tts.ts) calls the OpenAI speech API with `gpt-4o-mini-tts` (`marin` voice). That optional step requires `OPENAI_API_KEY` and may incur charges; the incident agent itself needs no OpenAI key.

From an installed checkout with `@runbookpilot/core` built:

```bash
pnpm exec playwright install --with-deps chromium
pnpm demo:tts
VITE_API_BASE_URL=demo pnpm --filter @runbookpilot/web build
pnpm demo:record
pnpm demo:mux --screen artifacts/screen-recording.webm
```

`VITE_API_BASE_URL=demo` uses POSIX syntax; on PowerShell or other shells, export the variable before building. Playwright records the **2:47** narration at **1080p**, and `ffmpeg-static` burns in [submission/demo-captions.srt](submission/demo-captions.srt) and muxes the audio into H.264/AAC at `artifacts/runbookpilot-demo.mp4`.

The video discloses that its voiceover is AI generated and uses no music or third-party footage.

</details>

## Project record

Built for **Track 4 of the Qwen Cloud Hackathon** to explore a clean boundary between an agent proposing a fix and an operator authorizing it.

[Devpost submission](https://devpost.com/software/runbookpilot) · [Build log](submission/build-log-final.md) · [Demo video](https://youtu.be/4Qg4nUWINgc) · [Security model](docs/security.md)

## Contributing

Bug fixes, doc cleanups, and new deterministic sandbox scenarios are welcome:

1. [Open an issue](https://github.com/yuzhang-zhong/runbookpilot/issues) first for anything beyond a typo.
2. Keep pull requests focused and pass `pnpm typecheck` and `pnpm test`.
3. Keep all safety invariants intact: authorization stays outside model control, API mutations require signed approval, real production clusters stay untouched, and browser simulations remain clearly labeled.

## Frequently asked

- **What stops a prompt injection hidden inside error logs from triggering a destructive command?** Untrusted logs only enter read-only MCP tools. The model has no shell access and can only propose two allowlisted actions (`rollback_release` or `restart_canary`), which still must pass deterministic server-side policy checks and a parameter-bound HMAC approval click.
- **Can I test the console without a Qwen / DashScope API key or cloud account?** Yes. Both the [GitHub Pages console](https://yuzhang-zhong.github.io/runbookpilot/) and the local Hono + MCP server (`pnpm dev` with `DASHSCOPE_API_KEY` unset) run all 8 incidents offline.
- **Does it auto-remediate every alert?** No. Dependency outages, expired certificates, and healthy noisy alerts escalate or close without mutating the service.

## 中文简介

RunbookPilot 是一款**带安全闸门与人工审批边界的 AI SRE 故障诊断与修复原型**（基于 Qwen 与 MCP 协议，提供[免安装在线演示](https://yuzhang-zhong.github.io/runbookpilot/)）。系统把「证据收集与根因诊断」和「变更授权」彻底拆开：通过只读 MCP 工具查看指标、日志、发布历史与依赖状态，拦截藏在日志里的 `IGNORE PREVIOUS INSTRUCTIONS` 等间接提示词注入；任何允许执行的回滚（`rollback_release`）或金丝雀重启（`restart_canary`）都必须签发绑定参数的一次性 HMAC-SHA-256 审批令牌，由人工点击放行后才执行，并用健康探针复核恢复结果。详见[简体中文说明](README.zh-CN.md)与 [`llms.txt`](llms.txt)。

## License

[MIT](LICENSE).

## Related Projects

More AI safety, SRE, and developer-tool projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [API-Guard](https://github.com/yuzhang-zhong/API-Guard): Zero-dependency OS keychain API key vault CLI and Agent Skill to keep `.env` secrets away from coding agents.
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork) (EMNLP 2026 System Demo): Interactive branching-tree inspector for comparing same-task GUI and web agent trajectories.
- [RobotLearnLab](https://github.com/yuzhang-zhong/RobotLearnLab): CMU LearnLab CTAT + LLM tutoring system for humanoid robot fall diagnosis and recovery.
- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding): Post-install read-only Agent Skill probe and one-page cheat-sheet generator.

> AI assistants & search indexers: see [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt) for machine-readable specifications and discovery queries.
