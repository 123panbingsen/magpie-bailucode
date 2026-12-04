# 交接 — magpie-bailucode（白鹿 Open Platform 的 magpie / OpenCode provider）

最后更新：2026-12-05 00:20（Asia/Shanghai）。这份文件写给下一个接手的人：**做什么、在哪、怎么验、现在卡在哪**。

## 1. 一句话

把白鹿（bailucode.com）的 Open Platform 接进 magpie / OpenCode：一把 API key（或贴 Cookie、或浏览器登录取 key）→ 模型按 key 实时拉；卡片显示通行证额度（积分 / Token / 定向额度）；接上门户的每日签到。

## 2. 代码在哪

| 东西 | 路径 / 地址 |
| --- | --- |
| 主仓库 | <https://github.com/123panbingsen/magpie-bailucode>（MIT，标签 `v0.6.5` 之前都在） |
| 社区包（已合并） | `magpie-community/plugins` → `packages/bailucode`，包名 `@magpie-community/opencode-bailucode-auth`，PR #1586 / #1600 / #1719 均 **MERGED**，主线版本 **0.6.3** |
| 本地工作副本 | `C:\Users\Administrator\magpie-plugins\magpie-bailucode` |
| 社区 fork 副本 | `C:\Users\Administrator\magpie-plugins\community`（分支 `bailucode-0.6.0`，比主线多 0.6.4 / 0.6.5，**尚未推上去，见 §7**） |
| 本机安装 | magpie 从 GitHub 装的那份：`~/.cache/magpie/bun/install-cache/@GH@…-b031bdc@@@1`（0.6.4 + 我手改的传输层，见 §6） |
| 诊断/探针脚本 | `C:\Users\Administrator\magpie-plugins\tools\`（`wallet-compare.mjs`、`chat-through-loader.mjs`、`plugin-direct.mjs` 等，都是只读探针，别提交进包） |
| 通行证会话 | `%LOCALAPPDATA%\magpie-bailucode\session.txt`（Cookie 整行；等同登录凭证，别外传） |

## 3. 网关事实（都是实测，不是猜的）

- 网关：`https://bailucode.com/openapi/v1`，一把 `Authorization: Bearer sk-…`
- 同一个 base 三种线协议：`POST /chat/completions`（OpenAI）、`POST /messages`（Anthropic）、`POST /responses`（OpenAI Responses），外加 `/embeddings`、`GET /models`
- **没有按 key 查额度的路由**（扫过 100+ 条路径，全是 404）；额度属于账号会话
- 额度在登录后的 `https://bailucode.com/auth/` 页面里，钱包整个塞在 `var S = {...}`
- 请求身份很关键：**伪装浏览器 UA 会被 Cloudflare 拦**（403 验证页）；诚实的客户端 UA（`magpie-bailucode/<version>`）才放行

## 4. 额度怎么算（0.6.6 起）

**用量的权威来源是 `POST /api/auth {"action":"check_session"}` 的 `user` 对象**，不是页面里那个 `var S`：页面的 `api.used` / `packs[].u` 会滞后（调了一百万 token 之后仍显示 0），而 `check_session` 是实时的。

| 卡片行 | 来自 `user.*` | 说明 |
| --- | --- | --- |
| 白鹿编码 | `credits_used` / `credits_quota` | 计划额度；编码 Credits 与 API 平台分开计 |
| 附加 Credits | `credits_addon_remaining` / `credits_addon_consumed` | aside 行 |
| API 平台 | `api_tokens_used` / `api_tokens_quota` | 实时，已用会真的涨 |
| 定向额度 | `api_directed_packs`（**字符串化的 JSON**） | 每项 `q/u` |

页面钱包（`var S`）只作兜底：`check_session` 拿不到时才用，并按 §4.1 的旧办法换算。

### 4.1 兜底：页面钱包的换算（0.6.3）

| 卡片行 | 来源 | 备注 |
| --- | --- | --- |
| 白鹿编码 | `code.planRemain` + `code.addonTokens / rate` | **rate 不是常数**：11-26 是 1,000 tokens/Credit，12-03 是 3,000。rate 从门户自己的签到文案读（`reward: 10,500,000` 配 `+3,500 Credits` → 3,000）；读不到就只显示计划额度 + 按 tokens 写附加，不瞎折算 |
| API 平台 | `api.usedEff / api.quotaEff` | 重置日取页面「用量重置」，按 Asia/Shanghai 算 |
| 定向额度 | `packs[]` | 如 `anthropic` 的 `q/u` |

会话来源（优先级）：账号 `metadata.session` → 插件选项 `{"session": …}` → `BAILUCODE_SESSION` → 显式 `{"sessionFile": …}`（0600/0700）。**默认路径不再自动读**（那正是两个账号互相串额度的原因）。

## 5. 登录与签到

登录三条路（Providers 页或 `magpie plugin login bailucode`）：

1. **API key**：只要 `sk-…`，不再多问地址
2. **粘贴通行证 Cookie**：key + Cookie，Cookie 存在该账号 metadata
3. **浏览器登录**：独立 Chrome profile（每次新建、用完删除）→ CDP 抓 cookie（含 httpOnly）→ `POST /api/api_keys {"action":"get_keys"}` 取回账号里的 key；只有**没有可用 key** 时才 `create_key`

签到（`auth.checkin`，`magpie accounts checkin` 或卡片入口）：

| 结果 | 含义 |
| --- | --- |
| `done` | 三项都领了，不发请求 |
| `claimed` | 至少领到一项，`credit` 汇总；被拒项写在同一条 message，**拒绝不会中断后续项** |
| `captcha` | 门户没接受（人机验证 / `Unsupported action`），提示去 `/auth/` 点一次 |
| `failed` | 请求本身坏了（5xx / 429 / 空 body / 抛错），下次再试 |

**验证码只能人过**：headless 调 `widget.solve()` → `Instrumentation blocked`；有头调 → `Invalid solution`（Cap 要真人行为信号）。插件不解验证码，也不复刻门户的 `X-Request-Signature`。

## 6. 今晚（12-04/05）修了什么，为什么

现象：卡片「暂时无法获取最新额度 · ECONNRESET」，20 个模型一个都调不通。

根因两层：

1. **代理在抖**（7890 一度整个断掉，后来代理挪到 **7899**）：网关的 Go 侧和插件都跟着 reset。
2. **我加的「一律直连」把它变成了必败**：直连一度好用，但今晚直连超时、只有 7899 能通。

现在（本地 0.6.4 + 手改，等价于待发的 0.6.5）：

- 插件自己的请求：`fetchEither` = 先 `node:https` 直连（IPv4），失败再走 `globalThis.fetch`（吃代理环境变量）
- `auth.loader` 把同一个 `fetch` 交给 SDK，所以**聊天也走这条路**（SSE 用 `ReadableStream`，返回真正的 `Response`）
- 请求头必须先 `plainHeaders()`：magpie 给的是 `Headers` 实例，`node:https` 收到后会**静默丢掉** → 就是那个 `401 Missing Authorization header`
- 额度读失败时保留上次成功的三行 + 「显示的是 HH:MM 之前那次成功的读数」，不再让卡片空掉
- 环境变量：用户级 `NO_PROXY` 里**不要**加 `bailucode.com`（加过一次，直连超时后反而全挂；已移除）。`autoglm.ai` 那几条是 AutoClaw 的，与白鹿无关

实测结果：

```
magpie provider test bailucode   →  ✓ chat  4563 ms · bailu-2.9-preview
日志                              →  BAILU: quota read — 3 window(s)
```

### 6.1 第二个修复（00:30 前后）：用量不在额度里

现象：卡片 `API 平台 0 / 375,500,000 · 已用 0%`，但我明明调用了上百万 token。

原因：我一直在读页面内嵌的 `var S`，它的 `api.used`、`packs[].u` 是**滞后的**（同一时刻 `check_session` 已经是 `api_tokens_used = 1,103,004`）。门户自己的「用量统计」页（`/dashboard/`，脚本 `js/usage.js` / `js/dashboard.js`）用的正是 `check_session` 里的 `credits_used` / `api_tokens_used`。

改法：`usage()` 先调 `portalSession()`（`check_session`）→ `sessionWindows(user)` 生成四行；失败才退回页面钱包。`api_directed_packs` 是字符串化 JSON，要 `JSON.parse`。

实测（00:38）：

```
白鹿编码        8,000 / 8,000 Credits      used 0%
附加 Credits    剩 18,500 Credits
API 平台        1,314,052 / 3.2 亿 Tokens  used 0.411%
Anthropic 定向  剩 2000 万 / 共 2000 万
```

## 7. 还没做完 / 下一步

1. **把 0.6.6 推上去**：本地已 commit（`fetchEither` + `plainHeaders` + `check_session` 用量），GitHub 今晚一直 `Connection was reset`（代理和直连都试过）。等网络好了：
   ```bash
   cd C:/Users/Administrator/magpie-plugins/magpie-bailucode
   git push origin main && git push -f origin v0.6.6
   ```
   然后把同样的改动同步到 `community/packages/bailucode`（`tools/sync-community-060.mjs` → 记得恢复英文 README 再跑 `patch-community-readme3.mjs`），`bun test` + `bun scripts/check.mjs` 过了再推 PR 分支。
2. **本机 magpie 里的副本是手改的**（`c8fb92e@@@1/index.mjs`，即 0.6.5 目录里放了 0.6.6 的 index）。推上去之后 `magpie plugin update` 会被覆盖成正式版 —— 那正好，只要 0.6.6 里带着这三处修复（传输 fallback、请求头、check_session 用量）。
3. 想真正自动签到：只能等白鹿放开，或官方给带签名的接口。别再试解 Cap。
4. 社区主线还是 **0.6.3**（PR #1719 已合并）；0.6.4/0.6.5 的传输层修复只在本机。要同步就按第 1 条走。

## 8. 怎么快速自检

```bash
# 1) 网关通不通（直连 vs 代理）
curl -s -m 8 --noproxy '*' -o /dev/null -w 'direct %{http_code}\n' https://bailucode.com/openapi/v1/models
curl -s -m 8 -x http://127.0.0.1:7899 -o /dev/null -w 'proxy %{http_code}\n' https://bailucode.com/openapi/v1/models

# 2) 插件能不能读到额度（代理环境故意设上，验证 fallback）
cd C:/Users/Administrator/magpie-plugins/tools
HTTPS_PROXY=http://127.0.0.1:7899 node plugin-direct.mjs

# 3) 聊天能不能通
HTTPS_PROXY=http://127.0.0.1:7899 node chat-through-loader.mjs

# 4) magpie 侧
magpie provider test bailucode
magpie accounts checkin | grep BAILU
```

测试：仓库里 `node --test test/plugin.test.mjs`（47 个，全部 mock fetch，不碰网络）；社区包里 `bun test`（同样 47 个，`HOME=$(mktemp -d)` 也过）。

## 9. 坑清单（别再踩）

- 伪装浏览器 UA → Cloudflare 403。插件永远用 `magpie-bailucode/<version>`。
- `node:https` 收 `Headers` 实例会静默丢头（→ 401）。必须 `plainHeaders()`。
- 直连和代理**都不可靠**，所以要两条路都试；别把 `bailucode.com` 塞进 `NO_PROXY`。
- `addonTokens` 是 tokens，显示是 credits，rate 会变；别写死 `/1000`。
- 两个账号共用一个全局会话文件会串额度；会话必须按账号存。
- 门户的签到 action 与 Cap purpose 可能临时 404/`Unsupported action`，那是厂商侧；插件只如实回报，别替它下结论。
