GOAL: The student writes the characteristic equation of a fixed 2×2 matrix and gives each eigenvalue with an eigenvector.
DESCRIPTION: A 2×2 matrix A is shown. (i) The student types the characteristic equation in an algebraic box. (ii) The student types λ_1, an eigenvector v_1, λ_2 and an eigenvector v_2, each in its own algebraic box. The text does not say which variable to use in the equation or how to type a vector.
STRUCTURE: Five inputs, each with its own one-node tree (`prt1` to `prt5`), shown together. Each box is marked on its own; an eigenvector is not checked against the eigenvalue the student gave.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: (i) charpoly(A, lambda) = 0, by algebraic equivalence, so the variable must be lambda. (ii) The eigenvalues in the order Maxima's eivects lists them, and the eigenvectors exactly as eivects gives them, as column matrices, by algebraic equivalence.
FEEDBACK: No feedback messages and no worked solution. Penalty 0.1.
KEYWORDS: characteristic polynomial; eigenvalues; eigenvectors; 2x2 matrices, eigenvalues, eigenvectors, characteristic equation, 2x2 matrix, lambda

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
