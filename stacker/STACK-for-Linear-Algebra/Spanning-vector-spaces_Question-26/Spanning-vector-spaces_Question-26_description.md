GOAL: The student decides whether four polynomials span P_3 by writing their coefficient matrix and testing its determinant.
DESCRIPTION: The student is given a set T of four polynomials of degree at most 3 and asked to:
a) write T in matrix form (4x4 matrix box);
b) give the determinant (algebraic box);
c) choose "linearly dependent", "linearly independent" or "both linearly independent and depended" from a dropdown;
d) answer true or false: does T span P_3.
STRUCTURE: Four boxes shown together, each with its own tree, marked independently. The answers to c) and d) follow from whether the determinant is zero.
RANDOMIZATION: The coefficients follow a fixed pattern of zeros, with each non-zero entry drawn from a small integer range. One of them, `k4`, is -2 to 1, so it is 0 about one time in four. Then the determinant -i1·j2·k4·l3 is 0, and the set is dependent and does not span. Otherwise it is independent and spans. The dropdown options are shuffled.
ANSWER TESTS: The matrix must equal `T` exactly as laid out: one polynomial per row, with x^3 coefficients first, in the order the variables define. The determinant must equal det(T). The dropdown and the true/false must match the zero/non-zero case.
FEEDBACK: The transpose of `T` gets 0.5 with a message that rows and columns are swapped. A wrong dropdown choice shows an explanation linking the determinant to dependence. The worked solution expands the determinant down the first column, then the next, and states the conclusions.
KEYWORDS: polynomial vector space P_3, coefficient matrix, 4x4 determinant, linear independence, spanning sets, dimension, span, polynomials, P3, linear independence, determinant, coefficient matrix, basis, dimension

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
