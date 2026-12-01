GOAL: The student orthogonally diagonalizes a symmetric 2x2 matrix by giving the diagonal form and an orthogonal matrix that produces it.
DESCRIPTION: A symmetric 2x2 matrix A is shown. (a) The student gives a diagonal matrix D similar to A (`ans1`). (b) They give an orthogonal matrix C with D = C^T A C (`ans2`). Both are matrix boxes.
STRUCTURE: Two parts on one page, marked independently by `prt1` and `prt2`. The C given is not checked against the D given.
RANDOMIZATION: `lambda_1` is 1 to 4 and `lambda_2` is `lambda_1` plus 3 to 7. `C` is a random invertible 2x2 matrix: first row from -3..-1 and -2..0, second row from 1..3. It is orthonormalised by Gram-Schmidt, and A = `C_normalized` D `C_normalized`^T.
ANSWER TESTS: (a) Full marks for any matrix whose diagonal holds the two eigenvalues in either order and whose off-diagonal entries are 0. (b) Full marks for any matrix whose two columns have dot product 0.
FEEDBACK: (a) If the off-diagonal entries are not zero, the student is told so. (b) If the columns are not orthogonal, the student is told "not orthogonal". The worked solution lists the eigenvalues and eigenspaces, D, and the orthonormal C. Penalty 0.1.
KEYWORDS: eigenvalues and eigenvectors; symmetric matrices; orthogonal matrices; normalization; orthogonal diagonalization, orthogonal diagonalization, symmetric matrix, orthogonal matrix, eigenvalues, unit eigenvectors, 2x2 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
