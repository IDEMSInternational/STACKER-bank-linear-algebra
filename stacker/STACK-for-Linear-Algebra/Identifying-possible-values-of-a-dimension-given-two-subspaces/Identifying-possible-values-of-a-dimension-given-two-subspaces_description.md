GOAL: The student selects which numbers can be the dimension of the sum of two subspaces of known dimensions in R^n.
DESCRIPTION: The student is told that S and T are subspaces of R^n of dimensions d and d+1, and ticks every possible value of dim(S+T) from five checkboxes: d, d+1, n, n+1 and n+2.
STRUCTURE: A single part, marked by the tree `Result`, one node for each option.
RANDOMIZATION: d (`dim_s`) is an integer from 2 to 801; T has dimension d+1 and n = 2d. The options are shuffled.
ANSWER TESTS: The right selection is d+1 and n. Each option ticked or left correctly is worth 0.2. No penalty.
FEEDBACK: Ticking d, n+1 or n+2 shows the bounds max(dim S, dim T) <= dim(S+T) <= n. A worked solution explains the two bounds.
KEYWORDS: subspaces; dimension; sum of subspaces; bounds max(dim S, dim T) <= dim(S+T) <= n, dimension, sum of subspaces, subspace, R^n, possible values, dimension bounds

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
