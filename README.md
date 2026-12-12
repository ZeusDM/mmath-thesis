# Deterministic and Probabilistic Bijective Combinatorics for Macdonald Polynomials

by **Guilherme Zeus Dantas e Moura**  
_Master of Mathematics's thesis_  
Department of Combinatorics and Optimization, University of Waterloo  
supervised by Olya Mandelshtam

---

The version of record as submitted to the university is archived at [University of Waterloo repository, UWSpace](https://uwspace.uwaterloo.ca/handle/10012/22733).  
To access the source code of the published version, check out the `uwspace` tag in this repository [here](https://github.com/ZeusDM/mmath-thesis/tree/uwspace).

### Errata / List of Corrections

I maintain an updated version of the thesis with corrected typos, available [here](https://github.com/ZeusDM/mmath-thesis/releases/download/corrections/thesis.pdf).
The corrections made since the official publication are listed below:

#### Statements and Definitions

- **p. 21 and 24:** The alternative description of $`\mathsf{coinv}(T)`$ from the alternative description of $`\mathsf{inv}(T)`$ is incorrect. It should be removed.
- **p. 24:** Proposition 2.4 and its proof contain a minus sign multiplied by $`\left|{\{(i, j) \mid i < j \text{ and } \alpha_i < \alpha_j \text{ and } \sigma_i > \sigma_j\}}\right|`$. It should contain a plus sign instead. Consequently, the description of $`\mathsf{coinv}(T)`$ contains a plus sign that should be a minus sign.
- **p. 25:** Equations (3.4) and (3.5) contain "$`\sigma_i > \sigma_j = 1`$" and "$`\sigma_i > \sigma_j = 0`$", respectively. They should contain "$`\sigma_i > \sigma_j`$" and "$`\sigma_i < \sigma_j`$", respectively.
- **p. 29 and 32:** The definitions of _absolute coinversion number_ contain "$`{|S(u)} \neq {|S(w)|}`$". They should contain "$`{|S(u)|} \neq {|S(w)|}`$".
- **p. 76:** The definition of $`\mathsf{coinv}^{(r, r+1)}(T)`$ describes it as "the number of inversion triples in $`T`$ within the pair of rows $`r`$ and $`r + 1`$". It should read "coinversion triples" instead of "inversion triples".

#### Proofs

- **p. 29:** The justification for $`\mathsf{scoinv}({|S|}) = 0`$ contains "$`a, b \in [n]_\pm`$". It should contain "$`a, b \in [n]`$".
- **p. 29:** The proof of Proposition 3.5 contains "$`\chi_{aa} = 0`$ for all $`a \in [n]_\pm`$" in the justification for $`\mathsf{smaj}({|S|}) = 0`$. It should contain "$`a \in [n]`$" instead.
- **p. 32:** The proof of Proposition 3.6 contains "$`\chi_{aa} = 0`$ for all $`a \in [n]_\pm`$" in the justification for $`\mathsf{smaj}({|S|}) = 0`$. It should contain "$`a \in [n]`$" instead.
- **p. 32 and 33:** The proof of Proposition 3.6 uses "$`\mu`$" instead of "$`\alpha`$" in seventeen places across $`\mathsf{NAF}_{[n]_\pm}(\mu, \sigma)`$, $`\mathsf{NAF}_{[n]}(\mu, \sigma)`$, $`\widehat{\mathsf{dg}}(\mu, \sigma)`$, and $`\mathsf{dg}(\mu)`$. They should contain "$`\alpha`$" instead.
- **p. 48:** Equation (4.8) and the two following equivalence steps in the proof of Proposition 4.7 contain "$`\chi_{ea} - \chi_{eb} = 0`$". They should contain "$`\chi_{ea} - \chi_{eb} \neq 0`$" instead.
- **p. 48:** The two displayed equations for $`\psi`$ in the proof of Proposition 4.7 contain "$`f_1`$" (three times) and "$`e_1`$" (once). They should contain "$`f`$" and "$`e`$", respectively.
- **p. 56:** The proof of (4.10) contains "$`\beta = 0 \dots 0 \alpha_{i+1} \alpha_{i+1} 0 \dots 0`$". It should contain "$`\beta = 0 \dots 0 \alpha_i \alpha_{i+1} 0 \dots 0`$" instead.
- **p. 58:** The first displayed equation on p. 58 in the proof of (4.10) contains two occurrences of "$`[r, \alpha_{i+1}]`$". They should contain "$`[r, \alpha_i]`$" instead.
- **p. 58:** The text following the first displayed equation on p. 58 in the proof of (4.10) refers to "the extra left-unbalanced row $`r`$". It should refer to "the extra right-unbalanced row $`r`$" instead.
- **p. 59:** The proof of (4.10) states that the triple $`a_r`$ in $`T`$ has the same inversion type as the triple $`b_{r+1}`$ in $`U`$. It should contain "$`b_{r-1}`$" instead of "$`b_{r+1}`$".
- **p. 62:** Equation (4.13) contains "$`\mathsf{Des}(T)`$" and "$`\mathsf{Des}(U)`$". They should contain "$`\mathsf{Des}(T_1)`$" and "$`\mathsf{Des}(U_1)`$", respectively.
- **p. 65:** In the first case of the proof of Lemma 4.20, the second-to-last equality contains "$`(1 - q^{L+1} t^{A+1} + (1 - t) q^{L+1} t^{A+2}) \mathsf{wt}(T)`$". The last exponent should be "$`t^{A+1}`$" instead of "$`t^{A+2}`$".
- **p. 66 and 68:** The proofs of Theorems 4.22 and 4.25 refer to Lemma 4.20 and Lemma 4.23, respectively. They should refer to Corollary 4.21 and Corollary 4.24, respectively.
- **p. 77:** The proof of Lemma 5.15 contains "$`\rho_i^{(r)}(T) = 0`$" in the $`{|\{a, b, c, d\}|} = 3`$ case. It should contain "$`\rho_i^{(r)}(T) = 1`$" instead.
- **p. 79 and 80:** The last two displayed equations in the proof of Lemma 5.16 contain "$`1 - q^{\ell+1}t^{A+1}`$" in the denominators. They should contain "$`1 - q^{\ell+1}t^{A+2}`$" instead.
- **p. 80:** The proof of Theorem 5.13 contains four occurrences of "$`\alpha_i - 1`$" as the upper bound for $`r`$. They should contain "$`L - 1`$" instead.

#### Examples

- **p. 12:** Example 2.12 contains "$`{|\{(1, 4)\}|} = 1`$". It should contain "$`{|\{(2, 4)\}|} = 1`$" instead.
- **p. 20:** The fifth diagram in Figure 3.8 is labeled "$`\chi_{421} = 1`$". It should be labeled "$`\chi_{424} = 1`$" instead.
- **p. 44:** Figure 4.5 contains "$`\chi_{258} = 0`$". It should contain "$`\chi_{458} = 0`$" instead.
- **p. 81:** The caption of Figure 5.1 describes $`T`$ as "(right, in red)" and $`U`$ as "(left, in blue)". They should read "(left, in red)" and "(right, in blue)", respectively.
- **p. 82:** The displayed set for $`\mathscr{C}_\alpha`$ contains "$`[4, 1, 4, 3, 5, 6]`$". It should contain "$`[2, 1, 4, 3, 5, 6]`$" instead.

#### Minor / Cosmetic

- **p. 1:** The third paragraph contains "where the bijection are replaced". It should read "where the bijections are replaced" instead.
- **p. 3:** The fourth paragraph under "Structure of the thesis" (summarizing Chapter 4) contains "On the first part of this chapter". It should read "In the first part of this chapter" instead.
- **p. 3:** The fourth paragraph under "Structure of the thesis" (summarizing Chapter 4) contains "On the second part of this chapter". It should read "In the second part of this chapter" instead.
- **p. 5:** Section 2.1 contains "$`w_0 = [n, n-1, \cdots, 1]`$". It should use baseline dots "$`w_0 = [n, n-1, \ldots, 1]`$" instead.
- **p. 13:** The second displayed equation in Example 2.14 contains a doubled "$`+ +`$". The extra "$`+`$" should be removed.
- **p. 20:** The proof of Proposition 3.1 contains "and such triple is an inversion triple". It should read "and such a triple is an inversion triple" instead.
- **p. 21:** The last sentence in the proof of Proposition 3.1 contains "$`w \in \mathsf{dg}(w)`$". It should contain "$`w \in \mathsf{dg}(\alpha)`$" instead.
- **p. 23:** Section 3.2.2 contains an extra comma in "The definitions of descents, and major index". The comma after "descents" should be removed.
- **p. 23:** Equation (3.3) is missing a trailing period before the next sentence. A period should be added.
- **p. 24:** The proof of Proposition 3.2 contains "Such triple is an inversion triple". It should read "Such a triple is an inversion triple" instead.
- **p. 26:** Section 3.3.1 contains "the Modified Macdonald polynomials". "Modified" should be lowercase ("modified").
- **p. 30:** Section 3.3.3 contains "The integral form Macdonald polynomials $`J_\mu`$ is". "polynomials" should be singular ("polynomial").
- **p. 33:** The proof of Proposition 3.6 contains "the box $`u`$ does not contribute to $`\mathsf{smaj}(S)`$ ..., neither to $`\mathsf{neg}(S)`$". "neither" should be "nor".
- **p. 35:** The displayed equation before "and consequently" in the proof of Proposition 3.7 ends with a period instead of a comma. It should end with a comma instead.
- **p. 38:** The paragraph immediately before Section 4.1 contains "as a building blocks". The word "a" should be removed.
- **p. 40:** The proof of Proposition 4.1 contains two occurrences of "the expression only take values". They should read "the expression only takes values" instead.
- **p. 44:** The paragraph after Definition 4.5 contains "To make things explicitly,". It should read "To make things explicit," instead.
- **p. 46:** The recursive description of the row-by-row algorithm contains "according one of Cases I–IV". It should read "according to one of Cases I–IV" instead.
- **p. 47:** Section 4.1.3 contains the misspelling "algorthm". It should be "algorithm".
- **p. 48:** The displayed equivalence chain for $`\phi`$ in the proof of Proposition 4.7 ends with a period instead of a comma before "which is the same swapping condition". It should end with a comma instead.
- **p. 50:** The proof of Lemma 4.11 contains "for all both quantities". The word "all" should be removed.
- **p. 51:** The proof of Theorem 4.12 contains "then number of descents". It should read "then the number of descents" instead.
- **p. 54:** The proof of Theorem 4.12 contains "the we have". It should read "then we have" instead.
- **p. 57:** The proof of (4.10) contains "$`\mathsf{arm}\,\alpha'(u) = \mathsf{arm}\,s_i \cdot \alpha'(s_i \cdot u)`$" with missing subscript underscores on $`\mathsf{arm}`$. It should contain "$`\mathsf{arm}_\alpha'(u) = \mathsf{arm}_{s_i \cdot \alpha}'(s_i \cdot u)`$" instead.
- **p. 57:** The proof of (4.10) contains the spelling "analyse". It should be "analyze" to match the American English spelling used throughout the thesis.
- **p. 60:** The proof of Theorem 4.13 contains the misspelling "exaclty". It should be "exactly".
- **p. 60:** The proof of Theorem 4.13 contains a comma splice at "left-unbalanced and right-unbalanced rows, the computation". The comma should be replaced with a semicolon.
- **p. 63:** The displayed equation in Theorem 4.15 contains an extra comma. The extra comma should be removed.
- **p. 63:** The displayed equation in Theorem 4.15 ends with a period instead of a comma before the "where ..." clause. It should end with a comma instead.
- **p. 64:** The sentence before Corollary 4.16 contains the misspelling "coloraries". It should be "corollaries".
- **p. 66 and 68:** Corollary 4.21, Theorem 4.22, and Theorem 4.25 contain "$`S_n`$" instead of "$`\mathscr{S}_n`$". They should contain "$`\mathscr{S}_n`$" instead.
- **p. 66:** Equation (4.16) is missing a trailing comma before the "where ..." clause. A comma should be added.
- **p. 68:** Equation (4.19) is missing a trailing comma before the "where ..." clause. A comma should be added.
- **p. 75:** The sentence before Proposition 5.11 contains "By construction, the $`\mathsf{prob}_i`$ is nonzero". The extraneous "the" before "$`\mathsf{prob}_i`$" should be removed.
- **p. 75:** The proof of Proposition 5.11 contains "so configurations of ... does not occur;". "does" should be "do".
- **p. 80:** The proof of Theorem 5.13 contains "and the lemma holds trivially". It should read "and the theorem holds trivially" instead.
- **p. 80:** Equation (5.5) is missing a trailing period before the next sentence. A period should be added.
- **p. 82:** The proof of Theorem 5.2 contains three occurrences of non-bold "$`x^\beta`$" instead of "$`\mathbf{x}^\beta`$". They should contain "$`\mathbf{x}^\beta`$" instead.
- **p. 83:** The paragraph after the displayed set for $`\mathscr{C}_\alpha`$ contains "$`\mathscr{S}_n(\alpha)`$". It should contain "$`\mathscr{S}_6(\alpha)`$" instead.
- **p. 84:** Section 5.3.2 contains "the ASEP polynomial $`F_\alpha(\mathbf{x}; q, t)`$, which are". "polynomial" should be plural ("polynomials").
- **p. 85:** Equation (5.8) and Corollary 5.26 contain four occurrences of "$`S_n`$" instead of "$`\mathscr{S}_n`$" (and the source uses "$`\cdot`$" instead of the thesis's permutation-action macro in one place). They should use "$`\mathscr{S}_n`$" consistently.

#### Bibliography

- **p. 8:** Section 2.3.1 cites `[Mac96, Chapter VI]` for the definition of symmetric Macdonald polynomials. It should cite `[Mac95, Chapter VI]` (BibTeX key `Mac04`) instead.
- **p. 9:** Section 2.3.2 cites `[Mac95, Chapter VII, Section 8]` for the definition of integral form symmetric Macdonald polynomials. It should cite `[Mac95, Chapter VI, Section 8]` instead.
- **p. 9:** The footnote in Section 2.3.2 cites `[Mac95, Chapter VII, Section 8]` for the exponents of $`q`$ and $`t`$. It should cite `[Mac95, Chapter VI, Section 8]` instead.
- **p. 87:** The table of contents and PDF bookmark hyperlink for References pointed to Corollary 5.26 instead of the References page due to a missing anchor before the References entry. This has been fixed.
- **p. 88:** In `[Kno97]`, the author's first name is misspelled as "Friederich Knop". It should be "Friedrich Knop".
