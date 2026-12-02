# Attack on Goldbach

This project derives exact identities for Goldbach representation counts. Each identity is stated at a fixed even integer $N\ge4$ and remains valid when the count is zero.

## The even–odd character identity

Let $G(N)$ be the sum of $\log p\log r$ over ordered prime pairs $p+r=N$. Let $D(N)$ be $(\log(N/2))^2$ when $N/2$ is prime and zero otherwise. For every Dirichlet character modulo $N$ put $A_\chi=\sum_{p<N}\chi(p)\log p$, with the sum over primes. Then

$$
\boxed{\displaystyle
\sum_{\chi(-1)=1}|A_\chi|^2-\sum_{\chi(-1)=-1}|A_\chi|^2
=\varphi(N)\bigl(G(N)-D(N)\bigr).}
$$

The sign selects $p+r=N$ by orthogonality. The diagonal pair $(N/2,N/2)$ accounts for the subtraction because its prime divides the modulus. The finite identity has a complete B-Tier derivation.

- [Character identity, proof and cyclotomic factorization](PREPRINT_FORMALISATION/GOLDBACH_PARITY_ENERGY.md)
- [Three arithmetic expressions for the same weighted count](PREPRINT_FORMALISATION/ARITHMETIC_IDENTITIES.md)
- [Identity register](INDEX-WORTHY.txt) · [Project state and workflow pin](GPT.txt)
