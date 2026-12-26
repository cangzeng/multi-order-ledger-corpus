# QUESTION-TRIAGE — 2026-12-26

## 判据

按附件《提示词模板：语料仓 → 三册分流登记》（2026-12-10）顺序裁定：

1. 是否依赖尚未释放的观测数据？——否（本系列全部为纯数学/组合/序理论文本）。
2. 是否含物理测量、方向判定、冻结输入切片与容差带（`frozen_window` / `tolerance_band` / `direction_stipulations` / `cut_registration`）？——否。
3. 命题是否关于结构、数、组合、算法可判定性，并可在精确有理数/有限枚举/证明见证上核验？——是。

因此 19 条全部进入数学册；物理册 0 条、证伪册 0 条。没有把 `programmatic` / “未运行”标签当开放问题，
没有把外部锚点通过当数学内容核验。

## 活跃问题清单（19 条，全部数学册）

| QID | 卷 | 文本行 | 引文前缀 | 成熟度 |
|---|---|---:|---|---|
| QMO-01 | A | 594 | `How many positive weighted linear scalars are required to cover all` | A1-artifact open |
| QMO-02 | B | 531 | `minimum number of deleted edges and the minimum number of deleted elements is not` | A1-artifact open |
| QMO-03 | B | 533 | `The general formula for the majority cycle ratio of three or more` | A1-artifact open |
| QMO-04 | C | 990 | `numbers in the background of all 2 ^ {n × n} relationships where n ≥4` | QMO-04: T1-recompute half-product + A1-artifact open |
| QMO-05 | C | 993 | `on the cardinality of infinite partial order` | A1-artifact open |
| QMO-06 | E | 1996 | `standard examples, weighted form backgrounds, and counts of linear extensions on` | A1-artifact open |
| QMO-07 | F | 1867 | `there is still an unfinished task in the classification of extremely small backgrounds on` | A1-artifact open |
| QMO-08 | F | 1882 | `feasible domain for pairwise distance tensors of four or more orders` | A1-artifact open |
| QMO-09 | F | 1905 | `voters prefer a one-dimensional distribution based on ideology or have correlations` | A1-artifact open |
| QMO-10 | F | 1936 | `background count as n given the number of concepts k` | A1-artifact open |
| QMO-11 | H | 1376 | `This article does not provide an elementary closed form for k ≥3` | A1-artifact open |
| QMO-12 | H | 1384 | `the monotonicity problem of p (k, n) with respect to k has not been solved.` | A1-artifact open |
| QMO-13 | H | 1404 | `standard form, and embedding number of general families have not yet been solved.` | A1-artifact open |
| QMO-14 | I | 1761 | `the stability radius of Theorem 5.2 is a sufficient condition` | A1-artifact open |
| QMO-15 | H | 1405 | `boundary of the completeness and necessity of general location conditions` | A1-artifact open |
| QMO-16 | K | 1722 | `complete spectrum of the coverage number in the open set of general positions has not` | A1-artifact open |
| QMO-17 | K | 1725 | `decreases but the coverage strictly increases, and when the coverage also remains at the` | A1-artifact open |
| QMO-18 | K | 1711 | `no general classification for closed families with a complement size of six or` | A1-artifact open |
| QMO-19 | K | 1716 | `separated the special ternary set counting term e (K), and how to generalize e (K) as a` | A1-artifact open |

- 19 条均登记为 `A1-artifact`（`ARTIFACT_OPEN` / material debt：问题、验收谓词、缺失项齐，缺的是证明/分类/见证工件）。
- QMO-04 另附 `T1-recompute` 半成品（n≤4 全枚举，`ADMISSIBLE` only for the finite census），
  已在 `data/run-proof.json` 落收据；一般 n≥4 的闭式仍是开放问题。
- 未建立或未声称任何物理/证伪行。

## 后续卷已关闭或已收窄的条目（不重复开行）

| 原卷条目 | 原卷位置 | 后续处理 | 去向 |
|---|---|---|---|
| C 附录 J(1)：一般有限格概念格的最简背景 | C 卷附录 J | E 卷 §8.3 与 Theorem 1/2 给出最小对象数/属性数与唯一性 | 关闭，不登记 |
| C 附录 J(4)：标准例 S_n 的线性扩张闭式 | C 卷附录 J | E 卷 Theorem 6 给出矩形标准例 P_{r,s} 的精确计数（含 S_n） | 关闭，不登记 |
| D 开放问题：三序 Kendall 上界对一般 m 的可达性 | D 卷附录 L Question 7 | E 卷 Theorem 8 证明对每个 m≥2 存在三序达到上界 | 关闭，不登记 |
| E §8.3(1)：R² 之外的 Pareto 覆盖路径闭式 | E 卷 §8.3 | R² 已由 E 卷 Theorem 6/7 处理；高维一般前沿仍开放 | 收窄为 QMO-01 |
| E §8.3(2)：单边最小背景计数 | E 卷 §8.3 | F 卷 Theorem 3.1/3.2 解决计数；单边分类/冗余列/Aut(L) 轨道仍开放 | 收窄为 QMO-07 |
| E §8.3(3)：删边/删点、多数循环比、无限偏序 DM 基数 | E 卷 §8.3 | 三条分别为 B 卷与 C 卷已列开放问题 | 分别并入 QMO-02、QMO-03、QMO-05 |
| F § open boundaries：s≥d 正权覆盖精确值 | F 卷开放边界 | G 卷 Theorem 5.1 对一般 s≥d 给出 ceil(s/d) 构造与界 | 关闭，不登记 |
| F § open boundaries：n≥5 概念数全分布（一部分） | F 卷开放边界 | G 卷给出近顶端空桶与等号类计数；全分布闭式仍开放 | 并入 QMO-04 |
| H § open boundaries(3)：中间预算 n≤m≤2n−2 极值族分类 | H 卷开放边界 | J/K 逐步处理四缺失、五缺失；L 卷全预算阶梯 B(n,b) 与等号族 H(s,T) 完成极值分类 | 关闭，不登记（≠ K 的六缺失全分类） |
| I outstanding accounts(2)：中间预算极值分类 | I 卷遗留账目 | L 卷全预算阶梯完成极值分类 | 关闭，不登记 |
| J §6.3：补集大小五及以上的分类 | J 卷 §6.3 | K 卷完成五缺失十九类分类与计数 | 五缺失关闭；≥6 留在 QMO-18 |
| J §6.3：h>d 且 ceil(s/d)=ceil(s/h) 是否必然严格升覆盖数 | J 卷 §6.3 | K 卷 Theorem 5.2 给出反例（并非必然严格上升），完整分类仍开放 | 收窄为 QMO-17 |
| J §6.3：必要充分稳定半径 | J 卷 §6.3 | I 卷已列同一问题，尚未解决 | 并入 QMO-14 |
| L §5.4“主定理未覆盖的账目” | L 卷 §5.4 | 是 L 卷主定理范围声明，不是新的未解问题；A–D 项大部分已由 E–K 关闭，剩余项已在本表/QMO 行覆盖 | 不另开行，避免把已解问题重复登记 |

## 备注

- 原卷 A 的第 (8) 条在 R² 情形已被 E 卷处理，故 QMO-01 明确只把更高维一般前沿留作活跃问题，并在摘要注明 R² 已解。
- 原卷 F 的“四个及以上选民公式”中，G/H 已给出一般 k 的阈值核展开与精确表；QMO-09 只保留 F 自己指出的“非独立均匀/相关偏好模型”边界，避免登记已被 G/H 处理的四选民问题。
- 原卷 G 未提出新的未解问题（其结论为近顶端概念空洞、链谱、Aut 计数、高维覆盖构造与符号权鲁棒性）；G 的结果作为 QMO-04/QMO-07/QMO-14 的背景引文，不单独开行。
