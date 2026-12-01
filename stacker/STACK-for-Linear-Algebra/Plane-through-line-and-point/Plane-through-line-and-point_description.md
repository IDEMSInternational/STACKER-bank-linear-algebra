GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/Plane-through-line-and-point.xml (not stated)

DESCRIPTION: 2 parts: (1) one matrix box; (2) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2)  (may use the answer of part 1: follow-through)

RANDOMIZATION: - M: matrix([1, 0, 0],[rand(7)-3, 1, 0],[rand(7)-3,rand([-1,1]), 1]).matrix([1, rand(7)-3, rand([-1,1])],[0, 1, rand([-1,1])],[0, 0, 1])
- P: rand(matrix([4],[4],[4])) - matrix([1],[1],[1])

ANSWER TESTS: Part 1: matrix answer box; counts as right: has the property: correct_n_vars; right answer plane_param
Part 2: algebraic answer box; counts as right: any equivalent form; right answer plane_eqn

FEEDBACK: Part 2: mistake `sans_plane_eqn`, scores 0.5
Marking: penalty 0; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt

ADDITIONAL LANGUAGES: en,other, it
