# Metadata — top/STACK-for-Linear-Algebra/Finding-the-vector-equation-of-a-line-passing-through-given-points.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Linear Algebra", a Moodle XML export of 2026-11-27.
- **Title:** Finding the vector equation of a line passing through given points
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the test case types `vect_rb` instead of `v1`
- **Why:** it expected prt1-2-T, the node that matches vect_rb; `v1` is a column vector, not an answer, so the test failed on every variant
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: passes, with warnings.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
