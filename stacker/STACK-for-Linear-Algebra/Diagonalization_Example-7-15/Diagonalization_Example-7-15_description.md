GOAL: The student shows that a 2x2 diagonal matrix is diagonalizable by taking P as the identity.
DESCRIPTION: The student is given A = diag(a, b). The student enters P (2x2 matrix), P^-1 (2x2 matrix) and P^-1 A P (2x2 matrix), then completes "A is [dropdown: diagonalizable / non-diagonalizable]".
STRUCTURE: Four boxes shown together, marked by `prt1` to `prt4`. Each is compared with a fixed key, with no follow-through.
RANDOMIZATION: `aa` is in 1..4 and `bb` in -3..1. The order of the dropdown options is shuffled.
ANSWER TESTS: P must be the identity, P^-1 the identity, and P^-1 A P equal to A (AlgEquiv on matrices). The dropdown must be "diagonalizable".
FEEDBACK: `prt2` catches `P_transpose`, defined as transpose(A) (which is A itself), with a message about taking the transpose instead of the inverse. `prt4`'s mistake node compares the choice with `ta_3`, which is a whole option list. The worked solution states that P is the identity and shows the products. Penalty 0.1.
KEYWORDS: diagonalizable matrix; P inverse A P = D; identity matrix; inverse of a matrix; matrix product, diagonalization, diagonal matrix, diagonalizable, identity matrix, inverse, similarity, P^-1 A P

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
