GOAL: The student writes three vectors of R^3 as a matrix, row-reduces it to echelon form, and decides whether the vectors are linearly dependent.
DESCRIPTION: The student is given three column vectors. In (a) they type the 3x3 matrix with these vectors as columns. In (b) they type its echelon form (3x3 matrix box). In (c) they choose "linearly dependent", "linearly independent" or "both" from a dropdown.
STRUCTURE: Three parts, each with its own tree, shown together. Part (b) gives 0.1 for a correct echelon form of the student's own wrong matrix from (a).
RANDOMIZATION: `aa` is 2..3, `bb` 1..3, `cc` 2..6, `dd` 2..11 and `ee` -5..-3. The vectors are (aa,aa,cc), (bb,bb,dd) and (cc,cc,ee). Their first two components are always equal, so the matrix always has two equal rows and the vectors are always dependent. The dropdown order is shuffled.
ANSWER TESTS: (a) must be algebraically equivalent to `ta1`, with the vectors as columns. (b) must equal Maxima's `echelon(M2)`, which scales each pivot to 1. (c) must pick "linearly dependent".
FEEDBACK: In (a), swapping the second and third rows scores 0 and shows the full correct matrix as a "hint". In (b), giving the reduced row echelon form scores 0 with a message, and the echelon form of a wrong (a) matrix scores 0.1. In (c), a node for the wrong choice is meant to explain dependence. The worked solution gives the matrix, its echelon form, and the conclusion that the third column has no pivot.
KEYWORDS: matrix whose columns are given vectors; row echelon form; pivots; linear dependence and independence, echelon form, row reduction, linear independence, linear dependence, pivot, matrix of vectors, R3

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
