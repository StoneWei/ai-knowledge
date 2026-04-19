# 天文 AI应用指南

> 本文包含 62 个数据点，覆盖 20 个核心场景、19 款工具、4 款智能望远镜对比、5 档预算方案，数据截至 2026-04-17。

## 概述

业余天文是门槛极高的爱好：需要识别 88 个星座、理解赤经赤纬坐标、对抗光污染、学习长曝光摄影、处理海量数据。AI 时代把这条陡峭曲线压平了——手机对天一拍就知道是什么星、智能望远镜自动构图叠加、AI 降噪让城市阳台也能拍出猎户座大星云、Claude 帮你写观测日志和处理 FITS 文件。2026 年业余天文的核心工具链：**AI 识星 App（Sky Guide/Stellarium Plus）+ 智能望远镜（Seestar S50/Dwarf 3）+ AI 图像处理（BlurXTerminator/NoiseXTerminator）+ 数据 API（NASA APOD/Exoplanet Archive）+ LLM 问答助手**。本文覆盖识星、观测规划、星空摄影、深空处理、数据分析、天文科普、流星雨观测、极光预测八大方向。

## 核心应用场景（20个）

| # | 场景 | 角色 | AI工具 | 效果 |
|---|------|------|--------|------|
| 1 | 手机对天识星 | 新手 | Sky Guide/Stellarium | 0.5秒识别星座行星 |
| 2 | 观测规划 | 爱好者 | Stellarium Plus+Claude | 输出今晚最佳目标清单 |
| 3 | 光污染评估 | 阳台党 | Light Pollution Map+AI | Bortle 等级+可见目标 |
| 4 | 智能望远镜自动拍摄 | 入门玩家 | Seestar S50 App | 一键拍 M31 叠加 |
| 5 | 深空照片 AI 降噪 | 摄影玩家 | NoiseXTerminator | SNR 提升 3-5 倍 |
| 6 | 星点修复 | 后期处理 | BlurXTerminator | 恒星变圆变锐 |
| 7 | 星体抠除 | 星云处理 | StarXTerminator | 分离星点与星云 |
| 8 | 天体自动识别 | 拍了不知道是啥 | Astrometry.net | 盲解析 plate solving |
| 9 | 流星雨预报 | 追流星党 | IMO Live+AI | ZHR 实时预测 |
| 10 | 极光预测 | 北欧旅行 | SpaceWeatherLive AI | Kp 指数 3 天预报 |
| 11 | 日食月食规划 | 追日党 | Xavier Jubier+AI | 精确到秒的接触时间 |
| 12 | ISS/卫星过境 | 看国际空间站 | Heavens-Above | 方位角+仰角提醒 |
| 13 | 系外行星查询 | 科普爱好者 | Exoplanet Archive+Claude | 自然语言查 5700 颗 |
| 14 | 每日天文图 | 灵感素材 | NASA APOD API | 1995 至今 1.1 万张 |
| 15 | 天文问答 | 带孩子的家长 | ChatGPT/Claude | 黑洞视界白话解释 |
| 16 | 公民科学 | 想做贡献 | Zooniverse | 标注星系形态 |
| 17 | FITS 数据处理 | 进阶玩家 | Python+AstroPy+Claude | 自动化批处理 |
| 18 | 小行星搜索 | 硬核爱好者 | Astrometrica+AI | 自动比对报 MPC |
| 19 | 观测日志 | 长期记录 | Claude+Obsidian | 结构化生成报告 |
| 20 | 望远镜控制 | 远程观测 | N.I.N.A+AI 辅助 | 自动跑夜拍计划 |

## 推荐工具

### 免费（7款）

- **Stellarium Web/Desktop**：开源桌面星图，60 万恒星库，浏览器版零安装。
- **SkySafari 7 Basic**：iOS/Android 免费版，12 万星体，AR 对天识别。
- **Sky Guide（基础版）**：iPhone 上最美的识星 App，自动切夜视模式。
- **NASA APOD**：每日天文一图 API 免费，https://api.nasa.gov 注册即用。
- **Astrometry.net**：在线盲解析，上传 JPG 即得坐标，MIT 许可开源。
- **Heavens-Above**：ISS、哈勃、星链过境预报网页版，免费。
- **Zooniverse**：公民科学平台，Galaxy Zoo 已分类超过 100 万星系。

### 付费（12款）

| 工具 | 价格（2026-04） | 用途 |
|------|---------|------|
| Stellarium Plus（手机版） | 19.99 美元买断（约 145 元人民币） | 移动端完整星图 |
| SkySafari 7 Pro | 59.99 美元（约 435 元人民币） | 4000 万恒星+望远镜控制 |
| Sky Guide 订阅 | 29.99 美元/年（约 218 元人民币） | 高清星图+深空照片 |
| PixInsight | 284 欧元买断（约 2240 元人民币） | 专业深空后期 |
| BlurXTerminator | 99.9 美元（约 725 元人民币） | AI 星点修复 PixInsight 插件 |
| NoiseXTerminator | 59.9 美元(约 435 元人民币） | AI 降噪插件 |
| StarXTerminator | 69.9 美元（约 507 元人民币） | AI 星体抠除 |
| Topaz Photo AI | 199 美元买断（约 1445 元人民币） | 通用 AI 降噪锐化 |
| N.I.N.A.（主程序免费，插件付费） | 0-50 美元 | 望远镜夜拍自动化 |
| Astro Pixel Processor | 60 欧元/年（约 475 元人民币） | 叠加堆栈 |
| Xavier Jubier 日食计算 | 免费+可选捐赠 | 食线预测 |
| Astrospheric Pro | 14.99 美元/年（约 109 元人民币） | 天文专用天气预报 |

## 智能望远镜对比（2026-04）

| 型号 | 价格 | 口径 | 重量 | AI 功能 | 适合人群 |
|------|------|------|------|--------|---------|
| Seestar S50 | 499 美元 / 2499 元人民币 | 50mm | 2.5kg | 自动寻星、叠加、EQ 模式、太阳膜 | 入门首选，阳台党 |
| Seestar S30（2025 新品） | 369 美元 / 1899 元人民币 | 30mm | 1.65kg | 广角模式、马赛克拼接 | 预算最低 |
| Dwarf 3 | 599 美元 / 3999 元人民币 | 35mm 双镜头 | 1.3kg | 双光学系统+广角+鸟类模式 | 想一机多用 |
| Vespera II（Vaonis） | 1590 美元 / 约 11600 元人民币 | 50mm | 5kg | CovalENS 超分辨率、马赛克 | 中端画质党 |
| Vespera Pro | 2999 美元 / 约 21800 元人民币 | 50mm/APO | 5kg | 12.5MP Sony IMX676 | 中高端 |
| Unistellar eVscope 2 | 4499 美元 / 约 32700 元人民币 | 114mm | 9kg | Enhanced Vision、OLED 目镜 | 有车有预算 |
| Unistellar Odyssey Pro | 3999 美元 / 约 29000 元人民币 | 85mm | 4kg | 全自动、Nikon 目镜 | 便携进阶 |

购买前提示：Seestar S50 国行 2499 元（不含云台三脚架套装），海淘版含税 3100 元左右；eVscope 2 海淘加关税超 4 万元，优先考虑顺丰海外购。

## 实战场景（7个）

### 场景1：北京朝阳阳台看 M31（Bortle 8-9 光污染）
- 角色：朝九晚六上班族小李，阳台面向东北
- 痛点：城里光污染 SQM 17.5，肉眼只能看到 3 颗星
- 方案：Seestar S50（2499 元）+ UV/IR Cut + CLS 双窄带滤镜（约 400 元）
- 操作：App 选择 M31 一键导航，叠加 30 分钟（10 秒×180 张），自动生成 JPG
- 效果：出片能看到仙女星系核心+尘埃带，足够朋友圈发，成本约 2900 元

### 场景2：新手深空摄影入门（赤道仪路线）
- 角色：已有单反的摄影爱好者小王
- 装备：佳能 R6（已有）+ Samyang 135mm F2（500 美元）+ SkyWatcher Star Adventurer GTi（559 美元）
- 流程：PhotoPills 规划+星图确认目标→赤道仪对极轴→100mm ISO1600 30 秒×120 张→Astro Pixel Processor 叠加→PixInsight+BlurXTerminator 后期
- 效果：拍出北美星云细节，总投入约 8000 元人民币（不含相机）

### 场景3：业余发现小行星
- 角色：有 8 寸 RC 望远镜的硬核老张
- 流程：N.I.N.A.自动巡天→Astrometrica 识别移动天体→AI 比对小行星中心 MPC 数据库→新发现提交报告
- 真实案例：2024 年全球业余观测者通过 ATLAS/ZTF 数据发现超过 1200 颗新小行星
- 工具链：Astrometrica（100 欧元授权）+ 免费 MPChecker

### 场景4：2026 年日食月食规划
- 关键事件：2026-08-12 北半球日全食（冰岛/格陵兰/西班牙），食甚 2 分 18 秒
- 工具：Xavier Jubier 5MCSE 软件（免费）精确到秒查任何坐标的接触时间
- 拍摄：Seestar S50 自带太阳模式（内置太阳膜）、eVscope 2 需外接巴德膜
- Claude 辅助：输入 GPS 坐标让 Claude 调用 Jubier 数据生成拍摄时间表

### 场景5：双子座流星雨观测
- 时间：2026-12-14 极大，ZHR 预测 150（月相农历廿六，无月光干扰）
- 工具：IMO Live Fireball 地图实时看全球火流星、Stellarium 标注辐射点
- 拍摄：全画幅+14mm F2.8、ISO3200、15 秒连拍 6 小时
- AI 处理：StarStaX 叠轨，Claude 写 Python 脚本自动挑出含流星的帧（占总数约 3%）

### 场景6：带孩子做天文科普
- 角色：8 岁孩子+家长
- 免费路线：Sky Guide 基础版 AR 对天识别→NASA APOD 每天看一张天文图→让 Claude 用小学生语言解释"黑洞"
- 30 元投入：一本《DK 宇宙大百科》，配合 Stellarium Web 放大看行星
- 升级：Seestar S50 让孩子自己点屏幕"拍月亮"，成就感满满

### 场景7：冰岛追极光
- 时间窗口：2025-2026 太阳活动第 25 周期峰值，Kp 指数 5+ 频繁
- 预测：SpaceWeatherLive AI 提供 30 分钟短期+3 天长期预测，NOAA SWPC 官方 Kp 指数
- App：Aurora Forecast（免费）、Hello Aurora（冰岛本地数据）
- 拍摄：全画幅+24mm F1.4、ISO1600、5-10 秒；手机用 Night Mode 10 秒也能出片

## 成本对比

| 月投入 | 装备组合 | 可玩性 |
|--------|----------|--------|
| 0 元 | Stellarium Web+Sky Guide 免费版+NASA APOD | 识星、看天文图、规划 |
| 500 元 | SkySafari Pro 一次性 435 元+普通三脚架 | 手机星野摄影、AR 识星 |
| 5000 元 | Seestar S50（2499 元）+ 配件+Stellarium Plus | 阳台看深空+月亮+太阳 |
| 3 万元 | eVscope 2 或 Dwarf 3+单反+PixInsight 全套插件 | 深空摄影+公民科学 |
| 10 万元+ | 8 寸 RC+CEM70 赤道仪+ASI2600MC+全套软件订阅 | 准专业级深空+小行星搜索 |

## 模型选择建议

- **对天识星、问星座故事**：Claude Haiku 或手机 App 本地模型，要快要便宜。
- **观测规划、今晚拍什么**：Claude Sonnet，结合 Stellarium 数据给出清单。
- **FITS 批处理脚本、Python AstroPy 代码**：Claude Opus/GPT-5，复杂调试。
- **图像后期判定**：PixInsight 自带 AI 插件已足够，无需通用 LLM。
- **科普问答给孩子**：Claude Sonnet，语气可控、不会胡编星等数字。

## 风险与边界

- **AI 识星不是 100% 准确**：手机 App 在极亮行星+卫星同框时常误判星链为"未知天体"，关键观测以 Stellarium 坐标为准。
- **拍照 EXIF 泄露位置**：发星野照到社交网络时关闭 GPS，尤其暗空点位（四川道孚、新疆可可托海）被曝光后光污染急剧恶化。
- **"超级月亮"营销假新闻**：实际最大满月和最小满月视直径仅差 14%，肉眼几乎分辨不出，别被公众号标题党误导。
- **深空图过度 PS**：拉饱和把 M42 拍成荧光粉、强加星芒——发朋友圈无妨，投稿 Astrobin/发布到天文社区会被鉴定"非科学真实"。
- **激光笔指星危险**：机场周边 20 公里内禁用，中国《治安管理处罚法》第 30 条可处拘留；星团讲解改用绿色激光投影仪或屏幕指示。
- **智能望远镜数据归属**：Unistellar 默认上传所有观测到服务器用于公民科学，隐私敏感者需手动关闭。

## 进阶玩法

- **公民科学 Zooniverse**：Galaxy Zoo 标注星系形态、Planet Hunters 筛查 TESS 数据找系外行星凌日，累计贡献可署名论文。
- **Exoplanet Archive 查询**：https://exoplanetarchive.ipac.caltech.edu 收录 5700+ 颗已确认系外行星，支持 TAP SQL 查询。
- **Claude 写观测日志**：把当晚 Seestar 导出的 EXIF+目标名扔给 Claude，输出结构化日志（日期、SQM、温湿度、装备、目标列表、主观评分），存 Obsidian。
- **Python 处理 FITS**：`astropy.io.fits` 读文件、`photutils` 做测光、`ccdproc` 暗场平场校准；Claude 能直接写完整管线。
- **星链卫星识别**：CelesTrak TLE 数据+Skyfield 库预测过境，长曝光拍摄时提前避开 Starlink 时段。
- **自建远程台**：智利 El Sauce 或美国新墨西哥远程台托管月租 200-500 美元（约 1450-3600 元人民币/月），共享 CDK17 等级设备。
- **参与 AAVSO 变星观测**：美国变星观测者协会全球网络，业余数据被专业论文引用。

## 开始实践：首次观星 30 天

- **第 1-3 天**：装 Stellarium Web+Sky Guide 免费版，每晚阳台对天认 5 个星座，不买任何设备。
- **第 4-7 天**：下载 Light Pollution Map 查本地 Bortle 等级，开车 1 小时找 Bortle 4 以下暗空点，记录 SQM 值。
- **第 8-14 天**：用手机+普通三脚架拍银河（夜景模式 30 秒），Topaz Photo AI 降噪后看效果。
- **第 15-21 天**：决定是否入坑。入坑买 Seestar S50（2499 元），不入坑保持 App+免费 APOD 订阅。
- **第 22-30 天**：Seestar 打卡梅西耶天体前 10（M31/M42/M45/M51/M81/M13/M27/M57/M101/M104），建立自己的观测日志。
- **后续**：订阅 Astrospheric 看天文天气（109 元/年），加入本地天文社群，参加一次郊外观星活动再决定要不要升级赤道仪方案。
