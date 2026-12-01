GOAL: The student row-reduces the augmented matrix of a 4x4 system to rref and writes its one-parameter general solution.
DESCRIPTION: The student is given a 4x5 augmented matrix N = [M | b]. (a) Enter its rref (4x5 matrix box). (b) Enter the general solution x as a 4x1 column with one parameter, for example entries like t, t+1, 7t, 2t (matrix box); the instructions also say to type none if there is no solution.
STRUCTURE: Two parts shown together, marked by `prt1` and `prt2`. Part (b) is checked by substitution into M x = b, not against part (a).
RANDOMIZATION: Each of the first three rows of a fixed matrix is multiplied by a random nonzero integer from -5 to 5; the last row is zero. The rref and the solution set are the same for every variant: x = (-4 - t, 3 - t, t, -1).
ANSWER TESTS: (a) the rref [[1,0,1,0,-4],[0,1,1,0,3],[0,0,0,1,-1],[0,...,0]], any equivalent form. (b) 0.5 if M x = b holds identically, plus 0.5 if the answer has exactly one free variable; any parameter name and any equivalent parametrisation count. Penalty 0.1 a try.
FEEDBACK: (b) says "your answer satisfies the equation", or shows M x next to b when it does not; a single particular solution gets 0.5 and a message asking for one arbitrary constant. A worked solution lists the row operations.
KEYWORDS: augmented matrix; elementary row operations; reduced row echelon form; free variables; parametric general solution, rref, augmented matrix, row operations, general solution, free variable, parameter, 4x4 system, infinitely many solutions

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
