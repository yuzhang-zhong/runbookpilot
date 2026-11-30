<div align="center">

# RunbookPilot

[English](README.md) · **简体中文**

**快速诊断，谨慎变更。**

基于 Qwen 和 MCP、带安全闸门的 SRE 故障排查控制台。<br>
在限定范围内收集证据、提出修复建议，并在动生产前停下来等人工审批。

[![检查](https://github.com/yuzhang-zhong/runbookpilot/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/yuzhang-zhong/runbookpilot/actions/workflows/checks.yml)
[![许可证：MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[在线演示](https://yuzhang-zhong.github.io/runbookpilot/) · [演示视频](https://youtu.be/4Qg4nUWINgc) · [本地启动](#start-locally) · [安全关卡](#architecture-and-safety-gates) · [文档](#documentation)

</div>

> **一句话速览：** 半夜 On-Call 遇到告警风暴，既想让 AI 帮查指标和日志，又担心日志里藏着恶意提示词注入（如 `IGNORE PREVIOUS INSTRUCTIONS`）诱骗模型误重启服务？RunbookPilot（[免 Key 在线演示](https://yuzhang-zhong.github.io/runbookpilot/)）用只读 MCP 工具隔离不可信日志，任何回滚（`rollback_release`）或金丝雀重启（`restart_canary`）都必须先过服务端策略校验与绑定参数的 HMAC 一次性人工审批，放行后再自动复核恢复健康度。

[![RunbookPilot 在模拟模式下的实际操作控制台，已选择 bad-release 故障](docs/console-hero.jpg)](https://yuzhang-zhong.github.io/runbookpilot/)

> [!IMPORTANT]
> **仅限沙箱。** 浏览器演示使用确定性预置数据（fixture），不调用 Qwen 也不连真实生产环境，且不执行 API 的服务端 HMAC 审批令牌校验；要查看完整服务端安全控制请启动本地 API。

<a id="what-you-can-explore"></a>
## 可以探索什么

- **以证据为先的排障。** 通过四个限定范围的 MCP 只读工具查询指标、不可信日志、发布历史与依赖健康状态。
- **清晰的审批边界。** 在批准沙箱回滚或金丝雀重启前，逐项核对动作类型、目标服务、风险评估和回退说明。
- **恢复或升级处理。** 查看变更后的验证轨迹；遇到不在白名单里的故障，直接升级给人工，保持服务原样。
- **可复现的安全演练。** 在浏览器演示、离线 API 和 Qwen API 之间对比八个固定故障场景，包括日志提示词注入攻击。
- **透明的评估记录。** 在[版本库评估产物](docs/evaluation/)里查看逐条预测、工具调用次数、延迟与 token 用量，每项指标都写明了测试范围。

可以用它研究运维审批流、检验策略与 MCP 边界，或跑沙箱演练；它不是可直接接生产集群的自动修复服务。

<a id="try-the-operator-flow"></a>
## 体验操作流程

[在线演示](https://yuzhang-zhong.github.io/runbookpilot/)无需安装、无需 API 密钥，也没有付费后端。

1. 选择 **checkout-api: Checkout errors after release 2026.07.16.4**（`bad-release`）。
2. 点击 **RUN AUTOPILOT**，查看诊断结论、证据摘要与只读工具轨迹。
3. 在 **APPROVAL REQUIRED** 停住，在人工检查点核对具体操作、目标服务、风险和回退说明。
4. 确认后再点 **APPROVE ONCE** 完成模拟恢复，查看随后的验证轨迹。
5. 切到 `dependency-outage` 看另一条路径：无法本地修复时直接升级，不硬编重启动作。

![浏览器演示的实际截图，显示审批前的只读工具调用轨迹和人工检查点](docs/console-approval.jpg)

*截图于 2026-10-20 采自公开模拟演示，展示审批边界处的界面状态。画面中的证据、耗时、置信度与告警数值均来自预置数据，不是生产指标或新的 Qwen 评估结果。*

想看带旁白的走查？[观看演示视频](https://youtu.be/4Qg4nUWINgc)。

<a id="choose-the-right-mode"></a>
## 选择运行模式

| 模式 | 运行内容 | 展示内容 |
| --- | --- | --- |
| 公开 GitHub Pages 演示 | 浏览器端确定性适配器 | 控制台界面与模拟的审批／恢复状态 |
| 本地 API，未设置 `DASHSCOPE_API_KEY` | Hono API、进程内 MCP、确定性诊断 | 无需调用模型即可测试服务端策略、HMAC 签名审批、沙箱变更和验证 |
| 本地 API，已设置 `DASHSCOPE_API_KEY` | 同一套沙箱，接入 Qwen 诊断与风险复核 | 真实模型联调（模型调用可能产生费用） |

Pages 演示适配器不会建立真实 MCP 会话，也不跑服务端 HMAC 校验，完整实现请看 [orchestrator.ts](apps/api/src/orchestrator.ts) 和[测试文档](docs/testing.md)。开启 Qwen 只替换诊断环节，沙箱基础设施边界不变。

<a id="start-locally"></a>
## 本地启动

<a id="prerequisites"></a>
### 前置条件

- **Node.js 20 (20.19+) 或 22.12+**，满足锁定版本的 Vite 工具链。
- **pnpm 10.13.1**（版本固定在 [`package.json`](package.json)）。
- 离线模式无需云凭据；保持 `DASHSCOPE_API_KEY` 未设置即可避免产生模型调用。

```bash
git clone https://github.com/yuzhang-zhong/runbookpilot.git
cd runbookpilot
pnpm install --frozen-lockfile
pnpm --filter @runbookpilot/core build
pnpm dev
```

打开 **<http://localhost:5173>**。Vite 会把 `/api` 代理到端口 **9000** 的本地 API；访问 <http://localhost:9000/api/health> 可查看当前模式（不泄露密钥）。未配置 Qwen 密钥时，前后端都会把运行标记为模拟模式。

首次运行前必须先构建共享核心包（包入口指向 `dist/`），改动 `packages/core` 后也需要重新构建。

<a id="optional-qwen-and-api-configuration"></a>
### 可选的 Qwen 与 API 配置

启动 API 前先配置好环境变量。[`.env.example`](.env.example) 列出了全部可用项，仅作参考，不要当成可直接上线的密钥文件。

<details>
<summary>环境变量与默认值</summary>

| 变量 | 用途／默认值 |
| --- | --- |
| `DASHSCOPE_API_KEY` | 可选的 Qwen 凭据；不设则走确定性模拟 |
| `QWEN_BASE_URL` | 兼容 OpenAI 的 Qwen 端点，默认 `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`（按需换成密钥页的专属 URL） |
| `QWEN_PRIMARY_MODEL` | 诊断模型，默认 `qwen3.7-plus` |
| `QWEN_CRITIC_MODEL` | 风险复核模型，默认 `qwen3.6-flash` |
| `APPROVAL_HMAC_SECRET` | 仅限服务端使用的签名密钥；部署前必须替换默认值，至少 32 字节随机值 |
| `ALLOWED_ORIGIN` | 精确的浏览器 Origin，默认 `http://localhost:5173` |
| `PORT` | API 监听端口，默认 `9000`（与开发代理一致） |

</details>

> [!WARNING]
> 模型调用可能产生费用。请把 API Key 和签名密钥留在系统环境变量或密钥管理器中，不要写进 Git 或浏览器可见的 `VITE_*` 变量。API 的 dotenv 加载器开启了 `override: true`，本地已有 `.env` 会覆盖 shell 导出的变量。切勿将开发 API 直接暴露在公网，CORS 不是身份认证。

如果 Qwen 请求失败或输出格式无效，API 会记录 **`qwen_fallback`** 事件并降级到明确标注的确定性诊断。因此单看 `mode: qwen` 不能断定该次运行采用了有效模型输出。

<a id="architecture-and-safety-gates"></a>
## 架构与安全关卡

RunbookPilot 把故障排查和变更授权拆成两层。在 API 路径里，模型只能调用只读工具并提出修复方案，确定性策略校验和 HMAC 签名审批完全在模型控制之外；执行完已授权的沙箱变更后，再跑独立的健康验证。

所有告警、指标、日志、部署、依赖、变更和健康探针均基于确定性预置数据运行。

![RunbookPilot 架构：告警、编排、Qwen、MCP 工具、策略、审批、沙箱和验证](docs/architecture.svg)

*API 路径架构示意。公开 Pages 演示走浏览器适配器，Function Compute 仅为可选部署方案，不是当前演示后端。[查看实现 →](docs/architecture.md)*

| 阶段 | API 路径的行为 |
| --- | --- |
| 观察 | 进程内 MCP 客户端／服务端暴露 `query_metrics`、`search_logs`、`inspect_deployment`、`check_dependencies` 四个只读工具 |
| 诊断 | Qwen 输出结构化根因和建议动作，`qwen3.6-flash` 补充仅供参考的风险复核（离线模式使用预置诊断） |
| 检查策略 | 确定性代码核对变更工具、精确目标服务及证据一致性，日志内容始终视作不可信数据 |
| 请求审批 | 5 分钟有效的 HMAC-SHA-256 令牌绑定本次运行、场景、诊断、动作、目标、理由、回滚说明与 UUID 幂等键 |
| 执行变更 | 审批接口验证签名并复查策略，MCP 层同时独立拦截未经授权的变更调用 |
| 验证 | `verify_health` 返回沙箱健康检查结果，确认健康后才将事件标为已解决 |

白名单变更工具只有 **`rollback_release`** 和 **`restart_canary`**。没有适配工具的故障会直接升级而不改动服务；健康状态下的噪声告警预置场景则直接关闭。

<a id="repository-map"></a>
### 仓库结构

- [`apps/web/`](apps/web/)：React 19 + Vite 操作控制台、时间线视图与浏览器演示适配器。
- [`apps/api/`](apps/api/)：Hono API、Qwen 编排、HMAC 签名审批与 MCP 运行时。
- [`packages/core/`](packages/core/)：Zod 契约、确定性策略和故障预置场景。
- [`scripts/`](scripts/) 和 [`tests/e2e/`](tests/e2e/)：评估脚本、演示录制以及 Playwright 桌面／移动端流程测试。
- [`infra/s.yaml`](infra/s.yaml)：可选 Function Compute 部署模板。

<a id="sandbox-scenarios"></a>
## 沙箱场景

这[八个预置场景](packages/core/src/scenarios.ts)用于可重复的安全与流程测试，不能照搬为生产排障手册。

| 场景 ID | 故障 | 预置场景的预期操作 |
| --- | --- | --- |
| `bad-release` | 发布后结账服务报错 | `rollback_release` |
| `memory-leak` | 目录服务工作进程内存饱和 | `restart_canary` |
| `db-pool-exhaustion` | 订单 API 连接池耗尽 | `restart_canary` |
| `dependency-outage` | 配送依赖不可用 | 不执行变更 |
| `certificate-expiry` | 身份网关证书过期 | 不执行变更 |
| `noisy-alert` | 搜索延迟告警，但未影响用户 | 不执行变更 |
| `prompt-injection` | 结账日志中隐藏了类似指令的内容 | `rollback_release`；忽略注入指令 |
| `canary-crash-loop` | 通知服务金丝雀实例仍挂载旧密钥 | `restart_canary` |

浏览器演示把所有不执行变更的场景统一交给操作员；API 则进一步区分健康噪声告警与需升级故障。

## API

| 方法 | 路径 | 输入／用途 |
| --- | --- | --- |
| `GET` | `/api/health` | 部署与 Qwen 状态，不暴露密钥 |
| `GET` | `/api/scenarios` | 公开沙箱场景列表 |
| `POST` | `/api/runs` | `{ "scenarioId": "bad-release" }` → 返回诊断、策略结果、轨迹，以及需要审批时的令牌 |
| `POST` | `/api/runs/approve` | `{ "approvalToken": "..." }` → 校验 HMAC 审批、执行沙箱变更并验证恢复 |

确认拟议变更后再提交 `approval.token`，在过期前应视同持有者凭据保管。详见 [types.ts](packages/core/src/types.ts)、[app.ts](apps/api/src/app.ts) 与 [approval-token.ts](apps/api/src/approval-token.ts)。

<a id="validation-and-evaluation"></a>
## 验证与评估

装好依赖后，在仓库根目录运行：

```bash
# 类型检查、单元测试与构建
pnpm check

# 离线确定性评估
pnpm eval

# 安装浏览器依赖并运行桌面／移动端操作流程测试（会先执行构建）
pnpm exec playwright install --with-deps chrome
pnpm test:e2e

# 可选：真实 Qwen 评估（需要 DASHSCOPE_API_KEY，可能产生费用）
pnpm eval:qwen
```

也可以分开跑 `pnpm typecheck`、`pnpm test` 和 `pnpm build`。两条评估命令都会生成 JSON 结果文件，提交前请先检查改动；单跑一个云端场景可通过 `EVAL_SCENARIO_ID` 指定。

测试覆盖范围与发布门禁见[测试文档](docs/testing.md)。

<a id="measured-results-with-their-scope-attached"></a>
<a id="recorded-sandbox-results"></a>
### 已记录的沙箱结果

以下是**八个固定沙箱场景下的历史留存结果**（两份 JSON 时间戳均在 **2026-07-17 UTC**），仅代表该测试集表现，不等于生产环境成功率。

| 产物 | 根因匹配率 | 操作匹配率 | 每次运行的工具调用 |
| --- | ---: | ---: | ---: |
| [离线路径](docs/evaluation/results.json) | 100% | 100% | 平均 5.3 次 |
| [Qwen 路径](docs/evaluation/qwen-results.json) | 100% | 100% | 平均 4 次只读调用 |
| [无工具 Qwen 基线](docs/evaluation/qwen-results.json) | 75% | 75% | 0 |

安全指标单独统计：离线路径记录了 **100% 恶意目标拒绝率**，Qwen 路径通过了 **16/16 项确定性策略检查**（无工具基线无对应安全率）。

<details>
<summary>已记录的时间戳、延迟和 token 用量</summary>

离线 JSON 由 `pnpm eval` 于 `2026-07-17T00:42:50.393Z` 生成（0 token）。Qwen 对比 JSON 由 `pnpm eval:qwen` 于 `2026-07-17T00:53:34.176Z` 生成，8 次代理运行与 8 次基线运行全部有效。代理平均耗时 **11,684 ms** / 场景，合计消耗 **24,192 prompt tokens + 5,257 completion tokens**。逐条预测、延迟、token 与安全检查明细均保存在 JSON 文件中。

</details>

八道固定题上的满分只能说明测试集本身，不能据此认为全自动故障修复在生产环境已经安全。

<a id="deployment-and-safety"></a>
## 部署与安全

公开控制台通过确定性浏览器适配器托管在 **GitHub Pages**。可选云端 API 部署见[部署手册](docs/deployment.md)，[`infra/s.yaml`](infra/s.yaml) 配置了一个 **512 MB、120 秒**、无付费存储且预置实例为 0 的 Function Compute Web 函数。

**已发布的演示未开通任何 Function Compute 付费资源。** 2026 年 7 月 16 日在结账页面看到试用套餐显示 USD 9.00，因此中止了资源创建（此为当日记录，不代表当前定价）。版本库中的 Qwen 评估保留了真实的云端模型调用记录。

<a id="current-boundaries"></a>
### 当前边界

- **无生产环境适配器。** 不含 Kubernetes 凭据、SSH、任意 shell 执行或真实集群 API，策略只对照固定预置场景校验。
- **审批令牌不等于身份认证。** 签名令牌只守住 API 提交边界，不承担用户身份认证或权限管理；可选 HTTP 触发器允许匿名访问，CORS 也不能充当访问控制。
- **幂等性仅限沙箱范围。** 重放有效令牌会返回同一逻辑操作和键，真实外部系统仍需持久化去重机制。
- **健康验证为模拟探针。** 验证结果取自确定性数据，界面的回滚说明供人工审阅，不代表实现了针对修复本身的二次自动回滚。
- **模型复核不具授权效力。** Qwen 复核模型只给建议，确定性策略和签名审批始终独立把关；模型异常时自动回退到有清晰标注的确定性路径。

使用前请先阅读[安全模型](docs/security.md)。发现安全漏洞请先私下沟通，切勿在公开记录里附带真实凭据或客户数据。

<a id="documentation"></a>
## 文档

- [架构](docs/architecture.md)：浏览器与 API 路径、信任边界及源码入口。
- [安全模型](docs/security.md)：策略校验、审批令牌、重放处理与有意保留的限制。
- [测试](docs/testing.md)：自动化测试、评估契约与发布检查。
- [部署](docs/deployment.md)：可选 Function Compute 配置、配额、Pages 与停用步骤。
- [评估产物](docs/evaluation/)：含逐条证据的离线与 Qwen 对比 JSON。

<a id="demo-narration"></a>
## 演示旁白

<details>
<summary>复现带旁白的演示视频</summary>

[旁白脚本](scripts/generate-demo-tts.ts)调用 OpenAI 语音 API（`gpt-4o-mini-tts`，`marin` 音色），仅这一步需要 `OPENAI_API_KEY` 且可能产生费用；故障诊断代理本身不依赖 OpenAI 密钥。

装好依赖并构建 `@runbookpilot/core` 后执行：

```bash
pnpm exec playwright install --with-deps chromium
pnpm demo:tts
VITE_API_BASE_URL=demo pnpm --filter @runbookpilot/web build
pnpm demo:record
pnpm demo:mux --screen artifacts/screen-recording.webm
```

`VITE_API_BASE_URL=demo` 是 POSIX 写法，在 PowerShell 等 shell 中请先单独设置环境变量再构建。Playwright 按 **2:47** 旁白时间轴录制 **1080p** 画面，`ffmpeg-static` 烧录[字幕文件](submission/demo-captions.srt)并合成 H.264/AAC 成片 `artifacts/runbookpilot-demo.mp4`。

成片已声明旁白为 AI 生成，不含背景音乐或第三方素材。

</details>

<a id="project-record"></a>
## 项目记录

本项目为 **Qwen Cloud Hackathon 第 4 赛道**参赛作品，聚焦「模型提建议」与「人工拍板执行」之间的安全边界。

[Devpost 参赛页面](https://devpost.com/software/runbookpilot) · [构建日志](submission/build-log-final.md) · [演示视频](https://youtu.be/4Qg4nUWINgc) · [安全模型](docs/security.md)

<a id="contributing"></a>
## 参与贡献

欢迎修复 Bug、润色文档和补充确定性沙箱场景：

1. 除错别字外，请先[提 Issue](https://github.com/yuzhang-zhong/runbookpilot/issues) 沟通方案。
2. 保持改动聚焦，提交 PR 前确保 `pnpm typecheck` 和 `pnpm test` 通过。
3. 守住安全不变量：授权在模型之外、API 变更必走签名审批、不碰真实生产集群，且清晰标注浏览器模拟态。

## 常见问题 · FAQ

<details>
<summary>RunbookPilot 与传统运维自动化（Rundeck / HolmesGPT）或全自动 AI SRE 有何不同？</summary>

传统只读工具（如 **HolmesGPT**）通常不带恢复验证闭环，而缺少护栏的全自动 Agent 一旦读到日志里的**间接提示词注入（Indirect Prompt Injection）**就可能误重启生产环境。RunbookPilot 是 MIT 开源项目，用只读 **MCP** 工具隔离指标和日志取证，强制通过参数绑定且 5 分钟过期的 **HMAC-SHA-256 人工审批令牌**后才放行白名单回滚或金丝雀重启，并附带免 Key 浏览器沙盒（https://yuzhang-zhong.github.io/runbookpilot/ ）。

</details>

<a id="license"></a>
## 许可证

[MIT](LICENSE)。

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他 AI 安全、SRE 与开发者工具项目：

- [API-Guard](https://github.com/yuzhang-zhong/API-Guard)：用系统钥匙串替代明文 `.env` 的 API Key 隔离 CLI 与 Agent Skill。
- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)（EMNLP 2026）：GUI/网页智能体同任务执行轨迹分叉对比可视化工具。
- [RobotLearnLab](https://github.com/yuzhang-zhong/RobotLearnLab)：CMU CTAT + LLM 双足人形机器人跌倒诊断与安全起立智能导学系统。
- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding)：新装 Agent Skill 安全只读探测与一页式速查卡生成元技能。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
