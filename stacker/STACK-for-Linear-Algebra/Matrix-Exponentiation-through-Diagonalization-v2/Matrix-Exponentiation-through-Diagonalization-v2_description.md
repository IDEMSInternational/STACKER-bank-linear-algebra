GOAL: The student computes a power of a diagonalizable 2x2 matrix, meant to be done as C D^n C^-1.
DESCRIPTION: A 2x2 matrix A (possibly with fractions) is given, and the student enters A^n, for n from 2 to 6, in one 2x2 matrix box.
STRUCTURE: One part.
RANDOMIZATION: lambda_1 is in -3..1 and lambda_2 = lambda_1+6..10. C is a random integer 2x2 matrix, redrawn until invertible. n is in 2..6.
ANSWER TESTS: The matrix must equal C D^n C^-1 exactly. Any method that gets it right earns full marks.
FEEDBACK: The entry-by-entry power `A^power` scores 0 with a long message about the "direct approach of multiplying matrices". The worked solution finds the characteristic equation, the eigenvalues, eigenvectors via rref, D, D^n and C D^n C^-1.
KEYWORDS: eigenvalues and eigenvectors; diagonalization; powers of a diagonal matrix; matrix multiplication; matrix inverse, matrix power, diagonalization, eigenvalues, eigenvectors, similar matrices, 2x2 matrix, PDP^-1

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
