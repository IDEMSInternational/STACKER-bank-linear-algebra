GOAL: The student computes the vector w = -u - c v from two vectors in R^2 and gives it fully simplified.
DESCRIPTION: Given column vectors u and v in R^2 and a scalar c, the student computes w = -u - c v and enters it in one 2x1 matrix box, `ans1`. The symbols + and * are forbidden, so each entry has to be a single number.
STRUCTURE: One part, one box, one tree `prt1`.
RANDOMIZATION: Entries of u are 4 minus a random integer from 0 to 8 (so -4 to 4). Entries of v are 3 minus a random integer from 0 to 6 (so -3 to 3). c is 2 or 3.
ANSWER TESTS: The key is `ta` = -u - c v, compared with EqualComAss, so the entries must be simplified numbers.
FEEDBACK: If the answer is not in simplified form but is algebraically equal to the key, the student is told to simplify the entries fully, for 0 marks. The worked solution writes -u - c v and evaluates it. Penalty 0.1.
KEYWORDS: vector addition; scalar multiplication; negative of a vector, vector operations, linear combination, scalar multiple, column vector, R2

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
