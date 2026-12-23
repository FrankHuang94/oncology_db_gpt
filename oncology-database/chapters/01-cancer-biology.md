# 第01章：癌症生物学基础

> OncoAtlas 癌症治疗前沿知识数据库 · 内容版本：2026.Q4.2 · 证据截止：2026-12-23。

## 学习目标

- 理解癌症的分子基础的核心概念、证据边界与临床转化逻辑。
- 理解癌症的标志性特征的核心概念、证据边界与临床转化逻辑。
- 理解肿瘤异质性的核心概念、证据边界与临床转化逻辑。
- 理解肿瘤免疫逃逸机制的核心概念、证据边界与临床转化逻辑。
- 理解癌症分子分型体系的核心概念、证据边界与临床转化逻辑。

## 章节导航

[返回总目录](../index.md) · [上一章：总览与导言](00-overview.md) · [下一章：肿瘤免疫治疗——免疫检查点抑制剂](02-immunotherapy.md)

## 01.1 癌症的分子基础：驱动、制动与基因组维护

正常细胞把增殖限制在组织需要的时间和空间内；癌细胞则通过一组可遗传的改变绕过这些约束。原癌基因（Proto-oncogene）原本编码生长因子、受体、信号转导蛋白或转录因子，当点突变、扩增、融合或增强子劫持造成持续激活时，便成为癌基因。此类改变通常具有“显性”特征：一个等位基因获得功能即可推动表型。相反，抑癌基因（Tumor-Suppressor Gene，**TSG**）负责限制细胞周期、触发凋亡、维持分化或修复DNA，经典模型往往需要两个等位基因先后失活，但单倍剂量不足、显性负效应和表观遗传沉默使“两次打击”并非绝对规则。

*KRAS*编码小GTP酶。GTP结合态向RAF–MEK–ERK和PI3K–AKT传递生长信号，GTP水解则关闭开关；G12、G13或Q61突变削弱水解，使信号停留在活化态。*EGFR*、*ALK*、*ROS1*、*RET*和*MET*改变位于更上游，常通过激酶结构域突变、扩增或融合建立持续信号。*HER2*扩增增加受体密度，*PIK3CA*热点突变激活脂质激酶。它们之所以具有治疗价值，不只是“在肿瘤中常见”，而是部分肿瘤形成了对该驱动节点的非冗余依赖，即癌基因成瘾（Oncogene Addiction）。

*TP53*位于应激响应枢纽，能够在DNA损伤、复制压力和癌基因过度激活时诱导细胞周期停滞、衰老或凋亡。多数*TP53*改变是错义突变，既可产生显性负效应，也可能获得新的蛋白互作；因此“恢复p53”比抑制一个过度活跃激酶更困难。*RB1*控制G1/S检查点，*APC*限制WNT信号，*PTEN*对抗PI3K脂质信号。抑癌基因缺失通常缺少可直接结合的异常蛋白，临床策略因而转向其产生的依赖，例如*RB1*完整的HR+/HER2−乳腺癌可由CDK4/6抑制剂强化细胞周期制动。

DNA损伤应答（DNA Damage Response，**DDR**）包含碱基切除、核苷酸切除、错配修复、同源重组和非同源末端连接等网络。*BRCA1/2*失活削弱同源重组，细胞更依赖PARP介导的单链损伤处理与复制叉保护；PARP抑制会积累复制相关双链断裂并捕获PARP–DNA复合物，使HR缺陷细胞优先死亡。这是合成致死（Synthetic Lethality）：单独失去任一通路尚可生存，同时失去两条互补通路则致死。其临床边界在于“BRCA突变”并不等同于永久HRD，回复突变、复制叉保护恢复或药物外排都能造成耐药。

> **关键概念：** **驱动突变**对克隆适应度具有因果贡献；**乘客突变**随基因组不稳定积累但不直接维持肿瘤。频率、功能实验、克隆性和治疗依赖必须综合判断，不能只凭“检测到突变”认定它可成药。

> **临床/研究亮点：** **BRCA–PARP合成致死的临床转化。**奥拉帕利等PARP抑制剂在卵巢癌、乳腺癌、胰腺癌和前列腺癌中建立了不同的生物标志物路径，但获益不能仅按“任意HRR基因改变”外推。胚系与体细胞来源、双等位失活、基因具体功能以及铂敏感性都会改变先验概率。

> **图示：驱动基因—癌种关联热图**
> 颜色表示公开队列中的近似改变频率区间，用于教学展示组织选择性；不同队列、分期和检测定义会改变数值，临床决策应查询对应检测报告和指南。

### 表1-1：常见癌种驱动改变频率教学汇总（%）

**十种癌症八个基因的代表性改变频率；数值为TCGA PanCancer、SU2C-PCF（转移性前列腺癌）及AACR Project GENIE等公开队列的教学近似值，EGFR、HER2、MET在不同癌种中分别以突变、扩增或融合为主，超突变肿瘤中的部分改变可能为乘客突变**

| 癌种 | KRAS | TP53 | EGFR | BRCA1/2 | ALK | MET | HER2 | PIK3CA |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 肺腺癌 | 25 | 46 | 15（欧美） | 2 | 4 | 4 | 3 | 4 |
| 胰腺导管腺癌 | 90 | 70 | <1 | 6 | <1 | 1 | 1 | 3 |
| 结直肠癌 | 42 | 58 | 3 | 3 | <1 | 2 | 4（扩增） | 18 |
| 乳腺癌（全部亚型） | 1 | 35 | 1 | 5 | <1 | 1 | 15（扩增） | 35 |
| 高级别浆液性卵巢癌 | 1 | 96 | 2† | 20 | <1 | 5† | 4† | 2（突变） |
| 转移性去势抵抗前列腺癌 | 1 | 45 | 5† | 12 | <1 | 5† | 5† | 5 |
| 胃癌 | 8 | 48 | 5（扩增为主） | 6† | <1 | 4（扩增） | 15（扩增） | 15 |
| 子宫内膜癌 | 20 | 30 | 8† | 8† | <1 | 11† | 12† | 50 |
| 皮肤黑色素瘤 | 2 | 15 | 8† | 2† | <1 | 11† | 7† | 3 |
| 胶质母细胞瘤（IDH野生型） | 1 | 30 | 55（扩增/突变） | 1 | <1 | 3 | 1† | 10 |

注：†为2026-12-23经cBioPortal公共API重新计算的数值，取同时具备突变与拷贝数数据的样本：TCGA PanCancer Atlas（卵巢浆液性癌n=511、胃癌n=434、子宫内膜癌n=511、皮肤黑色素瘤n=363、胶质母细胞瘤n=380，含少量IDH突变或状态未注明者）及SU2C-PCF 2019（mCRPC，n=444）。EGFR、MET、HER2计非同义突变或GISTIC高水平扩增（+2）；BRCA1/2只计体细胞截短突变或纯合缺失（−2），不含胚系变异。子宫内膜癌和黑色素瘤的数值主要由高突变负荷背景下的错义突变贡献，不等于可用药驱动改变。未标†的单元格仍为教学近似值，两类数值口径不同，不宜逐格比较。

频率表回答“哪里常见”，却不回答“是否依赖”：*TP53*几乎普遍存在于高级别浆液性卵巢癌却难以直接靶向，*EGFR*在胶质母细胞瘤中高频扩增但EGFR抑制剂疗效有限，而肺腺癌中仅约4%的*ALK*融合却产生了深度、持久的药物依赖。驱动改变如何转化为肿瘤的整体能力，需要用癌症标志框架来组织。

## 01.2 癌症的标志性特征：从六项能力到十四个维度

Hanahan与Weinberg在2000年把癌症概括为六项获得性能力：自给自足的增殖信号、对生长抑制信号不敏感、逃避凋亡、无限复制潜能、持续血管生成以及组织侵袭和转移。2011年的修订增加了能量代谢重编程和逃避免疫破坏两项标志，并把基因组不稳定和肿瘤促进性炎症列为“使能特征”。2022年Hanahan进一步提出表型可塑性、非突变表观遗传重编程、多态微生物组和衰老细胞四个新维度，形成下表的十四项框架。标志的价值在于把数百种基因改变归并为少数可干预的功能模块，但同一药物往往同时作用于多个标志，例如抗VEGF既影响血管生成，也改变免疫细胞浸润。

> **图示：14项癌症标志的研究—转化成熟度雷达图**
> 分值是教学性分层：5表示已有多类获批治疗直接利用该能力，1表示仍以探索性研究为主；它不代表效应大小。

### 表1-2：癌症Hallmarks与治疗策略

**十四项癌症标志、机制节点及代表性策略**

| 标志 | 关键机制 | 代表策略 | 临床边界 |
| --- | --- | --- | --- |
| 持续增殖信号 | RTK–RAS–MAPK、PI3K | EGFR/ALK/KRAS/PI3K抑制 | 旁路与反馈激活 |
| 逃避生长抑制 | RB、TGF-β、接触抑制 | CDK4/6抑制 | 需RB功能完整 |
| 抵抗细胞死亡 | BCL-2家族、IAP | Venetoclax、凋亡联合 | 肿瘤溶解与MCL-1代偿 |
| 复制永生 | TERT、ALT | 端粒酶/端粒靶向探索 | 治疗窗与起效慢 |
| 诱导或进入血管 | 缺氧、VEGF、周细胞 | 抗VEGF、TKI | 高血压、出血、适应性缺氧 |
| 侵袭与转移 | EMT、整合素、ECM | 局部治疗、迁移/黏附探索 | 多阶段冗余 |
| 代谢重编程 | 糖酵解、谷氨酰胺、IDH | IDH抑制、代谢组合 | 正常组织代谢共享 |
| 逃避免疫破坏 | PD-1、CTLA-4、抗原呈递 | ICI、细胞治疗、疫苗 | 免疫毒性与原发耐药 |
| 基因组不稳定 | HRD、MMR、复制压力 | PARP/ATR/WEE1抑制 | 正常增殖组织毒性 |
| 肿瘤促进性炎症 | NF-κB、IL-6、髓系细胞 | 细胞因子/髓系干预 | 炎症兼有抗肿瘤作用 |
| 解锁表型可塑性 | 去分化、谱系转换 | 分化治疗、表观遗传联合 | 状态可逆且异质 |
| 非突变表观遗传重编程 | 染色质、DNA甲基化 | DNMT/HDAC/EZH2抑制 | 广泛转录效应 |
| 衰老细胞 | SASP、治疗诱导衰老 | Senolytic/Senomorphic探索 | 衰老可抑癌也可促癌 |
| 多态微生物组 | 代谢物、免疫教育 | 饮食/FMT/菌群药物探索 | 因果与标准化不足 |

同一肿瘤内部并不会以同样方式获得这些能力，异质性决定了取样偏差和耐药演化。

## 01.3 肿瘤异质性：一次活检为什么不是整部电影

肿瘤间异质性指不同患者即使拥有相同组织学诊断，也可能具有不同驱动、免疫生态和药物敏感性；肿瘤内异质性则发生在同一患者的不同区域、转移灶和时间点。空间异质性来自分支克隆演化与局部微环境选择，时间异质性来自治疗压力：敏感克隆被清除后，预存低频耐药克隆或新获得改变扩张。单次穿刺只采集有限区域，阴性结果可能代表真正缺失，也可能是肿瘤含量不足或未采到该亚克隆。

克隆进化模型把肿瘤视为带有共同“树干”改变和不同“树枝”改变的种群。树干事件更早、克隆性更高，理论上是更稳健靶点；树枝事件可能只存在于部分病灶。选择并非总是线性，多个亚克隆可以并行竞争，也可通过细胞因子和代谢物互助。治疗造成种群瓶颈后，适应度景观改变，原先罕见的亚克隆可能成为主要群体。这解释了EGFR抑制后MET扩增、ALK抑制后复合突变，以及前列腺癌在强AR压力下发生神经内分泌谱系转换。

肿瘤干细胞（Cancer Stem Cell，**CSC**）理论强调少数具有自我更新和重建异质性能力的细胞，但“干性”常是可塑状态而非固定谱系。缺氧、治疗损伤和炎症能够诱导非CSC获得干性程序，因此只清除一个表面标志阳性群体未必根治。更实用的观点是把干性作为耐受、静息、DNA修复和生态位保护的组合状态，并验证它是否在患者样本中持续存在。

液体活检通过循环肿瘤DNA（circulating tumor DNA，**ctDNA**）、循环肿瘤细胞（CTC）、细胞外囊泡或RNA对多个病灶进行“混合取样”。ctDNA适合快速识别可操作突变和连续监测，但低肿瘤分数会产生假阴性，克隆性造血会把白细胞突变误认为肿瘤突变，脑或腹膜病灶的脱落量也可能较低。组织活检保留形态和空间信息，液体活检提高时间分辨率；合理策略是互补而非替代。

### 表1-3：液体活检技术对比

**八类液体活检分析物的技术与临床属性**

| 分析物 | 主要信息 | 灵敏度影响因素 | 特异性风险 | 相对成本 | 成熟用途 |
| --- | --- | --- | --- | --- | --- |
| ctDNA小面板 | 热点突变 | 肿瘤分数、覆盖深度 | 克隆性造血 | 中 | 晚期靶向匹配 |
| ctDNA大面板 | SNV/indel/CNV/融合 | 输入量与算法 | 多重检验、CHIP | 高 | 综合基因分型 |
| 肿瘤知情MRD | 个体突变追踪 | 采血时点、分子数 | 技术背景 | 高 | 复发风险研究/部分实践 |
| 甲基化cfDNA | 组织来源与早期信号 | 参考图谱、肿瘤分数 | 年龄/炎症背景 | 高 | 多癌早筛研究 |
| ctRNA | 融合与表达 | RNA不稳定 | 血细胞表达 | 高 | 融合补充检测 |
| CTC | 完整细胞、形态和蛋白 | 捕获标志、细胞稀少 | 上皮标志偏倚 | 高 | 计数预后、研究培养 |
| 外泌体 | RNA/蛋白/脂质 | 分离和归一化 | 来源不明 | 中高 | 转化研究 |
| 血小板RNA | 肿瘤教育转录信号 | 前处理敏感 | 炎症和药物混杂 | 中高 | 研究性分类 |

异质性不仅改变药物靶点，也改变免疫系统能否看见并进入肿瘤。

## 01.4 肿瘤免疫逃逸：从抗原缺失到效应细胞失能

CD8+ T细胞杀伤首先要求肿瘤蛋白被蛋白酶体切割，肽段经TAP转运进入内质网并装载到MHC-I，再由T细胞受体识别。肿瘤可以在链条任一点降低可见性：丢失HLA等位基因，失活*B2M*，下调TAP1/2或免疫蛋白酶体，改变干扰素–JAK–STAT信号，或通过表观遗传沉默抗原。完全失去MHC-I可能提高NK细胞“missing-self”识别，因此肿瘤常在逃避T细胞与避免NK激活之间寻找平衡。

程序性细胞死亡蛋白1（Programmed Cell Death Protein 1，**PD-1**）在活化T细胞上表达，其配体PD-L1可由肿瘤内在信号或IFN-γ诱导。结合后，PD-1胞内ITIM/ITSM招募磷酸酶，削弱TCR和CD28近端信号；抗PD-1/PD-L1抗体并不是直接“杀死癌细胞”，而是在抗原、T细胞和共刺激仍存在时解除抑制。CTLA-4主要在淋巴结启动阶段与CD28竞争CD80/CD86，并可由Treg移除抗原呈递细胞表面的配体。两条轴作用空间和毒性谱不同，这也是双检查点联合既提高疗效又增加免疫相关不良反应的原因。

肿瘤突变负荷（Tumor Mutational Burden，**TMB**）是单位可分析基因组中的体细胞突变数，并不直接等于可呈递新抗原数。微卫星高度不稳定（Microsatellite Instability-High，**MSI-H**）或错配修复缺陷（dMMR）常产生移码肽和高TMB，支持PD-1阻断的泛癌种逻辑，但*B2M*、JAK通路失活或免疫排斥仍可造成耐药。检测平台、面板大小、胚系过滤和阈值都会改变TMB，因此“≥10 mut/Mb”是特定监管情境下的操作阈值，不是跨平台自然常数；2026年帕博利珠单抗TMB-H适应症转为传统批准时，标签阈值也随确认证据进一步调整（见[第2章](02-immunotherapy.md)）。

> **图示：PD-1/PD-L1、CTLA-4与抗原呈递逃逸机制**
> 实线表示激活链路，红色虚线表示抑制；颜色同时配有文字标签。第2章将进一步拆解检查点药物与临床选择。

> **临床/研究亮点：** 2017年FDA首次基于MSI-H/dMMR而非肿瘤原发器官批准帕博利珠单抗，建立了组织无关适应症范式。它证明共同的基因组不稳定机制可跨癌种定义治疗人群，同时也提醒研究者：同一标志物在不同组织背景中的缓解率和持续时间仍可能不同。

当基因组与免疫特征同时被测量时，传统按器官命名的癌症开始被重新划分为可治疗的分子亚群。

## 01.5 癌症分子分型：从组织形态到多组学亚型

组织学仍是癌症诊断的骨架，因为细胞来源、分化和空间结构直接影响自然史；分子分型是在此基础上增加可重复的生物层。基因组分型关注突变、拷贝数、结构变异和基因组不稳定特征，适合寻找驱动和伴随诊断。转录组分型描述细胞状态、谱系程序与免疫浸润，却容易受到肿瘤纯度和取样区域影响。DNA甲基化在中枢神经系统肿瘤分类中特别有价值，蛋白组和磷酸化组则更接近通路实际活性。

癌症基因组图谱（The Cancer Genome Atlas，**TCGA**）对33类癌症超过2万份原发肿瘤和匹配正常样本进行了分子刻画，并产生超过2.5 PB数据。Pan-Cancer Atlas显示细胞来源仍主导多数分子聚类，但鳞状谱系、免疫亚型和共同致癌过程可以跨器官连接肿瘤。TCGA以未经治疗的原发样本为主，因此不能直接代表晚期耐药克隆；其价值是建立参考图谱、提出亚型和发现候选依赖，临床应用仍需前瞻性验证。

精准治疗决策应从“是否存在改变”继续追问：改变是否致病、是否克隆性、检测方法是否可靠、药物是否到达该组织、证据是否覆盖当前线次和组合。相同*BRAF* V600E在黑色素瘤中可由BRAF/MEK联合有效抑制，在结直肠癌中却因EGFR反馈激活而需加入EGFR抗体。分子标签从来不是脱离组织背景的万能钥匙。

> **图示：分子分型—治疗选择决策树**
> 决策树强调检测前质量、证据等级和耐药监测；它是教学框架，不是临床处方算法。

### 表1-4：主要基因组不稳定性标志物与临床意义

**八类基因组不稳定性标志物的检测和治疗意义**

| 标志物 | 生物学来源 | 常用检测 | 潜在治疗意义 | 主要局限 |
| --- | --- | --- | --- | --- |
| MSI-H/dMMR | 错配修复缺陷 | PCR、IHC、NGS | PD-1阻断、Lynch筛查线索 | 检测不一致与组织差异 |
| HRD | 同源重组缺陷 | BRCA/HRR基因、LOH/疤痕 | PARP抑制和铂敏感 | 历史疤痕不代表当前功能 |
| TMB-H | 突变累积 | WES或校准NGS面板 | 部分情境预测ICI获益 | 平台和癌种阈值差异 |
| POLE/POLD1致病变异 | 复制校对缺陷 | NGS+变异注释 | 超突变与免疫敏感线索 | 非所有变异均致病 |
| 染色体不稳定/CIN | 分离错误和拷贝数变化 | 拷贝数、非整倍体评分 | 预后和复制压力靶向研究 | 缺少统一临床阈值 |
| LOH | 等位基因丢失 | SNP/NGS拷贝数 | HRD组成指标、TSG失活 | 肿瘤纯度影响 |
| 染色体碎裂 | Chromothripsis | 全基因组/结构变异分析 | 高风险生物学与研究靶点 | 常规面板分辨率不足 |
| APOBEC签名 | 胞嘧啶脱氨 | WES/WGS突变签名 | 演化与耐药风险研究 | 尚非标准用药标志物 |

这些基础概念将在后续章节反复出现：第2章聚焦免疫选择，第6章讨论驱动和耐药，第14章扩展DDR合成致死。

## 01.6 2025下半年—2026年关键进展（截至2026-12-23）

本章的基础概念在2025—2026年多次直接转化为FDA标签。下表只选取与本章生物学主题对应的代表性FDA决定和少数关键读出，详细试验数据见相应治疗章节。

### 表1-5：2025下半年—2026年生物学概念的临床转化节点

**按本章概念归类的代表性FDA决定与关键读出**

| 日期 | 事件 | 对应概念 | 意义/备注 |
| --- | --- | --- | --- |
| 2026-05-01 | Vepdegestrant获批*ESR1*突变ER+/HER2−晚期乳腺癌 | 获得性耐药与蛋白降解 | *ESR1*突变是内分泌治疗压力下选择出的耐药克隆；首个获批PROTAC以“降解”替代“抑制”（见[第7章](07-protac-deg.md)） |
| 2026-08-26 | Daraxonrasib获批既往治疗的转移性胰腺癌 | KRAS驱动与癌基因成瘾 | 胰腺导管腺癌约90%携带*KRAS*突变；RAS(ON)抑制覆盖G12C以外的多种突变（见[第6章](06-targeted-therapy.md)） |
| 2026-09-04 | Camizestrant基于SERENA-6获加速批准 | 时间异质性与液体活检 | 一线治疗中以ctDNA检出*ESR1*突变触发换药，把克隆演化监测写入标签 |
| 2026-10-16 | 帕博利珠单抗TMB-H实体瘤转传统批准 | 基因组不稳定 | 确认证据伴随TMB阈值重新界定，印证阈值的情境依赖性 |
| 2026-10-19 | Dostarlimab获加速批准用于dMMR/MSI-H局部晚期直肠癌 | 错配修复缺陷与免疫可见性 | dMMR的高新抗原负荷在早期疾病中支持器官保留治疗 |
| 2026-11-16 | Giredestrant联合依维莫司获批*ESR1*突变ER+/HER2−晚期乳腺癌 | 信号通路冗余与旁路激活 | 口服SERD针对突变ER，依维莫司阻断PI3K/AKT/mTOR旁路；以ctDNA检测*ESR1*突变（FoundationOne Liquid CDx），见[第6章](06-targeted-therapy.md) |
| 2026-11-17 | Neladalkib获加速批准用于ALK TKI经治的ALK阳性NSCLC | 获得性耐药与克隆演化 | 针对序贯ALK TKI压力下出现的靶内耐药突变（含G1202R及复合突变）设计，体现“按耐药谱选择下一代药物” |
| 2026-11-24 | Bezuclastinib联合sunitinib获批伊马替尼经治晚期GIST | 空间异质性与多克隆耐药 | 伊马替尼耐药后不同病灶可出现不同的*KIT*二次突变；两种互补抑制剂分别覆盖活化环与ATP结合口袋突变，PEAK中PFS 16.5对9.2个月（HR 0.50） |
| 2026-12-03 | Tirabrutinib获加速批准用于复发/难治原发中枢神经系统淋巴瘤 | 谱系信号依赖与药物屏障 | BTK位于B细胞受体与MyD88信号的下游汇合点，抑制剂疗效同时取决于通路依赖和入脑暴露；首个专门用于该病的FDA批准（见[第6章](06-targeted-therapy.md)） |
| 2026-12-11 | SABCS 2026：camizestrant一线III期SERENA-4未达PFS终点；EMBER-3中ESR1突变人群OS数值改善 | 时间异质性与克隆选择 | 未筛选人群中换用SERD使新发*ESR1*突变由40%降至3%，PFS却无显著差异（HR 0.90），说明压制一条耐药路线不等于消除其他耐药克隆 |
| 2026-12 | SABCS 2026：TRADE-DXd中T-DXd进展后换用同载荷的Dato-DXd，28例无客观缓解 | 交叉耐药 | TROP-2表达多数仍高（17/18样本），提示耐药可能更多来自载荷或胞内过程，而非靶抗原丢失（见[第4章](04-adc.md)） |

这些决定的共同点是：生物标志物不再只是一次性的“入组门票”。*ESR1*突变在治疗过程中出现、ctDNA随时间重复检测、TMB阈值随确认数据修订，说明01.3节强调的时间异质性和01.4节强调的检测情境依赖，已经成为监管标签的一部分。

*KRAS*的变化则改写了“不可成药”的含义。从2021年KRAS G12C共价抑制剂到2026年RAS(ON)多选择性抑制剂，成药性来自对蛋白构象和结合界面的重新理解，而不是驱动基因本身变得“更重要”。不过，胰腺癌中RAS通路的反馈激活和旁路耐药提示，癌基因成瘾仍需与组合策略和耐药监测一并讨论。

**2026-11-13至2026-12-23增补：**本窗口的靶向药批准与读出都可用本章“耐药即克隆选择”的框架理解：*ESR1*突变加PI3K/mTOR旁路代表同一肿瘤内的通路冗余，ALK复合突变代表序贯TKI压力下的靶内演化，GIST中多病灶、多位点的*KIT*二次突变则是空间异质性的典型例子，对应策略分别是“双通路阻断”“按耐药谱换代”和“互补抑制剂组合”。12月的两项数据又划出了这一框架的边界：SERENA-4表明，提前压制*ESR1*突变并不能自动转化为一线PFS获益，肿瘤仍可经其他路线进展；TRADE-DXd表明，抗体药物换了靶点但保留同一载荷时，耐药可由载荷机制延续。因此，预测疗效既要看“靶点是否存在”，也要看“当前耐药由哪一层机制驱动”。

## 主要参考来源

- Hanahan D. Hallmarks of Cancer: New Dimensions. Cancer Discovery. 2022;12:31–46. [DOI](https://doi.org/10.1158/2159-8290.CD-21-1059)

- Sanchez-Vega F, et al. Oncogenic Signaling Pathways in The Cancer Genome Atlas. Cell. 2018;173:321–337.e10. [DOI](https://doi.org/10.1016/j.cell.2018.03.035)

- National Cancer Institute. The Cancer Genome Atlas Program. 2025. [NCI](https://www.cancer.gov/ccg/research/genome-sequencing/tcga)

- Yang K, Halima A, Chan TA. Antigen presentation in cancer—mechanisms and clinical implications for immunotherapy. Nature Reviews Clinical Oncology. 2023;20:604–623. [DOI](https://doi.org/10.1038/s41571-023-00789-4)

- National Cancer Institute. Tumor Markers Fact Sheet. 2023. [NCI](https://www.cancer.gov/about-cancer/diagnosis-staging/diagnosis/tumor-markers-fact-sheet)

- van Weverwijk A, de Visser KE. Mechanisms driving the immunoregulatory function of cancer cells. Nature Reviews Cancer. 2023;23:193–215. [DOI](https://doi.org/10.1038/s41568-022-00544-4)

- Hanahan D, Weinberg RA. Hallmarks of Cancer: The Next Generation. Cell. 2011;144:646–674. [DOI](https://doi.org/10.1016/j.cell.2011.02.013)

- Bailey MH, et al. Comprehensive Characterization of Cancer Driver Genes and Mutations. Cell. 2018;173:371–385.e18. [DOI](https://doi.org/10.1016/j.cell.2018.02.060)

- AACR Project GENIE Consortium. AACR Project GENIE: Powering Precision Medicine through an International Consortium. Cancer Discovery. 2017;7:818–831. [DOI](https://doi.org/10.1158/2159-8290.CD-17-0151)

- American Association for Cancer Research. FDA Approvals in Oncology: July–September 2026. 2026. [AACR](https://www.aacr.org/blog/2026/10/05/fda-approvals-in-oncology-july-september-2026/)

- OncLive. FDA Approves Giredestrant Plus Everolimus for ER+/HER2–, ESR1-Mutated Metastatic Breast Cancer. 2026. [OncLive](https://www.onclive.com/view/fda-approves-giredestrant-plus-everolimus-for-er-her2-esr1-mutated-metastatic-breast-cancer)

- ASCO Post. FDA Grants Accelerated Approval to Neladalkib for ALK-Positive NSCLC. 2026. [ASCO Post](https://www.ascopost.com/articles/2026/11-november/fda-grants-accelerated-approval-to-neladalkib-for-alk-positive-nsclc/)

- OncLive. FDA Approves Bezuclastinib Plus Sunitinib for Previously Treated GIST. 2026. [OncLive](https://www.onclive.com/view/fda-approves-bezuclastinib-plus-sunitinib-for-previously-treated-gist)

- cBioPortal for Cancer Genomics. TCGA PanCancer Atlas studies and SU2C/PCF Metastatic Prostate Adenocarcinoma 2019 (public API, accessed 2026-12-23). [cBioPortal](https://www.cbioportal.org/)

- U.S. FDA. FDA grants accelerated approval to tirabrutinib for primary central nervous system lymphoma. 2026. [FDA](https://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-tirabrutinib-primary-central-nervous-system-lymphoma)

- OncLive. First-Line Camizestrant Plus Palbociclib Misses PFS End Point in ER+/HER2– Advanced Breast Cancer. 2026. [OncLive](https://www.onclive.com/view/first-line-camizestrant-plus-palbociclib-misses-pfs-end-point-in-er-her2-advanced-breast-cancer)

- OncLive. Final EMBER-3 Analysis Shows Numerical OS Gain With Imlunestrant in ESR1-Mutated Breast Cancer. 2026. [OncLive](https://www.onclive.com/view/final-ember-3-analysis-shows-numerical-os-gain-with-imlunestrant-in-esr1-mutated-breast-cancer)

- OncoDaily. TRADE-DXd Trial: 0% Objective Response Rate With Dato-DXd After T-DXd in Breast Cancer. 2026. [OncoDaily](https://oncodaily.com/breast-oncology/trade-dxd-trial)


---

内容版本：2026.Q4.2（证据截止2026-12-23）。下次更新建议：2027.Q2，重点复核 FDA 标签、临床阶段和公司交易状态。
