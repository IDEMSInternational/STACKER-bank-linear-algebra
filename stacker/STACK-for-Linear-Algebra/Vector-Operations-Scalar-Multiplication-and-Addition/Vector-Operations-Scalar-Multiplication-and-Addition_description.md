GOAL: The student computes a linear combination a*u + b*v of two column vectors in R^4.
DESCRIPTION: The student sees an expression such as 4u + 3v, with u and v written out as 4x1 columns of integers, and types the resulting vector in a 4x1 matrix box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: The entries of `u` are each 2..6. The entries of `v` are 2..6, -8..-5, -8..-5 and 2..6. `b` is 2 or 3, and `a` = `b` + 1.
ANSWER TESTS: The answer is `ta` = a*u + b*v. Node 0 uses EqualComAss, so the entries must be simplified numbers (order of terms aside). Node 1 accepts an algebraically equivalent but unsimplified matrix, also for full marks. The words "+" and "*" are forbidden in the input, which appears meant to make the student type finished numbers.
FEEDBACK: An unsimplified but correct matrix scores 1, with a note to simplify fully next time. Anything else scores 0, with no message. The worked solution shows a*u and b*v as vectors, then their sum.
KEYWORDS: scalar multiplication of vectors; vector addition; componentwise operations, vector, linear combination, scalar multiplication, vector addition, R4, column vector, components

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
