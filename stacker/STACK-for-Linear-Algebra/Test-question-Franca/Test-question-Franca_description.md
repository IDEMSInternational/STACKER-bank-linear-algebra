GOAL: The student computes the determinant of a 2x2 integer matrix.
DESCRIPTION: The student is shown a 2x2 matrix `A` with rows (k, 4) and (1, 6), where k is 0 or 1, and types its determinant as a number in one numerical box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: Only the top-left entry is random: `rand(2)`, so 0 or 1. That gives just two variants, with determinant -4 or 2.
ANSWER TESTS: The answer is `determinant(A)`, i.e. 6k - 4. Any algebraically equivalent number is accepted, and the input must be a number.
FEEDBACK: A right answer gets "Well done!". A wrong one gets the formula a11*a22 - a12*a21 and "Try again". No specific mistakes are recognised. There is no worked solution.
KEYWORDS: determinant of a 2x2 matrix, determinant, 2x2 matrix, ad-bc, compute

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
