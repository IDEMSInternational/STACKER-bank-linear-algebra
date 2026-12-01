GOAL: The student exhibits a vector in R^4 that a given non-surjective linear map from R^3 never reaches.
DESCRIPTION: A linear map T: R^3 → R^4 is given by T(x_1, x_2, x_3) = M·(x_1, x_2, x_3), whose fourth component is 0, and the text says T is not surjective. The student types a vector w in a 4×1 matrix box that has no pre-image.
STRUCTURE: One part, one input, one tree (`prt1`).
RANDOMIZATION: The first three rows of the 4×3 matrix M have entries drawn from −4 to 4; the fourth row is zero.
ANSWER TESTS: Any w for which T(x) = w has no solution, checked with linsolve; the teacher's answer is (0,0,0,2).
FEEDBACK: When w has a pre-image, the feedback shows the x that T maps to it; the score is 0. Penalty 0.1. A worked solution explains that any vector with a nonzero last entry, such as (0,0,0,2), cannot be reached.
KEYWORDS: linear maps; image (range); surjectivity; solving linear systems, non-surjective, pre-image, image, range, linear transformation, R3 to R4, not onto

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
