GOAL: The student computes the inner product of two quadratic polynomials and decides, with a reason, whether they are orthogonal.
DESCRIPTION: The student is given p = s_p x^2 + c_p x + k_p and q = s_q x^2 + c_q x + k_q in the vector space of polynomials. (a) Find <p,q> (algebraic box). (b) Are p and q orthogonal? (true/false box). (c) Why? (radio: "the inner product is 0", "the inner product is not 0", "none of the above").
STRUCTURE: Three parts shown together, each with its own tree (`prt1`, `prt2`, `prt3`). Parts (b) and (c) are judged against the true inner product, not against the student's answer to (a).
RANDOMIZATION: `coef_sp` is in {1, 0, -1}, `coef_sq` in 1..4, `coef_xp` in 1..3, `coef_xq` in 1..2, `constant_p` in 1..2 and `constant_q` is ±1. `want_orthogonal` is true or false with equal chance; when true, `constant_p` is reset so that the inner product is 0. When false, the product can still be 0 by chance, so the orthogonal case comes up somewhat more than half the time. The key `is_orthogonal` is always computed from the actual value, so it stays right.
ANSWER TESTS: (a) `ta`, the sum of the products of matching coefficients, in any equivalent form. (b) `is_orthogonal`. (c) The radio option that matches `is_orthogonal`. Each scores 1 or 0.
FEEDBACK: No mistake gets its own message. The worked solution multiplies the matching coefficients, adds them up and states whether p and q are orthogonal. Penalty 0.1.
KEYWORDS: inner product on polynomials; orthogonality, inner product, orthogonal, polynomials, coefficients, orthogonality test, zero inner product

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
