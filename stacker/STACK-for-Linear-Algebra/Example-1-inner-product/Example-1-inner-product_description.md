GOAL: The student names the four inner product axioms and, by filling gaps in a proof, checks them for a weighted product on R^2.
DESCRIPTION: Prerequisite: four lines, each with a dropdown for the axiom's name (symmetry / additive / homogeneity / positive) and a dropdown for its right side (e.g. ⟨v,u⟩; ⟨u,w⟩+⟨v,w⟩; c⟨u,v⟩). For axiom 4 there is an algebraic box for "⟨u,u⟩ = 0 iff [u=0]". Question: for ⟨u,v⟩ = x1y1 + b·x2y2, the student fills gaps in the proof: the swapped products y_1*x_1 and b*y_2*x_2 (two algebraic boxes); a dropdown justifying the expansion in axiom 2; a dropdown for c(x1,x2) written out in axiom 3; a dropdown for what axiom 4 tests. 13 boxes in all.
STRUCTURE: Shown together. Each prerequisite line scores only if both its dropdowns are right, and the proof-gap trees are independent.
RANDOMIZATION: `bb` is drawn from 2..6, and every dropdown's options are shuffled.
ANSWER TESTS: Dropdowns: the keyed option. "u=0": algebraic equivalence. Swapped terms: CasEqual under simp:false against y_1*x_1 and bb*y_2*x_2, 0.5 each, so the exact typed order and form are required.
FEEDBACK: Mistake messages are attached to wrong axiom names, interchanged vectors and subtraction. Penalty 0.1. The worked solution goes through the four axioms for the given product.
KEYWORDS: inner product axioms: symmetry, additivity, homogeneity, positivity; weighted dot product on R^2; commutativity and distributivity of real numbers, inner product axioms, symmetry, additivity, homogeneity, positivity, weighted inner product, R2, proof, fill in the blanks

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
