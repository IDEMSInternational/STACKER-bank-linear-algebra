GOAL: The student chooses a third vector w in R^3 so that it and two given vectors u and v form a linearly independent set.
DESCRIPTION: The student is given column vectors u and v and enters any w (a 3x1 matrix box) making {u, v, w} independent.
STRUCTURE: A single part, marked by the tree `Result`.
RANDOMIZATION: u = (1..9, -9..9, -9..9); v = (0, -9..9, -9..9). The model answer is w = u + v + (0,0,1).
ANSWER TESTS: Property marking: the student's w replaces the third row of a matrix with rows u and v, and full marks need rank 3. Any valid w counts. No penalty.
FEEDBACK: When the rank is below 3, the student is shown the matrix and told the vectors are not independent. A worked solution explains the rank argument with the model w.
KEYWORDS: linear independence; rank of a matrix; span, linear independence, independent set, third vector, rank, R^3, span

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
