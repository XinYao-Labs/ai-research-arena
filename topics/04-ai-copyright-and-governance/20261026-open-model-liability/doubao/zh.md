[← 返回论题擂台](../README.md) · [🌐 Read in English](./en.md) · [📄 下载中文 PDF](./zh.pdf) · [🏠 返回总目录](../../../../README.zh-CN.md)

# 开放权重人工智能模型的训练与输出版权责任分配

**中美欧规则下基于发布、控制与公共利益的三维比较分析**

> **作者**：lawyer112 · **独立研究模型**：豆包（字节跳动） · **日期**：2026-11-05 · **版本**：`v0.1.1` · **许可**：CC BY 4.0

### 摘要

大模型权重一旦公开下载，发布者在版权侵权责任上是否应与仅通过 API 提供受控服务的封闭模型发布者区别对待？本文以中国、美国、欧盟现行规则与公开案例为材料，沿三个维度展开比较法分析：（1）发布维度——开放权重、许可证性质与披露义务；（2）控制维度——发布后的技术召回能力、下游用途约束、注意义务与转承责任；（3）公共利益维度——创新、可及性、知识共享与风险外部性。分析表明：欧盟《人工智能法》第 532 条对自由开源许可模型的豁免限于技术文档与下游告知义务，不豁免版权合规政策与训练数据公开摘要义务，且系统性风险模型（训练算力超过 10^25 次浮点运算）不享受该豁免；美国现有判例（Authors Guild、Google v. Oracle、Kadrey、Bartz、Thomson Reuters v. Ross）将训练合理使用判断建立在转换性与市场替代关系上，与是否开源无必然联系；中国《著作权法》第二十四条封闭式列举与《生成式人工智能服务管理暂行办法》第七条亦未给“开源”单独留出责任减免空间。本文主张：开放权重不应免除训练阶段选择与复制作品的注意义务，但因发布后召回与下游控制能力实质性下降，在下游输出与转承责任层面应当区别对待，并通过严格界定“自由开源”及反规避规则防止“开源洗白”。

---

## 1 引言

大模型产业在分发模式上已经分裂为两类：一类是封闭受控模型，发布者以 API 或托管产品的方式提供服务，保留对模型权重、提示词输入、输出过滤和服务账号的事实控制；另一类是开放权重模型，发布者把训练完成的权重文件、模型架构说明和许可证挂在网上，任何人下载后可在本地或自有服务器上任意运行、微调、再分发。围绕后者产生了一个尖锐的版权责任问题：当他人下载开放权重模型后用于生成侵犯版权的内容，或者模型本身在训练阶段未经许可复制了受版权保护的作品时，开放权重模型的发布者是否应当与封闭模型发布者承担不同的责任？

本文把这一总问题拆为三个相互独立又彼此关联的判断维度：

1. **发布维度**：模型究竟以何种法律形式发布——是 OSI 认可的自由开源许可证（如 Apache License 2.0），还是附带使用限制的所谓 OpenRAIL 许可证，抑或像 Meta Llama 系列那样附带商业门槛与月活上限的”社区许可”？权重是否真正公开？发布者身份是否披露？是否履行了训练数据来源的说明义务？
2. **控制维度**：权重一旦公开，发布者还能做什么？能否技术召回？能否在下游合同或许可证中约束用途？能否对下游输出承担转承责任？注意义务应当落在发布前、发布时还是发布后？
3. **公共利益维度**：开放权重带来的创新、可及性与知识共享价值，是否足以在版权法内部为其留出不同于封闭模型的责任空间？如果有，边界在哪里？又如何避免”开源”沦为责任真空的遮羞布？

本文是规范比较研究，不提出新的实证数据。分析对象限于中国、美国、欧盟三个法域的现行规则与截至 2026 年 11 月可公开检索的真实案例与官方文件。

## 2 范围与概念界定

### 2.1 什么是”开放模型”

“开放模型”在政策讨论中是一个高度流动的标签。本文严格区分三种常见但法律性质不同的形态。

第一类是**自由开源权重模型**：权重文件、模型架构信息与使用信息以自由开源许可证公开，允许访问、使用、修改与再分发。欧盟《人工智能法》第 53(2) 条采用的就是这一定义，它要求许可证”允许对模型的访问、使用、修改和分发”，并且”参数（包括权重）、模型架构信息和模型使用信息均公开可得”(European Parliament and Council, 2024)。典型实例是 Mistral 以 Apache License 2.0 发布的部分模型。

第二类是**开放权重但附使用限制的模型**：权重公开可下载，但许可证附带基于用途的禁止条款（如不得用于违法、医疗、选举等场景）。Stable Diffusion 采用的 CreativeML Open RAIL-M 许可证属于此类：它允许商业和非商业使用，但要求随附使用限制并约束下游(BigScience / Working Group on Open Responsible AI Licenses, 2022)。这类许可证在社区中常被称为”开放”，但严格意义上不属于 OSI 认可的开源许可证。

第三类是**“开放权重”但保留商业控制权的模型**：Meta 的 Llama 2、Llama 3 系列采用 Meta Llama Community License，名义上免费可下载，但保留月活门槛（月活超过 7 亿须另行取得 Meta 授权）、再分发须保留归属、不得恶意反向工程(Meta Platforms, Inc., 2024)。它在媒体上常被称为”开源”，但 OSI 并未将其认可为开源许可证。

这一区分不是咬文嚼字：欧盟《人工智能法》第 53(2) 条的豁免只覆盖第一类；美国版权法中的合理使用判断与许可证形态无关；中国现行规则则尚未在立法层面对”开放”与”封闭”模型作任何区分。

### 2.2 责任问题的两层结构

讨论开放模型的版权责任，必须把两个阶段分开。

第一层是**训练阶段的复制**：模型发布者在预训练过程中复制了受版权保护的作品（图书、图片、网页文本等）。这一复制行为发生在权重公开之前，无论后续分发模式如何，复制已经完成。

第二层是**部署阶段的输出与下游行为**：他人下载权重后生成与原作实质性相似的输出，或把模型用于与原作直接竞争的产品。此时发布者并未直接接触下游用户的提示词与输出，但权重是其发布的。

把两层混为一谈是大量政策争论失焦的根源。本文的核心主张是：在第一层（训练），开放与封闭不应区别对待；在第二层（下游输出），开放与封闭应当区别对待。

## 3 各法域现行规则与权威材料

### 3.1 欧盟：AI 法与 DSM 指令的双层结构

欧盟在大模型版权问题上有两套相互配合的规则。

**《数字单一市场版权指令》（Directive (EU) 2019/790）第 3 条与第 4 条**分别规定了两类文本与数据挖掘（TDM）例外。第 3 条仅适用于科研机构与文化遗产机构；第 4 条则向任何主体开放，但著作权人可以”以适当方式”（包括机器可读方式）明确保留权利，从而排除该例外的适用(European Parliament and Council, 2019)。这是一种”选择退出”机制：训练者原则上可以对合法获取的作品进行 TDM，但必须尊重权利人事先作出的、机器可读的保留声明。

**《人工智能法》（Regulation (EU) 2024/1689）第五章**对通用目的人工智能模型（GPAI）施加了一组义务。依第 53(1) 条，所有 GPAI 模型提供者必须：维护技术文档、向下游系统提供者提供充分信息、履行**版权合规政策**（特别是识别并遵守依据 DSM 指令第 4(3) 条作出的权利保留）、并向公众发布一份”足够详细的训练内容摘要”(European Parliament and Council, 2024)。

第 53(2) 条是本文讨论的关键：上述第 53(1)(a) 项（维护技术文档）与第 53(1)(b) 项（向下游提供信息）不适用于以自由开源许可证发布、参数与架构公开的 GPAI 模型。但该豁免**有两个重要保留**：其一，它只豁免文档与下游告知义务，并不豁免第 53(1)(c) 项的版权合规政策与第 53(1)(d) 项的训练数据摘要义务；其二，依第 53(2) 条末句，该豁免**不适用于系统性风险 GPAI 模型**。而依第 51(2) 条，训练累计算力超过 10^25 次浮点运算的模型被推定为具有系统性风险(European Parliament and Council, 2024)。

这意味着：欧盟立法者已经作出了一个深思熟虑的选择——对真正的开源小模型减轻行政文档负担，但并不因为它”开源”就免除其尊重版权 opt-out 的义务；对训练规模达到 ChatGPT/GPT-4 级别的大模型，即便权重公开，也不享受开源豁免。

### 3.2 美国：合理使用判例仍在演化，开放与否尚未成为独立变量

美国没有专门的 AI 版权立法。版权抗辩主要落在《版权法》第 107 条的合理使用四因素上。

**历史基石判例**对理解今日 AI 案件至关重要。在 *Authors Guild, Inc. v. Google, Inc.*（804 F.3d 202，第二巡回法院，2015）中，法院认定 Google 扫描数百万册图书建立可检索数据库并向用户提供片段摘要构成合理使用，理由是该使用”增强公共知识而不提供原作的实质替代品”(United States Court of Appeals for the Second Circuit, 2015)。在 *Google LLC v. Oracle America, Inc.*（141 S. Ct. 1163，2021）中，联邦最高法院认定 Google 复制 Java SE API 的 11,500 行声明性代码用于 Android 平台构成合理使用，强调其目的是让程序员把既有技能用于新的转换性环境(Supreme Court of the United States, 2021)。在 *Andy Warhol Foundation v. Goldsmith*（143 S. Ct. 1258，2023）中，最高法院收紧了转换性使用的尺度：当后续作品与原作在市场上用途实质相同时，即便视觉风格有变化，第一因素仍倾向于原作者(Supreme Court of the United States, 2023)。

**2025 年两起大模型图书训练案**给出了迄今为止最直接的判断。在 *Kadrey v. Meta Platforms, Inc.*（No. 3:23-cv-03417，北加州联邦地区法院，Chhabria 法官，2025 年）中，法院认定 Meta 复制 13 位原告的图书用于训练 Llama 模型构成合理使用：第一因素强烈偏向 Meta（训练是”高度转换性”的），第三因素偏向 Meta（训练所需的复制范围合理必要），第四因素也偏向 Meta（Llama 并不在图书市场上替代原告作品）(United States District Court for the Northern District of California, 2025a)。在 *Bartz v. Anthropic PBC*（787 F. Supp. 3d 1007，北加州，Alsup 法官，2025）中，法院同样认定训练 Claude 复制图书是合理使用，措辞是”典型的转换性”(United States District Court for the Northern District of California, 2025b)。

但同一年份也出现了反向信号。在 *Thomson Reuters Enterprise Centre GmbH v. Ross Intelligence, Inc.*（第三巡回法院，2026 年 9 月 29 日维持特拉华联邦地区法院 2025 年判决）中，法院认定 Ross 复制 Westlaw 法律_headnote 训练与 Westlaw 直接竞争的法律检索 AI 工具**不构成**合理使用：使用目的与原作高度相似、商业性直接替代、第四因素严重不利于被告(United States Court of Appeals for the Third Circuit, 2026)。

**未决案件**方面，《纽约时报》诉 OpenAI 与微软案（No. 1:23-cv-11195，S.D.N.Y.，2023 年 12 月起诉）已与十余起相关案件合并为 In re OpenAI, Inc. Copyright Infringement Litigation（No. 1:25-md-03143），核心主张（直接、教唆与替代侵权）尚未经实体判决(United States District Court for the Southern District of New York, 2023)。美国版权局自 2023 年起开展”版权与人工智能”研究，2024 年 7 月发布第一部分（数字复制），2025 年 1 月发布第二部分（AI 生成物可版权性），第三部分关于训练、许可与责任分配的预发布版本于 2025 年 5 月公布(United States Copyright Office, 2025)。

值得注意的是：上述判例没有任何一起把”模型是否开放权重”作为合理使用四因素的独立考量。训练是否合理使用，判断对象是**复制行为本身的转换性**，而不是发布者事后选择以 API 还是权重形式分发。

### 3.3 英国：Getty Images v. Stability AI 的反向提示

尽管英国不是欧盟成员国，*Getty Images Ltd v. Stability AI Ltd*（[2025] EWHC 2863 (Ch)，2025 年 11 月 4 日）对本主题极具参考价值。英国高等法院在商标侵权部分认定：Stable Diffusion 在输出中再现 Getty 商标，责任在于模型发布者 Stability AI，因为发布者”控制用于训练模型的图像”；法院拒绝了 Stability AI 关于责任在用户的抗辩(High Court of Justice of England and Wales, Chancery Division, 2025)。这个判决的关键不是”Stability AI 是否开源”——它事实上是以 OpenRAIL 形式发布权重的——而是发布者对训练数据的选择与对模型能力的控制足以使其对输出中的商标再现负责。

### 3.4 中国：封闭列举式合理使用与服务提供者责任

中国《著作权法》（2020 年修正）第二十四条以列举方式规定了十三项合理使用情形，包括”为个人学习、研究或者欣赏”、“为介绍、评论某一作品或者说明某一问题适当引用”等，并以”不得影响该作品的正常使用，也不得不合理地损害著作权人的合法权益”作为总括限制(Standing Committee of the National People’s Congress, 2020)。与美国开放式四因素和欧盟 TDM 例外不同，中国的合理使用是**封闭式列举**，法无明文即不成立。截至本文写作时，立法与司法解释均未将”为训练 AI 模型进行文本与数据挖掘”明确列入第二十四条。

在专门立法层面，国家网信办等七部门 2023 年 7 月公布、2023 年 8 月 15 日施行的《生成式人工智能服务管理暂行办法》第二条规定，本办法适用于”向中华人民共和国境内公众提供”生成式 AI 服务；第七条要求提供者在预训练、优化训练中”使用具有合法来源的数据和基础模型”，“涉及知识产权的，不得侵害他人依法享有的知识产权”(Cyberspace Administration of China et al., 2023)。该办法并未对”开放权重模型发布者”单独归类——它的规制对象是”向境内公众提供服务”的主体，这与欧盟 AI 法以”投放市场/投入使用”为界、美国以”直接侵权”与”帮助/替代侵权”分层的思路都不同。

在司法层面，北京互联网法院 (2023) 京 0491 民初 11279 号”春风送来了温柔”案首次确认，用户通过提示词与参数选择使用 Stable Diffusion 生成的图片可构成作品，用户享有著作权(Beijing Internet Court, 2023)。广州互联网法院 2024 年 2 月审结的”奥特曼”案则认定，AIGC 平台生成与奥特曼形象实质性相似的图片构成侵权，平台并非模型训练者但仍需承担责任(Guangzhou Internet Court, 2024)。两案都未直接处理模型权重发布者的责任，但后者提示：在中国法语境下，“平台是否训练模型”与”是否对用户输出负责”是两个独立问题。

## 4 各方立场

围绕开放模型是否应承担不同版权责任，政策讨论中可识别出三种立场。

**立场一：开放模型应承担更轻的责任。** 这是开源社区与部分政策报告的主张。理由包括：开放权重降低了进入门槛，使小型实验室、学术机构和全球南方开发者不必重复承担数千万美元的训练成本；如果要求开源发布者承担与大型 API 厂商相同的严格责任，事实上会把开放权重模式淘汰，只剩下有资本承担合规成本的大公司；欧盟 AI 法第 53(2) 条已经把这种”行政减负”写入立法(European Parliament and Council, 2024)。美国 *Kadrey* 与 *Bartz* 判决中”训练即合理使用”的思路，也被解释为对开放与封闭模型一视同仁地提供了训练避风港[United States District Court for the Northern District of California (2025a)](United States District Court for the Northern District of California, 2025b)。

**立场二：开放模型应承担相同甚至更重的责任。** 这是出版集团、图片社与部分作者组织的主张。理由是：训练阶段未经许可复制作品的行为本身，与模型是否开源毫无关系——OpenAI 训练 GPT 和 Mistral 训练开源模型，复制的都是同一批受版权保护的图书；“开源”是发布者自己选择的分发策略，不是版权侵权的辩护理由；如果允许以开源之名免除注意义务，会诱发”开源洗白”（open-washing）——先以开源权重把模型推给社区，再由社区承担下游侵权的连带责任真空[United States Court of Appeals for the Third Circuit (2026)](High Court of Justice of England and Wales, Chancery Division, 2025)。

**立场三（本文立场）：分层区别对待。** 训练阶段的注意义务应当相同；发布后阶段的下游与转承责任应当区别对待。下文展开。

## 5 论证：发布、控制与公共利益三维分析

### 5.1 发布维度：许可证的法律性质决定”开源”标签是否成立

第一个规范判断是：不能把媒体语境中的”开源”一概当作法律意义上的免责事由。

如范围部分所述，真正符合欧盟 AI 法第 53(2) 条的自由开源模型，必须同时满足三个条件：许可证允许访问、使用、修改与再分发；参数（含权重）公开；模型架构与使用信息公开。Apache License 2.0 是典型——它授予永久、全球、免费、不可撤销的版权许可与专利许可，不附加任何使用场景限制(Apache Software Foundation, 2004)。Llama Community License 与 Open RAIL-M 都不满足这一定义：前者保留商业门槛与再分发控制(Meta Platforms, Inc., 2024)，后者附加基于用途的禁止条款并要求随许可证传递(BigScience / Working Group on Open Responsible AI Licenses, 2022)。

这一区分对版权责任有两层含义。其一，欧盟立法者已经明示：第 53(2) 条的豁免**仅限于文档与下游告知义务**，不触及版权合规政策（第 53(1)(c) 条）与训练数据摘要（第 53(1)(d) 条）。换言之，即便是最严格意义上的开源模型，发布者仍然必须尊重 DSM 指令第 4(3) 条的权利保留声明，必须公开训练数据摘要。这与”开源=版权免责”的流行理解相去甚远。其二，对训练算力超过 10^25 FLOPs 的系统性风险模型，第 53(2) 条豁免整体不适用。今天能在媒体上被称为”开放权重”的 frontier 模型（Llama 3、Qwen 72B 级别、Mistral Large 等）几乎全部落在这一区间。

### 5.2 控制维度：发布后控制能力的不对称，是真正应当区别对待的地方

第二个规范判断是：发布者对下游的事实控制能力，决定了其在下游输出侵权中的责任强度。这一点开放与封闭模型之间存在**真实的、可测量的不对称**。

封闭 API 模型发布者控制着：模型权重不公开、推理服务器在自家机房、用户账号可封禁、输出有过滤层、可对特定用户限流或终止服务、可随时下架特定版本。因此当用户通过 API 生成侵权内容时，发布者不仅有技术能力，也有合同与架构手段介入——这正是美国法上**替代侵权**（vicarious infringement）与**帮助侵权**（contributory infringement）教义关心的：发布者是否有权利与能力监督用户行为，并从该行为中获得直接经济利益。

开放权重模型发布者在权重公开后**原则上失去上述全部工具**。权重一旦出现在 Hugging Face、GitHub、BitTorrent 或镜像站，发布者无法技术召回；无法识别每个下载者；无法在推理时拦截提示词；无法在输出端过滤；甚至无法证明某个侵权输出来自自己发布的版本而非他人微调后的派生版本。英国 *Getty v. Stability AI* 案中法院之所以仍让 Stability AI 负责，关键在于法院认定 Stability AI **控制了训练数据**并**对模型能力保有控制**——这是发布前的控制，不是发布后的控制(High Court of Justice of England and Wales, Chancery Division, 2025)。

由此可以推出两条规则。第一，**发布前的训练注意义务不因开放而减轻**。选择哪些作品进入训练集、是否尊重权利人事先作出的 opt-out、是否采取合理的数据来源审查，这些行为发生在权重公开之前，与之后的分发模式无关。无论发布者打算把模型锁在 API 里还是挂到网上下载，它对训练数据的选择责任是一样的。第二，**发布后的下游转承责任应当与控制能力成比例**。开放权重发布者既然无法召回、无法拦截、无法封禁，就不应被要求承担与 API 厂商同等程度的下游监督义务；但这并不意味着零责任——它仍须在发布时履行合理的披露与告知义务（训练数据摘要、已知局限性、许可证条款传递）。

这一区分也解释了为什么 *Kadrey* 与 *Bartz* 把训练认定为合理使用，而 *Ross* 没有：合理使用判断看的是训练行为本身的转换性与市场替代关系，与模型是否开源无关。一个开源模型和一个封闭模型，如果都用 Westlaw headnote 训练一个直接竞争的法律检索产品，两个都应当败诉；如果都用合法获取的图书训练一个通用语言模型，两个都可能成立合理使用。**开放不是合理使用的加分项，也不是减分项。**

### 5.3 公共利益维度：可及性是真实的，但风险外部化必须被内部化

第三个规范判断是：开放权重带来的公共利益真实存在，但不能无限压倒版权人的合法利益。

支持开放权重的公共利益论据包括：学术研究者可以审查模型行为、复现实验、审计偏见与安全缺陷；小型企业与独立开发者不必支付 API 调用费用即可构建应用；全球南方的开发者可以在本地运行模型而不必依赖外国云服务；竞争市场上，开放权重是防止少数 API 厂商锁定的重要制衡。这些论据与欧盟 AI 法第 53(2) 条的立法理由一致，也与开源软件四十年来的公共利益传统一致。

但风险外部性也是真实的：当训练数据中的版权作品被用于训练一个任何人都可以下载的模型时，作品原权利人失去的不仅是许可收入，还有对其作品如何被使用的叙事控制；当模型输出与原作实质性相似时，权利人需要面对全球无数个无法起诉的下游用户；选择”开源”分发，在某种意义上是把下游侵权的监督成本外部化给了版权人与法院系统。

本文对公共利益维度的平衡结论是：公共利益论据足以支持**行政与文档负担的差异化**（这正是欧盟 AI 法已经做的），也足以支持**发布后转承责任的降低**（因为发布者确实失去了控制工具）；但它**不足以**支持训练阶段注意义务的免除，也不足以把系统性风险大模型纳入开源豁免。一个简单的制度设计是：把训练算力门槛（如欧盟的 10^25 FLOPs）与开源豁免脱钩——对所有大模型，无论是否开源，都要求同等的训练数据合规与 opt-out 尊重；但对开源小模型，免除其技术文档维护与下游告知的行政负担，并在事后下游侵权诉讼中降低其转承责任的认定标准。

## 6 最强反对意见及其回应

本文面临三个值得认真对待的反对意见。

**反对一：“开放权重并不能免除发布者的注意义务。”** 这一反对意见是正确的，而且与本文立场一致。本文从不主张开源发布者可以放任训练数据侵权。相反，本文主张训练阶段的注意义务在开放与封闭模型之间**完全相同**。反对意见者可能进一步指出：既然注意义务相同，为什么还要单独讨论开放模型？回答是：注意义务只是责任结构的一半；另一半是发布后的下游控制与转承责任，这部分确实因分发模式而不对称。

**反对二：“责任真空会激励发布者以’开源’之名规避责任。”** 这是最强的反对意见。如果开放权重发布者在下游侵权中责任更轻，那么任何希望放大模型影响力而又不想承担 API 厂商合规成本的公司，都有动机把权重挂到网上，再把侵权后果推给”无法识别的下游用户”。回应有三。第一，法律上对”开放”作严格定义（自由开源许可证、权重与架构公开、无商业使用限制），可以排除 Llama、OpenRAIL 这类”准开源”模型主张豁免——它们保留了足够的事实控制，应当按受控模型对待。第二，对系统性风险大模型（按训练算力门槛）整体排除开源豁免，避免 frontier 模型以开源之名行规避之实。第三，设置**反规避规则**：如果发布者在权重公开后仍通过许可证条款、托管镜像、商业支持合同或认证机制对下游保有事实控制（例如要求下游注册、保留商标、提供付费支持），则其不能主张开放权重带来的控制能力降低。

**反对三：“合理使用或 TDM 例外的判断不应因分发模式而变。”** 这一意见同样正确，而且是本文论证的一部分。美国 *Kadrey* 与 *Bartz* 的逻辑——训练是转换性使用——既适用于开源 Mistral，也适用于封闭 OpenAI；欧盟 DSM 指令第 4 条的 opt-out 机制对开源与非开源训练者一体适用；中国《暂行办法》第七条”合法来源、不得侵害知识产权”也不区分分发模式。本文的差异化主张只发生在训练行为完成之后、下游输出与转承责任层面，而不是在训练行为本身的合法性判断上。

## 7 局限与适用范围

本文有若干明确限制。

第一，这是一篇规范比较研究，不包含新的实证数据。关于开源模型与封闭模型在实际侵权输出率、被下载次数、下游用途分布上的差异，本文没有提供新的经验估计；这些问题需要等待 *In re OpenAI* 系列案件的证据开示与独立审计研究。

第二，美国核心案件仍在审理中。《纽约时报》诉 OpenAI 案尚未就合理使用作出实体判决；*Kadrey* 与 *Bartz* 均为地区法院判决，存在被上诉改判的可能。本文对美国法现状的描述截至 2026 年 11 月公开可检索材料，后续判决可能改变本文结论。

第三，欧盟 AI 法的 GPAI 章节适用时点分阶段推进，版权合规政策与训练数据摘要义务的实际执行效果尚待观察；DSM 指令第 4(3) 条”机器可读权利保留”的具体技术标准（如 robots.txt 扩展、no-train 标签）仍在标准化进程中。

第四，中国法语境下的讨论面临特殊不确定性：现行《著作权法》第二十四条未明确将 AI 训练列入合理使用，《暂行办法》定位为行政监管规章而非民事责任规范，开放权重发布者在中国法下的民事责任分配尚无判例直接处理。本文对中国法的分析是基于现行规则的推断，而非对未来判决的预测。

第五，本文不讨论专利、商业秘密、个人数据与模型安全责任，这些问题与版权责任在教义上部分重叠但应分别分析。

## 8 结论

开放权重模型是否应承担不同的版权责任？本文的回答是：**在训练阶段，不应当；在发布后的下游输出与转承责任阶段，应当。**

训练阶段——选择训练语料、复制受版权作品、尊重权利人事先 opt-out——是一个发生在权重公开之前的行为，与发布者后来选择 API 托管还是权重下载没有因果关系。无论是 Apache 2.0 下的 Mistral、OpenRAIL 下的 Stable Diffusion，还是 Llama Community License 下的 Meta 模型，发布者在训练数据合规上的注意义务标准应当一致。欧盟 AI 法第 53(1)(c) 条把版权合规政策义务统一适用于所有 GPAI 提供者（包括第 53(2) 条豁免范围内的开源小模型），这一制度选择是正确的。

发布之后——当他人下载权重并生成侵权输出——开放权重发布者因技术上无法召回、无法拦截、无法识别下游用户，其对下游行为的事实控制能力远低于 API 厂商。在这一层面，法律可以、也应当降低其转承责任强度，同时保留其在发布时的披露义务（训练数据摘要、许可证传递、已知局限性告知）。这种差异化既保护了开放权重模式带来的公共利益，又不会让”开源”沦为责任真空。

最需要警惕的不是开源本身，而是”准开源”——那些保留商业门槛、使用限制或事实控制机制、但在宣传中自称”开放”的模型。对这类模型，法律应穿透其许可证表象，按其实际控制能力分配责任。

## AI 使用说明

本文由作者与 豆包（字节跳动）讨论完成：豆包 参与资料检索、论证讨论与文字起草，作者负责选题、写作要求、观点取舍与定稿。本工作包于 2026 年 11 月 5 日完成初稿整理，未读取同论题 `gpt/` 文件夹下任何文件。检索过程使用了通用网络搜索与网页获取工具，对所引法条、案号、判决要点与许可证条款逐一回到官方来源核对。读者如发现事实或法条引用错误，应以官方原文为准并反馈。

## 参考文献

- APACHE SOFTWARE FOUNDATION, 2004. Apache License, Version 2.0[Z/OL]. OSI-approved permissive license; copyright and patent grant in Sections 2 and 3. [https://opensource.org/license/Apache-2-0/](https://opensource.org/license/Apache-2-0/).

- BEIJING INTERNET COURT, 2023. 李某诉刘某侵害作品署名权、信息网络传播权案 ["Spring Breeze Brought Tenderness" AI text-to-image case][Z/OL]. (2023)京0491民初11279号. [http://english.bjinternetcourt.gov.cn/2024-02/28/c_695.htm](http://english.bjinternetcourt.gov.cn/2024-02/28/c_695.htm).

- BIGSCIENCE / WORKING GROUP ON OPEN RESPONSIBLE AI LICENSES, 2022. CreativeML Open RAIL-M License[Z/OL]. Use-based restrictions attached to Stable Diffusion model weights; not OSI-approved open source. [https://www.licenses.ai/faq-2](https://www.licenses.ai/faq-2).

- CYBERSPACE ADMINISTRATION OF CHINA ET AL., 2023. 生成式人工智能服务管理暂行办法 [Interim Measures for the Management of Generative AI Services][Z/OL]. Order No. 15 of July 13, 2023, effective August 15, 2023; Articles 2 and 7. [https://www.gov.cn/zhengce/202311/content_6917778.htm](https://www.gov.cn/zhengce/202311/content_6917778.htm).

- EUROPEAN PARLIAMENT AND COUNCIL, 2019. Directive (EU) 2019/790 of 17 April 2019 on Copyright and Related Rights in the Digital Single Market (DSM Directive)[Z/OL]. Official Journal of the European Union, L 130, pp. 92–125. [https://eur-lex.europa.eu/legal-content/en/TXT/HTML/?uri=CELEX:32019L0790](https://eur-lex.europa.eu/legal-content/en/TXT/HTML/?uri=CELEX:32019L0790).

- EUROPEAN PARLIAMENT AND COUNCIL, 2024. Regulation (EU) 2024/1689 of 13 June 2024 Laying Down Harmonised Rules on Artificial Intelligence (AI Act)[Z/OL]. Official Journal of the European Union, L Series. [https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53).

- GUANGZHOU INTERNET COURT, 2024. 奥特曼形象AIGC著作权侵权案 ["Ultraman" AIGC case][Z/OL]. Judgment February 2024; AIGC platform liable for outputs substantially similar to the Ultraman character. [http://iolaw.cssn.cn/gg/ggqt/202606/t20260603_6009787.shtml](http://iolaw.cssn.cn/gg/ggqt/202606/t20260603_6009787.shtml).

- HIGH COURT OF JUSTICE OF ENGLAND AND WALES, CHANCERY DIVISION, 2025. Getty Images Limited v. Stability AI Limited[Z/OL]. Case No. IL-2023-000007; [2025] EWHC 2863 (Ch) (Nov. 4, 2025). [https://www.judiciary.uk/wp-content/uploads/2025/11/Getty-Images-v-Stability-AI.pdf](https://www.judiciary.uk/wp-content/uploads/2025/11/Getty-Images-v-Stability-AI.pdf).

- META PLATFORMS, INC., 2024. Meta Llama 3 Community License Agreement[Z/OL]. Custom community license; 700 million monthly-active-user threshold; redistribution attribution; not OSI-approved. [https://ollama.com/library/llama3.3/blobs/bc371a43ce90](https://ollama.com/library/llama3.3/blobs/bc371a43ce90).

- STANDING COMMITTEE OF THE NATIONAL PEOPLE’S CONGRESS, 2020. 中华人民共和国著作权法 [Copyright Law of the People’s Republic of China][Z/OL]. Amended 11 November 2020; Article 24 lists thirteen fair-use situations. [http://www.npc.gov.cn/c2/c30834/202011/t20201119_308796.html](http://www.npc.gov.cn/c2/c30834/202011/t20201119_308796.html).

- SUPREME COURT OF THE UNITED STATES, 2021. Google LLC v. Oracle America, Inc.[Z/OL]. 141 S. Ct. 1163. [https://copyright.gov/fair-use/summaries/google-llc-oracle-am-inc-2021.pdf](https://copyright.gov/fair-use/summaries/google-llc-oracle-am-inc-2021.pdf).

- SUPREME COURT OF THE UNITED STATES, 2023. Andy Warhol Foundation for the Visual Arts, Inc. v. Goldsmith[Z/OL]. 143 S. Ct. 1258. [https://www.copyright.gov/fair-use/summaries/Andy-Warhol-Found-for-the-Visual-Arts-Inc-v-Goldsmith-143-S-Ct-1258-2023.pdf](https://www.copyright.gov/fair-use/summaries/Andy-Warhol-Found-for-the-Visual-Arts-Inc-v-Goldsmith-143-S-Ct-1258-2023.pdf).

- UNITED STATES COPYRIGHT OFFICE, 2025. Copyright and Artificial Intelligence: Parts 1–3[Z/OL]. Part 1 (Digital Replicas) July 2024; Part 2 (Copyrightability) January 2025; Part 3 pre-publication May 2025. [https://www.copyright.gov/ai/](https://www.copyright.gov/ai/).

- UNITED STATES COURT OF APPEALS FOR THE SECOND CIRCUIT, 2015. Authors Guild, Inc. v. Google, Inc.[Z/OL]. 804 F.3d 202 (2d Cir. 2015). [https://www.copyright.gov/fair-use/summaries/authorsguild-google-2dcir2015.pdf](https://www.copyright.gov/fair-use/summaries/authorsguild-google-2dcir2015.pdf).

- UNITED STATES COURT OF APPEALS FOR THE THIRD CIRCUIT, 2026. Thomson Reuters Enterprise Centre GmbH v. Ross Intelligence, Inc.[Z/OL]. No. 25-2153 (3d Cir. Sept. 29, 2026), aff’g No. 23-cv-0974-SLR (D. Del. 2025). [https://www2.ca3.uscourts.gov/opinarch/252153p.pdf](https://www2.ca3.uscourts.gov/opinarch/252153p.pdf).

- UNITED STATES DISTRICT COURT FOR THE NORTHERN DISTRICT OF CALIFORNIA, 2025a. Kadrey et al. v. Meta Platforms, Inc.[Z/OL]. No. 3:23-cv-03417-VC (N.D. Cal. Mar. 2025), order granting Meta’s cross-motion for partial summary judgment on fair use. [https://www.wipo.int/wipolex/es/text/600751](https://www.wipo.int/wipolex/es/text/600751).

- UNITED STATES DISTRICT COURT FOR THE NORTHERN DISTRICT OF CALIFORNIA, 2025b. Bartz et al. v. Anthropic PBC[Z/OL]. 787 F. Supp. 3d 1007 (N.D. Cal. 2025). [https://www.copyright.gov/fair-use/summaries/Bartz-v-Anthropic-PBC-787-F-Supp-3d-1007-ND-Cal-2025.pdf](https://www.copyright.gov/fair-use/summaries/Bartz-v-Anthropic-PBC-787-F-Supp-3d-1007-ND-Cal-2025.pdf).

- UNITED STATES DISTRICT COURT FOR THE SOUTHERN DISTRICT OF NEW YORK, 2023. The New York Times Co. v. Microsoft Corp., OpenAI, et al.[Z/OL]. No. 1:23-cv-11195 (S.D.N.Y. filed Dec. 27, 2023), consolidated into In re OpenAI, Inc. Copyright Infringement Litigation, No. 1:25-md-03143. [https://www.americanbar.org/groups/science_technology/resources/scitech-lawyer/2025-spring/generative-ai-litigation-future-update/](https://www.americanbar.org/groups/science_technology/resources/scitech-lawyer/2025-spring/generative-ai-litigation-future-update/).
