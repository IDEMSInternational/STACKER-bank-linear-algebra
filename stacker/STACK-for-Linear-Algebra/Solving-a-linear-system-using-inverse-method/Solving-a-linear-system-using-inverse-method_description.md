GOAL: The student solves a 2x2 linear system by writing it as Ax = B and multiplying by the inverse of A.
DESCRIPTION: The student is given two linear equations in x_1 and x_2 and asked to find x_1 and x_2 by the inverse method. They enter the solution as a 2x1 column in a matrix box, next to the label [x_1; x_2] =.
STRUCTURE: One matrix box, one tree.
RANDOMIZATION: `M` is a 2x2 matrix with entries 0 to 2 in the first column and 0 to 3 in the second, redrawn until its determinant is ±1. The coefficient matrix is the inverse of `M`, so it and its inverse are both integer matrices. The solution `tax1` and `tax2` are -5 to 5, and the right-hand sides are computed from them.
ANSWER TESTS: The column must be algebraically equivalent to A^(-1)B, the column (`tax1`, `tax2`).
FEEDBACK: Right or wrong only. The worked solution writes the system as Ax = B, gives A^(-1), and multiplies out x = A^(-1)B.
KEYWORDS: matrix form of a linear system, 2x2 matrix inverse, matrix-vector multiplication, inverse method, linear system, matrix inverse, 2x2, Ax=B, solution vector

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
