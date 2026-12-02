# GitHub endpoints for the native weak Goldbach route

**Target** · AHVR_GGH_WEAK_GOLDBACH_B. For each odd $N>5$, the project studies the ordered ternary coefficient and its major-arc, minor-arc and prime-power terms. This index records 21 endpoint groups from nine project repositories. Each source link fixes the revision and opens at the relevant statement. A group can contain a definition and the theorem that consumes it.

The W rows are B-Tier manuscript statements. F, A, C and V name inspected Lean source declarations. S records three endpoints with a narrower or different conclusion. The derivations below are mathematical specializations. Their Lean implementations and any combined Goldbach build remain pending.

## The target and its interfaces

| ID | Project and endpoint | Contribution and hypotheses |
| --- | --- | --- |
| W01 | **attack-on-goldbach** · [ternary coefficient](https://github.com/randogelist/attack-on-goldbach/blob/63e80c7434b6c1c1484bae0570ec6309adaed1a1/PREPRINT_FORMALISATION/AHVR_GGH_WEAK_GOLDBACH_B.md#L7-L23) | The additive tensor on triples with sum $N$ extracts the coefficient of the cube. With prime log weights it counts ordered prime triples exactly. |
| W02 | **attack-on-goldbach** · [sum over even shifts](https://github.com/randogelist/attack-on-goldbach/blob/63e80c7434b6c1c1484bae0570ec6309adaed1a1/PREPRINT_FORMALISATION/AHVR_GGH_WEAK_GOLDBACH_B.md#L25-L39) | Fix the first odd prime $p$. The binary parity identity at $N-p$ supplies the remaining two factors, with its equal-prime diagonal. This reuses the binary work without assuming a binary positivity theorem. |
| W03 | **attack-on-goldbach** · [certificate and error budget](https://github.com/randogelist/attack-on-goldbach/blob/63e80c7434b6c1c1484bae0570ec6309adaed1a1/PREPRINT_FORMALISATION/AHVR_GGH_WEAK_GOLDBACH_B.md#L41-L77) | The conditional certificate takes a positive main term, a major-arc error $A_N$, a minor-arc supremum $K_N$ and finite masses $U_N,V_N$. An explicit analytic threshold must meet the ternary finite base. |
| W04 | **attack-on-goldbach** · [rational phase expansion](https://github.com/randogelist/attack-on-goldbach/blob/63e80c7434b6c1c1484bae0570ec6309adaed1a1/PREPRINT_FORMALISATION/AHVR_GGH_WEAK_GOLDBACH_B.md#L80-L93) | At $a/q+\beta$, expand the rational phase on units in all characters modulo $q$ and keep the nonunit prime powers separately. The principal coefficient is $\mu(q)/\varphi(q)$ for coprime $a,q$. |

## Fourier coefficient and energy

| ID | Project and endpoint | Contribution and hypotheses |
| --- | --- | --- |
| F01 | **Methboke** · [integral_oneDimensional_character](https://github.com/randogelist/Methboke/blob/fb78468d9a9e3b6586b06b3461d485a4127a37e3/Material/_vendor/SingularClosure/FourierIntegral.lean#L41-L50) | The integral of a one-dimensional Fourier character on the unit interval is 1 at frequency zero and 0 otherwise. Expand a finite cubic product and apply it at frequency $i+j+k-N$ to obtain W01 directly. |
| F02 | **Methboke** · [scalarFourierSeries_product_coefficient](https://github.com/randogelist/Methboke/blob/fb78468d9a9e3b6586b06b3461d485a4127a37e3/Material/_vendor/SingularClosure/FourierProduct.lean#L25-L31) | For absolutely summable complex coefficients on the integer frequency lattice in three dimensions, the product coefficient is their convolution. Embedding $n$ on the first axis and iterating the finite convolution gives another implementation of the ternary coefficient. |
| F03 | **Methboke** · [integral_complexFiniteSynthesis_normSq](https://github.com/randogelist/Methboke/blob/fb78468d9a9e3b6586b06b3461d485a4127a37e3/Material/_vendor/SingularClosure/FiniteParseval.lean#L116-L125) | The squared norm of a complex finite synthesis integrates to the sum of squared coefficients on the unit cube. First-axis frequencies, one component and unit volume in the two unused coordinates give the project’s Parseval energy $V_N$. |

## Major arcs and the AHVR phase

| ID | Project and endpoint | Contribution and hypotheses |
| --- | --- | --- |
| A01 | **AHVRPNT** · [twistCoeff](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeArithmetic.lean#L39-L47) · [psiSum and psiError](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeMellin.lean#L15-L21) | The coefficient is $\chi(n)\Lambda(n)$ and vanishes off prime powers. The sharp partial sum uses a floor cutoff. The centering term $t\mathbf1_{q=1}$ is the principal contribution in the primitive-character interface. |
| A02 | **AHVRPNT** · [rawCharacterEstimate_of_importedFormula](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeTruncatedImport.lean#L67-L101) · [RawCharacterEstimate](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeBoundary.lean#L19-L21) | For a primitive character of positive conductor, ArithmeticHilbertVectorResolvent gives a sharp error at most $C_\chi(L_\chi+\log t)^2\sqrt t$ for every $t>1$. The theorem signature quantifies the constants after the character. |
| A03 | **AHVRPNT** · [characterResponse_real_axis_upper](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeRealResponse.lean#L34-L44) · [characterDyadicZeroCount_of_ahvr](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeCount.lean#L35-L46) · [reciprocalZeroBound_of_dyadicCount](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeExplicitFormula.lean#L141-L152) | Track real-axis constants through multiplicity-weighted zero counts and reciprocal zero sums. The dyadic count uses the resolvent and primitivity. The reciprocal step takes textbook Dirichlet GRH and the dyadic count. This is the source path for extracting conductor dependence. |
| A04 | **AHVRPNT** · [primeSum_by_parts](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeArithmetic.lean#L126-L140) | Exact summation by parts for the project’s complex Dirichlet polynomial with weight $n^{-s}$. Its proof invokes generic finite Abel summation, useful when replacing that weight by an additive phase. |
| A05 | **Smoll-Reemanian** · [finiteAbelSum and finiteVonMangoldtAbel](https://github.com/randogelist/Smoll-Reemanian/blob/9dd27dc04d3ab7d256d41f0c5cee5dcee14dbde4/SmollReemanian/StrongPNTPrimeAbelEnvelope.lean#L101-L124) | Exact finite Abel summation for arbitrary real sequences and weights. Take real and imaginary parts to obtain the complex identity, including both cross terms when both inputs are complex. No PNT assumption is used by this lemma. |
| A06 | **attack-on-stokes, arithmetic cutout** · [norm_gaussSum_of_isPrimitive and polya_vinogradov](https://github.com/randogelist/attack-on-stokes/blob/2de1f14d2ff9e7cd61f5e7b8f480368ef90f6fdf/LeanCutout/Library/AHVR-4330-v6/file_0000000074588243b694003a9dc7fac8-v1/dependencies/compact-4330/project/src/Lib/Analytic/PolyaVinogradov/PolyaVinogradov.lean#L20-L30) | Primitive Gauss sums have modulus $\sqrt q$. A nonprincipal character has an explicit initial-interval sum bound $2\sqrt q(1+\log q)$. This controls character sums without prime weights and calibrates the finite Fourier side of W04. |

## Finite corrections and the minor arcs

| ID | Project and endpoint | Contribution and hypotheses |
| --- | --- | --- |
| C01 | **Methlib** · [theta_le_log4_mul_x_native](https://github.com/randogelist/Methlib/blob/4813604a46179c745b82f51bee51a186e9f4cc2d/HILBERT-SUPERIORITY-PNT/NativeChebyshevBound.lean#L143-L149) | For every real $x\ge0$, $\vartheta(x)\le(\log4)x$. This supplies an explicit bound for prime powers at each exponent. |
| C02 | **Methlib** · [vonMangoldt_apply_prime_native](https://github.com/randogelist/Methlib/blob/4813604a46179c745b82f51bee51a186e9f4cc2d/HILBERT-SUPERIORITY-PNT/NativeMangoldtPrime.lean#L13-L20) · [vonMangoldt_apply_pow_native](https://github.com/randogelist/Methlib/blob/4813604a46179c745b82f51bee51a186e9f4cc2d/HILBERT-SUPERIORITY-PNT/NativeMangoldtPow.lean#L13-L23) · [vonMangoldt_le_log_native](https://github.com/randogelist/Methlib/blob/4813604a46179c745b82f51bee51a186e9f4cc2d/HILBERT-SUPERIORITY-PNT/NativeMangoldtBound.lean#L14-L21) | At a prime $p$, $\Lambda(p)=\log p$. For $j>0$, $\Lambda(p^j)=\Lambda(p)$. Also $\Lambda(n)\le\log n$. These give the finite mass and energy bounds below. |
| C03 | **Methlib** · [vonMangoldt_sum_native and vonMangoldt_mul_zeta_native](https://github.com/randogelist/Methlib/blob/4813604a46179c745b82f51bee51a186e9f4cc2d/HILBERT-SUPERIORITY-PNT/NextMangoldtDivisorSum.lean#L23-L43) | The finite divisor sum of $\Lambda$ is $\log n$, equivalently $\Lambda*\mathbf1=\log$ under Dirichlet convolution. This also bounds the truncated divisor weights in Vaughan’s identity. |
| V01 | **Riemann-Hypothesis-Final, NativeMobius** · [coeff_abs_le_one and mobius_floor_sum](https://github.com/randogelist/Riemann-Hypothesis-Final/blob/1bd82b84d91f963234424039a4a7fafb162f98b5/research/native-mobius/NativeMobius/Arithmetic.lean#L17-L60) | The native rational Möbius coefficient has absolute value at most one. Its floor sum equals one for positive input. Differencing successive floor sums gives divisor cancellation. These are arithmetic inputs to a Type I/II split. |
| V02 | **Methboke** · [FINITE_WEIGHTED_SCHUR](https://github.com/randogelist/Methboke/blob/fb78468d9a9e3b6586b06b3461d485a4127a37e3/Material/_vendor/QuasiFeffermanB/ThetaSchur.lean#L28-L37) | The finite weighted Schur theorem bounds a quadratic form for any symmetric nonnegative matrix with a supplied weighted row bound. It can act on the absolute Gram matrix of a Type II rectangle. |

## Related endpoints and their limits

| ID | Project and endpoint | Contribution and hypotheses |
| --- | --- | --- |
| S01 | **Generalized-Dirichlet-L-Function-Hypothesis** · [TEXTBOOK_GENERALIZED_RIEMANN_HYPOTHESIS_IFF_GRH](https://github.com/randogelist/Generalized-Dirichlet-L-Function-Hypothesis/blob/c399936b0b1bba945db1e745dfc03801589d2ba1/TextbookDirichletGRH.lean#L127-L139) | Equivalence between all-character and primitive Dirichlet GRH. Reuse for the zero-location hypothesis. The prime-sum estimate itself is A02. |
| S02 | **Finite-Dirichlet-Factorization-Closure-of-GRH, compact adapter branch** · [eventually_primeError_le_rpow](https://github.com/randogelist/Finite-Dirichlet-Factorization-Closure-of-GRH/blob/fa8ae3c46bc29e3407050bc5b4aa0c1ae51ebd72/grh-compact/src/RHNative/CompactPrimeError.lean#L43-L49) · [kernel and primeError](https://github.com/randogelist/Finite-Dirichlet-Factorization-Closure-of-GRH/blob/fa8ae3c46bc29e3407050bc5b4aa0c1ae51ebd72/grh-compact/src/New/Endgame/PrimeError.lean#L23-L39) | For fixed project parameters and $0<\varepsilon<1/100$, the specific remainder is eventually at most $x^{-1/2+8\varepsilon}$. Its kernel uses a reciprocal weight, one residue class and a quadratic twist. Arbitrary additive offsets and a numerical onset require other estimates. |
| S03 | **attack-on-stokes, GGH** · [packetScore_completion](https://github.com/randogelist/attack-on-stokes/blob/2de1f14d2ff9e7cd61f5e7b8f480368ef90f6fdf/Spine/M04/DualGP.lean#L52-L59) | An exact least-squares square completion under a Hilbert-space normal equation. An arithmetic realization and a quantitative bound would be needed to use it on the minor arcs. V02 already accepts a concrete arithmetic Gram matrix. |

## B-Tier deductions from these endpoints

**1. The finite correction already has an explicit bound.** For $N\ge7$, put $J=\lfloor\log N/\log2\rfloor$ and $T_N=\sum_{j=2}^{J}N^{1/j}$. Use the route's common cutoff $0\le w_N(n)\le1$. Applying C01 to each prime-power root and C02 to the remaining factors gives

$$
U_N\le U_N^*=\log2+(\log4)T_N,\qquad
V_N\le V_N^*=(\log4)(\log N)(N+T_N).
$$

Indeed $U_N$ marks 2 and the proper prime powers. For $V_N$, bound one factor of $\Lambda(n)$ by $\log N$ and sum the other by prime exponent, including exponent one. Thus W03 can use $3U_N^*V_N^*$ for the contamination from triples containing an excluded coordinate. This bound applies at each $N$ without an asymptotic threshold.

**2. A fixed rational phase follows from the sharp character estimates.** Write $X=N-1$, $g(n)=w_N(n)e(\beta n)$ with $e(t)=\exp(2\pi it)$, and
$$
D_q(X)=\max_{\chi\bmod q}\max_{0\le m\le X}
\left|\sum_{n\le m}\chi(n)\Lambda(n)-\mathbf1_{\chi=\chi_0}m\right|,
\qquad
L_g=|g(X)|+\sum_{1\le n<X}|g(n+1)-g(n)|.
$$
For each fixed $q$, A02 bounds the finitely many inducing primitive sums under its resolvent hypothesis. Removing prime powers at primes dividing $q$ costs at most $\omega(q)\log X$ per character. By W04 its expansion coefficients satisfy $\sum_\chi|c_\chi|^2=1$. A04–A05 and Cauchy–Schwarz then give
$$
\left|S_N(a/q+\beta)-\frac{\mu(q)}{\varphi(q)}
                  \sum_{n=1}^{X}g(n)\right|
\le \sqrt{\varphi(q)}\,D_q(X)L_g+\omega(q)\log X
\qquad ((a,q)=1).
$$
The last term comes from nonunits in the original prime sum. For growing $q$, A03 gives a concrete place to begin estimating constants. Its real-axis proof chooses a constant bounded by $|\log(q/\pi)|+3+\sum_{n\ge2}(\log n)/n^2$, using C02 and $|\chi(n)|\le1$. An integrated bound for $A_N$ still requires tracking the other constants and summing the errors over the chosen arcs.

**3. The arithmetic and matrix parts of a Vaughan block have separate endpoints.** In Dirichlet convolution, let $\mathbf1(n)=1$ on positive integers. Split $\mu=\mu_{\le u}+\mu_{>u}$ and $\Lambda=\Lambda_{\le v}+\Lambda_{>v}$. From C03 and the divisor cancellation in V01,
$$
\Lambda=\Lambda_{\le v}+\mu_{\le u}*\log
-\mu_{\le u}*\mathbf1*\Lambda_{\le v}
+\mu_{>u}*\mathbf1*\Lambda_{>v}.
$$
The last term has bilinear coefficients with $|\mu_{>u}(m)|\le1$ and $0\le(\mathbf1*\Lambda_{>v})(n)\le\log n$. For interval blocks $I,J$ the exponential sum has phase $e(\alpha ij)$. Cauchy–Schwarz on the $J$ coefficient and the finite geometric-sum bound give a symmetric Gram majorant
$$
H_{ii'}=\min\!\left(|J|,\frac{1}{2\|\alpha(i-i')\|_{\mathbb R/\mathbb Z}}\right).
$$
Use $|J|$ at integral phases. The condition $ij\le X$ still leaves an interval in $j$ for each pair of rows. With $C=\max_i\sum_{i'}H_{ii'}$, V02 gives a block bound $\sqrt C\,\|a\|_2\|b\|_2$ for the two coefficient vectors. To obtain the required $K_N$ one must bound the row sums on the chosen minor arcs, control Type I, and sum the blocks with the project cutoff. The Schur inequality itself takes the row bound as input.

## Build order and evidence

1. **Finite identities and energy** — W01/W02, F01/F03, C01/C02. These yield explicit inputs to W03.
2. **Major arcs** — W04, A01/A02 and A05 first. Use A03 to track conductor dependence and compute the integrated error on the actual arcs.
3. **Minor arcs** — C03, V01 and V02 first. Prove the arithmetic row and Type I bounds before using S03 as a GGH representation.
4. **Common range** — combine the two bounds in W03 with the same cutoff and an effective threshold covered by the ternary finite base.

This is a static index of selected source revisions, including the compact adapter branch. Some modules have historical checks at their own revisions. Those records do not certify a combined weak Goldbach build. Neither a native end-to-end Vaughan supremum nor a matched numerical major/minor threshold was identified here. The historical label P_TGRH_D_SMOOTH_VON_MANGOLDT_ERROR remains unlocated as a pinned declaration in the inspected sources. The corresponding sharp-cutoff source is A02.

AHVRPNT's pinned mathlib also has the [Möbius–Mangoldt convolution identities](https://github.com/leanprover-community/mathlib4/blob/db584cd6d46c92f209a44c0f1c829460d327499d/Mathlib/NumberTheory/ArithmeticFunction/VonMangoldt.lean#L119-L136), [Möbius inverse](https://github.com/leanprover-community/mathlib4/blob/db584cd6d46c92f209a44c0f1c829460d327499d/Mathlib/NumberTheory/ArithmeticFunction/Moebius.lean#L176-L183) and [Dirichlet rational approximation](https://github.com/leanprover-community/mathlib4/blob/db584cd6d46c92f209a44c0f1c829460d327499d/Mathlib/NumberTheory/DiophantineApproximation/Basic.lean#L147-L153). These upstream dependencies are outside the 21 project entries.

The manuscript now derives [all-character AHVR from compact Dirichlet GRH](AHVR_GGH_WEAK_GOLDBACH_B.md#the-b-tier-proof-of-ahvr), gives the [ordinary weak Goldbach equivalence](AHVR_GGH_WEAK_GOLDBACH_B.md#ahvr-and-ordinary-weak-goldbach), and proves a [quantitative residue-class criterion](AHVR_GGH_WEAK_GOLDBACH_B.md#a-quantitative-ternary-converse). The W03 error budget above remains the target for the project's native circle-method proof.
