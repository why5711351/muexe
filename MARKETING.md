# Muexe 外链传播物料（Copy-paste ready）

> 全部为英文，可直接复制到各平台。按优先级从上到下执行。

---

## 1. Product Hunt 发布（最高优先级）

### Tagline（一句话，最多 60 字符）
```
23 free, private online tools that run in your browser
```

### Description（产品介绍）
```
Muexe is a collection of 23 free online tools that run 100% in your browser —
no sign-up, no downloads, and your files never leave your device.

Image tools: compress, resize, crop, convert (PNG↔JPG), image-to-PDF, QR code generator
Calculators: mortgage, mortgage payoff, loan, BMI, age, tip, percentage, date
Developer: JSON formatter, Base64, URL encoder, UUID, password generator
Converters & text: word counter, case converter, YouTube AI summarizer

Built with a privacy-first philosophy: everything is client-side, so it's fast
and nothing gets uploaded.
```

### First comment（发布后立刻发的第一条评论 — 决定成败）
```
Hey PH! Maker here 👋

I built Muexe because I was tired of:
• "free" tools that upload your file to some server
• signing up for a 30-second task
• bloated apps with 5 tracking scripts

So every tool runs entirely in your browser. Your images, PDFs and text never
leave your device.

Stack: vanilla HTML/CSS/JS + a tiny Python build script, deployed on
Cloudflare Pages (free, fast, global CDN).

Would love feedback on:
1. Which tool should I build next?
2. Is the privacy angle clear enough on the landing page?
3. Anything that feels broken or slow?

Happy to answer any questions 🙌
```

### 发布技巧
- 发布前准备 3-4 个朋友/用户，发布后 1 小时内来 upvote（PH 算法前期 momentum 很重要）
- 选 **周二/周三/周四** 早上 8:00（PT 时间）发布
- 准备产品截图（首页 + 2-3 个工具页）

---

## 2. 免费工具目录提交清单

| 网站 | 网址 | 说明 | 优先级 |
|------|------|------|--------|
| Product Hunt | producthunt.com | 最大曝光 | 🔴 必做 |
| AlternativeTo | alternativeto.net | SEO 外链价值高，按工具分别提交 | 🔴 必做 |
| SaaSHub | saashub.com | SaaS/工具目录，免费提交 | 🟡 |
| BetaList | betalist.com | 新产品列表 | 🟡 |
| Indie Hackers | indiehackers.com | 开发者社区，可发 launch 帖 | 🟡 |
| Hacker News | news.ycombinator.com | 发「Show HN」帖 | 🟡 |
| StackShare | stackshare.io | 开发者工具（JSON/Base64 等） | 🟢 |
| Futurepedia | futurepedia.io | AI 工具目录（YouTube Summarizer） | 🟢 |

> 提示：AlternativeTo 可以给**每个工具**单独提交（如 "image compressor" 会关联到 Muexe），这是长尾外链的富矿。

---

## 3. Reddit 分享模板

### 目标 subreddit（按匹配度排序）
| Subreddit | 说明 |
|-----------|------|
| r/InternetIsBeautiful | 免费实用网站，天然契合 |
| r/UsefulWebsites | 实用网站推荐 |
| r/webdev | 开发者工具（JSON/Base64/UUID） |
| r/SideProject | 独立项目展示 |
| r/free | 免费资源 |

### 标题模板
```
I built 23 free online tools that run entirely in your browser — no sign-up, no uploads, your files never leave your device
```

### 正文模板
```
I kept hitting the same wall: "free" tools that want an email signup, or worse,
upload your files to a server. So I built Muexe — 23 tools that run 100%
client-side.

What's inside:
• Image: compress, resize, crop, PNG↔JPG, image-to-PDF, QR codes
• Calculators: mortgage, loan, BMI, age, tip, percentage, date
• Dev: JSON formatter, Base64, URL encoder, UUID, password generator
• Text: word counter, case converter, YouTube AI summarizer

Everything is free, no ads between you and the tool, no tracking of your files.

Link: https://muexe.com

Would genuinely love feedback on what to build next.
```

### 发帖纪律（避免被删）
- 先看每个 subreddit 的规则，有些禁止 self-promotion（如 r/programming）
- 选 2-3 个最契合的发，不要群发轰炸
- 回复评论要真诚，别只贴链接

---

## 4. 其他低成本动作

- **Pinterest**：pin 图已生成（`assets/img/pin/`），每个工具发 3-5 张图，链接回工具页
- **Quora**：回答 "how to compress image" 之类问题，附工具链接（需真实回答，不能纯广告）
- **Twitter/X**：用工具截图 + 一句价值点，带 #buildinpublic #indiehacker 标签
