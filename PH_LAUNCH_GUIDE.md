# Product Hunt 发布指南（逐字段照做即可）

> 素材已全部备好在本地，你只需登录 → 粘贴 → 点发布。

---

## 一、已备好的素材（都在本项目内）

| 素材 | 路径 | 用途 |
|------|------|------|
| 应用图标 | `assets/img/app-icon.png` | 512×512，PH 硬性要求 |
| 截图 1（首页） | `assets/img/ph-screenshots/01-home.png` | Gallery 首图 |
| 截图 2（图片压缩） | `assets/img/ph-screenshots/02-image-compressor.png` | Gallery |
| 截图 3（JSON 格式化） | `assets/img/ph-screenshots/03-json-formatter.png` | Gallery |
| 截图 4（房贷计算） | `assets/img/ph-screenshots/04-mortgage-calculator.png` | Gallery |

---

## 二、逐字段填写表

### 1. 基本信息

| 字段 | 填写内容 |
|------|---------|
| **Product name** | `Muexe` |
| **Website URL** | `https://muexe.com` |
| **Tagline**（≤60 字符） | `23 free, private online tools that run in your browser` |
| **Topics / Categories** | `Developer Tools`、`Productivity`、`Design Tools` |

### 2. Description（产品描述，直接整段粘贴）

```
Muexe is a collection of 23 free online tools that run 100% in your browser — no sign-up, no downloads, and your files never leave your device.

Image: compress, resize, crop, PNG↔JPG, image-to-PDF, QR codes
Calculators: mortgage, loan, BMI, age, tip, percentage, date
Dev: JSON formatter, Base64, URL encoder, UUID, password generator
Text: word counter, case converter, YouTube AI summarizer

Privacy-first: everything is client-side, fast, and nothing gets uploaded.
```

### 3. 图标

上传 `assets/img/app-icon.png`（512×512 PNG）。

### 4. 截图 Gallery（按顺序上传）

1. `01-home.png` ← 设为第一张（PH 列表页展示的缩略图）
2. `02-image-compressor.png`
3. `03-json-formatter.png`
4. `04-mortgage-calculator.png`

### 5. First comment（发布后**立即**在评论区发第一条，决定成败）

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

---

## 三、操作步骤（5 分钟）

### 第 0 步：先确认账号能发布（关键，见下方「账号权限」）

1. 登录 https://www.producthunt.com
2. 右上角点 **「Submit」**（新版按钮名，旧版叫 Post；或直接访问 https://www.producthunt.com/posts/new ）
3. 按上面的表格逐项填写
4. 上传图标 + 4 张截图
5. 选择发布方式：**Schedule**（预约时间，推荐）或 **Publish now**
6. 点发布 → 发布后立刻去自己的产品页发 first comment

---

## 四、发布时机（重要）

| 事项 | 建议 |
|------|------|
| 星期 | **周二 / 周三 / 周四**（避开周末，流量高、竞争小） |
| 时间 | **早上 8:00 PT**（太平洋时间）＝ 北京时间 晚上 23:00 |
| 前期冲量 | 发布后 1 小时内找 3-4 个朋友/用户来 upvote（PH 算法看前期 momentum） |
| 首图 | 用首页截图（`01-home.png`），最能体现「23 个工具」的丰富度 |

---

## 五、注意事项

- ⚠️ **产品名（Muexe）和 URL（muexe.com）发布后无法修改**，提交前务必核对。
- 图标必须 PNG、512×512 以上（我们的正好 512×512）。
- 截图建议横向 1280×800 以上（我们的 1440 宽，符合）。

## 六、账号权限门槛（找不到 Submit 按钮的原因）

Product Hunt 对发布有账号限制，**如果你右上角看不到「Submit」按钮，多半是下面之一**：

| 原因 | 说明 | 解决 |
|------|------|------|
| **按钮改名了** | 新版界面按钮叫 **Submit**，不是 Post | 直接找右上角「Submit」 |
| **新账号要等 1 周** ⭐最常见 | 新注册的个人账号必须等 **7 天**才能发布，这期间看不到/点不了 Submit | 见下方「最快绕过」 |
| **注册成了公司账号** | 用品牌名/域名当用户名会被判为「公司账号」，永远不能发布 | 改成个人账号（补全姓名+头像+简介） |

**最快绕过 1 周等待**：订阅 Product Hunt 的 **newsletter**（邮件订阅），可**立即**获得发布权限，不用等 7 天。

**验证方法**：直接访问 https://www.producthunt.com/posts/new —— 如果被跳转到一个「get access to post / 如何获得发布权限」的说明页，就证实是账号权限问题，按上面解决即可。

---

## 附：完整文案已同步在 MARKETING.md

`MARKETING.md` 里还包含 Reddit 模板、目录提交清单等，可一并使用。
