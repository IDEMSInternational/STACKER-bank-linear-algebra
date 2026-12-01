GOAL: Find the change-of-basis matrix from one basis of P_3 (polynomials of degree at most 3) to another by writing one basis in terms of the other.
DESCRIPTION: Two bases U = {u1, ..., u4} and V = {v1, ..., v4} of P_3 are given as polynomials in x with small integer coefficients. The student enters the change-of-basis matrix from V to U (whose columns are the U-coordinates of v1, ..., v4) in a 4x4 grid. One box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: The coordinates of V in the standard basis 1, x, x^2, x^3 are L1 L1^T, with L1 lower unitriangular and its subdiagonal entries drawn from ±1 (±1, ±2 for the last); U is upper unitriangular with superdiagonal entries ±1. Both are therefore always bases, and the answer has integer entries.
ANSWER TESTS: U^(-1) V, where U and V are the coordinate matrices, by algebraic equivalence.
FEEDBACK: Recognises the matrix from U to V (the inverse), 0.5 marks, and the transpose of the answer (coordinates written in rows), 0.5 marks, each with a message. The worked solution writes 1, x, x^2, x^3 in terms of the u_i, then each v_i in terms of the u_i, and assembles the coordinate columns.
KEYWORDS: polynomial space P3; basis; coordinate vectors; change of basis matrix, change of basis, polynomials, P3, coordinates, basis, transition matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
