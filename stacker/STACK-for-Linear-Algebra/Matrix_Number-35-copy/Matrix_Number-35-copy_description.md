GOAL: The student computes a minor, the adjugate and the determinant of a 3x3 matrix, then its inverse.
DESCRIPTION: A 3x3 matrix A with entries 0..2 is given. The student finds (a) the submatrix A(1|1) (2x2 matrix box), (b) adj(A) (3x3), (c) det(A) (algebraic) and then the inverse of A (3x3, fractions).
STRUCTURE: Four parts shown together, each with its own tree. They are not linked: each is compared with the true value.
RANDOMIZATION: Each entry of A is drawn from 0..2, redrawn until A is invertible.
ANSWER TESTS: Each answer must equal the exact value by algebraic equivalence.
FEEDBACK: Two mistakes are caught but give no message: the cofactor matrix (forgetting to transpose) in (b), and the transpose of A in place of the inverse. Both score 0. The worked solution deletes row and column 1, computes two cofactors, shows the cofactor matrix and its transpose, expands the determinant along the first row, and divides adj(A) by det(A). Penalty 0.1.
KEYWORDS: minors and cofactors; adjugate matrix; determinant by cofactor expansion; inverse through the adjugate, adjugate, adjoint, cofactor matrix, minor, determinant, matrix inverse, 3x3 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
