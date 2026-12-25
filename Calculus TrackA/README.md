# Calculus Track A 笔记整理（1.6 – 1.13, 2.1 – 2.4, 3.1, 4.1, 4.2, 4.3, 7.1）

> 本资料依据 Weronika Czerniawska 在 Westlake University 2026 秋季学期
> Calculus Track A 的上课讲义，由 omoAlexomo 整理，版权所有.

## 内容

| 节 | 主题 |
|---|---|
| 1.6 | 可数集 Countable Set |
| 1.7 | 群 / 域 / 有序域 Groups, Fields, Ordered Fields |
| 1.8 | 实数集的 Cantor 构造 Cantor Construction of Real Numbers |
| 1.9 | 上下确界 Suprema and infima |
| 1.10 | 实数的不可数性 Uncountability of Real Numbers |
| 1.11 | 单调函数与周期函数 Monotone and periodic function |
| 1.12 | 扩充实数系 The completed (extended) set of real numbers |
| 1.13 | 复数 Complex numbers |
| 2.1 | 数列 Numerical Sequences |
| 2.2 | 根与幂 Roots and Powers |
| 2.3 | 数 e The number e |
| 2.4 | 上极限与下极限 Limsup 和 Liminf |
| 3.1 | 度量空间 Metric Spaces |
| 4.1 | 连续函数 Continuous functions |
| 4.2 | 极限 Limit at a point |
| 4.3 | 连续函数的性质 Properties of continuous functions |
| 7.1 | 数项级数 Numerical Series |

## 文件

- `微积分笔记合集_1.6-7.1.tex` — LaTeX 源码
- `微积分笔记合集_1.6-7.1.pdf` — 编译好的成品（28 页，含版权声明与全篇水印）

## 编译

需要 **XeLaTeX**（含 `ctex` 宏包与 TikZ）：

```powershell
xelatex 微积分笔记合集_1.6-7.1.tex
xelatex 微积分笔记合集_1.6-7.1.tex
```

源码第一行是 `% !TeX program = xelatex`，TeXworks 等编辑器会自动切到 XeLaTeX；
若手动编译请勿用 pdfLaTeX（中文会失败）。
跑两遍是为了让水印定位（`remember picture`）稳定。

## 说明

- 内容由手写笔记忠实转录，保留原有编号（Thm. / Def. / Obs. / Construction 等）与原措辞，仅做排版规范化。
- 两块手绘示意图（1.7 的 √2 分割数轴、1.9 的确界 ε 图）已用 TikZ 重绘。
