GOAL: In guided steps, the student builds the matrix of a linear map from R^3 to R^2 relative to a given basis of each space (English and Italian).
DESCRIPTION: T(x,y,z) = (linear expression, linear expression), a basis B = {v1, v2, v3} of R^3 and C = {w1 = (1,2), w2 = (−1,1)} of R^2. Step 1: T(v1), T(v2), T(v3) (three 2x1 boxes). Step 2: the coordinates a, b; c, d; e, f of each image in C (six algebraic boxes). Step 3: the 2x3 matrix A (matrix box).
STRUCTURE: Everything is shown at once. Each coordinate pair gets credit from the student's own image, and A is marked only against the student's a to f.
RANDOMIZATION: The coefficients of T are small integers (x coefficients 1..4 and 1..3, y and z coefficients in -1..5). `L` is unit lower triangular with entries -3..3, and the v's are the columns of L·L^T (det 1). C is fixed.
ANSWER TESTS: Images: algebraically equivalent to T(vi). Coordinates: a·w1 + b·w2 = T(v1) for full marks, or 0.5 if it equals the student's T(v1). A: equal to the matrix assembled from the student's a to f.
FEEDBACK: Follow-through messages "you computed T(vi) incorrectly, but…" (0.5); for A, "check the values of a…f". Penalty 0.1. The worked solution solves each 2x2 system and assembles A.
KEYWORDS: linear transformations; images of basis vectors; coordinates relative to a basis; solving 2x2 linear systems; matrix of a map with respect to two bases, transformation matrix, matrix relative to bases, change of basis, coordinates, linear map, basis vectors, R3 to R2

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
