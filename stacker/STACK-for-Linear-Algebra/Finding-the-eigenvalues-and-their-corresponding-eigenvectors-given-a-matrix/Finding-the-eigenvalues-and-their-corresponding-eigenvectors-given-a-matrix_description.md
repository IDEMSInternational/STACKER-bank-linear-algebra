GOAL: The student finds the two eigenvalues of a 2x2 symmetric matrix, in either order, and an eigenvector for each.
DESCRIPTION: The student is given a 2x2 matrix A (entries may be fractions). (a) They enter eigenvalue 1 and eigenvalue 2 in two algebraic boxes. (b) They enter an eigenvector for each eigenvalue, in that order, as columns in two matrix boxes.
STRUCTURE: Three trees: one per eigenvalue (either order accepted), and one for both eigenvectors, each checked against the eigenvalue the student typed in the matching box.
RANDOMIZATION: Eigenvalues λ1 in 1..6 and λ2 in -5..5 (not 0, not λ1). A random invertible 2x2 matrix with entries 0..2 whose columns are made orthogonal; A = P D P^-1.
ANSWER TESTS: Eigenvalue 1: equal to either eigenvalue. Eigenvalue 2: equal to λ2, or to λ1 when the first box holds λ2. Eigenvectors: a nonzero vector v with (A - λI)v = 0 for the student's own eigenvalue, so any nonzero multiple works.
FEEDBACK: "Your given value is not an eigenvalue" for a wrong eigenvalue. For each eigenvector that fails, a message restating the property (A - λI)V = 0. The worked solution forms A - λI, states a determinant, and gives the eigenvalues and the model eigenvectors.
KEYWORDS: eigenvalues; eigenvectors; characteristic polynomial; 2x2 matrices, eigenvalues, eigenvectors, 2x2 matrix, characteristic polynomial, diagonalization

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
