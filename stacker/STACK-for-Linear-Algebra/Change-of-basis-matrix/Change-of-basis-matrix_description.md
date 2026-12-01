GOAL: Find the change-of-basis matrix from one basis of R^2 to another.
DESCRIPTION: Two bases B = {b1, b2} and C = {c1, c2} of R^2 are given as column vectors with small integer entries. The student enters the change-of-basis matrix from B to C (the matrix whose columns are the C-coordinates of b1 and b2) in a 2x2 grid. The entries are usually fractions. One box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: B has first row (-1, 2) and second row two integers from 1 to 5; C has columns (k, -1) and (`i`, `i`) with k and `i` integers from 1 to 5. Both are always invertible.
ANSWER TESTS: C^(-1) B, by algebraic equivalence.
FEEDBACK: Recognises the matrix in the opposite direction, from C to B (the inverse of the answer): 0.5 marks with a message. The worked solution writes each vector of B as a combination of the vectors of C, gives the coefficients and assembles them as columns.
KEYWORDS: basis of R^2; coordinates relative to a basis; change of basis matrix; matrix inverse, change of basis, transition matrix, coordinates, basis, R^2, inverse matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
