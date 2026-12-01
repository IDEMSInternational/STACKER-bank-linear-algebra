GOAL: The student decides which inclusions between S, T, S + T and S ∩ T hold for every pair of subspaces.
DESCRIPTION: S and T are subspaces of a vector space V. The student ticks every statement true for all S and T among five: S ⊆ S+T, S ∩ T ⊆ T, S ∩ T ⊆ S+T (true), and S+T ⊆ S ∩ T, S ⊆ S ∩ T (false). One checkbox input, `ans1`.
STRUCTURE: One part; the tree `Result` checks each of the five options in turn.
RANDOMIZATION: Only the display order of the five statements is shuffled.
ANSWER TESTS: Each statement handled correctly (true ones ticked, false ones left unticked) adds 0.2, so partial credit runs from 0 to 1.
FEEDBACK: No per-option messages. The worked solution explains why S and T always sit inside S + T, why S ∩ T sits inside both, and why the reverse inclusions fail in general (for instance S + T ⊆ S ∩ T only when S = T). Penalty 0.
KEYWORDS: subspaces, sum of subspaces, intersection of subspaces, set inclusion, subspace, sum, intersection, inclusion, vector space, always true, multiple select

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
