# The native weak Goldbach route

**Active B-Tier target** · AHVR_GGH_WEAK_GOLDBACH_B

Weak Goldbach states that every odd integer $N>5$ is a sum of three primes, with repetition allowed. Helfgott proved this unconditionally. The project route starts from the ternary additive-fiber identity. Its conditional theorem takes an AHVR major-arc estimate, a GGH/Vaughan minor-arc estimate and a finite base. The endpoint is known externally. The two native analytic estimates remain to be established with compatible parameters. [Helfgott, The ternary Goldbach problem](https://arxiv.org/abs/1501.05438)

## The ternary identity

Write $e(t)=\exp(2\pi i t)$. At fixed odd $N>5$, let $v_N(k)=\log k$ for primes $k<N$, and zero otherwise. For any vector $v$ supported on $1\le k<N$ put $P_v(\alpha)=\sum_k v(k)e(k\alpha)$. Let $b_N^+(i,j,k)=\mathbf1_{i+j+k=N}$. For real $v$, coefficient extraction gives

$$
\langle v^{\otimes3},b_N^+\rangle
=\sum_{i+j+k=N}v(i)v(j)v(k)
=\int_0^1 P_v(\alpha)^3e(-N\alpha)\,d\alpha .
$$

Indeed the integral of each expanded term vanishes unless $i+j+k=N$. For $v=v_N$ this is the ordered logarithmically weighted three-prime count $G_3(N)$. Its positivity is equivalent to a representation of this particular $N$. Setting $v_N(2)=0$ gives $G_3^{\rm odd}(N)$, the count using only odd primes. The exact conversion is

$$
G_3(N)=G_3^{\rm odd}(N)+3\mathbf1_{\mathbb P}(N-4)(\log 2)^2\log(N-4).
$$

A triple for odd $N$ containing a 2 must contain exactly two. This explains $7=2+2+3$ and why the odd-prime analytic certificate can start at $X\ge9$.

## Reusing the binary character identity

Choose the first odd prime $p$ and set $m=N-p$. Two odd primes sum to at least 6. With the energies and diagonal $D(m)$ of the [binary identity](GOLDBACH_PARITY_ENERGY.md), the unweighted-cutoff ternary count is exactly

$$
\boxed{\displaystyle
G_3^{\rm odd}(N)=
\sum_{\substack{3\le p\le N-6\\p\ {\rm prime}}}
(\log p)
\left[
D(N-p)+\frac{E_+(N-p)-E_-(N-p)}{\varphi(N-p)}
\right].}
$$

For even $m\ge6$ a binary prime pair cannot contain 2, since its partner would be even. The bracket is therefore the ordered odd-prime pair count at $m$. Summing counts every ordered triple once by its first coordinate, including repetitions. At $N=9$ the only term is $p=3$, yielding $(\log 3)^3$. Each summand is nonnegative, so positivity of this sum only asks for one contributing shift $N-p$.

## The recovered certificate

Choose a single real cutoff $0\le w_N(n)\le1$ supported on $1\le n<N$ for each odd $N$. A sharp cutoff is allowed. Set $f(n)=\Lambda(n)w_N(n)$ and $S_N(\alpha)=\sum_n f(n)e(n\alpha)$. Let $R_\Lambda(N)$ be the coefficient at $N$ in $S_N^3$, and let $G_{3,w}^{\rm odd}$ retain just triples of odd primes with the same weights. Then $R_\Lambda=G_{3,w}^{\rm odd}+B_N$ with $B_N\ge0$. Every triple in $B_N$ has a coordinate equal to 2 or to a proper prime power.

For example, the sharp cutoff has the usual main term
$
M_N=\frac{N^2}{2}\!
\prod_{\ell\mid N}\left(1-\frac{1}{(\ell-1)^2}\right)
\prod_{\ell\nmid N}\left(1+\frac{1}{(\ell-1)^3}\right)
$
with products over primes. For odd $N$ each factor is positive and the products converge. The local factors are $1-c_\ell(N)/(\ell-1)^3$, where the Ramanujan sum $c_\ell(N)$ is $\ell-1$ for $\ell\mid N$ and $-1$ otherwise. The factor $1/2$ is the continuous area of the ternary simplex at normalized sum 1. Smoothing changes that area to the matching weighted integral.

For the specified cutoff and major/minor arcs, take $M_N$ as the prescribed real singular-series/singular-integral main term, and $E_N=R_\Lambda(N)-M_N$. Fix an integer $X\ge9$ and a real $0\le Y<1$. The original certificate $H_{X,Y}^{\mathrm{WG},\sharp}$ requires, for every odd $N\ge X$,

$$
M_N>0,\qquad 0\le B_N\le Q_N,\qquad |E_N|+Q_N\le Y M_N .
$$

Consequently $G_{3,w}^{\rm odd}(N)\ge(1-Y)M_N>0$. Together with a representation for each odd $7\le N<X$, this proves the conditional implication AHVR_GGH_WEAK_GOLDBACH_B. Small values may use the prime 2. Numerical native values of $X,Y$ have yet to be established. Helfgott and Platt give an external finite base covering all odd $N$ through $8.875\cdot10^{30}$. Its use requires overlap with the actual analytic range. [Helfgott–Platt, finite verification](https://doi.org/10.1080/10586458.2013.831742)

## Bounds for the two analytic inputs

The following sufficient inequality makes the error terms in the certificate measurable at the same $N$. Let $\mathfrak M$ be the chosen major arcs and $\mathfrak m$ their complement. Define

$$
V_N=\sum_n f(n)^2,\qquad
U_N=f(2)+\sum_{\substack{p^j<N\\p\ {\rm prime},\ j\ge2}} f(p^j),\qquad
K_N=\sup_{\alpha\in\mathfrak m}|S_N(\alpha)|.
$$

In $U_N$ each excluded integer occurs once. If a coordinate of a bad triple is fixed to $b$, its other two coordinates contribute at most $V_N$ by Cauchy–Schwarz applied to $f(t)$ and $f(N-b-t)$, extended by zero. A union bound over the three choices gives $B_N\le3U_NV_N$. Parseval gives $\int_0^1|S_N|^2=V_N$, hence the absolute minor-arc contribution is at most $K_NV_N$. If $A_N$ bounds the absolute difference between the major-arc integral and $M_N$, it is sufficient to prove

$$
\boxed{A_N+(K_N+3U_N)V_N\le Y M_N \qquad(N\ge X,\ N\ {\rm odd}).}
$$

- **AHVRPNT with additive phase** supplies the target $A_N$. Near a reduced fraction $a/q$, expand $e(an/q)$ on the units modulo $q$ into Dirichlet characters, retain the terms with $(n,q)>1$ separately, and use partial summation for the remaining phase $e((\alpha-a/q)n)w_N(n)$. The known primitive-character estimate is a starting input. Uniformity in the selected moduli and offsets and an integrated major-arc error bound are the additional steps. [Pinned AHVRPNT estimate](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeTruncatedImport.lean#L67-L83)
- **GGH_VAUGHAN_MINOR_ARC_BLOCK** targets $K_N$ for the same arcs and cutoff. When $M_N\gg N^2$, the earlier sufficient asymptotic target $K_N=o(N/\log N)$ gives $K_NV_N=o(N^2)$ because $V_N\le(\log N)\sum_{n<N}\Lambda(n)\ll N\log N$. Also $U_N\ll\sqrt N$ by the Chebyshev bound summed over proper prime powers. Thus $3U_NV_N=o(N^2)$. Converting the asymptotic bounds to the full certificate still requires the major-arc estimate and a common effective range. [Helfgott, major arcs](https://arxiv.org/abs/1305.2897) · [Helfgott, treatment of the three-prime problem](https://arxiv.org/abs/1312.7748)

### First finite calculation on a major arc

For $\alpha=a/q+\beta$, $(a,q)=1$, set
$$
c_\chi(a,q)=\frac{1}{\varphi(q)}
\sum_{u\bmod q}^{\times} e(au/q)\overline{\chi(u)}.
$$
Finite character orthogonality gives the exact transfer
$$
S_N(\alpha)=
\sum_{\chi\bmod q}c_\chi(a,q)\sum_{n<N} f(n)\chi(n)e(\beta n)
+\sum_{\substack{n<N\\(n,q)>1}} f(n)e(\alpha n).
$$
The principal coefficient is $\mu(q)/\varphi(q)$ and the nonunit correction has magnitude at most $\omega(q)\log N$, since only powers of primes dividing $q$ contribute. This identity isolates the phased character sums that the major-arc input must estimate. Here $\omega(q)$ counts the distinct prime divisors of $q$.

## The B-Tier proof of AHVR

Here $\mathrm{AHVR}$ denotes the existence of one Hilbert-space resolvent witness for each primitive Dirichlet character, over all positive conductors. The compact Alpöge–Claude proof in the project's dependency tree supplies the theorem `LFunction_eq_zero_re` placing every open-strip Dirichlet zero on the critical line. The compact upstream verification applies to this zero-location theorem. [Project copy of the GRH theorem](https://github.com/randogelist/attack-on-stokes/blob/2de1f14d2ff9e7cd61f5e7b8f480368ef90f6fdf/LeanCutout/Library/AHVR-4330-v6/file_0000000074588243b694003a9dc7fac8-v1/dependencies/compact-4330/project/src/Main.lean#L7-L13) · [Independent check of the compact proof](https://mrubinst.github.io/grh-lean-compact-check/)

For a primitive nonprincipal character $\chi$, let $C_\chi$ be the project's conductor-normalized completed $L$-function and $D_\chi=C_\chi'/C_\chi$. The entire completion has order one and its zeros are the nontrivial zeros. Write them as $\rho_j=\tfrac12+i\gamma_j$, repeating each zero according to multiplicity. Fix $s_0=3/2$. Subtract the logarithmic derivative of the genus-one Hadamard product at $s_0$ from its value at $s=\tfrac12+a+i\tau$, for any real $a\ne0$. This gives

$$
D_\chi(s)-D_\chi(s_0)=
\sum_j\left(\frac{1}{s-\rho_j}-\frac{1}{s_0-\rho_j}\right).
$$

The constant from the exponential factor cancels. Each difference is $(s_0-s)/((s-\rho_j)(s_0-\rho_j))$. Its tail on a compact set away from the zeros is bounded termwise by a constant times $|\rho_j|^{-2}$, a summable family for this order-one completion. Thus one family of real ordinates gives the required unordered sum at every height and on both sides of the critical line. [Project completion](https://github.com/randogelist/attack-on-stokes/blob/2de1f14d2ff9e7cd61f5e7b8f480368ef90f6fdf/LeanCutout/Library/AHVR-4330-v6/file_0000000074588243b694003a9dc7fac8-v1/project/src/AHVRCharacter.lean#L16-L24) · [Hadamard product for completed $L$-functions, §2.2](https://www.math.toronto.edu/zaman/files/thesis.pdf)

Take $b=D_\chi(s_0)$ and $r_j=-1/(s_0-\rho_j)$ in `HasRegularizedExpansion`. These witnesses supply `NonprincipalDivisorSupply`. The native constructor combines them with the conductor-one principal witness. Consequently the paper proof has no outstanding conjectural premise. The remaining Lean work is to prove that supply for the exact project completion and apply the constructor in a verified, premise-free AHVR declaration. The quantitative prime-power reconstruction theorem accepts AHVR as an argument. [Expansion interface](https://github.com/randogelist/attack-on-stokes/blob/2de1f14d2ff9e7cd61f5e7b8f480368ef90f6fdf/LeanCutout/Library/AHVR-4330-v6/file_0000000074588243b694003a9dc7fac8-v1/project/src/AHVRHadamard.lean#L12-L17) · [Nonprincipal supply](https://github.com/randogelist/attack-on-stokes/blob/2de1f14d2ff9e7cd61f5e7b8f480368ef90f6fdf/LeanCutout/Library/AHVR-4330-v6/file_0000000074588243b694003a9dc7fac8-v1/project/src/AHVRForward.lean#L8-L18) · [Principal witness, AHVR constructor and converse to GRH](https://github.com/randogelist/attack-on-stokes/blob/2de1f14d2ff9e7cd61f5e7b8f480368ef90f6fdf/LeanCutout/Library/AHVR-4330-v6/file_0000000074588243b694003a9dc7fac8-v1/project/src/AHVRBuild.lean#L45-L61) · [AHVRPNT theorem](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPNT.lean#L14-L20)

## AHVR and ordinary weak Goldbach

Let $W$ mean that every odd integer greater than five is a sum of three primes. Helfgott supplies a proof of $W$, and the preceding construction supplies a proof of AHVR. Taking the two constant implications gives the literal B-Tier equivalence

$$
\boxed{\mathrm{AHVR}\ \Longleftrightarrow\ W.}
$$

In particular, the implication from $W$ returns the independently constructed AHVR witness. Extracting a resolvent from the existence of representations would require an additional argument. [Helfgott's proof](https://arxiv.org/abs/1501.05438)

There is also a forward implication that **uses** the AHVR hypothesis. The native theorem gives textbook Dirichlet GRH. Restrict its zero-location statement to the primitive characters, conductors and heights in `PlattGRH`. The external Lean theorem then supplies three primes for each odd $N\ge10^{27}$. Its all-range version takes one further input, binary Goldbach for every even $4\le m\le4\cdot10^{18}$, the range verified by Oliveira e Silva, Herzog and Pardi. This is a source-level composition with a published finite input. The project's own circle-method certificate still requires the major- and minor-arc estimates above for the same cutoff and an effective threshold that meets the finite range. [External predicates](https://github.com/calr3/ternary-goldbach/blob/2301f04178cba29cd64c60633b0798bb71319612/TernaryGoldbach/Statement.lean#L51-L65) · [Large- and all-range theorems](https://github.com/calr3/ternary-goldbach/blob/2301f04178cba29cd64c60633b0798bb71319612/TernaryGoldbach/MainTheorems.lean#L18-L31) · [Published finite verification](https://sweet.ua.pt/tos/bib/4.12.html)

## A quantitative ternary converse

For fixed $q\ge1$ and a reduced residue class $u\bmod q$, let $T_{q,u}(X)$ sum $(\log p_1)(\log p_2)(\log p_3)$ over ordered triples of odd primes, with repetition, for which $p_1+p_2+p_3\le X$ and every $p_i\equiv u\bmod q$. Then AHVR holds if and only if the following estimate holds for every $q$, every such class and every $\varepsilon>0$. We prove this at B-Tier through Dirichlet GRH.

$$
T_{q,u}(X)=\frac{X^3}{6\varphi(q)^3}
+O_{q,\varepsilon}\!\left(X^{5/2+\varepsilon}\right)
\qquad (X\to\infty).
$$

To see the forward implication, let $\mu$ put mass $\log p$ at each odd prime in the class, and let $\nu=dx/\varphi(q)$ on $[0,\infty)$. GRH bounds the discrepancy on $[0,y]$ by $O_{q,\varepsilon}((1+y)^{1/2+\varepsilon})$. In $\mu^{*3}-\nu^{*3}=(\mu-\nu)*(\mu^{*2}+\mu*\nu+\nu^{*2})$, integrate that discrepancy against the positive second factor, whose mass on $[0,X]$ is $O_q(X^2)$. The simplex volume gives the main term. [Prime estimates under GRH, Montgomery–Vaughan, Chapter 13](https://personal.science.psu.edu/rcv4/personal/Publications/MNTI/17.0_pp_419_451_Conditional_estimates.pdf)

Conversely, put $P(t)=\int e^{-tx}\,d\mu(x)$. Laplace transformation of the cumulative estimate gives $P(t)^3=(\varphi(q)t)^{-3}+O_{q,\varepsilon}(t^{-5/2-\varepsilon})$ as $t\downarrow0$. Writing $v=1/(\varphi(q)t)$, division by $P(t)^2+P(t)v+v^2\ge v^2$ yields $P(t)=v+O_{q,\varepsilon}(t^{-1/2-\varepsilon})$. Sum these estimates against each Dirichlet character. After removing the principal main term, the Mellin integral at zero converges throughout $\Re s>1/2$ by choosing $\varepsilon<\Re s-1/2$. The omitted prime 2 contributes a finite correction, and the proper-prime-power Dirichlet series converges absolutely there. This continues $-L'/L$ to that half-plane with only the principal pole at one. The functional equation for a primitive character and its conjugate gives the other half of the strip. This converse uses the sizes of the residue-class counts. Ordinary weak Goldbach provides a witness for each odd integer.
