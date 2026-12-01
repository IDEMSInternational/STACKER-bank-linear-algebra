GOAL: The student reads off a plane's direction space from its Cartesian equation and decides whether a line lies in the plane, is parallel to it, or meets it once (English and Italian).
DESCRIPTION: A line r in parametric form and a plane K by a Cartesian equation. (a) Two linearly independent vectors spanning K's direction space (two 3x1 boxes). (b) A radio: r is contained in K / parallel and not contained / intersects K in a unique point.
STRUCTURE: Two independent parts, shown together.
RANDOMIZATION: `L` and `U` are unit triangular with entries -3..3, giving independent k1, k2, k3. `P` has entries -1..2. `case_n` (1..3) picks a line contained in K, parallel to it, or crossing it, and the options are shuffled.
ANSWER TESTS: Vectors: independent and spanning span(k1,k2) (any pair). Radio: the keyed option.
FEEDBACK: "not linearly independent", "do not span the giacitura of K". Penalty 0. The worked solution tests det(v,w1,w2) and, when it is zero, substitutes a point of r into K's equation.
KEYWORDS: Cartesian and parametric planes; direction space of a plane; linear independence via a determinant; testing a point in an equation, line and plane, relative position, parallel line, intersection point, line contained in plane, spanning vectors, determinant, affine space

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
