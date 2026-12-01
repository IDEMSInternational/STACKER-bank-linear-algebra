GOAL: The student finds the area of a parallelogram from three vertices: the two edge vectors from B, the matrix they form, and the absolute value of its determinant.
DESCRIPTION: The student is given A, B, C with small integer coordinates. They enter BA = OA - OB and BC = OC - OB (two column-vector boxes), the matrix Q with BA and BC as columns (matrix box), and the area |det(Q)| in square units (algebraic box).
STRUCTURE: Four boxes, four independent trees; nothing is marked from an earlier answer.
RANDOMIZATION: The edge matrix has entries in 0..2, 0..1, 0..2, 0..3, redrawn until its determinant is nonzero; B has coordinates in 0..1 and 0..2; A and C are B plus the edge columns.
ANSWER TESTS: BA, BC, Q: the exact vectors and matrix, algebraic equivalence. Area: |det|, algebraic equivalence. Decimals forbidden.
FEEDBACK: Intended: score 0 with a message for reversed vectors (AB instead of BA), Q with its columns swapped accepted for full marks, and 0.5 for a negative area. None of these can fire (see PROBLEMS). The worked solution computes both vectors, Q and |det(Q)|.
KEYWORDS: vectors between points; 2x2 determinant; area as an absolute determinant, parallelogram, area, determinant, edge vectors, coordinates, absolute value

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
