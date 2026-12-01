GOAL: Use the rules for determinants of scalar multiples, products, transposes and inverses to evaluate |k A B^T A^(-1)| from |A| and |B|.
DESCRIPTION: A and B are n x n matrices (n is 2 or 3) with given determinants |A| and |B|; the student finds |k A B^T A^(-1)| for a given integer k and enters a number. One algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: k is an integer from 2 to 4, n is 2 or 3, and |A| and |B| are integers from -10 to 10 other than 0, 1 and -1.
ANSWER TESTS: k^n |B|, by algebraic equivalence.
FEEDBACK: Recognises k |B| (the scalar not raised to the power n): 0 marks with a message. The worked solution applies |kM| = k^n |M|, the product rule, |M^T| = |M| and |M^(-1)| = 1/|M| in turn, putting a negative |B| in brackets.
KEYWORDS: determinant of a product; determinant of a scalar multiple; determinant of transpose and inverse, determinant rules, scalar multiple, product of matrices, transpose, inverse, multiplicativity, det(kA)

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
