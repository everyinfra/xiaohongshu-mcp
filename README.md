# 小红书 MCP（Xiaohongshu MCP）

<p align="center">
  <img src="assets/d1_xiaohongshu_mcp_readme_demo.gif" alt="真实线上调用录屏：POST api.everyinfra.com/api/v1/social (xiaohongshu/search, 9.74s, billing.charged_usd=0.005556)" width="100%">
  <br><sub>真实网关录屏 · <code>POST https://api.everyinfra.com/api/v1/social</code> (<code>xiaohongshu/search</code> · <code>HTTP 200</code> · <code>9.74s</code> · <code>billing.charged_usd: 0.005556</code> · <code>req_c0ecf3f8e63f4075</code> · gif sha16 <code>3d5c3c4d0269138d</code>)</sub>
</p>

[中文](#中文) · [English](#english)

## 中文

> **⚡ 30 秒接入小红书远程 MCP（23 项同步接口 · 每千次 `$5.56` 起 · 零月费 · 同步调用失败不收费 · 绝不转卖查询）**
> [**⚡ 免注册 `$10` 秒拿 Key →**](https://everyinfra.com/prepaid?ref=d1-gh-xhsmcp-b1) · [**📕 小红书 MCP 专页 →**](https://everyinfra.com/mcp-server/xiaohongshu?ref=d1-gh-xhsmcp-b1) · [**💰 小红书透明报价 →**](https://everyinfra.com/xiaohongshu-api/pricing?ref=d1-gh-xhsmcp-b1) · [**🛠️ `461`/`xsec_token` 急救脚本 →**](examples/01_xiaohongshu_461_xsec_token_fix.py)

小红书数据的远程 MCP 服务器。Claude、Cursor、Codex 等 MCP 客户端接上后，可以按关键词搜笔记、读笔记正文和评论、查博主主页。服务器由 EveryInfra 托管，本地不用装任何程序，不需要小红书账号和 Cookie，也不用开浏览器。

同一个服务器还能取抖音、微博、B 站、快手、知乎、公众号、视频号的数据，一个地址、一把 API Key，当作中文社媒 MCP 用。

- MCP 地址：`https://api.everyinfra.com/mcp`（中国大陆直连：`https://api-cn.everyinfra.com/mcp`）
- 传输：Streamable HTTP，无状态；暴露固定 `10` 个元工具（`9/10` 标注 `readOnlyHint: true`，`10/10` 标注 `destructiveHint: false`，仅 `everyinfra_create_ticket` 用于提交工单）
- 鉴权：`Authorization: Bearer <API Key>`；`initialize` 与 `tools/list` 不带 Key 即可核验
- 预算硬护栏：`max_cost_usd` 单次限价（超限执行前返回 `HTTP 422 max_cost_exceeded`，`$0.00`）、`spend_limit_usd` 单 Key 硬顶（`POST /api/v1/customer-keys`，触顶返回 `HTTP 403`）与 24 小时 `Idempotency-Key` 去重（换参返回 `HTTP 409 idempotency_conflict`）

### 接入

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读取 `mcp.json` 的客户端见 [examples/mcp.json](examples/mcp.json)。

完整步骤：<https://everyinfra.com/mcp-server/xiaohongshu?ref=d1-gh-xhsmcp-b1>
- **免 Key 实时查价 & 零装包 CLI**：`curl -s "https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu"` ｜ `npx -y @everyinfra/cli`
- **遇到小红书 `461` / `xsec_token` 失效？** 直接跑零依赖急救脚本：[`examples/01_xiaohongshu_461_xsec_token_fix.py`](examples/01_xiaohongshu_461_xsec_token_fix.py) / [`examples/01_xiaohongshu_461_xsec_token_fix.mjs`](examples/01_xiaohongshu_461_xsec_token_fix.mjs)（`--dry-run` 离线可验）


### 小红书能取什么

智能体先调 `everyinfra_list_capabilities` 读目录，再用 `everyinfra_call_api` 传 `platform: "xiaohongshu"` 和下面 23 个同步 action（含 `comments_batch` / `pgy_content_square` / `transcript`）之一：

| action | 返回 |
|---|---|
| `search` | 关键词搜索到的笔记 |
| `note`、`video` | 单篇笔记的正文、图片或视频、互动数 |
| `comments`、`comments_batch`、`sub_comments` | 笔记下的评论和回复 |
| `profile`、`user_posts`、`followers_list`、`following_list` | 博主主页、笔记列表、粉丝列表、关注列表 |
| `search_users` | 关键词搜索到的博主 |
| `hashtag`、`hashtag_detail`、`trending`、`search_suggest` | 话题下的笔记、话题详情、热搜、搜索联想词 |
| `product_search`、`product_detail`、`reviews` | 商品和商品评价 |
| `note_location`、`feed_categories`、`pgy_content_square` | 笔记发布地点、首页频道、蒲公英内容广场 |

示例提问：「在小红书搜"露营装备"，打开前 5 篇笔记，总结评论区在抱怨什么。」

### 价格

按次计费，小红书的接口每 1,000 次 $5.56 起，按调用次数美元计费，支持单 Key 消费上限与速率限制。每个接口的价格：<https://everyinfra.com/xiaohongshu-api?utm_source=github&utm_medium=example_repo&utm_campaign=xiaohongshu-mcp&utm_content=zh_pricing>

### 相关

- 同一套接口的 Python 和 curl 示例：<https://github.com/everyinfra/xiaohongshu-api>
- Claude Code、Codex、Cursor 插件：<https://github.com/everyinfra/everyinfra-agent-plugins>

## English

> **⚡ Connect Remote MCP in 30 Seconds (23 Sync Xiaohongshu APIs + 184 Platforms / 1,914 APIs + 17 AI Search Tools · Failed synchronous calls are not charged)**  
> [🔑 Get API Key (Console)](https://everyinfra.com/prepaid?ref=d1-gh-xhsmcp-b1) · [⚡ Instant Prepaid Key ($10+)](https://everyinfra.com/en/prepaid?ref=d1-gh-xhsmcp-b1) · [🤖 MCP Server Setup](https://everyinfra.com/en/mcp-server/xiaohongshu?ref=d1-gh-xhsmcp-b1) · [💲 Pricing (USD)](https://everyinfra.com/en/xiaohongshu-api/pricing?ref=d1-gh-xhsmcp-b1)

A remote MCP server for Xiaohongshu (RedNote) data. Claude, Cursor, Codex and other MCP clients can search notes, read note text and comments, and look up creators. EveryInfra hosts the server, so there is nothing to install: no local browser, no Xiaohongshu account, no cookie.

The same server also covers other Chinese social media platforms: Douyin, Weibo, Bilibili, Kuaishou, Zhihu, WeChat Official Accounts and WeChat Channels. It works as a Chinese social media MCP with one URL and one API key.

- MCP URL: `https://api.everyinfra.com/mcp` (China mainland direct: `https://api-cn.everyinfra.com/mcp`)
- Transport: Streamable HTTP, stateless; exposes `10` fixed meta-tools (`9/10` annotated `readOnlyHint: true`, `10/10` annotated `destructiveHint: false`)
- Auth: `Authorization: Bearer <API key>`; `initialize` and `tools/list` work without a key for live read-only inspection
- Budget guardrails: `max_cost_usd` per request (`HTTP 422 max_cost_exceeded`, `$0.00`), per-key `spend_limit_usd` via `POST /api/v1/customer-keys` (`HTTP 403` at cap), and 24-hour `Idempotency-Key` deduplication (`HTTP 409 idempotency_conflict`)

### Connect

Claude Code:

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API key>"
```

Cursor and other clients that read `mcp.json` ([examples/mcp.json](examples/mcp.json)):

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": { "Authorization": "Bearer <API key>" }
    }
  }
}
```

Full steps: <https://everyinfra.com/en/mcp-server/xiaohongshu?ref=d1-gh-xhsmcp-b1>

### What the agent can do on Xiaohongshu

The agent calls `everyinfra_list_capabilities` to read the list, then `everyinfra_call_api` with `platform: "xiaohongshu"` and one of these 23 sync actions (including `comments_batch`, `pgy_content_square`, and `transcript`):

| Action | What it returns |
|---|---|
| `search` | Notes for a keyword |
| `note`, `video` | One note's text, images or video, and counts |
| `comments`, `comments_batch`, `sub_comments` | Comments and replies under a note |
| `profile`, `user_posts`, `followers_list`, `following_list` | A creator's profile, notes, followers and following |
| `search_users` | Creators for a keyword |
| `hashtag`, `hashtag_detail`, `trending`, `search_suggest` | Notes under a topic, topic details, trending searches and search suggestions |
| `product_search`, `product_detail`, `reviews` | Products and product reviews |
| `note_location`, `feed_categories`, `pgy_content_square` | A note's posting location, home feed categories and the creator marketplace content list |

Example prompt: "Search Xiaohongshu for 露营装备, open the top 5 notes, and summarize what people complain about in the comments."

### Other Chinese platforms on the same server

| Platform | `platform` | Actions |
|---|---|---|
| Douyin（抖音） | `douyin` | 61 |
| Weibo（微博） | `weibo` | 29 |
| Zhihu（知乎） | `zhihu` | 28 |
| Bilibili（B 站） | `bilibili` | 21 |
| WeChat Official Accounts（公众号） | `wechat_oa` | 13 |
| Kuaishou（快手） | `kuaishou` | 12 |
| WeChat Channels（视频号） | `wechat_channels` | 5 |

The full catalog (184 platforms, 1,914 capabilities) is public: <https://api.everyinfra.com/api/v1/social/catalog?compact=1>

### Price

Billing is per call. Xiaohongshu actions start at $5.56 per 1,000 calls. Set per-key USD spend caps and RPM limits in the console. Prices for every action: <https://everyinfra.com/en/xiaohongshu-api?utm_source=github&utm_medium=example_repo&utm_campaign=xiaohongshu-mcp&utm_content=en_pricing>

### Related

- **Xiaohongshu 21-API Production Cookbook** (`comments_batch`, Pugongying `pgy_content_square`, 8 deep guides & video walkthrough): <https://github.com/everyinfra/xiaohongshu-api/blob/main/COOKBOOK.md>
- Python and curl examples for the same API: <https://github.com/everyinfra/xiaohongshu-api>
- Official n8n Node (`n8n-nodes-everyinfra@0.2.12`), LangChain (`langchain-everyinfra`), LlamaIndex (`llama-index-tools-everyinfra`) & CrewAI (`crewai-everyinfra`) integrations
- Plugins for Claude Code, Codex and Cursor: <https://github.com/everyinfra/everyinfra-agent-plugins>
- Xiaohongshu API Docs & Live Pricing: <https://everyinfra.com/en/xiaohongshu-api?ref=d1-xhs-sec-0102>

<!-- ecosystem-shelf -->
## Official EveryInfra Ecosystem (184 Platforms · 1,914 Capabilities (Data APIs 164/1,842 + SEO / GEO 20/72) + 17 AI Search)

- **Cloud CLI** (no local Chrome/cookies): [`everyinfra/everyinfra-cli`](https://github.com/everyinfra/everyinfra-cli) (`npx @everyinfra/cli` · `uvx --from everyinfra-cli everyinfra`)
- **Dify Marketplace Official Plugin**: [EveryInfra on Dify Marketplace](https://marketplace.dify.ai/plugins/everyinfra/everyinfra)
- **n8n Verified Community Node**: [`n8n-nodes-everyinfra@0.2.12`](https://github.com/everyinfra/n8n-nodes-everyinfra)
- **Official Chrome Extension**: [EveryInfra on Chrome Web Store](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk)
- **MCP Server & SDKs** (Node · Python · Go · Ruby · LangChain · CrewAI · LlamaIndex · Haystack · PydanticAI · OpenAI Agents · Vercel AI): [`everyinfra/everyinfra-agent-plugins`](https://github.com/everyinfra/everyinfra-agent-plugins)
- **Full API Docs & Console**: [everyinfra.com/en/docs](https://everyinfra.com/en/mcp-server/xiaohongshu?ref=d1-gh-xhsmcp-b1)
<!-- /ecosystem-shelf -->

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com/en/xiaohongshu-api](https://everyinfra.com/en/xiaohongshu-api/pricing?ref=d1-gh-xhsmcp-b1)
<!-- /company-info -->
