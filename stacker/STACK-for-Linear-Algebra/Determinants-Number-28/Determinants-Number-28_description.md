GOAL: The student completes an induction proof that det(A^t) = det(A) by choosing each missing step.
DESCRIPTION: The proof is laid out with five blanks, each a dropdown of three options. Base case n = 1: A^t = ? (`A`) and det(A^t) = ? (`det(A)`). Inductive step for a k x k matrix: the cofactor expansion of det(A) down the first column (a_11 det A_11 - a_21 det A_21 + ... + (-1)^(k+1) a_k1 det A_k1); the expansion of det(A^t) along its first row (a_11 det (A^t)_11 - a_21 det (A^t)_12 + ...); and the value of the transposed minor's determinant, which uses the inductive hypothesis. The general matrices A and A^t are shown.
STRUCTURE: Five dropdowns (`ans1` to `ans5`), shown together inside the proof, each marked on its own by `prt1` to `prt5`. No part depends on another's answer.
RANDOMIZATION: Only the order of the options in each dropdown is shuffled. The content is fixed.
ANSWER TESTS: Each tree checks that its dropdown holds the option marked true: 1 if so, 0 otherwise.
FEEDBACK: No mistake gets its own message. After the attempt the worked solution writes out the whole proof with every blank filled in. Penalty 0.1.
KEYWORDS: determinant; transpose; cofactor expansion along a row or column; proof by induction, determinant, transpose, det(A^T)=det(A), induction, cofactor expansion, proof, minors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
