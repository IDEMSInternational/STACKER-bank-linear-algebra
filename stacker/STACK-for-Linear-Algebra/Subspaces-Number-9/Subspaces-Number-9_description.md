GOAL: The student completes a subspace proof for a line through the origin in R^3 with zero middle entry, then recognises that a shifted version is not a vector space.
DESCRIPTION: W = {(c3·t, 0, c2·t) : t real}. The student:
a) gives the t that yields the zero vector (numerical box) and that vector (3x1 matrix box);
b) enters the sum of two members, first expanded and then factored (two 3x1 matrix boxes, in t_1 and t_2);
c) enters α times a member (3x1 matrix box, α typed as alpha).
Then, for U = {(c3·t, c1, c2·t)}, they answer YES or NO to "is this a vector space?" and tick which properties fail (checkboxes a, b, c).
STRUCTURE: Seven boxes shown together, each with its own tree, marked independently.
RANDOMIZATION: `coeff_3` is 2 to 6, `coeff_2` is -5 or -4, and `coeff_1` is 1 to 6. The dropdown and checkbox orders are shuffled.
ANSWER TESTS:
- t must be 0, and the vector must be (0, 0, 0).
- The expanded sum must equal (c3·t_1 + c3·t_2, 0, c2·t_1 + c2·t_2) up to commutativity and associativity, so it must not be factored.
- The factored sum must equal (c3·(t_1+t_2), 0, c2·(t_1+t_2)) in that form.
- The scalar multiple can be any equivalent form.
- The YES/NO answer must be NO, and all three properties must be ticked (all three do fail for U, since c1 ≠ 0).
FEEDBACK:
- t = 3 gets the hint "0".
- (3, 0, 2) gets the hint "matrix([0],[0],[0]);", printed as raw code.
- An expanded sum check calls `subspaces`, which is never defined.
- An unfactored form c3·t_1 + t_2 and swapped coefficients in the scalar multiple get hints that show the answer.
- The YES/NO and checkbox trees compare with whole option lists.
All score 0. The worked solution goes through each step and says that all three properties fail for U.
KEYWORDS: subspace test; zero vector; closure under addition and scalar multiplication; factoring out a common parameter; parametric description of a set, subspace, R3, line through origin, parametric set, closure, zero vector, not a subspace, proof, fill in the blanks

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
