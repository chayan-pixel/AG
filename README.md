# AG

## Algebraic geometry for abelian varieties

Notes that build the algebraic geometry used in the theory of abelian varieties, as a companion to Mumford and to Edixhoven, van der Geer and Moonen.

- [Read the PDF](ag-for-abelian-varieties/ag-for-abelian-varieties.pdf)
- [LaTeX sources](ag-for-abelian-varieties/), one file per chapter in `chapters/`

| Chapter | Topic |
| --- | --- |
| 1 | Points, products and group schemes |
| 2 | Types of morphisms |
| 3 | Proper morphisms and rigidity |
| 4 | Line bundles, divisors and maps to projective space |
| 5 | Flatness, fibre dimension and isogenies |
| 6 | Tangent spaces, differentials and smoothness |
| 7 | Cohomology of coherent sheaves |
| 8 | Cohomology and base change |
| 9 | Seesaw, cube, square and projectivity |
| 10 | Descent and quotients by finite groups |
| 11 | The Picard functor and the dual abelian variety |
| 12 | Grothendieck topologies, Galois cohomology and Kummer theory, with an exam summary |
| A | Solutions to all exercises |

To build the PDF, run this in `ag-for-abelian-varieties/`:

```
latexmk -pdf -jobname=ag-for-abelian-varieties main.tex
```
