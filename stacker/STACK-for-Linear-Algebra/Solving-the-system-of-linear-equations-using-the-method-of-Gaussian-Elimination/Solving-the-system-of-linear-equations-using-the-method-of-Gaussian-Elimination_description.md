GOAL: The student row-reduces the augmented matrix of a 3x3 linear system to reduced row echelon form and states how many solutions the system has.
DESCRIPTION: The student is given three equations in x, y and z, with coefficients 3, 3, 18 / 2, 4, 20 / 3, 7/2, 41/2. They are asked to: 1) write the 3x4 augmented matrix (matrix box); 2) write its RREF (matrix box); 3) choose "unique solution", "no solution" or "infinitely many solutions" (radio).
STRUCTURE: Three boxes shown together, each with its own tree, marked independently.
RANDOMIZATION: The solution x, y and z are each -5 to 4. The system is built from [I | solution] by fixed row operations, so the coefficients never change, only the right-hand sides. The radio options are shuffled. The answer is always "unique solution".
ANSWER TESTS: The augmented matrix must equal the built one row for row. The RREF must equal [I | (x, y, z)]. The radio choice must be "unique solution".
FEEDBACK: `prt2` was meant to give half a mark for a row echelon form that is not fully reduced. The worked solution lists nine row operations, each with its matrix, and gives the solution.
KEYWORDS: augmented matrix, row operations, Gaussian elimination, reduced row echelon form, solution types, Gaussian elimination, augmented matrix, RREF, unique solution, 3x3 system, row operations

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
