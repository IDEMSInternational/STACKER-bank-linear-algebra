GOAL: The student chooses a fourth vector that completes three given vectors to a basis of R^4.
DESCRIPTION: Three vectors of R^4 are shown: (1,1,1,0), (1,1,0,1) and (1,0,1,1). The student types a vector v_4 in a 4×1 matrix box so that the four vectors form a basis of R^4. Many answers are correct.
STRUCTURE: One part, one input, one tree (`prt1`).
RANDOMIZATION: None: the values are fixed. A variable `aa` is drawn but used only in the question note.
ANSWER TESTS: Any vector for which the 4×4 matrix of the three given columns and the student's vector row-reduces to the identity, that is, any vector making the four independent. The teacher's answer is (0,1,1,1); test cases confirm that (1,0,0,0) and (0,0,0,1) are accepted and a repeated given vector is rejected.
FEEDBACK: A wrong answer scores 0 and the feedback shows the student's 4×4 matrix and its reduced row echelon form, which is not the identity. Penalty 0.1. A worked solution sets v_4 = (a,b,c,d), row-reduces with the unknowns, and picks a = b = c = 0, d = 1.
KEYWORDS: basis; linear independence; reduced row echelon form; R^4, extend to a basis, basis of R4, linear independence, rref, completing a basis

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
