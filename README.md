# 五个奇高斯素数的平方和 · Five squares of odd Gaussian primes

[![Zenodo DOI 10.5281/zenodo.25156355](https://zenodo.org/badge/DOI/10.5281/zenodo.25156355.svg)](https://zenodo.org/records/25156355) · [Zenodo 软件归档 v1.0.0](https://zenodo.org/records/25156355) · [GitHub Release](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/releases/tag/v1.0.0)

**定理**　任取 $z=a+bi\in\mathbb Z[i]$。存在五个奇高斯素数 $p_1,\ldots,p_5$ 满足下式，当且仅当 $a$ 为奇数且 $4\mid b$。

$$
z=p_1^2+p_2^2+p_3^2+p_4^2+p_5^2.
$$

这里“奇”指素元的实部与虚部之和为奇数。允许重复，允许所有相伴元，目标没有范数下界或象限限制。[@nnzphy 的 Lean 证明](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture.lean#L88) 已通过[上游核验](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/4396b01ae9b3d8fae5f8d92dad2c4c646c976b84)。[独立构建与公理检查](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/actions/runs/49110988340)已于 2026 年 12 月 13 日通过，覆盖全部 89 个项目模块。

**Theorem.** For every Gaussian integer $a+bi$, a representation as a sum of five squares of odd Gaussian primes exists exactly when $a$ is odd and $4\mid b$. Odd means that the two coordinates sum to an odd integer. Repetitions and all associates are allowed. There is no norm threshold, sector restriction or conjectural hypothesis. Both the upstream verifier and an independent Linux rebuild passed. This standalone distribution includes its project dependencies and an [axiom audit](Audit.lean).

[原始任务](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-algf-waring-gaussian-five-odd-prime-squares-conjecture) · [定理入口](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture.lean#L88) · [源码与贡献清单](SOURCES.md) · [版本记录](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/releases)

## 从华罗庚的五平方定理到高斯整数 / Historical context

**1938 · 普通素数的五个平方。** 华罗庚证明，每个充分大且满足 $n\equiv5\pmod{24}$ 的正整数都能写成五个普通素数的平方和。见 [Hua, *Some Results in the Additive Prime-Number Theory*, pp. 68–80](https://doi.org/10.1093/qmath/os-9.1.68) 和 [Acta Arithmetica 的定理回顾](https://www.impan.pl/shop/publication/transaction/download/product/83032)。这个同余类来自大于 3 的素数的平方模 24 均为 1。华罗庚的结论给出充分性，允许使用 2 和 3 时不能把它倒过来当作必要条件。

**1958 · 数域中的圆法。** [Tatuzawa, *On the Waring problem in an algebraic number field*](https://doi.org/10.2969/jmsj/01030322) 研究数域中的 Waring 问题。普通代数整数的幂与素元的幂有不同的限制。这篇文献提供数域圆法的背景，不能据此认定五个奇高斯素数平方和已有大范数定理。

**1962 · 素元幂与代数数域。** [Rieger, *Solution of the Waring–Goldbach problem for algebraic number fields*, pp. 234–236](https://doi.org/10.1090/S0002-9904-1962-10759-9) 把问题放到代数数域中。[同年的 AMS 摘要 62T-60](https://www.ams.org/journals/notices/196204/196204FullIssue.pdf#page=82) 明确提到华罗庚的方法，并以随幂次变化的项数和 Schnirelmann 密度说明背景。固定五项、指定奇素元、覆盖每个目标，是本页需要单独核对的三个条件。

**2026 · 精确的高斯整数命题。** 题库采用“华罗庚–Rieger”这一名称来标记数学脉络。以上资料不足以证明两位作者曾提出本页的精确猜想，也不足以判定首次证明的优先权。此处记录的是可复查的 Lean 成果。即使取 $b=0$，表示中的素元仍可有非零虚部，因而无法直接推出普通素数的五平方定理。

Hua's 1938 theorem concerns sufficiently large rational integers in one residue class. Tatuzawa studied Waring's problem over number fields. Rieger explicitly connected the number-field Waring–Goldbach problem with Hua's method. The task label “Hua–Rieger” describes this lineage. The cited sources do not establish who first posed the exact five-term Gaussian statement or priority for its solution.

## 为什么小范数也成立 / Proof guide

**最小范数的例子。** 取 $z=1$，有

$$
1=(3i)^2+(3+2i)^2+(3-2i)^2+7^2+(7i)^2.
$$

中间的共轭平方之和为 10，最后两项相消。$3$ 和 $7$ 都是模 4 余 3 的有理素数，在高斯整数中仍为素元，而 $3\pm2i$ 的范数是素数 13。这个例子也说明为什么实轴上的目标可以有非实素元参与。

**必要性**很直接。若 $p=x+iy$ 为奇高斯素数，$x,y$ 恰一奇一偶，故 $p^2=(x^2-y^2)+2xyi$ 的实部为奇数，虚部是 4 的倍数。五项相加保留这两个性质。

**充分性**的关键是区分固定目标 $z$ 与可增大的辅助尺度 $X$。在高斯整数中，$(ip)^2=-p^2$，所以目标小并不迫使每个平方小。真正保证五个素元存在的是以下估计。

1. [局部密度](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture/LocalDensities.lean)给出 `singular_lower`，[奇异积分](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture/SingularIntegral.lean)给出 `arch_lower`。两者在 [`model_lower`](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture.lean#L15) 中合并，给出正的主项下界，量级至少为 $c|W|^2 X^6/(\log X)^{20}$。
2. [素元分布](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture/SectorPrimes.lean)中的 `gaussian_rectSW` 与[次弧估计](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture/MinorArcs.lean)中的 `Minor.minor_fixed` 提供 [主弧与全和比较](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture/MajorArcs.lean)所需输入。误差上界为 $C|W|^2 X^6/(\log X)^{33}$，比主项多出 13 次对数衰减。
3. [`represent_of_estimates`](Conjectures/Goldbach/AlgfWaringGaussianFiveOddPrimeSquaresConjecture.lean#L53) 先固定 $z$，再取充分大的 $X$ 和满足 $|W|>|z|+20X^2$ 等条件的模数。主项压过误差，有限傅里叶和非零，`extract` 由此得到实际等式。最终的量词是“对每个 $z$”，无需另行枚举小目标。

For each fixed target, the proof enlarges an auxiliary box and then the modulus. Positive local and archimedean lower bounds dominate the approximation error by a factor growing like $(\log X)^{13}$. Nonvanishing on the finite grid yields an exact representation.

## 独立复核 / Reproduction

```sh
git clone https://github.com/OurGoldbachProofs/gaussian-five-prime-squares.git
cd gaussian-five-prime-squares
lake exe cache get
lake build
lake env lean Audit.lean
```

[Lean 4.36.0](lean-toolchain) · [Mathlib fc4f59e5](https://github.com/leanprover-community/mathlib4/commit/fc4f59e577feb1a4956671bc04ac18aaaf8cd842) · [依赖锁定](lake-manifest.json)。默认构建包含全部 89 个项目模块。[Linux 工作流](.github/workflows/lean.yml)从独立检出编译项目源码，复用 Mathlib 缓存，再对必要性、充分性及完整等价定理运行 `#check` 和 `#print axioms`。运行记录见 [Actions](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/actions/runs/49110988340)。

**公理审计结果。** 三个声明均只依赖 `propext`、`Classical.choice`、`Quot.sound`，未出现 `sorryAx` 或其他公理。查看 [Lean 原始输出](audit.txt) 和 [独立复现记录](VERIFICATION.md)。

All three declarations use only propositional extensionality, classical choice and quotient soundness. The [audit transcript](audit.txt) includes the elaborated statement so that the quantifiers and parity conditions can be compared directly.

## 贡献与时间 / Provenance

本仓库由 OurGoldbachProofs 整理。下表时间统一为 UTC。各行以 Git 作者时间为准，平台合入事件另列。[逐文件清单](SOURCES.md)记录上游快照和文件最后一次非合并提交。

| 时间 | 贡献和出处 |
| --- | --- |
| 2026-11-26 21:49 | @muxkin 的[小模数估计 PR #1622](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/1622)，继承 [DFQDZZ 的工作](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/316)和 [OpenAI PrimeGaps](https://github.com/openai/math/tree/f5702854040e97fa7675c21ba37a9608f5f92dd3/lean/OAI/NumberTheory/PrimeGaps)。@subfish-zhou 于 11 月 28 日 07:23 [迁移模块](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/bda6b09d27)。 |
| 2026-12-07 08:29 | @bfvx 的[高斯整数算术及素元分布模块](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/01b8c39508)，[PR #8523](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/8523)。 |
| 2026-12-12 03:20 | @gfhdhytghd 的[分圆域解析数论模块](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/6e2fb3b128)，[PR #10041](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10041)。多处保留 @zc635 的 QGold5 改编说明。 |
| 2026-12-12 13:00:29 | @nnzphy 提交[五平方证明及 12 个配套模块](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/4396b01ae9b3d8fae5f8d92dad2c4c646c976b84)。Goldbach CI 记录为 `verify_proof`，任务 `job_5177904e98ff41a7a9f985ac`。该时间为提交时间。 |
| 2026-12-12 13:00:39 | GitHub 记录 [PR #10229](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10229) 合入[上游主分支](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/92af6268852726c109aeed85f3b52c4ec0a26776)。 |

## 引用 / Citation

OurGoldbachProofs. *Five squares of odd Gaussian primes: a Lean 4 formalization* (v1.0.0). Zenodo, 2026-12-13. [https://doi.org/10.5281/zenodo.25156355](https://doi.org/10.5281/zenodo.25156355).

- 引用本次核验的源码 / **Version DOI**　[10.5281/zenodo.25156355](https://doi.org/10.5281/zenodo.25156355) · [v1.0.0 源码快照](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/tree/cf47cad5fa51a046c84d883e28696fd6eafe9271)
- 引用所有版本 / **Concept DOI**　[10.5281/zenodo.25156354](https://doi.org/10.5281/zenodo.25156354)

[Citation metadata](CITATION.cff) · [Apache-2.0](LICENSE) · [Attribution](NOTICE). Please credit the proof contributors above when reusing the formalization.
