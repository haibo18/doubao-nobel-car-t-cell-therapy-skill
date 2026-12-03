# CAR-T 嵌合抗原受体 T 细胞疗法：工程化自体 T 细胞靶向肿瘤抗原

- 日期 / date: 2026-12-04 00:09 (Asia/Shanghai)
- 学科 / field: 生理学或医学（Physiology or Medicine）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

CAR-T（Chimeric Antigen Receptor T-cell，嵌合抗原受体 T 细胞）疗法属于细胞免疫治疗：从患者体内分离 T 细胞，在体外通过基因工程为其装上识别肿瘤表面抗原的嵌合抗原受体（CAR），扩增后回输体内，定向清除靶抗原阳性的肿瘤细胞，常被称为“活的细胞药物”。

已核实的发展脉络：

- 1989 年，以色列魏茨曼研究所（Weizmann Institute）的 Zelig Eshhar 首次提出嵌合抗原受体概念（早期称 “T-body”），将抗体来源的识别分子安装到 T 细胞受体上。
- 第一代 CAR 仅含 T 细胞受体胞内信号域，T 细胞增殖与持久应答不足；1990 年代，Michel Sadelain（时任纪念斯隆凯特琳癌症中心，后任职哥伦比亚大学）设计并制备含 CD28 共刺激分子的第二代嵌合受体，并开创性地将逆转录病毒载体用于哺乳动物细胞基因工程。
- Carl June（宾夕法尼亚大学医学院）团队将 CD19 CAR-T 推进到临床转化阶段。
- 2012 年，Emily Whitehead 成为全球首位接受 CD19 CAR-T 治疗的儿童急性淋巴细胞白血病（ALL）患者，此后长期无瘤生存，成为该技术的标志性临床案例。
- 2017 年 8 月 30 日，美国 FDA 批准全球首个自体 CAR-T 疗法 tisagenlecleucel（Kymriah，曾用名 CTL019，诺华），用于 25 岁以下复发或难治性 B 细胞前体 ALL；2018 年 5 月 1 日，其第二适应证——复发或难治性弥漫性大 B 细胞淋巴瘤（DLBCL）成人患者——获批。
- 2017 年第二款产品 Yescarta（axicabtagene ciloleucel，Kite Pharma）获批，用于成人复发或难治性大 B 细胞淋巴瘤，是首个用于非霍奇金淋巴瘤的 CAR-T 产品。
- 截至 2024 年，FDA 已批准多种 CAR-T 产品，覆盖 B 细胞 ALL、大 B 细胞淋巴瘤、滤泡性淋巴瘤、套细胞淋巴瘤、慢性淋巴细胞白血病和多发性骨髓瘤等血液系统恶性肿瘤；研究方向进一步向实体瘤与自身免疫病拓展。

荣誉与认可（公开资料）：Sadelain 曾获 Cancer Research Institute 科利奖、约翰斯·霍普金斯大学 Passano 奖、Pasteur-Weizmann/Servier 国际奖、法国科学院奖章等，并当选美国国家医学院、美国艺术与科学院、法国国家医学科学院院士。截至本课题建仓，CAR-T 方向尚未获得诺贝尔生理学或医学奖。

## 待解命题

核心开放问题：在给定靶抗原与 CAR 结构（胞外识别域、跨膜域、共刺激域组合）的条件下，如何设计受体与制备方案，使回输的 CAR-T 细胞在患者体内维持长期抗肿瘤应答，同时把细胞因子释放综合征（CRS）与神经毒性控制在可管理范围内。

形式化占位（纯文本表述，不含未证明的数学结论）：

- 靶点特异性：CAR 仅识别靶抗原阳性细胞，对正常组织低交叉反应。
- 持久性：CAR-T 细胞在体内扩增并维持效应/记忆状态。
- 安全性：CRS 与神经毒性的发生强度与持续时间可控。

本仓库 `Topic.lean` 仅以 `True` 占位记录这一开放命题，`sorry` 表示证明目标尚未完成。

## 预期贡献

若相关机制与设计问题被进一步阐明，可能带来：

- 更可预测的受体设计规则，提升血液肿瘤缓解率与长期无病生存比例；
- 更可控的毒性管理路径，降低重症 CRS 与神经毒性发生率；
- 向实体瘤、自身免疫病等新适应证拓展的工程化基础；
- 对 T 细胞工程、基因递送与肿瘤免疫交叉领域的方法学积累。

## 局限与风险

- 现有疗效证据主要来自血液肿瘤；实体瘤受靶点选择、抗原异质性与免疫抑制微环境等屏障限制，突破仍在研究中。
- CRS、神经毒性等严重不良反应是该类疗法的主要安全风险，获批产品标签通常带黑框警告并配套风险评估与减轻策略（REMS）。
- 个体化自体制备周期、成本与生产质控仍是规模化应用的现实约束。
- 本仓库只梳理公开研究脉络与待解问题，不构成对任何具体产品疗效、安全性或预后的临床结论。

## 关键资料 References

- 科技导报：全球首个“CAR-T”疗法获批上市（Kymriah，2017-08-30）。http://m.toutiao.com/group/6496712610874917390/
- 抖音百科：CAR-T 定义、历史沿革与获批适应证。https://m.baike.com/wiki/CAR-T/7441772045056786484
- 中国医药报：Kymriah 与 Yescarta 获批情况、CRS 与神经毒性风险及 REMS。http://m.toutiao.com/group/6711118906364264968/
- 上海科技大学：Michel Sadelain 简介及学术荣誉（哥伦比亚大学 / 纪念斯隆凯特琳）。https://www.shanghaitech.edu.cn/2026/1105/c15106a1129595/page.htm
- Harvard Business School 案例：Eshhar “T-body” 起源与 Sadelain 第二代 CD28 共刺激受体。https://www.hbs.edu/ris/Publication%20Files/21-035_32441a87-a6c1-42e5-a6ab-ddd81d3b0e48.pdf
- 科普中国：Emily Whitehead 2012 年首例儿童 ALL 案例与全球获批适应证。https://www.kepuchina.cn/article/articleinfo?ar_id=762971
- 福建省肿瘤医院：CAR-T 从血液肿瘤向实体瘤拓展的公开报道。https://www.fjzl.com.cn/xwzx/202611/t20261127_20808.htm

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：与中文章节逐条对齐的英文摘要。
- `Topic.lean`：Lean 4 开放命题 stub（`sorry` 未完成证明）。
- `lakefile.toml`：Lake 工程配置，库名 `NobelDaily`。
- `lean-toolchain`：固定 Lean 工具链版本。
- `.gitignore`：忽略构建产物。
- `CHANGELOG.md`：版本变更记录。

## 诚实边界与许可

“有望获奖”是基于公开研究热度、影响力与既有奖项认可的选题判断，不构成对诺贝尔奖获奖结果的预测，也不代表本仓库提出了原创科研成果或临床结论。云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。本仓库不包含任何凭证、token 或密码，也不应将其写入文件或提交信息。

本仓库代码与文本以 Apache-2.0 许可证发布；所引用文献与产品名称归各自权利人所有。
