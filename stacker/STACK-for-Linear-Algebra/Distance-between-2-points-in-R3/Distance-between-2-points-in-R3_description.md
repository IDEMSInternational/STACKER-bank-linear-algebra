GOAL: The student finds the exact distance between two points of R3 as the norm of their difference.
DESCRIPTION: The student is given u = (a, 1, b) and v = (1, 0, c) as row vectors and asked for the distance between them as an exact answer, in one numerical box (e.g. sqrt(41)).
STRUCTURE: One box, marked by `prt1`.
RANDOMIZATION: `avar` is in 2..6, `bvar` is in {-1, -3, -5} and `cvar` is in 1..7.
ANSWER TESTS: The key `ta` is the square root of the sum of squared differences. Node 0 accepts any equivalent form (AlgEquiv). If that fails, node 1 also gives full marks to a decimal written to exactly 2 places that matches the key at 2 places.
FEEDBACK: No mistake gets its own message. The worked solution subtracts the vectors, squares and adds the components, and simplifies the root. Penalty 0.1.
KEYWORDS: vector subtraction; Euclidean norm; distance as the norm of u - v; square roots in exact form, distance, two points, R3, Euclidean norm, length, vector difference, exact answer, square root

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
