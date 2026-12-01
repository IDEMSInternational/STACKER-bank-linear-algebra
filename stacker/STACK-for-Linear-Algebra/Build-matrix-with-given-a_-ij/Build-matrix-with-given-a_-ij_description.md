GOAL: Build the 4x4 matrix whose entries a_ij are given by a formula in the row index i and the column index j.
DESCRIPTION: The student is told a_ij equals a formula in i and j, for example i/(i+j-1) or (i-1)^j, and enters the 4x4 matrix A = [a_ij] in a matrix grid. One box. Some formulas (i*sin((i+j-1)*pi/4), i*cos(...)) give exact surd entries such as multiples of sqrt(2)/2.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: The formula `p` is chosen from five: x/(x+y-1), x/y*(-1)^(x+y), x*sin((x+y-1)*%pi/4), x*cos((x+y-1)*%pi/4) and (x-1)^y, with x standing for i and y for j.
ANSWER TESTS: The 4x4 matrix of the formula's values for i, j = 1..4, by algebraic equivalence (any equivalent form of each entry).
FEEDBACK: Recognises the transposed matrix (rows and columns swapped): 0 marks with a reminder to get i and j the right way round. The worked solution shows the symbolic matrix of a_ij, each entry's substitution before and after simplifying, and the final matrix.
KEYWORDS: matrix entries; row and column indices, matrix entries, a_ij, index formula, 4x4 matrix, rows and columns, matrix notation

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
