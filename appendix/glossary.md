# AI 术语表

按英文字母顺序排列，涵盖基础概念、技术术语、应用术语、商业术语、安全术语与合规术语。专有名词保留英文原名。标注 ★2025-2026 的为2025年后新增或大幅演进的术语。

---

## A

### 人工智能（Artificial Intelligence，AI）
让计算机系统模拟人类智能行为的技术领域，包括感知、推理、学习和决策等能力。广义AI涵盖从规则系统到深度学习的所有方法。

### 智能体（Agent）
能够自主感知环境、制定计划并执行多步骤任务的AI系统。与单次问答的chatbot不同，Agent可以调用工具、浏览网页、写代码并循环迭代直至完成目标。代表产品：Claude Opus Agent、OpenAI Operator、Google Deep Research。

### Agent2Agent 协议（A2A Protocol）★2025-2026
Google于2025年4月发布的开放协议，允许不同厂商或不同框架构建的AI Agent直接互相通信、协作和协调，解决多智能体系统中的互操作性问题。与MCP互补：MCP解决Agent与工具的垂直连接，A2A解决Agent与Agent的水平通信。

### 通用人工智能（Artificial General Intelligence，AGI）
具备跨领域通用推理能力、能在任何智识任务上达到或超越人类水平的AI系统。目前尚未实现，各机构对其定义存在争议。OpenAI、Anthropic、DeepMind等前沿实验室将其作为长期目标。

### Agentic RAG ★2025-2026
将RAG与Agent能力结合的检索增强架构。不同于固定的"检索-生成"流程，Agentic RAG中的LLM自主规划多轮检索步骤、选择工具、反思中间结果并迭代调整策略，适合需要跨多文档推理的复杂问答场景。

### 应用程序编程接口（Application Programming Interface，API）
软件系统之间交互的标准接口。调用AI模型的API时，开发者发送请求（含Prompt和参数），服务端返回模型输出，无需在本地运行模型。

### 注意力机制（Attention Mechanism）
Transformer架构的核心组件，让模型在处理每个词时动态权衡上下文中其他词的重要程度。自注意力（Self-Attention）使模型能捕捉长距离依赖关系。

### AutoGen ★2025-2026
微软研究院开源的多智能体对话框架，通过结构化的Agent对话模式（双Agent对话、群聊、嵌套对话）协同完成任务。适合需要复杂审计追踪和人在环路（Human-in-the-loop）控制的场景。

### 自回归生成（Autoregressive Generation）
大语言模型逐Token预测下一个词的生成方式。每次生成的Token都会被追加到上下文中，作为预测下一个Token的输入，直到达到终止条件。

---

## B

### 基础模型（Base Model / Foundation Model）
在大规模语料上预训练、尚未针对特定任务微调的原始模型。具备广泛的语言理解能力，但不一定遵循指令，通常需要进一步对齐训练才能投入应用。GPT-4、Claude 3、Llama 3等均属此类。

### 批量推理（Batch Inference）
将多个请求打包为一批同时处理的推理方式，相比逐条处理可降低单条成本，适合离线处理大量数据的场景。部分提供商提供异步批量API，价格通常为实时推理的50%。

### 基准测试（Benchmark）
用于评估模型能力的标准化测试集。常见基准包括MMLU（知识广度）、HumanEval（代码能力）、MATH（数学推理）、GPQA（研究生级别科学问答）等。基准分数仅供参考，不代表实际使用体验，且存在数据污染风险。

### 双向编码器（Bidirectional Encoder）
同时利用词语左右两侧上下文进行编码的模型结构，BERT是典型代表。适合文本分类、语义匹配等理解任务，而非生成任务。

---

## C

### 链式思考（Chain-of-Thought，CoT）
通过在Prompt中要求模型"一步步思考"，引导模型输出推理过程而非直接给出答案，从而提升复杂推理任务的准确率。2022年由Google Brain提出，已成为推理类模型的标配训练目标。

### Computer Use ★2025-2026
让AI模型直接操控计算机图形界面（截图、点击、键盘输入）完成任务的能力。Anthropic于2024年10月发布Claude Computer Use测试版，可操作浏览器和桌面软件，代表Agent从API调用向GUI操控的演进。

### 宪法AI（Constitutional AI，CAI）★2025-2026
Anthropic提出的AI对齐方法，通过预设一套原则（"宪法"），让模型自我批评并修订输出，再结合RLAIF进行强化学习，是Claude系列模型安全训练的核心方法之一。

### 上下文窗口（Context Window）
模型单次处理时能"看到"的最大Token数量，同时包含输入与输出。GPT-4o上下文窗口为128K tokens，Claude 3.5支持200K tokens，Gemini 1.5 Pro支持100万tokens。窗口越大，成本越高。

### CrewAI ★2025-2026
开源多智能体框架，将Agent协作建模为"船员"（Crew）模式，每个Agent具有明确的角色、背景故事和目标，适合结构化任务分工场景。相较AutoGen，CrewAI在结构化工作流上速度更快、Token消耗更少。

### 副驾驶（Copilot）
嵌入现有工作流程、辅助人类完成任务的AI助手形态。GitHub Copilot是最典型的代码补全产品，Microsoft 365 Copilot面向办公场景，二者均基于OpenAI模型构建。

### 语料库（Corpus）
用于训练或评估模型的大规模文本数据集合。预训练语料的规模、多样性和质量对模型能力有决定性影响。

---

## D

### 数据脱敏（Data Desensitization）
在将数据传入AI系统前，对姓名、手机号、身份证号等敏感信息进行遮蔽、替换或加密处理，防止隐私泄露。在金融、医疗场景中是合规基本要求。

### Deep Research ★2025-2026
由OpenAI、Google、Perplexity等多家厂商于2025年推出的深度研究Agent产品类别。自主执行多轮网络搜索、阅读文献、综合分析并输出带引用的研究报告，单次任务可持续数分钟至数十分钟。

### 直接偏好优化（Direct Preference Optimization，DPO）★2025-2026
一种替代RLHF的模型对齐方法，直接从人类偏好数据对LLM进行微调，无需显式训练奖励模型，训练流程更简单稳定。2023年由斯坦福提出，2024-2025年在开源模型训练中广泛采用。

### 知识蒸馏（Distillation）★2025-2026
用大型"教师"模型的输出来训练小型"学生"模型，将大模型的能力迁移到更小、更高效的模型中。DeepSeek R1-Distill系列、Phi-4等均采用蒸馏方式获得超越参数规模的推理能力。

### 扩散模型（Diffusion Model）
通过逐步向图像添加噪声（正向扩散）再学习逐步去噪（反向扩散）的生成模型。Stable Diffusion、DALL-E 3、Sora（视频生成）等均基于此原理的变体。

### 部署（Deployment）
将训练完成的模型封装为可供用户或系统调用的服务的过程，包括模型量化、推理框架选择、API封装、负载均衡等工程环节。

---

## E

### Embedding（向量嵌入）
将文本、图像等内容映射为高维数值向量的技术。语义相近的内容在向量空间中距离更近，是语义搜索和RAG系统的基础。常用模型包括OpenAI text-embedding-3、Cohere Embed等。

### Extended Thinking（扩展思考）★2025-2026
让模型在生成最终回答前进行更长时间内部推理的机制，用户可设置"推理预算"（thinking budget）。Anthropic Claude 3.7 Sonnet、Google Gemini 2.5 Pro均支持此功能，适合数学、编程、逻辑推理等复杂任务。

### 专家混合模型（Mixture of Experts，MoE）
将模型分为多个"专家"子网络，每次推理只激活其中部分专家的架构。Mixtral 8x7B、GPT-4（据传）、DeepSeek-V2均采用此架构，在保持大参数量（提升能力上限）的同时降低单次推理计算量。

---

## F

### 联邦学习（Federated Learning）
在不将数据集中上传至服务器的前提下，各参与方在本地训练模型、只上传梯度更新的分布式学习方式。适用于医疗、金融等数据隐私敏感场景。

### 微调（Fine-tuning）
在预训练基础模型上，用特定领域数据继续训练以适配特定任务的过程。全量微调（Full Fine-tuning）更新所有参数，LoRA等方法只更新少量适配参数（参数量通常不到原模型1%），大幅降低微调成本。

### 前沿模型（Frontier Model）★2025-2026
当前技术边界上能力最强的AI模型，代表各维度性能的最高水平。通常指GPT-4o、Claude 3.7、Gemini 2.5 Pro、Llama 4等顶级模型。欧盟AI法案和美国行政令均对Frontier Model提出专项监管要求。

---

## G

### 生成式AI（Generative AI，GenAI）
能够生成新内容（文本、图像、视频、音频、代码等）的AI技术总称。与判别式AI（只做分类/预测）相对，以大语言模型和扩散模型为代表。

### GraphRAG ★2025-2026
微软研究院提出的图增强检索方法，将文档语料转化为实体关系图和社区摘要，通过图结构检索回答需要跨文档全局理解的问题。相较普通RAG，在主题分析和关系推理类查询上表现更优。

### 幻觉（Hallucination）
模型生成看似合理但实际错误或无中生有内容的现象。例如捏造不存在的论文引用、虚构历史事件细节。幻觉是当前大模型最主要的可靠性挑战之一，RAG和工具调用是主要缓解手段。

### 护栏（Guardrail）
对模型输出进行安全过滤、内容审核或行为约束的机制，防止模型生成有害、违规或不符合品牌规范的内容。可在模型层或应用层实现，NeMo Guardrails、Llama Guard等是常见框架。

---

## H

### 人类反馈强化学习（Reinforcement Learning from Human Feedback，RLHF）
通过收集人类对模型输出的偏好评分，训练奖励模型，再用强化学习优化语言模型使其输出更符合人类期望的对齐方法。ChatGPT的成功很大程度上依赖此技术，现逐步被DPO、RLAIF等方法补充替代。

### Human-in-the-loop（人在环路）
在AI自动化流程中保留人工审核或干预节点的设计模式，确保高风险决策有人工把关。是企业AI合规部署的常见要求。

---

## I

### 推理（Inference）
使用训练完成的模型对新输入生成预测或输出的过程，与"训练"相对。推理成本主要由输入输出Token数量和模型规模决定。

### 推理成本（Inference Cost）
运行模型生成一次输出所需的计算资源费用，通常以"每百万Token价格"计量。2024-2025年推理成本大幅下降，GPT-4级别能力的模型价格降至早期约1%。

### 推理加速（Inference Acceleration）★2025-2026
通过量化、批处理优化、KV缓存复用、投机解码（Speculative Decoding）等技术降低模型推理延迟和成本的工程方法集合。vLLM、TensorRT-LLM是主流开源框架。

### 上下文学习（In-Context Learning，ICL）
不更新模型参数，仅通过在Prompt中提供示例（Few-shot）或指令（Zero-shot）来引导模型完成新任务的方式。

### 指令微调（Instruction Tuning）
使用"指令-回答"对格式的数据对基础模型进行微调，使模型学会遵循用户指令。是将基础模型转化为对话助手的关键步骤，代表数据集包括Alpaca、FLAN等。

---

## J

### 越狱（Jailbreak）★2025-2026
攻击者通过精心设计的Prompt（如角色扮演、逻辑陷阱、编码绕过）使模型无视安全训练约束、生成本应被拒绝内容的攻击手法。OWASP 2025年AI安全Top 10中位列前三。角色扮演类攻击成功率可达89.6%。

### JSON模式（JSON Mode）
让模型强制以合法JSON格式输出结果的功能，便于下游程序直接解析，减少因格式不规范导致的解析错误。

---

## K

### 知识图谱（Knowledge Graph）
以实体为节点、关系为边的结构化知识库，可与大模型结合以提供精确的事实性知识，弥补模型幻觉的不足。GraphRAG的底层数据结构即为知识图谱。

### KV缓存（KV Cache）
推理过程中缓存注意力层Key-Value矩阵计算结果的优化技术，避免重复计算历史Token，显著降低长上下文推理的延迟和成本。Prompt缓存（Prompt Caching）是其在API层的应用形态。

---

## L

### 延迟（Latency）
从发送请求到收到第一个Token输出的时间（首Token延迟，TTFT），直接影响用户体验。实时对话场景对延迟要求高，批处理场景可适当放宽。

### 大语言模型（Large Language Model，LLM）
基于Transformer架构、在海量文本上预训练的大规模语言模型，参数量通常在数十亿到数万亿之间。GPT-4、Claude、Gemini、Llama等均属此类。

### LoRA（Low-Rank Adaptation）
一种参数高效的微调方法，通过在原始权重矩阵旁引入低秩分解矩阵来学习任务适配，只训练少量新增参数（通常不到原模型的1%），大幅降低微调成本和显存占用。

---

## M

### 模型即服务（Model as a Service，MaaS）
通过API将AI模型能力以服务形式对外提供的商业模式，用户按调用量付费，无需承担模型训练和部署的基础设施成本。

### 模型卡（Model Card）★2025-2026
记录AI模型基本信息的标准化文档，包含模型用途、局限性、训练数据集、评估结果和伦理考量。欧盟AI法案要求高风险AI系统提供符合标准的模型文档，模型卡是主要实现形式之一。谷歌2018年提出该概念，目前已成为行业惯例。

### 模型上下文协议（Model Context Protocol，MCP）★2025-2026
Anthropic于2024年11月发布的开放协议，标准化AI模型与外部工具、数据源之间的连接方式。类比"AI领域的USB-C接口"，开发者构建一次MCP Server即可被所有兼容模型使用，避免重复集成。2025年已被OpenAI、Google等主流厂商采纳。

### MCP Server ★2025-2026
实现MCP协议的服务端程序，将特定工具或数据源（如数据库、文件系统、外部API）封装为标准接口供AI模型调用。社区已有数百个开源MCP Server，覆盖GitHub、Slack、Postgres等常用服务。

### 模型中毒（Model Poisoning）★2025-2026
通过在训练数据或微调数据中注入恶意样本，使模型学习到后门行为或偏见的攻击手法。与数据投毒（Data Poisoning）密切相关，是供应链安全的重要威胁。

### 多模态（Multimodal）
能够同时处理多种类型输入（文本、图像、音频、视频等）的AI模型。GPT-4o、Gemini 2.5 Pro、Claude 3.5 Sonnet等均支持多模态输入，是2024-2025年主流模型的标配能力。

### 多智能体系统（Multi-Agent System）
由多个AI Agent协作完成复杂任务的系统架构，不同Agent可分工负责规划、执行、验证等不同角色。CrewAI、AutoGen、LangGraph是主流框架。

---

## N

### 自然语言处理（Natural Language Processing，NLP）
使计算机理解、生成和处理人类语言的AI子领域。大语言模型的出现使NLP能力大幅跃升，许多传统NLP任务已被通用大模型替代。

### 神经网络（Neural Network）
受生物神经元启发，由大量相互连接的节点（神经元）按层次组织而成的计算模型。深度神经网络是当前AI技术的主流基础架构。

---

## O

### 编排（Orchestration）
在多智能体或多工具系统中，协调各组件按正确顺序执行、传递信息、处理异常的控制逻辑。LangChain、LlamaIndex、AutoGen等框架提供编排能力。

### Operator（运营者）★2025-2026
OpenAI提出的概念，指通过API接入AI能力并构建面向终端用户产品的企业或开发者，区别于最终用户（User）和模型提供商（Provider）。在OpenAI使用政策体系中，Operator对其部署的AI行为承担主要责任。

### 过拟合（Overfitting）
模型在训练数据上表现极好，但在新数据上泛化能力差的问题，通常因训练数据量不足或模型过于复杂所致。

---

## P

### 参数（Parameter）
神经网络中通过训练学习得到的权重数值。参数量（如"70B"表示700亿参数）是衡量模型规模的常用指标，但不完全等同于能力强弱（SLM通过蒸馏可超越更大规模模型）。

### 提示词（Prompt）
用户或系统发送给模型的输入文本，包含指令、背景信息、示例等内容。Prompt的质量直接影响模型输出的质量。

### 提示工程（Prompt Engineering）
系统性地设计和优化Prompt以提升模型输出质量的方法论，包括角色设定、少样本示例、思维链、结构化输出约束等技巧。

### 提示注入（Prompt Injection）★2025-2026
攻击者通过在输入中嵌入恶意指令，试图覆盖系统Prompt或劫持模型行为的安全威胁。连续两年位列OWASP LLM安全Top 10第一位（2024、2025）。间接提示注入（Indirect Prompt Injection）通过外部文档、网页等间接渠道注入，危险性更高。

---

## Q

### 量化（Quantization）
将模型权重从高精度浮点数（如FP32、BF16）压缩为低精度格式（如INT8、INT4）以减小模型体积、降低显存占用和推理成本的技术。通常会带来轻微精度损失，GPTQ、AWQ是常用量化方法。

---

## R

### 检索增强生成（Retrieval-Augmented Generation，RAG）
将外部知识库检索结果注入Prompt，让模型基于检索到的相关文档生成回答的技术架构。有效缓解幻觉问题，使模型能访问训练截止日期之后的知识。向量数据库是RAG的核心基础设施。

### AI反馈强化学习（Reinforcement Learning from AI Feedback，RLAIF）★2025-2026
用AI模型替代人工标注者提供偏好反馈的对齐训练方法，大幅降低数据收集成本。Constitutional AI是RLAIF的具体实现形式之一，Google在PaLM 2等模型中也大量采用。

### 强化学习（Reinforcement Learning，RL）
智能体通过与环境交互、根据奖励信号不断调整策略以最大化长期收益的机器学习范式。在大模型对齐（RLHF）和推理能力训练（如DeepSeek R1的GRPO方法）中有重要应用。

### 推理努力（Reasoning Effort）★2025-2026
用于控制推理模型（Reasoning Model）在生成回答前投入多少计算资源进行内部思考的参数。OpenAI o系列模型支持low/medium/high三档，高努力级别效果更好但延迟更高、成本更贵。

### 推理模型（Reasoning Model）★2025-2026
专门针对复杂逻辑推理任务优化的大语言模型，通过扩展思维链（Chain-of-Thought）训练和测试时计算扩展（Test-Time Compute Scaling）提升推理能力。代表模型：OpenAI o1/o3、DeepSeek R1、Google Gemini 2.5 Pro（Thinking模式）。

### AI红队（Red Team）★2025-2026
通过模拟攻击者视角系统性测试AI模型安全漏洞（提示注入、越狱、有害内容生成等）的评估方法。微软PyRIT、OpenAI红队、Anthropic安全团队均有专业红队体系。2025年成为企业AI部署前的合规标准流程。

### 机器人流程自动化（Robotic Process Automation，RPA）
通过软件机器人模拟人工操作界面（鼠标点击、键盘输入）来自动化重复性业务流程的技术。与AI结合后可处理更复杂的非结构化任务，AI Agent正在逐步扩展并替代传统RPA场景。

---

## S

### 系统卡（System Card）★2025-2026
比模型卡更全面的AI系统文档，描述系统整体设计、安全评估、已知风险及缓解措施。OpenAI发布GPT-4、DALL-E 3等模型时附带System Card，Anthropic的Model Card扮演类似角色，是透明度披露的重要形式。

### 小语言模型（Small Language Model，SLM）★2025-2026
参数量较小（通常1B-13B）、针对特定任务优化、可在边缘设备或本地部署运行的语言模型。代表产品：Microsoft Phi-4（14B）、Google Gemma 3、Meta Llama 3.2（1B/3B）。通过蒸馏和针对性训练，SLM在垂直场景中可媲美大模型效果。

### 软件即服务（Software as a Service，SaaS）
通过互联网交付软件的商业模式，用户订阅使用、无需本地安装。大多数AI工具产品以SaaS形式提供，如ChatGPT、Midjourney、Notion AI。

### 语义搜索（Semantic Search）
基于向量相似度而非关键词匹配进行搜索的技术，能理解查询意图并找到语义相关但措辞不同的结果。

### 投机解码（Speculative Decoding）★2025-2026
用小型草稿模型（Draft Model）预生成多个Token，再由大模型并行验证，从而在不降低输出质量的前提下提升推理吞吐量的技术。TensorRT-LLM、vLLM均已集成此优化。

### 系统提示词（System Prompt）
在对话开始前由应用开发者设置的背景指令，用于定义AI助手的角色、行为规范和知识边界，对用户通常不可见。

### 流式输出（Streaming）
模型逐Token实时推送输出而非等全文生成完毕再返回的响应方式，让用户感受到"打字机效果"，改善等待体验。

---

## T

### TensorRT-LLM ★2025-2026
NVIDIA开源的LLM推理优化库，深度适配NVIDIA GPU硬件，提供自定义注意力内核、流式批处理、FP8量化、投机解码等优化。在H100上处理64并发请求时峰值吞吐可超10,000 tokens/s，适合追求极致性能的企业部署。

### 温度（Temperature）
控制模型输出随机性的参数，取值范围通常为0到2。Temperature趋近0时输出更确定、保守；趋近2时输出更随机、有创意。写代码时建议用低Temperature，创意写作可用高Temperature。

### 思考模式（Thinking Mode）★2025-2026
让模型在生成最终回答前进行显式内部推理（"思考"）的运行模式。Claude 3.7 Sonnet、Gemini 2.5 Pro等支持可开关的思考模式，开启后模型会输出思考过程（部分可见），复杂推理准确率显著提升。

### Token
模型处理文本的基本单位，介于字符和词之间。中文约1.5-2个字符对应1个Token，英文约4个字符对应1个Token。模型的计费和上下文窗口均以Token为单位。

### 工具调用（Tool Calling / Function Calling）
模型在生成文本中途调用外部函数或API（如搜索引擎、计算器、数据库查询）获取信息再继续生成的能力，是构建Agent的核心能力。MCP协议将工具调用标准化为可互操作的接口。

### Transformer
2017年Google提出的神经网络架构，以自注意力机制为核心。几乎所有现代大语言模型（GPT、Claude、Gemini等）均基于此架构或其变体。

### 透明度说明（Transparency Note）★2025-2026
微软为其Azure AI服务发布的文档格式，说明AI系统的能力、局限性、适用场景和负责任使用指南。欧盟AI法案对高风险AI系统的透明度披露要求推动此类文档成为合规标配。

### 训练成本（Training Cost）
从零开始或继续训练模型所需的计算资源费用。训练GPT-4规模的模型成本据估计超过1亿美元，是AI领域的主要资本壁垒之一。

---

## U

### 非结构化数据（Unstructured Data）
没有预定义格式的数据，如自然语言文本、图片、视频、PDF文档等，占企业数据总量的80%以上。大模型的核心价值之一是处理此类数据。

---

## V

### 向量数据库（Vector Database）
专为存储和检索高维向量（Embedding）设计的数据库，支持近似最近邻（ANN）搜索。Pinecone、Weaviate、Milvus、Chroma是常见选项，是RAG系统的重要基础设施。

### vLLM ★2025-2026
伯克利大学开源的高性能LLM推理框架，通过PagedAttention技术大幅提升KV缓存利用率，实现比原生HuggingFace高14-24倍的吞吐量。因灵活性强、与HuggingFace生态兼容，成为开源模型部署的事实标准之一。

### 视觉语言模型（Vision Language Model，VLM）
能够同时理解图像和文本输入的多模态模型。可完成图像描述、视觉问答、文档解析等任务。GPT-4o Vision、Claude 3系列、Gemini系列均属此类。

---

## W

### 工作流自动化（Workflow Automation）
将涉及多个步骤、多个系统的业务流程自动化执行的技术实践。AI工作流自动化在RPA的基础上增加了自然语言理解和智能决策能力。n8n、Zapier、Dify是常见平台。

### 世界模型（World Model）★2025-2026
能够在内部建立对物理或虚拟世界的结构化表示、支持预测和规划的AI模型。与纯语言模型不同，世界模型具备因果推理和模拟未来状态的能力。Waymo、特斯拉自动驾驶系统及游戏AI（如SIMA）是代表应用，被视为通向AGI的重要路径之一。

---

## Z

### 零样本学习（Zero-shot Learning）
不提供任何示例，仅通过自然语言描述任务即可让模型完成该任务的能力。是衡量大模型泛化能力的重要指标。

### 零知识证明（Zero-Knowledge Proof）
密码学技术，允许一方在不透露具体信息的前提下向另一方证明某陈述为真。在AI数据隐私保护场景中有潜在应用价值，但目前实际落地案例有限。

---

## 附：合规与治理术语

### 欧盟AI法案（EU AI Act）★2025-2026
2024年8月正式生效的欧盟AI综合监管法规，按风险等级（不可接受/高风险/有限风险/最低风险）对AI系统分类管理。通用目的AI（GPAI）相关条款于2025年8月生效。对基础模型提供商设定透明度、技术文档、版权合规等义务，违规最高罚款为全球营业额的7%。

### 通用目的AI（General-Purpose AI，GPAI）★2025-2026
欧盟AI法案定义的术语，指能在广泛场景下执行多种任务的AI模型（如GPT-4、Claude 3、Gemini等）。区别于专用AI系统，GPAI提供商须承担额外的透明度和安全义务。

### AI安全（AI Safety）★2025-2026
研究如何确保AI系统行为符合人类意图、避免产生有害后果的跨学科领域。包括对齐（Alignment）、可解释性（Interpretability）、鲁棒性（Robustness）和滥用防范等子方向。Anthropic、DeepMind Safety团队、OpenAI Safety团队是主要研究机构。

---

*本术语表收录110+术语，涵盖基础概念、技术术语、应用术语、商业术语、安全术语和合规术语六大类别。标注 ★2025-2026 的为2025年后新增或大幅演进的概念，共计40+条。最后更新：2026年4月。*
