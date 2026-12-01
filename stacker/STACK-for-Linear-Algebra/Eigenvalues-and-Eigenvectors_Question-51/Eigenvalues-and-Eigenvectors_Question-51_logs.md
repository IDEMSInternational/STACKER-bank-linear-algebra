# Metadata — top/STACK-for-Linear-Algebra/Eigenvalues-and-Eigenvectors_Question-51.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Linear Algebra", a Moodle XML export of 2026-11-27.
- **Title:** Eigenvalues and Eigenvectors_Question 51
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 3 of the 8 deployed variants removed (seeds 342375892, 718933141, 1020355898)
- **Why:** on those the question variables fail (inpart: invalid index 1 of list or matrix), so a student given one gets a broken question; the other 5 run
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
