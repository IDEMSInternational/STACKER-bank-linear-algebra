GOAL: The student computes the standard inner product u^T v of two vectors in R^3.
DESCRIPTION: Two column vectors u and v in R^3 with small non-negative integer entries are given. The student types the single number <u,v> into one numerical box.
STRUCTURE: One part.
RANDOMIZATION: Each entry is drawn separately: u from 0..2, 0..4, 0..1 and v from 0..1, 0..2, 0..3 (`rand` applied to a matrix). Zero vectors are possible.
ANSWER TESTS: The number must equal u^T v exactly (algebraic equivalence; decimals are refused).
FEEDBACK: There is no feedback beyond right or wrong. The worked solution transposes u, writes the three products and sums them. Penalty 0.1.
KEYWORDS: dot product; transpose; product of a row and a column, inner product, dot product, vectors, transpose, R^3, scalar product

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
