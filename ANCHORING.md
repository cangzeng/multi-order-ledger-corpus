# ANCHORING — 引用格式 / citation format

登记行的 `source_anchor` 统一使用文本轨（text track）：

    multi-order-ledger-corpus/attachments/text/ATT-NN.md@<full-commit-sha>:"<引用文本前缀>"

- commit-sha 给出版本锚（L0 的位置与版本两项齐备）；
- 引用前缀给出段内定位；本仓所有 QMO 行的引文前缀均落在单行内，便于机检；
- 本格式同时适用于中英双语登记行的 `source_anchor_zh`。

## 双轨核读 / two-track verification

文本轨只是 PDF 的逐字抽取，不是独立权威。一条锚点成立需三步：

1. 按 commit-sha 取回 `attachments/text/ATT-NN.md`，定位引用前缀；
2. 回到同 commit 的 `attachments/ATT-NN.pdf`，按该前缀在原 PDF 中核读；
3. 用 `MANIFEST.txt` 对应行验证 PDF 与文本轨的 sha256。

前缀在文本轨存在但 PDF 中找不到 ⇒ 抽取错误，登记为债务，锚点判 `filed` 不可闭合。
三步齐全才算 L0 可验。本次 19 条 QMO 引文均由脚本在文本轨与 PDF `get_text("text")` 两轨同时命中（19/19）。

## 卷册与哈希 / Volume map

| ATT | Original PDF filename | Pages | PDF SHA-256 |
|---|---|---:|---|
| ATT-01 | `Multi-Order Ledger A - Incomparability of Multi-Coordinate Partial Orders and Limits of Single-Scalar Aggregation.pdf` | 41 | `468f91fe666e011a47111705626ca57c094953732ee7b29da0bd5ef7bcb3b7ec` | `468f91fe666e011a47111705626ca57c094953732ee7b29da0bd5ef7bcb3b7ec` |
| ATT-02 | `Multi-Order Ledger B - Partial-Order Ledgers for Three Precedence Relations and Common Linear Extensions.pdf` | 41 | `8cecd500cd79a948bb6e541b3d11a10c5af4e7d7b55bf1ce74fdda0bcef11819` | `8cecd500cd79a948bb6e541b3d11a10c5af4e7d7b55bf1ce74fdda0bcef11819` |
| ATT-03 | `Multi-Order Ledger C - Order-Theoretic Tools - Galois Connections, Order Dimension, and Formal Concept Lattices.pdf` | 40 | `6ec1fcac75cbda1800cd0c504cdce2f1045ef44218109fd06a4c2de76c790a1b` | `6ec1fcac75cbda1800cd0c504cdce2f1045ef44218109fd06a4c2de76c790a1b` |
| ATT-04 | `Multi-Order Ledger D - Decision Criteria and Combinatorial Enumeration of Three-Order Branching.pdf` | 42 | `41bef94dc676552d09931b5279202add55f4a4239f926fd52c4cbb46f7e32aa3` | `41bef94dc676552d09931b5279202add55f4a4239f926fd52c4cbb46f7e32aa3` |
| ATT-05 | `Multi-Order Ledger E - Minimal Formal Contexts, Rectangular Standard Examples, and Isometric Three-Order Constructions.pdf` | 49 | `688aeb5afac11f498fc7ce97e5e96c4691d61cf211ab74c00dc4ceb7c8992447` | `688aeb5afac11f498fc7ce97e5e96c4691d61cf211ab74c00dc4ceb7c8992447` |
| ATT-06 | `Multi-Order Ledger F - One-Sided Minimal Contexts, Three-Order Distance Domains, and High-Dimensional Positive-Weight Covering.pdf` | 53 | `9d0c6d54cd661ad78de0860d25fb0c21e8abd04ab3a9f797af74e07df13d7b9f` | `9d0c6d54cd661ad78de0860d25fb0c21e8abd04ab3a9f797af74e07df13d7b9f` |
| ATT-07 | `Multi-Order Ledger G - Threshold Kernels, Concept Gaps, Chain Spectra, and High-Dimensional Covering.pdf` | 46 | `f965ea70e6c816d964487c3bbb765b247db5fdc71b0298f98e8a9926d83903c1` | `f965ea70e6c816d964487c3bbb765b247db5fdc71b0298f98e8a9926d83903c1` |
| ATT-08 | `Multi-Order Ledger H - Critical Exponents of Threshold Kernels, Generator Enumeration for Union-Closed Families, and Rigidity of High-Dimensional Covering.pdf` | 44 | `c286c7699034a14064be24ad3a85ad76e90b6755697efe724d007ae8704d48ef` | `c286c7699034a14064be24ad3a85ad76e90b6755697efe724d007ae8704d48ef` |
| ATT-09 | `Multi-Order Ledger I - Second-Order Asymptotics of Strict Majority, Generator-Budget Extremals, and the Positive-Weight Covering Spectrum.pdf` | 51 | `cdd1a7b5abd3126a3752a0fb0683b45b13d1e376562d1c936edbd03e51d52744` | `cdd1a7b5abd3126a3752a0fb0683b45b13d1e376562d1c936edbd03e51d52744` |
| ATT-10 | `Multi-Order Ledger J - Complete Classification of Four-Missing Union-Closed Families, Budget 2n-4 Extremals, and Equality Stability of Covering.pdf` | 48 | `73ce61d323077fd5d5f5d3b7249c65367aaceaec8ca59be39aa53919afe80372` | `73ce61d323077fd5d5f5d3b7249c65367aaceaec8ca59be39aa53919afe80372` |
| ATT-11 | `Multi-Order Ledger K - Nineteen-Class Classification of Five-Missing Union-Closed Families, Threshold Spectra, and High-Dimensional Positive-Weight Covering Counterexamples.pdf` | 47 | `cd146be2904375101831ecf2aba526b6f68ff8701fab70eebcfa29229fac18a9` | `cd146be2904375101831ecf2aba526b6f68ff8701fab70eebcfa29229fac18a9` |
| ATT-12 | `Multi-Order Ledger L - Defects of Union-Closed Families—A Generator Theorem and the Full-Budget Ladder.pdf` | 37 | `90833a71cd0dcd2d2dcb8e1a5afd55e773616da22bad51311d0c620cdfa0dfce` | `90833a71cd0dcd2d2dcb8e1a5afd55e773616da22bad51311d0c620cdfa0dfce` |

### 文本轨 sha256 / Text-track hashes

| ATT | File | SHA-256 |
|---|---|---|
| ATT-01 | `attachments/text/ATT-01.md` | `4ab3cb3a01a4308c5ee30444704df3c048ef2a164ade47f240d4e0999b4c95bf` |
| ATT-02 | `attachments/text/ATT-02.md` | `a309484d629b169d5712ff233c1ef33bfd841ea8884a32b6ca1f063372789dd6` |
| ATT-03 | `attachments/text/ATT-03.md` | `1f82f3fdcf1dc621d5cac849f9f65de8bcbcd6e97ecdd65926e29188bc52370c` |
| ATT-04 | `attachments/text/ATT-04.md` | `d470c91178d7d8b68b9e77934ebee81ca52ed27fa9999ef8c53b800d1f6405aa` |
| ATT-05 | `attachments/text/ATT-05.md` | `b7cd40a785f061a17bc5b4e96980b116fcf9b8c9a6b8b14d41249ba75bb32f42` |
| ATT-06 | `attachments/text/ATT-06.md` | `b5b83860c9d860c5046ec5206566fc57ff2d51f0c3581261fd5aa743e1bc52a3` |
| ATT-07 | `attachments/text/ATT-07.md` | `281e690d598de98efad91c50f94aa2642f5869060a34b3eadbdd395f7517bea0` |
| ATT-08 | `attachments/text/ATT-08.md` | `a2348570cc0232da15afd624eb0c58e4caa362589d614905316ed671f3987a3e` |
| ATT-09 | `attachments/text/ATT-09.md` | `15e396f21824ded9e5d0ced092cab71a0c283502d7e1677e1e7323793fe4a595` |
| ATT-10 | `attachments/text/ATT-10.md` | `6eccc4af3aa90e6a91ec77e95aaf4b1c0683596b2a9ef82237d67ac52ccd40ce` |
| ATT-11 | `attachments/text/ATT-11.md` | `94613f2b60d560c10840e069e8b28e2c0312c0a49a8b65559f92a9400f988053` |
| ATT-12 | `attachments/text/ATT-12.md` | `585d2f7297c2fd6a2a3e1f074b8198e8fc5fc43e7b50e90d5917b7f2cde272e8` |

## 分卷读取顺序 / Reading order

A–L 是相接系列：A 提出单标量聚合限制；B 起三序分支与共同线性扩张的记账；
C 提供 Galois 连接、序维与形式概念格工具；D 给出三序分支判定与枚举；
E–F 处理极小背景、标准例、三序距离域与高维正权覆盖；
G–I 处理阈值核、概念空洞、链谱、阈值临界指数与覆盖谱；
J–K 完成四缺失、五缺失并闭族分类及高维正权覆盖反例；
L 给出并闭族生成元定理与全预算阶梯。后续卷可能关闭前面卷的开放条目；
分流核账见 `docs/QUESTION-TRIAGE-2026-12-26.md`，本表不把任何条目升级为定理。
