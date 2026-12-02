# Three expressions for the same weighted prime-pair count

Fix an even integer $N\ge4$. For each prime $p<N/2$ coprime to $N$, write $m_p=N-p$. Call this set of primes $\mathcal P_N$. For any real weight $h$ on $\mathcal P_N$ put

$$
Y_h(N)=\sum_{\substack{p\in\mathcal P_N\\m_p\ {\rm prime}}}h(p).
$$

This counts each distinct-prime pair once with its smaller prime first. If a member of a prime pair divides $N$, it divides the other prime as well, so the pair is diagonal. In the notation of the [character identity](GOLDBACH_PARITY_ENERGY.md), choosing $h(p)=\log p\log(N-p)$ gives $G(N)=2Y_h(N)+D(N)$ and hence

$$
Y_h(N)=\frac{E_+(N)-E_-(N)}{2\varphi(N)}.
$$

All three expressions below use the same $h$. They also apply to $h=1$, which counts distinct-prime representations without weights.

## 1. Expansion by primitive conductors

Let $P$ be the product of odd primes $\ell\le\sqrt N$ with $\ell\nmid N$, and put $\delta=\prod_{\ell\mid P}(\ell-2)/(\ell-1)$. For $p\le\sqrt N$ set $w(p)=(p-1)/(p-2)$, and for larger $p$ set $w(p)=1$. All $p\in\mathcal P_N$ are odd. Then

$$
Y_h(N)=\delta\sum_{d\mid P}\frac{\mu(d)}{\prod_{\ell\mid d}(\ell-2)}
\sum_{\chi\bmod d}^{*}\overline{\chi(N)}
\sum_{p\in\mathcal P_N}w(p)h(p)\chi(p).
$$

The star selects primitive characters, including the character at $d=1$. For a unit $p\bmod\ell$, the local factor
$$
\frac{\ell-2}{\ell-1}
\left(1-\frac{1}{\ell-2}\sum_{\chi\bmod\ell,\ \chi\ne\chi_0}
\overline{\chi(N)}\chi(p)\right)
$$
equals the indicator of $p\not\equiv N\bmod\ell$. At $\ell=p$ it equals $(p-2)/(p-1)$, canceled by $w(p)$. Multiplication and the Chinese remainder theorem give the expansion. Every composite $m_p$ has a prime divisor at most $\sqrt N$ and coprimality ensures that divisor occurs in $P$. Every prime $m_p$ exceeds $\sqrt N$. When $N=4$ the anchor set is empty.

## 2. Möbius divisor expansion

For $1\le d<N$, let
$$
U_d(h)=\sum_{\substack{p\in\mathcal P_N\\d\mid m_p}}
h(p)\frac{\log(m_p/d)}{\log m_p}.
$$
Möbius inversion gives $\sum_{d\mid m}\mu(d)\log(m/d)=\Lambda(m)$. For $m>1$, the quotient $\Lambda(m)/\log m$ is $1/j$ at a prime power $m=r^j$ and zero otherwise. Removing proper powers therefore gives
$$
Y_h(N)=\sum_{d<N}\mu(d)U_d(h)
-\sum_{\substack{p\in\mathcal P_N\\m_p=r^j,\ r\ {\rm prime},\ j\ge2}}\frac{h(p)}j .
$$

## 3. Subtraction of semiprimes after sieving

Put $y=N^{1/3}$ and $P(y)=\prod_{\ell\le y,\,\ell\ {\rm prime}}\ell$. Then
$$
Y_h(N)=
\sum_{\substack{p\in\mathcal P_N\\(m_p,P(y))=1}}h(p)
-
\sum_{\substack{y<r\le s,\ r,s\ {\rm prime}\\N-rs\in\mathcal P_N}} h(N-rs).
$$

A prime complement survives since $m_p>N/2>y$. A composite survivor has exactly two prime factors counted with multiplicity, since three factors exceeding $y$ have product exceeding $N$. The ordering $r\le s$ subtracts each surviving semiprime once, including a square.

## Related derivations

Huang and Li, §3, expand the von Mangoldt function by Möbius inversion in a Goldbach correlation. Gou, Wang and Xu, §3.5, study a parity-weighted second moment of logarithmic derivatives. Ziller and Morack formulate divisibility in paired progressions. These references give background for the three representations. [Huang–Li](https://arxiv.org/pdf/2005.03811v2) · [Gou–Wang–Xu](https://arxiv.org/pdf/2611.18825v1) · [Ziller–Morack](https://arxiv.org/pdf/1706.00317)
