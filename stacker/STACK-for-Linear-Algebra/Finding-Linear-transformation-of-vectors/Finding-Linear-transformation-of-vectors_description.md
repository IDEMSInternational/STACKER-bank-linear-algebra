GOAL: The student uses linearity to find the image of a vector that is a combination of two vectors whose images are given.
DESCRIPTION: For a linear map T: R^2 → R^2, the images T(u) and T(v) of two column vectors u and v are given. The student finds T(w) for a third vector w and types it in a 2×1 matrix box. The student has to write w as a·u + b·v and then use T(w) = a·T(u) + b·T(v).
STRUCTURE: One part, one input, one tree (`prt1`).
RANDOMIZATION: u = (2 or 3, 1) and v = (1, 4 or 5). A hidden 2×2 matrix M has first entry from 1 to 5 and other entries from 0 to 4, and T(u) = M·u, T(v) = M·v. w = a_1·u + b_1·v with `a_1` and `b_1` each 1 or 2.
ANSWER TESTS: T(w) = M·w, by algebraic equivalence.
FEEDBACK: No feedback: the tree gives 1 or 0. Penalty 0.1. A worked solution states linearity, solves for the coefficients a and b by substitution, and combines T(u) and T(v) to reach T(w).
KEYWORDS: linear transformations; linear combinations; solving a 2x2 system for coefficients, linear transformation, linearity, image of a vector, linear combination, R2

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
