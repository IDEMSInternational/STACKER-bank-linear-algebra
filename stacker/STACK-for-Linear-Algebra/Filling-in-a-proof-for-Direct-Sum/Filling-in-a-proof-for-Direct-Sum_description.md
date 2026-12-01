GOAL: The student completes a proof that R^3 is the sum of the subspaces U = {(a,b,0)} and W = {(0,c,d)}, but not their direct sum.
DESCRIPTION: U and W are given as sets of column vectors. The student splits a general vector (x,y,z) as a sum of a vector in U and a vector in W, typing two 3×1 column vectors in matrix boxes. Then the student types what V equals in an algebraic box (U+W). The final step, that U ∩ W = {(0,k,0)} ≠ {0}, so the sum is not direct, is already given in the text.
STRUCTURE: Two parts shown together: the decomposition (two matrix boxes marked together by `prt1`) and the name of the sum (`prt3`). Neither is marked from the other.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1`: any pair of vectors is accepted that sums to (x,y,z), with the first vector's third entry 0 and the second vector's first entry 0; the teacher's answer is (x,0,0) + (0,y,z). `prt3`: U+W, by algebraic equivalence, so W+U also counts.
FEEDBACK: `prt1` says when the vectors do not sum to (x,y,z), when the first vector is not in U, or when the second is not in W, each scoring 0. `prt3` has a node meant to catch the lowercase answer u+w with a message about capital letters, scoring 0. Penalty 0.1. A worked solution shows the completed proof.
KEYWORDS: sum of subspaces; direct sum; intersection of subspaces; vectors of R^3, direct sum, sum of subspaces, intersection, subspaces of R3, decomposition of a vector, proof, fill in the blanks

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
