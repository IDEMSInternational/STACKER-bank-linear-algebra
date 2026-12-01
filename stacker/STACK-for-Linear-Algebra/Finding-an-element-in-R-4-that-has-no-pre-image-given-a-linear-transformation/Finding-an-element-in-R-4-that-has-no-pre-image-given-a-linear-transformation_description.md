GOAL: The student gives a vector of R^4 outside the image of a linear map from R^3 whose last output component is always zero.
DESCRIPTION: A linear map T: R^3 → R^4 is given by the formula T(x_1, x_2, x_3) = M·(x_1, x_2, x_3), whose fourth component is 0, and the text says T is not surjective. The student types a vector w in a 4×1 matrix box that has no pre-image. Any vector with a nonzero last entry works, and others may work too.
STRUCTURE: One part, one input, one tree (`prt1`).
RANDOMIZATION: The first three rows of the 4×3 matrix M have entries drawn from −4 to 4; the fourth row is zero.
ANSWER TESTS: The tree solves T(x) = w with linsolve; the answer is right when the system has no solution, so every correct w counts, including ones with last entry 0 when the top 3×3 block of M is singular. The teacher's answer is (0,0,0,2).
FEEDBACK: When w has a pre-image, the feedback shows a solution x that T maps to w; the score is 0. Penalty 0.1. A worked solution notes that the last component of T(x) is always 0, so any w with a nonzero last entry, such as (0,0,0,2), has no pre-image.
KEYWORDS: linear maps; image (range); surjectivity; linear systems, surjective, not onto, pre-image, image, range, linear transformation, R3 to R4

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
