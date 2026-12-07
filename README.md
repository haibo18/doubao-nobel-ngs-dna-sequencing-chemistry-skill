# 下一代 DNA 测序化学：可逆终止子合成测序与大规模并行短读长阵列

- 日期 / date: 2026-12-07 13:11 (Asia/Shanghai)
- 学科 / field: Chemistry（化学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

第二代大规模并行 DNA 测序（NGS）把基因组测序从昂贵、低速的少数实验室技术，变成快速、低成本、可并行处理海量模板的常规工具。其化学内核是合成测序（sequencing by synthesis, SBS）：以固定在固相表面的 DNA 模板为骨架，由 DNA 聚合酶逐轮掺入带荧光标记的可逆终止核苷酸；每一轮只掺入一个可识别碱基，经成像读取荧光信号后脱保护、去终止，再进入下一轮。多条短读长在克隆阵列上并行延伸，随后经生物信息学比对组装成全基因组序列。

关键人物与里程碑（据公开资料核实）：

- Shankar Balasubramanian（剑桥大学 Yusuf Hamied 化学系 Herchel Smith 医药化学教授，CRUK 剑桥研究所高级组长）与 David Klenerman（剑桥大学化学系）在 1990 年代中期以荧光标记核苷酸，在单分子水平观察聚合酶在固定化模板上的合成运动；1997 年夏，两人在实验室与一次酒吧讨论中形成固相可逆终止子、克隆阵列与并行短读长 SBS 的构想。
- Pascal Mayer 在日内瓦（Glaxo-Wellcome、Serono 研究所及衍生公司 Manteia Predictive Medicine，任首席科学官）完成基于 DNA 菌落（colony）的大规模并行合成测序初始开发；2004 年 Manteia 及其知识产权被 Solexa 收购。
- Balasubramanian 与 Klenerman 联合创立 Solexa 以把技术产品化；Illumina 于 2007 年收购 Solexa，该体系即 Solexa–Illumina NGS。
- 平行路线为纳米孔测序：Hagan Bayley（牛津大学化学系化学生物学教授）2005 年联合创立 Oxford Nanopore Technologies；早期学术知识产权涉及 Dan Branton、David Deamer、Mark Akeson 等；纳米孔以跨孔电流阻断变化识别穿过孔道的碱基与聚合物，提供超长读长的单分子路线。本课题主线为 SBS 化学，纳米孔仅作对照路线记录。

已获公开认可（不代表已获诺贝尔奖）：

- 2023 年 Clarivate 化学引文桂冠（Balasubramanian、Klenerman）。
- 2020 年度 Millennium Technology Prize（2021-05-18 颁奖；Balasubramanian、Klenerman）。
- 2022 年度生命科学突破奖（2021-09-09 宣布；Balasubramanian、Klenerman、Mayer）。
- 2024 年 Canada Gairdner International Award（Balasubramanian、Klenerman、Mayer）。
- 2026 年 Wolf Prize in Chemistry（Klenerman、Mayer、Balasubramanian），理由为“开发面向基因组医学的、有广泛影响的低成本大规模 DNA 测序方法”。
- 荣誉：Balasubramanian 2017 年新年授勋爵士、2018 年获皇家学会皇家奖章；Klenerman 2019 年新年授勋爵士。

## 待解命题

本仓库把该课题登记为开放目标，而非已完成的证明。可形式化表述的核心问题是：在固相克隆阵列上，可逆终止子核苷酸的逐轮掺入—成像—脱保护循环，能否在给定读长、通量与错误率约束下稳定区分四类碱基，并支持全基因组比对组装。当前 Topic.lean 仅给出开放命题骨架（candidateStatement : Prop := True），证明以 sorry 标记，未在云端对照 Mathlib 编译验证。

## 预期贡献

若相关化学与仪器路线进一步成熟，预期价值包括：更低成本、更高通量与更长读长的基因组测序；遗传病、肿瘤与感染性疾病的分子诊断；表观遗传修饰碱基与核酸二级结构的化学解码；以及群体基因组学、精准医疗与农业/病原基因组研究中的规模化应用。

## 局限与风险

- 证据边界：以上为公开研究热度、里程碑论文与既有奖项记录的整理，不构成获奖预测，也不代表本仓库贡献了原创科研成果。
- 学科归属存在争议：测序技术横跨化学（核苷酸、荧光标记、可逆终止化学）、仪器工程、分子生物学与生物信息学，诺奖归属可能在化学与生理学或医学之间调整。
- 技术为多团队、多机构整合产物：SBS 化学、克隆扩增、光学成像、碱基识别算法与公司化推进分属不同贡献者；三人限额下的人选组合存在不确定性。
- 与已获奖方法学相邻：测序与聚合酶链式反应等方法学曾获化学奖，后续是否再次授予测序方向，无法由公开资料推断。
- 纳米孔与 SBS 是基于不同物理化学原理的路线，本仓库不对纳米孔独立主张获奖地位。

## 关键资料 References

- University of Cambridge, “Journeys of discovery: Shankar Balasubramanian, David Klenerman and rapid genome sequencing”: https://www.cam.ac.uk/stories/journeysofdiscovery-rapidgenomesequencing
- Gairdner Foundation, 2024 Canada Gairdner Award Winners (Balasubramanian, Klenerman, Mayer; Solexa-Illumina NGS): https://www.gairdner.org/resource-hub/2024-canada-gairdner-award-winners-announced
- Gairdner Foundation, Shankar Balasubramanian winner profile: https://www.gairdner.org/winner/shankar-balasubramanian
- Millennium Technology Prize, 2020 award to Balasubramanian and Klenerman: https://millenniumprize.org/news-articles/news/dna-sequencing-pioneers-win-the-2020-millennium-technology-prize/
- Wolf Foundation, 2026 Wolf Prize in Chemistry (Klenerman, Mayer, Balasubramanian): https://wolffund.org.il/category/%D7%A0%D7%95%D7%A9%D7%90/%D7%9B%D7%99%D7%9E%D7%99%D7%94/
- CORDIS/ERC, Five EU-backed researchers win the 2026 Wolf Prize (Chemistry: Balasubramanian, Klenerman, Mayer): https://www.cordis.europa.eu/article/id/467872-five-eu-backed-researchers-win-the-2026-wolf-prize
- Illumina, History of Illumina Sequencing and Solexa Technology: https://www.illumina.com/science/technology/next-generation-sequencing/illumina-sequencing-history.html
- University of Oxford, Hagan Bayley Buchanan Medal (founding Oxford Nanopore): https://www.ox.ac.uk/news/2023-08-30-oxford-scientists-honoured-four-royal-society-awards
- Oxford Nanopore Technologies, Company history: https://nanoporetech.com/about-us/history

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：与中文章节逐条对齐的英文版。
- Topic.lean：Lean 4 开放命题骨架（namespace NobelDaily）。
- lakefile.toml：Lake 工程配置，库名 NobelDaily。
- lean-toolchain：工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略构建产物。
- CHANGELOG.md：版本变更记录（中英双语）。

## 诚实边界与许可

- “有望获奖”是基于公开热度、影响力与既有里程碑的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。
- 本仓库不存储、不提交任何凭证、令牌或密码。
- 许可：Apache-2.0。
