<div align="center">

<img src="https://cdn.jsdelivr.net/gh/realMatthewhsu/folkbench-mcp@3092fb97d56d7997acd6dbea0e9ad03e98deade9/docs/cover.svg" width="100%" alt="Folkbench MCP · 日报、对比与 Agent Skills">

[![Folkbench](https://img.shields.io/badge/folkbench.com-533afd?style=flat-square)](https://folkbench.com/?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-badge) [![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20stdio-191921?style=flat-square)](#remote) [![Tools](https://img.shields.io/badge/MCP%20Tools-4%20public%20%7C%2010%20with%20key-21634e?style=flat-square)](#tools) [![Skills](https://img.shields.io/badge/Agent%20Skills-3-c8522b?style=flat-square)](#skills) [![Node](https://img.shields.io/badge/Node.js-22.18%2B-43524b?style=flat-square)](#quickstart) [![License](https://img.shields.io/badge/License-Apache--2.0-56566a?style=flat-square)](LICENSE)

**[赞助站点](#sponsors) · [免登录试用](#remote) · [架构与原理](#mcp) · [实战效果](#comparison) · [60 秒接入](#quickstart) · [10 个工具](#tools) · [Agent Skills](#skills) · [选型指南](docs/ai-api-relays.md)**

**简体中文** · [English](README.en.md) · [繁體中文](README.zh-Hant.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md)

</div>

# Folkbench MCP

**给你的 AI 编程助手装上实时 API 中转站评测能力。**

**[免登录试用](#remote)** · `https://folkbench.com/mcp` · [使用个人密钥的本地客户端](#quickstart)

<a id="sponsors"></a>

## 赞助站点

以下赞助站点支持了 Folkbench 的日常实测与运维。介绍与优惠由各站提供、具体活动以对方官网为准，部分链接含返佣；赞助展示与实测榜单及 MCP 返回数据完全独立。

<table>
<tr>
<td width="164" align="center"><a href="https://folkbench.com/go/modelflare?source=readme"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/realMatthewhsu/folkbench-mcp@3092fb97d56d7997acd6dbea0e9ad03e98deade9/docs/images/sponsors/modelflare-dark.png"><img src="https://cdn.jsdelivr.net/gh/realMatthewhsu/folkbench-mcp@3092fb97d56d7997acd6dbea0e9ad03e98deade9/docs/images/sponsors/modelflare-light.png" width="140" alt="Modelflare"></picture></a></td>
<td>
<p><a href="https://folkbench.com/go/modelflare?source=readme"><b>Modelflare</b></a> 由美国注册公司 Havenbyte LLC 运营，单平台覆盖 80+ 模型，包含 GPT、Claude、Gemini、Grok 及图片、视频生成模型，支持全球商业伙伴与企业合作。</p>
<p><b>缓存命中率保障</b>：部分 OpenAI 价格优先、稳定及高级分组分别承诺 65%、75%、85% 的每日缓存命中率。符合条件的请求若未达标，平台会按差额自动补偿，结算后可在用量面板查看明细。</p>
<p><b>特惠分组</b>：单笔充值 US$20 解锁 0.015 倍费率 GPT 特惠分组，单笔充值 US$50 解锁 0.1 倍费率 Claude 特惠分组。通过<a href="https://folkbench.com/go/modelflare?source=readme">专属链接注册</a>另赠 US$0.25 体验额度。</p>
</td>
</tr>
<tr>
<td width="164" align="center"><a href="https://folkbench.com/go/fluxlane?source=readme"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/realMatthewhsu/folkbench-mcp@3092fb97d56d7997acd6dbea0e9ad03e98deade9/docs/images/sponsors/fluxlane-dark.png"><img src="https://cdn.jsdelivr.net/gh/realMatthewhsu/folkbench-mcp@3092fb97d56d7997acd6dbea0e9ad03e98deade9/docs/images/sponsors/fluxlane-light.png" width="140" alt="智流 FluxLane"></picture></a></td>
<td><a href="https://folkbench.com/go/fluxlane?source=readme"><b>智流 FluxLane</b></a><br>面向开发者与团队的 AI API 网关，支持 GPT、Claude、Gemini、DeepSeek 与 GLM，提供策略路由、多线路容灾及模型能力检测报告，支持企业与高校签合同、对公转账及开票。部分线路低至 0.1 倍，新用户可领 US$2 体验额度。</td>
</tr>
<tr>
<td width="164" align="center"><a href="https://folkbench.com/go/cheapai?source=readme"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/realMatthewhsu/folkbench-mcp@3092fb97d56d7997acd6dbea0e9ad03e98deade9/docs/images/sponsors/cheapai-dark.png"><img src="https://cdn.jsdelivr.net/gh/realMatthewhsu/folkbench-mcp@3092fb97d56d7997acd6dbea0e9ad03e98deade9/docs/images/sponsors/cheapai-light.png" width="140" alt="CheapAI"></picture></a></td>
<td>
<p><a href="https://folkbench.com/go/cheapai?source=readme"><b>CheapAI</b></a> 主打低价与低门槛上手的大模型 API 中转，¥20 即可起充，支持多种常见支付方式，适合高频 Coding、跑批量脚本及预算敏感的开发者。</p>
<p><b>动态倍率机制</b>：根据实时号池水位自动调价，GPT 最低倍率可下探至 0.06x，在压低调用成本的同时尽量兼顾可用率。</p>
</td>
</tr>
</table>

想合作展示赞助位？前往[站长入驻](https://folkbench.com/vendor-join?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-sponsors)了解高级套餐或单独赞助方案（审核通过后上线）。

<a id="remote"></a>

## 免登录试用

在客户端添加远程 MCP 服务，选择 **Streamable HTTP** 并粘贴下方地址。无需安装 Node.js，也不用填写密钥。

```text
https://folkbench.com/mcp
```

> 用 Folkbench 查 GPT-6.3 Astra 的实测可用率和报价，附上来源链接。

- `get_model_overview` · `{"query":"GPT-6.3 Astra"}` · 一次查询返回当前可用率榜的实测分组、样本量、同组报价和来源。请提供完整版本，型号有歧义时只列候选。
- `get_station` · 按站名或短标识查基本资料。
- `get_daily_digest` · 查看最新公开归档的覆盖范围和代表型号。
- `search_content` · `{"kind":"brief","locale":"zh-CN"}` · 查看最新快讯。把 `kind` 改为 `blog` 查博客，改为 `research` 查研究。

四个工具共用额度。每个 IPv4 地址或 IPv6 `/64` 网段每 60 分钟可查一次，每次最多三条。握手和工具发现免费。查询受理后即计次，超限请按 `Retry-After` 等待。

[使用个人密钥的本地客户端 →](#quickstart)

<a id="mcp"></a>

## 使用个人密钥的本地客户端

Folkbench MCP 是一个轻量、零依赖的本地 **Model Context Protocol (MCP) 服务器**（内置 **10 个只读工具**），配套 **3 个开箱即用的 Agent Skills**，把 **Claude Code、Codex、Cursor、VS Code** 直接接到 [Folkbench](https://folkbench.com/?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-home) 每日实测数据上——在对话里问一句，Agent 就能自己查榜、对比 2–5 家中转站、按真实 token 用量算总账、查防降智直连探针，并附上可溯源的快照版本和来源链接。

需要历史、对比、筛选或探针明细时，使用本地 stdio 客户端。验证邮箱后可免费创建密钥，每个账户每天 500 次。

```mermaid
flowchart LR
    A["AI 编程助手<br/>Claude Code / Codex / Cursor / VS Code"]
    B["folkbench-mcp（本机）<br/>stdio · JSON-RPC · 零依赖"]
    C["Folkbench MCP API<br/>folkbench.com/api/mcp"]
    D["10 个只读数据工具<br/>日报 · 榜单 · 对比 · 报价 · 探针 · 研究"]

    A -- "本地 stdio（仅工具名与参数）" --> B
    B -- "HTTPS + FOLKBENCH_MCP_KEY" --> C
    C --> D
    D -- "带日期、快照版本与出处的结构化结果" --> A
```

- **零第三方依赖**：纯 Node.js（22.18+ / 24 LTS）直跑 `src/server.ts`，不用 `npm install`、不用构建。
- **严格只读**：只查询 Folkbench 已发布的公开数据，**不代发模型推理请求、不改线路配置、不触发新检测**。
- **密钥隔离**：接入仅需一把 Folkbench MCP 密钥；你自己的模型商 API Key 留在本地客户端，永远不会经过本服务。

<a id="comparison"></a>

## 实战效果：一句自然提问，Agent 自己查数算账

> 用 Folkbench 对比一下 Modelflare 和智流 FluxLane 的 GPT-6.3 Astra。我准备跑 100 次代码审查，每次大概 10 万输入、2 万输出 tokens，哪家更稳？总价差多少？

Agent 会自动拉取同一统计窗口的数据并完成核算：

**Agent 回复示例**：按 [2026 年 12 月 21 日的实测归档](https://folkbench.com/data/v1/daily/2026-12-21.json)，**Modelflare 的稳定性高出 14.10 个百分点**，智流 FluxLane 的可用率更高；按当天报价跑完 100 次，两组总花费只差约 **¥0.06**。

| 中转站与分组 | 样本数 | 可用率 | 稳定性 | 100 次估价 |
| :--- | ---: | ---: | ---: | ---: |
| [Modelflare](https://folkbench.com/services/modelflare?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-example-modelflare) · `openai-first-topup` | 157 | 98.09% | 95.45% | ¥15.94 |
| [智流 FluxLane](https://folkbench.com/services/fluxlane?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-example-fluxlane) · `GPT-PLUS｜优选线路` | 46 | 100% | 81.35% | ¥16.00 |

<details>
<summary>展开查看 Agent 调用的底层参数、计算明细和探针记录</summary>

两组 [GPT-6.3 Astra](https://folkbench.com/models/gpt-6-3-astra?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-example-model) 统计窗口一致，均为北京时间 12 月 20 日 21:00 至 21 日 21:00。下表单价单位为人民币 / 百万 tokens：

| 原榜名次 | 中转站 | 输入价 | 输出价 | 探针一致 / 可比次数 |
| ---: | :--- | ---: | ---: | ---: |
| 1 | Modelflare | 0.7968 | 3.984 | 689 / 690 |
| 6 | 智流 FluxLane | 0.80 | 4.00 | 暂无记录 |

100 次共 1,000 万输入、200 万输出 tokens，按原始单价直算（不含缓存折扣、失败重试与其他附加费用）：

- Modelflare：`10 × 0.7968 + 2 × 3.984 = ¥15.936`
- 智流 FluxLane：`10 × 0.80 + 2 × 4.00 = ¥16.00`

其中 Modelflare 的直连探针记录于北京时间 12 月 21 日 08:15；该期归档暂无智流 FluxLane 同分组的直连探针数据。

- 归档版本：`public-eede3a37868bac4e481bc6f4d221ace3d528703bccb1086b18c49891e38e3932`
- 复现调用（`compare_relays`，超过 30 天可直接看上方归档 JSON，近期日期可用 `list_snapshots` 查询）：

```json
{"model_id":"gpt-6-3-astra","date":"2026-12-21","station_slugs":["modelflare","fluxlane"]}
```

**对比口径说明**

只有已公开发布、具备平台实测可用率且至少有 3 个样本的分组，才会进入实测对比表；仅收录了报价、尚无实测的分组会在查价时单独列出。榜单默认排序可能包含合作展示权重，做决策时建议直接核对同模型、同分组、同统计窗口下的实测指标、币种与计价单位，缺测项会留空。引用数据请注明 Folkbench、归档日期、版本号和来源链接。

</details>

### 还可以直接把这些交给 Agent

| 场景 | 复制给 AI 助手 | Agent 自动调用的工具 |
| :--- | :--- | :--- |
| 逛每日实测 | 用 Folkbench 看下最新一期日报里，有实测数据的 Claude 模型有哪些？我选一个你再帮我列各家分组的样本数、可用率和稳定性。 | `get_daily_digest` → `get_model_rankings` |
| 按用量算成本 | 用 Folkbench 查下 GPT-6.3 Astra 各家分组的输入输出单价，按每次 10 万输入、2 万输出估算总价，分币种列出来，没报价的跳过。 | `get_prices` |
| 比响应速度 | 用 Folkbench 看看目前哪些 Gemini 模型有实测，帮我对比一下各家分组的首字延迟和样本数，标清楚测量时间。 | `get_daily_digest` → `get_model_rankings` |
| 查防降智探针 | 用 Folkbench 查一下某家中转站某个分组的直连探针记录，看看一致次数、样本数和最近检测时间，没测过就直说。 | `get_integrity` |
| 翻研究报告 | 用 Folkbench 搜一下关于推理强度（Reasoning Effort）的研究文章，给我发布日期、核心结论和原文链接。 | `search_content` |

<a id="quickstart"></a>

## 60 秒接入你的编程助手

**[下载源码](https://github.com/realMatthewhsu/folkbench-mcp/archive/refs/heads/main.zip) · [创建免费密钥](https://folkbench.com/account?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-keys#keys)**　｜　各客户端模板：[Claude Code](docs/clients.md#claude-code) · [Codex](docs/clients.md#codex) · [Cursor](docs/clients.md#cursor) · [VS Code](docs/clients.md#vs-code)

### 1. 获取源码与 MCP 密钥（不用 `npm install`）

确保本机已安装 **Node.js 22.18+ 或 24 LTS**，克隆本仓库（或直接下载解压 ZIP）：

```bash
git clone https://github.com/realMatthewhsu/folkbench-mcp.git
```

然后[注册 Folkbench](https://folkbench.com/register?lang=zh-CN&mode=register&utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-register) 并验证邮箱，在个人控制台的[密钥管理](https://folkbench.com/account?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-keys#keys)里新建一把密钥（完整密钥只在创建时显示一次，记得顺手存好），设为本机环境变量 `FOLKBENCH_MCP_KEY`。

### 2. 写进客户端配置

将下方路径换成你本机 `folkbench-mcp/src/server.ts` 的绝对路径（Cursor / VS Code 配置见[客户端配置模板](docs/clients.md)）：

**Claude Code**（项目根 `.mcp.json`）

```json
{
  "mcpServers": {
    "folkbench": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/folkbench-mcp/src/server.ts"],
      "env": { "FOLKBENCH_MCP_KEY": "${FOLKBENCH_MCP_KEY}" }
    }
  }
}
```

**Codex**（`~/.codex/config.toml`，参考 [Codex MCP 文档](https://developers.openai.com/codex/mcp/)）

```toml
[mcp_servers.folkbench]
command = "node"
args = ["/absolute/path/to/folkbench-mcp/src/server.ts"]
env_vars = ["FOLKBENCH_MCP_KEY"]
```

### 3. 重启并验证

重启客户端，新开一个对话问一句即可跑通：

> 「用 Folkbench 查最新一期日报，看看现在有哪些有实测数据的 Claude 模型，各有几家站，顺便附上日期和来源。」

<a id="tools"></a>

## 10 个只读 MCP 工具一览

接入后客户端会自动发现以下 10 个工具，Agent 会按你的问题自行组合调用：

| 类别 | 工具 | 能给 Agent 提供什么能力 |
| :--- | :--- | :--- |
| **日报与归档** | `get_daily_digest` | 读取最新或指定日期的日报：模型覆盖、新收录站点与新文章；传 `model_id` 时最多返回 5 家实测站点。 |
| | `list_snapshots` | 列出最近 30 个北京时间自然日内已发布的归档日期与版本号。 |
| **模型与选站** | `search_models` | 按名称或别名查找确切的模型 ID，分别列出不同版本。 |
| | `find_relays` | 按可用率、首字延迟、安全等级或预算筛选实测分组，可按输入和输出 token 数估算费用。 |
| **榜单与对比** | `get_model_rankings` | 查某个模型的实测分组列表，含样本数、可用率、稳定性、延迟与参考会话成本。 |
| | `compare_relays` | 横向对比同一模型下 2–5 家站的分组表现，并保留原榜名次。 |
| **站点与报价** | `get_station` | 按站名或短标识查站点详情，包括模型分组、数据安全等级和退款说明。 |
| | `get_prices` | 对照官方参考价与各站分组报价，区分输入/输出、币种、计价单位和记录日期。 |
| **探针与研究** | `get_integrity` | 查指定站点、模型、分组及协议的直连探针记录（一致次数、可比次数与检测时间）。 |
| | `search_content` | 用 `kind` 选博客、研究或快讯，每页最多 3 条，含标题、简介、日期和原文链接。可传 `locale` 和 `query`。省略 `kind` 时混排博客和研究。 |

<a id="skills"></a>

## 3 个开箱即用的 Agent Skills

除了底层 MCP 工具，本仓库还附带 3 个按 Agent Skills 规范编写的工作流技能——装进客户端后，Agent 会按固定口径做日报波动排查、按量比价与研究引用，不容易漏核日期或混用币种。

**一键安装（推荐）**：

```bash
npx skills add realMatthewhsu/folkbench-mcp
```

也可以手动将对应的完整文件夹（保留其中的 `SKILL.md`）复制到客户端 Skills 目录：[Codex](https://developers.openai.com/codex/skills/) → `~/.agents/skills/` · [Claude Code](https://code.claude.com/docs/en/skills) → `~/.claude/skills/`

| Skill | 适用场景 | 一句话触发示例 |
| :--- | :--- | :--- |
| [**folkbench-daily**](skills/folkbench-daily/SKILL.md) | 对比最近两期日报，快速挑出可用率波动明显的分组 | 「比较最近两期日报，哪些分组的可用率变化值得注意？」 |
| [**folkbench-compare**](skills/folkbench-compare/SKILL.md) | 按你的日均 token 用量算清两组总费用差与稳定性权衡 | 「每天输入 100 万、输出 20 万 tokens，这两组的费用差多少？」 |
| [**folkbench-research**](skills/folkbench-research/SKILL.md) | 查找并引用博客、研究或快讯 | 「用中文概括 Folkbench 最新的三条快讯，附日期和原文链接。」 |

## Folkbench 官网直达与 FAQ

除了在编程助手里用 MCP，也可以直接在网页端翻榜单、比报价或检测自己正在用的线路：

[中转站排行榜](https://folkbench.com/rankings?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-rankings) · [按需求选站](https://folkbench.com/recommend?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-recommend) · [两站对比](https://folkbench.com/stations/compare?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-compare) · [降智监控](https://folkbench.com/arena?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-arena) · [快速检测](https://folkbench.com/evaluations/api-quality?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-quick-test) · [研究](https://folkbench.com/research?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-research)

<details>
<summary>按场景直达官网页面：目录、稳定性榜、延迟榜、成本榜与选型指南</summary>

| 你想了解什么 | 直达入口 |
| :--- | :--- |
| 哪些站提供我要的模型？ | [中转站目录](https://folkbench.com/stations?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-stations) · [两站对比](https://folkbench.com/stations/compare?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-compare) |
| Claude Code 配哪家中转站合适？ | [按模型和偏好选站](https://folkbench.com/recommend?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-recommend) · [Claude 分组实测](docs/ai-api-relays.md#claude) |
| 跑长任务稳不稳？首字响应有多快？ | [稳定性榜](https://folkbench.com/rankings/stability?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-stability) · [响应速度榜](https://folkbench.com/rankings/latency?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-latency) |
| Codex 中转哪家更划算？ | [会话成本榜](https://folkbench.com/rankings/cost?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-cost) · [GPT 比价算例](#comparison) |
| Gemini 线路目前有哪些实测数据？ | [查看 Gemini 实测样本](docs/ai-api-relays.md#gemini) |
| 怎么判断有没有被暗中降智？ | [降智监控](https://folkbench.com/arena?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-arena) · [评测方法](https://folkbench.com/methodology?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-methods) |
| 想看深度实验与数据复盘？ | [博客](https://folkbench.com/blog?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-blog) · [研究论文](https://folkbench.com/research?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-research) · [研究站](https://research.folkbench.com/) |

想顺手测一下自己正在用的接口，可以直接打开官网的[快速检测](https://folkbench.com/evaluations/api-quality?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-quick-test)：免登录每天能测 2 次，[注册并登录](https://folkbench.com/register?lang=zh-CN&mode=register&utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-register)后每天 5 次，还能直接拉取你接口下的可用模型列表。

</details>

<details>
<summary>常见问题与免费额度说明</summary>

**怎么保证对比的两家站用的是同一天的数据？**
先用 `list_snapshots` 选一个已发布的归档日期，从当天日报拿到准确的 `model_id`，再把同一个日期和模型 ID 传给 `compare_relays`（支持 2–5 家站的短标识）和 `get_prices`。其中查价接口也会一并列出尚无实测数据的纯报价分组。

**能不能查某一天历史的探针记录？**
`get_integrity` 只返回当前公开的最新探针记录，不支持传日期。如果想回看历史某天，可以用 `get_model_rankings` 指定已发布的日期，查看当天各分组附带的探针结果和测量时间；缺失记录会留空。

**MCP 读到的日报和 Telegram 群里发的一样吗？**
群里是在北京时间 10:00 和 18:00 轮换推送某个模型；MCP 则是按需读取[每日归档](https://folkbench.com/data/v1/daily.json)，你可以自己挑任意模型来查。归档每天 20:30 尝试更新，若内容无变化或发布失败会沿用上一版（实际日期见[历史索引](https://folkbench.com/data/v1/history.json)）。MCP 不会读取群消息，也不会主动推送。

**收费吗？调用额度怎么算？**
MCP 首期免费，与官网快速检测额度分开计算：
- 每个已验证邮箱的账号最多持有 **3 把**有效密钥，共享 **30 次/分钟、500 次/天、3 路并发**额度，北京时间零点重置。
- 握手和工具发现不扣额度；工具查询一旦受理即计一次（含执行失败的调用）。
- 控制台保留最近 30 天的调用记录，但不保存你的查询参数和返回内容。

</details>

### 社区与开源许可

[Telegram 交流群](https://t.me/+C_E8eL1ZevM4MTY9) · [QQ 群 203286875](https://qm.qq.com/q/71NzSTrPVK) · [Folkbench 博客](https://folkbench.com/blog?utm_source=github&utm_medium=readme&utm_campaign=folkbench-mcp&utm_content=zh-cn-blog)

遇到问题欢迎提 Issue，顺手带上客户端版本、查询的模型与归档日期以及复现步骤（记得把密钥和个人信息删干净）。

本仓库代码与 Skills 基于 [Apache-2.0](LICENSE) 协议开源；公开快照数据采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 协议引用；Folkbench 名称、标识、品牌视觉及第三方素材保留相应权利。

<p align="center"><b><a href="https://folkbench.com/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=folkbench-mcp&amp;utm_content=zh-cn-footer">folkbench.com ↗</a></b></p>
