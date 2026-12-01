GOAL: The student computes a power of a diagonalizable 3x3 matrix, meant to be done as C D^n C^-1.
DESCRIPTION: A 3x3 matrix A (often with fractions) is given, and the student enters A^n, for n from 2 to 6, in one 3x3 matrix box.
STRUCTURE: One part.
RANDOMIZATION: The eigenvalues are lambda_1 in -2..0, lambda_2 = lambda_1+3..5 and lambda_3 = lambda_1+5..10. The eigenvector matrix C is a random integer matrix, redrawn until invertible. n is in 2..6.
ANSWER TESTS: The matrix must equal C D^n C^-1 exactly. Any method that gets the right matrix earns full marks.
FEEDBACK: The entry-by-entry power `A^power` scores 0, with a long message praising "your direct approach of multiplying matrices". The worked solution finds the characteristic equation, the eigenvalues, eigenvectors via rref, D, D^n and C D^n C^-1.
KEYWORDS: eigenvalues and eigenvectors; diagonalization; powers of a diagonal matrix; matrix multiplication; matrix inverse, matrix power, diagonalization, eigenvalues, eigenvectors, similar matrices, 3x3 matrix, PDP^-1

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
