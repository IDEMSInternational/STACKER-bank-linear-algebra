GOAL: The student finds the characteristic equation of a 3x3 matrix M, then uses the Cayley-Hamilton theorem to write M^-1 as a quadratic in M and compute it from M^2.
DESCRIPTION: The student is given a 3x3 integer matrix M. Part 1: the characteristic equation in lambda (algebraic box, an equation). Part 2a: M^-1 as an expression in M and I (algebraic box). Part 2b: M^2 (matrix box) and M^-1 as a matrix (matrix box).
STRUCTURE: Four boxes, four independent trees; no part is marked from an earlier answer.
RANDOMIZATION: M = [[1, p, q], [-r, 0, 2], [s, u, 0]] with p, q, r, s, u each in 1..2. A loop meant to reject singular matrices tests a different, undefined matrix `A`, so it never runs.
ANSWER TESTS: Part 1: the monic characteristic polynomial = 0, algebraic equivalence. Part 2a: -(M^2 - M + bI)/c, where b and c are the λ coefficient and the constant term, algebraic equivalence treating M and I as symbols. M^2 and M^-1: exact matrices, algebraic equivalence.
FEEDBACK: Score 0 with a message for: the polynomial without "= 0"; 2a written in lambda instead of M, or with the constant not multiplied by I; M given instead of M^2; M^2 - M + bI not divided by the constant. The last tree's false branch prints that undivided matrix. The worked solution expands the determinant, applies Cayley-Hamilton, computes M^2 and the inverse.
KEYWORDS: characteristic equation; Cayley-Hamilton theorem; matrix powers; inverse of a matrix, Cayley-Hamilton, characteristic equation, inverse matrix, matrix polynomial, M squared, 3x3 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
