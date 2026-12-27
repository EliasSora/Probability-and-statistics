# Steinke–Zakynthinou Agnostic Threshold Learning (Constant CMI)

**Steinke–Zakynthinou 不可知阈值问题（COLT 2020, Conjecture 6 & §3）文字证明与 Lean 4 形式化代码库**

本仓库由 `steinke-zakynthinou-thresholds.pdf` 整理而成，包含完整的数学证明（Markdown + LaTeX 渲染版与原始 PDF）以及对应的 Lean 4 形式化模块。

---

## 核心定理与界（Main Results）

对于任意正整数 $n$，存在不依赖分布的、可测的适当（proper）阈值学习器 $A_n$，输出有限实数参数 $t \in \mathbb{R}$（对应分类器 $h_t(x) = \mathbf{1}[x \ge t]$），对 $\mathbb{R} \times \{0,1\}$ 上任意概率分布 $D$（不限制特征原子或标签噪声）及任意大小为 $n$ 的标记样本 $z$ 均成立：

| 变体（Variant） | 条件互信息上界（CMI, nats） | 经验误差超额上界（Samplewise Excess） | 统一常数（nats / bits） | 计算与随机性 |
| :--- | :--- | :--- | :--- | :--- |
| **随机化适当学习器**（Randomized proper learner） | $I(A_n(\tilde{Z}_S); S \mid \tilde{Z}) < 21$ | $\le 2056 / \sqrt{n}$ | $4096$ | 移位折叠树 + 私有标签舍入 + 适当化 |
| **有限硬币多项式时间学习器**（Finite-coin poly-time） | $< 23$ | $\le 2057 / \sqrt{n}$ | $4096$ | 最坏 $O(n \log(n+1))$ 公平随机比特与实数比较 |
| **确定性多项式时间学习器**（Deterministic poly-time） | $\le 7000$ | $\le 2048 \lceil\sqrt{n}\rceil / n$ | $16384$ | 有理输入多项式比特时间，确定性优先级解码 |
| **Lean 4 形式化主定理**（`properThresholdTheorem`） | $\le 300$（$\le 600$ bits） | $\le 512 / \sqrt{n}$ | $1024$ | 见 `Conjectures/SteinkeZakynthinou.lean` |

---

## 目录结构（Repository Structure）

```text
steinke-zakynthinou-thresholds/
├── README.md                                  # 项目总览与使用说明
├── .gitignore                                 # Lean 4 / Lake 与常见系统忽略规则
├── lakefile.toml                              # Lake 项目配置（Conjectures 库）
├── docs/
│   ├── proof.md                               # 完整数学说明与证明（Markdown + LaTeX）
│   └── steinke-zakynthinou-thresholds.pdf     # 原始 45 页 PDF 文档
└── Conjectures/
    ├── SteinkeZakynthinou.lean                # 主定理（properThresholdTheorem / _bits / _source）
    └── SteinkeZakynthinou/
        ├── SourceClass.lean                   # 源阈值类 ℝ ∪ {∞} 及有理求值可测嵌入
        ├── OutputKernel.lean                  # 有限随机学习器的 Borel Markov 核与经验损失积分
        ├── ConditionalKernel.lean             # 给定样本池时的条件联合 Markov 核
        ├── JointKL.lean                       # 有限输出概率公式与 Mathlib KL 散度等价性
        ├── Rounding.lean                      # 标签优先的并列处理与有限实阈值适当化
        ├── Adjacency.lean                     # 相邻样本在公共增广样本中的嵌入
        └── Averaging.lean                     # 原始 iid 样本池上逐行代价求和与可积性
```

---

## Lean 4 形式化说明

仓库中的 8 个 `.lean` 文件完整提取自原 PDF 第 18–45 页，保留原始缩进与定理结构。

### 关键定理索引

- `Conjectures/SteinkeZakynthinou.lean`: `shiftedTreeLearner_cmi_le`, `shiftedTreeLearner_cmi_bits_le`, `shiftedTreeLearner_expectedLoss_le_inf`, `properThresholdTheorem`, `properThresholdTheorem_bits`, `properThresholdTheorem_source`
- `Conjectures/SteinkeZakynthinou/SourceClass.lean`: `exists_finite_threshold_same_source_loss`, `sourceEmpiricalLoss_iInf_eq`, `thresholdRationalEvaluations_measurableEmbedding`
- `Conjectures/SteinkeZakynthinou/OutputKernel.lean`: `measurable_empiricalLoss`, `outputKernel`, `integral_empiricalLoss_outputKernel`
- `Conjectures/SteinkeZakynthinou/ConditionalKernel.lean`: `poolJointKernel`, `poolJointKernel_apply`, `poolSelectorOutputLaw_assoc`
- `Conjectures/SteinkeZakynthinou/JointKL.lean`: `poolKL_eq_poolInformation`, `lintegral_poolKL_eq_cmi`
- `Conjectures/SteinkeZakynthinou/Rounding.lean`: `totalLoss_properEndpoint_le`, `exists_virtualLoss_eq`, `measurable_properEndpoint`
- `Conjectures/SteinkeZakynthinou/Adjacency.lean`: `sortedRows_selectedTag_eq`, `shiftedCost_selectedTag_eq`, `branchInclusion`
- `Conjectures/SteinkeZakynthinou/Averaging.lean`: `sum_ownCharge_le`, `integrable_ownCharge`, `auxInfo_le_poolCharge`

### 构建与上游依赖提示

1. **模块系统语法**：源码使用了 Lean 4 模块系统语法（`module`、`public import`、`@[expose] public section`），请在本地添加与上游项目一致的 `lean-toolchain` 版本并同步对应的 Mathlib 版本。
2. **上游导入模块**：本 PDF 收录了上述 8 个核心文件；它们额外引用了同一 `Conjectures` 工程中的以下前置模块（未包含在原 PDF 中）：
   - `Conjectures.SteinkeZakynthinou.Statement`
   - `Conjectures.SteinkeZakynthinou.Pool`
   - `Conjectures.SteinkeZakynthinou.Inclusion`
   - `Conjectures.SteinkeZakynthinou.AdjacentInformation`
   - `Conjectures.SteinkeZakynthinou.DecodedChannel`
   - `Conjectures.AgnosticVC.OriginalKL`

   如需直接执行 `lake build`，请将上述前置模块放入对应路径后构建。

---

## 上传至 GitHub（Quick Start）

解压后进入目录并推送到你的 GitHub 仓库：

```bash
unzip steinke-zakynthinou-thresholds.zip
cd steinke-zakynthinou-thresholds
git init
git add .
git commit -m "Initial commit: Steinke-Zakynthinou agnostic threshold proof and Lean 4 formalization"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
