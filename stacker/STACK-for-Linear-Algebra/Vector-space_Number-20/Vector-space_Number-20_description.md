GOAL: The student completes a proof that a linearly dependent set S contains a vector u1 whose removal leaves span(S) unchanged.
DESCRIPTION: The proof writes u1 as a sum of alpha_i u_i over i = 2..n and takes v in span(S). The student fills three algebraic boxes with Maxima sums (sum(...,i,2,n) with indexed variables): what replaces u1, the substituted term as one sum, and the combined sum. A fourth box is a dropdown concluding that v ∈ span(S\{u1}).
STRUCTURE: Four boxes, each with its own tree, all shown at once and marked independently.
RANDOMIZATION: Only the order of the two dropdown options is shuffled. The rest is fixed.
ANSWER TESTS: The boxes are marked by AlgEquiv against `ta1` = sum(a[i]*u[i],i,2,n), `ta2` = sum(a[1]*alpha[1]*u[i],i,2,n) and `ta3` = sum(a[1]*alpha[1]+a[i]*u[i],i,2,n). The dropdown must pick the "∈" option.
FEEDBACK: There is no feedback text. The worked solution repeats the proof with the keys filled in.
KEYWORDS: linear dependence; linear combination; span; set inclusion; substituting into and regrouping sums, linear dependence, span, redundant vector, linear combination, remove a vector, spanning set, proof, fill in the blanks

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
