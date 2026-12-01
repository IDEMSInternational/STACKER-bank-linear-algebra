GOAL: The student reduces a 3x4 matrix whose first column is zero to reduced row echelon form.
DESCRIPTION: The student is given A = [[0,0,a,b],[0,a,0,1],[0,1,1,e]] and enters its rref in a 3x4 matrix box.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: `aa` is 1 to 3, `bb` 4 to 8, `ee` one of 2, 4 or 6. `cc` is drawn but not used.
ANSWER TESTS: rref(A) as computed by the question, any equivalent form. Penalty 0.1 a try.
FEEDBACK: Right or wrong only. A worked solution goes through a row swap, elimination, scaling, and clearing above the pivots, with every intermediate matrix shown.
KEYWORDS: elementary row operations; row swaps; pivots; reduced row echelon form, rref, reduced row echelon form, row operations, pivot, row swap, 3x4 matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
