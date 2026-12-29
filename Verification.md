# Verification record · 复算记录

**Lebesgue spectrum for actions of Abelian groups**  
Yibin Zhong (钟仪斌) and Yongjin Chen (陈永金) · 30 December 2026

## What was checked

The source was the R1 manuscript. All 56 entries in the handoff manifest and all 39 entries in the original repository manifest matched. The two copies of the original manuscript PDF were byte-identical. The single-file LaTeX manuscript matched the concatenated sections after removing section provenance comments and whitespace. All eight files in the standalone Lean distribution matched their repository counterparts.

The bilingual main text has nine numbered sections, 78 LaTeX labels and 18 bibliography entries. Its mathematical passages were compared with the English source, with allowances for translated text inside displays. All six PDFs were checked for bylines, bookmarks, internal links, page numbers and contact addresses. Section 4.3 makes the nonempty label set explicit. Section 8.2 spells out the common factor in the initial comparison and the restriction to the relevant cosets for real labels. The opening question is phrased as a paraphrase because text extractions of the original Russian article differ.

## Exact finite checks

The first three scripts were run locally with Python 3.12.14 in isolated mode. Their full outputs matched the supplied reference logs after normalizing line endings. A fourth script was written for this edition to test the component count in Section 2.3.

| Script | Finite domain and result |
|---|---|
| `checks/finite.py` | 116,662 shear fibres for moduli 2 through 14, 25,920 unit comparisons for the mask, 28,794 Walsh frequencies, rounding and label tests, and 2,030 conditional second-moment entries. |
| `checks/three_modes.py` | 1,295 threshold tests and all two-colourings for sizes 2, 4, 8 and 16. At size 16, 59,336 of 65,536 colourings gave positive mass to every pattern. |
| `checks/selector.py` | 2,805 unit tests on cyclic alphabets of sizes 2 through 96, 10,854 cell bounds and 6,651 selector inputs. |
| `checks/compact.py` | 88,446 unordered lists of two to six subgroups of 32 cyclic groups and two binary vector groups, with repetitions. Exactly 170 gave positive homogeneous multiplicity after removing the constant. |

The last test includes the trivial group and counts the zero frequency with multiplicity one less than the number of components. The program enumerates subgroup lists. It makes no inference about the noncompact construction.

## Lean 4

The R1 build record reports compilation using Lean 4.36.0 with the standard library. The supplied `Audit.out` lists 12 theorems, including two helpers. In this edition the theorem names, the audit requests and the archived reports were matched as text. The Lean compiler was not rerun for this edition. The optional replay in `verify.py` compares the two compiler outputs with the originals.

## Limits

The decisive analytic questions include common changes of the speed distribution in Lemma 4.2, conditional second moments with one label in Section 8.2, the energy lost in the spectral correction and the dense generation argument on the original probability space. All require independent mathematical scrutiny.

## 中文说明

原包三项有限测试已在本机逐行复现，另增第 2.3 节的子群计数检验，覆盖 88,446 组子群列表。原包的 Lean 4.36.0 构建记录覆盖 12 条有限代数命题，其中两条是辅助命题。本版核对了源码、定理名及归档输出，本机未重新编译 Lean。主定理依赖书面分析论证，尤其需要复核共同速度分布、单标签条件二阶矩、谱校正中舍弃的能量和整个空间的生成。本文尚未经独立同行评议。
