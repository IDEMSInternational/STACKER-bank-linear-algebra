GOAL: The student gets a line's direction from two Cartesian equations, uses it as the normal of a plane through a point, and finds a point's distance from that plane (English and Italian).
DESCRIPTION: A point Q and a line r given by two Cartesian equations. (a) The direction vector of r (3x1 box) and the Cartesian equation of H through Q orthogonal to r (algebraic box). (b) The distance from a point P to H, in exact form (algebraic box).
STRUCTURE: Everything is shown at once. The equation and the distance were meant to follow through from the student's direction.
RANDOMIZATION: `n` has x and z entries in -1..2 and y entry in 1..4, so it is never zero. `Q` and `P` have entries -1..2.
ANSWER TESTS: Direction: any non-zero multiple of n (rank test). Equation: algebraically equivalent to `plane_eqn`, or 0.5 if it matches the plane through Q with the student's normal. Distance: `dist_PH`, any equivalent exact form, with an intended 0.5 follow-through.
FEEDBACK: Follow-through messages for the equation and the distance. Penalty 0. The worked solution takes the cross product of the two equations' coefficient vectors, fixes d by substituting Q, and projects QP onto n.
KEYWORDS: line as intersection of two planes; cross product; normal vector; Cartesian plane equation; orthogonal projection; distance from a point to a plane, normal vector, plane perpendicular to a line, cross product, point to plane distance, projection, Cartesian equation, 3D geometry

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
