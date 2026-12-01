GOAL: The student finds the characteristic polynomial and then the minimal polynomial of a linear operator on R^2 given by a formula.
DESCRIPTION: T(a,b) = (p a + q b, r a + s b) with rational coefficients is given. The student types (1) the characteristic polynomial in t and (2) the minimal polynomial in t. Two algebraic boxes.
STRUCTURE: Two parts shown together, each with its own tree. They are marked independently.
RANDOMIZATION: Two eigenvalues t_1, t_2 are drawn independently from {-3,3,5,1,2,-2,-5}, and the matrix is C diag(t_1,t_2) C^-1 for a random invertible C. When t_1 = t_2 the map is t_1 times the identity, and the minimal polynomial is t - t_1. Otherwise the minimal polynomial is (t-t_1)(t-t_2).
ANSWER TESTS: (1) Any form equivalent to det(A - tI). (2) Any form equivalent to the monic minimal polynomial.
FEEDBACK: In (1), adding t on the diagonal instead of subtracting scores 0 with a message. In (2), giving the full characteristic polynomial when the eigenvalue is repeated, or only one linear factor when they are distinct, scores 0 with a message showing the factorisation. The worked solution gives the matrix, the characteristic polynomial and its factorisation, and the check p(A) = 0.
KEYWORDS: matrix of a linear operator; characteristic polynomial; minimal polynomial; Cayley-Hamilton theorem; eigenvalues, minimal polynomial, characteristic polynomial, linear operator, eigenvalues, Cayley-Hamilton, monic polynomial, repeated eigenvalue

<!-- written from the question by Claude Opus, 2026-11-29; edit it and the build keeps your text -->
