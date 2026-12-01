GOAL: The student reduces a 2x3 matrix to reduced row echelon form.
DESCRIPTION: The matrix R = [[1,2,3],[0,2,aa]] is shown, and the student enters rref(R) in one 2x3 matrix box (`ans1`).
STRUCTURE: One part, one box, one tree `prt1`.
RANDOMIZATION: `aa` is 2, 4, 6 or 8, so all entries of the answer are integers.
ANSWER TESTS: The key is rref(R) = [[1,0,3-aa],[0,1,aa/2]], by algebraic equivalence.
FEEDBACK: No specific mistakes are recognised. The worked solution lists the RREF conditions, then halves row 2 and subtracts twice row 2 from row 1. Penalty 0.1.
KEYWORDS: elementary row operations, leading entries, reduced row echelon form, RREF, reduced row echelon form, row reduction, row operations, pivot, matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
