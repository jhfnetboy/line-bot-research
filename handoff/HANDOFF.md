# 交接文档：LINE Bot Research Daily

整理日期：2026-12-04（Asia/Bangkok，UTC+7）。原 bot 名称是 Line-bot-research，用户准备删除该 bot。本目录是完整交接材料，方便新的 Grok Bot 接手每日行业简报和站点维护。

GitHub 仓库 `jhfnetboy/line-bot-research`（公开，分支 `main`）是唯一可信来源。工作副本：`/workspace/line-bot-research`。

站点正文和日报用英文写。本交接文档用中文写，专有名词、路径和命令保留英文。全文不要使用破折号（em dash）。

## 目的

跟踪 LINE bot 研发与行业动态，每天写一期英文简报，发布到独立的 Cloudflare Pages 站点。覆盖范围见仓库里的 `preferences.md`：

- LINE Messaging API、LIFF、LINE MINI App、Official Account 的功能与变更
- LY Corporation 与 LINE Developers 新闻、SDK 发布、定价与政策
- 跑在 LINE 上的 AI 聊天机器人和 agent 工具（Dify、n8n、Botpress、LLM 集成）
- 泰国优先，其次是日本和台湾的产品和市场新闻

每条必须有原文链接和日期，不编造数据。安静的日子可以少写几条，甚至发一期说明当天没有重要新闻，但仍要发布并告诉用户。

## 线上地址与仓库

- 站点：https://line-bot-research.pages.dev/
- 入门卡片 Basics：https://line-bot-research.pages.dev/basics/
- 仓库：https://github.com/jhfnetboy/line-bot-research
- Cloudflare Pages 项目名：`line-bot-research`（配置在 `site/wrangler.toml`）
- 时区：Asia/Bangkok（UTC+7），计划每天早上更新

## 目录结构

- `sources.md` / `sources.json`：来源清单，由 `scripts/sources_data.py` 生成（只改那个 Python 文件，再运行 `python3 scripts/make_sources.py`）
- `preferences.md`：范围、文风、以及要跳过的内容
- `digests/YYYY-MM-DD.md`：当天日报全文
- `digests/YYYY-MM-DD.json`：站点构建用的结构化数据
- `basics/cards.json`：8 张 Beginner Dev Flow 卡片，渲染到 `/basics/` 和 `/basics/<slug>/`
- `weekly/`：预留周报 JSON，目前只有 `.gitkeep`，还没有周报
- `site/build.py`：读取 `digests/*.json` 和 `weekly/*.json`，写出静态页到 `site/dist/`（Python 3，无第三方依赖）
- `site/assets/`：从原文下载的卡片配图；JSON 里记录来源
- `site/wrangler.toml`：Pages 项目配置
- `scripts/fetch_feeds.py`：把最近 N 小时的候选条目收集到 `work/`（已在 `.gitignore`，不要提交）
- `scripts/make_sources.py [--check]`：重新生成 `sources.*`；`--check` 会再请求每个 URL 并记录 HTTP 状态
- `scripts/fetch_image.py DATE`：把 `image.source_url` 的 og:image 存到 `site/assets/`
- `scripts/scan_secrets.sh`：每次提交前扫描 token 或密钥模式
- `scripts/daily.sh [DATE]`：校验、构建、扫描、commit、push、部署
- `handoff/`：本交接目录（`HANDOFF.md`、`memory.md`、`routine.md`、`worklog.md`）
- `work/`：候选 TSV、`seen.json` 和临时生成脚本，不提交

## 每日流程

与 README 中的 Daily procedure 一致：

```bash
cd /workspace/line-bot-research
git pull -q
python3 scripts/fetch_feeds.py --hours 48     # Monday: --hours 72. Output: work/candidates-DATE.tsv
# Read each candidate's original page (LINE Developers notices have full text at https://developers.line.biz/en/news/2026/).
# Google News links are redirects: search for the original article and cite that URL and its published date.
# Write digests/DATE.md and digests/DATE.json (English, no em dashes, every item with url + date).
bash scripts/daily.sh DATE                    # validates, builds, scans, commits, pushes, deploys
curl -s https://line-bot-research.pages.dev/days/DATE/ | grep -c '<article'   # confirm live
```

补充约定：

- 默认先读最近几期 `digests/`，避免重复报道。周一回看窗口用 `--hours 72`。
- 漏发日后，下一期必须在 `coverage` 里写清覆盖窗口，并把漏掉的重要条目补进当期。
- `daily.sh` 会拒绝含破折号的日报和 `basics/cards.json`。
- 繁重工作可以交给后台 worker，但发布后必须在用户的 Grok Bot 对话里发一条短消息：直播链接和三条头条；若部署失败，就在同一条消息里说明失败原因。
- 仓库是公开的，永远不要把凭证写入文件。`.gitignore` 已排除 `.env` 和 `work/`。`daily.sh` 在每次 commit 前运行 `scan_secrets.sh`。

JSON 字段格式见 README 的 JSON format 一节。

## 定时任务（routine）

完整定义、时间表和须原样保存的 prompt 见 [routine.md](routine.md)。

- 原 id：`daily-line-bot-industry-digest`
- 原所有者：Line-bot-research。该 bot 即将被删除，旧 routine 不会可靠地转到新 bot 名下。新 bot 必须重新创建一条同等的 routine。
- 时间：`CRON_TZ=Asia/Bangkok 0 9 * * *`（每天包括周末），可前后浮动约 15 分钟
- 送达：用户与 bot 的 Grok Bot 对话
- 状态：自 2026-12-03 起已暂停

新 bot 重建时：把 `routine.md` 里的 prompt 原样粘贴进去，时间与送达对象保持不变。不要在重建之前假设每日任务仍会自动跑。

## 当前状态与阻塞项

以下状态在 2026-12-04 09:58（Asia/Bangkok）核对过。当时环境里没有 `CLOUDFLARE_API_TOKEN`。

- 仓库 `main` 在交接前提交为 `48a3445`（`digest: 2026-12-03`），工作区干净。
- 首页 https://line-bot-research.pages.dev/ 为 HTTP 200。
- Basics https://line-bot-research.pages.dev/basics/ 为 HTTP 200。
- 已上线的日报页（200）：2026-11-23、11-24、11-25、11-28、11-29、11-30。
- 没有单独的 11-26、11-27 期（用量用尽导致漏发，已由 11-28 期覆盖）。这两天的 `/days/` 页面为 404，这是预期情况。
- 待部署（仓库已有并已 push，线上仍为 404）：2026-12-01、2026-12-02、2026-12-03。
- 2026-12-04 尚未写日报（routine 已暂停），`/days/2026-12-04/` 为 404。

阻塞：`CLOUDFLARE_API_TOKEN` 曾在 2026-11-23 写入本 bot 的会话，但从约 2026-11-29 起，routine 运行时拿不到该 token。用户已在 11-29、12-01、12-03 被请求过三次，没有回复。本交接执行时环境里也没有该 token，因此本次只提交文档，没有部署。

新 bot 应向用户要一个具有 Cloudflare Pages 编辑权限的 API token（尽量用 secret 请求卡片，不要把 token 写进聊天或仓库）。拿到后先部署积压期次，再重建 routine，并确认 routine 环境也能读到该 token，不要只把它留在一次交互会话里。

详细发布记录见 [worklog.md](worklog.md)。持久记忆见 [memory.md](memory.md)。

## 如何部署

部署需要环境变量 `CLOUDFLARE_API_TOKEN`（Cloudflare Pages 编辑权限）；可选 `CLOUDFLARE_ACCOUNT_ID`。令牌可用后，用最新已有日报的日期跑一次即可，因为 `site/build.py` 会构建全部 `digests/`：

```bash
cd /workspace/line-bot-research
git pull -q
export CLOUDFLARE_API_TOKEN='(do not write the token into a file)'
# optional: export CLOUDFLARE_ACCOUNT_ID=...
bash scripts/daily.sh 2026-12-03
# 若 12-03 之后又有新日报，改用那个最新日期。
# 若日报早已提交且工作区干净，脚本会提示 Nothing new to commit，然后仍然部署。
```

也可以只构建并部署、不再走 commit：

```bash
cd /workspace/line-bot-research
python3 site/build.py
cd site
export WRANGLER_CACHE_DIR="${WRANGLER_CACHE_DIR:-/tmp/wrangler-cache}"
wrangler pages deploy dist --project-name line-bot-research --branch main --commit-dirty=true
# 若没有全局 wrangler：npx --yes wrangler pages deploy dist --project-name line-bot-research --branch main --commit-dirty=true
```

本地预览：`python3 site/build.py && python3 -m http.server 8765 --directory site/dist`

`daily.sh` 若缺少 token，会先完成 commit 和 push，再以退出码 2 跳过部署。wrangler 若报缓存权限错误，设置 `WRANGLER_CACHE_DIR=/tmp/wrangler-cache`（`daily.sh` 已内置该默认值）。

部署后逐一确认：

```bash
for d in 2026-12-01 2026-12-02 2026-12-03; do
  curl -sS -o /dev/null -w "$d %{http_code}\n" "https://line-bot-research.pages.dev/days/$d/"
done
```

## Basics 卡片

8 张入门开发流程卡片，数据在 `basics/cards.json`，线上入口 https://line-bot-research.pages.dev/basics/，首页有一条 starter banner。`verified` 字段目前是 2026-11-24。

1. [How a LINE Bot Works](https://line-bot-research.pages.dev/basics/how-a-line-bot-works/)（`how-a-line-bot-works`）
2. [Account, Official Account & Messaging API Setup](https://line-bot-research.pages.dev/basics/account-and-channel-setup/)（`account-and-channel-setup`）
3. [Local Dev Environment & HTTPS Webhook Tunnel](https://line-bot-research.pages.dev/basics/local-dev-and-webhook-tunnel/)（`local-dev-and-webhook-tunnel`）
4. [Signature Verification & Your First Echo Bot](https://line-bot-research.pages.dev/basics/signature-and-echo-bot/)（`signature-and-echo-bot`）
5. [Interactive UI: Quick Replies, Flex Messages & Rich Menus](https://line-bot-research.pages.dev/basics/quick-replies-flex-rich-menus/)（`quick-replies-flex-rich-menus`）
6. [Connecting an AI / LLM (or No-Code Builders)](https://line-bot-research.pages.dev/basics/connect-ai-or-no-code/)（`connect-ai-or-no-code`）
7. [Beyond Chat: LIFF & LINE MINI Apps](https://line-bot-research.pages.dev/basics/liff-and-line-mini-apps/)（`liff-and-line-mini-apps`）
8. [Deploying, Quotas & Production Checklist](https://line-bot-research.pages.dev/basics/deploy-quotas-production/)（`deploy-quotas-production`）

编辑方法：

1. 只改 `basics/cards.json`（`slug` 必须唯一；文件中的顺序就是步骤顺序）。
2. 只引用你打开过的官方文档、LINE for Business 页面或官方 SDK 仓库。每个链接应返回 200，并更新 `verified`。
3. 代码示例发布前要测试（机器人代码需用带签名的测试 webhook）。不要用破折号。
4. 运行 `python3 site/build.py`，本地预览后再 commit 并部署，或等下一次 `daily.sh` 一起发布。

快速检查链接：

```bash
python3 -c "import json;[print(l['url']) for c in json.load(open('basics/cards.json'))['cards'] for l in c['links']]" | sort -u | xargs -n1 curl -s -o /dev/null -L -w '%{http_code} %{url_effective}\n'
```

写卡片时在 `/workspace/lbr-research` 里测过 Node.js 和 Python 的 echo bot 片段（`@line/bot-sdk` 11.4.0、`@line/liff` 2.32.0）。那份草稿不在本仓库，不要提交。凭证只能来自环境变量。`/workspace/lbr-shots` 是当时的页面截图，也不要提交。

卡片里已核实、对泰国和开发者仍重要的事实：

- 泰国 Reply API 将从 2027-02-01 起仅免费 25,000 条/月；通过 Agency Partner 可按 5,000 THB/月获得不限量。
- n8n 内置 LINE 节点已弃用（LINE Notify 已于 2025-04-01 关闭）；Card 06 说明改用 Webhook 和 HTTP Request 节点。
- Dify 的 LINE Connect 插件是社区维护，不是官方插件。
- SDK 参考版本（写卡片时）：`@line/bot-sdk` 11.4.0、`line-bot-sdk` 3.27.0、`@line/liff` 2.32.0。旧版 LIFF 2.20 到 2.31 已从 2026-11-24 至 11-25 被拦截。

## 来源与已知问题

约 40 个来源，清单在 `sources.md` / `sources.json`，定义在 `scripts/sources_data.py`。优先级：P0 每天必读，P1 每天看、相关再收录，P2 每周扫或需要时再看。

主要类别：LINE Developers 新闻（英/日）、LY Tech Blog 与 newsroom、LINE Thailand Newsroom、LINE for Business 泰国新闻、各语言 line-bot-sdk 与 line-bot-mcp-server 的 GitHub Releases、`@line/liff` 的 npm、Dify / n8n / Botpress、Zenn 与 Qiita、以及泰国、日本、台湾的 Google News。

已知问题：

- LINE Developers 的 RSS 和 LY Corporation newsroom 的 RSS 会对脚本返回 403，所以 `fetch_feeds.py` 改为抓取 HTML 新闻列表。
- LINE Thailand Newsroom 和 LY Corp newsroom 的列表 URL 本身没有日期。`fetch_feeds.py` 只列出尚未见过的链接（状态在 `work/seen.json`）；必须打开原文才能拿到日期。
- 本机访问 Reddit RSS 会返回 429，所以来源清单里没有 Reddit。
- Google News 查询很吵（很多文章只是把 LINE OA 当作联系渠道）。只把它们当线索。Google News 的链接是跳转，要找到原文 URL 和原文发布日期再引用。新闻检索还经常翻出旧稿，务必核对日期，窗口之外的旧闻除非标明是背景，否则不要收入。
- Google News 和 GitHub 有时会对脚本返回 429。`fetch_feeds.py`（提交 `31fa178`）会退避并重试最多 3 次。

官方 Messaging API 参考里的 API Playground 已于 2026-11-30 下线，调试改用 curl 和文档中的示例。

## 已完成工作时间线

- 2026-11-23：按 topic-research-bot / Agent Research Bot 的模式建站。创建 GitHub 仓库 `jhfnetboy/line-bot-research` 和 Cloudflare Pages 项目 `line-bot-research`。写入来源、脚本、站点主题和第一期日报（20 条，覆盖 11-16 至 11-23），并成功部署。同日为 Google News / GitHub 的 429 增加了重试。建立每天约 09:00（Asia/Bangkok）的 routine，含周末。
- 2026-11-24：发布第二期（6 条）并部署。按用户要求新增 8 张 Beginner Dev Flow 卡片，入口 `/basics/`，首页加了 starter banner，提交 `dfe73d1`。
- 2026-11-25：发布第三期（5 条）并部署。头条是旧版 LIFF SDK 被拦截，与 Card 07 已引用的 `@line/liff` 2.32.0 一致。
- 2026-11-26 与 2026-11-27：没有出刊。原因是账户 Grok Bot 用量用尽，routine 没有跑起来。
- 2026-11-28：发布覆盖 11-25 至 11-28 的补刊（14 条）并部署。
- 2026-11-29：7 条日报已写入仓库并 push，但 routine 里没有 `CLOUDFLARE_API_TOKEN`，当天部署失败。后来随后续成功部署上线（现为 200）。
- 2026-11-30：5 条日报发布并部署成功；11-29 的页面也一并活了。
- 2026-12-01、12-02、12-03：三期都已写入仓库并 push（分别为 10、10、5 条），但 routine 里仍然没有 token，线上这三天的页面仍为 404。2026-12-03 起暂停每日 routine，等待用户提供 token。
- 2026-12-04：用户要求把全部工作记录、记忆和流程提交进仓库，并写交接文档，以便其他 bot 接手后删除本 bot。本日没有新的行业日报。

## 接下来要做的事

1. 向用户要具有 Pages 编辑权限的 `CLOUDFLARE_API_TOKEN`（以及可选的 `CLOUDFLARE_ACCOUNT_ID`）。
2. 部署积压的 2026-12-01、12-02、12-03，并确认这三个 `/days/DATE/` 页面返回 200。
3. 补写并发布 2026-12-04 的日报。`coverage` 应覆盖暂停期间尚未报道的时段（至少从 12-03 上午到 12-04）。
4. 由新 bot 按 [routine.md](routine.md) 重建每日 routine，并确认 routine 运行时也能用到 token。
5. 可选：`basics/cards.json` 的 `verified` 仍是 2026-11-24，可复检链接和 SDK 版本后再更新该日期。
6. 不要擅自开始写周报。`weekly/` 目前是空的，用户没有要求每周自动出刊。

## 新 bot 第一小时清单

1. 阅读本文件，以及 [memory.md](memory.md)、[routine.md](routine.md)、[worklog.md](worklog.md)、`README.md`、`preferences.md`。
2. `cd /workspace/line-bot-research && git pull -q`，确认自己在最新的 `main` 上。
3. 向用户要 `CLOUDFLARE_API_TOKEN`（Cloudflare Pages 编辑权限）。不要把 token 写入仓库或聊天记录。
4. 令牌可用后运行 `bash scripts/daily.sh 2026-12-03`（若当时已有更新的已提交日报，改用最新日期），再 curl 确认 12-01、12-02、12-03 为 200。
5. 按每日流程补写今天的日报并发布，然后把直播链接和三条头条发给用户。
6. 用与 `routine.md` 相同的时间表和 prompt 重建每日 routine，并确认它在 routine 环境里能读到 token。
7. 若部署再次失败，在用户对话里说明失败原因，不要静默跳过。
