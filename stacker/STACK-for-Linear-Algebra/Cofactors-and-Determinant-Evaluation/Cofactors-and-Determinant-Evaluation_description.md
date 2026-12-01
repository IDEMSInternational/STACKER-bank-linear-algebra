GOAL: For a 4x4 matrix, write a submatrix with a row and column deleted, compute three cofactors and find the determinant.
DESCRIPTION: Given a random 4x4 matrix A with entries from 1 to 7, the student enters (a) A(2|3), the 3x3 matrix left after deleting row 2 and column 3 (3x3 grid); (b) the cofactors A_23, A_12 and A_34 (three algebraic boxes); (c) det A (algebraic box). Five boxes.
STRUCTURE: Shown together, each box with its own tree; none is marked from another.
RANDOMIZATION: All sixteen entries are integers from 1 to 7, redrawn while det A = 0.
ANSWER TESTS: (a) the submatrix, algebraic equivalence. (b) each cofactor -det of the matching 3x3 submatrix (all three asked have i + j odd, so the minus sign is right), algebraic equivalence. (c) det A, algebraic equivalence.
FEEDBACK: The cofactor trees recognise the cofactor with swapped indices (A_32, A_21, A_43), 0 marks with a message. The submatrix tree is meant to recognise A(3|2) but compares with A(2|3) itself, so it can never fire. The worked solution deletes the row and column for (a), expands A_23 in full and gives A_12 and A_34, and writes the first-row expansion of det A with the final value.
KEYWORDS: submatrices and minors; cofactors and their signs; cofactor expansion; 4x4 determinant, cofactor, minor, submatrix, determinant, Laplace expansion, 4x4 matrix, sign pattern

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
