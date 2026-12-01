GOAL: The student finds the value of k for which a 3x3 linear system with k among its coefficients has no solution.
DESCRIPTION: The student is given three linear equations in x, y and z, one coefficient being k, and enters a single number k.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: The coefficient matrix is [[a,1,k],[1,0,c],[0,1,1]] with a from 2 to 4 and c 1 or 2. The right-hand sides are p (1..3), q (1..5) and s (-2..-4). The answer is the root of det = 0, k = a*c + 1.
ANSWER TESTS: k = a c + 1, any equivalent number. Penalty 0.1 a try.
FEEDBACK: Right or wrong only. A worked solution forms the augmented matrix, combines rows to get two equations with the same left side, and concludes the system is inconsistent.
KEYWORDS: matrix form of a linear system; augmented matrix; determinant of the coefficient matrix; row reduction; inconsistent systems, linear system, no solution, inconsistent, parameter k, determinant, augmented matrix, 3x3 system

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
