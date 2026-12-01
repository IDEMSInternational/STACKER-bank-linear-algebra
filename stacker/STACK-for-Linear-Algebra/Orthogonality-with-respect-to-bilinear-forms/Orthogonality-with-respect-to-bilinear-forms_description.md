GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/Orthogonality-with-respect-to-bilinear-forms.xml (not stated)

DESCRIPTION: 5 parts: (1) 2 algebraic boxes; (2) one dropdown box; (3) 2 matrix boxes; (4) 2 matrix boxes; (5) one matrix box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1)  (answer boxes: ans_bform_xyz, ans_bform_xyzsq)
(2) 
(3)  (answer boxes: ans_ubase1, ans_ubase2)
(4)  (answer boxes: ans_uTbase1, ans_uTbase2) (may use the answer of part 3: follow-through)
(5)  (may use the answer of part 4: follow-through)

RANDOMIZATION: - c_y: one of 1, 2
- c_xy: one of 0, 1
- c_yz: integer 0..1, not c_xy
- c_xz: one of 0, 1, 2
- c_z: if c_xz=0 then rand([1, 2]) else 0
- c_x: if c_xz=0 then rand([1, 2]) else 0
- perm: random_permutation([1,2,3])
- projvec: rand_with_prohib(-2,2,[0])*b1+rand_with_prohib(-2,2,[0])*b2+rand_with_prohib(-2,2,[0])*b3

ANSWER TESTS: Part 1, box ans_bform_xyz: algebraic answer box; counts as right: any equivalent form; right answer bform_xyz
Part 1, box ans_bform_xyzsq: algebraic answer box; counts as right: exactly as written, up to order; right answer bform_xyzsq
Part 2: dropdown answer box; counts as right: the right option
Part 3, box ans_ubase1: matrix answer box; counts as right: has the property: is_same_subspace; right answer col(baseM,2) - proj(col(baseM,1), col(baseM,2), bform)
Part 3, box ans_ubase2: matrix answer box; counts as right: has the property: is_same_subspace; right answer col(baseM,3) - proj(col(baseM,1), col(baseM,3), bform)
Part 4, box ans_uTbase1: matrix answer box; counts as right: has the property: is_same_subspace; right answer col(ONB,2)
Part 4, box ans_uTbase2: matrix answer box; counts as right: has the property: is_same_subspace; right answer col(ONB,3)
Part 5: matrix answer box; counts as right: any equivalent form; right answer ev(proj(projvec, ob2, bform)+proj(projvec, ob3, bform), expand, ratsimp, simp)

FEEDBACK: Part 5: mistake `ev(bform(projvec, ans_uTbase1)*ans_uTbase1+bform(projvec, ans_uTbase2)*ans_uTbase2, ratsimp, simp)`, scores 0.5
Marking: penalty 0.1; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt
