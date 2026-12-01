GOAL: The student chooses the coefficients b and c of a second linear equation so that a 2x2 system has no solution, infinitely many solutions, or exactly one.
DESCRIPTION: The student is given r x + s y = t and 2r x + b y = c, and enters values of b and c three times: once giving no solutions, once infinitely many, once exactly one. Six boxes take numbers.
STRUCTURE: Three parts shown together, all marked by the single tree `prt1`.
RANDOMIZATION: r, s and t are integers from 1 to 5. The model value of c for "no solution" is 2t plus 1 to 3.
ANSWER TESTS: Part 1 (0.4): the system has no solution (linsolve returns nothing), so b = 2s and any c other than 2t. Part 2 (0.3): the second equation is equivalent to the first, so b = 2s and c = 2t. Part 3 (0.3): the second equation is not equivalent to the first and the system has a solution for both x and y. Any values with these properties count. Penalty 0.1 a try.
FEEDBACK: No messages: the student sees only the score. A worked solution explains each case with example values.
KEYWORDS: 2x2 linear systems; parallel and coincident lines; consistency; unique solution, linear system, no solution, infinitely many solutions, unique solution, parameters, consistency, two equations

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
