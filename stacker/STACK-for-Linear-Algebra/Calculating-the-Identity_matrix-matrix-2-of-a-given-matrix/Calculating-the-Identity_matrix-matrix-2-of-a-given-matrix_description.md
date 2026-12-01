GOAL: Compute (I_2 - A)^2 for a given 2x2 matrix A.
DESCRIPTION: Given a random 2x2 matrix A with entries from 0 to 4, the student subtracts it from the identity, squares the result and enters (I_2 - A)^2 in a 2x2 grid. One box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: Each entry of A is a random integer from 0 to 4.
ANSWER TESTS: The matrix (I - A)(I - A); the tree uses EqualComAss, so the entries must be given as plain values (an unevaluated entry such as 2*3 or 1-4 is marked wrong), up to the order of terms.
FEEDBACK: No mistakes are recognised: a wrong answer scores 0 with no message. The worked solution shows I_2 - A and then the product.
KEYWORDS: identity matrix; matrix subtraction; matrix multiplication, identity matrix, matrix square, matrix subtraction, matrix product, 2x2 matrix, matrix arithmetic

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
