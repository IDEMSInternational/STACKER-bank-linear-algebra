GOAL: (the authors' description, for now) This question involves a matrix \(A\) and explores properties related to its null space and row reduction echelon form. It includes finding the set \(S\) that spans the null space of matrix \(A\), solving linear equations, deducing a set \(S\) based on the solutions, computing matrix-vector multiplication, and determining if a vector belongs to the null space. By completing the missing entries and calculations, we aim to analyze these concepts in the given matrix context.
Source: linear-algebra/top/STACK-for-Linear-Algebra/Determining-whether-a-matrix-is-a-linear-operator.xml (not stated)

DESCRIPTION: 10 parts: (1) one matrix box; (2) 2 algebraic boxes; (3) one algebraic box; (4) one algebraic box; (5) one matrix box; (6) one matrix box; (7) one matrix box; (8) one matrix box; (9) one matrix box; (10) one boolean box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2)  (answer boxes: ans10, ans11)
(3) 
(4) 
(5) 
(6) 
(7) 
(8) 
(9) 
(10) 

RANDOMIZATION: - rref: matrix([1, 0, rand(5)+1, rand(5)+1], [0, 1, rand(5)+1, rand(5)+1], [0,0,0,0])
- A1: (rand(5)+1)*row(rref, 1)-(rand(3)+1)*row(rref, 2)
- A3: (rand(3)+1)*row(rref, 1)
- A2: (rand(5)+1)*A3-(rand(3)+1)*A1
- a: integer 0..4
- b: integer 0..2

ANSWER TESTS: Part 1: matrix answer box; counts as right: any equivalent form; right answer rref
Part 2, box ans10: algebraic answer box; counts as right: any equivalent form; right answer rand(5)
Part 2, box ans11: algebraic answer box; counts as right: any equivalent form; right answer rand(3)
Part 3: algebraic answer box; counts as right: any equivalent form; right answer aa
Part 4: algebraic answer box; counts as right: any equivalent form; right answer bb
Part 5: matrix answer box; counts as right: any equivalent form; right answer matrix([-rref[1,3]],[-rref[2,3]],[1],[0])
Part 6: matrix answer box; counts as right: any equivalent form; right answer matrix([-rref[1,4]],[-rref[2,4]],[0],[1])
Part 7: matrix answer box; counts as right: any equivalent form; right answer matrix([-rref[1,3]],[-rref[2,3]],[1],[0])
Part 8: matrix answer box; counts as right: any equivalent form; right answer matrix([-rref[1,4]],[-rref[2,4]],[0],[1])
Part 9: matrix answer box; counts as right: any equivalent form; right answer rref.Z
Part 10: boolean answer box; counts as right: the right option

FEEDBACK: Part 1: mistake `0*matrix([w],[x],[y],[z])`, scores 0
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
