GOAL: The student solves a 2x2 linear system by writing its augmented matrix, reducing it to reduced row echelon form, and reading off x and y.
DESCRIPTION: The student is given (1/2)x + 2y = p and x + 6y = q and asked to: 1) write the 2x3 augmented matrix (matrix box); 2) write its RREF (matrix box); 3) give x and y (two algebraic boxes).
STRUCTURE: Three trees. `prt1` marks the augmented matrix and `prt2` the RREF. `prt3` covers both x and y but gives its mark only for x.
RANDOMIZATION: The solution x and y are each -5 to 4. The system is built from the RREF [1 0 x; 0 1 y] by fixed row operations, so the coefficients (1/2, 2, 1, 6) are always the same and only the right-hand sides change.
ANSWER TESTS: The augmented matrix must equal the built matrix row for row, so a scaled or reordered row is wrong. The RREF must equal [1 0 x; 0 1 y]. x and y are compared by algebraic equivalence.
FEEDBACK: `prt2` was meant to give half a mark, with a message, for a row echelon form that is not reduced. The worked solution lists four row operations with the intermediate matrices, then gives x and y.
KEYWORDS: augmented matrix, row operations, Gaussian elimination, reduced row echelon form, Gaussian elimination, augmented matrix, RREF, row reduction, linear system, 2x2

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
