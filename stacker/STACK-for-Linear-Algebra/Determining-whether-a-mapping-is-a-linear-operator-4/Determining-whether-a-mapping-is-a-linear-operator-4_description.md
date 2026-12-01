GOAL: The student uses the images of the standard basis vectors to compute the images of two vectors under a linear map R3 -> R2.
DESCRIPTION: The student is given T(e1), T(e2) and T(e3) in R2. (a) and (b) each show T of a column vector in R3, and the student enters the image as a 2x1 matrix.
STRUCTURE: Two independent boxes shown together, marked by `prt1` and `prt2`.
RANDOMIZATION: The coordinates of the first vector are in 1..3, 0..3 and 1..5, those of the second in 1..2, 0..4 and 1..3. `matrix_1` = rand(matrix([4,5,3],[4,2,6])) draws each entry of the 2x3 matrix of T from 0 up to one less than the number shown. Its columns are T(e1), T(e2) and T(e3), which can be zero or equal to each other.
ANSWER TESTS: (a) `soln_1` and (b) `soln_2`, the coordinate-weighted sums of the columns, compared as matrices with AlgEquiv.
FEEDBACK: (a) T(e1) and T(e2) exchanged scores 0 with a "swapped" message. (b) The mistake node uses `soln_4`, built from part (a)'s coordinates with T(e2) and T(e3) exchanged, and its message speaks of e1 and e2. The worked solution writes each vector as a combination of e1, e2 and e3 and applies linearity. Penalty 0.1.
KEYWORDS: standard basis of R3; writing a vector as a combination of e1, e2, e3; linear transformation; linearity, linear transformation, standard basis, e1 e2 e3, image of a vector, R3 to R2, linearity, linear combination

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
