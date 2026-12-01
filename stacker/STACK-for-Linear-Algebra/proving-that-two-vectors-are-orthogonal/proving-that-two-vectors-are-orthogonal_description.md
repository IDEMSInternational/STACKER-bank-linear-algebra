GOAL: The student computes the inner product of two quadratic polynomials and decides, with a reason, whether they are orthogonal.
DESCRIPTION: The student is given p and q, both of the form s x^2 + t x + c.
- (a) Type the inner product <p,q> as a number (algebraic box).
- (b) Say true or false: are p and q orthogonal?
- (c) Choose the reason by radio button: "the inner product is 0", "is not 0", or "none of the above".
STRUCTURE: Three parts, each with its own tree, shown together and marked independently.
RANDOMIZATION: `coef_sp` is in {1, 0, -1}, `coef_sq` 1..4, `coef_xp` 1..3, `coef_xq` 1..2, `constant_q` ±1, and `constant_p` 1..2. With probability one half (`want_orthogonal`), `constant_p` is reset so that the inner product is 0. Even otherwise the product is sometimes 0 by chance. The keys follow the actual value.
ANSWER TESTS: (a) is `ta`, the sum of the products of matching coefficients, accepted in any equivalent form. (b) is `is_orthogonal`. (c) must pick the option matching whether `ta` is 0.
FEEDBACK: No custom feedback. The worked solution multiplies matching coefficients, gives the sum, and states the orthogonality rule.
KEYWORDS: inner product of polynomials through their coefficients; orthogonality; zero inner product, orthogonal, inner product, polynomials, coefficients, quadratic, orthogonality test

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
