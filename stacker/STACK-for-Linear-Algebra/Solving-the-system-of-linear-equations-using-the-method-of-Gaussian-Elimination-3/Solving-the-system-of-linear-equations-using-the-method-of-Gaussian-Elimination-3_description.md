GOAL: The student carries the augmented matrix of a 3x3 system to reduced row echelon form through nine prescribed row operations, writing each intermediate matrix, and reads off the solution.
DESCRIPTION: The student is given three equations in x, y and z. They write the 3x4 augmented matrix. Then, for each of nine stated operations (for example R_2 ← R_2 - 2R_1, or R_3 ← (1/2)R_3), they enter the resulting 3x4 matrix, the last being the RREF. Finally they enter (x, y, z) as a column. There are eleven matrix boxes.
STRUCTURE: Eleven boxes shown together. Steps 1 to 8 are each checked against the right matrix, and also against the operation applied correctly to the student's own previous matrix (follow-through). Step 9 (`ans2`) and the solution column are marked on their own.
RANDOMIZATION:
- The solution x, y and z are each -5 to 4.
- The three multipliers are each 2 or 3, shuffled.
- The six row-addition constants are a shuffle of [1, 1, 1-3, 1-4] followed by two values from 1 to 3.
The system is built from [I | solution] by the inverse operations, so the coefficients vary with the constants (all positive), and fractions appear in the intermediate steps.
ANSWER TESTS: Each matrix must be algebraically equivalent to the expected one, entry by entry. Floats are allowed in the intermediate boxes. The column must equal (x, y, z).
FEEDBACK:
- Steps 1 to 7 give 0.5 when the operation was done correctly on the student's own wrong previous matrix, with a message to check which matrix they applied it to. Step 6 gives the 0.5 with no message.
- Step 8's follow-through check scores 0 and shows nothing.
- `prt2` was meant to give half a mark for a non-reduced echelon form.
The worked solution lists all nine operations with their matrices and the solution.
KEYWORDS: augmented matrix, elementary row operations, Gaussian elimination, reduced row echelon form, Gaussian elimination, row operations, augmented matrix, RREF, step by step, guided, 3x3 system

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
