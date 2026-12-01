GOAL: The student uses entry-by-entry equality of matrices to read off four unknowns.
DESCRIPTION: The student is given a 2x2 numeric matrix A and B = [[a, b], [c, d]], and enters the values of a, b, c and d that make A = B, in four algebraic boxes.
STRUCTURE: Four independent boxes shown together, marked by `prt1` to `prt4`.
RANDOMIZATION: `var_1` is in 1..3 and `var_2` in 4..8. `var_3` is in -5..5 and not 0. `var_4` = rand_with_step(1,2,8), which can only return 1, so d is always 1. The prohibited lists name `aa` and `bb`, which are never defined, so they exclude nothing.
ANSWER TESTS: Each box must equal its entry of A (AlgEquiv): 1 or 0.
FEEDBACK: A wrong value gets "check your input against the corresponding element of A", with 0 marks. The worked solution states the entry-wise condition for equal matrices, then the four values. It repeats its general paragraph twice. Penalty 0.1.
KEYWORDS: equality of matrices; corresponding entries; 2x2 matrices, equal matrices, matrix equality, unknown entries, corresponding entries, 2x2 matrix, solve for unknowns

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
