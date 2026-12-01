GOAL: The student decides whether a 3x3 matrix with unit columns is orthogonal by comparing its inverse with its transpose.
DESCRIPTION: A 3x3 matrix A is shown, with each column of length 1 and entries involving square roots. The student enters A^-1 (`ans1`) and A^T (`ans2`) as matrices, then picks "orthogonal" or "not orthogonal" from a dropdown (`ans3`).
STRUCTURE: Three boxes, each with its own tree. The conclusion's tree (`prt3`) looks at the student's own `ans1` and `ans2`, so it follows through from them.
RANDOMIZATION: `M` is a random invertible 3x3 matrix with entries -1, 0 or 1. Half the time its columns are orthogonalized by Gram-Schmidt. In all variants each column is then normalised. So about half the variants are orthogonal, and the rest usually are not.
ANSWER TESTS: `ans1` is the inverse and `ans2` the transpose, both by algebraic equivalence. `ans3` is the right option for the actual matrix.
FEEDBACK: For the conclusion: the right conclusion that also agrees with the student's own matrices gets 1. A wrong conclusion that agrees with the student's (wrong) matrices gets 0.5 with a follow-through message. The right conclusion that disagrees with the student's own matrices gets 0, with a message that their matrices pointed the other way. The worked solution shows the inverse (by the adjugate formula) and the transpose, and draws the conclusion. Penalty 0.1.
KEYWORDS: matrix inverse; transpose; orthogonal matrices; orthonormal columns, orthogonal matrix, inverse, transpose, inverse equals transpose, orthonormal columns, Gram-Schmidt

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
