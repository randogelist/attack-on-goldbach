# Attack on Goldbach

The project asks whether the Riemann hypothesis for all Dedekind zeta functions implies that every even integer $N\ge4$ is a sum of two primes. Dedekind RH is an explicit assumption. The implication is open.

## First B-Tier theorem

For every character $\chi$ modulo $N$, let $A_\chi(N)=\sum_{p<N}\chi(p)\log p$, with the sum over primes. Write $E_+(N)$ and $E_-(N)$ for the sums of $|A_\chi(N)|^2$ over even and odd characters, respectively. Then, for every even $N\ge4$,

$$
\boxed{\displaystyle
N\text{ is a sum of two primes}
\quad\Longleftrightarrow\quad
N/2\text{ is prime}\quad\text{or}\quad E_+(N)>E_-(N).}
$$

The proof counts ordered prime pairs by character orthogonality at the single modulus $N$. The separate term for $N/2$ restores the diagonal pair, whose prime divides the modulus. The finite identity has a complete B-Tier derivation and is ready to attempt in Lean. The pointwise strict inequality remains the research target.

- [Exact weighted identity, derivation and formalization dependencies](PREPRINT_FORMALISATION/GOLDBACH_PARITY_ENERGY.md)
- [Equivalent arithmetic tests, conditional literature and finite coverage](PREPRINT_FORMALISATION/CONDITIONAL_ROUTES.md)
- [Theorem and dependency register](INDEX-WORTHY.txt)
- [Project state and pinned workflow](GPT.txt)
