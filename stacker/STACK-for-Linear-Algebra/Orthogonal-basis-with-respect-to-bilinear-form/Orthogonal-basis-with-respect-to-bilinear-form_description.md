GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/Orthogonal-basis-with-respect-to-bilinear-form.xml (not stated)

DESCRIPTION: 3 parts: (1) 2 algebraic boxes; (2) one dropdown box; (3) 3 matrix boxes. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1)  (answer boxes: ans_bform_xyz, ans_bform_xyzsq)
(2) 
(3)  (answer boxes: ans_uTbase1, ans_uTbase2, ans_uTbase3)

RANDOMIZATION: - c_y: one of 1, 2
- c_xy: one of 0, 1
- c_yz: integer 0..1, not c_xy
- c_xz: one of 0, 1, 2
- c_z: if c_xz=0 then rand([1, 2]) else 0
- c_x: if c_xz=0 then rand([1, 2]) else 0

ANSWER TESTS: Part 1, box ans_bform_xyz: algebraic answer box; counts as right: any equivalent form; right answer bform_xyz
Part 1, box ans_bform_xyzsq: algebraic answer box; counts as right: exactly as written, up to order; right answer bform_xyzsq
Part 2: dropdown answer box; counts as right: the right option
Part 3, box ans_uTbase1: matrix answer box; counts as right: has the property: is_lin_independent; right answer col(ONB,1)
Part 3, box ans_uTbase2: matrix answer box; counts as right: has the property: is_lin_independent; right answer col(ONB,2)
Part 3, box ans_uTbase3: matrix answer box; counts as right: has the property: is_lin_independent; right answer col(ONB,3)

FEEDBACK: Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
