GOAL: The student removes the cross terms of a quadratic form in three variables with an orthogonal change of variable x = Py, then rewrites the form in y.
DESCRIPTION: The student is given a quadratic form Q in x_1, x_2, x_3 with cross terms. Part 1: enter x = Py as a column vector in y_1, y_2, y_3, where P has unit eigenvectors as columns (matrix box; entries involve square roots). Part 2: enter Q in the new variables, a sum of squares with eigenvalue coefficients (algebraic box).
STRUCTURE: Two parts, two trees, marked independently.
RANDOMIZATION: Three distinct eigenvalues (the first in 1..4, the others in 1..7) and an invertible 3x3 matrix with small entries, whose columns are made orthonormal by Gram-Schmidt to give P. Then A = P D P^T.
ANSWER TESTS: Part 1: the exact column P y for this particular P, algebraic equivalence. Part 2: λ1 y_1^2 + λ2 y_2^2 + λ3 y_3^2 in the same eigenvalue order, algebraic equivalence. Decimals forbidden.
FEEDBACK: Part 1 checks whether the answer is a multiple of the expected one and says "Check the worked solution" if not; every path scores 0. Part 2: score 0 with a message for stopping at y^T D, or at D y. The worked solution writes Q = x^T A x, the characteristic equation, the eigenvalues, the normalised eigenvectors, P, the substitution, and Q = y^T D y.
KEYWORDS: quadratic forms; symmetric matrices; eigenvalues and eigenvectors; Gram-Schmidt; orthogonal diagonalisation, quadratic form, change of variable, cross terms, orthogonal diagonalization, eigenvectors, principal axes

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
