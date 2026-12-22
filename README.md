# Refutation of Conjecture 11 (`c:nilindex`) of arXiv:2610.22248

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5006](https://img.shields.io/badge/unsolved--science-PR%20%235006-purple)](https://github.com/Okidoki9903/unsolved-science/pull/5006) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543033.svg)](https://doi.org/10.5281/zenodo.25543033)

Complete, characteristic-free refutation of **Conjecture 11 (Spectrum of nilpotency indices, `\label{c:nilindex}`)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel,
> *"Evolution algebras: a survey of results and a list of open problems"*,
> `arXiv:2610.22248` (October 2026; numbered Conjecture 9 in v1, Conjecture 11 in v2).

## Statement Refuted

Conjecture 11 predicts that over an infinite field $K$, an $n$-dimensional nilpotent evolution $K$-algebra of nilpotency index $k + 1$ exists if and only if either:
- $k = 2^a$ with $0 \le a \le n - 1$, or
- $s_2(k) \ge 2$ and $\lfloor \log_2 k \rfloor + s_2(k) \le n - 1$,

where $s_2(k)$ is the number of non-zero binary digits of $k$.

## Main Result

Over **every field $K$** (finite or infinite, of arbitrary characteristic including $\operatorname{char}(K) = 2$):

1. **11-Dimensional Counterexample (`conjecture11_false_dim11`):**
   The 11-dimensional strictly upper triangular evolution algebra $E_{11}(K)$ with natural basis $e_0, \dots, e_{10}$ ($e_i e_j = 0$ for $i \neq j$) and squares
   - $e_0^2 = e_1$
   - $e_1^2 = e_2 + e_3$
   - $e_2^2 = e_4 + e_5$
   - $e_3^2 = -e_5$
   - $e_4^2 = e_5 + e_6$
   - $e_5^2 = e_7 + e_8$
   - $e_6^2 = -e_7 - e_8$
   - $e_7^2 = e_8 + e_9$
   - $e_8^2 = e_{10}$
   - $e_9^2 = -e_{10}$
   - $e_{10}^2 = 0$

   has nilpotency index $64 = 63 + 1$ ($A^{63} \neq 0$ and $A^{64} = 0$). Yet $63 = (111111)_2$ is not a power of $2$, and
   $$\lfloor \log_2 63 \rfloor + s_2(63) = 5 + 6 = 11 > 10 = 11 - 1.$$

2. **All Dimensions $n \ge 11$ (`conjecture11_false_all_dim_ge_11`):**
   Applying a general Doubling Lemma iteratively $d = n - 11$ times yields, for every $n \ge 11$ and every field $K$, an $n$-dimensional strictly upper triangular evolution $K$-algebra of nilpotency index $k + 1$ with $k = 63 \cdot 2^{n - 11}$, violating Conjecture 11 since $\lfloor \log_2 k \rfloor + s_2(k) = (5 + n - 11) + 6 = n > n - 1$.

3. **Direct Refutation (`conjecture11_refuted`):**
   Formal negation of the "only if" direction of Conjecture 11 over every field $K$.

## Files

- `NilpotencySpectrumCounterexample.lean` (1262 lines): Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, standard axioms `[propext, Classical.choice, Quot.sound]` only).
- `lean-toolchain`: `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Portable Python 3 stdlib-only verification script (exact arithmetic over $\mathbb{Q}$ and $\mathbb{F}_p$, explicit witness check, doubling family check, and static deliverable audit).
- `REPORT.md`: Full mathematical proof, structural explanation of the binary-disjoint tripling gadget, and formalization summary.

## Verification

```bash
lean NilpotencySpectrumCounterexample.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543033](https://doi.org/10.5281/zenodo.25543033)
- **Concept DOI (all versions):** [10.5281/zenodo.25543032](https://doi.org/10.5281/zenodo.25543032)
- **Zenodo Record:** https://zenodo.org/record/25543033
