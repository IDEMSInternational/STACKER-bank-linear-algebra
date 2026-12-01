GOAL: The student decides whether a given 2x2 matrix has trace zero, then completes a proof that the trace-zero 2x2 matrices form a subspace W.
DESCRIPTION: The question has two parts.
- Part A: decide true or false whether the matrix `aa` is in W.
- Part B: a fill-in-the-blanks proof. The student types the trace conditions a+d=0 and e+h=0 (algebraic equations), the sum of two general matrices (2x2 matrix box), the scalar multiple alpha times [[a,b],[c,d]] (2x2 matrix box), and the condition alpha*a+alpha*d=0.
A hint says alpha is typed as alpha.
STRUCTURE: Six boxes, each with its own tree (`prt1`-`prt6`), all shown at once and marked independently.
RANDOMIZATION: `a1` is 0..3, `d1` is -3..0, and `b1`, `c1` are -5..5. The matrix has trace zero about one time in four. The proof part is fixed.
ANSWER TESTS: Part A is the boolean `ta1`. The equations are marked by AlgEquiv, so equivalent forms such as d = -a are accepted. The matrices must be algebraically equivalent to matrix([a+e,b+f],[c+g,d+h]) and matrix([alpha*a,alpha*b],[alpha*c,alpha*d]).
FEEDBACK: `prt3` has a "wrong diagonals" message and `prt5` has an "added the scalar instead of multiplying" message, both scoring 0. The worked solution lists the three subspace conditions and fills in every step.
KEYWORDS: trace of a matrix; subspace test; matrix addition; scalar multiplication of matrices, trace, trace zero, 2x2 matrices, subspace, closure, matrix addition, scalar multiplication, proof

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
