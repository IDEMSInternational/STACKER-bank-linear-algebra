GOAL: The student writes a vector of R2 in a given basis and uses linearity to compute its image from the images of the basis vectors.
DESCRIPTION: The student is given a basis β = {β1, β2} of R2, the images T(β1) and T(β2) under a linear operator T, and a vector w. The text walks through the method. The student enters the coordinates c1 and c2 with c1 β1 + c2 β2 = w (two algebraic boxes), then T(w) = c1 T(β1) + c2 T(β2) (a 2x1 matrix box).
STRUCTURE: Three boxes shown together, marked by `prt1`, `prt2` and `prt3`. The last box is marked against the true image, not against the student's c1 and c2.
RANDOMIZATION: `beta` is a random invertible 2x2 integer matrix (redrawn while singular), whose columns are β1 and β2. `T` is a random 2x2 integer matrix. `c_1` is in 1..3 and `c_2` = `c_1` + 1..5, so c2 > c1 and a swap can be detected.
ANSWER TESTS: c1 and c2 must equal `ta1` and `ta2` (AlgEquiv). T(w) must equal `soln` = T.w (AlgEquiv on the matrix).
FEEDBACK: In `prt1` and `prt2`, c1 and c2 entered the wrong way round score 0 with a "swapped" message. In `prt3`, `beta1+beta2` gets 0 with "forgot to multiply by the scalars", and `c_2*beta1+c_1*beta2` gets 0.5 with "swapped the scalars". The worked solution repeats the method with the numbers filled in. Penalty 0.1.
KEYWORDS: basis of R2; coordinates in a basis; solving a 2x2 linear system; linear operator; linearity: T of a combination is the combination of the images, linear operator, linear transformation, basis, coordinates, linear combination, image of a vector, linearity, R2

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
