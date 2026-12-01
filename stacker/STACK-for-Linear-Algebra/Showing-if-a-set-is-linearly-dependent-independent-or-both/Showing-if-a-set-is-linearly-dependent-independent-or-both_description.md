GOAL: The student tests three vectors in R^3 for linear independence by putting them in a matrix and computing its determinant.
DESCRIPTION: A set S of three column vectors is shown. (a) The student writes them as a 3x3 matrix A (`ans1`). (b) They give det A (`ans2`). (c) They pick "linearly dependent", "linearly independent" or "both linearly independent and depended" from a dropdown (`ans3`).
STRUCTURE: Three boxes, each with its own tree; none uses another answer.
RANDOMIZATION: `aa` is 2 or 3, `bb` 1 to 3, `cc` 2 to 6, `dd` 2 to 11, `ee` -5 to -3. The vectors are (aa,aa,cc), (bb,bb,dd), (cc,cc,ee). Their first two entries are always equal, so the matrix has two equal rows, the determinant is always 0, and the set is always dependent.
ANSWER TESTS: (a) The matrix with the vectors as columns, by algebraic equivalence. (b) 0. (c) "linearly dependent".
FEEDBACK: For (a), a matrix with rows 2 and 3 swapped gets 0 and is shown the right matrix as a hint. The worked solution gives the matrix, a cofactor formula and the determinant, and concludes. Penalty 0.1.
KEYWORDS: matrix of column vectors, 3x3 determinant, linear dependence and independence, linear independence, linear dependence, determinant, vectors, 3x3 matrix, cofactor expansion

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
