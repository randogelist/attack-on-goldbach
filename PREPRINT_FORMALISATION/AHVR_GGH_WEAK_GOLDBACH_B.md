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
