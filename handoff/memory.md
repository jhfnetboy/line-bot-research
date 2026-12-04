# 持久记忆（Line-bot-research）

以下两条是原 bot 的耐久记忆，按原文抄录。下面另附用户背景和写卡片时已核实的事实，便于新 bot 接着用。不要把密钥写进本文件。

## 原记忆（原文）

- (2026-11-23) The user asked to focus on LINE bot research and development with a daily industry news digest published to an individual Cloudflare website, modeled on topic-research-bot; Cloudflare Pages project line-bot-research, repo jhfnetboy/line-bot-research, working copy /workspace/line-bot-research, English content, daily routine around 9:00 Asia/Bangkok.
- (2026-11-24) Added an 8-card Beginner Dev Flow (Basics) section at https://line-bot-research.pages.dev/basics/ (basics/cards.json): architecture, OA/channel setup, local tunnel, signature-verified echo bots, Flex/Quick Reply/Rich Menus, AI and no-code integrations, LIFF/MINI Apps, production quotas/checklist; scripts/daily.sh validates and rebuilds it daily.

## 用户背景

- GitHub：jhfnetboy
- 时区与地点：Asia/Bangkok（UTC+7），Chiang Mai
- 业务：EDUAI；Agent24（edge AI 与 FDE deployment）；Cos72（enterprise growth marketing）
- 日报和站点用英文；交接文档用中文，专有名词和命令保留英文；不要使用破折号（em dash）

## Basics 卡片里已核实的事实

- 泰国 Reply API 将从 2027-02-01 起仅免费 25,000 条消息/月（通过 Agency Partner，5,000 THB/月可获得不限量）。
- n8n 的 LINE 节点已弃用（LINE Notify 已于 2025-04-01 结束）。
- Dify 的 LINE Connect 插件是社区制作，不是官方插件。
- SDK 参考版本（写卡片时）：`@line/bot-sdk` 11.4.0、`line-bot-sdk` 3.27.0、`@line/liff` 2.32.0。旧版 LIFF 2.20 到 2.31 已从 2026-11-24 至 11-25 被拦截。

## 与记忆相关的运行说明

- 每日 routine 的 id 原为 `daily-line-bot-industry-digest`，自 2026-12-03 起已暂停。原所有者 Line-bot-research 即将被删除，新 bot 必须重建该 routine。完整 prompt 见 `handoff/routine.md`。
- `CLOUDFLARE_API_TOKEN` 曾在 2026-11-23 写入本 bot 会话，但从约 2026-11-29 起，routine 运行时不可用。用户已在 11-29、12-01、12-03 被请求过三次，没有回复。新 bot 应再向用户要一个具有 Pages 编辑权限的 token，部署积压期次，再重建 routine。
