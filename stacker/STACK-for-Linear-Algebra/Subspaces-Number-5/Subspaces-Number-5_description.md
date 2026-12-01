GOAL: The student completes a proof that the vectors of R^2 with second component 0 form a subspace, by computing a sum and a scalar multiple.
DESCRIPTION: The proof that W = {(x, 0)} is a subspace of R^2 is shown, with the zero-vector step done. The student enters the sum (x, 0) + (y, 0) as a 2x1 matrix with letters, and chooses why it lies in W ("because the second entry is 0", "they are vectors" or "they are scalars"). Then they enter α·(x, 0) as a 2x1 matrix, with α typed as alpha.
STRUCTURE: Three boxes shown together, each with its own tree, marked independently.
RANDOMIZATION: None: the values are fixed (only the dropdown order is shuffled).
ANSWER TESTS: The sum must be algebraically equivalent to (x+y, 0), and the scalar multiple to (alpha·x, 0). The reason must be "because the second entry is 0".
FEEDBACK:
- `prt1` checks for (x - y0, 0), apparently a typo for x - y. Its message only shows the vector (y, 0).
- `prt2` compares the choice with a whole shuffled option list, which cannot match.
- `prt3` checks for (alpha·y, 0), with the hint "x".
All score 0. The worked solution repeats the proof.
KEYWORDS: subspace test (zero vector, closure under addition, closure under scalar multiplication); vector addition and scalar multiplication in R^2, subspace, R2, x-axis, closure, vector addition, scalar multiplication, proof, fill in the blanks

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
