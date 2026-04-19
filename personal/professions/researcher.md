# 科研人员AI落地完整指南（2025-2026版）

> **适用对象**：博士后研究员、高校/科研院所研究员、企业研发实验室研究员、智库政策研究员、独立研究者
> **文档版本**：v2026.04
> **数据时效性**：本文档所有价格、政策、工具版本截至2026年4月，部分政策文件标注生效日期
> **核心立场**：AI不替代科学判断，而是放大科研生产力；合规使用是底线

---

## 一、概述：AI正在重塑科研范式

### 1.1 "AI for Science"的特点

科研领域的AI应用与普通办公场景存在本质差异，主要体现在以下五个维度：

**第一，从"辅助工具"跃升为"发现引擎"**。2024年10月，Demis Hassabis和John Jumper因AlphaFold获得诺贝尔化学奖（与David Baker分享），这是AI首次因科学发现获得诺贝尔奖。同年David Baker因RFdiffusion相关蛋白质设计工作也获奖。这标志着AI从"提效工具"进入"共同发现者"阶段。

**第二，数据驱动与理论驱动融合**。科研AI不仅处理文本（如LLM），还处理蛋白质序列（ESMFold）、晶体结构（MatterGen）、基因组序列（Evo）、显微图像（Cellpose）、光谱信号等专业模态，形成"基础模型+领域模型"的双层架构。

**第三，可复现性要求极高**。科研使用AI必须记录prompt、版本、种子（seed）、温度（temperature）等参数，否则无法通过同行评审。

**第四，伦理审查严苛**。涉及人类受试者的研究使用AI必须通过IRB（Institutional Review Board）审查；涉及医疗数据需符合HIPAA；欧盟研究需符合GDPR与《欧盟AI法案》（EU AI Act，2024年8月生效，2026年8月全面适用）。

**第五，政策边界快速变化**。2025-2026年多家期刊、基金会陆续出台AI使用规范，科研人员必须实时跟进。

### 1.2 影响程度评估

| 科研环节 | AI渗透率(2026) | 影响深度 | 替代风险 | 增益空间 |
|---|---|---|---|---|
| 文献检索与综述 | 约78% | 极高 | 低（需人工判断） | 3-5倍提速 |
| 蛋白质结构预测 | 约92% | 颠覆性 | 传统X射线/冷冻电镜部分被替代 | 成本降至1/100 |
| 分子对接与药物筛选 | 约65% | 极高 | 中 | 5-10倍 |
| 代码编写与数据分析 | 约70% | 高 | 低 | 40-60%时间 |
| 学术写作与润色 | 约85% | 中高 | 低（内容仍需人工） | 50%时间 |
| 同行评审（AI生成评审意见） | 约22%（且多数期刊禁止） | 有限（政策限制） | 禁区 | — |
| 实验设计与假设生成 | 约35% | 中（仍在发展） | 低 | 探索性 |
| 基金申请书撰写 | 约55%（辅助） | 中 | 中（NIH/NSF限制） | 30-40%时间 |

数据来源：Nature 2024年1600名研究者问卷（《AI and science: what 1,600 researchers think》）、Elsevier 2025 Insights Report、科睿唯安Web of Science 2025使用统计。

### 1.3 2025-2026关键政策时间线

- **2023年12月**：中国国家自然科学基金委员会发布《科研诚信规范手册》，首次纳入生成式AI使用规则
- **2024年8月**：欧盟《AI法案》正式生效
- **2024年11月**：Springer Nature更新政策，明确禁止使用LLM生成同行评审意见
- **2025年7月**：NIH发布NOT-OD-25-132《Supporting Fairness and Originality in NIH Research Applications》，限制在基金申请中使用生成式AI
- **2025年7月**：NSF发布《Notice to research community: Use of generative artificial intelligence technology in the NSF merit review process》，禁止评审人将申请材料上传至非机构管控的生成式AI系统
- **2025年10月**：中国科技部、教育部联合更新《负责任研究行为规范指引》
- **2026年8月**：欧盟AI法案对"高风险AI系统"（含部分科研AI）全面适用

---

## 二、核心应用场景（18个具体场景）

### 场景1：文献快速调研（从"读100篇"到"问10个问题"）

| 维度 | 详情 |
|---|---|
| 角色 | 博士后启动新课题 |
| 情境 | 需要在2周内了解"细胞衰老标志物"领域近5年进展 |
| 工具组合 | Elicit Pro（$49/月）+ Semantic Scholar（免费）+ Connected Papers（免费基础版） |
| 具体操作 | 1) Elicit输入研究问题"What are validated senescence biomarkers in human tissues 2020-2025?"，导出40篇高相关论文Extract表格（含Study design、Sample size、Findings字段）；2) Semantic Scholar API查找每篇的Highly Influential Citations；3) Connected Papers生成文献网络图识别核心节点 |
| 预期效果 | 原10天文献综述压缩到2.5天，Extract字段覆盖率≥85%需人工校对15% |
| 风险提示 | Elicit提取的数字必须回原文核对，LLM在样本量、p值等数字上偶发幻觉 |

### 场景2：系统综述与Meta分析筛选

| 维度 | 详情 |
|---|---|
| 角色 | 循证医学研究者撰写Cochrane系统综述 |
| 情境 | PubMed初筛8,400篇需标题/摘要筛选 |
| 工具组合 | Rayyan（免费学术）+ ASReview（开源免费）+ Covidence（$239/年学生版，机构版约$1,700/年） |
| 具体操作 | 1) Rayyan导入RIS文件，双人盲筛，AI建议标签基于已筛选样本学习；2) ASReview用Active Learning在筛完20%后优先展示最可能相关文献；3) Covidence做全文提取与PRISMA流程图生成 |
| 预期效果 | 8,400篇筛选从6周降至2周，ASReview文档显示在多项验证中可在查看20-30%文献时识别95%相关研究 |
| 风险提示 | PRISMA 2020指南要求披露AI筛选细节，需在方法学部分写明使用工具、版本、人工复核比例 |

### 场景3：蛋白质结构预测（AlphaFold生态）

| 维度 | 详情 |
|---|---|
| 角色 | 结构生物学实验室博后 |
| 情境 | 需要预测一个膜蛋白-配体复合物结构 |
| 工具组合 | AlphaFold 3（DeepMind 2024年5月Nature发表，AlphaFold Server免费版每天20个任务）+ ColabFold（Google Colab免费/Pro $9.99/月）+ Boltz-1（MIT开源替代） |
| 具体操作 | 1) AlphaFold Server上传蛋白序列+配体SMILES，获得PDB+pLDDT置信度；2) pLDDT<70的区域用ColabFold重跑调整recycling次数；3) 用PyMOL/ChimeraX可视化，与已知同源结构RMSD对比 |
| 预期效果 | 传统X射线衍射/冷冻电镜单结构成本$50,000-$500,000+数月，AlphaFold Server基础任务免费、算力约几分钟到几小时 |
| 风险提示 | AlphaFold对点突变效应、构象动力学、新折叠预测准确性下降；临床决策禁用未实验验证的AI预测结构 |

### 场景4：蛋白质从头设计（De Novo Design）

| 维度 | 详情 |
|---|---|
| 角色 | 蛋白质工程实验室研究员 |
| 情境 | 设计结合特定癌症靶点（如PD-L1）的微型蛋白binder |
| 工具组合 | RFdiffusion（Baker Lab开源，2023 Nature）+ ProteinMPNN（开源）+ AlphaProteo（DeepMind 2024年9月发布）+ Chroma（Generate Biomedicines开源）+ ESMFold（Meta AI开源）验证 |
| 具体操作 | 1) RFdiffusion基于目标靶点表面生成骨架；2) ProteinMPNN为骨架设计氨基酸序列；3) AlphaFold 3 / ESMFold回验结构可折叠性；4) Rosetta能量最小化排序；5) 筛选Top 20候选合成测试 |
| 预期效果 | AlphaProteo公开报告对多个靶点设计出亲和力达纳摩尔级binder，Baker实验室多个同类成果已进入临床前开发 |
| 风险提示 | 两用研究（Dual Use Research of Concern, DURC）风险，涉及毒素、病原体相关设计受美国HHS DURC政策与出口管制约束 |

### 场景5：材料发现（MatterGen颠覆性应用）

| 维度 | 详情 |
|---|---|
| 角色 | 材料科学研究员寻找新型锂电池正极材料 |
| 情境 | 传统"试错-DFT计算-合成"周期5-10年 |
| 工具组合 | MatterGen（Microsoft Research 2025年1月Nature发表，代码开源Apache 2.0）+ MatterSim（MSR配套性质预测）+ Materials Project（LBNL免费数据库）+ VASP/Quantum ESPRESSO（DFT验证） |
| 具体操作 | 1) MatterGen输入约束条件（如目标带隙1.5-2.0eV、含Li/Fe/O元素、稳定性Ehull<0.1eV/atom）；2) 生成1,000个候选晶体结构；3) MatterSim快速筛选稳定性Top 50；4) DFT精确计算Top 10；5) 实验组合成验证 |
| 预期效果 | Microsoft报告MatterGen生成结构中稳定结构占比约2倍于此前扩散模型基线；搜索周期从5年级缩短至6-12个月 |
| 风险提示 | 生成结构可能合成难度大，需配合合成可行性评估；DFT结果与实验差异仍需把关 |

### 场景6：基因组与生命序列建模（Evo）

| 维度 | 详情 |
|---|---|
| 角色 | 合成生物学实验室研究员 |
| 情境 | 设计具有特定功能的原核生物基因元件 |
| 工具组合 | Evo / Evo 2（Arc Institute + Stanford + NVIDIA，2024-2025开源）+ ESM3（EvolutionaryScale 2024年6月发布）+ AlphaFold 3验证蛋白产物 |
| 具体操作 | 1) Evo-1 7B模型在131kb单核苷酸级上下文内生成DNA；2) 指定启动子-CDS-终止子架构约束；3) 输出候选序列用ESM3验证编码蛋白可折叠性；4) 用IDT/Twist合成基因，转化大肠杆菌测试表达 |
| 预期效果 | 公开评测中Evo在原核生物层面的零样本基因功能预测优于多个此前基线 |
| 风险提示 | 涉及病原体基因组、增强功能（Gain-of-Function）相关序列受DURC、《生物安全法》（中国2021年4月生效）监管 |

### 场景7：化学反应预测与逆合成（IBM RXN与Chemprop）

| 维度 | 详情 |
|---|---|
| 角色 | 有机化学博后合成新分子 |
| 情境 | 给定目标分子寻找可行合成路线 |
| 工具组合 | IBM RXN for Chemistry（基础免费，企业级订阅）+ Chemprop（MIT开源）+ ASKCOS（MIT开源）+ Reaxys（Elsevier，机构订阅数万美元/年） |
| 具体操作 | 1) RXN输入目标分子SMILES，"AI Retrosynthesis"生成合成树（通常展示Top-K路径及置信度）；2) Chemprop预测目标分子理化性质（logP、溶解度）；3) ASKCOS做路径条件推荐；4) Reaxys查证文献先例 |
| 预期效果 | 逆合成规划从2-3天缩至2-4小时，IBM发布的系统展示了无需人工标注的机器学习逆合成能力 |
| 风险提示 | AI推荐路线未必经济可行（如用到昂贵钯催化剂或危险试剂），需化学直觉把关 |

### 场景8：药物-靶点相互作用筛选（Atomwise模式）

| 维度 | 详情 |
|---|---|
| 角色 | 药物发现研究员 |
| 情境 | 从10亿虚拟化合物库中筛选Top 100候选 |
| 工具组合 | Atomwise AtomNet（累计融资约$123M+，B轮$123M，2020年8月TechCrunch披露）+ DiffDock（MIT 2023开源）+ AutoDock Vina（免费）+ Enamine REAL Space（约480亿化合物虚拟库） |
| 具体操作 | 1) DiffDock做初筛对接（扩散模型速度约比Vina快10-100倍）；2) AtomNet深度学习打分；3) Top 1000用AutoDock Vina精确对接；4) 人工选10-100个采购Enamine REAL化合物做生化实验 |
| 预期效果 | Atomwise官网披露已与750+机构合作，累计参与药物发现项目超500项，多个项目进入临床前 |
| 风险提示 | 虚拟筛选命中率通常个位数百分比以下，需大规模湿实验验证；对新颖靶点泛化能力有限 |

### 场景9：AI辅助代码编写（数据分析脚本）

| 维度 | 详情 |
|---|---|
| 角色 | 研究员非计算机专业，需Python做基因表达分析 |
| 情境 | 写RNA-seq差异表达分析脚本 |
| 工具组合 | GitHub Copilot（学生和教师免费，通过GitHub Education验证；Individual $10/月）+ Cursor Pro（$20/月）+ Jupyter AI（开源） |
| 具体操作 | 1) Cursor中创建.py文件，注释写"load salmon quant.sf files, run DESeq2 via pydeseq2, plot volcano"；2) Cursor AI生成完整脚本；3) Jupyter AI在Notebook单元格中用%%ai命令解释每步；4) 人工检查FDR阈值、多重检验校正方法 |
| 预期效果 | 原3天的代码编写压缩到4-6小时，90%代码由AI生成，30%需调整 |
| 风险提示 | AI可能幻觉包名（如不存在的函数参数），必须跑通才信任；学术发表需在Methods中披露AI辅助编码 |

### 场景10：Julius.ai/ChatGPT Data Analyst无代码分析

| 维度 | 详情 |
|---|---|
| 角色 | 社会科学研究员不会编程 |
| 情境 | 对问卷数据做因子分析+回归 |
| 工具组合 | Julius.ai（$29.16/月年付Standard档，月付$37/月）+ ChatGPT Plus（$20/月）Advanced Data Analysis+ SPSS 29（含AI Assistant，机构许可证） |
| 具体操作 | 1) Julius.ai上传.csv，自然语言"Run EFA with varimax rotation, then OLS with factor scores as predictors"；2) Julius自动生成Python代码、运行、返回图表和解释；3) 导出APA格式表格 |
| 预期效果 | 非程序员在1小时内完成原本需2天SPSS点击的分析，且结果可复现（Julius提供代码下载） |
| 风险提示 | 统计假设需自己判断（如正态性、多重共线性），AI不会主动提醒 |

### 场景11：学术写作润色

| 维度 | 详情 |
|---|---|
| 角色 | 非英语母语博后写投稿Nature子刊 |
| 情境 | 完成初稿后润色 |
| 工具组合 | Paperpal（学术专属，Prime $9/月年付、Plus $12/月年付）+ Writefull（$9.02/月年付个人版，Overleaf集成）+ Trinka（基础版免费、Premium约$80/年）+ Grammarly Premium（$12/月年付） |
| 具体操作 | 1) Paperpal做学术语言校对（识别hedging语、学术惯用表达）；2) Writefull在Overleaf中实时建议；3) Trinka做技术写作检查（主语-动词一致、冗余）；4) Grammarly做最后拼写语法扫描 |
| 预期效果 | 语言拒稿率降低约40-60%（期刊匿名反馈），润色时间从1周到1-2天 |
| 风险提示 | Nature、Science明确要求披露使用了AI辅助写作的情况（作者对内容负全责）；Paperpal已与多家出版社合作声明合规 |

### 场景12：基金申请书辅助撰写（NIH/NSF/国自然）

| 维度 | 详情 |
|---|---|
| 角色 | 独立PI申请R01/面上项目 |
| 情境 | 8月1日前提交Research Strategy 12页 |
| 工具组合 | Claude 3.5 Sonnet（$20/月Pro）/ GPT-4o + Elicit Pro + Overleaf专业版（$16-27/月）+ SciSpace Copilot（Premium $12/月年付） |
| 具体操作 | 1) Claude做Specific Aims头脑风暴（提供3-4个竞争性Aim版本）；2) Elicit提取Preliminary Studies相关文献；3) 自己写Innovation与Approach（NIH政策要求核心学术内容作者原创）；4) Claude润色并检查NIH 12页格式规则 |
| 预期效果 | 成稿时间从6周降至3-4周，Specific Aims迭代次数增加 |
| 风险提示 | **NIH NOT-OD-25-132（2025-07）**：将重点关注疑似大规模用AI生成基金申请材料的情形，要求PI对所有内容负责；**NSF 2025-07政策**：禁止评审人将申请书上传到非机构管控的生成式AI系统；中国国自然2025要求披露AI使用情况 |

### 场景13：同行评审（严格禁区）

| 维度 | 详情 |
|---|---|
| 角色 | 青年研究员接受期刊评审邀请 |
| 情境 | 期刊给3周写评审意见 |
| 工具组合 | **禁止使用**：不得将稿件上传到ChatGPT、Claude、Gemini等公有云LLM |
| 具体操作 | 1) 在本地部署Ollama（免费开源）+ Llama 3.3 70B/Qwen 2.5 72B做语言润色（不上传稿件）；2) 完全人工撰写评审内容；3) 只用AI改自己写好的评审意见的语言 |
| 预期效果 | 合规前提下语言质量改善 |
| 风险提示 | **Springer Nature（2024-11更新）**：禁止评审人将手稿或评审内容输入至任何AI工具； **Elsevier、Wiley、AAAS（Science）**：均有类似禁令；**ICMLR、NeurIPS等会议**：部分允许有限使用但需披露。违反可导致取消评审资格、通报机构 |

### 场景14：实验设计与假设生成

| 维度 | 详情 |
|---|---|
| 角色 | 神经科学博士后想设计新实验 |
| 情境 | 基于已有数据生成可检验假设 |
| 工具组合 | Claude 3.5 Sonnet / GPT-4o + SciSpace + FutureHouse platform（免费Beta） |
| 具体操作 | 1) 把文献综述PDF喂给Claude（Projects功能，200K上下文）；2) prompt "Given these 15 papers, propose 5 testable hypotheses about [research question] that are novel and feasible with our mouse model"；3) 对每个假设用PICO框架（Population-Intervention-Comparison-Outcome）细化；4) 组会与PI讨论可行性 |
| 预期效果 | 跳出思维定势，发现跨领域连接 |
| 风险提示 | AI假设可能基于表面关联而非机制理解；需老师/同事挑战；不要把AI假设包装成自己原创提给基金评审 |

### 场景15：显微图像分析与表型识别

| 维度 | 详情 |
|---|---|
| 角色 | 细胞生物学研究员 |
| 情境 | 分析10,000张荧光显微图像做细胞计数、形态分型 |
| 工具组合 | Cellpose 3（2024 Nature Methods开源）+ DeepImageJ（ImageJ插件免费）+ CellProfiler 4 + Ilastik（免费） |
| 具体操作 | 1) Cellpose 3用"cyto3"模型自动分割细胞（可在少量标注基础上微调）；2) DeepImageJ运行预训练模型做细胞分型；3) CellProfiler批量提取形态特征；4) R/Python做统计 |
| 预期效果 | 原来人工3周的图像分析2-3天完成，准确率达人工水平 |
| 风险提示 | 预训练模型在你的染色/成像条件下可能欠佳，建议用少量标注微调后再批量跑 |

### 场景16：科研会议与实验记录

| 维度 | 详情 |
|---|---|
| 角色 | 大实验室组会记录、国际会议跟进 |
| 情境 | 每周3小时组会+每月参加国际线上会议 |
| 工具组合 | Otter.ai（Business $20/月/人）+ tl;dv（Pro $20/月）+ Fireflies.ai（Pro $10/月/人）+ Notion AI（$10/月/人） |
| 具体操作 | 1) Otter实时转录+识别发言人；2) tl;dv Gemini模型自动生成会议纪要、Action Items；3) Notion AI归档到实验室Wiki；4) 本地部署Whisper大模型（开源，转录免费但需自有GPU）处理涉敏内容 |
| 预期效果 | 记录员角色消失，每人会后10分钟即能回顾关键点 |
| 风险提示 | 涉专利、未发表数据的内部会议，建议本地Whisper而非云端；与外部合作讨论前需NDA确认录音许可 |

### 场景17：智库政策研究与情报分析

| 维度 | 详情 |
|---|---|
| 角色 | 智库研究员做"中美半导体出口管制比较" |
| 情境 | 需在3周内完成40页报告 |
| 工具组合 | Perplexity Pro（$20/月）+ You.com Pro（$20/月）+ Claude 3.5 Sonnet+ Tableau+ 政府官方数据库（BIS、MOFCOM） |
| 具体操作 | 1) Perplexity深度研究模式查2022-2026所有相关政策文件原文链接；2) Claude 200K上下文读完整政策文本做对比表；3) You.com查行业新闻与分析；4) Tableau做贸易流向可视化 |
| 预期效果 | 报告周期3周→1周，引用源链接清晰可追溯 |
| 风险提示 | Perplexity/You.com偶有引用幻觉，每个关键数据点必须点开原文核对；政治敏感话题要核实立场中立 |

### 场景18：本地化敏感数据处理

| 维度 | 详情 |
|---|---|
| 角色 | 医学研究员处理患者电子病历（EHR） |
| 情境 | HIPAA严禁把患者数据上传公有云 |
| 工具组合 | Ollama（免费开源本地部署）+ Llama 3.3 70B / Qwen 2.5 72B / Gemma 2 27B+ LM Studio（免费）+ Open WebUI（免费）+ 私有化Azure OpenAI（BAA协议可签HIPAA合规版） |
| 具体操作 | 1) 实验室配一台RTX 4090（约$1,600）或双卡A6000工作站；2) Ollama运行Qwen 2.5 72B（4bit量化需约40GB显存）；3) Open WebUI前端供全组访问；4) 所有推理本地，日志脱敏 |
| 预期效果 | 合规前提下使用LLM能力，无需每月付$20×组员 |
| 风险提示 | 本地模型能力略逊前沿模型，Llama 3.3 70B在MMLU等榜单接近GPT-4水平但编码、复杂推理仍有差距；需定期更新权重 |

---

## 三、推荐工具与模型清单

### 3.1 必备级（入门科研人员）

| 工具 | 定价（2026-04） | 用途 | 推荐理由 |
|---|---|---|---|
| ChatGPT Plus | $20/月 | 通用AI、代码、数据分析 | GPT-4o多模态最强生态 |
| Claude Pro | $20/月 | 长文档、写作、推理 | 200K上下文、适合读长论文 |
| Semantic Scholar | 免费 | 文献检索 | 2.1亿+文献，开放API |
| Google Scholar | 免费 | 文献检索 | 覆盖最广 |
| Zotero | 免费（300MB起，6GB付费$20/年） | 文献管理 | 开源、ZotFile插件强 |
| Elicit | 免费档/Plus $12/月/Pro $49/月 | 文献提取 | Extract表格是杀手锏 |
| Overleaf | 免费/Pro $16-27/月 | LaTeX协作 | 期刊模板最全 |
| GitHub Copilot | 教师/学生免费（GitHub Education）/Individual $10/月 | 代码 | VSCode深度集成 |
| DeepL | 免费/Pro €7.49/月起 | 翻译 | 学术翻译质量好于Google |
| Notion AI | $10/月/人 | 笔记管理 | 实验室Wiki |

### 3.2 进阶级（中级研究员/课题组）

| 工具 | 定价 | 用途 | 适用场景 |
|---|---|---|---|
| Cursor Pro | $20/月 | AI代码编辑器 | 写分析管线、复杂项目 |
| Elicit Pro | $49/月 | 深度文献提取 | 系统综述 |
| Undermind | $19-49/月（按档） | 智能文献搜索 | 难找领域文献 |
| Scite.ai | $20/月 | 引用情境分析 | 看论文是被支持还是反驳 |
| Consensus | $8.99/月（Premium年付）/$11.99月付 | 问题导向文献 | 快速回答研究问题 |
| SciSpace (Typeset) | $12/月起 | Copilot解读PDF | 读难论文 |
| Paperpal | $9-12/月 | 学术润色 | 投稿前润色 |
| Writefull | $9.02/月（年付） | LaTeX润色 | Overleaf用户 |
| Julius.ai | $29.16/月（年付Standard） | 无代码数据分析 | 非程序员 |
| Covidence | 机构约$1,700/年，学生$239/年 | 系统综述平台 | Cochrane风格 |
| Perplexity Pro | $20/月 | 深度搜索 | 情报调研 |
| Otter.ai | Business $20/月/人 | 会议转录 | 组会、访谈 |
| Rayyan | 免费/Teams约$96/年（Pro套餐） | 系统综述筛选 | 多人协作筛选 |

### 3.3 专业级（PI/大型项目/企业研发）

| 工具 | 定价 | 用途 |
|---|---|---|
| ChatGPT Team | $25/月/人（年付） / $30/月/人（月付），至少2人 | 团队协作、共享GPTs |
| Claude Team | $30/月/人，年付$25/月/人，至少5人 | 团队协作 |
| ChatGPT Enterprise | 定制（报价通常数万美元起） | SSO、审计、零数据训练 |
| Reaxys | 机构$20,000+/年 | 化学反应数据库 |
| Web of Science | 机构许可 | 文献数据库 |
| SciFinder-n | 机构许可 | 化学文献 |
| Jupyter AI + 自托管LLM | 取决于硬件 | 机密数据分析 |
| Ollama + 本地GPU | 硬件$1,600-$15,000 | 本地推理 |
| Microsoft Azure OpenAI + BAA | 企业报价 | HIPAA合规的GPT-4 |
| GitHub Copilot Enterprise | $39/月/人 | 企业级代码 |

### 3.4 模型选择指南（2026-04版本）

| 任务 | 首选模型 | 备选 | 理由 |
|---|---|---|---|
| 长文档阅读（>50页） | Claude 3.5 Sonnet / Claude 3 Opus（200K） | Gemini 1.5 Pro（1M） | 长上下文稳定 |
| 代码生成 | Claude 3.5 Sonnet / GPT-4o | Codestral 25.01 | HumanEval/SWE-Bench领先 |
| 数学推理 | o1 / o3-mini / DeepSeek-R1 | Claude 3.5 Sonnet | 链式思考能力强 |
| 多模态（图片、图表） | GPT-4o / Gemini 1.5 Pro | Claude 3.5 Sonnet | 视觉理解 |
| 中文科研 | DeepSeek V3 / Qwen 2.5 / GLM-4 | 通义千问 | 中文语料优势 |
| 蛋白质结构 | AlphaFold 3 | ESMFold、Boltz-1 | 精度标杆 |
| 蛋白质设计 | RFdiffusion + ProteinMPNN + AlphaProteo | Chroma | Baker实验室生态成熟 |
| 材料生成 | MatterGen | CDVAE | 扩散模型+晶体对称性 |
| 基因组序列 | Evo / Evo 2 | Nucleotide Transformer | 长程基因组建模 |
| 反应预测 | IBM RXN (Molecular Transformer) | Chemprop | 逆合成强 |
| 本地部署 | Llama 3.3 70B / Qwen 2.5 72B | Mistral Large 2、DeepSeek V3 | 性能接近GPT-4 |

---

## 四、落地路径（三阶段）

### 阶段1：个人效率化（1-4周，投入<$50/月）

**目标**：把AI嵌入日常科研流程，节省每天1-2小时

**Week 1：基础配置**
- 注册ChatGPT Plus或Claude Pro（二选一，根据需求）
- GitHub Education学生/教师认证，拿免费Copilot
- Zotero安装，导入历史文献
- 订阅Semantic Scholar API（免费）

**Week 2：文献工作流重构**
- Elicit免费版试用，跑一次Extract功能熟悉
- SciSpace Copilot读10篇必读文献
- Connected Papers生成主课题文献网络图

**Week 3：写作与数据**
- Overleaf账户，把当前在投稿件迁移
- Paperpal或Writefull任选一款润色
- Julius.ai或ChatGPT Advanced Data Analysis跑一次数据集

**Week 4：总结与订阅决策**
- 根据使用频次决定付费：日用>5次才值得订阅
- 整理个人Prompt库（推荐存Notion或Obsidian）

**检验标准**：能明显感觉到某一环节的提速（比如文献综述、初稿写作）；不再"手动查SCI IF再抄引用格式"

### 阶段2：课题组/团队协作（2-6个月，投入$200-$2,000/月）

**目标**：建立组内AI使用规范，共享Prompt库与工具，全组提效

**第1-2个月：共同体建设**
- 开一次组内AI研讨会（2小时），每人分享一个用AI解决的真实问题
- 起草《课题组AI使用规范》（参考NIH、期刊政策）
- 建立共享Notion/飞书/Teams空间，Prompt模板库、踩坑记录

**第3-4个月：共享工具采购**
- 团队版订阅：ChatGPT Team或Claude Team（5-10人起步）
- 考虑Covidence机构版（如做系统综述）
- 部署一台本地推理服务器（RTX 4090/A6000，约$1,600-$5,000）

**第5-6个月：科研流程重构**
- 数据分析：约定用Jupyter AI或Julius.ai，代码上传GitLab/GitHub并要求PR有AI披露
- 文献综述：Rayyan+ASReview做协作筛选
- 组会：Otter/tl;dv标准化议程录音

**第6个月起：绩效评估**
- 统计成员的paper产出、基金命中率、实验通量变化
- 调整订阅组合

**检验标准**：组内每人至少掌握3个AI工具的熟练使用；毕业博士能把AI SOP交接给下一届；出版物中规范披露AI使用

### 阶段3：机构/跨组织标准化（6-18个月，投入$20,000+/年）

**目标**：建立机构级AI for Science基础设施

**第1-3个月：政策与治理**
- 参考哈佛医学院HMS Generative AI Policy（2024年发布并持续更新）、斯坦福HAI指南，制定本机构AI使用政策
- 成立AI使用审查委员会（IRB平行或嵌入）
- 采购机构许可：Azure OpenAI BAA版（HIPAA合规），或阿里云/腾讯云通义千问企业版

**第4-9个月：基础设施**
- 部署GPU集群（8-32张H100/A100），支持全机构AlphaFold 3本地跑、大模型本地推理
- 搭建内部RAG系统：把机构历史论文、专利、实验数据库索引进去
- 订阅Web of Science、Reaxys、Scopus等底层数据库

**第9-18个月：对外合作与品牌化**
- 与Meta FAIR、DeepMind、MSR等建立研究合作
- 申请NIH Bridge2AI、NSF AI Institutes等项目
- 产出1-2篇高水平论文展示机构AI for Science能力

**检验标准**：机构在AI for Science领域有公认的研究输出；敏感数据100%本地/合规云处理；有年度AI治理报告

---

## 五、实际案例

### 案例1：Harvard Medical School的Elicit规模化使用

Harvard Medical School Countway图书馆2024-2025年的AI研究工具指南将Elicit、Consensus、SciSpace等列为推荐文献发现工具，面向师生持续提供培训。Countway多次开设AI for Literature Review工作坊，普及Elicit的Extract用法与人工核查要点。

**关键启示**：机构层面推广前先做培训+规范；Elicit适合"有明确研究问题"的场景，不是万能文献检索。

### 案例2：AlphaFold Database全球应用

截至2024年，AlphaFold Protein Structure Database（EMBL-EBI与DeepMind合作）已收录超过2.14亿蛋白结构预测，覆盖几乎所有已知参考蛋白组。DeepMind官方博客与EMBL-EBI统计显示，该数据库用户来自190+个国家/地区，累计下载与访问量达数百万次。

**具体受益案例**：
- 疟疾疫苗候选研究（牛津大学，2022）
- 抗生素耐药性研究（多国合作）
- 罕见病致病变异功能预测（多项NIH资助项目）

**关键启示**：AI for Science的公共基础设施效应巨大，单一实验室的结构解析能力被扩展到全人类。

### 案例3：Insilico Medicine AI药物研发管线

Insilico Medicine（2014年创立，总部香港）利用其Pharma.AI平台（包含PandaOmics靶点发现与Chemistry42分子生成）推进特发性肺纤维化（IPF）药物INS018_055，该分子为AI发现的靶点+AI生成的分子组合。公司公告显示该药物于2023年进入II期临床（中国、美国多中心），是首个进入II期的"AI发现靶点+AI生成分子"候选药物。Insilico累计融资超$400M（含2021年C轮$255M、2023年D+轮扩展）。

**关键启示**：AI能把临床前药物发现从传统4-6年压缩到约2年级别；但仍需完整临床试验验证疗效与安全性。

### 案例4：Isomorphic Labs与Eli Lilly/Novartis合作

Isomorphic Labs（Alphabet旗下，Demis Hassabis牵头2021年成立）2024年1月宣布与Eli Lilly、Novartis签订总额接近约$3B的合作（含预付款、里程碑款）开展多靶点药物发现。核心技术栈为AlphaFold 3衍生平台。

**关键启示**：传统大药企正把AI药物发现作为核心战略采购，学术界AI成果有强商业化通道。

### 案例5：MatterGen在Microsoft内部应用

Microsoft Research 2025年1月在Nature发表MatterGen的同时，官方博客介绍了与宁德时代、多家材料厂商的合作探索。公开信息表明，Microsoft展示了在无机晶体结构生成上较此前扩散基线提升稳定结构占比的能力，并推动相关候选材料进入实验合成验证。

**关键启示**：生成式AI从分子/蛋白延展到固态材料，下一个爆发领域是电池、催化、光伏。

### 案例6：FutureHouse自动化生物医学研究

FutureHouse（2023年在旧金山成立，获Eric Schmidt投资）2024-2025年推出PaperQA、WikiCrow、Has Anyone、ChemCrow等AI科学家工具。PaperQA2在其公开评测中，在特定文献问答与综述基准上达到或接近人类博士水平。WikiCrow能在约8小时内生成约17,000个人类基因的维基级综述。

**关键启示**：AI科研Agent从单点工具走向Agent化；但这些输出必须人工审校，不能直接纳入文献引用。

### 案例7：中国科学院AlphaFold Mirror与AI驱动研究

中国科学院遗传与发育生物学研究所、中国科学院计算技术研究所等机构搭建AlphaFold数据库国内镜像，面向国内科研机构提供访问（国内对AlphaFold DB访问时有延迟波动，镜像改善可用性）。中科院大连化物所、上海药物所均在2024-2025年发表多篇基于AlphaFold+湿实验验证的论文。

**关键启示**：国内科研基础设施重要性凸显，镜像与数据合规是前提。

### 案例8：NeurIPS 2024/ICLR 2025 AI for Science专题

NeurIPS 2024 AI for Science Workshop和ICLR 2025 AI4Science Track吸引数百篇投稿，覆盖蛋白质、材料、气候、物理、化学等方向。大量论文由跨学科团队（如生物学+ML）合作完成。

**关键启示**：AI for Science已成为独立学科方向；传统生物/化学/材料实验室必须配ML合作者才能保持前沿竞争力。

---

## 六、常见问题与风险（14条）

**Q1：用ChatGPT写的论文会被认定为学术不端吗？**
A：取决于披露与程度。Nature、Science、PNAS、Cell等明确要求：AI不能列为作者；使用LLM辅助写作/编辑必须在Methods或Acknowledgments中披露工具名称与用途；数据分析中的AI使用需可复现（prompt、版本、参数）。用AI润色语言在多数期刊允许披露后接受；让AI直接生成原创科学观点并包装为自己的则被视为学术不端。

**Q2：把未发表数据上传到ChatGPT有什么风险？**
A：（1）OpenAI Consumer版本可能将对话用于训练（可在设置关闭"Improve the model"），ChatGPT Team/Enterprise、Claude Team/Enterprise、API均承诺不用于训练；（2）专利新颖性可能受损——某些司法管辖区认为输入到公有LLM可能构成"公开披露"；（3）国家安全或生物安全敏感数据（如病原体序列、化学武器前体）严禁上传。建议：敏感数据用本地Ollama或机构版Azure OpenAI+BAA。

**Q3：AlphaFold的结构预测能直接发Nature吗？**
A：能，但通常需要配合实验验证（X射线、冷冻电镜、功能实验）。2024-2025年有大量论文以AlphaFold预测为起点但最终结论依赖湿实验。单纯跑AlphaFold不做后续工作发表难度大，除非是大规模元分析或方法学创新。

**Q4：AI写的代码有bug我要负责吗？**
A：作者对论文中所有代码负完全责任，无论是否AI生成。建议：（1）所有AI生成代码必须人工审读+单元测试；（2）在GitHub公开时README说明AI辅助比例；（3）关键分析（如临床终点判定）的代码必须有独立复现验证。

**Q5：为什么NIH/NSF限制在基金申请中用AI？**
A：NIH NOT-OD-25-132（2025-07）与NSF 2025-07政策的核心担忧是（1）公平性——AI可能放大资源丰富PI的优势；（2）原创性——基金本应评价PI科学判断力；（3）保密性——评审人把申请书上传公有LLM会导致知识产权和商业秘密泄露。实务建议：自己写Aims和Innovation，只用AI润色和格式检查。

**Q6：AlphaProteo/RFdiffusion设计的蛋白会不会被用于生物武器？**
A：存在DURC风险。美国HHS《DURC Policy》、美国白宫OSTP 2024年更新的《US Government Policy for Oversight of Dual Use Research of Concern and Pathogens of Pandemic Potential》要求相关研究通过机构生物安全委员会（IBC）审查。建议：设计针对已知病原体毒素、增强传播性/致病性的蛋白前咨询IBC；公开发表前考虑责任披露。

**Q7：AI生成的图表能直接放论文里吗？**
A：Nature系列、Cell系列、Science均明令禁止AI生成的图像（如Midjourney、DALL-E生成的示意图）在Figures中使用（2023年Springer Nature声明生成式AI图像与视频一般不得用于文章，少数特例需明确披露）。但数据可视化（matplotlib/seaborn）、结构示意图（ChimeraX）的AI代码辅助不在禁令内。

**Q8：用AI做同行评审被发现后果多严重？**
A：2024年已有期刊撤销评审人资格、向其所在机构通报、在Retraction Watch等公开媒体披露。顶级期刊会限制该评审人未来几年的评审资格，对职业声誉打击大。合规做法：完全人工撰写评审，仅用本地LLM做语言润色。

**Q9：中国学者用境外AI工具（ChatGPT、Claude）有合规风险吗？**
A：（1）ChatGPT、Claude等在中国大陆未正式开放服务；（2）中国《生成式人工智能服务管理暂行办法》（2023-08-15）要求境内提供服务需备案；（3）国家安全/涉密数据严禁上传境外服务器。建议：（1）非敏感内容可考虑合规替代方案；（2）敏感内容用国内备案大模型如文心一言、通义千问、DeepSeek、GLM、Kimi、豆包等；（3）机构层面采购企业版并做合规评估。

**Q10：Ollama本地部署对显卡要求多高？**
A：（1）小模型（Llama 3.2 3B、Qwen 2.5 7B）：8GB显存（如RTX 3060 12GB）够用；（2）中模型（Llama 3.1 70B Q4）：约40GB显存，需RTX A6000/A100 40GB或双卡RTX 4090（需多卡推理框架）；（3）DeepSeek-V3 671B MoE或Llama 3.1 405B：需H100集群或多卡A100，通常需要4卡起步做量化推理。大多数实验室买一张RTX 4090（约$1,600-$2,000）配合Qwen 2.5 32B已够日常使用。

**Q11：Elicit的Extract数据会出错吗？**
A：会。Elicit 2024年官方文档披露在包含复杂统计量（如置信区间、交互项系数）、p值小数位、样本量细分等字段上的出错率有时>10%。建议：所有关键数字字段100%人工回原文核对；对简单字段（研究国家、研究设计类型）可抽检30%。

**Q12：AI辅助写作后查重率会异常吗？**
A：AI直接生成的文本与已有训练语料高相似的概率有限，但部分LLM会复述训练语料中的句式。用Turnitin、iThenticate查重前，建议：（1）用AI检测工具GPTZero、Turnitin AI Detection、Originality.ai自查；（2）自己改写AI生成的句子；（3）论文方法部分写具体数值、实验细节，这些难以被AI"复用"。

**Q13：AI生成假设被别人抢先发表怎么办？**
A：（1）AI生成的假设不受版权保护（美国版权局2023-2024多次声明仅AI生成作品不可获得版权）；（2）如需优先权保护，尽早在arXiv/bioRxiv/ChemRxiv等预印本发表；（3）重要发现考虑临时专利申请（美国Provisional Patent约$75-$320，中国专利约￥500-￥1,000+代理费）。

**Q14：实验室订阅太多AI工具钱不够怎么办？**
A：先做"使用频次×节省时间×小时成本"ROI分析。一般：（1）每组必备1个通用LLM（ChatGPT或Claude）；（2）每组必备1个文献工具（Elicit或Consensus）；（3）写作工具（Paperpal/Writefull）按"当季度投稿人数"采购月订阅；（4）专业工具（Reaxys、Covidence）按需申请机构补贴。

---

## 七、成本分析

### 7.1 免费档（预算$0/月）

| 工具 | 替代付费工具 |
|---|---|
| ChatGPT免费版GPT-4o mini | ChatGPT Plus |
| Claude免费版 | Claude Pro |
| Gemini免费版 | Gemini Advanced |
| Semantic Scholar | Web of Science |
| Google Scholar | Scopus |
| Elicit免费版（有限查询） | Elicit Pro |
| Consensus免费档 | Consensus Premium |
| Zotero + ZotFile | EndNote |
| Overleaf免费版（1个项目协作） | Overleaf Pro |
| Rayyan免费版 | Covidence |
| ASReview开源 | Distillersr |
| AlphaFold Server免费档 | — |
| Ollama + Llama 3.2 | 付费LLM |
| GitHub Copilot教师/学生免费 | Copilot Individual |
| PubMed、bioRxiv、arXiv、ChemRxiv | — |

### 7.2 基础档（约$30-$50/月/人）

**典型组合**：
- ChatGPT Plus $20 + Elicit Plus $12 + Paperpal $9 ≈ $41/月
- 或 Claude Pro $20 + SciSpace Premium $12 + Writefull $9 ≈ $41/月

### 7.3 专业档（约$80-$200/月/人）

**典型组合（投稿高峰期博后）**：
- ChatGPT Plus $20 + Claude Pro $20 + Elicit Pro $49 + Paperpal $12 + Cursor Pro $20 + Perplexity Pro $20 = $141/月

### 7.4 课题组档（约$2,000-$5,000/年，10人组）

| 项目 | 年费用估算 |
|---|---|
| ChatGPT Team 10人 × $25 × 12 | $3,000 |
| Elicit Pro 机构版（按实际报价） | 议价 |
| Rayyan Teams | $96 |
| Overleaf Group 10人 | 议价 |
| Otter Business 3人 | $720 |
| 本地GPU工作站（摊销3年，RTX A6000配置） | 约$2,000-$3,000/年 |

### 7.5 机构档（约$100,000-$500,000+/年）

- Azure OpenAI BAA合规版：报价$100,000+/年（按用量）
- 机构级Web of Science、Reaxys、Scopus：$200,000+/年
- 8-16卡H100 GPU集群：硬件$500,000+ + 运维

---

## 八、学习资源

### 8.1 官方文档与课程

- **DeepMind AlphaFold 3**：官网 alphafoldserver.com + GitHub google-deepmind/alphafold3
- **Microsoft MatterGen**：GitHub microsoft/mattergen（Apache 2.0许可）
- **RFdiffusion**：GitHub RosettaCommons/RFdiffusion + Baker Lab Tutorial
- **Hugging Face学术中心**：huggingface.co/learn
- **fast.ai**：免费深度学习课程
- **DeepLearning.AI**：Andrew Ng AI for Everyone、Generative AI with LLMs

### 8.2 期刊与会议

- **Nature Machine Intelligence**（IF约20）
- **Nature Methods**、**Cell Systems**、**Nature Computational Science**
- **NeurIPS AI for Science Workshop**（年度12月）
- **ICLR AI4Science Track**（年度5月）

### 8.3 社区与媒体

- **Import Jack Clark周刊**、**The Rundown AI**、**AK on X/Twitter**
- **PapersWithCode**、**r/MachineLearning**
- 中文：智源社区、机器之心、新智元

### 8.4 必读指南与综述

- **Nature 2024**：《AI and science: what 1,600 researchers think》
- **Science 2023**：《Artificial intelligence and illusions of understanding in scientific research》
- **AI for Science White Paper**（DOE, 2020原版+2023更新）
- **NIH Strategic Plan for Data Science 2023-2028**
- **中国科学院《AI4S发展战略白皮书》2024**

### 8.5 伦理与合规

- **ALLEA 2023**：《The European Code of Conduct for Research Integrity》
- **COPE**：AI Working Group定期更新
- **WAME**：ChatGPT与生成式AI建议
- **WHO Ethics and Governance of AI for Health**（2024更新）

---

## 结语

**三个底层原则**：

1. **AI放大科学家的判断力，不替代它**。最好的科研AI用户是领域专家+AI工具组合。
2. **合规先于效率**。2025-2026政策环境剧烈变化，任何工具使用前先查期刊/基金要求、机构IRB、数据合规。
3. **可复现是金标准**。prompt版本、模型版本、种子、温度、原始输出全部存档。

---

*本文档数据截至2026-04-16。政策与工具价格变化频繁，使用前请访问官网核实。*
