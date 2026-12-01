GOAL: The student computes the image under a linear map R3 -> R2 of a vector given in terms of a basis, knowing the images of the basis vectors.
DESCRIPTION: The student is given a basis {v1, v2, v3} of R3, the images T(v1), T(v2) and T(v3) in R2, and a vector w. The student enters T(w) in a 2x1 matrix box. Finding the coordinates of w in the basis is left to the student.
STRUCTURE: One box, marked by `prt1`.
RANDOMIZATION: `A` is a random 3x3 matrix with entries 1..4, redrawn while singular, whose columns are the basis. `T` is a 2x3 matrix with entries in {-2, -1, 1, 2}. `c_1`, `c_2` and `c_3` are in {-2, -1, 1, 2}, and w = c1 v1 + c2 v2 + c3 v3.
ANSWER TESTS: `ta` = c1 T(v1) + c2 T(v2) + c3 T(v3), compared as a matrix with AlgEquiv.
FEEDBACK: `prt1` has one mistake node, the coordinate vector (c1, c2, c3), with 0 marks and a message. The worked solution solves for the coordinates and applies linearity. Penalty 0.1.
KEYWORDS: basis of R3; coordinates in a basis; linear transformation; linearity applied to a combination of three vectors; matrix-vector products, linear transformation, R3 to R2, basis, linear combination, image of a vector, coordinates, linearity

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
