GOAL: The student finds the characteristic polynomial of a 2x2 matrix, substitutes the matrix into it, and says whether the Cayley-Hamilton theorem holds.
DESCRIPTION: The student is given a 2x2 matrix A of positive integers. Part a: p(λ) (algebraic box). Part b: p(A) (2x2 matrix box), then a Yes/No drop-down: is the Cayley-Hamilton theorem satisfied?
STRUCTURE: Three boxes, three trees. `prt2` checks whether p(A) is what the student's own polynomial from part a would give (feedback only). `prt3` recognises a "No" that follows from a wrong p(A).
RANDOMIZATION: The entries of A: 1..7, 1..4, 1..6, 1..3. The order of the two drop-down options.
ANSWER TESTS: p(λ) = det(A - λI) expanded, algebraic equivalence. p(A) = the zero matrix. Drop-down: Yes.
FEEDBACK: In `prt2`, all score 0: a message when p(A) matches the student's own wrong polynomial; for squaring A entry by entry; for adding the constant to every entry instead of the diagonal; and a general reminder that p(A) should be the zero matrix. In `prt3`, a "No" with a nonzero p(A) gets a message that the error was in part b (score 0). The worked solution expands the determinant, computes A^2 and shows p(A) = 0.
KEYWORDS: characteristic polynomial; matrix multiplication; polynomial of a matrix; Cayley-Hamilton theorem, Cayley-Hamilton, characteristic polynomial, zero matrix, matrix polynomial, 2x2 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
