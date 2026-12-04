# X 爆款雷达（x-viral-radar）

by AI Sam (@lucassam888 on X)

一份可公开安装的 agent skill。它扫描你所在赛道里近期的公开帖子，用真实数据排出前 5 条异常值，按你的语气各写一条改编，再给 3 条回复草稿，并附上一点即发的链接。只有草稿。发布由你按下。

## 它做什么

当你说「爆款雷达」、想做 X 爆款改编，或想扫一遍赛道里什么在起量时，使用这份 skill。每次运行会：

- 在最近 24–72 小时的公开帖子里搜索你的赛道关键词
- 用展示量、点赞、书签和粉丝数给帖子打分，排出前 5
- 为每条写一条你语气的改编（改的是想法，不抄原句、清单或钩子）
- 为 3 条正在进行的讨论各写一条 1–2 行的回复草稿
- 生成 `https://x.com/intent/post` 链接，文本已经填好
- 把结果写到例如 `radar/YYYY-MM-DD.md`

## 为什么安全

这份 skill 只写草稿。

- 不自动发帖，不自动回复，不自动引用
- 不关注，不取关，不点赞
- 不登录你的 X 账号，也不调用发帖或任何写入接口
- 链接只是预填文字。你核对之后，自己按下发布

## 安装

把整个 `skills/x-viral-radar` 文件夹复制到 agent 用来加载 skill 的目录。

- **Grok Bot：** 复制到机器人的 skills 目录，例如 `skills/x-viral-radar/`
- **Cursor：** 复制到项目或用户的 skills 目录，例如 `.cursor/skills/x-viral-radar/`
- **其他 agent：** 同样把这个文件夹复制进该 agent 的 skills 目录，文件夹名保持 `x-viral-radar`

复制完成后，用上面的说法触发即可。不需要额外的账号写入权限。

## 设置清单

第一次使用前，在输出目录旁边留一份短设置，之后每次复用：

1. **赛道关键词。** 写出你要扫的词，例如 `AI agent`、`一人公司`、`出海`。
2. **语气样本。** 准备 3–5 条你自己发过的帖子（原文 + 永久链接）。改编和回复都按这个语气写：短句、口语、第一人称，通常 1–3 行。
3. **语言。** 默认简体中文。只有你自己的帖子里会夹英文时，草稿才夹英文。

可选：一份永不改编的账号或话题名单，以及输出路径（默认 `radar/YYYY-MM-DD.md`）。

## 限制

- X 搜索返回的是一份样本，不是完整时间线
- 每次搜索最多 25 条，即使要求更多也是 25
- 搜索没有互动量过滤。按点赞数或转发数设下限不会生效，排序在结果返回之后进行
- 报告里的数字以接口复核为准。缺失的指标会标成占位，不会编造

如果它对你有帮助，欢迎给这个仓库点一颗 Star。

---

# X Viral Radar (x-viral-radar)

by AI Sam (@lucassam888 on X)

An installable agent skill. It scans recent public posts in your niche, ranks the top 5 outliers with real metrics, writes one remix of each in your voice, adds 3 reply drafts, and attaches one-tap links. Drafts only. You press post.

## What it does

Use it when you ask for 爆款雷达, viral X remixes, or a daily scan of what is working in your niche. Each run:

- Searches public posts from the last 24–72 hours with your niche keywords
- Scores posts from impressions, likes, bookmarks, and follower counts, then ranks a top 5
- Writes one remix per post in your voice (the idea is adapted; the original lines, lists, and hooks are not copied)
- Writes a 1–2 line reply draft for 3 live threads
- Builds `https://x.com/intent/post` links with the text filled in
- Saves the result, for example to `radar/YYYY-MM-DD.md`

## Why it's safe

This skill only writes drafts.

- It does not auto-post, auto-reply, or auto-quote
- It does not follow, unfollow, or like
- It does not log in to your X account, and it does not call a post or any write API
- The link only prefills text. You check it, then you press post

## Install

Copy the whole `skills/x-viral-radar` folder into the skills directory your agent loads.

- **Grok Bot:** copy it into the bot's skills directory, for example `skills/x-viral-radar/`
- **Cursor:** copy it into the project or user skills directory, for example `.cursor/skills/x-viral-radar/`
- **Other agents:** copy the same folder into that agent's skills directory and keep the folder name `x-viral-radar`

After that, ask in the phrases above. No write access to an X account is required.

## Setup checklist

Before the first run, keep a short setup note next to the output folder and reuse it:

1. **Niche keywords.** The terms to scan, for example `AI agent`, `一人公司`, `出海`.
2. **Voice samples.** 3–5 of your own posts (exact text + permalink). Remixes and replies follow that voice: short, plain, first person, usually 1–3 lines.
3. **Language.** Simplified Chinese by default. English is mixed in only when your own posts do that.

Optional: a skip list of accounts or topics you never want remixed, and an output path (default `radar/YYYY-MM-DD.md`).

## Limits

- X search returns a sample, not a full timeline
- Each search returns at most 25 results, even if you ask for more
- There is no engagement filter. Minimum likes or reposts are not applied; ranking happens after the results come back
- Reported numbers are re-checked from the API. A missing metric is marked as a placeholder and is never invented

If this helps, please star the repo.
