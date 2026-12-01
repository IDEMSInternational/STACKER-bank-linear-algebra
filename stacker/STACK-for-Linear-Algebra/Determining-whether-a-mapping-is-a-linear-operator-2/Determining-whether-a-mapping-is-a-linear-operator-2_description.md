GOAL: The student shows that a map of R2 is not linear by evaluating it at the zero vector and finding a nonzero result.
DESCRIPTION: The student is given T(x, y) = (f(x), g(y)), where each component is drawn from e^x, a e^x, cos x, a x + b, or a x^2 + b x + c (and the same forms in y). The student computes T(0) (a 2x1 matrix box), then completes "Therefore T [dropdown] a linear operator" with "is not", "is" or "both is and is not".
STRUCTURE: Two boxes shown together, marked by `prt1` and `prt2`. The dropdown is marked independently of the computed value.
RANDOMIZATION: `a`, `b` and `c` are in 1..4. `fx` and `fy` are drawn from the five forms. The dropdown order is shuffled. Every form gives a nonzero value at 0, so the right choice is always "is not".
ANSWER TESTS: T(0) must equal `ta1`, the formulas with x = 0 and y = 0 substituted (AlgEquiv). The dropdown must be "is not".
FEEDBACK: In `prt1`, entering the formulas themselves, unevaluated, scores 0 with a hint to substitute x and y. The worked solution shows T(0) and concludes that T is not linear. Penalty 0.1.
KEYWORDS: linear operator; a linear map sends zero to zero; evaluating a function at a point, linear operator, linearity test, zero vector, T(0), not linear, mapping R2 to R2, counterexample

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
