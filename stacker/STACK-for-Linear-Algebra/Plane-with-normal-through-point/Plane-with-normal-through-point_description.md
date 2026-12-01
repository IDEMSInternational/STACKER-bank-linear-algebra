GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/Plane-with-normal-through-point.xml (not stated)

DESCRIPTION: 2 parts: (1) 2 boxes (matrix, algebraic); (2) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1)  (answer boxes: ans1, ans2)
(2)  (may use the answer of part 1: follow-through)

RANDOMIZATION: - n: rand(matrix([4],[4],[4])) - matrix([1],[-1],[1])
- Q: rand(matrix([4],[4],[4])) - matrix([1],[1],[1])
- P: rand(matrix([4],[4],[4])) - matrix([1],[1],[1])

ANSWER TESTS: Part 1, box ans1: matrix answer box; counts as right: has the property: is_correct; right answer n
Part 1, box ans2: algebraic answer box; counts as right: any equivalent form; right answer plane_eqn
Part 2: algebraic answer box; counts as right: any equivalent form; right answer dist_PH

FEEDBACK: Part 1: box ans2: mistake `plane_vec_to_cartesian(Q, v1s, v2s, varvec)`, scores 0.5
Part 2: mistake `sqrt(pn_proj.pn_proj)`, scores 0.5
Marking: penalty 0; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt

ADDITIONAL LANGUAGES: en,other, it
