# Goldbach and the even–odd character identity

**Canonical theorem** · GOLDBACH_PARITY_ENERGY_IDENTITY  
**Construction** · Finite ROOT, derived at B-Tier. The proof uses character orthogonality and elementary divisibility.

## Statement

Fix an even natural number $N\ge4$. Let $\mathcal X_N$ be **all** complex Dirichlet characters modulo $N$, including the principal character and the imprimitive characters. Extend each character by zero on nonunits. With natural logarithms put

$$
A_\chi=\sum_{\substack{p<N\\p\ {\rm prime}}}\chi(p)\log p,\qquad
E_\pm(N)=\sum_{\substack{\chi\in\mathcal X_N\\\chi(-1)=\pm1}} |A_\chi|^2.
$$

Let $G(N)$ sum $\log p\log r$ over **ordered** prime pairs $p+r=N$. Let $D(N)=(\log (N/2))^2$ if $N/2$ is prime, and $D(N)=0$ otherwise. Then

$$
\boxed{\quad E_+(N)-E_-(N)=\varphi(N)\bigl(G(N)-D(N)\bigr).\quad}
$$

In particular, $E_+\ge E_-$ for every such $N$. The full Goldbach predicate is equivalent to the disjunction that $N/2$ is prime or $E_+>E_-$. For composite $N/2$, equality of the two sums is exactly the failure event.

## Derivation

1. **Expand the square.** Every $\chi(-1)$ equals $+1$ or $-1$. Thus the left side equals $\sum_\chi\chi(-1)A_\chi\overline{A_\chi}$. Swap the three finite sums. The coefficient on $\log p\log r$ is
   $$\sum_{\chi\in\mathcal X_N}\chi(-p)\overline{\chi(r)}.$$
   If either residue is a nonunit every summand vanishes.
2. **Apply orthogonality.** On units $\overline{\chi(r)}=\chi(r^{-1})$. The coefficient above is $\varphi(N)$ exactly when $-p\equiv r\pmod N$, and zero otherwise. Since $0<p+r<2N$, the congruence selects precisely $p+r=N$.
3. **Restore the diagonal.** If $p+r=N$ and $p\mid N$, then $p\mid r$. Both are prime, hence $p=r=N/2$. Conversely that pair contributes zero to every character sum. It appears once in $G(N)$ with weight $D(N)$. This proves the identity. All prime weights and $\varphi(N)$ are positive. Positivity of the finite sum is therefore equivalent to existence of a pair.

At $N=4$, the only pair is $(2,2)$ and the energy difference vanishes. At $N=8$, the unit pairs are $(3,5)$ and $(5,3)$, so the difference is $8\log 3\log 5$. These examples fix the diagonal and ordering conventions.

## Formalization route

The finite theorem has an unconditional proof route. Give the character sum values in $\mathbb C$, define energies and weights in $\mathbb R$, and take real parts after complex character orthogonality. The assumption $N\ge4$ supplies a nonzero modulus and a positive totient.

| Step | Input at the inspected mathlib revision | Remaining implementation |
| --- | --- | --- |
| Split the finite character sum | DirichletCharacter.Even, DirichletCharacter.Odd, DirichletCharacter.even_or_odd | Rewrite the two filtered real norm-square sums as one signed complex sum. |
| Evaluate each prime-pair coefficient | DirichletCharacter.sum_char_inv_mul_char_eq at $R=\mathbb C$ | Discard nonunits, turn complex conjugation on units into evaluation at the inverse, and apply the lemma with $a=r$, $b=-p$. |
| Recover integer representations | $0<p+r<2N$, prime divisibility, positivity of the real logarithm above 1 | Isolate the diagonal and apply finite-sum positivity to the off-diagonal weights. |

The source revision below is the one recorded by AHVRPNT. The lemma signatures were inspected statically. The formal theorem, build and certification remain pending. [Orthogonality](https://github.com/leanprover-community/mathlib4/blob/db584cd6d46c92f209a44c0f1c829460d327499d/Mathlib/NumberTheory/DirichletCharacter/Orthogonality.lean#L80) · [Character parity](https://github.com/leanprover-community/mathlib4/blob/db584cd6d46c92f209a44c0f1c829460d327499d/Mathlib/NumberTheory/DirichletCharacter/Basic.lean#L533) · [Dependency manifest](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/lake-manifest.json)

## Where AHVRPNT enters

For each primitive character the project's resolvent hypothesis yields a sharp-cutoff von Mangoldt estimate with constants depending on that character. To obtain $A_\chi$ from its inducing character $\chi^\ast$ of conductor $f\mid N$, take the cutoff $N-1$, subtract proper prime powers, and subtract the prime terms for $p\mid N$ with $p\nmid f$. The last subtraction costs at most $\log N$ in absolute value. The finite ROOT uses all characters even though the arithmetic input begins with primitive ones. [Definition](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeBoundary.lean#L19-L21) · [Theorem and its hypothesis](https://github.com/randogelist/AHVRPNT/blob/03d04eadf1a3f54943ee2020a54492f552deaab7/project/src/AHVRPrimeTruncatedImport.lean#L67-L83)

## A related cyclotomic identity

Put $K=\mathbb Q(\zeta_N)$ and $K^+=\mathbb Q(\zeta_N+\zeta_N^{-1})$. Write $\chi^\ast$ for the primitive character inducing $\chi$ modulo $N$. Cyclotomic factorization gives $\zeta_K$ as the product of all $L(s,\chi^\ast)$. Complex conjugation corresponds to $-1$ in the Galois group, so the even characters give the product for $\zeta_{K^+}$. Dividing the even product by the odd product and taking the logarithmic derivative gives, for $\Re s>1$,

$$
\boxed{\displaystyle
\sum_{\chi\bmod N}\chi(-1)\left(-\frac{L'}{L}(s,\chi^\ast)\right)
=-\frac{d}{ds}\log\!\left(\frac{\zeta_{K^+}(s)^2}{\zeta_K(s)}\right).}
$$

This is a signed first moment. The Goldbach identity above uses a signed second moment. Both share the parity factor $\chi(-1)$ and both hold unconditionally on their stated domains. Dedekind RH provides context for estimates involving the zeros. [Cyclotomic factorization, MIT 18.785, Theorem 19.15](https://ocw.mit.edu/courses/18-785-number-theory-i-fall-2021/mit18_785f21_full_lec.pdf)
