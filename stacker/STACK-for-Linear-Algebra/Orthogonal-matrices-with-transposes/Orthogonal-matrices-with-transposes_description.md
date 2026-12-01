GOAL: The student decides whether a 3x3 matrix with unit columns is orthogonal by computing A^T A and A A^T.
DESCRIPTION: A 3x3 matrix A with unit columns (entries with square roots) is shown. The student enters A^T A (`ans1`) and A A^T (`ans2`) as matrices, then picks "orthogonal" or "not orthogonal" from a dropdown (`ans3`).
STRUCTURE: Three boxes with their own trees. The conclusion (`prt3`) is marked against the student's own products, so it follows through.
RANDOMIZATION: `M` is a random invertible 3x3 matrix with entries -1, 0 or 1. Half the time its columns are orthogonalized; in all variants each column is normalised. About half the variants are orthogonal.
ANSWER TESTS: `ans1` = A^T A and `ans2` = A A^T, by algebraic equivalence. `ans3` gets full marks when it matches what the student's own two products imply (both equal to the 3x3 identity, or not).
FEEDBACK: A conclusion consistent with the student's own products gets 1, even when the products are wrong. If it is not consistent but matches the true answer, the student gets 0 and is told their products pointed the other way. Otherwise they get 0 and are told what their products imply. Both messages recall that A is orthogonal when A A^T = A^T A = I. The worked solution computes both products and concludes. Penalty 0.1.
KEYWORDS: transpose; matrix multiplication; identity matrix; orthogonal matrices; orthonormal columns, orthogonal matrix, transpose, A^T A, identity matrix, orthonormal columns, Gram-Schmidt

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
