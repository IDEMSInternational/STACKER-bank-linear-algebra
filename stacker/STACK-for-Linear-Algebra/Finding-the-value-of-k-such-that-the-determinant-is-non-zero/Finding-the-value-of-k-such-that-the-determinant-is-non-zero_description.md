GOAL: The student finds every k for which a 3x3 matrix containing k has a nonzero determinant, and writes the answer as inequalities.
DESCRIPTION: The student is given a 3x3 matrix with k in the bottom-left corner and a 0 in the centre, and enters the values of k with a nonzero determinant as inequalities joined by "or" (for example k < a or k > a). One algebraic box.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: The entries are integers: `aa` 1..5, `bb` 1..7, `cc` 2..7, `dd` -5..5 (not 0), `ff` -7..7 (not 0), `hh` 3..5, `ii` 2..6. The centre entry is 0 and the corner is k. The critical value (aa ff hh + bb dd ii - cc dd hh)/(bb ff) can be a fraction.
ANSWER TESTS: k < k0 or k > k0, any equivalent form. Penalty 0.1 a try.
FEEDBACK: Right or wrong only. A worked solution expands along the first row, solves det = 0 for k, and gives the complement.
KEYWORDS: 3x3 determinant by cofactor expansion; solving a linear equation; writing a set as inequalities joined by or, determinant, cofactor expansion, parameter k, nonzero determinant, invertible matrix, inequalities

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
