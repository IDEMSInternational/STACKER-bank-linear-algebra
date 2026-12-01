GOAL: The student decides whether the span of two given vectors in R^3 is a line or a plane.
DESCRIPTION: The student is given two column vectors in R^3 and chooses, with radio buttons, what their span is: a line, a plane, a point, two planes, two lines, or two points.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: v1 has integer entries from -10 to 10. n is an integer from -5 to 5, not 0 or ±1. With `m` = 0, v2 = n v1, so the span is a line; with `m` = 1, 1 to 10 is subtracted from v2's second entry, so the span is meant to be a plane. The six options are shuffled.
ANSWER TESTS: The option for a line when `m` = 0, for a plane when `m` = 1. Penalty 0.1 a try.
FEEDBACK: Right or wrong only. A general worked solution explains that multiples give a line and independent vectors a plane, without saying which case applies.
KEYWORDS: span; linear dependence; scalar multiples; lines and planes through the origin, span, line, plane, R^3, linear dependence, scalar multiple, vectors

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
