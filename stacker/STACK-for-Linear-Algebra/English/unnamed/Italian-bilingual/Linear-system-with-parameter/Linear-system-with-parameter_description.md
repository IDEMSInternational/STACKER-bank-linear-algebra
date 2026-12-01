GOAL: (none)
Source: linear-algebra/top/STACK-for-Linear-Algebra/English/unnamed/Italian-bilingual/Linear-system-with-parameter.xml (not stated)

DESCRIPTION: 11 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box; (4) one algebraic box; (5) one algebraic box; (6) one matrix box; (7) one matrix box; (8) one matrix box; (9) one dropdown box; (10) one dropdown box; (11) one dropdown box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4)  (may use the answer of part 1: follow-through)
(5)  (may use the answer of part 4: follow-through)
(6) 
(7) 
(8) 
(9) 
(10) 
(11) 

RANDOMIZATION: - aa: integer -2..2
- bb: integer -2..2, not aa
- ccc: integer 2..4
- dd: integer -4..4
- sysmat: expand(transpose(addcol(transpose(row(REF, 1)), transpose(rand([-k, 1, -1, aa])*row(REF, 1)+row(REF, 2)), transpose((rand(4)+1)*row(REF, 1)+row(REF, 3)))))

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer 1
Part 2: algebraic answer box; counts as right: any equivalent form; right answer EMPTYANSWER
Part 3: algebraic answer box; counts as right: any equivalent form; right answer 0
Part 4: algebraic answer box; counts as right: any equivalent form; right answer aa
Part 5: algebraic answer box; counts as right: any equivalent form; right answer bb
Part 6: matrix answer box; counts as right: any equivalent form; right answer subst(k=aa, ta_sol1k)
Part 7: matrix answer box; counts as right: any equivalent form; right answer matrix([null],[null],[null])
Part 8: matrix answer box; counts as right: any equivalent form; right answer matrix([dd-1-1/(k-bb)],[1/ccc],[1/(k-bb)])
Part 9: dropdown answer box; counts as right: the right option
Part 10: dropdown answer box; counts as right: the right option
Part 11: dropdown answer box; counts as right: the right option

FEEDBACK: Part 1: mistake `ans_k1 = bb`, scores 0
Part 2: mistake `ans_k2 = aa`, scores 0; mistake `ans_k2 = bb`, scores 0
Part 4: mistake `bb`, scores 0
Part 5: mistake `aa`, scores 0; mistake `bb`, scores 0
Part 6: mistake `ans_k1 = bb`, scores 0
Part 7: mistake `ans_k2 = aa`, scores 0; mistake `ans_k2 = bb`, scores 0
Marking: penalty 0.1; follow-through
Solution and hints: worked solution shown after the attempt

ADDITIONAL LANGUAGES: en,other, it
