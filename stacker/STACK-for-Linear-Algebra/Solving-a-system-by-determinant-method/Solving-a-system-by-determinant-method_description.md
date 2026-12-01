GOAL: The student solves a 2x2 linear system by Cramer's rule, computing the coefficient determinant and the replaced-column determinants.
DESCRIPTION: The student is given two equations, a·x + b·y = e and c·x + d·y = f, and asked to:
1) compute the determinant D of the coefficient matrix (algebraic box);
2) give x = det N_x / D, with N_x shown (algebraic box);
3) enter the matrix N_y, the coefficient matrix with its second column replaced by the right-hand side (matrix box), and give y = det N_y / D (algebraic box).
STRUCTURE: Four boxes shown together, each with its own tree, marked independently.
RANDOMIZATION: The coefficient matrix `D` has entries 0 to 2 in the first column and 0 to 3 in the second, redrawn while singular. `value_x` is 2 to 5 and `value_y` is 3 to 6. The right-hand sides are computed from them, so x and y are integers.
ANSWER TESTS: `ans1` equals ad - bc, `ans2` equals `value_x`, `ans3` equals the matrix `Ny` entry by entry, and `ans4` equals `value_y`, all by algebraic equivalence.
FEEDBACK:
- `prt1` recognises bc - ad (the diagonals subtracted the wrong way round) with 0 marks and a message about subtracting the diagonals.
- `prt2` recognises the negative of det N_x (not divided by D), with the same message.
- `prt3` compares the matrix box with a sign-reversed determinant of N_y, a number, so it can never match.
The worked solution shows D, N_x, x, N_y and y.
KEYWORDS: 2x2 determinants, Cramer's rule, linear systems, Cramer's rule, determinant, linear system, 2x2, unique solution, replaced column

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
