# Conditional routes to binary Goldbach

The project target is every even integer $N\ge4$. Throughout, Dedekind RH means the Riemann hypothesis for the Dedekind zeta function of every number field. Its cyclotomic cases imply Dirichlet GRH by the factorization into primitive Dirichlet $L$-functions. This supplies the ordinary spectral hypothesis in the ratios route. A family correlation remains an additional assumption. [Cyclotomic factorization, MIT 18.785, Theorem 19.15](https://ocw.mit.edu/courses/18-785-number-theory-i-fall-2021/mit18_785f21_full_lec.pdf)

## Three exact arithmetic tests

Each test below applies to an individual even $N$ with $N/2$ composite. The case $N/2$ prime is discharged by the diagonal. Put $\mathcal P_N=\{p\le N/2:p\text{ prime},\ p\nmid N\}$. Every representation in the remaining cases has its smaller prime in this set. These are equivalent formulations of the open positivity question. The [even–odd identity](GOLDBACH_PARITY_ENERGY.md) gives a shorter character formulation at modulus $N$.

**1. Conductor tail.** Write $P$ for the product of odd primes $\ell\le\sqrt N$ with $\ell\nmid N$, and $\delta=\prod_{\ell\mid P}(\ell-2)/(\ell-1)$. For $p\in\mathcal P_N$ set $w(p)=(p-1)/(p-2)$ when $p\le\sqrt N$ and $w(p)=1$ otherwise. The denominator is positive because $p$ is odd. For each divisor $d\mid P$ set

$$
B_d=\frac{\mu(d)}{\prod_{\ell\mid d}(\ell-2)}
\sum_{\chi\bmod d}^{*}\overline{\chi(N)}
\sum_{p\in\mathcal P_N}w(p)\log p\,\chi(p),
$$

where the star denotes primitive characters and $d=1$ gives the trivial character. Then $\delta\sum_{d\mid P} B_d=\sum_{p\in\mathcal P_N,\ N-p\ {\rm prime}}\log p$. To see this, expand the product of the local indicators excluding $p\equiv N\bmod\ell$ on units. At $\ell=p$ every character in the nonprincipal local sum vanishes. The resulting local factor $(p-2)/(p-1)$ is canceled by $w(p)$. All prime factors needed to detect a composite $N-p$ occur in this test, since $p\nmid N$ and $N-p\ge N/2>\sqrt N$ for $N>4$.

Take $Q=\max(1,\sqrt N/\log^4 N)$. Let $K=\sum B_d$ over $d\mid P$ with $d\le Q$ or $d$ prime, counting overlaps once, and let $R$ be the sum over the other divisors. Positivity gives $R\ge-K$ for free. The exact obligation is **$R\ne-K$**.

**2. Möbius divisor sum.** Let
$$
T_d=\sum_{\substack{p\in\mathcal P_N\\p\equiv N\bmod d}}\log p\,\log((N-p)/d),\qquad
K_\mu=\sum_{d\le Q}\mu(d)T_d .
$$
Let $E_{\rm pp}$ be the sum of $\log p\log r$ over $p\in\mathcal P_N$ with $N-p=r^j$, $r$ prime and $j\ge2$. The exact obligation is **$\sum_{Q<d<N}\mu(d)T_d>E_{\rm pp}-K_\mu$**. Expanding $\Lambda(m)=\sum_{d\mid m}\mu(d)\log(m/d)$ shows that the excess is exactly the sum of $\log p\log(N-p)$ over the genuine representations in this orientation. In the remaining term $N-p=kd$ forces $k<N/Q$.

**3. Prime versus semiprime.** Take $y=N^{1/3}$ and let $S$ count $p\in\mathcal P_N$ for which $N-p$ has no prime divisor at most $y$. Let $T$ count prime pairs $y<r\le s$ for which $N-rs\in\mathcal P_N$. Every prime complement survives. Every composite survivor has exactly two prime factors counted with multiplicity, since three factors exceeding $y$ have product exceeding $N$. Squares occur once. The exact obligation is **$T\le S-1$**. The integer $S-T$ counts the representations with the smaller prime first.

## What the literature supplies

| Route | Additional arithmetic input | Consequence and scope |
| --- | --- | --- |
| Gou–Wang–Xu, Theorem 1.1 | Dirichlet GRH and their primitive Dirichlet family ratios Hypothesis 1.1 at every conductor with a fixed saving $0<\omega\le1/2$ | Weighted Goldbach asymptotic with a power saving for every even target, hence a genuine representation for every sufficiently large even integer. November 2026 preprint. |
| Huang–Li, Corollary 1 | Möbius-twisted Elliott–Halberstam distribution beyond exponent $1/2$ | Bombieri–Vinogradov supplies the ordinary input. The published conditional theorem gives genuine representations for all sufficiently large even integers. |
| Ziller–Morack, Theorem 4.1 | Their Conjecture 6, $h_2(k)<p_k^2-p_k$ for every $k\ge3$ | The full paired Jacobsthal bound implies Goldbach for every even integer covered by the conjecture, with $4=2+2$. Deriving the paired bound from Dedekind RH remains open. |

**Spectral interface.** Under the ratios hypothesis the weighted count is $N\mathfrak S(N)+O_\varepsilon(N^{1-\omega+\varepsilon})$. For even $N$ the singular series is bounded below by the positive constant $2\prod_{\ell>2}(1-(\ell-1)^{-2})$, with product over primes. Choose $\varepsilon=\omega/2$. Terms involving at least one proper prime power have total weight $O(\sqrt N\log^2 N)$ because there are $O(\sqrt N)$ such powers up to $N$. Removing them leaves a positive prime-pair count for sufficiently large $N$. Section 3.5 studies a parity-weighted second moment of logarithmic derivatives. Connecting AHVRPNT to this moment requires a uniform family estimate. [Gou–Wang–Xu, Hypothesis 1.1, Theorem 1.1 and §3.5](https://arxiv.org/abs/2611.18825v1)

**Divisor interface.** Fix $0<\eta<1/2$, and write $F_N(n)=\Lambda(n)\mu(N-n)$. A sufficient hypothesis for Huang–Li's argument, for every $A>0$ uniformly in sufficiently large even $N$, is

$$
\sum_{\substack{q\le N^{1/2+\eta}\\(q,N)=1}}
\max_{y<N}\left|
\sum_{\substack{n\le y\\n\equiv N\bmod q}} F_N(n)
-\frac{1}{\varphi(q)}\sum_{n\le y}F_N(n)
\right|\ll_{A,\eta}\frac{N}{(\log N)^A}.
$$

The moving cutoff and reflected factor matter. The modulus condition expresses the divisibility $q\mid N-n$ from the divisor split. The fixed residue class suffices by the remark after Corollary 1. [Huang–Li, pp. 4–5](https://arxiv.org/pdf/2005.03811v2) · [Published chapter](https://doi.org/10.1007/978-3-030-67996-5_17)

**Paired sieve and divisor exponents.** The paired Jacobsthal conjecture ranges over arbitrary starts and even differences. The cited implication can be used if that bound is assumed. The Ramanujan divisor-exponent idea from the project remains a research lead: a bound for the size or mean error of a divisor count still needs a transfer to the signed moving-target correlation above. [Ziller–Morack, Conjecture 6 and Theorem 4.1](https://arxiv.org/pdf/1706.00317)

## Finite coverage

Oliveira e Silva, Herzog and Pardi verified each even $4\le N\le X$ for $X=4\cdot10^{18}$. For either asymptotic route an explicit positivity threshold $N_0$ suffices for full coverage if the analytic result holds for every even $N\ge N_0$ and all even $N$ with $X<N<N_0$ have also been covered. The cited asymptotic estimates do not establish that numerical overlap here. With only Dedekind RH assumed, the unresolved step is proving pointwise strict positivity for every remaining target, either directly or through an additional hypothesis proved from it. [Computational verification, Mathematics of Computation 83 (2014), 2033–2060](https://doi.org/10.1090/S0025-5718-2013-02787-1)
