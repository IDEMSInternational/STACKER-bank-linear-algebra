GOAL: The student shows, by filling in a proof, that a 2x2 matrix whose only eigenvalue has a one-dimensional eigenspace is not diagonalizable.
DESCRIPTION: The student is shown a 2x2 integer matrix A and A - λI. They type det(A - λI) as a polynomial in lambda, give the single repeated eigenvalue, and enter the matrix A - λI with that eigenvalue substituted (matrix box). Then they choose from dropdowns the dimension of the eigenspace (one-, two- or three-dimensional) and the missing word "linearly independent" or "linearly dependent" in "A does not have two ___ eigenvectors".
STRUCTURE: Five boxes shown together, each with its own tree (`prt1` to `prt5`), all marked independently.
RANDOMIZATION: `beta` is 1 to 6 and `M` is a 2x2 matrix with entries -2 to 2 and determinant ±1. A = M·J·M^(-1), with J the Jordan block of `beta`. The dropdown options are shuffled.
ANSWER TESTS: `ans1` is algebraically equivalent to (a11-λ)(a22-λ) - a21·a12. `ans2` equals `beta`. `ans3` equals A - beta·I in any equivalent form. `ans4` must be "one-dimensional" and `ans5` "linearly independent".
FEEDBACK: Right or wrong only, no recognised mistakes. The worked solution computes the determinant, factors it as (λ - beta)^2, writes the eigenvector equations and the eigenvector (first column of `M`), and concludes that A is not diagonalizable.
KEYWORDS: characteristic polynomial, repeated eigenvalues, eigenspaces, linear independence, diagonalizability, not diagonalizable, repeated eigenvalue, eigenspace dimension, eigenvectors, characteristic equation, 2x2 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
