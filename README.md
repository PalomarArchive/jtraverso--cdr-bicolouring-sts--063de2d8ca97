# Bicolouring Steiner triple systems in Lean 4

Author and maintainer: **Juan Pablo Traverso Gianini**. Licence: Apache-2.0 (see `LICENSE`).

A Lean 4 / Mathlib formalization of the product theorem of C. J. Colbourn, J. H. Dinitz and
A. Rosa, *Bicoloring Steiner triple systems*, Electron. J. Combin. 6 (1999) #R25
([doi:10.37236/1457](https://doi.org/10.37236/1457)), and of the necessary conditions of
J. H. Dinitz and D. R. Stinson, *A singular direct product for bicolorable Steiner triple systems*
(Proposition 1.2).

| Lean | Statement |
|---|---|
| `CDR.bicolourable3_mul` | **CDR, Theorem 2.4.** An `(a, b, c)`-bicolourable STS(`u`) with `c = max(a, b, c) ≤ a + b` and an `(x, y, z)`-bicolourable STS(`v`) give an `(ax + by + cz, ay + bz + cx, az + bx + cy)`-bicolourable STS(`uv`). |
| `CDR.IsSTS.three_mul_sum` | **Dinitz–Stinson, Prop. 1.2 (1).** `3 Σ_k c_k (c_k − 1) = v (v − 1)`. |
| `CDR.not_two_classes_of_size_two` | **Dinitz–Stinson, Prop. 1.2 (2).** No two distinct colour classes of size `2`. |
| `CDR.Bicolourable3.not_two_odd` | **Dinitz–Stinson, Prop. 1.2 (3).** With three colour classes, at most one class size is odd. |

A bicolouring of an STS colours the points so that every block receives exactly two colours.

## The proof

- [`Basic`](CDR/Basic.lean), [`Necessary`](CDR/Necessary.lean): STS, bicolourings, the counting
  identities and Proposition 1.2.
- [`Konig`](Konig/Basic.lean), [`Matching`](CDR/Matching.lean), [`Ryser`](CDR/Ryser.lean): Kőnig's
  edge-colouring theorem, matchings covering the vertices of maximum degree, Ryser's completion
  of latin arrays (1951).
- [`DeWerra`](CDR/DeWerra.lean): equalized edge colourings of bipartite graphs.
- [`Forbidden*`](CDR/Forbidden.lean), [`Cells`](CDR/Cells.lean): CDR Lemma 2.3 (forbidden latin
  squares, in the direction used by Theorem 2.4).
- [`Product*`](CDR/ProductMain.lean): the product construction and Theorem 2.4.

## Checks

Lean `v4.35.0-rc3`, Mathlib `c55e6e786f49471c72fbddbec5415808896aec1e`, and the registered entry
PALOMAR-2026-10-15-000004 ([jtraverso/vizing](https://github.com/jtraverso/vizing) @ `33b2de8`)
as a pinned dependency:

```
lake exe cache get
lake build
```

No `sorry`; the theorems depend only on `propext`, `Classical.choice` and `Quot.sound`; the
elaborated statements and definitions of `CDRChallenge` and `CDRSolution` are identical.

The Lean development was written by Claude Opus 5.5 (Anthropic) under the author's direction (see
`formalization.yaml`). No independent human review of the formalization is claimed.
