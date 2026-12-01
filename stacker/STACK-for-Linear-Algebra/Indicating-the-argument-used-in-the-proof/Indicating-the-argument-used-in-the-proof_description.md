GOAL: The student names the justification for each step of the proof that multiplying one row of a square matrix by a scalar alpha multiplies its determinant by alpha.
DESCRIPTION: The statement det(B) = alpha det(A) is given, with a five-line proof by cofactor expansion along the scaled row i. Next to each line is a dropdown where the student picks the reason: (1) the first expansion of det(B), (2) why B(i|j) = A(i|j), (3) why [B]_ij = alpha [A]_ij, (4) pulling alpha out of the sum, (5) why the last sum is det(A). Five dropdowns, each with three or four text options.
STRUCTURE: Five independent parts shown together, each marked by its own tree (`prt1` to `prt5`). No part depends on another.
RANDOMIZATION: Only the order of the options in each dropdown is shuffled (`ta1` to `ta5`). The proof is fixed.
ANSWER TESTS: Each dropdown must be the right option: (1) "the definition of the determinant", (2) "all rows except for row i are the same for A and B", (3) "B was obtained by multiplying row i of A by alpha", (4) "distributivity", (5) "the definition of the determinant". 1 mark each.
FEEDBACK: No mistake gets its own message: a wrong choice scores 0. The worked solution repeats the proof with each reason in bold. Penalty 0.1 per extra try.
KEYWORDS: determinant defined by cofactor expansion along a row; minors; row scaling; distributivity, determinant, proof, row scaling, cofactor expansion, justification, distributivity, minors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
