GOAL: In M22 with the standard inner product, the student computes the inner product and norms of two 2x2 matrices and the cosine of the angle between them.
DESCRIPTION: The student is given u and v, two 2x2 integer matrices. They enter <u, v>, ||u||, ||v|| and cos θ in four algebraic boxes (square roots expected; decimals allowed only for cos θ).
STRUCTURE: Four boxes, four trees. The cosine tree gives half marks when the cosine is the student's own inner product divided by their own norms.
RANDOMIZATION: u has entries in 0, 0..1, 0..2, 0..3 (its top-left entry is always 0); v has a top-left entry in -5..-3 and other entries in 0..2. Nothing stops u from being the zero matrix.
ANSWER TESTS: Each box: algebraic equivalence with the exact value (sum of entry products, square roots of sums of squares, their quotient).
FEEDBACK: Score 0 with a message for subtracting the products instead of adding them, and for a norm given without the square root (with a hint showing the root). Cosine: 0.5 when it follows from wrong earlier values. The worked solution computes each quantity.
KEYWORDS: inner product on M22; norm from an inner product; angle between vectors, inner product, M22, norm, cosine of angle, matrices as vectors, inner product space

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
