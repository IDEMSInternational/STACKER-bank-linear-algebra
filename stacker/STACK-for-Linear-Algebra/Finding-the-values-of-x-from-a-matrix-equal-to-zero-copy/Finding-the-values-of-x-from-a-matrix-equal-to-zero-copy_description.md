GOAL: The student finds the two values of x that make the determinant of a 3x3 matrix with x in its bottom row equal to zero.
DESCRIPTION: The student is given the determinant of [[1,3,6],[1,-2,4],[1, p x, q x^2]] = 0 and enters the two solutions in two boxes ("x = ... or x = ...").
STRUCTURE: A single part with two boxes, marked together by `prt1` as a set.
RANDOMIZATION: `aa` is -5 or -10, `bb` one of 2, 4, 6, 12 or 24, `cc` 2..6, and `dd` = 24/`bb`. p and q are built so that the determinant factors as (aa x - bb)(cc x - dd); the roots are bb/aa (negative) and dd/cc (positive), always distinct.
ANSWER TESTS: The two roots, in either order (set comparison). Penalty 0.1 a try.
FEEDBACK: The same value entered twice gets 0.5 ("this equation has two distinct solutions"). One correct root and one wrong value get 0.5, with a message naming which is right. A worked solution expands along the first column and factorises.
KEYWORDS: 3x3 determinant by cofactor expansion; factorising a quadratic; roots of a quadratic equation, determinant equation, cofactor expansion, quadratic, roots, solve for x, 3x3 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
