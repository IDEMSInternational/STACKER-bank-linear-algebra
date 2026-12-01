GOAL: The student finds the characteristic polynomial of a diagonalisable 3x3 matrix with a repeated eigenvalue, then its minimal polynomial, which has degree two.
DESCRIPTION: The student is given a 3x3 matrix A (entries may be fractions). Part 1: its characteristic polynomial in t (algebraic box). Part 2: its minimal polynomial in t (algebraic box).
STRUCTURE: Two parts, two trees, marked independently.
RANDOMIZATION: A = C D C^-1 with D = diag(t_1, t_2, t_2), t_1 in 4..9 and t_2 in 1..3, and C an invertible 3x3 matrix with small entries.
ANSWER TESTS: Part 1: det(A - tI) in factored form, -(t - t_1)(t - t_2)^2, algebraic equivalence. Part 2: (t - t_1)(t - t_2), algebraic equivalence.
FEEDBACK: Part 1: score 0 with a message for det(A + tI). Part 2, all score 0: a message for the factors with + signs; for a polynomial of degree 4; and, for a polynomial that annihilates A but is not the minimal one, a message saying whether it fails being monic, being of least degree, or both. Otherwise a message that it does not annihilate A. The worked solution computes the determinant, lists the candidate minimal polynomials and checks that the degree-two one annihilates A.
KEYWORDS: characteristic polynomial; minimal polynomial; Cayley-Hamilton theorem; diagonalisable matrices; repeated eigenvalues, minimal polynomial, characteristic polynomial, annihilating polynomial, monic, repeated eigenvalue, 3x3 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
