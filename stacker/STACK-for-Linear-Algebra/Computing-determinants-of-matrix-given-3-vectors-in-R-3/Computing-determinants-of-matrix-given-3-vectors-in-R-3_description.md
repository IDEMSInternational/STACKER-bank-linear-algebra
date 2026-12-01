GOAL: Find the volume of the parallelepiped spanned by three vectors in R^3 as the absolute value of a determinant.
DESCRIPTION: Three vectors u1, u2, u3 in R^3 with small integer components are given. (a) Write them as a 3x3 matrix A (grid). (b) Compute det A and give the volume V(S) in cubic units (algebraic box). Two boxes.
STRUCTURE: Shown together. (a) accepts the vectors as rows or as columns. (b) is checked against the true |det A|; its second node also reads the student's matrix from (a).
RANDOMIZATION: The entries are drawn with rand in small ranges (from 0..1 up to 0..5 by position), redrawn while the determinant is 0.
ANSWER TESTS: (a) A with the vectors as rows, or its transpose, each for full marks. (b) the value |det A|, checked as an exact equality after simplification.
FEEDBACK: (b) has one recognised mistake meant to catch a negative volume: 0.5 marks with a message to take the absolute value. The worked solution writes A and its transpose, expands the determinant along the first row and takes the absolute value.
KEYWORDS: 3x3 determinant; cofactor expansion; volume of a parallelepiped; absolute value, parallelepiped, volume, determinant, three vectors, R^3, absolute value, triple product

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
