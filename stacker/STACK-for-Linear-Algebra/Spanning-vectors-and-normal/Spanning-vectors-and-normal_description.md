GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/Spanning-vectors-and-normal.xml (not stated)

DESCRIPTION: 3 parts: (1) 3 matrix boxes; (2) one radio box; (3) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1)  (answer boxes: ans_b1, ans_b2, ans_b3)
(2) 
(3) 

RANDOMIZATION: - M: matrix([1, 0, 0],[rand(5)-2, 1, 0],[rand(5)-2,rand([-1,1]), 1]).matrix([1, rand(5)-2, rand([-1,1])],[0, 1, rand([-1,1])],[0, 0, 1])
- A: rand(matrix([4],[4],[4])) - matrix([1],[1],[1])
- ta_mcqcollinear: random_permutation([ [1, false, castext("[[lang code='it']]\\(\\vec{OA}\\) e \\(\\vec{OB}\\) sono linearmente indipendenti[[/lang]][[lang code='en,other']]\\(\\vec{OA}\\) and \\(\\vec{OB}\\) are linearly independent[[/lang]]")], [2, false, castext("[[lang code='it']]\\(\\vec{OA}\\), \\(\\vec{OB}\\) e \\(\\vec{OC}\\) sono linearmente indipendenti[[/lang]][[lang code='en,other']]\\(\\vec{OA}\\), \\(\\vec{OB}\\) and \\(\\vec{OC}\\) are linearly independent[[/lang]]")], [3, true, castext("[[lang code='it']]\\(\\vec{AB}\\) e \\(\\vec{AC}\\) sono linearmente indipendenti[[/lang]][[lang code='en,other']]\\(\\vec{AB}\\) and \\(\\vec{AC}\\) are linearly independent[[/lang]]")], [4, false, castext("[[lang code='it']]\\(\\vec{AB}\\), \\(\\vec{BC}\\) e \\(\\vec{CA}\\) <b>non</b> sono linearmente indipendenti[[/lang]][[lang code='en,other']]\\(\\vec{AB}\\), \\(\\vec{BC}\\) and \\(\\vec{CA}\\) are <b>not</b> linearly independent[[/lang]]")] ])

ANSWER TESTS: Part 1, box ans_b1: matrix answer box; counts as right: has the property: is_linindep; right answer ta_b1
Part 1, box ans_b2: matrix answer box; counts as right: has the property: is_linindep; right answer ta_b2
Part 1, box ans_b3: matrix answer box; counts as right: has the property: is_orthogonal; right answer normalize(ta_b3_pre)
Part 2: radio answer box; counts as right: the right option
Part 3: algebraic answer box; counts as right: any equivalent form; right answer plane_eqn

FEEDBACK: Marking: penalty 0
Solution and hints: worked solution shown after the attempt

ADDITIONAL LANGUAGES: en,other, it
