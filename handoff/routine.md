# 每日 routine 定义

原 id：`daily-line-bot-industry-digest`
原所有者：Line-bot-research（即将被删除，新 bot 必须重新创建这条 routine）
状态：自 2026-12-03 起已暂停
时区与时间：`CRON_TZ=Asia/Bangkok 0 9 * * *`（每天包括周末）
浮动：前后约 15 分钟
送达：用户与 bot 的 Grok Bot 对话

重建时请把下面的 Saved prompt 原样粘贴，不要改写范围、发布步骤或给用户的回访要求。

## Saved prompt（原文）

```
Write today's LINE bot research and development digest and publish it to the Cloudflare Pages site line-bot-research (repo jhfnetboy/line-bot-research, working copy /workspace/line-bot-research; follow its README for the daily procedure). Cover the last 24 to 48 hours: LINE Messaging API, LIFF, LINE MINI App and Official Account changes, LY Corporation and LINE Developers news, line-bot-sdk releases, LINE pricing and policy, AI chatbots and agent tooling on LINE (Dify, n8n, Botpress, LLM integrations), notable LINE bot products, and LINE market news in Thailand, Japan and Taiwan. Read the original sources, never invent data, and give every item its source link and date. Write the digest in English, plainly, with no em dashes. Build, scan for secrets, commit, push and deploy, then confirm the live page shows today's issue. Hand heavy work to a background worker. When done, message the user in this Grok Bot chat with the live link and the top 3 headlines in one short message; if there was no meaningful news, still publish a short issue saying so and tell the user in one line. If the deploy fails, tell the user here what failed.
```

## 重建注意事项

1. 先解决 `CLOUDFLARE_API_TOKEN`。旧 routine 从约 2026-11-29 起在定时运行里拿不到该 token，导致连续部署失败，这才在 12-03 暂停。不要在 token 仍只存在于某次交互会话、却进不了 routine 环境时就恢复每日任务。
2. 创建完成后，用一次手动试跑或次日晨检确认：仓库有新提交，且 https://line-bot-research.pages.dev/days/DATE/ 返回 200。
3. 若部署失败，`daily.sh` 仍可能已经 commit 并 push。先核对 GitHub，再向用户说明站点为什么还没更新。
