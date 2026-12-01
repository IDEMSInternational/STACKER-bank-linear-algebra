GOAL: Find norms of quadratic polynomials under the inner product that multiplies matching coefficients, <p, q> = c0 d0 + c1 d1 + c2 d2.
DESCRIPTION: On P_2 with that inner product, the student finds ||p|| for p = a x^2 + a x + a, ||q|| for q = b x^2 + b x + b, and ||r|| for a general r = c_2 x^2 + c_1 x + c_0. Three algebraic boxes; the first two take exact surds such as 2*sqrt(3), the third an expression in `c_0`, `c_1`, `c_2`.
STRUCTURE: Three independent parts shown together, each with its own tree.
RANDOMIZATION: a and b are integers from 1 to 6, drawn separately; r is symbolic and fixed.
ANSWER TESTS: ||p|| = sqrt(3a^2), ||q|| = sqrt(3b^2), ||r|| = sqrt(c_0^2 + c_1^2 + c_2^2), each by algebraic equivalence.
FEEDBACK: Each tree recognises two mistakes, both 0 marks with a message: giving <p, p> without the square root, and squaring the terms with their powers of x (e.g. sqrt((a x^2)^2 + (a x)^2 + a^2)). The worked solution reads off the coefficients, computes <p, p> and takes the square root, and does the same for q and r.
KEYWORDS: inner product on polynomial spaces; norm from an inner product; quadratic polynomials P2, norm, inner product, polynomials, P2, coefficients, square root, length of a vector

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
