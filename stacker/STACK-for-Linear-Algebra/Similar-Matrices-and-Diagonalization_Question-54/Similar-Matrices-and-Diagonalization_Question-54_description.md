GOAL: The student diagonalizes a 2x2 matrix with two distinct integer eigenvalues, checks that C^(-1)AC equals the diagonal matrix, and answers concept questions on diagonalizability.
DESCRIPTION: The student is given a 2x2 integer matrix A and asked to:
1a) type the characteristic equation in lambda;
1b) give the eigenvalues λ1 < λ2 and an eigenvector (column) for each;
1c) pick the conclusion "diagonalizable" from five options;
2) enter a diagonal matrix D similar to A;
3) enter the diagonalizing matrix C and the product C^(-1)AC, then pick whether C^(-1)AC and D are "the same".
A comprehension section then asks true/false on a stated definition (shown as D = C^(-1)AC or, wrongly, as D = CAC), and two dropdowns: an n×n diagonalizable matrix has n linearly independent eigenvectors, and having n independent eigenvectors makes it diagonalizable.
STRUCTURE: Thirteen boxes shown together, each with its own tree. The matrix C is marked against the student's own D (`prt7`), and C^(-1)AC against the student's own C (`prt8`), so these follow through. The rest are independent.
RANDOMIZATION: `lambda_1` is -3 to 1 and `lambda_2` is `lambda_1` plus 6 to 10. `C` has a first row with entries from -3 to -1 and -2 to 0 and a second row from 1 to 3, redrawn while singular. A = C·D·C^(-1). `question10` (0 to 5) decides whether the definition is shown correctly (odd) or altered (even). All dropdown options are shuffled.
ANSWER TESTS:
- `ans1s` is algebraically equivalent to the equation det(A - λI) = 0.
- `ans1` and `ans3` must equal the two eigenvalues.
- `prt6` accepts any diagonal matrix whose diagonal entries are the two eigenvalues, in either order.
- `prt7` needs C invertible with C^(-1)AC equal to the student's D.
- `prt8` needs the student's product to equal C^(-1)AC for the student's C.
- The true/false box must match the parity case. The dropdowns must be " diagonalizable", " the same", "n linearly independent" and "diagonalizable".
FEEDBACK:
- Swapping the eigenvalues in `ans1` or `ans3` scores 0, with a warning not to interchange them.
- `prt6` says the diagonal entries are wrong, or that the off-diagonal entries are not zero.
- `prt7` says the matrix is not invertible, or that the transformation is not correct.
- `prt8` recognises CAC^(-1) computed in place of C^(-1)AC (0 marks).
The eigenvector trees `prt2` and `prt4` were meant to catch a swapped eigenvector. The worked solution finds the eigenvalues, the null spaces through RREF, builds C and shows C^(-1)AC = D, and answers the comprehension items.
KEYWORDS: characteristic equation, eigenvalues, eigenvectors, similar matrices, diagonalization, matrix inverse, diagonalization, similar matrices, eigenvalue, eigenvector, diagonal matrix, C^-1AC, characteristic equation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
