# QUESTIONS.md — multi-order-ledger corpus, candidate questions

This file lists candidates only. Status is in the register, not here.

All 19 candidates route to the mathematics ledger. Routing rationale and closed/superseded items are in `docs/QUESTION-TRIAGE-2026-12-26.md`.

## QMO-01 (A) — 一般非凸 Pareto 前沿的正权线性标量覆盖数

Source: `attachments/text/ATT-01.md`, line 594, quote-prefix "How many positive weighted linear scalars are required to cover all".

Section label in source: A item (8) Open question.

Question: A 卷在结论第 (8) 条留问：覆盖一个非凸 Pareto 前沿上的全部 Pareto 点需要多少个正权线性标量？覆盖数与凸包层数或前沿上的非支撑点数之间是否存在统一上界？A 卷明确未给出结论。E 卷 §8.3 指出 R² 情形已由该卷处理：存在非支撑点时正权族无法覆盖全部 Pareto 点，只覆盖支撑点时沿凸多边形边走；更高维一般前沿的公式仍未建立。

English: Volume A, conclusion item (8), asks how many positive-weight linear scalars are required to cover all Pareto points of a non-convex Pareto front, and whether there is a unified upper bound in terms of convex-hull layers or non-support points. Volume A leaves this without a conclusion. Volume E §8.3 records that the planar R² case is settled there (non-support points make literal coverage by positive weights impossible; supported points reduce to a path formula), while the higher-dimensional general-front formula is left open.

Receipt / acceptance: A proof of an exact formula or tight upper bound for the positive-weight linear-scalar cover number on general (at least R^n, n≥3) non-convex Pareto fronts, or an explicit family showing any proposed bound fails, with reproducible verification of the supporting separation facts.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-02 (B) — k 个偏序并图恢复无环性的删边数与删点数关系

Source: `attachments/text/ATT-02.md`, line 531, quote-prefix "minimum number of deleted edges and the minimum number of deleted elements is not".

Section label in source: B item (9) Open question.

Question: B 卷在结论第 (9) 条留问：对 k 个偏序的并图，在允许删除关系以恢复无环性时，最少删除边数与最少删除元素（删点）数之间的关系没有给出。该问题只要求对给定 k 偏序族确定两种恢复无环性的最小删除代价之间的关系。

English: Volume B, conclusion item (9), asks for the relation between the minimum number of deleted edges and the minimum number of deleted elements (vertices) when one is allowed to delete relations to restore acyclicity of the union of k partial orders; the volume does not give that relation.

Receipt / acceptance: A proof of the exact relation (equality, inequalities with matching examples, or a complexity/characterisation theorem) between minimum edge deletions and minimum element deletions for k partial orders, or a verified family separating any proposed relation.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-03 (B) — 三个及以上备选方案的多数循环比一般公式

Source: `attachments/text/ATT-02.md`, line 533, quote-prefix "The general formula for the majority cycle ratio of three or more".

Section label in source: B item (9) Open question.

Question: B 卷在结论第 (9) 条同时留问：三个及以上备选方案的多数循环比的一般公式没有给出；B 卷只给出 n=3 的精确计数。问题针对一般备选方案数 n 的多数循环比/循环概率公式（不仅是 n=3 的固定计数）。

English: Volume B, conclusion item (9), also leaves open a general formula for the majority-cycle ratio for three or more alternatives; only the exact count for n=3 is provided. The problem asks for the ratio/probability for general number n of alternatives, not only the fixed n=3 count.

Receipt / acceptance: A proof of a general formula for the majority-cycle ratio for arbitrary number n≥4 of alternatives (with specified voter model and k), or an explicit disproof of a proposed formula via exact enumeration/witness at a named (n,k) with reproducible verification.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-04 (C) — n×n 布尔背景的概念数分布闭式（n≥4）

Source: `attachments/text/ATT-03.md`, line 990, quote-prefix "numbers in the background of all 2 ^ {n × n} relationships where n ≥4".

Section label in source: C Appendix J unresolved problem (2).

Question: C 卷附录 J 第 (2) 条留问：在所有 2^{n×n} 个 n×n 关系背景（n≥4）中，概念数分布是否存在闭式？C 卷只验证 n≤3 的完整分布以及 n=4 的总数，不声称分布公式。F 卷将 n=5 的 2^25 矩阵不可直接枚举列为同一分布问题；G 卷给出了靠近顶端的部分空洞结果。本语料附 n≤4 全枚举半成品：65536 个 4×4 背景中概念数分布为 1:1, 2:225, 3:2500, 4:9650, 5:15864, 6:17640, 7:8784, 8:6936, 9:2304, 10:1320, 12:288, 16:24，空桶为 11,13,14,15，峰值在 6、7，近顶端桶 12 的个数 288，最大桶 16 的个数 24。

English: Volume C, Appendix J item (2), asks whether there is a closed form for the distribution of concept numbers over all 2^{n×n} n×n Boolean contexts for n≥4; Volume C verifies the full distribution only for n≤3 and the total at n=4, and does not claim a distribution formula. Volume F records the n=5 2^25 matrix enumeration as the same distribution problem; Volume G settles some near-top empty-bucket structure. A finite n≤4 census is attached as a half-product: over 65536 4×4 contexts the concept-number distribution is 1:1, 2:225, 3:2500, 4:9650, 5:15864, 6:17640, 7:8784, 8:6936, 9:2304, 10:1320, 12:288, 16:24, with empty buckets 11,13,14,15, peak at 6 and 7, near-top bucket 12 count 288, and maximum bucket 16 count 24.

Receipt / acceptance: A closed-form formula (or generating function with proof) for the distribution of concept numbers over all 2^{n×n} n×n Boolean contexts for every n≥4, or a disproof of a proposed closed form by an exact computed value at a named n.

Attached half-product: `artifacts/QMO-04/context_concept_census_n4.py` (stdlib only; double-run exit 0; stdout sha256 `d9230c9ad196010d32c3c689543dc40eecfa66c3f978e4031f901974f455f8fe`; final line `RESULT: MOL_N4_CONTEXT_CENSUS_PASS`). It verifies the n≤4 distribution only and does not settle n≥5.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-05 (C) — 无限偏序的 Dedekind–MacNeille 完备化基数上界

Source: `attachments/text/ATT-03.md`, line 993, quote-prefix "on the cardinality of infinite partial order".

Section label in source: C Appendix J unresolved problem (3).

Question: C 卷附录 J 第 (3) 条留问：Dedekind–MacNeille 完备化对无限偏序的基数给出的上界；C 卷只处理有限与一般偏序的嵌入，不讨论格运算的基数。E 卷 §8.3 将“无限偏序的 Dedekind–MacNeille 完备化基数上界”与删边/删点问题并列，声明不在其四个账目内。

English: Volume C, Appendix J item (3), asks for the cardinality upper bound imposed by Dedekind–MacNeille completion on an infinite partial order; Volume C treats embeddings of finite and general partial orders but does not discuss the cardinality of lattice operations. Volume E §8.3 lists the infinite-partial-order Dedekind–MacNeille cardinality upper bound among other open directions outside its four accounts.

Receipt / acceptance: A proof of a sharp cardinality upper bound (with matching construction or counterexample) for the Dedekind–MacNeille completion of an infinite partial order under stated cardinal/separability hypotheses, or a proof that no bound of the proposed form holds.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-06 (E) — 高阶标准例、加权形式背景与一般有限格的线性扩张计数

Source: `attachments/text/ATT-05.md`, line 1996, quote-prefix "standard examples, weighted form backgrounds, and counts of linear extensions on".

Section label in source: E §8.3 item (4) higher-order standard examples and closure systems.

Question: E 卷 §8.3 第 (4) 项声明：本文只处理高度 2 的矩形标准例 P_{r,s}；多层标准例、加权形式背景以及一般有限格上的线性扩张计数尚未进入定理；文中 2550 个闭系统枚举只到 4 个元素，不能外推到一般分类。这些方向被标为 [guidelines]。

English: Volume E §8.3 item (4) states that only height-2 rectangular standard examples P_{r,s} are treated; multilayer standard examples, weighted formal contexts, and linear-extension counts on general finite lattices have not entered the theorems, and the 2550 closure-system enumerations reach only 4 elements and cannot be extrapolated to a general classification. These directions are labelled [guidelines].

Receipt / acceptance: A proved theorem covering at least one named class among multilayer standard examples, weighted formal contexts, or general finite-lattice linear-extension counts, with exact statements and reproducible proof/witness; or a verified obstruction showing a proposed general formula fails at a named size.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-07 (F) — 单边极小形式背景的分类、冗余列偏序与 Aut(L) 轨道计数

Source: `attachments/text/ATT-06.md`, line 1867, quote-prefix "there is still an unfinished task in the classification of extremely small backgrounds on".

Section label in source: F open boundaries (first item).

Question: F 卷开放边界第一项指出：单边极小背景的计数虽已解决，但双边/单边极小背景的分类仍留任务。具体地，当 |G|=|J(L)| 而 |M|>|M(L)| 时，Theorem 3.1 只说明属性列必须覆盖 M(L)，没有回答冗余列之间包含关系如何分类；删去所有非交不可约列得到的标准背景唯一，但保留额外列时，列间“可删偏序”是否构成唯一偏序结构尚无整体分类，只有逐列可删的局部结论。此外，在固定格标签下式 (3.2) 给出标号同构类计数，若再模掉 L 的自同构，需要对 Aut(L) 轨道用 Burnside 求和，文中未展开。

English: The first open boundary of Volume F states that counting one-sided minimal contexts is solved but classifying minimal contexts remains incomplete. When |G|=|J(L)| and |M|>|M(L)|, Theorem 3.1 says the attribute columns must cover M(L), but does not answer how to classify inclusion relations among redundant columns; deleting all non-meet-irreducible columns gives a unique standard context, yet when extra columns are retained it is open whether the column 'deletion order' forms a unique partial-order structure (only local column-by-column deletions are known). Moreover, the labelled isomorphism-class count (3.2) is given under a fixed lattice labelling; modulo Aut(L), a Burnside orbit sum is needed, which the volume does not elaborate.

Receipt / acceptance: A complete classification of one-sided minimal contexts (including the inclusion/deletion partial order of redundant columns) and the Aut(L)-orbit counting formula, with proof; or an explicit pair of non-isomorphic contexts violating uniqueness of the proposed deletion order.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-08 (F) — 四个及以上线性序的成对距离张量可行域

Source: `attachments/text/ATT-06.md`, line 1882, quote-prefix "feasible domain for pairwise distance tensors of four or more orders".

Section label in source: F open boundaries (second item).

Question: F 卷开放边界第二项：Theorem 4.1 给出三个序的成对距离三元组可行域，但四个及以上序的成对距离张量（即完全图的边标号）可行域未解决。F 卷说明三序时每对元素只产生四种贡献，可化约到三维；更高阶张量的可行域仍缺刻画。

English: The second open boundary of Volume F notes that Theorem 4.1 gives the feasible domain for pairwise distance triplets of three orders, but the feasible domain for pairwise distance tensors of four or more orders (edge labels of a complete graph) is not solved. For three orders each pair of elements contributes only four possibilities reducible to three dimensions; the higher-order tensor domain remains uncharacterized.

Receipt / acceptance: An exact characterization (inequalities/realizability criterion/algorithm with proof) of the feasible domain of pairwise distance tensors for k≥4 linear orders, or an explicit verified tensor in the interior/exterior separating a proposed characterization.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-09 (F) — 非独立均匀选民偏好模型下的 Condorcet/多数概率积分

Source: `attachments/text/ATT-06.md`, line 1905, quote-prefix "voters prefer a one-dimensional distribution based on ideology or have correlations".

Section label in source: F open boundaries (third item, preference-model boundary).

Question: F 卷在讨论三选民公式的边界时指出：独立均匀分布是本文假设；如果选民按一维意识形态分布偏好，或选民之间存在相关性，则 T_i 的边缘分布不再由式 (5.1) 给出，积分公式需要重写。该问题是偏好模型假设的开放边界，不只是选民人数增加的问题。

English: Volume F, discussing the boundary of the three-voter formula, notes that independent uniformity is assumed: if voters follow a one-dimensional ideological preference distribution or are correlated, the marginal distribution of T_i is no longer given by equation (5.1), and the integral formula must be rewritten. This is an open boundary of the preference-model assumption, separate from merely increasing the number of voters.

Receipt / acceptance: A proved integral/finite-sum or closed-form formula for the Condorcet/majority probability under a named non-uniform or correlated voter preference model, or a verified counterexample showing a proposed formula fails on a named distribution.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-10 (F) — 固定概念数 k 时背景计数 P_n(k) 随 n 的函数、峰值位置与多项式性

Source: `attachments/text/ATT-06.md`, line 1936, quote-prefix "background count as n given the number of concepts k".

Section label in source: F open boundaries (sixth item).

Question: F 卷第六项开放边界：在概念数 k 给定后，背景计数 P_n(k) 随 n 的函数是什么仍未知。已知 n=4 时 P_4(6)=17640、P_4(7)=8784，但 n=5 的 2^25 矩阵不能直接枚举，P_5(k) 的闭式未知；即使只在最大桶附近，也没有 k 随 n 从 6 到 7 移动的一般公式。另一相关问题是：k 固定时 P_n(k) 是否为 n 的多项式。两端的桶容易（最大概念数 2^n 的桶为 n!，最少概念数 1 的桶恒为 1），中间桶规律仍未知；这与只给出总数的 Theorem 7.1 不同，需分离单个 k 的计数。

English: The sixth open boundary of Volume F asks for the function P_n(k) giving the number of n×n contexts with concept count k. Known values are P_4(6)=17640 and P_4(7)=8784, but the 2^25 matrices at n=5 cannot be enumerated directly and the closed form of P_5(k) is unknown; even near the maximum bucket no general formula is known for how k moves from 6 to 7 with n. A related question is whether P_n(k) is a polynomial in n for fixed k. The endpoint buckets are simple (concept count 2^n has count n!, concept count 1 has count 1), while intermediate buckets remain unknown; Theorem 7.1 gives only the total, not the count for a single k.

Receipt / acceptance: A proof of an exact formula or polynomiality/degree statement for P_n(k) (or its peak location) for fixed k / named families, with proof and exact verification; or an explicit disproof at a named n.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-11 (H) — 阈值核临界常数 C_{k,s} 的初等闭式与高精度值（k≥3）

Source: `attachments/text/ATT-08.md`, line 1376, quote-prefix "This article does not provide an elementary closed form for k ≥3".

Section label in source: H open boundaries (first item).

Question: H 卷开放边界第一项：临界常数 C_{k,s} 只定义为 [0,∞)^k 上的正有限积分；H 卷没有给出 k≥3 的初等闭式（k=1,2 时 C=1）。k=3 时 C_{3,2}=∫_{[0,∞)^3} exp(-(xy+yz+zx)) dx dy dz 的数值与闭式不在该文证明范围内；给出闭式或高精度值需要特殊函数分析，被列为独立硬骨头。J 卷再次指出高维 k≥4 时的闭式与高精度同属未解。

English: The first open boundary of Volume H recalls that the critical constant C_{k,s} is defined only as a positive finite integral over [0,∞)^k, with no elementary closed form for k≥3 (for k=1,2, C=1). For k=3, the value and closed form of C_{3,2}=∫_{[0,∞)^3} exp(-(xy+yz+zx)) dx dy dz are outside the paper's proof; a closed form or high-precision value requires special-function analysis and is listed as an independent hard bone. Volume J repeats that closed forms/high-precision values for k≥4 are also open.

Receipt / acceptance: A proved elementary closed form (or rigorous high-precision evaluation with certified error bound) for C_{k,s} at a named k≥3, or a proof that no elementary closed form of the proposed class exists.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-12 (H) — 概率 p(k,n) 关于选民数 k 的单调性与全序关系

Source: `attachments/text/ATT-08.md`, line 1384, quote-prefix "the monotonicity problem of p (k, n) with respect to k has not been solved.".

Section label in source: H open boundaries (second item).

Question: H 卷开放边界第二项：p(k,n) 关于 k 的单调性问题尚未解决。Corollary 3.1.1 只给临界指数的渐近比较：当 α(k1)<α(k2) 时比值趋于无穷；这不排除有限 n 上 p(k,n) 与 p(k+1,n) 的局部反转。有限表显示 p(3,2)=p(5,2)=1/2>p(4,2)=5/16，说明概率并非随 k 简单递增；所有 n 的完整序关系仍是开放问题。

English: The second open boundary of Volume H states that monotonicity of p(k,n) in k is unsolved. Corollary 3.1.1 provides only asymptotic comparison of critical exponents (when α(k1)<α(k2) the ratio tends to infinity), which does not exclude local finite-n reversals between p(k,n) and p(k+1,n). The finite table has p(3,2)=p(5,2)=1/2 > p(4,2)=5/16, so the probability is not simply increasing in k; the complete ordering for all n remains open.

Receipt / acceptance: A proof of the monotonicity/complete ordering of p(k,n) in k for all n (or a named infinite family), or a verified counterexample pair at named (k,n) disproving a proposed monotonicity statement.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-13 (H) — 一般并闭族/概念数背景的同构分类、标准形与嵌入数

Source: `attachments/text/ATT-08.md`, line 1404, quote-prefix "standard form, and embedding number of general families have not yet been solved.".

Section label in source: H open boundaries (fourth item).

Question: H 卷开放边界第四项：blockchain product family 只是完整并闭族的一小部分；n=4 时概念数 6 的背景有 17640 个，而这类积族只覆盖其中一部分。Theorem 4.2 的计数只针对固定标准族 H_λ，不是对所有概念数背景的分类。一般有限/半格生成元计数虽由 Theorem 4.1 解决，但一般族的同构分类、标准形和嵌入数尚未解决。

English: The fourth open boundary of Volume H notes that blockchain product families are only a small part of full union-closed families: at n=4 there are 17640 contexts with concept number 6, and product families cover only part. The count in Theorem 4.2 concerns the fixed standard family H_λ, not a classification of all concept-number contexts. General finite/semi-lattice generator counts are solved by Theorem 4.1, but the isomorphism classification, standard form, and embedding number of general families are not.

Receipt / acceptance: A complete isomorphism classification and standard-form/embedding-number theorem for a named general class of union-closed family / concept-number context, with proof; or an explicit verified pair showing a proposed standard form fails.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-14 (I) — 覆盖等号稳定性的精确半径：必要且充分条件

Source: `attachments/text/ATT-09.md`, line 1761, quote-prefix "the stability radius of Theorem 5.2 is a sufficient condition".

Section label in source: I outstanding accounts (third item).

Question: I 卷遗留账目第三项：Theorem 5.2 的稳定性半径只是一个充分条件，尚未证明更精细的支撑多面体几何能否给出必要且充分的半径。H 卷开放边界第六项也指出：小扰动下覆盖等号是否保持尚无证明；Theorem 5.1(3) 只保证支撑集仍为全部点且下界仍为 ceil(s/d)，扰动往往破坏原簇内精确对齐，覆盖数可能严格大于 ceil(s/d)，等号稳定的精确阈值与补偿权重构造是独立问题。J 卷也重复了同一必要充分半径问题。

English: The third outstanding account of Volume I notes that the stability radius of Theorem 5.2 is only a sufficient condition; it is unproven whether a finer support-polyhedron geometry can provide a necessary-and-sufficient radius. The sixth open boundary of Volume H likewise states that preservation of the covering equality under small perturbations is unproved: Theorem 5.1(3) only asserts that the support set remains all points and the lower bound remains ceil(s/d), while perturbations often disrupt exact within-cluster alignment and the cover number may become strictly larger; constructing exact thresholds and compensation weights is an independent problem. Volume J repeats the same necessary-and-sufficient radius question.

Receipt / acceptance: A necessary-and-sufficient geometric/algebraic characterization of the stability radius (or exact equality-preservation threshold and compensating weights) for positive-weight covering under perturbations, with proof; or a verified perturbation family showing a proposed radius fails.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-15 (H) — 一般位置条件的边界、弱一般位置与符号/正权覆盖差异

Source: `attachments/text/ATT-08.md`, line 1405, quote-prefix "boundary of the completeness and necessity of general location conditions".

Section label in source: H open boundaries (fifth item).

Question: H 卷开放边界第五项：一般位置条件的完备性与必要性边界未刻画。Theorem 5.2 只证明去掉 d+1 点共球条件会使 ceil(s/d) 下界失效；本文没有回答是否存在更弱条件，允许少量共球而仍保持介于 1 与 ceil(s/d) 之间的下界。类似地，非一般位置点集上符号权覆盖与正权覆盖之间的差异仍未解决。

English: The fifth open boundary of Volume H says the completeness/necessity boundary of general-position conditions is not delineated. Theorem 5.2 only proves that dropping the d+1-point common-sphere condition invalidates the ceil(s/d) lower bound; the paper does not answer whether weaker conditions allowing a small number of shared spheres still preserve a lower bound between 1 and ceil(s/d). Likewise, the difference between symbol-weight covering and positive-weight covering on non-general-position point sets remains unresolved.

Receipt / acceptance: A theorem characterizing weaker general-position conditions and the resulting sharp lower bound, and/or separating symbol-weight from positive-weight cover numbers on a named non-general-position class, with proof or verified witness.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-16 (K) — 高维 d≥4 一般位置开集上覆盖数的完整谱

Source: `attachments/text/ATT-11.md`, line 1722, quote-prefix "complete spectrum of the coverage number in the open set of general positions has not".

Section label in source: K §6.3 unresolved issues (third item).

Question: K 卷 §6.3 第三项：Theorem 5.1 给出 s=9、d=3 的两族开邻域构造；但对高维 d≥4，正权支撑面的空圆判据需替换为高维共球判据，且一般位置开集上覆盖数的完整谱尚未刻画。

English: Volume K §6.3 item (3) notes that Theorem 5.1 gives two open-neighborhood families with s=9 and d=3, but for d≥4 the empty-circle criterion for positive-weight supporting surfaces must be replaced by a high-dimensional common-sphere criterion, and the complete spectrum of coverage numbers over open sets of general positions has not been characterized.

Receipt / acceptance: A proof of the complete achievable spectrum of positive-weight coverage numbers on open sets of general-position point sets for d≥4 (at stated s,d), with explicit configurations and matching upper/lower bounds, or a verified point set refuting a proposed spectrum.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-17 (K) — 容量下降时覆盖数上升或保持下界的统一分类

Source: `attachments/text/ATT-11.md`, line 1725, quote-prefix "decreases but the coverage strictly increases, and when the coverage also remains at the".

Section label in source: K §6.3 unresolved issues (fourth item).

Question: K 卷 §6.3 第四项：Theorem 5.2 只处理满足 ceil(s/d)=ceil(s/h) 的一组参数；当存在容量下降但覆盖数严格上升的构型，以及覆盖数仍保持下界的构型时，需要把面覆盖的整数规划与容量下界放进同一分类框架。J 卷也提出同一问题：h>d 且 ceil(s/d)=ceil(s/h) 时，一般位置扰动是否必然使覆盖数严格增加，尚需统一判定。K 卷 Theorem 5.2 给出反例说明并非必然严格增加，但完整分类未完成。

English: Volume K §6.3 item (4) notes that Theorem 5.2 handles only parameters where ceil(s/d)=ceil(s/h); when a configuration has decreasing capacity but strictly increasing covering number, and when the covering number stays at the lower bound, one needs a unified classification putting the integer program of surface coverage and the capacity lower bound in one framework. Volume J raised the same question for h>d with ceil(s/d)=ceil(s/h); Volume K Theorem 5.2 gives a counterexample showing strict increase is not forced, but a full classification remains open.

Receipt / acceptance: A complete classification (with proof and constructions) of how positive-weight coverage number behaves when capacity decreases under general-position perturbations, covering both strict-increase and lower-bound-preservation regimes; or a verified configuration outside a proposed classification.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-18 (K) — 补集大小六及以上的并闭族一般分类

Source: `attachments/text/ATT-11.md`, line 1711, quote-prefix "no general classification for closed families with a complement size of six or".

Section label in source: K §6.3 unresolved issues (first item).

Question: K 卷 §6.3 第一项：补集大小（缺失层大小）为六及以上的并闭族尚无一般分类；五缺失层规模上界依赖五个缺失集的槽计数，进入六缺失集后三元缺失集可成对出现，局部重叠结构更复杂，需要新的规模压缩引理。J 卷已指出四缺失完全分类后五缺失仍留一般极值问题，K 卷完成五缺失的十九类分类后把六及以上留作开放。

English: Volume K §6.3 item (1) states that union-closed families with complement size (missing-layer size) six or more have no general classification; the upper bound for five missing layers depends on slot counts of the five missing sets, and with six missing sets ternary missing sets can occur in pairs, making local overlaps more complex and requiring new size-compression lemmas. Volume J had left the general extremal problem for five missing sets after the four-missing classification, and Volume K completes the nineteen-class five-missing classification while leaving six-or-more open.

Receipt / acceptance: A general structural classification and size/equality theorem for union-closed families with complement size m≥6 (with proof), or a verified family showing a proposed classification/compression lemma fails.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.

## QMO-19 (K) — 五缺失统一公式中三元计数项 e(K) 向高缺失层的推广

Source: `attachments/text/ATT-11.md`, line 1716, quote-prefix "separated the special ternary set counting term e (K), and how to generalize e (K) as a".

Section label in source: K §6.3 unresolved issues (second item).

Question: K 卷 §6.3 第二项：五缺失层的统一公式分离出了特殊三元集计数项 e(K)；如何把 e(K) 推广为高缺失层的局部不可约三元组计数项，仍有待解决。

English: Volume K §6.3 item (2) notes that the unified formula for five missing layers separates a special ternary-set counting term e(K); how to generalize e(K) as a locally irreducible triplet counting term for higher missing layers remains to be solved.

Receipt / acceptance: A proved definition and exact formula for the generalized locally irreducible triplet/ternary counting term at stated higher missing layer m≥6, reproducing the five-missing e(K) as a special case, or a verified obstruction.

Truth note: the corpus records the question; no claim that the volume's statement is true or current in the literature is made.
