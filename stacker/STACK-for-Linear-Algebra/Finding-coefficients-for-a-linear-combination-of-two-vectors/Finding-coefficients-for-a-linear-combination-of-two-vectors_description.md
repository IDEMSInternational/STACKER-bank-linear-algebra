GOAL: The student decides whether a vector in R^3 is a linear combination of two given vectors and gives the coefficients, or zeros when none exist.
DESCRIPTION: Three column vectors v_1, v_2, v_3 in R^3 are shown. The student finds λ_1 and λ_2 with v_3 = λ_1 v_1 + λ_2 v_2, typing each in its own algebraic box, and is told to enter zero for both if no such values exist. The word determinant is forbidden in the boxes.
STRUCTURE: Two boxes marked together by one tree, `Result`, half a mark each.
RANDOMIZATION: v_1 and v_2 are two columns of a product of random triangular matrices (diagonal ±1, other entries from 1 to 4), each with one entry set to 0. v_3 = n_1 v_1 + n_2 v_2 with n_1 and n_2 from 1 to 9, plus 1 in its second entry. This construction puts v_3 outside the span of v_1 and v_2 in every variant.
ANSWER TESTS: λ_1 = 0 and λ_2 = 0 (the "no solution" convention), each by algebraic equivalence, 0.5 each.
FEEDBACK: No feedback messages; each correct box adds 0.5. Penalty 0. A worked solution argues that a solution needs v_1, v_2, v_3 dependent, computes the determinant of the 3×3 matrix of the vectors, finds it nonzero, and concludes there is no solution.
KEYWORDS: linear combinations; linear dependence; 3x3 determinant; overdetermined linear systems, linear combination, coefficients, linear dependence, span, vectors in R3, determinant, no solution

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
