# Free AI Tokens Tracker（全网免费 AI 模型 & 开发者额度状态追踪）

[![Last Verified](https://img.shields.io/badge/Last%20Verified-2026--11--28-10b981?style=flat-square)](#)
[![Channels](https://img.shields.io/badge/Channels-16%2B-38bdf8?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-a855f7?style=flat-square)](.github/ISSUE_TEMPLATE/submit-provider.md)
[![Follow on X](https://img.shields.io/badge/X-@GANGDANwangw-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/GANGDANwangw)

持续追踪全网公开可用的 **免费 AI 模型、API 免费层额度与限时免费窗口存活状态**，重点适配 OpenAI 兼容协议与开源本地模型网关（如 [@yetone](https://github.com/yetone) 开源的 [Magpie](https://github.com/yetone/magpie)）。

> **持续维护中**：所有渠道均尽量附上**实测日期、真实到账情况与已过期辟谣**。觉得有用欢迎点右上角 **Star** 防走丢，也可以关注我的 X [@GANGDANwangw](https://x.com/GANGDANwangw)（后续会同步更新多模型分路由配置实战）。
>
> 📖 **配套实测长文**：[穷人 Token 自由实战（上）：不开一家 AI 会员，本地聚合 6 家厂商、43 个免费模型（附白嫖总表）](https://x.com/GANGDANwangw/status/2126512318137999840)

---

## ⚠️ 安全与风控红线（使用前必读）

> 1. **切勿将 Codex / Gemini / Claude 等海外主力付费账号接入第三方反代网关**，极易触发平台风控标记、限频甚至封号。
> 2. **切勿使用日常主账号测试各类新平台额度**，建议使用独立测试账号体验免费层，并遵守各厂商服务条款（ToS）。
> 3. **合规边界**：本仓库**仅记录**各家公开免费的 API 层、新用户试用额度与官方限时活动，**不提供**任何共享 Key、破解工具、批量注册脚本或风控绕过方案。

---

## 🔥 2026-11-28 临期与避坑速报

- **🚨 即将到期（优先消耗）**
  - **腾讯 WorkBuddy 混元 HY4 Flash**：限免至 `2026-11-30 23:59`（约 100 万上下文，实测 ~150 TPS）。
  - **商汤小浣熊 SenseNova**：`sensenova-6.8-flash-lite` / `sensenova-6.8-flash` 限免至 `2026-12-01`。
- **❌ 实测打假 / 已失效**
  - **智谱 AutoClaw 国内版**：网传「新号送 2 亿 Token」活动已于 **2026 年 10 月过期**；`2026-11-28` 实测注册到账为 **`20,200` 积分**。
  - **阿里 Qoder / Qoder CN**：旧版 `DeepSeek-Flash`、`Qwen3.8-Flash` 的 `0` 限免已于 **11 月初结束**；`Qoder CN` 当前实测登录页存在黄屏异常，且每日 100 Credits 仅支持桌面端手动领取。
  - **华为果办 OfficeAce**：可正常调用（9 个模型），但剩余额度目前无法在面板查询（黑盒状态）。

---

## 本地模型网关与接入起点

| 项目 / 起点 | 说明 | 仓库 / 备注 |
| :--- | :--- | :--- |
| **Magpie** | 轻量级本地模型网关与路由工具（`127.0.0.1:3425`），兼容 OpenAI / Anthropic / Gemini 协议 | [yetone/magpie](https://github.com/yetone/magpie)（感谢 [@yetone](https://github.com/yetone)） |
| **Magpie 社区插件库** | 一键登录类厂商 Auth 插件集合 | [magpie-community/plugins](https://github.com/magpie-community/plugins) |
| **AWS Quick** | 注册可体验免费 **Opus**，导入 Magpie 后实测可用（4 个模型） | ✅ 已实测可用 |

---

## 一、Magpie 一键登录型（免 API Key，每日签到/领取）

> **插件维护建议**：社区提供聚合包 `magpie-our-free-model`（一个面板管理码道 / WorkBuddy / Qoder / ZCode / 小浣熊），但主力渠道建议**单装独立插件**——厂商调整接口时，聚合包统一发版往往会滞后。

| 状态 | 供应商 | 接入方式 / 插件 | 免费额度与模型亮点 | 实测备注（2026-11-28） |
| :--- | :--- | :--- | :--- | :--- |
| ✅ 有效 | **腾讯 WorkBuddy** | 国内 `workbuddy` / 国际 `workbuddy-ai` | 混元 **HY4 Flash** 限免至 `2026-11-30 23:59`（约 100 万上下文、~150 TPS）；每日签到 100 积分（国际新号 250）；`GLM-5.3-Flash` 倍率 `0.06x`（优于 DeepSeek V4.1 Flash 的 `0.17x`） | 已接入国内版（1 个模型）。**最急，临期优先用** |
| ⚠️ 异常/跳过 | **阿里 Qoder / Qoder CN** | `@magpie-community/opencode-qoder-auth` | 每日 10:00 桌面端手动领 100 Credits（30 天有效），可调 Kimi-K3.1-Pro、GLM-5.3、Qwen4-Max-Preview（`0.1x`）；旧 0 限免已于 11 月初结束 | 实测 `Qoder CN` 登录页黄屏异常，且无法由网关代领，已跳过 |
| ✅ 有效（有变更） | **智谱 ZCode / AutoClaw** | `@magpie-community/opencode-autoclaw-auth` | 装好提供 `autoclaw-cn` 与 `autoclaw`；ZCode 周末偶有 5 亿 Token 短窗口（含 `GLM-5.3-Flash`） | 已接入国内版（6 个模型）。**辟谣：网传「2 亿 Token」10 月已过期，实测到账 `20,200` 积分** |
| ✅ 有效 | **华为果办 + 码道** | `officeace-auth`（华为云 OAuth） | 同账号出 `officeace` + `codearts`：果办首注 4000 + 体验 500 积分；码道新号 4000 积分（30 天，学生认证 +4000），12-31 前日签 100–200 积分 | 已接入（共 9 + 12 = **21 个模型**）。**注意：OfficeAce 当前无法查询剩余额度** |
| ✅ 有效 | **商汤小浣熊** | `raccoon` | 注册送 3000 + 客户端登录送 3000 + 每日 00:00 发 300 积分；`sensenova-6.8-flash-lite` / `sensenova-6.8-flash` 免积分 | 已接入（11 个模型，积分 `0/6300`）。**SenseNova 限免至 `12-01`** |
| ⏳ 待测 | **千问办公** | `qwenwork` | 每日刷新 100 积分，可调 Qwen 系列模型 | 暂未接入，后续补测 |

---

## 二、OpenAI 兼容 API Key 免费池

通过命令行即可添加进本地网关路由组：

```bash
magpie provider add <provider-name> sk-your-api-key
```

| 状态 | 平台 | Base URL / 接口 | 免费额度与代表模型 | 注意事项 |
| :--- | :--- | :--- | :--- | :--- |
| ⏳ 待接入 | **OpenRouter `:free`** | `https://openrouter.ai/api/v1` | 免绑卡；20 RPM / 50 次/天（历史累计充值满 $10 提升至 1000 次/天）；约 28 个 `:free` 模型轮换（如 Inkling 975B、Nemotron 3 Ultra、Gemma 4） | 免费模型列表轮换较快 |
| ⚠️ 谨慎使用 | **Google AI Studio / Gemini** | `https://generativelanguage.googleapis.com/v1beta/openai` | 免绑卡；含 Gemini 4 Hydrogen（约 20 次/天）、3.8 Flash、2.5 Pro/Flash；**1M 超大上下文** | **Gemini 系极易风控标记，不建议主力号接反代**；且免费层数据会被用于改进 Google 产品 |
| ⏳ 待接入 | **Groq** | Groq OpenAI 兼容接口 | 免绑卡；`gpt-oss-120b`（30 RPM / 1000 次/天 / 200K/天），`llama-3.1-8b-instant`（30 RPM / 14400 次/天 / 500K/天） | 极速推理，适合批量轻任务 |
| ⏳ 待接入 | **NVIDIA NIM** | `https://integrate.api.nvidia.com/v1/chat/completions` | 一年期免费，支持 **193 款开源模型**（如 `z-ai/glm-5.1`、`minimaxai/minimax-m2.7`、Gemma 4） | 创建 Key 时建议将 Expiration 设为 **Never Expire** |
| ⏳ 待接入 | **智谱 Z.ai** | `https://open.bigmodel.cn/api/paas/v4/` | 新用户 2000 万 Token；`GLM-4-Flash` / `GLM-Z1-Flash` 永久免费（限 30 并发） | 国内稳定兜底首选 |
| ⏳ 待接入 | **硅基流动 SiliconFlow** | `https://api.siliconflow.cn/v1` | 新用户 2000 万 Token；9B 参数以下开源模型永久免费 | 国内稳定兜底首选 |
| ⏳ 待接入 | **SambaNova** | SambaNova API | `Llama-3.3-70B`、`DeepSeek V3.1`、`gpt-oss-120B` 等，每模型每天 20 次 / 200K tokens | — |
| ⏳ 待接入 | **Kimi (Moonshot)** | Moonshot API | 新用户 15 元代金券；3 RPM，Token 总量不限，256K 上下文 | 适合长文档处理 |
| ⏳ 待接入 | **DeepSeek 官方** | DeepSeek API | 新用户 100 万 Token（30 天有效） | — |
| ⏳ 待接入 | **ModelScope 魔搭** | ModelScope API | 每天 2000 次免费调用 | — |
| ⏳ 待接入 | **OpenCode Zen** | OpenCode 客户端内 | `GLM-5.3-Flash Free`、`DeepSeek V4.1 Flash Free`、`MiniMax M3.1 Flash Free`、`LongCat 2.5 Free` 每天 100 次 | **官方要求仅在 OpenCode 客户端内使用，请勿接入第三方反代** |

---

## 三、限时开放活动（窗口 / 名额有限）

| 状态 | 活动名称 | 额度与规则 | 截止 / 入口提示 |
| :--- | :--- | :--- | :--- |
| ⏳ 待领 | **微信 AI 小程序成长计划** | **10 亿 Token** | `2026-12-31` 截止；非 API Key 形态，需在小程序内领取 |
| ⏳ 待领 | **联通云 Coding Plan** | **0 元订阅**（Lite 1.8 万次/月、Pro 9 万次/月，1200 次/天），支持 GLM5 / Qwen3.5 / MiniMax | 限量 `12,000` 个免费名额，先到先得 |
| ⏳ 待领 | **AMD Token Lab** | **$10 API 额度**（`https://api.tokenlab.amd.com/v1`） | 通过 Member Perks → Cloud Credits → Token Lab 任务兑换 |

---

## 🗺️ Roadmap

- [x] 完成首批 6 家供应商、43 个免费模型的实测核对（2026-11-28）
- [ ] 补测并接入第二类 API Key 免费池（NVIDIA NIM / Groq / OpenRouter / 智谱 & 硅基流动）
- [ ] 上线 Magpie 多模型**分路由与自动故障转移（Failover）**配置模板（临期优先 → 免费主力 → 永久兜底）
- [ ] 定期更新各渠道存活状态与截止时间

---

## 🤝 社区共建（Issue / PR）

免费额度与限免活动变化极快，欢迎一起维护这份存活表：

- 发现某个渠道 **已过期 / 额度缩水 / 登录异常**：请提交 [渠道失效反馈](.github/ISSUE_TEMPLATE/report-expired.md)
- 发现新的 **公开免费模型 / 开发者活动**：请提交 [新渠道提报](.github/ISSUE_TEMPLATE/submit-provider.md) 或直接发起 Pull Request（请务必附上**实测日期**）

---

## ⚠️ Disclaimer（免责声明）

本仓库仅用于个人技术学习、API 协议研究与本地开发者工具整理。所有收录信息均来源于各平台公开说明及作者个人实测记录，政策与限免窗口随时可能变动。请严格遵守各服务商的用户协议与使用限制，切勿用于任何违规或商业滥用行为。
