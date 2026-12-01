GOAL: Compute (I_2 - A)^2 for a given 2x2 matrix A.
DESCRIPTION: Given a random 2x2 matrix A with entries from 0 to 4, the student enters (I_2 - A)^2. Unlike the other version, the answer goes in a single algebraic box, so the student must type the matrix in Maxima syntax, matrix([a,b],[c,d]); the question does not say so. One box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: Each entry of A is a random integer from 0 to 4.
ANSWER TESTS: The matrix (I - A)(I - A), by algebraic equivalence (unsimplified entries accepted).
FEEDBACK: No mistakes are recognised; a wrong answer scores 0 with no message. The worked solution shows I_2 - A and the product. Penalty 0.
KEYWORDS: identity matrix; matrix subtraction; matrix multiplication, identity matrix, matrix square, matrix subtraction, matrix product, 2x2 matrix, matrix arithmetic

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
