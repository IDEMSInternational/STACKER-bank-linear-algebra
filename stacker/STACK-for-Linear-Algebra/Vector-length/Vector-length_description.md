GOAL: The student finds the exact Euclidean length of a vector in R^3 with integer components.
DESCRIPTION: The student is shown a vector [a, b, c] with integer components and types its length in exact form in one algebraic box. A hint says a square root is typed as sqrt(x).
STRUCTURE: One part, one box. The tree shown under the box is named `ans1`. A second tree, `Result`, does the same check, but its feedback is not placed anywhere in the text.
RANDOMIZATION: `a`, `b` and `c` are each an integer from -10 to 10.
ANSWER TESTS: The answer is `ta` = sqrt(v . v), simplified (for example 5*sqrt(2)). Any algebraically equivalent exact form is accepted, so an unsimplified surd such as sqrt(50) also scores. Floats are forbidden.
FEEDBACK: No mistakes are recognised and there is no custom feedback. The worked solution squares the components, adds them, and takes the root.
KEYWORDS: norm of a vector; dot product; square roots in exact (surd) form, vector length, norm, magnitude, Euclidean norm, square root, exact form, R3

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
