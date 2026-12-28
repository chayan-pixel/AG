# AG

## Algebraic geometry for abelian varieties

Notes that build the algebraic geometry used in the theory of abelian varieties, as a companion to Mumford and to Edixhoven, van der Geer and Moonen. Terms are defined before they are used, and longer proofs start with a plan. The few theorems that are quoted without proof are listed at the beginning, each with a reference for its proof.

- [Read the PDF](ag-for-abelian-varieties/ag-for-abelian-varieties.pdf)
- [LaTeX sources](ag-for-abelian-varieties/), one file per chapter in `chapters/`

| Chapter | Topic |
| --- | --- |
| 1 | Definitions and background, with exact references for the algebra that is assumed |
| 2 | Points, products and group schemes |
| 3 | Types of morphisms |
| 4 | Proper morphisms and rigidity |
| 5 | Line bundles, divisors and maps to projective space |
| 6 | Cohomology of coherent sheaves |
| 7 | Flatness, fibre dimension and isogenies |
| 8 | Tangent spaces, differentials and smoothness |
| 9 | Cohomology and base change |
| 10 | Seesaw, cube, square and projectivity |
| 11 | Descent and quotients by finite groups |
| 12 | The Picard functor and the dual abelian variety, with Riemann–Roch |
| 13 | Grothendieck topologies, Galois cohomology and Kummer theory, with an exam summary |
| A | Solutions to all exercises |
| | Index of definitions |

To build the PDF, run this in `ag-for-abelian-varieties/`:

```
latexmk -pdf -jobname=ag-for-abelian-varieties main.tex
```
