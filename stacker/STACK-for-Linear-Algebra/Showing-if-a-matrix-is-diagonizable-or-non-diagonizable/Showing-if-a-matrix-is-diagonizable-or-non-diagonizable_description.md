GOAL: The student fills in a short argument that a diagonal 2x2 matrix is diagonalizable, using the identity as P.
DESCRIPTION: A diagonal matrix A = diag(aa, bb) is shown. The student enters P (the identity, `ans1`), P^-1 (`ans2`) and P^-1 A P (`ans3`) as 2x2 matrices, then picks "diagonalizable" or "non-diagonalizable" from a dropdown (`ans4`).
STRUCTURE: Four boxes, each with its own tree, in the order of the argument. None depends on another answer.
RANDOMIZATION: `aa` is 1 to 4 and `bb` is -3 to 1; the dropdown order is shuffled.
ANSWER TESTS: P = I, P^-1 = I, P^-1 A P = A, each by algebraic equivalence; the dropdown needs "diagonalizable".
FEEDBACK: Entering A in the P^-1 box gets 0 with a message about inverse versus transpose. The worked solution restates the steps with P = I. Penalty 0.1.
KEYWORDS: diagonal matrices, identity matrix, matrix inverse, similarity, diagonalizability, diagonalizable, diagonal matrix, identity matrix, inverse, similarity, P^-1AP

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
