# Metadata — top/STACK-for-Linear-Algebra/Finding-the-reduced-row-echelon-form-of-a-matrix.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Linear Algebra", a Moodle XML export of 2026-11-27.
- **Title:** Finding the reduced row echelon form of a matrix
- **Licence:** not stated.
- **Changed:** written out import-safe; the design document's link in the question description removed (the line kept); plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 1 of the 25 deployed variants removed (seeds 1739558762)
- **Why:** on those the question variables fail (Division by zero), so a student given one gets a broken question; the other 24 run
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems; after: grading problems.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
