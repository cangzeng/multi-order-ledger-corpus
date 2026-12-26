# multi-order-ledger-corpus — Multi-Order Ledger 语料与锚点材料

**导航框 / Navigation frame**: this repository is CITATION MATERIAL, not a claim board.
本仓收录 Multi-Order Ledger（多序记账）A–L 共 12 卷英文 PDF 原文及逐字文本抽取；
登记册中的行单向引用本仓，本仓不判定任何命题的真值或登记状态。

**单向依赖 / One-way dependency**: register rows cite INTO this corpus as
`multi-order-ledger-corpus/attachments/text/ATT-NN.md@<commit-sha>:"<quote-prefix>"`;
this corpus never points back to any register.
**完整性 / Integrity**: `MANIFEST.txt` lists sha256 for every file under `attachments/` (12 PDFs + 12 text tracks = 24 files).
**双轨 / Two tracks**: `attachments/ATT-NN.pdf` is the authoritative original;
`attachments/text/ATT-NN.md` is a verbatim line-wrapped extraction of the same PDF for quote location only.
A quote is valid only when it appears in BOTH tracks; a text-only quote is a debt (`filed`, not `verified`).

## 收录内容 / Contents

源目录：`F:\投稿\101\物理\555\0多序记账...`（本机实测路径含尾随空格与“研究员没有”，构建时按父目录 `0多序*` 定位）。
共 12 卷（A–L），合计 539 页；本仓的 PDF 为原样复制，未改动字节；文本轨由 PyMuPDF 逐页 `get_text("text")` 拼接，保留 PDF 换行，不重新排版。

| ATT | Title (as printed, first line) | Pages | Original PDF filename | PDF SHA-256 (prefix) |
|---|---|---:|---|---|
| ATT-01 | Multi-Order Ledger A: Incomparability of | 41 | `Multi-Order Ledger A - Incomparability of Multi-Coordinate Partial Orders and Limits of Single-Scalar Aggregation.pdf` | `468f91fe666e011a…` |
| ATT-02 | Multi-Order Ledger B: Partial-Order Ledgers for | 41 | `Multi-Order Ledger B - Partial-Order Ledgers for Three Precedence Relations and Common Linear Extensions.pdf` | `8cecd500cd79a948…` |
| ATT-03 | Multi-Order Ledger C: Order-Theoretic Tools: Galois | 40 | `Multi-Order Ledger C - Order-Theoretic Tools - Galois Connections, Order Dimension, and Formal Concept Lattices.pdf` | `6ec1fcac75cbda18…` |
| ATT-04 | Multi-Order Ledger D: Decision Criteria and | 42 | `Multi-Order Ledger D - Decision Criteria and Combinatorial Enumeration of Three-Order Branching.pdf` | `41bef94dc676552d…` |
| ATT-05 | Multi-Order Ledger E: Minimal Formal Contexts, | 49 | `Multi-Order Ledger E - Minimal Formal Contexts, Rectangular Standard Examples, and Isometric Three-Order Constructions.pdf` | `688aeb5afac11f49…` |
| ATT-06 | Multi-Order Ledger F: One-Sided Minimal Contexts, | 53 | `Multi-Order Ledger F - One-Sided Minimal Contexts, Three-Order Distance Domains, and High-Dimensional Positive-Weight Covering.pdf` | `9d0c6d54cd661ad7…` |
| ATT-07 | Multi-Order Ledger G: Threshold Kernels, Concept | 46 | `Multi-Order Ledger G - Threshold Kernels, Concept Gaps, Chain Spectra, and High-Dimensional Covering.pdf` | `f965ea70e6c816d9…` |
| ATT-08 | Multi-Order Ledger H: Critical Exponents of | 44 | `Multi-Order Ledger H - Critical Exponents of Threshold Kernels, Generator Enumeration for Union-Closed Families, and Rigidity of High-Dimensional Covering.pdf` | `c286c7699034a140…` |
| ATT-09 | Multi-Order Ledger I: Second-Order Asymptotics of | 51 | `Multi-Order Ledger I - Second-Order Asymptotics of Strict Majority, Generator-Budget Extremals, and the Positive-Weight Covering Spectrum.pdf` | `cdd1a7b5abd3126a…` |
| ATT-10 | Multi-Order Ledger J: Complete Classification of | 48 | `Multi-Order Ledger J - Complete Classification of Four-Missing Union-Closed Families, Budget 2n-4 Extremals, and Equality Stability of Covering.pdf` | `73ce61d323077fd5…` |
| ATT-11 | Multi-Order Ledger K: Nineteen-Class Classification | 47 | `Multi-Order Ledger K - Nineteen-Class Classification of Five-Missing Union-Closed Families, Threshold Spectra, and High-Dimensional Positive-Weight Covering Counterexamples.pdf` | `cd146be290437510…` |
| ATT-12 | Multi-Order Ledger L: Defects of Union-Closed | 37 | `Multi-Order Ledger L - Defects of Union-Closed Families—A Generator Theorem and the Full-Budget Ladder.pdf` | `90833a71cd0dcd2d…` |

## 开放问题 / Open questions

`QUESTIONS.md` 收录从 A–L 卷中定位的 19 条开放问题候选 QMO-01..QMO-19；
全部按三册判据进入数学册（`row` 编号与登记状态见 `agent-math-ledger`），物理册 0 条、证伪册 0 条。
分流与“后续卷已关闭 / 收窄”的核账见 `docs/QUESTION-TRIAGE-2026-12-26.md`。
其中 QMO-04（n×n 布尔背景的概念数分布）附有一个 n≤4 全枚举半成品：
`artifacts/QMO-04/context_concept_census_n4.py`，固定命令双跑 exit 0、stdout 一致，
输出终行 `RESULT: MOL_N4_CONTEXT_CENSUS_PASS`；它只覆盖有限 n≤4，不替代一般 n≥4 的闭式。

## 引用与口径 / Citation discipline

- 引用格式、双轨核读步骤：见 `ANCHORING.md`；对外收据语法与边界：见 `AGENT-FACING.md`。
- `claim_ceiling` 只抄论文自己的标签（proved / measured / programmatic / not_run），不把 `programmatic` 说成开放问题，不把外部锚点通过当作数学内容已核验。
- 本仓的“Open question”标签来自原卷相应段落，不是本仓的定理主张；PDF 原文中的定理、证明与“未运行/测量”标签以原卷为准。
- 本仓不收录中文机翻，不进行二次改写；中文说明仅用于检索与分流记录。

## 同族语料仓 / Related corpus repositories

- [semantic-grounding-corpus](https://github.com/cangzeng/semantic-grounding-corpus)
- [generative-boundary-corpus](https://github.com/cangzeng/generative-boundary-corpus)
- [constraint-failure-corpus](https://github.com/cangzeng/constraint-failure-corpus)
- [negative-information-corpus](https://github.com/cangzeng/negative-information-corpus)
- [axiom-dynamics-corpus](https://github.com/cangzeng/axiom-dynamics-corpus)
