GOAL: The student inverts a 2x2 matrix P, computes P^-1 A P, and recognises that the result is diagonal.
DESCRIPTION: The student is given 2x2 integer matrices A and P. (a) Enter P^-1 (2x2 matrix box). (b) Enter P^-1 A P (2x2 matrix box). (c) Choose from a dropdown what can be concluded about that matrix: diagonal, not diagonal, or nothing can be said.
STRUCTURE: Three parts shown together, each with its own tree (`prt1`, `prt2`, `prt3`). Each part is marked against fixed values, independently of the others.
RANDOMIZATION: The diagonal entries `a1` and `d1` of D are integers from 1 to 5. P has entries from small ranges (top row 0..2 and 1..2, bottom row 0..2 and 0..3); if it is singular, 1 is added to its bottom-left entry, which always makes it invertible. A = P D P^-1. The dropdown options are shuffled.
ANSWER TESTS: (a) the inverse of P, any equivalent form (fractions allowed). (b) D, any equivalent form. (c) "It is a diagonal matrix". Penalty 0.1 a try.
FEEDBACK: (a) P transposed is recognised (0, with an explanation of what the inverse is). (b) P^-1 A without the final P is recognised (0, "you should also post-multiply by P"). A worked solution shows the 2x2 inverse formula, the product, and why the result is diagonal.
KEYWORDS: inverse of a 2x2 matrix; matrix multiplication; similar matrices; diagonal matrices, inverse matrix, similarity transformation, diagonalization, P^-1 A P, diagonal matrix, 2x2 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
