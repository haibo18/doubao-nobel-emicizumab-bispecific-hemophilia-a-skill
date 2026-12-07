# emicizumab 双特异性抗体治疗血友病 A（FIXa–FX 桥接模拟 FVIIIa）

- 日期 / date: 2026-12-07 20:11 (Asia/Shanghai)
- 学科 / field: Physiology or Medicine（生理学或医学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

血友病 A 是一种 X 连锁隐性遗传的凝血因子 VIII（FVIII）缺乏或功能缺陷疾病。传统 FVIII 替代治疗需每周多次静脉输注；在重型患者中约 20–30% 会产生中和性抗 FVIII 抑制物（inhibitors），此后只能依赖旁路药物（如活化凝血酶原复合物 aPCC、重组人凝血因子 VIIa），出血控制仍不充分，治疗负担沉重。

emicizumab（研发代号 ACE910 / RG6013，商品名 Hemlibra）是一种人源化重组双特异性 IgG 单抗：一个抗原结合臂结合活化凝血因子 IX（FIXa），另一个臂结合凝血因子 X（FX），把二者在空间上拉近，模拟 FVIIIa 的辅因子桥接功能，使 FIXa 能够激活 FX 生成 FXa，从而恢复凝血级联反应。该机制独立于患者自身 FVIII 水平，也不被已存在的 FVIII 抑制物中和。

关键研究者与机构：Kunihiro Hattori（原中外制药 Chugai）、Takehisa Kitazawa（中外制药 Chugai Pharmaceutical）、Tomoyuki Igawa（中外制药 / Chugai Pharmabody Research，新加坡）。团队于 2000 年前后提出构想，历经约十年蛋白工程化完成分子设计；分子由中外制药原创，罗氏（Roche）与基因泰克（Genentech）共同开发。

里程碑证据（均来自公开文献与监管记录，详见 References）：

- 2012 年，Kitazawa 等报道候选双抗在食蟹猴血友病 A 模型中纠正止血缺陷（综述记载）。
- 2016 年 5 月，Shima 等报告 1/2 期开放标签剂量爬坡研究，纳入含或不含抑制物的重型血友病 A 患者；各剂量下安全有效，年出血率（ABR）较既往出血显著下降，约 73% 受试者无出血事件。
- HAVEN 1（III 期，≥12 岁含抑制物患者，共 109 名男性）：结果发表于《新英格兰医学杂志》2017 年，DOI 10.1056/NEJMoa1703068。与按需使用旁路药物相比，emicizumab 预防使治疗性出血率下降 87%（RR 0.13，p<0.0001）；个体内对比既往预防性旁路药物，出血率下降 79%。
- HAVEN 3（无抑制物患者）：结果发表于《新英格兰医学杂志》2018 年，DOI 10.1056/NEJMoa1803550。
- 2017 年 11 月 16 日，美国 FDA 首批 emicizumab（商品名 Hemlibra），用于伴 FVIII 抑制物的血友病 A 患者常规预防；2018 年起在日本、欧盟等地获批。它是首个获 FDA 批准用于治疗用途的双特异性 IgG 抗体。据 2026 年 Lasker 奖口径，该药已在 120 多个国家获批，全球逾 30,000 人使用。

该方向获 2026 年 Lasker–DeBakey 临床医学研究奖（Hattori / Kitazawa / Igawa）。截至本仓库建仓时，emicizumab 与该双抗工程方向尚未获得诺贝尔生理学或医学奖。

## 待解命题

核心开放目标：将“一个双特异性桥接抗体在 FIXa 与 FX 之间重现 FVIIIa 的辅因子活性，并在存在 FVIII 抑制物的条件下恢复止血”这一机制陈述，形式化为可检验的命题；在给定结合亲和力、空间取向与凝血因子浓度区间内，其促凝血（生成 FXa）效应与安全边界如何界定。

本仓库 Topic.lean 仅给出开放命题占位（candidateStatement），证明以 sorry 标记，属于未完成的开放目标，不代表已完成证明。

## 预期贡献

- 临床转化：为血友病 A、尤其是已产生 FVIII 抑制物的患者提供皮下给药、长半衰期、低输注负担的预防方案，减少关节损伤与致命性出血。
- 方法学范式：双特异性 IgG 的臂间配对、亲和力平衡、药代动力学与成药性工程，为其他凝血通路、免疫检查点及跨靶点双抗设计提供可借鉴的蛋白设计框架。

## 局限与风险

- 证据强度：疗效与安全性结论以已发表的 HAVEN 系列试验、监管批准标签与上市后真实世界数据为准；长期结局、儿童及罕见表型人群的数据仍在积累。
- 安全风险：emicizumab 存在血栓栓塞事件与血栓性微血管病风险，尤其与 aPCC 等旁路药物联用时需严格监测；双抗工程化的免疫原性、成药性与可制造性边界仍需个案评估。
- 机制边界：本课题聚焦抗体工程与凝血机制，不替代临床诊断与用药决策。

## 关键资料 References

- Shima M, et al. Emicizumab Prophylaxis in Hemophilia A with Inhibitors (HAVEN 1). New England Journal of Medicine, 2017. DOI: 10.1056/NEJMoa1703068. https://www.nejm.org/doi/full/10.1056/nejmoa1703068
- Emicizumab Prophylaxis in Patients Who Have Hemophilia A without Inhibitors (HAVEN 3). New England Journal of Medicine, 2018. DOI: 10.1056/NEJMoa1803550. https://www.nejm.org/doi/pdf/10.1056/NEJMoa1803550
- Lasker Foundation. Bispecific antibody for treating hemophilia A — 2026 Lasker–DeBakey Clinical Medical Research Award. https://laskerfoundation.org/winners/bispecific-antibody-for-treating-hemophilia-a/
- Lasker Foundation. 2026 Winners. https://laskerfoundation.org/winners/2026-winners/
- Genentech press release, 2017-11-16: FDA Approves Genentech’s Hemlibra (emicizumab-kxwh) for Hemophilia A with Inhibitors. https://www.gene.com/media/press-releases/14690/2017-11-16/fda-approves-genentechs-hemlibra-emicizu
- Flaumenhaft R. Discovery and development of a bispecific antibody for the treatment of hemophilia. PNAS, 2026. https://www.pnas.org/doi/pdf/10.1073/pnas.2622459123?download=true
- Novel therapeutics for hemophilia and other bleeding disorders. Blood (ASH), 2018;132(1):23. https://ashpublications.org/blood/article-pdf/132/1/23/1406380/blood743385.pdf

## 仓库结构

- README.md：中文摘要（本文件）
- README.en.md：英文摘要，与中文章节逐条对齐
- Topic.lean：Lean 4 开放命题占位（namespace NobelDaily）
- lakefile.toml：Lake 工程配置，lean_lib 名为 NobelDaily
- lean-toolchain：Lean 工具链版本
- .gitignore：忽略构建产物与清单文件
- CHANGELOG.md：版本变更记录（中英双语）

## 诚实边界

“有望获奖”是基于公开研究热度、影响力与既有里程碑证据作出的选题判断，不构成对诺贝尔奖获奖结果的预测，也不代表本仓库贡献了原创科研成果。云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 标记开放目标，不代表已完成证明。本仓库不存储、不提交任何凭证、token 或密码。

## 许可 / License

本仓库代码与文档采用 Apache-2.0 许可证。
