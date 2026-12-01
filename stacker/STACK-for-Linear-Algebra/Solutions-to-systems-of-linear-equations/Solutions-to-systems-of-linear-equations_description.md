GOAL: The student solves an upper-triangular 3x3 linear system for x_1 and x_2, nominally by the inverse-matrix method.
DESCRIPTION: The student is given three equations: a1·x_1 + b1·x_2 + c1·x_3 = d1, b2·x_2 + c2·x_3 = d2, and x_3 = (a given value). They are asked to find x_1 and x_2 "using Inverse method" and type each integer into an algebraic box.
STRUCTURE: Two boxes marked by one tree, `prt1`, which gives half a mark for each, independently.
RANDOMIZATION: The solution `tax1` and `tax2` (-5 to 5) and `tax3` (-5 to 5, not 0) are drawn first. `a1`, `c1` and `c2` are -5 to 5 and non-zero, `b1` is ±2 and `b2` is ±3. The right-hand sides are computed from the solution, so the answers are integers.
ANSWER TESTS: `ans1` = `tax1` and `ans2` = `tax2`, by algebraic equivalence. Each is worth 0.5.
FEEDBACK: No mistakes recognised and no messages. The worked solution writes the system in matrix form, gives the inverse of the triangular coefficient matrix in general and with numbers, multiplies it by the right-hand side, and reads off x_1 and x_2.
KEYWORDS: linear systems, coefficient matrix, inverse of a triangular matrix, matrix-vector product, linear system, inverse matrix, triangular matrix, solve, unknowns, back substitution

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
