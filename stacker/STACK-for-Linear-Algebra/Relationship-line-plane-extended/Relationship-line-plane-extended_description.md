GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/Relationship-line-plane-extended.xml (not stated)

DESCRIPTION: 4 parts: (1) 2 algebraic boxes; (2) one radio box; (3) one matrix box; (4) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1)  (answer boxes: ans_line_eqn1, ans_line_eqn2)
(2) 
(3) 
(4) 

RANDOMIZATION: - M: matrix([1, 0, 0],[rand(7)-3, 1, 0],[rand(7)-3,rand(7)-3, 1]).matrix([1, rand(7)-3, rand(7)-3],[0, 1, rand(7)-3],[0, 0, 1])
- k_lin: rand_with_prohib(-2, 2, [0])*k1 + rand_with_prohib(-2, 2, [0])*k2
- P: rand(matrix([4],[4],[4])) - matrix([1],[1],[1])
- case_n: one of 2, 3
- ta_mcqrelation: random_permutation([ [1, is(case_n=1), castext("[[lang code='it']]La retta \\(r\\) è contenuta nel piano \\(p\\)[[/lang]][[lang code='en,other']]The line \\(r\\) is contained in the plane \\(p\\)[[/lang]]")], [2, is(case_n=2), castext("[[lang code='it']]La retta \\(r\\) è parallela al e non contenuta nel piano \\(p\\)[[/lang]][[lang code='en,other']]The line \\(r\\) is parallel to and not contained in \\(p\\)[[/lang]]")], [3, is(case_n=3), castext("[[lang code='it']]La retta \\(r\\) interseca \\(p\\) in un unico punto[[/lang]][[lang code='en,other']]The line \\(r\\) intersects \\(p\\) in a unique point[[/lang]]")] ])

ANSWER TESTS: Part 1, box ans_line_eqn1: algebraic answer box; counts as right: has the property: p1_good; right answer line_eqn1
Part 1, box ans_line_eqn2: algebraic answer box; counts as right: has the property: p1_good; right answer line_eqn2
Part 2: radio answer box; counts as right: the right option
Part 3: matrix answer box; counts as right: has the property: correct_number_params; right answer P+t*k1
Part 4: algebraic answer box; counts as right: any equivalent form; right answer plane_eqn

FEEDBACK: Marking: penalty 0
Solution and hints: worked solution shown after the attempt

ADDITIONAL LANGUAGES: en,other, it
