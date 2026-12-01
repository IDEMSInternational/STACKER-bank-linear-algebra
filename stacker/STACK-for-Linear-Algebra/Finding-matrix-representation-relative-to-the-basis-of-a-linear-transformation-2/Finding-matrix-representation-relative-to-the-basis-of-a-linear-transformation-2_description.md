GOAL: The student finds the matrix of T(x, y) = (2x+3y, 4x-5y) relative to a random basis S of R^2, by first writing a general vector in S-coordinates; the text is in English and Italian.
DESCRIPTION: The same task as the English-only version. Given S = {u_1, u_2} and a general vector (a, b), the student enters the two equations for a and b in terms of the coordinates x, y (two algebraic boxes). The coordinates of T(u_1) are shown. The student then enters T(u_2) as a column (matrix box), its two coordinates in S (two algebraic boxes) and the 2x2 matrix T_S (matrix box). Every sentence has an English and an Italian version.
STRUCTURE: Six boxes, each with its own tree, all marked against fixed answers; no follow-through between steps.
RANDOMIZATION: The basis matrix M has entries drawn from 0..2 and 0..3, redrawn until it is invertible, is not the identity and has a nonzero top-left entry. T is fixed.
ANSWER TESTS: Algebraic equivalence with x*u1_1+y*u2_1, x*u1_2+y*u2_2, the column T(u_2), its exact coordinates `ta5`, `ta6`, and T_S = matrix([x1, x2],[y1, y2]). Decimals are forbidden.
FEEDBACK: The same mistake nodes as the English version (swapped basis entries in `prt1`/`prt2`; wrong-points hints in `prt3`/`prt5`), all scoring 0, with garbled sentences in both languages. A bilingual worked solution.
KEYWORDS: coordinates relative to a basis; solving 2x2 linear systems; matrix of a linear operator relative to a basis, matrix representation, basis, coordinates, linear operator, R2, change of basis, Italian

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
