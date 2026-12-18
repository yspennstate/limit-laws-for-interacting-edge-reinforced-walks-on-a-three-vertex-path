# Limit laws for interacting edge-reinforced walks on a three-vertex path

**Yitzchak Shmalo**

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [Notation](main.pdf#page=12)

Two walkers start in the middle of a path with three vertices. Whenever a walker crosses an edge, that edge gains one unit of weight. Each choice at the center uses the current relative weights. Does it matter which walker moves next?

With unit initial weights, independent fair choices of the next walker produce strictly more variance in the limiting edge proportion than alternating choices. The difference is at least **61/173880**. Both limiting laws have densities positive almost everywhere on the open unit interval. Neither law belongs to the Beta family.

## What determines the law?

Take any finite number of walkers starting at the center. Fix positive initial weights a and b and choose the schedule independently of the edge draws. If every walker returns before the next departure, the limit has law Beta(a/2, b/2). Even a single overlap with positive probability excludes every Beta law. The limit still has the same null sets as the usual urn limit.

Sections 2 and 3 prove the general result. Sections 4 and 5 separate the two variances. Section 6 distinguishes the time measured in individual moves from the time measured by joint returns to the center and gives a conditional normal approximation. These questions appear in [Gantert, Michel and de Paula Reis, §3](https://doi.org/10.30757/alea.v21-41) and [Michel, §5](https://arxiv.org/abs/2309.02475).

## Reading and building

Five further questions follow Section 6. In the final table, the section link opens the relevant part of the paper. The page link opens the passage introducing the notation.

Run pdfLaTeX on `main.tex` until all references and column widths stabilize. The attached PDF was typeset with Tectonic. It includes an explicit Unicode mapping for the embedded CMEX10 symbols to support copying mathematical expressions. The notation metadata describes that PDF. A local build can differ in pagination and bytes.
