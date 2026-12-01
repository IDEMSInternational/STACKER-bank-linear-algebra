GOAL: The student finds the cosine of the angle between two 2x2 matrices under the standard inner product, via the inner product and both norms.
DESCRIPTION: u and v in M22 are shown. Four algebraic boxes: ⟨u,v⟩, ||u||, ||v|| and cos θ, all in exact form.
STRUCTURE: Shown together. Only cos θ was meant to follow through from the earlier boxes.
RANDOMIZATION: `M1` = rand(matrix([1,2],[3,4])), so its entries are 0, 0..1, 0..2 and 0..3. `M2` has first entry −5..−3 and other entries 0..2.
ANSWER TESTS: Each box is checked by algebraic equivalence to `uv`, `ta_u`, `ta_v` and `ta` (exact forms with square roots).
FEEDBACK: ⟨u,v⟩ with the products subtracted instead of added gets 0 with a hint. A norm given without the square root gets 0 with a hint. For cos θ there is an intended 0.5 follow-through. Penalty 0.1. The worked solution lists the entries and computes each quantity.
KEYWORDS: standard inner product on 2x2 matrices; norm induced by an inner product; cosine of the angle formula; exact square roots, angle between matrices, cosine, inner product, norm, M22, 2x2 matrices, inner product space

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
