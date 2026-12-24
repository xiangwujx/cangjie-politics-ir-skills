---
name: cangjie-lmsr-cost-function
description: |
  当设计预测市场的做市规则时使用：三步——用对数评分规则的成本函数持续报价、说明参数 b 决定流动性与其最大损失上界、再看 b 取大取小对价格敏感度与成本的影响；判据是「成本函数一句＋上界一句＋参数权衡一句」。不适用于无做市的撮合市场。英文触发：the LMSR cost function.
source_book: 罗宾·汉森《Futarchy机制推演版》
source_chapter: LMSR 论文（成本函数部分）
tags: [hanson, lmsr, cost, cangjie]
related_skills: [cangjie-conditional-pricing, cangjie-mechanism-not-proposal]
---

# LMSR 成本函数：最坏亏多少有上界

## R — 原著锚点 / 转述

解析稿据合规说明指出：机制文本《Logarithmic Market Scoring Rules for Modular Combinatorial Information Aggregation》（2007 年，载 Journal of Prediction Markets，卷期【待核实】）；未核验原文，以下的定价公式与成本近似属 LMSR 的标准结果，按标准形式复述并注明推导性质；凡涉及原文措辞、页码、具体数值实验者一律标【待核实】（合规说明〔模型〕〔待核实〕）。

— 以上为解析稿对应章节的中文转述或转述·推断，不是逐字引文；不得将当代操作步骤反向归为原著原文。

## I — 方法论骨架

亏多少，事先就算得出上限。

## A1 — 原著中的应用

解析稿明列 LMSR 论文出处与复述规则（合规说明）。

## A2 — 触发场景

做市场机制设计；做成本测算；做金融工具研究；做经典精读。

## E — 可执行步骤

1. 说成本函数
2. 说上界
3. 说参数权衡
4. 判一句：这个 b 取大了会怎样

**预期产出**：函数＋上界＋权衡。

**判停条件**：当市场为纯撮合制（无做市商），停止成本函数分析，改做撮合规则研究。

## B — 边界

★LMSR 论文 2007，Journal of Prediction Markets，卷期【待核实】；公式属标准结果，按标准形式复述★。

### 使用纪律

- R 段已标锚点。
- 须说参数权衡。
- 须留撮合例外。

## 相关 Skills

- `cangjie-conditional-pricing`
- `cangjie-mechanism-not-proposal`

## 审计信息

- **V1 来源定位**：解析稿 LMSR 论文（成本函数部分）；R 段为中文转述或转述·推断。
- **V2 可执行性**：含触发条件、编号步骤、预期产出与判停条件。
- **V3 边界审查**：区分原著论证、解析稿评价与当代迁移应用。
- **底本**：罗宾·汉森《Futarchy机制推演版》（解析稿：罗宾·汉森《Futarchy机制推演版》.md）
- **蒸馏日期**：2026-12-24
