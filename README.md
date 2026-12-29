# Lebesgue spectrum for actions of Abelian groups

**Yibin Zhong (钟仪斌) and Yongjin Chen (陈永金)** · Preprint · 30 December 2026

[English paper · 24 pages](Spectrum-EN.pdf) · [中文论文 · 24 页](Spectrum-ZH.pdf) · [Sources and verification materials](Spectrum-sources.zip) · [Verification record](Verification.md)

## The question

For which Abelian groups can a probability-preserving action have simple Lebesgue spectrum on the entire space of mean-zero functions? A single regular subrepresentation leaves open what happens on its orthogonal complement. The central requirement is that the prescribed layers exhaust the space.

For every noncompact second countable locally compact Abelian group $G$, the preprint proposes a mixing action on a standard atomless probability space. If $\Gamma$ denotes the dual group and $m$ is a positive Haar-measurable multiplicity with $m(-z)=m(z)$ almost everywhere, the proposed reduced Koopman representation is

$$
L^2_0 \simeq \bigoplus_{i\geq 1} L^2(\{ z\in\Gamma : m(z)\geq i \},dz).
$$

On each summand the operator for $g$ multiplies by $z(g)$. For $m=1$ this is one copy of the regular representation. Section 2 considers more general topological groups under explicit duality conditions and counts the trivial character separately in the compact case.

## 阿贝尔群作用的勒贝格谱

本文研究如何在整个均值零空间上指定谱重数。第一步让标记函数具有指定的谱密度，第二步证明它们的平移能生成整个空间。后一要求排除了正交补中遗留的奇异谱和额外重数。

主稿对非紧、第二可数的局部紧阿贝尔群提出一种混合保概率作用的构造。第 2 节单独讨论一般拓扑群所需的对偶条件，并说明紧情形下为何必须计入平凡特征标。第 6 节注 6.2 给出单重情形绕开高斯回归的办法。第 8 节区分谱校正的总误差和被舍弃的能量。

## Supplementary notes · 补充证明

| Note | English | 中文 | Scope |
|---|---|---|---|
| A1 | [Random colouring](A1-EN.pdf) | [随机着色](A1-ZH.pdf) | Another proof of Lemma 4.2. |
| B1 | [Stationary processes](B1-EN.pdf) | [平稳过程](B1-ZH.pdf) | The single-copy case using A1 or Lemma 4.2. |

The arguments share ingredients. Neither note independently verifies the full classification. In both notes R1 denotes the main paper.

## Reproducing the checks

Extract [Spectrum-sources.zip](Spectrum-sources.zip). In the directory containing `verify.py`, use Python 3.10 or later.

~~~sh
python -I -B -S -X utf8 verify.py --tests
~~~

The optional command below requires a local Lean 4.36.0 installation. The source archive includes build instructions for the LaTeX editions.

~~~sh
python -I -B -S -X utf8 verify.py --lean
~~~

## Status and attribution

This is a **candidate proof awaiting independent review**. For the historical group question see [Prikhod'ko (2013), p. 949](https://doi.org/10.4213/mzm10144). The introduction credits earlier work on single transformations, including an unpublished project. We make no claim of priority. Generative AI was used extensively in developing the arguments, writing, translation, programming and internal checks. The Lean project addresses selected algebraic steps. The analytic construction and classification require mathematical review.

本文尚未经独立同行评议。生成式 AI 深度参与了论证构思、撰写、翻译、编程与内部复核。有限测试和 Lean 工程的具体覆盖范围见[复算记录](Verification.md)。

[Citation](CITATION.cff) · [SHA-256 checksums](SHA256SUMS)
