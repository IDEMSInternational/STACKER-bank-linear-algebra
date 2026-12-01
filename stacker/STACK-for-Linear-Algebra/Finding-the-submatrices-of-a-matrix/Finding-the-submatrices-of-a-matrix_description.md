GOAL: The student gives a 2x2 submatrix of a 3x3 matrix, formed by deleting one row and one column.
DESCRIPTION: The student is given a 3x3 integer matrix A and enters any 2x2 submatrix of it in a 2x2 matrix box.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: The entries come from `aa` (1..3), `bb` (4..8), `cc` (-5..5, not 0, `aa` or `bb`), `ee` (2, 4 or 6) and `ff` (a nonzero integer from -5 to 5, negated). `dd` uses `rand_with_step(1,2,8)` and so is always 1. The worked solution shows one of the nine submatrices at random (`sol`).
ANSWER TESTS: The answer must be one of the nine submatrices obtained by deleting one row and one column (membership in a list, so the entries must match exactly). Penalty 0.1 a try.
FEEDBACK: "You got the correct submatrix!!" when right; nothing when wrong. The worked solution shows one valid submatrix.
KEYWORDS: submatrices; deleting a row and a column of a matrix, submatrix, 2x2, 3x3 matrix, delete row and column, minor

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
