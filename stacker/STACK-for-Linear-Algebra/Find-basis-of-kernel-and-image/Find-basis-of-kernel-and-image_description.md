GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/Find-basis-of-kernel-and-image.xml (not stated)

DESCRIPTION: 12 parts: (1) one dropdown box; (2) one algebraic box; (3) one matrix box; (4) one matrix box; (5) one matrix box; (6) one algebraic box; (7) one matrix box; (8) one matrix box; (9) one matrix box; (10) one algebraic box; (11) one algebraic box; (12) one boolean box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 
(5) 
(6) 
(7) 
(8) 
(9) 
(10) 
(11)  (may use the answer of part 10: follow-through)
(12) 

RANDOMIZATION: - type: integer 1..4
- a: integer -3..3, not 0
- b: integer -3..3, not 0
- T: matrix([1,0,0],[rand([-1,1]), 1, 0], [rand([-2,-1,1,2]), rand([-1,1]), 1]).matrix([1, rand([-1,1]), rand([-1,1])],[0, 1, rand([-2,-1,1,2])], [0, 0, 1])

ANSWER TESTS: Part 1: dropdown answer box; counts as right: the right option
Part 2: algebraic answer box; counts as right: any equivalent form; right answer length(im_basis)
Part 3: matrix answer box; counts as right: any equivalent form; right answer A.T.e3
Part 4: matrix answer box; counts as right: any equivalent form; right answer A.T.e2
Part 5: matrix answer box; counts as right: any equivalent form; right answer A.T.e1
Part 6: algebraic answer box; counts as right: any equivalent form; right answer length(im_basis)
Part 7: matrix answer box; counts as right: any equivalent form; right answer T.e1
Part 8: matrix answer box; counts as right: any equivalent form; right answer T.e2
Part 9: matrix answer box; counts as right: any equivalent form; right answer T.e3
Part 10: algebraic answer box; counts as right: any equivalent form; right answer length(ker_basis)
Part 11: algebraic answer box; counts as right: any equivalent form; right answer length(ker_basis)
Part 12: boolean answer box; counts as right: the right option

FEEDBACK: Marking: penalty 0.1; follow-through
Solution and hints: worked solution shown after the attempt
