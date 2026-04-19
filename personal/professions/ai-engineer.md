# 算法/AI工程师 落地指南

## 概述

- 2026年AI工程师的核心能力已从"调参炼丹"转向"系统工程+产品思维"：70%工作是Prompt工程、RAG架构、Agent编排、评估与监控，30%是模型微调与部署优化。
- 技术演进路径清晰：2023年Prompt Engineering → 2024年RAG → 2025年Agent → 2026年Managed Agents（托管Agent）+ MCP（Model Context Protocol）生态成熟。
- 模型上下文协议MCP由Anthropic于2024年11月开源，2025年被OpenAI、Google DeepMind、Microsoft采纳，2026年成为Agent连接工具/数据源的事实标准，主流IDE（Claude Code、Cursor、Windsurf、VS Code）全部内置。
- 成本优化成为生死线：Claude Prompt Caching降本最高90%、Batch API降本50%、模型路由（小模型兜底+大模型升级）可将大型应用月账单从$50K压到$8K。
- 评估与可观测性（Evaluation + Observability）是工程化落地的关键：LangSmith、Langfuse、Braintrust、W&B Weave构成主流工具栈，没有Eval的Agent等于裸奔。

## 核心应用场景

1. **Prompt工程与版本管理**：使用LangSmith Prompt Hub或Langfuse Prompt Management管理Prompt版本，支持A/B测试、回滚、按环境分发，团队协作不再依赖git字符串。
2. **Prompt Caching降本**：Anthropic Claude Sonnet 4.5缓存写入$3.75/M tokens、缓存读取$0.30/M tokens（10倍降价），长System Prompt场景可降本90%；Gemini 2.5 Pro隐式缓存自动生效。
3. **Function Calling / Tool Use**：Claude、GPT-5、Gemini均原生支持并行工具调用（parallel tool use），单次请求可触发5-10个工具，配合JSON Schema校验降低解析错误率从15%到<1%。
4. **RAG（检索增强生成）基础架构**：Chunking（递归分割512-1024 tokens）+ Embedding（text-embedding-3-large $0.13/M tokens 或 voyage-3 $0.06/M tokens）+ Vector DB + Re-ranking + LLM生成，典型命中率从60%优化到85%+。
5. **Embedding检索**：OpenAI text-embedding-3-large（3072维）、Voyage AI voyage-3-large（中文场景最优）、Cohere embed-v4、BGE-M3（开源中文）、Jina v3，均为2026年主流选择。
6. **Re-ranking重排序**：Cohere Rerank 3.5（$2/1000次）、Voyage rerank-2.5、Jina Reranker v2，将Top-20候选精排到Top-5，F1提升10-25%。
7. **Fine-tuning微调**：OpenAI GPT-4.1 mini微调$3/M训练tokens，推理$0.30/$1.20；Anthropic Claude Haiku 4.5微调仅企业版开放；开源模型Llama 3.3 70B用Together AI LoRA微调$0.48/M tokens。
8. **知识蒸馏（Distillation）**：OpenAI 2024年推出Distillation API，用GPT-5生成的高质量响应微调GPT-4.1 mini，成本可降10倍，准确率保留90%+。
9. **量化（Quantization）**：GGUF Q4_K_M（4-bit）适合本地部署Llama 70B只需40GB显存；AWQ/GPTQ用于生产vLLM推理；FP8在H100上吞吐提升2倍。
10. **批处理API（Batch API）**：OpenAI Batch API 50%折扣、Anthropic Message Batches 50%折扣、Gemini Batch API 50%折扣，24小时内返回，适合离线标注、评估、数据处理。
11. **结构化输出（Structured Output）**：OpenAI Structured Outputs（100% JSON Schema保证）、Anthropic Tool Use JSON模式、Gemini responseSchema、Outlines/Instructor开源库，取代脆弱的JSON.parse。
12. **长上下文处理**：Claude Sonnet 4.5支持200K原生+1M Beta、Gemini 2.5 Pro支持2M、GPT-5支持400K；长文档场景配合Prompt Caching成本可控。
13. **Agent编排（单Agent）**：Anthropic Agent SDK（2025年9月发布）、OpenAI Agents SDK、LangGraph是三大主流选择，内置循环控制、工具调用、状态管理。
14. **多Agent协作（Multi-Agent）**：CrewAI（角色扮演）、AutoGen（Microsoft，对话式）、LangGraph Supervisor模式、Anthropic子Agent模式，适合复杂任务分解。
15. **Human-in-the-loop（HITL）**：LangGraph interrupt()、Claude Agent SDK permission callbacks、Temporal工作流暂停，在高风险操作（删除、付款、发邮件）前必须人工确认。
16. **评估（Evaluation）**：LangSmith Evaluators、Braintrust自定义Scorer、Langfuse Evaluations、DeepEval开源库，包含LLM-as-Judge、正则匹配、语义相似度、RAGAS（RAG专用指标）。
17. **可观测性（Observability）**：OpenTelemetry标准+ Langfuse/LangSmith/Helicone/Arize Phoenix，追踪每次LLM调用的token、延迟、成本、trace链路。
18. **MCP Server开发**：用Anthropic mcp-python-sdk或typescript-sdk开发自定义MCP Server，暴露企业内部工具（Jira、Confluence、数据库），Claude Desktop/Cursor一键接入。
19. **模型路由（Model Routing）**：简单请求路由Haiku 4.5（$1/$5）、复杂路由Sonnet 4.5（$3/$15）、超难路由Opus 4.5（$15/$75），开源工具RouteLLM、Martian可自动决策。
20. **Guardrails安全护栏**：NeMo Guardrails（NVIDIA）、Guardrails AI、Llama Guard 3、OpenAI Moderation API，拦截提示注入、PII泄漏、有害输出。
21. **流式输出与SSE**：Vercel AI SDK、LangChain streaming、OpenAI Realtime API，首字延迟（TTFT）从3秒降到500ms，用户体验显著提升。
22. **多模态应用**：GPT-5 Vision、Claude Sonnet 4.5图像输入$3/M tokens、Gemini 2.5 Pro原生多模态（图像/视频/音频），OCR、UI自动化、视频理解场景爆发。

## 推荐工具

### 模型API（2026年4月价格）
1. **Claude Opus 4.5**：$15/M输入、$75/M输出，200K上下文，最强推理与代码能力，Agent长任务首选。
2. **Claude Sonnet 4.5**：$3/M输入、$15/M输出，性价比王者，Prompt Caching后实际成本低至$0.30/M，90%企业Agent使用。
3. **Claude Haiku 4.5**：$1/M输入、$5/M输出，延迟<1秒，分类/路由/实时场景。
4. **GPT-5**：$1.25/M输入、$10/M输出,400K上下文，OpenAI旗舰，创意写作与多模态强。
5. **GPT-5 mini**：$0.25/M输入、$2/M输出，OpenAI中端性价比款。
6. **Gemini 2.5 Pro**：$1.25/M输入（<200K）、$10/M输出，2M超长上下文，视频理解独占优势。
7. **Gemini 2.5 Flash**：$0.30/M输入、$2.5/M输出，Google性价比款，QPS限制宽松。
8. **DeepSeek V4**：¥1/M输入（缓存命中¥0.1）、¥8/M输出，国产开源MoE，中文场景与代码优秀。
9. **Qwen 3 Max（阿里通义）**：¥2.4/M输入、¥24/M输出，国产第一梯队。

### Agent框架
10. **Anthropic Agent SDK**：2025年9月发布，基于Claude Code同款技术栈，内置MCP、文件系统、子Agent、permission系统，生产级首选。
11. **LangChain/LangGraph**：最大生态（>1000集成），LangGraph提供状态机+图编排，复杂工作流首选。
12. **LlamaIndex**：RAG领域最深，LlamaParse文档解析$3/1000页，企业知识库首选。
13. **CrewAI**：角色扮演多Agent，代码简洁，原型开发快。
14. **AutoGen（Microsoft）**：对话式多Agent，学术研究友好，v0.4重写为异步。
15. **OpenAI Agents SDK**：2025年推出，轻量，Handoff机制清晰，与Responses API深度集成。

### 向量数据库
16. **Pinecone**：Serverless按用量计费（$0.33/M写入+$0.16/M读取），Starter套餐$0起步，生产级托管首选。
17. **Weaviate Cloud**：$25+/月Sandbox，支持混合检索BM25+向量，开源可自托管。
18. **Qdrant Cloud**：$0免费1GB，生产$25+，Rust写的高性能开源，私有化部署友好。
19. **Chroma**：开源免费，Python原生，本地开发与中小项目首选。
20. **Milvus/Zilliz Cloud**：$65+/月，CNCF毕业项目，大规模（>1亿向量）场景。
21. **pgvector**：PostgreSQL扩展，已有Postgres的团队零迁移成本。

### LLMOps / 可观测性
22. **LangSmith**：$39/用户/月起（Plus），LangChain原生集成，Trace+Eval+Prompt Hub一体。
23. **Langfuse**：开源免费自托管，Cloud $49/月起，OpenTelemetry兼容，欧洲合规友好。
24. **Helicone**：$20/月起（Pro），通过Proxy接入一行代码，成本分析强。
25. **Braintrust**：$249/月起（Team），Eval驱动开发，Jeremy Howard推荐。
26. **W&B Weave**：$50/月起，Weights & Biases旗下LLM可观测产品。
27. **Arize Phoenix**：开源OTel原生，自托管零成本。

### 部署 / 推理
28. **Modal**：Serverless GPU，H100 $4.19/小时按秒计费，冷启动<10秒，最适合AI工程师部署推理端点。
29. **Together AI**：Llama 3.3 70B $0.88/M tokens、Llama 4 Maverick $0.27/$0.85，微调与推理一站式。
30. **Replicate**：按秒计费，A100 $0.0014/秒，模型部署最简单，社区模型丰富。
31. **RunPod**：H100 $2.79/小时（Community Cloud最便宜），Serverless + Pods双模式。
32. **Lambda Labs**：H100 $2.99/小时（按需）、$1.89/小时（预留），科研团队最爱。
33. **Vast.ai**：社区GPU市场，RTX 4090 $0.30/小时起，极致性价比但稳定性一般。
34. **Anyscale / Ray**：分布式训练与推理，企业级Ray托管。
35. **vLLM**：开源推理引擎，PagedAttention技术吞吐提升3-5倍，自托管必备。
36. **SGLang**：性能超越vLLM的新晋开源引擎，2025年爆发。
37. **TGI（Text Generation Inference）**：HuggingFace出品，生产级Transformer推理。

### RAG / 数据处理
38. **Unstructured.io**：$0.01/页文档解析，支持PDF/Word/PPT/HTML统一JSON输出。
39. **LlamaParse**：$3/1000页（准确版），复杂PDF/表格解析最强。
40. **Firecrawl**：$19/月起，网页爬取+LLM友好Markdown输出，取代BeautifulSoup。
41. **Reducto**：企业级文档解析，金融/法律场景精度最高。
42. **Jina Reader**：免费+Pro付费，URL转Markdown一键到位。

### 评估专用
43. **RAGAS**：开源RAG评估框架，提供faithfulness、answer_relevancy、context_precision等指标。
44. **DeepEval**：开源类pytest的LLM测试框架，14种内置指标。
45. **Promptfoo**：YAML配置Prompt回归测试，CI友好。

## 落地路径（三阶段）

### 第一阶段：个人能力建设（1-2个月）
1. **掌握Prompt工程基础**：阅读Anthropic官方Prompt Engineering指南+OpenAI Cookbook，完成10个实战案例，重点练习XML标签、CoT、Few-shot、角色设定。
2. **跑通第一个RAG**：用LlamaIndex + Chroma + OpenAI Embeddings搭建本地文档问答，总预算<$5（Embedding约$0.1，查询约$1），跑通后替换为Claude Sonnet 4.5。
3. **跑通第一个Agent**：用Anthropic Agent SDK或LangGraph构建一个天气查询+日程Agent，接入2-3个Tool，部署到Modal或Vercel。
4. **接入Observability**：免费层Langfuse或LangSmith Developer层，打开Trace看每次调用的token/延迟/成本，建立"看见"的能力。

### 第二阶段：团队项目落地（2-4个月）
5. **选型决策**：Agent框架（Anthropic SDK vs LangGraph vs OpenAI Agents）、模型（Claude vs GPT vs Gemini）、向量库（Pinecone vs Qdrant vs pgvector）三选一时做POC对比，用真实数据跑Eval。
6. **建立Eval pipeline**：收集50-200条真实问答对作为Golden Set，用LangSmith/Braintrust跑回归，每次Prompt/模型/RAG变更必过Eval才能上线。
7. **成本与降本**：启用Prompt Caching（Claude场景可降90%）、模型路由（简单问题走Haiku）、Batch API（离线任务50%折扣），建立每日成本仪表盘。
8. **生产化（Production）**：加Guardrails（NeMo或Llama Guard）、HITL关键节点人工确认、Rate Limiting（避免一个用户跑满QPS）、Fallback（主模型挂了切备用）。

### 第三阶段：规模化与深化（4-12个月）
9. **微调与蒸馏**：高频场景用Distillation把Sonnet 4.5的能力蒸馏到Haiku或自有Llama 3.3 70B，成本降5-10倍；专业领域数据微调提升特定任务精度15-30%。
10. **MCP生态建设**：为团队内部工具开发MCP Server（Jira/Confluence/内部API），沉淀为企业AI基础设施；积极贡献开源MCP Server。

## 实际案例

1. **Klarna（瑞典金融科技）**：2024年Q1全量上线OpenAI驱动的AI客服，替代700个全职客服，处理2/3客服咨询（月均230万次），首次响应时间从11分钟降至2分钟，预计年节省$4000万，客户满意度不降反升。
2. **Shopify Sidekick**：2023年推出基于LLM的商户助手，2025年升级为Agent架构，接入Shopify 50+工具（订单/库存/营销/分析），英语用户留存率提升28%。
3. **Intercom Fin AI Agent**：基于Claude Sonnet构建，解决率从2023年的30%提升到2025年的54%（行业最高），按解决工单收费$0.99/次，ARR突破$1亿。
4. **Cursor（代码编辑器）**：2024-2025年从15人团队做到$1亿ARR，核心是Claude Sonnet 4.5的代码能力+自研Tab补全模型，2026年月活>100万付费用户。
5. **摩根士丹利AI @ Morgan Stanley Assistant**：基于GPT-4微调，服务1.6万名财富管理顾问，检索公司16万份研报，顾问效率提升20-30%，2024年扩展到Debrief会议纪要。
6. **阿里通义法睿**：面向法律行业的AI Agent，基于Qwen微调+司法数据库RAG，案例检索+文书生成，2025年接入50+律所，单律师效率提升40%。
7. **医疗影像AI（联影智能uAI）**：CT/MRI影像AI辅助诊断，结合LLM生成结构化报告，2025年覆盖国内2000+医院，报告生成时间从15分钟降至3分钟。
8. **Harvey AI（法律Agent）**：估值$30亿，服务Allen & Overy等顶级律所，2025年推出多Agent架构处理M&A尽职调查，单案件节省律师1000+小时。

## 常见问题与风险

1. **提示注入（Prompt Injection）**：攻击者在用户输入或文档中嵌入恶意指令，劫持Agent；防御：输入过滤、分离系统/用户Prompt、Guardrails、敏感操作HITL、Claude的XML标签隔离。
2. **幻觉（Hallucination）**：LLM编造不存在的API、引用、数据；防御：RAG降低40-60%幻觉、Function Calling强约束、Structured Output、Citation要求、Eval集回归。
3. **成本爆炸**：一次Agent运行可能触发50+次LLM调用，$10/次的Agent跑1万次就是$10万；防御：Prompt Caching、模型路由、Max Turns限制、成本熔断器、每日预算告警。
4. **延迟问题**：Agent平均10-30秒响应，用户体验差；优化：流式输出、并行Tool调用（Claude原生支持）、缓存、预热、小模型兜底。
5. **私有化部署需求**：金融/医疗/政府要求数据不出境；方案：vLLM + Llama 3.3 70B自托管（8×H100约$25/小时）、阿里百炼/火山方舟私有化、Anthropic AWS Bedrock私有部署。
6. **数据合规（GDPR/个保法）**：Embedding包含个人信息、Prompt日志存储欧洲用户数据；方案：Langfuse自托管、EU-only的OpenAI Enterprise、PII脱敏（Presidio）、DSAR流程。
7. **模型版本漂移**：OpenAI/Anthropic下架旧模型，Prompt在新模型上表现退化；防御：用model snapshot（如claude-sonnet-4-5-20250929）、每次升级跑Eval、双轨运行对比。
8. **评估困难**：开放式生成没有标准答案；方案：LLM-as-Judge（用Opus 4.5评判Sonnet输出）、人工标注Golden Set、用户反馈（thumbs up/down）、Online Eval。
9. **Agent无限循环**：Agent卡在同一Tool反复调用；防御：Max Turns=30、相同Tool连续调用>3次告警、超时终止（Temporal/LangGraph内置）。
10. **权限与安全**：Agent拥有删除/付款等高危权限；防御：最小权限原则、只读Sandbox、HITL审批、操作日志审计、敏感Tool单独Approval。
11. **团队技能断层**：传统后端工程师不懂LLM工程；方案：内部读书会（《Building LLM Apps》）、结对编程、Anthropic/OpenAI认证课程。
12. **供应商锁定**：代码紧耦合OpenAI SDK；方案：LiteLLM统一API层（支持100+模型）、抽象Provider接口、多Provider并行Eval。

## 成本分析

1. **个人研究/学习（月$50-200）**：Claude Sonnet 4.5 $50（约100万tokens）+ Pinecone Starter $0 + Modal $20 + LangSmith Developer免费层；够跑20个原型项目。
2. **独立开发者/Indie Hacker（月$300-1500）**：Claude Sonnet 4.5 $500（Prompt Caching后）+ Pinecone $70 + Langfuse Cloud $49 + Vercel/Modal $100 + 域名监控$50，做1-2个付费AI产品。
3. **初创公司种子轮（月$3K-15K）**：主力Claude/GPT $5K + Pinecone $500 + LangSmith Plus $200 + Modal/RunPod $2K + Observability $500 + Guardrails $500；团队5-10人，日活1万用户级AI应用。
4. **中型SaaS（月$30K-150K）**：混合模型$50K（Claude Opus关键路径+Sonnet主力+Haiku兜底+Llama 3自托管）+ Vector DB $3K + LLMOps $5K + 推理GPU集群$20K + 微调/蒸馏$10K；日活10万+。
5. **大厂AI团队（月$500K-10M+）**：自建GPU集群（千卡H100，折算$200万/月）+ 商用API $100万（峰值）+ 自研基础模型训练$500万+ 数据标注$50万+ 合规审计$20万；ChatGPT/Claude量级。
6. **降本三板斧效果实测**：Prompt Caching降本90%（1万token system prompt场景）、Batch API降本50%、模型路由降本60-80%（简单问题占比70%场景），三者叠加可从$100K/月降到$15K/月。
7. **微调vs RAG经济性**：<1万样本选RAG（零训练成本）、1-10万选Fine-tuning（GPT-4.1 mini微调$300一次、Llama LoRA $500-2000）、>100万选Distillation+Full Fine-tuning。
8. **自托管vs API盈亏平衡点**：Llama 3.3 70B自托管（H100×2约$6K/月）等效Sonnet 4.5约20亿tokens/月，低于此用API更划算，高于此自托管更经济。

## 学习资源

1. **官方文档与Cookbook**：Anthropic Cookbook（github.com/anthropics/anthropic-cookbook）、OpenAI Cookbook、Google Gemini Cookbook、LangChain Academy（免费）、LlamaIndex Learn。
2. **系统课程**：DeepLearning.AI《Building Applications with Vector Databases》《LangChain for LLM Application Development》《Multi AI Agent Systems with crewAI》《ChatGPT Prompt Engineering for Developers》全系列免费，Andrew Ng亲授。
3. **书籍**：《Building LLM-powered Applications》（Valentina Alto，2024）、《AI Engineering》（Chip Huyen，O'Reilly 2025年1月出版，豆瓣9.2分）、《Designing Machine Learning Systems》（Chip Huyen）。
4. **博客与Newsletter**：Simon Willison's Weblog（simonwillison.net，LLM一线观察）、Anthropic Engineering Blog、LangChain Blog、Latent Space播客+Newsletter（swyx）、The Batch（Andrew Ng）。
5. **社区与Meetup**：HuggingFace Discord、LangChain Discord、Anthropic Developer Discord、r/LocalLLaMA（开源模型社区）、国内MLSys/LLM Day、InfoQ QCon AI专场。
