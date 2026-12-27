# The Bourgain–Rudnick cap bound from Vojta’s height inequality

Ziming Wang · Preprint · 27 Dec 2026

[Paper website](https://wzm924.github.io/bourgain-rudnick-spherical-caps/) · [Full text PDF](https://wzm924.github.io/bourgain-rudnick-spherical-caps/main.pdf) · [LaTeX source](https://wzm924.github.io/bourgain-rudnick-spherical-caps/main.tex) · [BibTeX](https://wzm924.github.io/bourgain-rudnick-spherical-caps/citation.bib) · [Citation file](https://wzm924.github.io/bourgain-rudnick-spherical-caps/CITATION.cff) · [DOI 10.5281/zenodo.25675017](https://doi.org/10.5281/zenodo.25675017)

## Abstract

We prove the spherical cap conjecture of Bourgain and Rudnick \[2, Section 2.2\] using the rational-point case of OpenAI’s Theorem A \[9\] with empty boundary. Uniformly in both centers, a ball of radius r meets a sphere of radius R ≥ 1 in at most O\_ε(R^ε(1 + r²/R)) integer points. For a rational sphere center of denominator d we obtain O\_ε((1 + r)^ε(1 + r²/(Rd))). We also treat arbitrary fixed full-rank lattices. The proof uses a single projective point to encode several equal-length vectors. Repulsion from the diagonal forces sufficiently small caps onto curves of bounded degree.

## Main results

How many integer points can lie on the part of a sphere of radius R inside a ball of radius r in three dimensions, uniformly over both centers?

**[Theorem 1.1 · p. 2](https://wzm924.github.io/bourgain-rudnick-spherical-caps/main.pdf#page=2)**  
Let ε &gt; 0, R ≥ 1 and r &gt; 0. On the sphere \|x\| = R in ℝ³, the number of integer points within distance r of any point on that sphere is O\_ε(R^ε(1 + r²/R)). At r = √R the bound is O\_ε(R^ε).

**[Theorem 1.2 · p. 3](https://wzm924.github.io/bourgain-rudnick-spherical-caps/main.pdf#page=3)**  
Fix a real symmetric positive definite 3 × 3 matrix A. For ε &gt; 0, R ≥ 1, r &gt; 0 and c, w ∈ ℝ³, count x ∈ ℤ³ with (x − c)ᵀA(x − c) = R² and \|x − w\| ≤ r. If A is a scalar multiple of a rational matrix and c ∈ ℚ³ has least positive denominator d, the count is O\_{A,ε}((1 + r)^ε(1 + r²/(Rd))). Otherwise it is O\_ε((1 + r)^ε), with a constant independent of A.

## 中文导读

**在三维空间中，半径为 R 的球面与半径为 r 的球相交，交集中最多有多少个整点？**

对任意 ε &gt; 0、R ≥ 1 和 r &gt; 0，文稿给出的上界为 O\_ε(R^ε(1 + r²/R))，对两个球心的位置一致成立。当球面中心为有理点，且最小公分母为 d 时，上界可加强为 O\_ε((1 + r)^ε(1 + r²/(Rd)))。

## Subject areas

Lattice points, Spherical caps, Toral eigenfunctions, Vojta’s inequality, Rational points, Integral points on curves, number-theory, lattice-points, spherical-caps, diophantine-geometry, preprint

MSC · 11P21, 11G50, 11J97, 14G05

## License

[cc-by-4.0](https://creativecommons.org/licenses/by/4.0/)

## Build notes

Run pdflatex main.tex three times to resolve the table of contents and cross-references. The bibliography is included in main.tex. The source was tested with TeX Live 2022.

## Files

[SHA-256 checksums](https://wzm924.github.io/bourgain-rudnick-spherical-caps/SHA256SUMS.txt) cover the manuscript and any supplementary files. [Repository](https://github.com/wzm924/bourgain-rudnick-spherical-caps)
