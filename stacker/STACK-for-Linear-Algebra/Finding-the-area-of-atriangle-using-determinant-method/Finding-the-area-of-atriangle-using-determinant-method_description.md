GOAL: The student finds a triangle's area from its vertices as half the absolute value of the determinant of the coordinates bordered by a column of ones.
DESCRIPTION: The student is given A, B, C with integer coordinates and the formula (1/2) det[[x1, y1, 1], [x2, y2, 1], [x3, y3, 1]]. They enter that 3x3 matrix Q (matrix box) and then the area in square units (algebraic box).
STRUCTURE: Two boxes, two independent trees.
RANDOMIZATION: A has x in 2..6 and y in 4..6; B has x in -4..1 and y in 1..5; C has x in 1..5 and y in 0..2. Nothing excludes collinear points.
ANSWER TESTS: Q: the matrix in the given row order, algebraic equivalence. Area: |det(Q)|/2, algebraic equivalence; decimals are allowed in this box.
FEEDBACK: Score 0 with a message for giving det(Q) without the 1/2, and for giving the negative value (1/2)det(Q) when the determinant is negative. The worked solution expands the determinant along the first row and halves its absolute value.
KEYWORDS: 3x3 determinant; area of a triangle from coordinates; absolute value, triangle, area, determinant, vertices, coordinates, absolute value

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
