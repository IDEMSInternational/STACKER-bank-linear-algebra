GOAL: The student recovers the scalars p and q from T(pu + qv) when T(u) and T(v) are given, by setting up and solving a 2×2 linear system.
DESCRIPTION: For a linear map T: R^2 → R^2, T(u) and T(v) are given as column vectors, and T(pu + qv) is given. The student finds p and q and types them as the column (p, q) in a 2×1 matrix box.
STRUCTURE: One part, one input, one tree (`prt1`).
RANDOMIZATION: p = `tp` from 2 to 5 and q = `tq` from −5 to −2. T(u) = (2 or 3, 1) and T(v) = (1, 5); the 5 is fixed because rand(1) is always 0.
ANSWER TESTS: The column (p, q), by algebraic equivalence.
FEEDBACK: The swapped answer (q, p) scores 0 with the message that p and q seem to be back to front. Penalty 0.1. A worked solution writes p·T(u) + q·T(v) = T(pu + qv) as a matrix equation and solves it with the inverse matrix.
KEYWORDS: linearity; 2x2 linear systems; matrix inverse, linear transformation, unknown scalars, simultaneous equations, matrix inverse, linear combination, R2

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
