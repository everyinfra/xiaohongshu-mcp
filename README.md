# Xiaohongshu MCP（小红书 MCP）

[English](#english) · [中文](#中文)

## English

A remote MCP server for Xiaohongshu (RedNote) data. Claude, Cursor, Codex and other MCP clients can search notes, read note text and comments, and look up creators. EveryInfra hosts the server, so there is nothing to install: no local browser, no Xiaohongshu account, no cookie.

The same server also covers other Chinese social media platforms: Douyin, Weibo, Bilibili, Kuaishou, Zhihu, WeChat Official Accounts and WeChat Channels. It works as a Chinese social media MCP with one URL and one API key.

- MCP URL: `https://api.everyinfra.com/mcp`
- Transport: Streamable HTTP, stateless
- Auth: `Authorization: Bearer <API key>`
- `initialize` and `tools/list` work without a key. Calling a tool needs one.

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

Custom connectors in Claude on the web and desktop, and ChatGPT, accept only a URL. Enter `https://api.everyinfra.com/mcp/all`, sign in to EveryInfra when asked, and allow access.

Full steps: <https://everyinfra.com/en/mcp-server/xiaohongshu?utm_source=github&utm_medium=example_repo&utm_campaign=xiaohongshu-mcp&utm_content=en_connect>

### What the agent can do on Xiaohongshu

The agent calls `everyinfra_list_capabilities` to read the list, then `everyinfra_call_api` with `platform: "xiaohongshu"` and one of these 17 actions:

| Action | What it returns |
|---|---|
| `search` | Notes for a keyword |
| `note`, `video` | One note's text, images or video, and counts |
| `comments`, `comments_batch`, `sub_comments` | Comments and replies under a note |
| `profile`, `user_posts`, `followers_list` | A creator's profile, notes and followers |
| `search_users` | Creators for a keyword |
| `hashtag`, `trending` | Notes under a topic, and trending searches |
| `product_search`, `product_detail`, `reviews` | Products and product reviews |
| `note_location`, `pgy_content_square` | Location notes and the creator marketplace content list |

Example prompt: "Search Xiaohongshu for 露营装备, open the top 5 notes, and summarize what people complain about in the comments."

### Other Chinese platforms on the same server

| Platform | `platform` | Actions |
|---|---|---|
| Douyin（抖音） | `douyin` | 61 |
| Weibo（微博） | `weibo` | 27 |
| Zhihu（知乎） | `zhihu` | 27 |
| Bilibili（B 站） | `bilibili` | 14 |
| WeChat Official Accounts（公众号） | `wechat_oa` | 13 |
| Kuaishou（快手） | `kuaishou` | 12 |
| WeChat Channels（视频号） | `wechat_channels` | 5 |

The full catalog (114 platforms, 816 actions) is public: <https://api.everyinfra.com/api/v1/social/catalog?compact=1>

### Price

Billing is per call. Xiaohongshu actions start at $5.56 per 1,000 calls. Failed calls and empty results are not charged. Prices for every action: <https://everyinfra.com/en/xiaohongshu-api?utm_source=github&utm_medium=example_repo&utm_campaign=xiaohongshu-mcp&utm_content=en_pricing>

### Related

- Python and curl examples for the same API: <https://github.com/everyinfra/xiaohongshu-api>
- Plugins for Claude Code, Codex and Cursor: <https://github.com/everyinfra/everyinfra-agent-plugins>

## 中文

小红书数据的远程 MCP 服务器。Claude、Cursor、Codex 等 MCP 客户端接上后，可以按关键词搜笔记、读笔记正文和评论、查博主主页。服务器由 EveryInfra 托管，本地不用装任何程序，不需要小红书账号和 Cookie，也不用开浏览器。

同一个服务器还能取抖音、微博、B 站、快手、知乎、公众号、视频号的数据，一个地址、一把 API Key，当作中文社媒 MCP 用。

- MCP 地址：`https://api.everyinfra.com/mcp`
- 传输：Streamable HTTP，无状态
- 鉴权：`Authorization: Bearer <API Key>`
- `initialize` 和 `tools/list` 不带 Key 也能调；调用工具需要 Key。

### 接入

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读取 `mcp.json` 的客户端见 [examples/mcp.json](examples/mcp.json)。

Claude 网页版和桌面版、ChatGPT 的自定义连接器只收一个地址：填 `https://api.everyinfra.com/mcp/all`，按提示登录 EveryInfra 并授权。

完整步骤：<https://everyinfra.com/mcp-server/xiaohongshu?utm_source=github&utm_medium=example_repo&utm_campaign=xiaohongshu-mcp&utm_content=zh_section>

### 小红书能取什么

智能体先调 `everyinfra_list_capabilities` 读目录，再用 `everyinfra_call_api` 传 `platform: "xiaohongshu"` 和下面 17 个 action 之一：

| action | 返回 |
|---|---|
| `search` | 关键词搜索到的笔记 |
| `note`、`video` | 单篇笔记的正文、图片或视频、互动数 |
| `comments`、`comments_batch`、`sub_comments` | 笔记下的评论和回复 |
| `profile`、`user_posts`、`followers_list` | 博主主页、笔记列表、粉丝列表 |
| `search_users` | 关键词搜索到的博主 |
| `hashtag`、`trending` | 话题下的笔记、热搜 |
| `product_search`、`product_detail`、`reviews` | 商品和商品评价 |
| `note_location`、`pgy_content_square` | 地点笔记、蒲公英内容广场 |

示例提问：「在小红书搜"露营装备"，打开前 5 篇笔记，总结评论区在抱怨什么。」

### 价格

按次计费，小红书的接口每 1,000 次 $5.56 起；失败和空结果不收费。每个接口的价格：<https://everyinfra.com/xiaohongshu-api?utm_source=github&utm_medium=example_repo&utm_campaign=xiaohongshu-mcp&utm_content=zh_pricing>

### 相关

- 同一套接口的 Python 和 curl 示例：<https://github.com/everyinfra/xiaohongshu-api>
- Claude Code、Codex、Cursor 插件：<https://github.com/everyinfra/everyinfra-agent-plugins>

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com)
<!-- /company-info -->
