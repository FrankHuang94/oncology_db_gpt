# OncoAtlas — 癌症治疗前沿知识数据库

OncoAtlas 是一个 Markdown 版癌症治疗前沿知识数据库，面向具有生命科学本科基础的研究生、药物研发从业者和转化医学学习者。内容覆盖肿瘤生物学、免疫治疗、CAR-T、ADC、双抗、小分子靶向、蛋白降解、基因/细胞治疗、放射性药物、TME、新抗原疫苗、药企管线、FDA监管和市场格局。

## 阅读入口

- [总目录 Index](oncology-database/index.md)
- [高管速览 PDF 图解版（中文，66页，基于2026.Q4.2）](oncology-database/reports/OncoAtlas-executive-overview-zh.pdf)
- [数据目录](oncology-database/data/README.md)
- [药物数据库](oncology-database/data/drugs.md)
- [管线数据库](oncology-database/data/pipelines.md)
- [公司数据库](oncology-database/data/companies.md)
- [FDA 批准记录](oncology-database/data/fda_approvals.md)
- [术语缩写表](oncology-database/data/terms.md)

## 有链接的章节目录 Index

| 章号 | 章节 | 主要内容 |
| --- | --- | --- |
| 00 | [总览与导言](oncology-database/chapters/00-overview.md) | 癌症全球负担数据；现代癌症治疗体系框架；本数据库使用指南 |
| 01 | [癌症生物学基础](oncology-database/chapters/01-cancer-biology.md) | 癌症的分子基础；癌症的标志性特征；肿瘤异质性 |
| 02 | [肿瘤免疫治疗——免疫检查点抑制剂](oncology-database/chapters/02-immunotherapy.md) | 免疫检查点的生物学原理；已批准的免疫检查点抑制剂；临床应用与疗效 |
| 03 | [CAR-T细胞治疗](oncology-database/chapters/03-car-t.md) | CAR-T的结构与基本原理；CAR-T制备流程；已批准CAR-T产品 |
| 04 | [抗体药物偶联物（ADC）](oncology-database/chapters/04-adc.md) | ADC的结构与作用机制；连接子技术的演进；毒素载荷技术 |
| 05 | [双特异性抗体](oncology-database/chapters/05-bispecific.md) | 双特异性抗体的设计原理；T细胞衔接器；NK与髓系细胞衔接器 |
| 06 | [靶向小分子治疗](oncology-database/chapters/06-targeted-therapy.md) | 激酶抑制剂的代际演变；KRAS靶向突破；靶点—药物—适应症全景 |
| 07 | [蛋白降解技术（PROTAC与分子胶）](oncology-database/chapters/07-protac-deg.md) | PROTAC的原理与设计；主要E3连接酶；分子胶降解剂 |
| 08 | [基因治疗与细胞治疗](oncology-database/chapters/08-gene-therapy.md) | 基因治疗的递送系统；CRISPR在肿瘤学中的应用；TCR-T疗法 |
| 09 | [放射性药物治疗](oncology-database/chapters/09-radiopharm.md) | 放射性药物的基本原理；已批准放射性药物；PSMA靶向治疗革命 |
| 10 | [肿瘤微环境干预](oncology-database/chapters/10-tumor-microenv.md) | TME的组成与功能；巨噬细胞靶向策略；髓系来源抑制细胞 |
| 11 | [新抗原与个性化癌症疫苗](oncology-database/chapters/11-neoantigen.md) | 新抗原的生成与识别；个性化疫苗设计流程；临床里程碑与关键数据 |
| 12 | [主要药企管线与战略布局](oncology-database/chapters/12-pipelines.md) | 免疫肿瘤学巨头；ADC专注公司；CAR-T与细胞治疗格局 |
| 13 | [FDA政策与监管框架](oncology-database/chapters/13-fda-policy.md) | 肿瘤药物加速审批机制；加速批准争议与改革；生物标志物与伴随诊断政策；2025–2026年FDA批准回顾 |
| 14 | [前沿探索路线](oncology-database/chapters/14-emerging-routes.md) | 人工智能与药物发现；合成致死与DDR靶点；表观遗传学靶向治疗 |
| 15 | [市场格局与投资动态](oncology-database/chapters/15-market-landscape.md) | 全球市场规模与增长；重大并购交易；授权合作热点 |

## 仓库结构

```text
oncology-database/
├── index.md
├── README.md
├── chapters/
│   ├── 00-overview.md
│   └── ... 15-market-landscape.md
├── data/
│   ├── README.md
│   ├── drugs.md
│   ├── pipelines.md
│   ├── companies.md
│   ├── fda_approvals.md
│   └── terms.md
└── assets/
    ├── logo.svg
    └── favicon.svg
```

## 使用说明

- 直接在 GitHub 中打开 `README.md` 或 `index.md` 即可阅读。
- 每章为独立 Markdown 文件，便于复制、批注和版本比较。
- 原交互图表已转写为“图示说明”文字块；原 HTML 表格已转换为 Markdown 表格。
- 数据文件已转换为 Markdown 表格，便于在 GitHub 中直接浏览、搜索和引用。

## 如何刷新/更新整个数据库

建议每次更新按“先更新数据，再更新章节，最后校验链接”的顺序执行，避免章节正文和数据表记录不一致。

1. 拉取最新仓库状态：

   ```bash
   git pull origin main
   ```

2. 更新数据表文件：

   - `oncology-database/data/drugs.md`：新增或修订药物、靶点、适应症、关键试验和章节引用。
   - `oncology-database/data/pipelines.md`：更新临床阶段、试验编号、预计读出时间和合作方。
   - `oncology-database/data/companies.md`：更新公司管线、并购、授权和战略布局。
   - `oncology-database/data/fda_approvals.md`：更新 FDA 批准、撤销、适应症扩展和标签变化。
   - `oncology-database/data/terms.md`：补充新术语、缩写和中文解释。
   - `oncology-database/data/README.md`：如新增或删除数据表，需要同步更新数据目录。

3. 更新 Markdown 正文：

   - 总目录：`oncology-database/index.md`
   - 章节正文：`oncology-database/chapters/*.md`
   - 如果新增章节，需同时更新根目录 `README.md`、`oncology-database/README.md` 和 `oncology-database/index.md` 中的目录链接。

4. 执行本地校验：

   ```bash
   python3 - <<'PY'
   from pathlib import Path
   import re, sys

   files = [Path("README.md"), *Path("oncology-database").rglob("*.md")]
   required_data = [
       Path("oncology-database/data/drugs.md"),
       Path("oncology-database/data/pipelines.md"),
       Path("oncology-database/data/companies.md"),
       Path("oncology-database/data/fda_approvals.md"),
       Path("oncology-database/data/terms.md"),
   ]
   broken = []
   missing = [str(path) for path in required_data if not path.exists()]
   malformed = []
   for path in required_data:
       if path.exists():
           text = path.read_text(encoding="utf-8")
           if "| --- |" not in text:
               malformed.append(str(path))
   for file in files:
       text = file.read_text(encoding="utf-8")
       for match in re.finditer(r"\[[^\]]+\]\(([^)]+)\)", text):
           target = match.group(1).strip()
           if target.startswith(("http://", "https://", "mailto:", "#")):
               continue
           path = target.split("#", 1)[0]
           if path and not (file.parent / path).resolve().exists():
               broken.append(f"{file}: {target}")

   print(f"checked {len(files)} markdown files; broken relative links: {len(broken)}")
   print(f"required data files missing: {len(missing)}")
   print(f"data tables missing markdown separators: {len(malformed)}")
   for item in missing:
       print(f"missing data file: {item}")
   for item in malformed:
       print(f"malformed data table: {item}")
   for item in broken:
       print(item)
   sys.exit(1 if broken or missing or malformed else 0)
   PY
   ```

5. 提交并发布：

   ```bash
   git status -sb
   git add README.md oncology-database
   git commit -m "Refresh OncoAtlas database"
   git push origin main
   ```

更新原则：所有新增临床数据必须写明来源和数据截止时间；不确定信息使用 `[待核实]` 标注；涉及 FDA 批准、适应症、价格、公司交易和临床阶段的信息，应优先回到 FDA、ClinicalTrials.gov、公司公告和同行评议论文复核。

## 更新日志

### 2026.Q4.2（证据截止 2026-12-23）

- **增量更新**：补入2026-12-04至2026-12-23的进展，各章“关键进展”小节标题统一为“截至2026-12-23”，并将两次增量合并为“2026-11-13至2026-12-23增补”段落。
- **FDA决定（第13章）**：新增tirabrutinib加速批准（PCNSL，12-03；上一版误列为待决）、teclistamab单药前移（MajesTEC-9，12-10）、talquetamab联合皮下daratumumab±泊马度胺并单药转常规（MonumenTAL-3，12-10）、anito-cel（Zenddmya）加速批准（12-21，第三个BCMA CAR-T）；新增2027年PDUFA日历与2026年全年回顾。
- **与FDA官方清单逐项比对后的补录与更正**：补录Tregzi（Orca-T，2026-06-30）、Breyanzi滤泡性淋巴瘤与Tecelra转常规批准，以及2025年Grafapex、Gomekli、Enhertu（HER2低/超低表达）、Tevimbra食管鳞癌、Cabometyx神经内分泌瘤、Imfinzi MIBC、Vitrakvi与Zynyz转常规批准；更正Breyanzi边缘区淋巴瘤（2025-12-04）、Opdivo Qvantig（2024-12-27）、Tecartus转常规（2026-04-01）三处日期；补记tazemetostat撤市。
- **试验编号更正**：全部试验编号经ClinicalTrials.gov复核，更正ivonescimab、belrestotug、PNT2002、divarasib、FPI-2265、evorpacept六行指向错误试验的编号，补全多数原标`[待核实]`的编号，并更新已终止/完成项目的状态。
- **黑框警告复核**：药物表“黑框警告”列已与openFDA/DailyMed标签核对，清除全部待核实标记。
- **临床、交易与支付**：纳入ASH 2026与SABCS 2026数据；intismeran autogene获优先审评（PDUFA 2027-06-28）；HARMONi-3鳞癌队列PFS达标（补录，2026-11-30）；补录AbbVie–荣昌生物、BMS–恒瑞、AstraZeneca–迪哲等交易；2025年Enhertu与Lynparza销售额以公司公告核定；CMS IPAY 2028谈判价格与官方事实表核对并更正比较口径。
- **章节勘误**：第4章移除误列为TROP-2 ADC的TORL-1-23（靶点为CLDN6）；第1章表1-1原待核实单元格改以cBioPortal数据重算并以†标注口径；第7章核定tacabrutideg III期编号，并记录BMS将dezandrodeg移出管线。
- **数据表**：FDA批准记录158条，药物90条、管线103条、公司80条、术语189条。
- **定价勘误与图解版PDF（2026-12-30）**：第15章更正Medicare谈判年限（小分子满7年、生物药满11年可入选，约第9年和第13年执行谈判价），并补充罕见病条款；高管速览PDF更新为图解版（66页，新增17幅图解，附更正列表）。
- **待决事项**：zipalertinib（PDUFA 2027-02-27）、zanzalintinib+atezolizumab（2027-03-03）、camrelizumab+rivoceranib（2027-04-09）、varegacestat（2027-04-28）、mezigdomide（2027-05-13）、sac-TMT（2027-06-15）、intismeran autogene（2027-06-28）；完整清单见第13章表13-9。

### 2026.Q4.1（证据截止 2026-12-03）

- **增量更新**：在2026.Q4基础上补入2026-11-13至2026-12-03的进展；各章“关键进展（截至2026-12-03）”小节的事件表新增行，并增加“2026-11-13至2026-12-03增补”分析段落，过时表述（PDUFA待决、审评中等）已按实际结果改写。
- **FDA决定（第13章）**：新增5项肿瘤批准——durvalumab+enfortumab vedotin围手术期MIBC（VOLGA，11-13）、giredestrant联合依维莫司（evERA，11-16）及辅助单药（lidERA，11-23）、neladalkib加速批准（ALKOVE-1，11-17）、bezuclastinib+舒尼替尼GIST（PEAK，11-24）；ivonescimab美国BLA收到CRL（Summit 11-15公告，HARMONi的OS未达统计学显著）；补录上一版遗漏的pimicotinib批准（2026-11-10）与lurbinectedin二线SCLC加速批准撤回（2026-09-30）；新增FDA领导层、CNPV状态与早期IND指南草案等政策事件。
- **临床与交易**：cretostimogene III期PIVOT-006阳性、TroFuse-015达OS终点、sonesitatug vedotin获优先审评；Pfizer–Starna体内CAR-T、Bayer–翰森HS-20122、Lilly–Calytrix、Isomorphic Labs融资及与Merck合作等交易。
- **支付政策（第15章）**：CMS公布IPAY 2028谈判价格（2026-11-23，Erleada、Kisqali、Verzenio、Lenvima降43%–51%）；中国2026年版国家医保目录与商保创新药目录（2026-11-14，首个CAR-T进入基本医保）。
- **数据表**：FDA批准记录143条，药物84条、管线90条、公司76条、术语179条。
- **待决事项**：anito-cel（PDUFA 2026-12-23）、tirabrutinib R/R PCNSL（PDUFA 2026-12-18）、zanzalintinib+atezolizumab（2027-03-03）、camrelizumab+rivoceranib（2027-04-09）；ASH 2026年会（2026-12-12至15）与SABCS 2026晚于本次截止日，未纳入。

### 2026.Q4（证据截止 2026-11-12）

- **全部16章**：版本头尾更新为 2026.Q4；各章末新增“2025下半年—2026年关键进展（截至2026-11-12）”小节（事件表 + 分析段落 + 新增参考来源），并就地更新原有表格中的批准状态、临床阶段和公司归属。
- **监管（第13章）**：补全2025年下半年批准决定，新增“13.6 2026年FDA肿瘤学批准回顾”和“13.7 政策进展”（CNPV优先审评券、CRL公开、CAR-T REMS取消、加速批准转换与撤回、伴随诊断与LDT）。
- **代表性里程碑**：首个获批PROTAC（vepdegestrant，2026-05）与首个CELMoD（iberdomide，2026-08）；首个RAS(ON)抑制剂daraxonrasib获批胰腺癌（2026-08）；个体化mRNA疫苗intismeran autogene III期INTerpath-001达主要终点；全球首个实体瘤CAR-T（satri-cel，中国NMPA 2026-06）；HER2-TKD、ESR1突变、menin等新靶点药物集中获批；ADC全面前移至早期乳腺癌、一线TNBC和围手术期膀胱癌。
- **产业（第12、15章）**：新增2025年畅销肿瘤药Top 20、2025–2026年并购（含体内CAR-T与放射性药物整合）和授权交易（PD-(L)1×VEGF双抗浪潮），更新IRA与定价政策。
- **数据表**：FDA批准记录扩充至137条，药物80条、管线87条、公司72条、术语170条；修正了既有错误（如POINT Biopharma收购方应为Eli Lilly、Lunsumio占位日期、表1-1与表9-1截断）。
- **核实说明**：本次更新依据FDA公告、公司新闻稿、会议报道与同行评议文献；未能完全核实的信息以 `[待核实]` 标注，建议下次更新（2027.Q2）优先复核。

## 数据口径与责任边界

- 内容版本：2026.Q4.2（证据截止 2026-12-23）；各章“2025下半年—2026年关键进展”小节与数据表同步更新至 2026-12-23。
- 药物、临床试验、FDA 批准和公司信息优先参考 FDA、ClinicalTrials.gov、公司公告、NEJM、Nature、Lancet、JCO 等来源。
- 本项目仅供教育和研究使用，不构成医疗建议、投资建议或监管意见。

## 许可证

MIT License。
