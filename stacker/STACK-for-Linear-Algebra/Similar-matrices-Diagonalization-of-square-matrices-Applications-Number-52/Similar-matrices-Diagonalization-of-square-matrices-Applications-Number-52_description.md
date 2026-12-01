GOAL: The student completes the determinant argument showing that similar matrices have the same characteristic polynomial and hence the same eigenvalues.
DESCRIPTION: The statement is "if A and B are similar n×n matrices, they have the same eigenvalues". The proof starts from B = P^(-1)AP and det(B - λI) = det(P^(-1)AP - λI). The student types symbolic matrix expressions, using "." for matrix multiplication, into six algebraic boxes:
- the expression after factoring P^(-1) out on the left, P^(-1)(AP - λPI);
- after also factoring P out on the right, P^(-1)(A - λI)P;
- the three factors det(P^(-1)), det(A - λI) and det(P);
- the simplified result A - λI.
STRUCTURE: Six boxes shown together, each with its own tree, all marked independently, even though each step builds on the one before.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Each box is compared by algebraic equivalence, with simplification off in the question variables. `ans1` is P^(-1).(A.P - lambda*P.I), and `prt1` also accepts six reorderings of the λPI term, such as lambda*I.P, lambda*P and P.(lambda*I). `ans2` is P^(-1).(A - lambda*I).P, `ans3` is P^(-1), `ans4` and `ans6` are A - lambda*I, and `ans5` is P.
FEEDBACK: Right or wrong only. The worked solution writes out the five-line chain of equalities.
KEYWORDS: similar matrices, characteristic polynomial, determinant of a product, matrix inverse, eigenvalues, similar matrices, same eigenvalues, characteristic polynomial, determinant, proof, invertible matrix

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
