GOAL: The student uses det(MN) = det(M)·det(N) and det(M^T) = det(M) to find det(A A^T) from a given det(A).
DESCRIPTION: The student is told |A| = aa for a square matrix A and types |A A^T| as a number in an algebraic box.
STRUCTURE: One part, one input, one tree (`prt1`).
RANDOMIZATION: `aa` is drawn from −20 to 20, excluding 0, 1 and −1.
ANSWER TESTS: aa^2, by algebraic equivalence.
FEEDBACK: No feedback: the tree gives 1 or 0. Penalty 0.1. A worked solution applies the product rule and the transpose rule, then squares aa (with brackets when aa is negative).
KEYWORDS: determinant of a product; determinant of a transpose, determinant, transpose, product rule, det(AB), square matrix, properties of determinants

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
