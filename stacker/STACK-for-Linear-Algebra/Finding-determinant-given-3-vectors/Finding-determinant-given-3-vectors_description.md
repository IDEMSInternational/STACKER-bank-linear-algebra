GOAL: The student puts three vectors of R^3 into a matrix and takes the absolute value of its determinant to get the volume of the parallelepiped they span.
DESCRIPTION: Three vectors u_1, u_2, u_3 in R^3 are shown as rows. (a) The student types the 3×3 matrix A of the three vectors in a matrix box. (b) The student types the volume V(S) of the parallelepiped, the absolute value of det A, in an algebraic box.
STRUCTURE: Two parts shown together, with trees `prt1` and `prt2`, marked independently.
RANDOMIZATION: Each entry of A is drawn by rand applied to a fixed matrix (so each entry ranges from 0 up to one less than the template's entry); if det A = 0, A is redrawn from a second template until it is not. The vectors are the columns of A.
ANSWER TESTS: (a) A, with the vectors as columns; the transpose (vectors as rows) also gets full marks. (b) |det A|, compared after simplification.
FEEDBACK: (a) Typing the transpose gives full marks with a message that a transpose has the same determinant. (b) A negative volume is meant to get 0.5 with a message to take the absolute value. Penalty 0.1. A worked solution expands the determinant along the first row and gives the volume in cubic units.
KEYWORDS: 3x3 determinant by cofactor expansion; determinant of a transpose; volume as an absolute determinant, parallelepiped, volume, determinant, cofactor expansion, absolute value, vectors in R3

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
