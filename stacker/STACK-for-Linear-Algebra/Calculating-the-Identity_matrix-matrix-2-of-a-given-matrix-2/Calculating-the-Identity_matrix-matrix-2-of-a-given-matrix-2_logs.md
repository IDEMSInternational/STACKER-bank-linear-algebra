# Metadata — top/STACK-for-Linear-Algebra/Calculating-the-Identity_matrix-matrix-2-of-a-given-matrix-2.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Linear Algebra", a Moodle XML export of 2026-11-27.
- **Title:** Calculating the (Identity_matrix -matrix )^2 of a given matrix
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the tree compares the answer with `ta` (the model answer) instead of `ta1`
- **Why:** `ta1` is never defined, so no answer, the right one included, could get the mark
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems; after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
