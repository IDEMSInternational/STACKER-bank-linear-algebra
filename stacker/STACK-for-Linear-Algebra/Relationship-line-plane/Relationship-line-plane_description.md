GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/Relationship-line-plane.xml (not stated)

DESCRIPTION: 2 parts: (1) one radio box; (2) 2 matrix boxes. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2)  (answer boxes: ans_w1, ans_w2)

RANDOMIZATION: - L: matrix([1, 0, 0],[rand(7)-3, 1, 0],[rand(7)-3,rand(7)-3, 1])
- U: matrix([1, rand(7)-3, rand(7)-3],[0, 1, rand(7)-3],[0, 0, 1])
- k_lin: rand_with_prohib(-2, 2, [0])*k1 + rand_with_prohib(-2, 2, [0])*k2
- P: rand(matrix([4],[4],[4])) - matrix([1],[1],[1])
- case_n: integer 1..3
- ta_final: random_permutation([ [1, is(case_n=1), castext("[[lang code='it']]La retta \\(r\\) è contenuta nel piano \\(K\\)[[/lang]][[lang code='en,other']]The line \\(r\\) is contained in the plane \\(K\\)[[/lang]]")], [2, is(case_n=2), castext("[[lang code='it']]La retta \\(r\\) è parallela al e non contenuta nel piano \\(K\\)[[/lang]][[lang code='en,other']]The line \\(r\\) is parallel to and not contained in \\(K\\)[[/lang]]")], [3, is(case_n=3), castext("[[lang code='it']]La retta \\(r\\) interseca \\(K\\) in un unico punto[[/lang]][[lang code='en,other']]The line \\(r\\) intersects \\(K\\) in a unique point[[/lang]]")] ])

ANSWER TESTS: Part 1: radio answer box; counts as right: the right option
Part 2, box ans_w1: matrix answer box; counts as right: has the property: is_independent; right answer k1
Part 2, box ans_w2: matrix answer box; counts as right: has the property: is_independent; right answer k2

FEEDBACK: Marking: penalty 0
Solution and hints: worked solution shown after the attempt

ADDITIONAL LANGUAGES: en,other, it
