GOAL: The student gives two vectors whose span is the null space of a 3x4 matrix of rank 2.
DESCRIPTION: A 3x4 integer matrix A is shown. The student enters a set S = {s1, s2} of two 4x1 vectors such that span(S) = N(A). Two matrix boxes.
STRUCTURE: One part, with both boxes marked by one tree.
RANDOMIZATION: A hidden rref [1 0 p q; 0 1 r s; 0 0 0 0] with p, q, r, s in 1..5 is drawn. A's rows are built as integer combinations of its two non-zero rows, so A has rank 2 and that rref.
ANSWER TESTS: Full marks if the two vectors are linearly independent and A times each is zero. Any basis of the null space is accepted, not only the textbook one (-p,-r,1,0), (-q,-s,0,1).
FEEDBACK: Messages for dependent vectors and for each vector that is not in the null space. Each scores 0. The worked solution gives the rref, solves for w and x in terms of y and z, and writes the two spanning vectors. Penalty 0.1.
KEYWORDS: null space; reduced row echelon form; homogeneous systems; free variables; linear independence; span, null space, kernel, spanning set, homogeneous system, rref, free variables, basis of null space

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
