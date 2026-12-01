GOAL: The student computes the norm of a quadratic polynomial under the inner product <f,g> = integral from 0 to 1 of f g dx.
DESCRIPTION: The student is given the inner product and the induced norm, and f(x) = c x^2 + k, and enters ||f|| as an exact value in one algebraic box.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: c is an integer from 1 to 9 and k from 1 to 10.
ANSWER TESTS: sqrt(c^2/5 + 2ck/3 + k^2), any equivalent exact form; decimals are not allowed. Penalty 0.1 a try.
FEEDBACK: Three mistakes are recognised, each with 0 and a message: no square root taken, limits reversed, and f integrated without being squared first. A worked solution expands f^2, integrates and takes the root.
KEYWORDS: inner product spaces; integral inner product on polynomials; norm induced by an inner product; definite integrals of polynomials, inner product, norm, polynomial space, integral, function norm, square root

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
