GOAL: The student writes a vector equation of the plane through three given points in R^3.
DESCRIPTION: Points P, Q, R in R^3 are given. The student fills in {point + s·(direction 1) + t·(direction 2)}: three 3x1 matrix boxes.
STRUCTURE: One part. All three boxes are marked together by one tree, each quarter of the marks building on the last.
RANDOMIZATION: P = (1 or 2, 0, 0), Q = (0..2, 1..2, 0) and R = (0, 0, 1 or 2). The three points are never collinear.
ANSWER TESTS: Any valid answer is accepted, using the normal n = u × v. 0.25 if the point satisfies n·x = n·P, 0.25 for each direction vector perpendicular to n, and 0.25 if the two directions are not parallel (checked by the Cauchy–Schwarz equality).
FEEDBACK: Messages for a point not in the plane, a direction not parallel to the plane, and parallel direction vectors. Parallel directions lose the last quarter. The worked solution builds u and v from P - Q and P - R and writes the equation with P. Penalty 0.1.
KEYWORDS: vectors between points; vector (parametric) equation of a plane; normal vector from a cross product; dot product; parallel vectors, plane, vector equation, parametric form, three points, direction vectors, normal vector, cross product

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
