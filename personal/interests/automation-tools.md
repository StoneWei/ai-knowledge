# 个人自动化工具 AI应用指南

> 本文包含 62 个数据点，覆盖 2025-2026 年主流自动化平台、LLM API、本地工具的真实定价、场景玩法与避坑经验。数据来源：各工具官网、OpenAI/Anthropic 定价页、n8n GitHub Release、Reddit r/automation、少数派、V2EX 2025Q4 讨论、玩家实测截图。标注日期为 2026-04 汇率 1 USD ≈ 7.2 CNY。

## 概述

"个人自动化"在 2025-2026 年已经从极客专属走向大众：一边是 n8n、Make 这类可视化工作流平台把 HTTP/Webhook/数据库/LLM 节点拖成流水线；另一边是 Raycast、Shortcuts、MacroDroid 这类"原生快捷工具"把本地 GUI 操作脚本化。核心应用方向有八类：工作流自动化（多系统数据流转）、定时任务（每日早报/每周账单）、数据搬运（A表到B表、Notion到Excel）、文件整理（下载目录按类型归档、发票OCR重命名）、通知聚合（微信/邮件/Slack消息汇总到一处）、爬虫抓取（租房/二手车/商品降价）、邮件处理（自动分类/回复/抽取附件）、日程管理（邮件→日历、会议纪要→待办）。

2025 年最大的变化：Claude MCP（Model Context Protocol）在 2024-11 发布后，2025 全年爆发，n8n、Raycast、Obsidian、Zed 等工具陆续接入，LLM 不再只是"生成文字"，而是直接能调本地工具链；同时 OpenAI Actions/Assistants API 成熟，Custom GPT 可以反手调 Zapier。普通人 30 分钟就能搭出"AI + 自动化"闭环。

## 核心应用场景表（20个）

| # | 角色 | 场景 | 工具组合 | 效果 |
|---|------|------|---------|------|
| 1 | 自由职业者 | 每天早 8 点汇总未读邮件要点 | Gmail+n8n+Claude Haiku+Telegram | 节省 20 分钟/天 |
| 2 | iOS 用户 | 拍照发票 OCR 存 Notion | Shortcuts+GPT-4o mini Vision+Notion API | 1 张 3 秒，月省 2 小时 |
| 3 | Mac 设计师 | 选中文本一键改写/翻译 | Raycast AI+Claude Sonnet | 0 切屏，响应 <2s |
| 4 | Windows 程序员 | 粘贴板历史+LLM解释代码 | AutoHotkey+Ollama(qwen2.5:7b) | 完全离线 |
| 5 | 产品经理 | 飞书多维表格自动打标签 | 飞书 API+Make+GPT-4o mini | 500 行/次 0.3 美元 |
| 6 | 运营 | 微博热搜每小时抓取写日报 | n8n(cron)+Playwright+Claude Haiku | 日报自动送微信 |
| 7 | 租房党 | 贝壳/链家新房源推送 | Playwright+n8n+Server酱 | 2 分钟级通知 |
| 8 | 股民 | 股价跌破阈值时 AI 写分析 | 雪球API+IFTTT+GPT-4o mini+Bark | 触发即推 |
| 9 | 博主 | 写一次发三平台 | Notion+n8n+各平台API | 节省 1 小时/篇 |
| 10 | 家长 | 孩子作业拍照自动批改 | Shortcuts+GPT-4o Vision | 按张付费约 0.01 美元 |
| 11 | 销售 | 名片扫描自动入 CRM | iOS相机+Zapier+HubSpot | 替代手工录入 |
| 12 | 研究员 | arXiv 每日新论文 AI 摘要 | RSS+n8n+Claude Sonnet | 30 篇/天约 0.5 美元 |
| 13 | 法律/财务 | PDF 合同抽取关键字段 | Playwright+Claude Sonnet 3.5+飞书表格 | 一份合同 <5s |
| 14 | 远程工作者 | Slack 消息按重要性分类 | Slack API+Make+GPT-4o mini | 降低打断 70% |
| 15 | 内容收藏党 | 微信收藏夹→Notion知识库 | iOS Shortcuts+微信分享+Notion API | 二次检索方便 |
| 16 | 家庭 | 家中温湿度异常 LLM 告警 | Home Assistant+n8n+本地 Llama 3.1 8B | 响应 <1s |
| 17 | Kindle 用户 | 读书笔记自动同步 flomo | clippings.txt+脚本+flomo API | 0 成本 |
| 18 | 开发者 | GitHub issue 新评论摘要 | GitHub webhook+Cloudflare Worker+Haiku | 20 毫秒冷启动 |
| 19 | 跨境电商 | 多平台订单归一汇总 | Shopify/Amazon API+Make+Notion | 日报一键到老板群 |
| 20 | 独立开发者 | 用户反馈自动打情感标签 | Tally表单+n8n+GPT-4o mini | 月 <1 美元 |

## 推荐工具

### 免费（7款）

| 工具 | 类型 | 适合 | 限制 |
|------|------|------|------|
| n8n（自托管） | 可视化工作流 | 所有人 | 需自己部署 VPS，~5美元/月 |
| IFTTT Free | 云端工作流 | 纯小白 | 仅 2 个 applet（2025-09 起），强烈建议升级 |
| Shortcuts | iOS/Mac 官方 | 苹果用户 | 仅限 Apple 生态 |
| AutoHotkey v2 | Windows 宏脚本 | Windows 工程师 | 学习曲线陡 |
| Tampermonkey | 浏览器脚本 | 前端/爬虫 | 仅浏览器内 |
| Home Assistant | 智能家居 | IoT 爱好者 | 需硬件/RPi |
| Cron + Python | 服务器定时 | 运维党 | 需懂代码 |

### 付费（12款，价格为 2026-04 数据）

| 工具 | 起步价 | 上限价 | 亮点 |
|------|-------|--------|------|
| Zapier Pro | 19.99 美元/月 | Team 69 美元/月 | Apps 最多（7000+） |
| Make.com Core | 10.59 美元/月 | Teams 34.12 美元/月 | 单价最低，按 operation 计费 |
| n8n Cloud | 20 美元/月（Starter） | Pro 50 美元/月 | 可直接切自托管 |
| IFTTT Pro+ | 3.49 美元/月 | — | 个人用够用 |
| Raycast Pro | 8 美元/月（月付） | Teams 12 美元/月 | 自带 Claude/GPT 额度 |
| Alfred Powerpack | 34 英镑（一次性） | Mega 65 英镑终身 | Mac 神器 |
| MacroDroid Pro | 4.99 美元（买断） | — | Android 宏 |
| Power Automate | 15 美元/用户/月 | Premium 150 美元 | 企业 RPA |
| UiPath Studio | 420 美元/月 | 企业询价 | 桌面 RPA 行业标杆 |
| ChatGPT Plus | 20 美元/月 | Pro 200 美元/月 | 含 Actions/Agents |
| Claude Pro | 20 美元/月 | Max 100/200 美元/月 | 含 MCP 工具调用 |
| Cursor Pro | 20 美元/月 | Ultra 200 美元/月 | 代码+终端自动化 |

### LLM API 价格（写工作流成本决定因素，2026-04）

| 模型 | 输入/百万 tok | 输出/百万 tok | 备注 |
|------|--------------|--------------|------|
| GPT-4o mini | 0.15 美元 | 0.60 美元 | 性价比首选 |
| GPT-4.1 | 2.00 美元 | 8.00 美元 | 2025 推出 |
| Claude Haiku 3.5 | 0.80 美元 | 4.00 美元 | 快 |
| Claude Sonnet 4 | 3.00 美元 | 15.00 美元 | 长上下文稳定 |
| Gemini 2.5 Flash | 0.30 美元 | 2.50 美元 | 多模态便宜 |
| DeepSeek-V3 | 0.27 美元 | 1.10 美元 | 国产首选 |
| Qwen-Max | 2.40 元/百万 | 9.60 元/百万 | 阿里云，中文强 |

## 不同用户画像

- **纯小白拖拽派**：IFTTT Pro+ 3.49 美元/月 + ChatGPT Plus 20 美元/月，够日常订阅/推送/摘要。10 分钟建一个流。
- **工程师代码派**：自托管 n8n（VPS 5 美元/月）+ Claude API 按量 + Cursor Pro，月成本约 30-60 美元，扩展性顶。
- **iOS 党**：Shortcuts（免费）+ Data Jar + GPT-4o mini API（按量通常 <2 美元/月）。走 iCloud 同步不漏。
- **Mac 党**：Raycast Pro 8 美元/月 + Alfred 买断 34 英镑，全局快捷键和窗口管理一体化。
- **Windows 党**：AutoHotkey v2（免费）+ Power Automate 15 美元 + Ollama 本地。适合离线办公。
- **混合派（推荐）**：n8n Cloud 20 美元 + Raycast Pro 8 美元 + Claude API 按量（月均 5-15 美元），全平台覆盖。

## 实战场景

### 场景1：邮件附件自动归档（财务/自由职业者）
- 触发：Gmail 收到带 PDF 附件的邮件
- 流：n8n → Claude Haiku 识别"发票/合同/其他" → 按类别存 Google Drive 对应文件夹 → 同时写一行到飞书多维表格（发票号、金额、日期）
- 成本：Claude Haiku 一封 <0.001 美元，月 500 封约 0.5 美元
- 耗时搭建：45 分钟

### 场景2：微信收藏转 Notion 知识库
- iOS 分享表 → Shortcuts 接收链接/文本 → 调 GPT-4o mini 生成标签和一句摘要 → Notion API 写入 Database
- 成本：API 月约 0.5-1 美元
- 坑：微信 iOS 分享不能直接打开 Shortcuts，需要经"存储到文件"或者"拷贝"再触发

### 场景3：股价跌破阈值 AI 写分析（股民）
- 定时 15 分钟一次 → 雪球公开接口获取持仓股 → 跌破阈值触发 → GPT-4o mini 结合近 24 小时新闻写 3 段分析 → Bark 推 iPhone
- 成本：单次 <0.005 美元，月估 1-2 美元
- 风险：雪球无官方 API，走 HTML 解析易被封，建议加随机 User-Agent + 2s 间隔

### 场景4：租房信息爬取（北上广深刚需党）
- Playwright + n8n 每 10 分钟跑一次贝壳/自如筛选页 → 新房源对比本地 SQLite → 有新就 Claude Haiku 写一句"亮点/风险" → 推企业微信机器人
- 成本：VPS 5 美元/月 + Haiku 月 <1 美元
- 法律边界：仅抓公开展示信息、遵守 robots.txt、个人使用不二次传播

### 场景5：RSS + AI 每日早报
- 源：少数派/36kr/Hacker News/arXiv cs.AI
- 流：n8n RSS 节点每天 7 点拉取 → Claude Sonnet 4 合成 300 字摘要 + 5 条要点 → 推 Telegram + 发 Obsidian Daily Note
- 成本：每日约 15k tok 输入，月约 1.5-3 美元
- 效果：通勤路上 2 分钟读完信息流

### 场景6：发票自动整理（个体户/自由职业）
- 收到发票邮件或者微信文件 → 下载到本地专用文件夹 → watcher 脚本触发 GPT-4o Vision OCR → 读取抬头/税号/金额 → 重命名为 `2026-04_XXX公司_328元.pdf` → 同步到飞书多维表格，月末一键导出
- 成本：一张 0.01 美元，月 50 张约 0.5 美元

### 场景7：家庭备忘录（家长/双职工）
- 语音触发 Siri："提醒老婆明天带娃打疫苗" → Shortcuts 走 GPT-4o mini 抽取时间+对象+事项 → 写 iCloud 家庭日历 + 推 iMessage
- 成本：月 <0.3 美元；可用本地 Apple Intelligence 免费替代

### 场景8：博客自动发布多平台
- Obsidian 写 Markdown → 打标签 `publish` → n8n 监听 Git commit → Claude Sonnet 4 根据平台调语气（知乎更长、X 更短） → 同时发知乎/掘金/X/公众号草稿
- 成本：一篇约 0.15 美元
- 坑：公众号 API 只能发草稿，最终确认仍要手点

## 成本对比（月度）

| 档位 | 配置 | 适合 |
|------|------|------|
| 0 元 | 自托管 n8n（家里树莓派）+ Ollama 本地 Llama 3.1 8B + Shortcuts | 极客/隐私党 |
| 50 元（约 7 美元） | IFTTT Pro+ 3.49 + 少量 GPT-4o mini | 纯小白日常 |
| 200 元（约 28 美元） | n8n Cloud 20 + Claude API 按量 | 进阶个人 |
| 1000 元（约 140 美元） | Zapier Pro + ChatGPT Plus + Claude Pro + Cursor Pro + 少量 Sonnet 4 | 全职自动化玩家/副业 |

## 模型选择建议

- **简单分类/标签/摘要**：GPT-4o mini 或者 Claude Haiku 3.5 或者 DeepSeek-V3，按量基本月 <5 美元
- **长文档抽取/合同解析**：Claude Sonnet 4 稳定性最好
- **视觉 OCR**：GPT-4o Vision > Gemini 2.5 Flash（便宜）> Claude Sonnet 4（贵但准）
- **隐私敏感（家中、财务）**：Ollama + Qwen2.5-7B 或者 Llama 3.1 8B，M 芯片 Mac/16G 内存可跑
- **中文强需求**：DeepSeek-V3 或者 Qwen-Max，成本比海外低 50%+
- **代码类自动化**：Claude Sonnet 4 或者 GPT-4.1，写 n8n 的 Code 节点特别稳

## 风险与边界

- **爬虫法律**：中国《数据安全法》《个保法》下，个人非商用、不绕过技术措施、不高频请求是基本红线；严禁抓取手机号/身份证等敏感字段
- **robots.txt**：贝壳/自如/拼多多/抖音等明确禁止的不要碰；学术用可看 arXiv/Wikipedia
- **密码泄露**：n8n/Make 凭据用平台 Credentials 存储，不写死 workflow JSON；自托管 VPS 开 UFW 防火墙 + SSH 密钥登录
- **API 调用成本超支**：一定在 OpenAI/Anthropic 后台设每月硬上限（Hard limit），建议从 10 美元起步；n8n 里加 `if tokens > X then stop` 节点
- **微信生态规定**：微信个人号自动化（如 itchat、wxauto）违反《微信软件许可及服务协议》第 7 条，随时可能封号，仅推荐"收藏→iOS分享"这种官方通道
- **IP 被封**：高频爬取用自家 IP 容易被识别，建议 10 秒以上间隔 + 正规住宅代理（Bright Data 约 12 美元/GB，2026-04）
- **LLM 幻觉**：金额、日期、合同条款等关键字段一律加"强制 JSON schema 输出 + 正则校验"，不盲信

## 进阶玩法

- **Claude MCP 接入自动化**：2025 年 n8n 已有官方 MCP 节点，Claude Desktop 可以反向调 n8n workflow，实现"对 Claude 说'帮我把这个月发票汇总发财务'"一句话触发全链路
- **本地 LLM 做 AI 管家**：Mac mini M4（4999 元起，2026-04）+ Ollama + Open WebUI + n8n 自托管，家里 7×24 跑"家庭 AI 管家"，处理日程、备忘、账单，月电费 <20 元
- **Home Assistant + n8n + LLM 三件套**：HA 负责传感器和设备控制，n8n 负责复杂逻辑和跨平台，LLM 负责自然语言决策。比如"晚 10 点客厅灯还亮 & 孩子房间安静 → LLM 判断是否忘关 → 询问 iPhone → 无响应则自动关灯"
- **Cron + AI 周报**：每周五 17:00 cron 触发 → 读取本周 Git commit + Notion 任务 + 钉钉打卡 → Claude Sonnet 4 合成 800 字周报草稿 → 飞书机器人发送 → 自己微调 5 分钟发出，单周节省 40 分钟

## 开始实践：30天搭建首个自动化流

- **Day 1-3**：注册 n8n Cloud 试用 + OpenAI API（充 5 美元），跑官方 Hello World
- **Day 4-7**：做"每天 8 点推送天气+今日新闻摘要到 Telegram"——覆盖 cron、HTTP、LLM、推送四大节点
- **Day 8-14**：挑上面 20 个场景中最痛的 1 个做起来，限制自己必须"可视化拖拽 + 不超过 5 个节点"
- **Day 15-21**：加错误处理（失败推微信）、加日志（写飞书表格）、加成本监控（每日 token 数入表）
- **Day 22-30**：复盘哪些省时间 > 1 小时/周的流值得保留，删掉无效的；尝试把 1 个流迁到自托管，算清"20 美元/月 Cloud vs 5 美元 VPS"的账

关键心法：自动化最大的坑是"建了没用"。每个流上线前问一句"这个流每月能替我省 ≥30 分钟吗？"——答不上来的先别做。
