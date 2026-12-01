GOAL: The student shows that a given linear map from R^4 to R^3 is not injective by giving two different inputs with the same image.
DESCRIPTION: A linear map T: R^4 → R^3 is given by T(x_1, ..., x_4) = M·(x_1, ..., x_4), and the text says T is not injective. The student types two different vectors x and y of R^4, each in a 4×1 matrix box, with T(x) = T(y).
STRUCTURE: One part with two inputs, marked together by `prt1`.
RANDOMIZATION: M is a 3×4 matrix with entries drawn from −4 to 4, except that the (1,3) and (3,4) entries are fixed at 0. A map from R^4 to R^3 always has a nontrivial kernel, so every variant works.
ANSWER TESTS: Any pair with x ≠ y and M·x = M·y gets full marks. The teacher's answer is a kernel vector x and y = 2x.
FEEDBACK: Equal vectors score 0 with a message that they must be different. A pair with different images scores 0, and the feedback shows T(x) and T(y). Penalty 0.1. A worked solution finds a kernel vector by row reduction and takes y = 2x.
KEYWORDS: injectivity; kernel of a linear map; homogeneous systems; row reduction, injective, one-to-one, kernel, null space, linear transformation, R4 to R3, equal images

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
