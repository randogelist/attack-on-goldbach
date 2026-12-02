# Attack on Goldbach

This project derives exact identities for Goldbach representation counts. The first active target is the native ternary route for odd $N>5$.

## First target · native weak Goldbach

The route AHVR_GGH_WEAK_GOLDBACH_B starts from the ordered prime-triple identity
$
G_3(N)=\int_0^1\left(\sum_{p<N}(\log p)e^{2\pi i p\alpha}\right)^3 e^{-2\pi iN\alpha}\,d\alpha .
$
Phased AHVRPNT estimates on the major arcs, a GGH/Vaughan estimate on the minor arcs, and a finite base are the inputs to the project's conditional proof. The ternary theorem is known unconditionally. The native estimates and their common numerical threshold remain open within the project. [Ternary identity, certificate and first major-arc calculation](PREPRINT_FORMALISATION/AHVR_GGH_WEAK_GOLDBACH_B.md)

**AHVR is B-Tier proved and A-Tierable.** The compact Dirichlet GRH theorem supplies zero placement. The project’s Hadamard expansion then supplies the primitive-character witnesses required by its AHVR constructor. Combining that result with Helfgott’s theorem gives the literal equivalence $\mathrm{AHVR}\iff\mathrm{WeakGoldbach}$. The manuscript also derives a quantitative converse from weighted ternary counts in each reduced residue class. A Lean verification of the full AHVR construction remains pending. [AHVR proof](PREPRINT_FORMALISATION/AHVR_GGH_WEAK_GOLDBACH_B.md#the-b-tier-proof-of-ahvr) · [Weak Goldbach equivalence](PREPRINT_FORMALISATION/AHVR_GGH_WEAK_GOLDBACH_B.md#ahvr-and-ordinary-weak-goldbach) · [Quantitative converse](PREPRINT_FORMALISATION/AHVR_GGH_WEAK_GOLDBACH_B.md#a-quantitative-ternary-converse)

[Indexed GitHub endpoints for the native ternary route](PREPRINT_FORMALISATION/WEAK_GOLDBACH_ENDPOINT_INDEX.md)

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
