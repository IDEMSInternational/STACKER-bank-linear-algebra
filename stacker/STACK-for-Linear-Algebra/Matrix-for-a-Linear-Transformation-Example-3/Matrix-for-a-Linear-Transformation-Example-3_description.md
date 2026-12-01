GOAL: The student finds the matrix of a linear map T: R^2 -> R^3 relative to given non-standard bases of both spaces.
DESCRIPTION: T(x_1,x_2) is given by a 3x2 integer matrix with first column (0, negative, negative). The student is given u_1, u_2 in R^2 and v_1, v_2, v_3 in R^3. Step 1: T(u_1) and T(u_2) (3x1 matrices). Step 2: coordinates a, b, c of T(u_1) in the basis {v_i} (three algebraic boxes). Step 3: coordinates d, e, f of T(u_2). Step 4: the 3x2 matrix [a d; b e; c f].
STRUCTURE: The steps are shown together and each box has its own tree. There is no follow-through: every box is compared with the true value.
RANDOMIZATION: The entries of T are drawn in fixed ranges (between -9 and 20), as are those of u_1 and u_2. v_1, v_2, v_3 are the columns of a matrix with entries 1..4 and a 0 in position (3,1), redrawn until invertible.
ANSWER TESTS: Each box must equal its exact value by algebraic equivalence. The coordinates are usually fractions, and decimals are refused.
FEEDBACK: Right or wrong only. The worked solution eliminates step by step to get a, b, c and d, e, f, then assembles the matrix. Penalty 0.1.
KEYWORDS: linear transformations; coordinates relative to a basis; solving 3x3 linear systems; matrix of a linear map relative to two bases, linear transformation, matrix representation, coordinates, change of basis, basis B, basis B', R2 to R3

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
