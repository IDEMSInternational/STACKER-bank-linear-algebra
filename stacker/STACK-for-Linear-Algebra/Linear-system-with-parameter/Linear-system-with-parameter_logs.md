# Metadata — top/STACK-for-Linear-Algebra/Linear-system-with-parameter.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Linear Algebra", a Moodle XML export of 2026-11-27.
- **Title:** Linear system with parameter
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** `addrow(R1, R2, R3)` (Maxima's: stack the rows) written `transpose(addcol(transpose(R1), transpose(R2), transpose(R3)))`, the same matrix and the same draws
- **Why:** STACK refuses any use of `addrow` since its own addrow changed meaning (2018), so the question's tests never ran
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: passes, with warnings.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
