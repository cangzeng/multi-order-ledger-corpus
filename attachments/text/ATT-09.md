Multi-Order Ledger I: Second-Order Asymptotics of
Strict Majority, Generator-Budget Extremals, and
the Positive-Weight Covering Spectrum
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 26, 2026
Abstract
This article presents seven main theorems along three main lines: strict
majority decision probability integral, finite and closed family generative element
budget classification, and high-dimensional positive weight support coverage. The
first main theorem advances the asymptotic expansion of the Condorcet winning
probability integral in the three voter scenario to the second order, proving that
multiplying n to the 3rd/2nd power by the probability is equal to dividing π to the
3rd/2nd power by 2, subtracting 2 by the root n, and adding the remainder of the
same order; Thus, the critical constant is transformed from an integral
representation to a closed form, and the second-order coefficients are locked to
negative 2. The second main theorem provides an exact closed form for the total
number of voters in two candidate scenarios: for odd numbered voters, it is 1:2,
and for even numbered 2m voters, it is 1:2 multiplied by one minus the ratio of the
binomial coefficient of the center to the 2m power of 2; From this, the elementary
bipartite bounds of the central binomial coefficients can also be derived. The third
main theorem characterizes the extremum and equal sign of the budget 2n −3 on
any n-ary set: if the number of join −irreducible elements in a truly closed family
does not exceed 2n −3, then its cardinality does not exceed 2 to the nth power
minus 2. The equal sign holds exactly when the complement is a single point set
and a binary set containing that point, and there are n times n −1 standard
forms. The fourth main theorem further classifies closed families with complement
sizes of 3: proves that there are exactly four types of complements, and precisely
calculates the join irreducible elements of each type; When n is greater than or
equal to 4, only the star deficient family satisfies j equal to 2n −3. There are a
total of n multiplied by n −1 multiplied by n −2 divided by 2, and j for the other
three classes is strictly greater than 2n −3. The fifth main theorem proves the full
capacity spectrum of high-dimensional positive weight coverage: for any d greater
than or equal to 3, s greater than or equal to d, and any integer h between d and
s, there are s points that make the hyperplane capacity exactly h, each point is
strictly supported by positive weight uniqueness, the Pareto set and positive
weight support set are equal to the whole point set, and the number of positive
weight and sign weight coverage is equal to s divided by h and rounded up; This
conclusion unifies the general position sharp boundary and the common sphere
collapse into an interpolated spectrum. The sixth main theorem provides a
quantitative stability radius: In the construction of clustered general positions, the
minimum absolute value of the non coplanar determinant and the minimum
1
interval between the support weights jointly determine an explicit threshold, and
any disturbance smaller than this threshold maintains the support set, Pareto set,
and coverage lower bound. The seventh main theorem proves that the equal sign
of a common sphere does not have openness: when d is greater than or equal to 3,
there exists a strictly positive weighted single weight coverage configuration with d
plus 1 point. Any sufficiently small disturbance that crosses the only supporting
hyperplane will reduce the capacity of the hyperplane to below d, and the coverage
number will jump from 1 to at least 2. All limited readings are recalculated using
two sets of standard library scripts that do not share key codes with each other:
ten three voter exact scores, ten two candidate closed form scores, a census of all
closed families with n equal to 2, 3, and 4, three sets of rational geometric
configurations, and one set of perturbation determinants, totaling 57 items that
are consistent with each other; Each main theorem indicates a Proven or Proven+
Measured state.
Keywords: threshold kernel; Condorcet winner; Second-order Laplace asymptotic; And
close the clan; Join - irreducible element; Generate meta budget; Hyperplane capacity;
Positive power support; Full capacity spectrum; Stable radius; Dual channel
recalculation
1
Introduction
1.1
Problem List
This article deals with three independent but interconnected mathematical problems on
finite combination tools. The first main thread is the exact asymptotic probability of
the Condorcet winner under strict majority rule. There are k voters and n candidates,
and each voter independently and uniformly takes a strict linear order on the n
candidates; Candidate A becomes the Condorcet winner if and only if A simultaneously
defeats the other n-1 candidates in a majority comparison of k voters. The probability
of a fixed candidate winning is denoted as p (k, n). When k is fixed and n increases, p
(k, n) decays power-law; The existing results lock the attenuation index as k divided by
s, where s is equal to k minus one moment, rounded to the nearest integer and then
added to one, and the limit constant is written as a k-fold integral. The second level of
question to be answered in this article is: can the limit constant of this integral be
written as a closed form when k equals 3? What are the signs and exact values of the
second-order coefficients after the first-order limit? More specifically, is it true that the
expansion of n to the 3rd/2nd power multiplied by p (3, n) equals the expansion of π to
the 3rd/2nd power divided by 2 minus 2 divided by the root n plus O (the negative first
power of n), and how is this negative 2 given by both the interior third-order kernel
term and the truncated tail of the cube.
The endpoint problem of the same main line is a binary candidate scenario. When n
equals 2, the victory of candidate a is equivalent to strictly more than half of the k
voters ranking a before b. When k is odd, symmetry immediately results in a ratio of
one to two; When the even number k is equal to 2m, the answer should be written as
the probability of the right tail of the binomial distribution. This article aims to
provide a single closed form for all even numbers k and relate it to the central binomial
2
coefficients, thereby unifying the exact value, lower bound, and difference from half of p
(2m, 2) into one equation.
The second main thread is the generative meta budget of finite and closed families. Let
X be an n-element finite set and H be a family of finite and closed sets containing
empty sets. The non-zero join irreducible element of H cannot be written as a non
empty element that is the sum of two strictly smaller H elements; Record its number as
j (H). A basic fact is that j (H) is equal to the minimum number of sets required to
generate H. Therefore, classifying the cardinality extremum of a true closed family
based on the generated meta budget m is equivalent to classifying it based on j (H) not
exceeding m. The two far ends of the budget already have complete answers: when the
budget does not exceed n-1, the maximum value is 2 to the power of m, and the equal
sign is obtained by generating half grids from free m; When the budget is not less than
2n −2, the maximum value is the nth power of 2 minus 1, which is obtained by
removing the complete power set of a single point. The complete classification of the
intermediate interval n to 2n −3 is still blank. This article locks the first lattice m near
the upper end of the middle interval to be equal to 2n −3: it proves that for any truly
closed family, as long as the number of join −irreducible elements does not exceed 2n
−3, the cardinality does not exceed the nth power of 2 minus 2; And provide the
complete standard form and exact number of equal signs. The difficulty here lies in the
fact that when the cardinality is only one element away, it is necessary to first exclude
the n-power of 2 minus 1 single vacancy families, then distinguish between two types of
complements in the two vacancy families and calculate the join irreducible elements
separately, and finally prove that only one of them can satisfy the budget of 2n −3.
The next layer with a complement size of 3 also requires a complete answer: which
three deficient families are still closed? What are the join irreducible elements for each
class? Is there still a non star shaped triple deficiency family that can achieve an equal
sign under the budget of 2n −3? In section 4.4 of this article, these three questions are
solved together to obtain the fourth main theorem.
The third main line is the coverage of high-dimensional positive weight support. Given
a finite set of points P contained in a d-dimensional Euclidean space. The point x in P
is supported by positive weights, and if there exists a linear weight w with all
coordinates strictly positive, it maximizes the multiplication of point w by x on P. The
Pareto optimal set is denoted as Par (P), and the positive weight support set is denoted
as Supp (P). COV_SUP (P) is the minimum weight that covers all points with positive
weights, and COV_SGN (P) is the minimum weight that allows for any symbol weight.
The maximum point set of any non-zero linear weight on P falls within an affine
hyperplane. Therefore, if any affine hyperplane contains at most h (P) points, there is a
covering lower bound s divided by h (P) and rounded up. The general positional
configuration is such that h (P) equals d, thus giving s divided by d and rounded up;
The common sphere configuration makes h (P) equal to s, thereby lowering the lower
bound to 1. This article aims to answer three progressive questions: Firstly, for every
possible capacity value h, can all integers from d to s be implemented, while still
ensuring that each point is supported by positive weights and that Par and Supp are
equal to the entire point set? Secondly, is there an explicit radius near the constructed
cluster configuration that only depends on a finite number of determinants and support
intervals, ensuring that any disturbance smaller than this radius maintains support
properties and covers the lower bound? Thirdly, is the single weight equal sign obtained
from the collapse of a common sphere an open condition? That is to say, can the
3
coverage number be pushed up from 1 within any small perturbation? This article
provides precise affirmative or negative answers to all three questions: the sharpness of
the full capacity spectrum holds, the quantitative stable radius exists and can be
explicitly read, the equal sign of the common sphere single weight is not an open
condition, and the coverage number jumps to at least 2 after disturbance.
The common tools of the three main lines are persistence of finite non-zero
determinants, decomposition of sets and closures, and local monomial expansions. This
article divides each proposition into two parts: general proof and finite reading: general
proof provides a deduction chain that does not rely on numerical values, while finite
reading is only used to verify the sign of determinants on small-scale exact fractions,
complete enumeration, and rational coordinates. The limited reading itself is not
written as a theorem, and all observations supported by census are marked as census
type in the main text.
1.2
Content of the Seven Main Theorems
Overview: Theorem 3.1 (Second order asymptotic behavior of three voter Condorcet
probability; L4; Proven+Measured) Let P (x 1, x 2, x ) be equal to 1 minus x 1 x 2
minus x 1 x minus x 2 x plus 2 x 1 x 2 x , where p (3, n) is equal to the integration of
the nucleus to the nth power on the unit cube. When n approaches infinity, multiplying
the 3/2 power of n by p (3, n) equals dividing the 3/2 power of π by 2, subtracting 2 by
the root n, and adding O (the negative power of n). Specifically, the 3/2 power of lim n
multiplied by p (3, n) is equal to the 3/2 power of π divided by 2, and the probability q
(3, n) of at least one candidate winning is equal to n multiplied by p (3, n), with the
expansion of π’s 3/2 power divided by the 2 root sign n minus 2 divided by n plus O
(negative 3/2 power of n).
Overview: Theorem 3.2 (Closed form for endpoints of two candidates and odd voters;
L2; Proven+Measured) states that for any k greater than or equal to 1, the fixed
probability of winning for two candidates satisfies: if k is odd, p (k, 2) equals 1/2; If k
equals 2m as an even number, p (2m, 2) is equal to 1/2 multiplied by bracket 1 minus C
(2m, m) divided by 2 to the power of 2m. Specifically, p (2,2) is equal to 1/4, p (4,2) is
equal to 5/16, and p (6,2) is equal to 11/32.
Overview: Theorem 4.1 (extremum of budget 2n −3 and equal sign standard form; L4;
Proven+Measured) Let n be greater than or equal to 3, X be an n-ary set, H be a power
of 2, contain an empty set and be finite and closed, and H not be a power of 2. If the
non-zero join irreducible element j (H) of H does not exceed 2n −3, then the cardinality
of H does not exceed the nth power of 2 minus 2. The equal sign holds if and only if x
belongs to X and the binary subset Y belongs to X and x belongs to Y, such that H is
equal to the power X of 2 minus the set family {{x}, Y}. There are a total of n times
n-1 standard forms, each with exactly 2n −3 non-zero join −irreducible elements.
Theorem 4.2 provides four complete classifications and budget equalizers for three
deficient and closed families; The complete statement and proof can be found in section
4.4.
Overview: Theorem 5.1 (Full Capacity Spectral Sharpness; L4; Proven+Measured)
states that d is greater than or equal to 3 and s is greater than or equal to d. For every
integer h that satisfies d is less than or equal to h and less than or equal to s, there
exists a set P of s distinct points that are contained in a d-dimensional Euclidean space,
such that: any affine hyperplane can contain at most h points and indeed a hyperplane
can contain h points; Par (P) equals Supp (P) equals P; every point has a strict positive
4
weight that makes it the unique maximization point; The positive weight coverage
number and any symbol weight coverage number are equal to s divided by h and
rounded up.
Overview: Theorem 5.2 (Quantitative Stable Radius of Support and Coverage; L3;
Proved) In the cluster construction of Theorem 5.1, each cluster point is placed on a
non intersecting spherical surface, and each point is given a strictly positive weighted
unique support. Let δ be the minimum absolute value of the augmented determinant
formed by adding one point to d that is not included in the same cluster of spheres, let
µ be the minimum value of the minimum interval between each support weight at this
point and the rest of the points, and let ∧be the maximum sum of the norms of the
residues in each row of these augmented determinants. If the perturbed point set Q
satisfies that the distance from each point to the origin is less than ϵ, and ϵ is less than
the minimum of 1, δ divided by 2 ∧, and µ divided by 4, then h (Q) does not exceed h,
Par (Q) is equal to Supp (Q) is equal to Q, and cov_stup (Q) and cov_stgn (Q) are
both not less than s divided by h and rounded up.
Overview: Theorem 5.3 (Non Openness of Common Sphere Single Weight Equals; L2;
Proven+Measured) states that for any d greater than or equal to 3, there exists a set P
consisting of d plus 1 points contained in a d-dimensional Euclidean space, such that h
(P) is equal to d plus 1, Par (P) is equal to Supp (P) is equal to P, and cov_Sup (P) is
equal to cov_Sgn (P) is equal to 1. If one of the points is moved in a direction that is
not parallel to its supporting hyperplane by a sufficiently small but non-zero movement,
Q is obtained. Then, d plus one point no longer shares the hyperplane, and h (Q) does
not exceed d. Therefore, cov_stup (Q) and cov_stgn (Q) are both not less than 2, and
for sufficiently small movements, Par (Q) is still equal to Supp (Q) and Q.
1.3
Hardness, Dependence, and Status Marking
This article uses L1 to L4 markers to demonstrate structural hierarchy. L1 represents
direct substitution and elementary counting; L2 is a single closed form, boundary, or
construction; L3 requires a complete proof of structural lemma and limit argument; L4
is a classification theorem that classifies all equal sign objects into standard components
under extreme conditions. According to this caliber, Theorem 3.1, Theorem 4.1,
Theorem 4.2, and Theorem 5.1 are L4; Theorem 5.2 is L3; Theorem 3.2 and Theorem
5.3 are L2. The state marker Proven indicates that the main text has a complete
deductive proof; Measured means that the limited readings are accurately recalculated
and cross matched by two independent scripts; Proven+Measured means both are
present.
The dependency relationship of the seven main theorems is clear. Theorems 3.1 and 3.2
rely solely on the probability interpretation and local expansion of the threshold kernel;
Theorems 4.1 and 4.2 only rely on the classification counts of join irreducible
decompositions and complements of finite and semi lattices; Theorems 5.1 to 5.3 jointly
rely on the lower bound of hyperplane capacity, parabolic elevation identity, and cluster
general position lemma. Each chapter is self-sufficient internally and does not cite
external propositions that have not been proven in this article as weight-bearing steps.
The relationship with existing literature is explained item by item in Section 6.2: This
article does not repeat the existence of first-order limits, but instead calculates the
three voter constants in a closed form and advances them to second-order; Do not
repeat the conclusions from both ends of the budget, but fill in the complete
classification of the 2n −3 intermediate grid and the three missing layers; Do not
5
repeat the lower bound of d capacity under general positions, but provide interpolation
construction, quantitative radius, and non openness for all h.
Strict majority: second-order asymptotics
Three voters
Condorcet event
Second-order term
Exact probability
The strict majority probability admits a second-order expan-
sion whose remainder is measured on every finite electorate.
• voter 1
• voter 2
• voter 3
• probability
Figure 1: The strict majority probability admits a second-order expansion whose remainder is
measured on every finite electorate.
2
Preparatory knowledge and unified approach
2.1
Closed family, join irreducible element, and generative element budget
All set families in this article are discussed on the finite set X. The X-power of H
contained in 2 is called a closed family. If the empty set belongs to H and for any A or
B belonging to H, A and B belong to H. The non empty element U belongs to H and is
called a join irreducible element. If there are no A or B belonging to H such that A is
not equal to U, B is not equal to U, and A and B are equal to U. Let J (H) be all
non-zero join irreducible elements, and j (H) be its cardinality.
Lemma 2.1 (The minimum generating element is equal to the join irreducible element) H
can be generated by j (H) elements and cannot be generated by less than j (H) elements.
[ Verified ]
The meaning of saving: The minimum union generating set of the closed family H is
exactly all non-zero join irreducible elements, and the number of generating elements is
equal to j (H)/which is easily misunderstood as: reading "can be generated by j" as
"can be generated by any j elements", or including non join irreducible elements in the
minimum generating set.
prove. Prove that every non-zero element x belonging to H can be written as a union of
several join irreducible elements. If x is not a join irreducible element, then A and B
belong to H strictly less than x and A and B are equal to x; repeat this decomposition
for A and B separately. Due to the finite and strict descent of H each time, the process
terminates and x is ultimately written as the sum of join irreducible elements.
Therefore, taking all of J (H) can generate H. Conversely, if an ordered tuple generates
H, taking any U belongs to J (H). U is the union of several elements in a tuple; Take
the smallest non empty subfamily that participates. If the subfamily contains at least
6
two elements, then the sum of one of them and the other elements is denoted as A and
B respectively, both of which belong to H and are strictly less than U, and A and B are
equal to U, which contradicts the joint irreducibility of U. Therefore, the subfamily only
contains one element, which must be equal to U. Therefore, the generated tuple must
contain all J (H), with a length of at least j (H). Certificate completed.
According to Lemma 2.1, after fixing H, counting "up to m generators" is completely
equivalent to counting "j (H) does not exceed m". This is also the basis for replacing
the budget language with a join irreducible meta language in Chapter 4. It should be
emphasized that Theorem 4.1 only involves the set structure and join irreducible
elements of H itself, and does not depend on the number of rows or columns in the
formal background; If we use formal background language, the union closure of the zero
set is H, and empty union takes the empty set, so the number of concepts is equal to
the cardinality of H.
2.2
Strict Majority Rule and Threshold Kernel
There are k voters and n candidates, and each voter’s strict preference order is
independently and uniformly selected from n factorial linear orders. Candidate A
strictly defeats candidate B. If the number of voters ranking b above candidate A does
not exceed r, it is equal to k minus one moment and rounded down; This is equivalent
to ’the number of voters who rank a above b strictly exceeds half of k’. Candidate A
becomes the Condorcet winner, and if A strictly defeats all B, it does not equal A.
Fixed candidate a. Independently select a uniform random variable U (i, a) belonging
to the interval 0 to 1 for each voter i, and make x_i equal to 1 minus U (i, a). Given x
is equal to (x 1, x_k), The conditional probability for voter i to rank b above a if any
opponent b is not equal to a is x_i, and the randomness corresponding to different
opponents is independent of each other given x. So the conditional probability for a to
strictly defeat a fixed opponent b is
P (k, r; x) is equal to the sum of j from 0 to r, and for each j-element subset S, the sum
is π _ {i ∈S} x_i π _ {i S} (1 −x_i).
The score vectors of different opponents are independent given x, so the conditional
probability for a to defeat n-1 opponents simultaneously is P (k, r; x) to the power of
n-1. The fixed candidate winning probability p (k, n) is obtained by integrating x in the
unit cube. Due to strict majority antisymmetry, it is impossible for two candidates to
strictly defeat each other on the same preference profile. The winning events of each
candidate do not intersect, and the winning probability of each candidate is the same.
Therefore, the probability q (k, n) of at least one candidate becoming a Condorcet
winner is equal to n multiplied by p (k, n).
When k is equal to 3 and r is equal to 1, expand the above equation to obtain P (x 1, x
2, x ) equal to 1 minus x 1 x 2 minus x 1 x minus x 2 x plus 2 x 1 x 2 x . Note that F (x)
is equal to 1 minus P (x). When x is near the origin, the lowest homogeneous term of F
(x) is the quadratic elementary symmetric polynomial e 2 (x), and the contribution of
the third-order term is positive 2x 1 x 2 x . This positive cubic term is the source of the
interior point second-order term in second-order asymptotic behavior, and the
truncation of the cube boundary after scale transformation produces three tails.
Subtracting the two gives a negative 2.
When n is equal to 2, there is a more direct representation of the two candidate
situation. At this point, a winning is equivalent to having more than half of k
independent Bernoulli 1/2 variables with a preference for a. When k is odd, symmetry
7
is given as 1/2; When the even number k is equal to 2m, the probability of the right tail
can be written using the central binomial coefficient, as shown in Theorem 3.2.
2.3
Parabolic lifting, support, and hyperplane capacity
Given a finite set of points P contained in a d-dimensional Euclidean space. If x belongs
to P, it is Pareto optimal. If y does not belong to P, then y_i is greater than or equal to
x_i for all coordinates and at least one inequality is strict; The best point of all Pareto
is Par (P). For non-zero weight w, it is said that x is maximized under w, and if the
multiplication of w by x is greater than or equal to the multiplication of w by y, all y
belong to P. If every coordinate of w is strictly positive, it is called positive weight; Call
x the positive weight support point, if there is a positive weight that maximizes x; The
overall positive weight support point is Supp (P). If any symbol weight is allowed and w
is non-zero, the corresponding maximum and minimum coverage is denoted as cov_stgn
(P); If only positive weight is allowed, it is denoted as cov_stup (P). Obviously,
cov_stgn (P) does not exceed cov_stup (P). If x is not inferior to the y coordinate and
at least one coordinate is strictly dominant, then any strict positive weight gives y a
larger inner product, so Supp (P) is included in Par (P).
For any non-zero weight w in a d-dimensional Euclidean space, the maximum point set
is contained in the affine hyperplane {z: w points multiplied by z equals the maximum
value}. Affine hyperplane is a d-1-dimensional affine subspace. If h (P) is the maximum
number of points where P intersects with any affine hyperplane, then any weight can
cover a maximum of h (P) points. If the weight family covers all s points, the weight
should be at least s divided by h (P) and rounded up. This lower bound on capacity
holds for both positive weight and symbolic weight.
Construct a downward parabolic surface with an opening in d-dimensional space. Take
x as belonging to a (d-1) dimensional Euclidean space, where p (x) is equal to (x, C
minus | | x | | 2), where C is a constant greater than 1 plus the maximum | | x | | 2. The
weight w is equal to (a, c) and has an identity
The product of point w multiplied by p (x) is equal to the product of point a multiplied
by x plus c multiplied by (C minus | | x | | 2).
When c is not equal to 0, let q be equal to a divided by 2c, then multiplying w by p (x)
equals multiplying c (C plus | | q | | 2 minus | | x −q | | 2). Therefore, when c is greater
than 0, maximizing the multiplication of w points by p (x) is equivalent to minimizing
the Euclidean distance to q in X, and maximizing the set of points happens to be the
intersection between X and a certain sphere; When c is less than 0, it is equivalent to
maximizing the distance; When c equals 0, it degenerates into maximizing the linear
functional on X, corresponding to the affine hyperplane in X. Thus, the intersection
between a d-dimensional hyperplane and a parabolic lifting point set can be fully
translated as the intersection of a spherical or affine hyperplane in (d-1) dimensional
space. This is the key to transforming the geometric coverage problem into a spherical
and hyperplane counting problem in Chapter 5.
2.4
Status Marking and Machine Inspection Caliber
Limited readings are divided into two categories and entered into the main text. The
first type is an exact score table, such as p (3, n) with rational values ranging from 2 to
10; The second type is complete enumeration or rational coordinate determinant
verification, such as the census of all closed families of n from 2 to 4 and the co circle
8
determination of rational circles on a plane. All readings are calculated separately by
the main script verify_main-py and the independent script verify_iependent. py; The
main script uses exponential vector dictionary convolution and bit mask closure, while
the independent script uses Boolean point M ö bius inversion and integer base encoding
to check the path with different closures. Write two sets of readings into their respective
JSON files, and compare them item by item using cross_check. py. The main text table
only uses two sets of values with consistent readings; Limited readings are only used as
evidence and not as a substitute for theorems.
3
The second-order asymptotic behavior of a 3-threshold kernel
and two candidate endpoints
3.1
Integral Representation and Scale Transformation of Three Voter
Kernel
According to section 2.2, when k is equal to 3, the probability of a fixed candidate
winning is
P (3, n) is equal to
R
on [0,1] ^ 3, which is the n-1 power dx of P (x),
Where P (x) is equal to 1 minus e 2 (x) plus 2 x 1 x 2 x , and e 2 (x) is equal to x 1 x 2
plus x 1 x plus x 2 x . To study the asymptotic behavior of n approaching infinity, a
scale transformation is made where x equals y divided by the root n, i.e. x_i equals y_i
divided by the root n. At this point, dx is equal to the negative 3/2 power dy of n
P (y/√n) is equal to 1 minus e 2 (y)/n plus q (y)/n to the power of 3/2,
Where q (y) is equal to 2y 1 y 2 y . Given that D_n is a cube [0, √n] ^ 3, and A_n is
equal to the 3/2 power of n multiplied by p (3, n), then
A_n is equal to
R
on D_n, which is the nth power dy of P (y/√n).
The goal is to prove that A_n is equal to C plus the negative 1/2 power of n multiplied
by 1, minus 3, and then adding O (the negative power of n), where C is
R
and exp (- e 2
(y)) dy in the positive eight quadrant. Note that 1 comes from the integration of the
interior point’s cubic term q, while 3 comes from three truncated tails with coordinates
exceeding the root n, each contributing a negative 1/2 power of n. Calculate these two
parts separately below.
3.2
Internal Point Second Order Unfolding and Tail Term Control
Lemma 3.1 (Second order expansion of third-order kernels) states that e 2 (y) is equal
to y 1 y 2 plus y 1 y plus y 2 y , q (y) is equal to 2y 1 y 2 y , and D_n is equal to [0, √
n] ^ 3. There exists a constant C greater than 0 that is independent of n and y, such
that for all n greater than or equal to 4 and all y belonging to D_n
The n-1 power of P (y/√n) is equal to exp (- e 2 (y)) multiplied by (1 plus q (y)/√n)
plus Rn (y),
And the remaining items meet the requirements
|R_n (y) | Multiply the negative first power of C n by (1 plus e 2 (y) 2 plus q (y))
multiplied by exp (- e 2 (y)/2).
[ Verified ]
The meaning of saving: On cube D_n, P (1 −y_i/√n) ^ (n-1) is expanded to e ^ (−
e 2) (1+q/√n+O (1/n)), and the remainder is uniformly controlled for n and y/easily
9
misinterpreted as: directly treating the formal expansion as uniformly asymptotic for
the entire cube, ignoring the tail contributions outside of D_n.
prove. If u equals e 2 (y)/n minus q (y)/n to the power of 3/2, then P (y/√n) equals 1
minus u. First, consider the region where e 2 (y) does not exceed the root n divided by
8. At this point, u does not exceed 1/4, and log (1 −u) can be logarithmically
expanded to be negative u minus u 2/2 minus u 3/3 minus higher-order terms. Multiply
by n-1 to obtain
(n-1) log (1-u) is equal to negative e 2 (y) plus q (y)/√n plus e 2 (y)/n minus e 2 (y) 2/
(2n) plus O ((e 2 (y) 3 plus q (y) 2)/n to the power of 3/2).
Exponential expansion gives the product of exp (- e 2) multiplied by (1 plus q/√n)
plus O (the negative power of n multiplied by (1 plus e 2 2 plus q) exp (- e 2)), where q
is controlled by the 3/2 power of e 2. Consider again the region where e 2 (y) is greater
than the root n divided by 8. At this point, exp (- e 2 (y)/2) is at most exp (- root n/
16), and the n-1 power of P3 (y/√n) is also controlled by exp (- root n): if u does not
exceed 1/2, it can be directly estimated using log; If u is greater than 1/2, then 1 minus
u is smaller, and its n-1 power is controlled by exp (- (n-1)/2). The difference between
the two sides is therefore controlled by multiplying the negative power of C n by exp (-
e 2/4) and absorbed to the right end. The conclusion is drawn by merging two regions.
Certificate completed.
Lemma 3.1 states that on the entire cube D_n after scale transformation, the integrand
function can be uniformly approximated to the negative first power of n by multiplying
exp (- e 2) by the negative 1/2 power of n multiplied by q exp (- e 2). The key here is
that the residual weights (1+e 2 2+q) exp (- e 2/2) are integrable in the positive eight
quadrants; Along the coordinate axis, if one variable is large and the other two are
small, e 2 remains bounded while the measures in the other directions are integrable by
quadratic decay; If two or more variables are large at the same time, e 2 will increase
exponentially and absorb polynomial growth. So the remainder of the integral is O (the
negative power of n).
3.3
Two basic integrals and three tail surfaces
Lemma 3.2 (Principal Constant and First Order Unfolding Integral) states that the
positive eight quadrants are R + 3
C is equal to
R
_ {R +3} exp (- e 2 (y)) dy is equal to π’s 3/2 power divided by 2,
J is equal to
R
_ {R +3} q (y) exp (- e 2 (y)) dy is equal to 1, where q (y) is equal to 2y
1 y 2 y .
[ Verified ]
The meaning of saving: The two principal integrals on the full positive quadrant are
R
e
^ (- e 2)=π ^ (3/2)/2 and
R
q e ^ (- e 2)=1/, which can be easily misunderstood as
confusing the values of first-order and second-order integrals, or treating
R
q e ^ (- e 2)
as 0.
prove. First, calculate C. Integrate y VNet:
R
from 0 to infinity exp (- (y 1 plus y 2) y
VNet) dy VNet equals 1 divided by (y 1 plus y 2). so
C is equal to
R R
divided by (y 1 plus y 2) dy 1 dy 2 on the positive limit of exp (- y 1 y
2).
The variable substitution y 1 equals s t, y 2 equals s (1 −t), where s is greater than 0
and t belongs to the range of 0 to 1. The Jacobian determinant is s, y 1 plus y 2 equals
s, and y 1 y 2 equals s 2 t (1 −t). The product function is transformed into exp (- s 2 t
(1-t)) ds dt. Integrate s to obtain the root sign π divided by t (1 −t) at 2 roots;
10
Integrating t from 0 to 1 again, multiply the negative 1/2 power of
R
t by the negative
1/2 power of (1 −t), which equals π, to obtain C equal to the 3/2 power of π divided
by 2.
Calculate J again. q is equal to 2y 1 y 2 y . First, integrate y :
R
from 0 to infinity y
exp (- (y 1 plus y 2) y ) dy equals 1 divided by (y 1 plus y 2) 2. Therefore, J equals 2
multiplied by
R
y 1 y 2 divided by (y 1 plus y 2) 2 multiplied by exp (- y 1 y 2) dy 1 dy 2.
Still make the substitution that y 1 equals s t and y 2 equals s (1 −t). At this point,
dividing y 1 y 2 by (y 1 plus y 2) 2 equals t (1 −t), and the Jacobian is s. Therefore, the
product differentiation is 2 times
R
from 0 to 1 t (1 −t) times
R
from 0 to infinity s exp
(- s 2 t (1 −t)) ds dt. The inner layer integral is equal to 1 divided by 2t (1 −t),
multiplied to obtain 1, and then integrated with t to obtain J equal to 1. Certificate
completed.
Lemma 3.3 (Three tailed Area) states that Tn is
R
over R + 3 minus D_n, exp (- e 2 (y)
) dy, and Tn ’is the integral of q (y) exp (- e 2 (y)) dy on the same difference set. then
Tn is equal to 3 divided by the root n plus O (negative 3/2 power of n), and Tn ’is
equal to O (negative 1 power of n).
[ Verified ]
The meaning of saving: the integration of the tails of three coordinate planes, Tn=3/√
n+O (n ^ (-3/2)), while the tail with q, Tn ’=O (1/n), provides all sources of
second-order terms/can be easily misunderstood as: treating the three tails as one tail
or ignoring the n ^ (-3/2) - order residual terms.
prove. The difference set is the sum of three coordinate plane regions where y_i is
greater than the root n. The overlapping parts of each pair satisfy the condition that
some y_i y_j is greater than n, so exp (- e 2) does not exceed exp (- n), and the total
overlap integral is calculated as an exponential small quantity. Just calculate that a
single face y 1 is greater than the root n. On that face, e 2 is equal to y 1 (y 2 plus y )
plus y 2 y , so
I 1 is equal to
R
from the root n to infinity dy 1
R R
exp (- y 1 (y 2 plus y ) minus y 2 y )
dy 2 dy .
Because exp (- y 2 y ) does not exceed 1, and the inner layer does not exceed 1 divided
by y 1 2, I 1 does not exceed 1 divided by the root n. Also, exp (- y 2 y ) is greater than
or equal to 1 minus y 2 y , and the inner layer is greater than or equal to 1 divided by y
1 2 minus 1 divided by y 1 (because
R
y 2 exp (- y 1 y 2) is equal to 1 divided by y 1 2).
Integrating y 1 from root n to infinity yields I 1 equal to 1 divided by root n plus O
(negative 3/2 power of n). The formula for Tn is obtained by adding three faces. For Tn
’, on the surface where y 1 is greater than the root n, using exp (- e 2) not exceeding exp
(- y 1 (y 2 plus y ), we obtain
I 1 ’does not exceed 2
R
from the root n to infinity y 1 dy 1 multiplied by the square of
parentheses
R
from 0 to infinity y 2 exp (- y 1 y 2) dy 2,
The inner layer is 1 divided by y 1 2, so I 1 ’does not exceed 2 divided by n. The sum of
the three faces gives Tn’ equal to O (the negative power of n). Certificate completed.
3.4
Proof of Theorem 3.1
Theorem 3.1 (Second order asymptotic of Condorcet probability for three voters; L4;
Proven+Measured) Let P (x 1, x 2, x ) be equal to 1 minus x 1 x 2 minus x 1 x minus x
2 x plus 2 x 1 x 2 x , and p (3, n) be equal to
R
the n-1 power dx of P on [0,1] ^ 3
Multiplying the 3/2 power of n by p (3, n) equals the 3/2 power of π divided by 2
minus 2 divided by the root n plus O (the negative power of n).
11
[ Verified ]
The meaning of saving: The three voter Condorcet probability satisfies n ^ (3/2) p (3,
n)=π ^ (3/2)/2 −2/√n+O (n ^ (−1)), and the second-order coefficient is given by
the interior point cubic term and three coordinate plane truncation together. It is easy
to misunderstand as: only retaining the main constant and missing negative 2/√n, or
canceling out the sign of the cubic term and truncation term.
prove. According to Lemma 3.1, integrating on D_n yields
A_n is equal to
R
on D_n, exp (- e 2) dy plus n to the negative half power
R
on D_n,
q exp (- e 2) dy plus O (n to the negative first power).
Write the two integrals on D_n as the full positive quadrant integral minus the
difference set integral, using Lemma 3.2 and Lemma 3.3,
A_n is equal to C minus Tn plus the negative 1/2 power of n multiplied by (J minus Tn
’) plus O (the negative power of n).
Substituting C to the power of π 3/2 divided by 2, J to 1, Tn to 3 divided by the root n
plus O (negative 3/2 of n), and Tn ’to O (negative 1 of n), we obtain
A_n is equal to the 3/2 power of π divided by 2 plus 1 divided by the root n minus 3
divided by the root n plus O (the negative power of n),
That is, A_n is equal to π to the power of 3/2 divided by 2 minus 2 divided by the root
n plus O (the negative power of n). From q (3, n) equal to n multiplied by p (3, n) and
A_n equal to n to the power of 3/2 multiplied by p (3, n), q (3, n) is equal to π to the
power of 3/2 divided by the square root n minus 2 divided by n plus O (n to the
negative power of 3/2). Certificate completed.
The negative 2 in Theorem 3.1 can be intuitively decomposed into two terms: the
interior point cubic term 2x 1 x 2 x gives a positive first-order expansion integral J equal
to 1 after scale transformation; Truncation of three coordinate planes, each contributing
negative 1 divided by the root n, results in a total of negative 3 divided by the root n.
The two terms are added together to obtain negative 2 divided by the root n. If the
cubic term is ignored and only the scale limit of the quadratic principal term is used,
the constant C will be mistakenly obtained and the negative sign of the second-order
term will be missed; If only the integral of the full positive quadrant is calculated
without handling the truncation of the cube, it will result in the error of dividing
positive 1 by the root n. Both terms must be calculated at the same scale, which is also
a structural content that the second-order expansion has more than the first-order limit.
3.5
Two candidate endpoints closed form
Theorem 3.2 (Closed form for endpoints of two candidates and odd voters; L2; Proven+
Measured) states that for any k greater than or equal to 1, the fixed probability of
winning for two candidates satisfies: when k is odd, p (k, 2) equals 1/2; When k is an
even number equal to 2m,
P (2m, 2) is equal to 1/2 multiplied by bracket 1 minus C (2m, m) divided by 2 to the
power of 2m.
[ Verified ]
The meaning of saving: When there are two candidates, the probability of odd voters is
1/2, and when there are even numbers k=2m, it is equal to (1 −C (2m, m)/2 ^ (2m))/
2. The endpoint values can be accurately calculated/easily misunderstood as: treating
even number voters as 1/2 and ignoring the central binomial term.
prove. When n equals 2, there are only two candidates, a and b. Fixing a as the winner
is equivalent to having more than half of k independent and evenly distributed voters
12
rank a before b. When k is odd, the preference distributions of a and b are completely
symmetrical, and there is no tie, so the probabilities of the two events are equal and
sum to one, and p (k, 2) is equal to 1/2. When k equals 2m, let Z be the number of
voters who prefer a, then Z follows a binomial distribution of parameters 2m and 1/2.
The probability of a winning is
P (2m, 2) is equal to the negative 2m power of 2 multiplied by the sum of j from m plus
1 to 2m, denoted as C (2m, j).
Based on the symmetry of binomial coefficients, the sum of j from m plus 1 to 2m is
equal to half of (2m power of 2 minus C (2m, m)). Substitute and simplify to obtain
P (2m, 2) is equal to 1/2 multiplied by bracket 1 minus C (2m, m) divided by 2 to the
power of 2m.
Take m as 1, 2 to the power of 2m as 4, C (2,1) as 2, 1 minus 2/4 equals 1/2, then
multiply by 1/2 to obtain 1/4. Take m as 2, C (4,2) as 6, 2 to the fourth power of 16, 1
minus 6/16 equals 5/8, then multiply by 1/2 to obtain 5/16. Take m as 3, C (6,3) as 20,
2 to the power of 6 as 64, 1 minus 20/64 equals 11/16, then multiply by 1/2 to obtain
11/32. Certificate completed.
Theorem 3.2 states that the probability of a fixed candidate winning is strictly less than
1/2 for even numbered voters, and it monotonically increases towards 1/2 as the
number of voters increases; The difference of 1 minus 2p (2m, 2) is exactly equal to the
central binomial coefficient divided by 2 to the power of 2m. This closed form is
asymptotically complementary to Theorem 3.1: the former fixes the endpoint behavior
of the number of voters k, while the latter fixes the second-order behavior of the
number of voters n approaching infinity when k equals 3.
3.6
Precise scores and asymptotic readings for three voters
Table 1 provides the exact rational values of p (3, n) that are consistent item by item
between the main script and the independent script. All scores are generated by exact
integration of polynomial powers without floating-point approximation; The
independent script follows the Boolean point M ö bius inversion and integer base
encoding path, and the results are the same for each string.
Table 1: Exact Values of p(3, n) for n = 2 to 10
n
p(3, n)
n
p(3, n)
2
1/2
7
33569/308700
3
17/54
8
67/735
4
2/9
9
13913/178605
5
21/125
10
67079/992250
6
359/2700
—
—
Table 2 provides estimates of A_n and second-order residuals for n=20, 40, and 80. C
is equal to π to the power of 3/2 divided by 2, which is approximately 2.784164. The
last column in the table is the product of the root n and the parentheses A_n minus C.
Theorem 3.1 predicts that it tends towards negative 2, and the values in the table
gradually approach negative 2 from negative 2.0446, consistent with the direction of
second-order expansion. The floating-point value with n equal to 80 is further cross
checked by an independent script using Gauss Legendre numerical integration, and the
difference between it and the exact convolution value is less than 10 to the negative 6th
power.
13
Table 2: Second-Order Residual Readings for Three-Voter Asymptotics
n
Floating approximation
of p(3, n)
An = n3/2p(3, n)
√n(An −C)
20
0.026016
2.326984
−2.044571
40
0.009731
2.461872
−2.038357
80
0.003574
2.557140
−2.030567
The finite reading does not replace the proof of Theorem 3.1, only confirms the
unfolding direction and sign. The negative sign in the table indicates that A_n
approaches C from below, and as n increases, the root n multiplication error tends
towards negative 2; If the second-order coefficient is positive 2 or 0, the last column in
the table should approach or approach zero from the positive side, which does not
match the exact reading.
3.7
Explicit Bilateral Boundaries of Two Candidate Probability
Theorem 3.2 fully reduces the probability of two candidates for even voters to the
central binomial ratio a_m, which is equal to C (2m, m) divided by 2 to the power of
2m. Below, we use elementary recursion to give the two-sided bounds of a_m, thus
obtaining the explicit velocity of p (2m, 2) approaching 1/2. This boundary only uses
ratio recursion and induction methods, without relying on Stirling’s formula or
numerical integration.
Lemma 3.4 (Elementary Bilateral Boundaries of the Central Binomial Ratio) For any
integer m greater than or equal to 1, denote a_m as C (2m, m) divided by 2 to the
power of 2m. then
Generator budget and positive-weight covering
Union-closed family
Generator budget
Extremal family
Covering spectrum
The generator budget bounds the family size, and extremal
families determine the positive-weight covering spectrum.
• family
• budget
• extremal
• spectrum
Figure 2: The generator budget bounds the family size, and extremal families determine the
positive-weight covering spectrum.
4
Divide 1 by 2. The root number m should not exceed a_m.
Divide 1 by 2m below the root number and add 1.
[ Verified ]
14
The meaning of preservation: The central binomial ratio a_m=C (2m, m)/2 ^ (2m)
satisfies the elementary bipartite boundary of 1/(2 √m) ≤a_m ≤1/√(2m+1), which
is easily misinterpreted as treating Stirling asymptotic only as an equivalent quantity
and ignoring the explicit boundary that holds for each finite m.
prove. Directly calculate that a_1 is equal to 1/2, which satisfies the lower bound equal
sign and is less than the upper bound of 1/root 3. For m greater than or equal to 1, a
recursive equation can be obtained by dividing the factorial expression
A_ {m+1} is equal to a_m multiplied by (2m plus 1) divided by (2m plus 2).
Prove the upper bound first. Assuming that a_m does not exceed 1/root, add 1 to 2m.
By recursion, a_ {m+1} does not exceed 2m plus 1 divided by (2m plus 2) below the
root sign. To ensure that it does not exceed 2 meters plus 3 below 1/root, simply
compare the squares of both sides, which is equivalent to (2 meters plus 1) (2 meters
plus 3) not exceeding the square of (2 meters plus 2); The inequality holds that the left
side is equal to 4m 2 plus 8m plus 3, and the right side is equal to 4m 2 plus 8m plus 4.
The upper bound of induction holds for all m.
Further prove the lower bound. Let a_m be greater than or equal to 1 divided by 2
root signs m. By recursion, a_ {m+1} is greater than or equal to (2m plus 1) divided
by (2m plus 2) multiplied by 1 divided by 2 root signs m. To make it greater than or
equal to 1 divided by 2 root signs, m plus 1 only needs to be greater than or equal to
(2m plus 2) root signs m. The two sides are positive, and after squaring, the difference
is (4m 2 plus 4m plus 1) (m plus 1) minus (4m 2 plus 8m plus 4) m, simplified as m plus
1 is greater than 0. Therefore, the inequality holds, and the lower bound of induction
holds for all m. Certificate completed.
Inference 3.3 (Explicit Bilateral Boundaries of Two Candidate Probability): For any m
greater than or equal to 1, the probability of two candidate even voters satisfies
1/2 minus 1 divided by 2 roots, 2m plus 1 not exceeding p (2m, 2) not exceeding 1/2
minus 1 divided by 4 roots m.
[ Verified ]
The meaning of saving: The probability of two candidates with even numbers of voters
satisfies the explicit upper and lower bounds derived from the two-sided bounds of
a_m, and this bound holds for each finite m/is easily misinterpreted as: treating the
asymptotic equivalent 1/(2 √(π m)) as an exact equation for all m.
prove. According to Theorem 3.2, p (2m, 2) is equal to 1/2 minus half of a_m.
Substituting the lower and upper bounds of Lemma 3.4 separately yields the inequality
on the left and right sides. Certificate completed.
Inference 3.3 indicates that a_m strictly decreases: the recursive ratio (2m+1)/(2m+2)
is strictly less than 1. Therefore, p (2m, 2) strictly increases with m and tends towards
1/2 from below, and the error of 1/2 minus p (2m, 2) is less than or equal to 1 divided
by 4 root signs m. When m is equal to 1, the upper bound is 1/4, and the lower bound
is 1/2 minus 1/(2 root signs 3), which is approximately 0.211325. The exact value of 1/
4 is taken to the upper bound; When m is equal to 2, the lower bound is 1/2 minus 1/(2
with root sign 5), which is approximately 0.276393. The upper bound is 1/2 minus 1/(4
with root sign 2), which is approximately 0.323223. The exact value of 5/16 is 0.3125,
which falls within this range; When m equals 3, the lower bound is approximately
0.311018, the upper bound is approximately 0.355662, and the exact value of 11/32 is
0.34375, which also falls within this range. When m is large, both the lower and upper
bounds decay to the negative 1/2 power of m, consistent with the classical order of the
central binomial coefficients, but only integer recursion is used here.
15
5
Extreme value classification of generating budgets 2n −3
5.1
The minimum number of generating elements is equal to the join
irreducible element number
In this chapter, we fix n to be greater than or equal to the set X. According to Lemma
2.1, H can be generated from up to m sets if and only if j (H) does not exceed m.
Therefore, to prove Theorem 4.1, we only need to prove the cardinality upper bound
and characterize the equal sign under the assumption that j (H) does not exceed 2n −3.
Let H be a true and closed family, that is, H is not equal to the power X of 2. Write K
to the power of 2 minus H as the complement. H is finite and closed, equivalent to no
set in K being written as the union of two elements in H. This equivalent statement is
particularly convenient when the complement cardinality is small: if K has only one
element, it can be split into two true subsets for any missing set of size not less than 2,
and both true subsets belong to H, which is contradictory; Therefore, the only missing
set can only be a single point set. Based on this, the system can handle cases where the
cardinality of K is 1 and 2.
5.2
Structure of Supplementing as One or Two Lines
Lemma 4.1 (Single Deficiency Family): Let H be equal to the power of 2 minus a set M,
and H is finite and closed. Then M must be a single point set, and j (H) is equal to 2n
−2.
[ Verified ]
The meaning of preservation: A single missing family H=2 ^ X \ {M} is closed if and
only if M={x} is a single point, at which point j (H)=2n −2/is easily misinterpreted
as: assuming that any non empty set can be kept closed if it is missing, or mistaking
the value of j for 2n −1.
prove. If M contains at least two elements and x belongs to M, let A be equal to M
minus x, and B be equal to the single point set x. Both A and B are true subsets of M
and non empty (if A is empty, M only contains x, which contradicts at least two
elements), so A and B belong to H, and A and B are equal to M and belong to H, which
is contradictory. Therefore, M is equal to the single point set x. At this point, there are
exactly two types of join irreducible elements in H: the single point set u without x,
with a total of n-1; And the sum of binary sets x and u, where u is not equal to x,
totaling n-1. The former category is obviously irreconcilable; If the latter type is
written as the sum of two H elements, in order to obtain x, one element must contain x,
and the element with the smallest x in H is the sum of x and a single point, so it is
irreducible. The remaining H elements can be combined into the above two categories.
Therefore, j (H) is equal to 2n −2. Certificate completed.
Lemma 4.2 (Binary Classification of Double Deficiency Families) states that H is equal
to the power X of 2 minus two different sets A and B, and H is finite and closed. There
are exactly two possibilities: first, both A and B are single point sets; Secondly, one of
them is a single point set {x}, and the other is a binary set containing x. Conversely,
both types of complements are given and closed families.
[ Verified ]
The meaning of preservation: There are only two types of complements for a doubly
deficient and closed family: two single points, or a single point along with its binary set
containing it; Conversely, both types are closed/easily misinterpreted as: missing the
16
intersection condition of a binary set must include that single point, or treating two
disjoint binary sets as valid double deficient families.
prove. Prove that the size of both A and B does not exceed 2. If a missing set M
contains at least three elements, then for each x, it belongs to M. The subset M minus x
contains at least two elements and is strictly less than M. In the set family {M minus x:
x belongs to M}, at most one is equal to the other missing set (because there is only one
of the two different missing sets); When M has at least 3 elements, at least two different
x and y can be taken so that subtracting x from M and subtracting y from M do not
equal another missing set, and therefore both belong to H. The sum of the two is equal
to M because x is not equal to y and M contains at least 3 elements. This contradicts
the fact that M does not belong to H. Therefore, the maximum size of each missing set
is 2.
If both A and B are binary sets, let A contain two different elements, x and y. The size
of its subsets {x} and {y} are both less than 2, so they cannot be equal to B and are
not equal to A, therefore they both belong to H; the sum of the two is equal to A,
which is contradictory. Therefore, it is impossible for both to be binary sets. If one of A
and B is a binary set A containing x and y, and the other is a single point set {z}. If z
is not in A, then {x} and {y} are not equal to the two missing sets, so they belong to H
and are not equal to A, which is contradictory; So z belongs to A. If both A and B are
single point sets, then it belongs to the first scenario. Conversely, if two missing sets are
both single point sets, and the sum of any two H elements is equal to one of the single
point sets, then both elements must be the single point set itself, but the single point
set is not in H, which is contradictory; If a missing set is a single point {x} and another
is a binary set containing x, and the sum of any two H elements equals the binary set,
then one of the true subsets containing x is required, and H does not contain any true
subsets containing x in the binary set (x itself is missing), which is contradictory. So
both categories are closed. Certificate completed.
Lemma 4.3 (join irreducible numbers of doubly deficient families) In both cases of
Lemma 4.2, if both missing sets are single point sets, then j (H) is equal to 3n-5; If the
missing set is {x} and the binary set {x, y} containing x, then j (H) is equal to 2n −3.
[ Verified ]
The meaning of saving: The joint irreducible elements of the two types of complements
in the double deficiency family are 3n-5 (two single points) and 2n −3 (a single point
plus a binary set containing points), respectively. It is easy to misunderstand as
swapping the values of the two types of j, or assuming that the j value only depends on
the number of missing sets.
prove. ( ’1’ ) Let the missing set be a single point {a} and {b}, where a is not equal to
b. Consider the following elements: a single point set {u} without a or b, totaling n-2;
Binary sets {a, u} and {b, u}, where u does not contain a, b, and has n −2 each; And
one binary set {a, b}. They all belong to H, and each one is a join irreducible element:
a single element set is obvious; The true subsets of the binary set {a, b} only have
empty sets, two missing single point sets, and themselves, and cannot be generated by
combining two true H subsets; The binary set {a, u} has only a missing true subset {a}
containing a, and a true subset without a has only {u}. The two cannot be combined to
produce a. The remaining H elements can be separated: sets without a or b and with a
size of at least 2 can be separated into several single points; Split a set containing a but
not b and with a size of at least 3 into {a, u} and another single point without a, b;
Symmetric with b but without a; A set containing both a and b, with a size of at least
17
3, is split into {a, b} and another single point. So the total is 3 times n minus 5.
( ’2’ ) Let the missing set be {x} and {x, y}, where y is not equal to x. Consider the
following elements: all single point sets {u} without x, totaling n-1; And the binary set
{x, u}, where u is neither equal to x nor equal to y, totaling n-2. They all belong to H
and are irreducible: the former category is obvious; If the latter type is split into two
true H subsets containing x, there must be a missing {x} or another element containing
x; In {x, u}, except for x, there is only u, so the only possible splitting method is {x}
and {u}, but {x} is not in H. All other H elements can be split: sets without x can be
split into single points; Splitting a set containing x, y, and another z into {x, z} and
{y}; A set containing x but not y and containing at least two other elements is split into
{x, u} and another single point. The total number is n minus 1 plus n minus 2, which is
2n −3. Certificate completed.
5.3
Proof of Theorem 4.1
Theorem 4.1 (The extremum of budget 2n −3 and the standard form of the equal sign;
L4; Proven+Measured) Let n be greater than or equal to 3, X be an n-ary set, H be a
power of 2, contain an empty set and be finite and closed, and H not be a power of 2. If
j (H) does not exceed 2n −3, then | H | does not exceed the nth power of 2 minus 2.
The equal sign holds if and only if x belongs to X and the binary subset Y belongs to X
and x belongs to Y, such that H is equal to the power X of 2 minus the set family {{x},
Y}. There are a total of n times n-1 standard forms, each with exactly 2n −3 non-zero
join −irreducible elements.
[ Verified ]
The meaning of preservation: When n ≥3, if the true closed family satisfies j (H) ≤2n
−3, then | H | ≤2 ^ n −2; If and only if {x} and {x, y} are missing, and the quantity
is n (n-1), it can be easily misinterpreted as: treating the budget upper bound 2n −3
as the cardinality upper bound, or treating the equal sign family as any binary
deficiency family.
prove. Prove the upper bound first. Because H is a true and closed family, the
complement K is not empty. If the cardinality of K is at least 3, then the nth power of |
H | not exceeding 2 minus 3, and of course, the nth power not exceeding 2 minus 2. If
the cardinality of K is equal to 1, according to Lemma 4.1, j (H) is equal to 2n −2.
When n is greater than or equal to 3, 2n −2 is greater than 2n −3, which contradicts
the assumption that j (H) does not exceed 2n −3; Therefore, K cannot have only one
element. Therefore, it is only necessary to consider that the cardinality of K is equal to
2. According to Lemma 4.2, there are only two types of complements; According to
Lemma 4.3, the j of the first type (two single point deletions) is equal to 3n-5, and the j
of the second type (single point x and binary set deletions containing x) is equal to 2n
−3. When n is greater than or equal to 3, 3n-5 is greater than 2n −3 (with a
difference of n −2), so assuming j (H) does not exceed 2n −3, the first type is also
excluded. So the only family that can reach the nth power of | H | equal to 2 minus 2 is
the second type, which is the Xth power of H equal to 2 minus {{x}, {x, y}}.
Count the number of standard shapes again. Given that x belongs to X and y belongs
to X but y is not equal to x, the binary set Y is equal to {x, y} and contains x.
Different ordered pairs (x, y) give different missing families: x is uniquely determined by
the missing single point set, and y is uniquely determined by the difference between the
unique binary missing set and x. Conversely, each second type gives a unique ordered
pair. Therefore, there are n times n-1 standard shapes. According to Lemma 4.3, the
18
non-zero join irreducible elements of each standard form are exactly 2n −3, and the
cardinality is exactly 2 times the nth power minus 2. Therefore, all equal signs are
reached. Certificate completed.
Theorem 4.1 fills in the first grid near the upper end of the budget interval. Compared
with the two ends of the budget: if m does not exceed n-1 and the maximum cardinality
is 2 to the power of m, the equal sign is reached by the freely generated half grid; If m is
greater than or equal to 2n −2, the nth power of the maximum cardinality is 2 minus
1, and the equal sign is reached by the single vacancy family; In this article, m is equal
to 2n −3 grids, and the maximum cardinality is 2 multiplied by 2. The equal sign is
obtained by multiplying n by n −1 families of "a single point missing and a binary set
containing that point". When n is greater than or equal to 3, three grids are connected
to form a complete boundary sequence, and the join irreducibility of each grid is equal
to the lower bounds n, 2n −3, and 2n −2 of m, respectively.
Inference 4.1.1 (Comparison of n=3 and n=4) When n=3, the equal sign of budget 3 is
exactly the six standard forms H_ {x, y}, which are families lacking {x} and {x, y},
with cardinality 6 and j equal to 3. When n equals 4, the equal sign for budget 5 is
exactly 12 standard shapes of the same type, with a base of 14 and j equal to 5. The
two numbers 6 and 12 are the values of n (n-1) where n equals 3 and 4, respectively,
consistent with the census reading.
We need to explain the boundary situation where n equals 2. At this point, 2n −3
equals 1, and all true closed families whose j does not exceed 1 have a cardinality of 2 to
the power of 2 minus 2, which equals 2; But in addition to the two families of "missing
single points and binary sets containing them", the equal sign also includes the empty
set of families obtained by missing two single points, X}. The reason is that when n
equals 2, 3n-5 equals 1 and 2n −3, both types meet the budget requirements. Theorem
4.1 states that n is greater than or equal to 3 precisely to exclude this small dimensional
degradation; The complete count of n equal to 2 is given in the census table.
[ Verified ]
The meaning of saving: When n=3, the equal sign family base of budget 3 is 6 j=3,
Quantity 6; When n=4, the equal sign family base of budget 5 is 14 j=5, Quantity 12,
all given by n (n-1)/easily misinterpreted as: applying the range of n ≥3 in Theorem
4.1 to n=2, or assuming that the small dimensional boundary is completely consistent
with the general formula; There are also two equal sign cases of single point degradation
for n=2.
prove. In the equal sign classification of Theorem 4.1, take n=3 and n=4. The budget
of 2n −3 is 3 when n=3 and 5 when n=4; The equal sign family can only be standard
forms with missing {x} and {x, y} (x̸ = y), with a cardinality of 2 ^ n −2, j=2n −3,
and a quantity of n (n −1). Substitute n=3 to obtain cardinality 6 j=3, Quantity 6;
Substitute n=4 to obtain cardinality 14 j=5, Quantity 12; Consistent with direct census
readings. Certificate completed.
5.4
Complete classification and budget equivalence of the three deficient
clans
This section advances the size of the complement from 2 to 3 and provides a complete
proof of Theorem 4.2. Let K be equal to the power X of 2 minus H, | K | be equal to 3,
and H is finite and closed. The core difficulty lies in first limiting the size of each
missing set, then classifying them according to the number of missing single points and
missing binary sets, and finally accurately calculating the join irreducible number for
19
each class. Complete these three steps in sequence using the following three lemmas.
Lemma 4.4 (Size Limitation of Three Deficiency Families): Let K contain three different
non empty sets, where H is equal to the power X of 2 minus K and is finite and closed.
The size of each set in K is at most 2.
[ Verified ]
The meaning of saving: Each missing set in a three deficiency closed family can have a
maximum size of 2, and a size of at least 3 will conflict with the closure of the other two
missing sets/easily misinterpreted as: mistaking "at most 2" for "exactly 2", or ignoring
that a three deficiency set can contain a single point.
prove. Let M belong to K. If M contains at least 4 elements, then the ensemble family
{M minus x: x belongs to M} contains | M | distinct true subsets, each strictly less than
M. There are only two sets in K except for M, so at most two of them can be equal to
some M minus x. Therefore, there are at least two different elements x and y belonging
to M, so that M minus x and M minus y both belong to H. Since x is not equal to y, the
sum of the two is equal to M, which contradicts that M does not belong to H.
Therefore, | M | should not exceed 3.
If | M | is equal to 3, let M be equal to {a, b, c}. If at least two of the three binary
subsets of M belong to H, then the sum of these two binary subsets is equal to M, which
contradicts that M does not belong to H; Therefore, at least two binary subsets belong
to K. K has only three elements in total, so K must be composed of M and its two
binary subsets. Let’s consider these two binary subsets as {a, b} and {a, c}. At this
point, the three single point sets {a}, {b}, and {c} are not in K because the member
sizes of K are 3, 2, and 2, respectively, so they all belong to H. However, {a} and {b} are
equal to {a}, and b} belongs to K, which is contradictory. Therefore, it is impossible for
| M | to be equal to 3, and the size of all missing sets is at most 2. Certificate completed.
Lemma 4.5 (Four Types of Supplements of Three Deficiency Families) Under the
conditions of Lemma 4.4, K is exactly one of the following four types: the first type, K
is composed of three different single point sets; The second type, K is equal to {{a},
{b}, {a, b}}; The third type, K is equal to {{a}, {c}, {a, b}}, where a, b, and c are
different from each other; The fourth category, K is equal to {{s}, {s, a}, {s, b}}, where
s, a, and b are different from each other. Conversely, all four types of complements
make H finite and closed.
[ Verified ]
The meaning of preservation: The complement sets of a closed family with three
missing points can be divided into four categories: a binary set with three single points,
a binary set with two single points combined, a binary set with two single points
combined with only one of them, and a binary set with two common points added to
one single point. It is easy to misunderstand as: missing the single point of the third
category and only intersecting with the binary set at one point, or repeating the
counting of the second and third categories.
prove. If q is the number of binary sets in K, then the number of single point sets is 3
minus q. If q is equal to 0, K is three different single point sets, namely the first type;
At this point, if the sum of any two H elements is equal to a missing single point, then
both elements can only be empty sets or that single point, and that single point is not
in H, which is contradictory. Therefore, H is closed. If q is equal to 3, then there are no
missing single points in K; Any missing binary set P belongs to K, and its two subsets
are not in K, so they both belong to H. The sum of the two is equal to P, which is
contradictory. Therefore, it is impossible for q to be equal to 3.
20
If q is equal to 1, write K as {P, {a}, {b}}, where P is a binary set and a is not equal to
b. If P does not intersect with {a, b}, then neither of P’s two singleton subsets is equal
to {a} or {b}, and therefore both belong to H, and the sum of the two is equal to P,
which is contradictory. So P intersects with {a, b}. If the intersection size is 2, then P
equals {a, b}, obtaining the second class; If the intersection size is 1, let P contain a but
not b, then P is equal to {a, b ’} and b’ is not equal to a, b. Let b ’be c to obtain the
third category. In the second category, all non empty true subsets of the missing binary
set are exactly two missing single points, so there are no two elements in H that can be
merged into this binary set; A missing single point cannot be formed by the combination
of elements in H, so H is closed. In the third category, the H subset with missing binary
sets {a, b} only has empty sets and {b}, and the sum of the two cannot be equal to {a,
b}; The missing single point cannot be merged by elements in H, so H is closed.
If q is equal to 2, write K as {s}, P, Q}, where P and Q are different binary sets. If P
does not contain s, then the two subsets of single points in P are not missing single
points {s}, and therefore both belong to H. The sum of the two is equal to P, which is
contradictory. Therefore, both P and Q contain s, so P can be written as {s, a}, Q as
{s, b}, and a and b are different and not equal to s, resulting in the fourth category. On
the contrary, in the fourth category, the H subset with missing binary sets {s, a} only
has empty sets and {a}, and cannot be a set containing s; Similarly, {s, b}; The missing
single point {s} cannot be merged by elements in H, so H is closed. The four categories
are exhaustive and all are valid, and the lemma proves them.
Lemma 4.6 (Join Irreducible Elements of Three Deficiency Four Categories) In Lemma
4.5, among the four categories, the join irreducible elements of the first category are
4n-9; The second and third categories are both 3n-6; The fourth category is 2n −3.
[ Verified ]
The meaning of preservation: The join irreducible elements of the three missing and
four categories are 4n-9, 3n-6, 3n-6, and 2n-3 respectively. It is easy to misunderstand
as: mismatching the different structures of the second and third categories with
different j values, or mismatching the fourth category with 2n −2.
prove. Calculate by category. Type 1: Let K consist of a single point set {a}, {b}, {c},
denoted as S equals {a, b, c}. There are exactly two types of non-zero join irreducible
elements in H: single point sets without S elements, totaling n-3; And a binary set that
intersects with S at least at one point, the number of which is C (n, 2) minus C (n −3,
2), equal to 3n-6. The former is obviously irreconcilable; If the latter is of the form {s,
u} and s belongs to S, then any H true subset containing s can only be an empty set,
because {s} is missing, so it cannot be written as the sum of two strict H subsets.
Conversely, a single point without S can combine to form any set without S; Any set
that intersects with S and has a size of at least 3 can be written as the sum of several
binary sets. The total is n-3 plus 3n-6, which is 4n-9.
Type 2: Let K be equal to {{a}, {b}, {a, b}}, and let S be equal to {a, b}. The join
irreducible elements in H are: a single point set without S, totaling n-2; And the binary
sets {a, u} and {b, u}, where u does not belong to S and has n −2 each. The former is
obviously irreconcilable; The true subset containing a of {a, u} only has the missing
{a}, so it is irreducible. The same applies to {b, u}. The remaining H elements can be
split: sets without S can be split into single points; Split a set containing a but not b
and with a size of at least 2 into several {a, u}; Symmetric with b but without a; The
set containing both a and b, with a size of at least 3, is written as {a, u} and {b, u},
followed by the remaining single points. The total number is n-2 plus 2n −4, which is
21
3n-6.
Category 3: Let K be equal to {{a}, {c}, {a, b}}, where a, b, and c are different from
each other, and let S be equal to {a, c}. The join irreducible elements in H are: a single
point set without S, totaling n-2; And all binary sets intersecting with S except for the
missing {a, b}. There are a total of 2n −3 binary sets intersecting with S. After
removing {a, b}, use 2n −4 sets; These binary sets all contain missing single points a
or c, so any true H subset containing that element can only be an empty set and
therefore irreducible. The remaining H elements can be separated: the set containing c
is written as several {c, u}; A set containing a but not c, if it contains b, use {a, u} and
single point {b}, where u is the element in the set other than a and b. If it does not
contain b, use {a, u} directly; Split the set without S into a single point. The total
number is n-2 plus 2n −4, which is 3n-6.
Category 4: Let K equal {{s}, {s, a}, {s, b}}, a not equal to b, and s not equal to a, b.
The join irreducible elements in H are: a single point set without s, totaling n-1; Binary
set {s, u}, where u does not belong to {s, a, b}, totaling n-3; And one ternary set {s, a,
b}. A single point without s is obviously irreducible; The true subset containing s in the
binary set {s, u} has only the missing {s}, so it is irreducible; Any true subset of the
ternary set {s, a, b} containing s does not belong to H because {s}, {s, a}, {s, b} are all
missing, and therefore it cannot be derived from two strict subsets of H. The remaining
H elements can be disassembled: sets without s can be split into single points; The set
containing s and having elements u that are not in {a, b} is written as the sum of
several {s, u} and other single points; The H element that contains s and is included in
{s, a, b} only has an empty set and {s, a, b} itself. The total number is n −1 plus n −
3 plus 1, which is 2n −3. Certificate completed.
Theorem 4.2 (Complete classification of three deficient families equals budget; L4;
Proven+Measured): Let n be greater than or equal to 4, X be an n-ary set, H be a
power of 2 minus K, K contain three different non empty sets, and H contain an empty
set that is finite and closed. Then K is exactly one of the following four categories: the
first category, K is composed of three different single point sets, where j (H) is equal to
4n-9; The second type, K consists of a binary set and its two singleton subsets, where j
(H) is equal to 3n-6; The third type, K consists of a binary set and two single point
sets, where the binary set contains exactly one of these two single points, and j (H) is
equal to 3n-6; The fourth type, K consists of the same single point s and two binary sets
containing s, where j (H) is equal to 2n −3. The fourth category has n times n-1 times
n-2 divided by 2, and the first three categories all satisfy that j (H) is greater than 2n −
3. Therefore, when n is greater than or equal to 4, the three deficient and closed family
satisfies that j (H) does not exceed 2n −3 if and only if it belongs to the fourth class;
At this point, its cardinality is equal to the nth power of 2 minus 3, and j (H) is exactly
2n −3.
[ Verified ]
The meaning of preservation: When n ≥4, the three deficient and closed families are
precisely divided into four categories, with j values of 4n-9, 3n-6 (two categories), and
2n −3, respectively. Each category is given a corresponding count/easily
misunderstood as: merging the second and third categories of the four categories, or
assuming that the j values of all three deficient families are the same.
Proof of Theorem 4.2. According to Lemma 4.4, each set in K has a maximum size of 2;
According to Lemma 4.5, K falls into one of the four categories; According to Lemma
4.6, the four types of j are 4n-9, 3n-6, 3n-6, and 2n-3, respectively. When n is greater
22
than or equal to 4, subtracting 2n −3 from 4n-9 equals 2n −6, which is greater than 0.
Subtracting 2n −3 from 3n-6 equals n −3, which is greater than 0. Therefore, j in the
first three classes is strictly greater than 2n −3. Only the fourth class satisfies that j
does not exceed 2n −3 and is equal at this time. The fourth type of counting is as
follows: first select the menu point s, there are a total of n types; Select a binary subset
{a, b} from the n-1 elements of X except s, totaling C (n-1, 2) types; Different choices
give different missing families, because the missing single point uniquely determines s,
and the two missing binary sets uniquely determine {a, b}. Therefore, there are n times
C (n −1,2) in the fourth category, that is, n times n −1 times n −2 divided by 2.
Each such family has a cardinality equal to the nth power of 2 minus 3, and according
to Lemma 4.6, j equals 2n −3. Certificate completed.
Theorem 4.2 provides the next layer structure under a budget of 2n −3. Theorem 4.1
states that under this budget, the maximum cardinality is the nth power of 2 minus 2,
and only the standard forms of two sets are missing; Theorem 4.2 states that on the nth
power of the second layer 2 minus 3, only the star shaped vacancy family reaches the
budget lower bound, with a total of n (n-1) (n-2)/2, while the other three types of three
vacancy families, although also missing three sets, require strictly more generators.
Specifically, when n is greater than or equal to 4, there are no closed families where j is
strictly less than 2n −3 and the complement size is 3, nor are there any non star triple
deficient families where j is equal to 2n −3. This extends the equal sign uniqueness of
Theorem 4.1 downwards by one layer.
Inference 4.2.1 (Minimum Budget of Three Deficiency Layers): Let n be greater than or
equal to 4, and H be a closed family of three deficiency layers, that is, the size of the
complement set is equal to 3. Then j (H) is at least 2n −3; The equal sign holds if and
only if the missing set of H is {{s}, {s, a}, {s, b}} and s, a, b are different from each
other.
[ Verified ]
The meaning of saving: When n ≥4, any three deficient and closed family j ≥2n −3,
the equal sign is only if the complement set is a single point and two common point
binary sets/easily misunderstood as: assuming that all three deficient families can reach
2n −3, or misinterpreting the equal sign family as a shape outside of any fourth class
labeled copy.
prove. According to Theorem 4.2, the j values for the four types of complements are
4n-9, 3n-6, 3n-6, and 2n-3, respectively; When n is greater than or equal to 4, the first
three numbers are strictly greater than 2n −3, and only the fourth category takes an
equal sign. The form and counting of the fourth category have been given by Theorem
4.2. Certificate completed.
5.5
Four Element Critical Budget Census Readings
Proposition 4.3 (Four Element Critical Budget Census Readings; Measured; A complete
enumeration of all 2480 closed families containing empty sets with n equal to 4 using a
census method yields the following reading: filtered by j (H) not exceeding 4 and H
being a true family, with a maximum cardinality of 12, exactly 12 families are reached,
and all 12 families are near top standard forms H {s, t} equal to {A contained in X: t
belongs to A containing s belonging to A}, corresponding to 12 ordered pairs (s, t). As
a comparison, when j (H) does not exceed 5 and H is a true family, the maximum
cardinality is 14, and exactly 12 families have reached it, all of which are standard
forms of Theorem 4.1’s "single point missing and binary set containing it". When n
23
equals 3, all 61 families are closed, and the maximum cardinality of the true families
according to the budget of 0, 1, 2, and 3 is 1, 2, 4, and 6, respectively; When n equals 4,
the maximum cardinality of the true family based on budget 0, 1, 2, 3, and 4 is 1, 2, 4,
8, and 12, respectively.
The above proposition is a census type reading and does not undertake the deductive
proof of the main theorem. It is only used to confirm the numerical boundary of
Theorem 4.1 at n=3 and 4 and its connection with the near top family. All subfamilies
containing empty sets of 2 to the power of 15 are checked for closure and joint
irreducible elements are calculated for each family in both scripts; Two sets of
implementations use bit mask closures and set lower bounds to enumerate the total
numbers 2480 and 61, as well as all j distributions, which are completely consistent. A
finer cardinality distribution is also compared item by item with Theorem 4.2: when n
equals 4, j equals 5, and the 12 families of cardinality 13 are the fourth type of star
deficient family, with a quantity of 4 multiplied by C (3,2) equal to 12; The 30 families
with j equal to 6 and cardinality 13 consist of 6 from the second category and 24 from
the third category. The number C (4,2) is equal to 30 when added to 4 times 3 times 2;
The four families with j equal to 7 and cardinality 13 belong to the first category, and
the quantity C (4,3) is equal to 4. The three types of quantities match the numbers 30
and 4 one by one, indicating that the join irreducible formula for the three missing and
four types is not omitted in a complete enumeration with n equal to 4.
Measurement
The meaning of saving: A complete enumeration of 2480 closed families containing
empty sets for n=4, providing the maximum cardinality and reachability for budgets j
≤4 and j ≤5, consistent with the equal sign family of Theorem 4.1/easily
misinterpreted as: treating the census readings of finite n=4 as a general proof for all n.
5.6
Small budget and structural inference
Inference 4.3.1 (Strict Hierarchy of Generating Meta Budget) For n greater than or
equal to 3, if H is a true closed family and j (H) does not exceed 2n −3, then | H | is
reduced by 2 to the nth power of 2; If | H | is equal to the nth power of 2 minus 2, then
j (H) is exactly equal to 2n −3. Therefore, there is no family where the cardinality is
equal to 2 multiplied by 2 and j (H) is less than 2n −3.
[ Verified ]
The meaning of preservation: If j ≤2n −3 in a true closed family, then | H | ≤2 ^ n −
2; When reaching 2 ^ n −2, there must be j=2n −3, and there is no equal sign family
for smaller generator budgets. It is easy to misunderstand as mixing the upper bound of
the cardinality and the lower bound of the budget into a two-way equation, ignoring the
fact that the cardinality is smaller when the budget is smaller.
prove. If | H | is equal to the nth power of 2 minus 2, then the size of the complement is
2. According to Lemma 4.2, there are only two types of complements; According to
Lemma 4.3, the two types of j are 3n-5 and 2n-3, respectively. If j does not exceed 2n −
3, then the first type is impossible (3n −5 is greater than 2n −3 when n is greater
than or equal to 3), and the second type j is exactly equal to 2n −3. Cannot be
smaller. Certificate completed.
Inference 4.3.2 (Extreme structural uniqueness of budget 2n −3) If H is a true closed
family, j (H) is equal to 2n −3, and | H | is equal to the nth power of 2 minus 2, then
there exists a unique ordered pair (x, y) (x is not equal to y) that subtracts {{x}, {x,
y}} from the Xth power of H equal to 2. In other words, the equal sign family has only
24
one isomorphic type under object re labeling, and there are exactly n (n-1) different
labeled implementations on a given X.
[ Verified ]
The meaning of preservation: True and closed families that reach | H |=2 ^ n −2 and
j=2n −3 are unique under re labeling, all of which are standard forms with missing {x}
and {x, y} (x̸ = y). Given a total of n (n −1) on X, they are easily misread as: reading
uniqueness as fixed point by point, or miscalculating ordered pair counting as C (n, 2).
prove. The uniqueness is determined by the missing single point set x, and then by the
unique binary missing set y; the isomorphism type is obtained by sending (x, y) to a
standard ordered pair. Different ordered pairs (x, y) and (x ’, y’) give the same missing
family if and only if {x} equals {x ’} and {x, y} equals {x’, y ’}, which forces x to be
equal to x’ and y to be equal to y ’. So there are exactly n (n-1). Certificate completed.
6
Full capacity spectrum and stability covered by 5
high-dimensional positive weights
6.1
Lower bound of hyperplane capacity
Lemma 5.1 (Capacity Lower bound): Let P be contained in a d-dimensional Euclidean
space, where | P | is equal to s. Let h (P) be the maximum number of intersections
between P and any affine hyperplane. Then any weight family that covers P must
include at least the sum of s divided by h (P) to obtain the entire weight, and this
conclusion holds for both strict positive weights and arbitrary symbolic weights.
[ Verified ]
The meaning of preservation: Any weight family that covers P has at least ceil (s/h (P)
) weights, and this lower bound holds for both strict positive weights and arbitrary
symbolic weights. It is easy to misinterpret as: treating this lower bound as always
achievable or as a symbol weight that can break through capacity limitations.
prove. Take any non-zero weight w. The maximum point set P_w is contained in the
affine hyperplane {z: the product of w points and z equals the maximum value}, because
w is non-zero. This equation defines a true hyperplane. Therefore, | P_w | does not
exceed h (P). If the weight family of w 1,..., w_r covers all P, then P is included in the
union of these P_ {w_j}, so s does not exceed r multiplied by h (P), i.e. r is at least the
integer of s divided by h (P). Positive weight is only a special case of symbolic weight,
so the same boundary holds for two types of coverage numbers. Certificate completed.
Lemma 5.1 fully attributes the coverage lower bound to the hyperplane capacity h (P).
If the point set comes from a d-dimensional parabolic elevation, then h (P) is equal to
the maximum number of points where an affine hyperplane intersects a sphere in (d-1)
dimensional space X. Construct a clustered general position X with a specified capacity
h.
6.2
Cluster General Position Lemma
Lemma 5.2 (Construction of Cluster General Positions) Let d be greater than or equal
to 3, s be greater than or equal to d, and h be an integer that satisfies d is less than or
equal to h and less than or equal to s. Let k be equal to s divided by h, rounded to the
nearest integer. Divide s into k positive integer clusters with sizes a 1, a_k, Each one
25
should not exceed h, and at least one should be equal to h (for example, subtracting 1
from the first k takes h, and taking the remaining positive integer from the last k). In
(d-1) dimensional Euclidean space, k non intersecting spheres S 1 can be taken, S_k,
And take a_j points on S j to form X, so that the following two conditions hold: first,
any affine hyperplane in (d-1) dimensional Euclidean space contains at most d-1 points
in X; Secondly, any sphere that is not equal to a certain S j can contain at most d
points in X, and S j exactly contains a set of a_j points in this cluster.
[ Verified ]
The meaning of saving: for d ≥3, s ≥d, d ≤h ≤s, s can be divided into k=ceil (s/h)
clusters and k spheres can be constructed in R ^ (d −1), so that the cluster size
distribution, hyperplane capacity, and coverage are controlled simultaneously/easily
misread as: treating clustering construction as simply placing the center of the sphere
arbitrarily, ignoring the general position and upper limit of cluster size across clusters.
prove. First, take k non intersecting spherical surfaces with centers z_j and radii r_j,
and all center coordinates must be strictly positive, with the spherical surfaces
completely falling within the positive quadrant coordinate range; Not crossing pairs can
be achieved by gradually moving the center of the ball along the first coordinate axis,
with a sufficiently small radius. Select points from X one by one on each sphere and
point by point. Assuming there is already a finite set of points X 0, we need to select a
new point y on the current sphere S 0 j. The bad condition that needs to be avoided is
that y falls within an affine package of at most d −1 points in X 0 (the dimension of
the affine package is at most d −2, so that the new point is still affine with at most d
other points); Or y falls on a sphere determined by d points in X 0 (assuming by
induction that these d points are affine independent and the sphere is unique). Each
bad condition gives a true subset on S2: the intersection between a sphere and a low
dimensional affine package is an empty set, point, or low dimensional sphere, which is
not equal to the entire S2; If the sphere determined by d points does not contain the
whole S j, then the intersection with S j is at most a sphere of dimension d −2; If all d
points selected come from the current cluster S2j, then the sphere determined by them
is the surface of S2j itself. In this case, it is allowed for y to belong to S2j and does not
constitute a bad condition. A finite number of low dimensional subsets cannot cover the
entire sphere S2j, so y can be chosen to avoid all bad conditions. Proceed point by point
until s points are reached. During the selection process, any affine hyperplane
containing d X points will be excluded when the last point is selected; Any sphere
containing d and 1 X point that is not equal to a cluster sphere will also be excluded
when the last point is selected, because the remaining d points cannot all come from the
current cluster (otherwise the only determining sphere would be the current cluster
sphere). Lemma proves.
Raise X in Lemma 5.2 as a paraboloid: take p (x) equal to (x, C minus | x | | 2), where
C is greater than 1 plus the maximum | | x | | 2. According to the identity equation in
Section 2.3, the intersection between an affine hyperplane in d-dimensional Euclidean
space and a set of lifting points P corresponds to an affine hyperplane in X when the
final coordinate coefficient c in the hyperplane equation is equal to 0, with no more than
d-1 points; When c is not equal to 0, it corresponds to a sphere in X, with no more than
max (d, the size of each cluster) equal to h, and reaching h because at least one cluster
has a size equal to h and its sphere is given a hyperplane. Therefore, h (P) is exactly
equal to h.
26
6.3
Proof of Theorem 5.1
Theorem 5.1 (Full Capacity Spectral Sharpness; L4; Proven+Measured): Let d be
greater than or equal to 3 and s be greater than or equal to d. For every integer h that
satisfies d is less than or equal to h and less than or equal to s, there exists a set P of s
distinct points contained in a d-dimensional Euclidean space, such that h (P) is equal to
h; Par (P) is equal to Supp (P) is equal to P; and each point has a strict positive weight
that makes it the unique maximization point; COV_SUP (P) is equal to COV_SGN
(P), which is equal to s divided by h and rounded up.
[ Verified ]
The meaning of saving: For any d ≥3 and d ≤h ≤s, there are s points that make each
hyperplane contain at most h points and indeed h points, Par=Supp=P, And the
positive weight support coverage number is exactly ceil (s/h)/which is easily
misinterpreted as: treating the capacity upper bound as automatically reached only by
general positions, ignoring the capacity saturation condition that contains exactly h
points.
prove. Construct X and cluster sphere S j according to Lemma 5.2, and elevate it to P
using a parabolic surface. As explained after Lemma 5.2, h (P) is equal to h. Let the
center of the jth cluster be z j and the radius be r j, and take the positive weight w j as
(2zj..., 2z_ {d −1, j}, 1). According to the identity equation in Section 2.3,
Multiplying w_j by p (x) equals C plus | | z_j | | 2 minus | | x −z_j | | 2.
Because the spheres of each cluster do not intersect with each other and the points of
the other clusters are outside of that sphere, the points with a constant in the above
equation are exactly the a_j points within the jth cluster, and the remaining points are
strictly smaller. Therefore, w_j is strictly positive weighted, and its maximum point set
on P happens to be the jth cluster. K weights w 1,..., w_k cover all P, so cov_stup (P)
does not exceed k. On the other hand, according to Lemma 5.1 and h (P) being equal
to h, cov_stup (P) and cov_stgn (P) are both not less than s divided by the upper
integer of h, that is, not less than k. Combining cov_stgn not exceeding cov_stup, the
three are equal, and cov_stup (P) is equal to cov_stgn (P) being equal to k.
Prove again that each point is uniquely supported by strict positive weights and Par is
equal to Supp and P. Each point within the cluster is on the sphere S2j, so it has been
maximized by strict positive weight w_j, so Supp (P) is equal to P; and Supp (P) is
contained within Par (P), so Par (P) is equal to P. To obtain a unique support, fix a
point x within the jth cluster. On the sphere S2j, the tangent plane gives the sphere a
strict support at x: if n is equal to x minus z_j, then for all other points x ’in the same
cluster, n points multiplied by x’ are strictly less than n points multiplied by x (because
the sphere is strictly convex). The improvement mapping on S2 is an affine mapping:
on the spherical equation | | x −z_j | | 2 equal to r 2, the second coordinate C minus | |
x | | 2 is a linear function of x. Therefore, there exists a linear functional M in
d-dimensional Euclidean space where the M point multiplied by p (x) is strictly greater
than the M point multiplied by p (x ’) for all other points in the same cluster. Let η be
sufficiently small to be greater than 0, so that w equals w_j plus η M. Since the
coordinates of w_j are strictly positive, the sufficiently small value of η still makes the
coordinates of w strictly positive; Within the cluster, the comparison of the constant
terms of multiplying p (x) by point w and multiplying p (x) by point w_j is equivalent
to the comparison of M, so x is uniquely maximal; Outside the cluster, w_j itself has a
strictly positive interval, and when η is sufficiently small, all out of cluster points
27
remain strictly less than x. Therefore, w is a strictly positive weight and uniquely
maximizes x on P. The theorem is proved.
Theorem 5.1 covers all integers of h from d to s at once. When h equals d, return to the
general position sharp boundary: the coverage number is s divided by d and rounded
up. When h equals s, all points are on the same cluster of spheres, with a coverage of 1,
which is the collapse of the common sphere. Interpolation is given for each h in the
middle: k is equal to s divided by h to obtain the entire weight, with each weight
covering h points in a cluster (the last cluster can have fewer than h points), and the
lower and upper bounds are equal for each h.
The proof of "each point is supported by a unique positive weight" in Theorem 5.1 also
provides a useful structural fact: under parabolic elevation, points on the same cluster
sphere fall into the same affine hyperplane H_j after elevation, and the elevation
mapping on this sphere is an affine mapping, so cluster points remain vertices of convex
hull in H_j. The positive weight w_j takes a constant value on the entire cluster; Make
a sufficiently small tilt along the direction of exposing a vertex within H_j, while
keeping the overall weight positive and leaving the unique maximum value for the
specified point. This tilted argument is also the source of the quantitative support
interval in the next section.
6.4
Quantitative stability radius
Theorem 5.2 (Quantitative Stable Radius of Support and Coverage; L3; Proven) In the
clustered construction of Theorem 5.1, denoted as P equals {p 1, p_s}, Each cluster size
does not exceed h, and each point pui carries a strict positive weight w_i (which can be
normalized to Euclidean norm equal to 1) such that pui is the unique maximization
point of w_i on P. Definition: δ is the minimum absolute value of the augmented
determinant ∆_S of the d plus 1-dimensional subset S that satisfies the condition of
"not included in the same cluster sphere", which is equal to det (the row vector of 1,
puj); The interval µ _i between each i is equal to the minimum value of the product of
w_i point and p-ui minus the maximum value {w_i point multiplied by p-uj: j is not
equal to i}; ∧is the maximum sum of the Euclidean norms obtained by taking partial
derivatives of all the aforementioned augmented determinants for each row. If Q is
equal to {q 1,..., q_2} and | | q_i minus p.ui | | is less than ϵ for all i, and ϵ is less than
the minimum of 1, δ divided by 2 ∧, and µ divided by 4, then h (Q) does not exceed h,
Par (Q) is equal to Supp (Q) is equal to Q, and cov_stup (Q) and cov_stgn (Q) are
both not less than s divided by h, rounded up.
[ Verified ]
The meaning of preservation: In a clustered configuration, the explicit stable radius is
given by the minimum value of the augmented determinant δ, the support weight gap µ,
and the cofactor constant ∧, so that sufficiently small perturbations still maintain
coverage and unique positive weight support for each point. This can be easily
misinterpreted as: reading the existence of an open neighborhood as any large
perturbation still stable, or ignoring the joint constraint of δ and µ.
prove. Divided into three steps. The first step is to control the determinant of all bad d
plus 1 tuples. For each d that is not included in the same cluster sphere, add 1 element
subset S, and the rows of matrix M2S are (1, puj). The determinant is linear for each
row, so when each row moves the vector ej and | | ej | | is less than ϵ, the change in the
determinant does not exceed ∧ϵ. Therefore, if ϵ is less than δ divided by 2 ∧, the
absolute value of the perturbed determinant is still greater than or equal to δ minus ∧ϵ
28
and greater than δ/2, especially not zero.
The second step is to control the capacity of the hyperplane. If there are d+1 points in
Q that fall on the same affine hyperplane, then the augmented determinant of the
corresponding subset S is zero. From the first step, such S must be contained within the
same cluster sphere. Each cluster size does not exceed h, so any affine hyperplane can
contain a maximum of h points in Q, i.e. h (Q) does not exceed h. According to Lemma
5.1, any weight family covering Q must be at least s divided by the upper part of h (Q),
so at least s divided by the upper part of h must be rounded; This lower bound holds
for both positive and symbolic weights.
Step three, control support and Pareto. For each i, fix w_i. According to Cauchy’s
inequality, for the perturbed point set, the multiplication of w_i by q_i minus the
multiplication of w_i by q_j is greater than or equal to the multiplication of w_i by
p0i minus the multiplication of w_i by pjj minus 2 ϵ. Since the norm of w_i is 1 and
the original interval is at least µ, if ϵ is less than µ divided by 4, then the difference on
the right side is at least µ minus 2. ϵ is greater than µ/2 and greater than zero.
Therefore, w_i remains strictly positive and maximizes q_i uniquely on Q. So Supp
(Q) contains Q, so Supp (Q) is equal to Q; and Supp (Q) is contained in Par (Q), so
Par (Q) is equal to Q.
Theorem 5.2 provides explicit radius rather than abstract existence. δ and ∧rely only
on a finite number of d plus first-order augmented determinants, while µ relies only on a
finite selection of support weights. All three are precisely computable rational numbers
in rational coordinate construction. It is inevitable that the radius decreases with the
degradation of the point set: when d plus one point approaches coplanarity, δ decreases;
When a point approaches the zero point of the support weight interval, µ decreases.
The theorem does not claim that radius is uniformly positive for all cluster
constructions, but rather provides verifiable positive lower bounds for each construction.
Theorem 5.2 also defines the boundary statement of H: under small perturbations, the
coverage lower bound and support set are maintained, but whether the equal sign itself
remains is not derived from the stability of the lower bound. The next section proves
that an equal sign is generally not an open condition.
6.5
Non openness of the equal sign of shared ball and single weight
Theorem 5.3 (Non Openness of Common Sphere Single Weight Equals; L2; Proven+
Measured) states that for any d greater than or equal to 3, there exists a set P
consisting of d and 1 point, which is contained in a d-dimensional Euclidean space such
that h (P) is equal to d plus 1, Par (P) is equal to Supp (P) is equal to P, and cov_Sup
(P) is equal to cov_Sgn (P) is equal to 1. If one of the points is moved in a direction
that is not parallel to its supporting hyperplane by a sufficiently small but non-zero
movement to obtain Q, then h (Q) does not exceed d, and therefore cov_Sup (Q) and
cov_Sgn (Q) are both not less than 2; And for sufficiently small movements, there is
still Par (Q) equal to Supp (Q) equal to Q.
[ Verified ]
The meaning of saving: There exists a d+1 point spherical configuration such that h=
d+1, Par=Supp=P, and cov_Sup=cov_Sgn=1; Moving a little along the tangential
direction can render the equal sign of support and coverage ineffective/easily
misinterpreted as: treating the equal sign of shared sphere and single weight as an open
property, or assuming that the capacity and coverage must be maintained
simultaneously after disturbance.
29
prove. In the (d-1) dimensional Euclidean space, take a sphere S with a center z
coordinate strictly positive and a radius of 1. Take d and add 1 point x 1,..., x_ {d+1}
on S to be in a general position, so that any d points are affine independent in the (d-1)
dimensional space; For example, adding one point to d on a sphere can avoid a finite
number of low dimensional hyperplanes determined by d points. Make P equal to their
parabolic elevation. Because all points are on the same sphere S, according to the
identity, the positive weight w 0 is equal to (2z..., 2z, 1) and takes a constant value on P
to maximize all points. Therefore, cov_stup (P) is equal to 1, and cov_stgn (P) is
equal to 1. The sphere is strictly convex, and each point x_i is uniquely exposed in the
tangent plane of the sphere; According to the tilted argument of Theorem 5.1, each
point is uniquely supported by a strict positive weight, so Supp (P) is equal to P and
Par (P) is equal to P. All d plus 1 points are coplanar on the hyperplane {p: w 0 points
multiplied by p equals a constant}, so h (P) is equal to d plus 1.
Now take the d-th point plus 1 point, p2 {d+1}, and move along the direction v that
satisfies the condition that the product of w 0 points by v is not equal to 0, so that q_
{d+1} (t) is equal to p2 {d+1} plus t v, while keeping the other points stationary. Let
Q (t) be the resulting set of points. This d plus 1 point falls within an affine hyperplane
if and only if the d plus 1 augmented determinant composed of rows (1, point
coordinates) is zero. The determinant, as a function of t, is a polynomial of degree and
is zero when t equals 0; The coefficient of the first term is equal to the determinant
obtained by replacing the last row with (0, v), and expanding it to the last row is a
multiple of w 0 point multiplied by v (because w 0 is the normal vector of the original
supporting hyperplane). If w 0 point multiplied by v is not equal to 0, then the
coefficient is non-zero. Therefore, if δ is greater than 0, then for all 0s less than | t | less
than δ, the determinant is not zero. At this point, adding one point to d is affine
independent and not contained in any affine hyperplane, so h (Q (t)) does not exceed d.
According to Lemma 5.1, any weight family that covers all d plus one point must at
least divide (d plus 1) by the sum of d to obtain the entire weight, which is two;
Therefore, both cov_Sup and cov_Sgn are not less than 2.
Finally, it should be noted that the supporting properties are maintained under small
movements. Each point psui has strict positive weight w_i unique support, and the
interval µ _i is greater than zero; Add one point movement | t | | v | | to the d-th point,
while keeping the other points stationary. If | t | is sufficiently small to make the
movement less than µ _ {d+1} divided by 4, then w_ {d+1} still uniquely maximizes
q_ {d+1} (t); The weights and intervals of the remaining points are not affected or can
be sufficiently small. Therefore, Par (Q (t)) equals Supp (Q (t)) equals Q (t). The
theorem is proven.
6.6
Rational geometry configuration and determinant reading
To verify the symbols and capacities of theorems 5.1 to 5.3, the main script constructs a
rational circle cluster on a plane where d equals 3. Take two circles with centers (3,3)
and (12,12) and radii of 1; Using rational parameterization, x equals the center plus (1
−t 2)/(1+t 2), y equals the center plus 2t/(1+t 2), and t equals 0, 1, 2, 3, 4, 5, 6, and
7. Table 3 shows two clusters of three points when s equals 6 and h equals 3; When s
equals 8 and h equals 4, only the first four parameters are taken for the two clusters of
four points. Two sets of scripts are used to perform complex calculations with different
center points and parameter sequences, and both pass the exact rational determinant
test for all three non collinear points and mixed non collinear circles.
30
Table 3: Construction of Rational Circular Clusters with d = 3
Configuration
First cluster coordinates
Second cluster coordinates
Inspection result
s = 6, h = 3
(4, 3), (3, 4), (12/5, 19/5)
(189/17, 212/17),
(144/13, 161/13),
(409/37, 456/37)
No three collinear; no mixed
four-point circle
s = 8, h = 4
(4, 3), (3, 4), (12/5, 19/5),
(11/5, 18/5)
(189/17, 212/17),
(144/13, 161/13),
(409/37, 456/37), (56/5, 63/5)
No three collinear; no mixed
four-point circle
After lifting the parabolic surface p (x) equal to (x 1, x 2, 2 minus x 1 2 minus x 2 2), the
center (3,3) corresponds to a positive weight w 1 equal to (6,6,1), and the center (12,12)
corresponds to a positive weight w 2 equal to (24,24,1). On the first cluster with s equal
to 6, the value of multiplying w 1 points by the lifting point is 19, while all points in the
second cluster are less than this value; On the second cluster, multiplying the w 2 point
by the lifting point equals 289, and all points in the first cluster are less than this value.
The accurate score verification result is consistent with the formula. The configuration
with s equal to 8 also satisfies that w 1 is constant at 19 in the first cluster and w 2 is
constant at 289 in the second cluster, and each is strictly greater than the other cluster.
Table 4 presents the four perturbation readings for Theorem 5.3. Take the four rational
points with parameters 0, 1, 2, and 3 on the unit circle of the center (3,3) as the
common circle configuration, where the augmented four point determinant is zero; Move
the first point (4,3) by one tenth to (41/10,3), the determinant becomes negative 21
divided by 1250, which is not equal to zero, and there are no three collinear points in
the set of four three points. At this point, the four points are not concentric, and h is at
most 3. The lower bound of the capacity gives a coverage of at least 4 divided by 3,
rounded to the nearest integer equal to 2, which is consistent with Theorem 5.3. The
independent script uses another center and another perturbation step to obtain a
non-zero determinant negative 272 divided by 11025.
Table 4: Determinants of the Four-Point Cospherical Configuration and Small Perturbations
Point set
Augmented
determinant
Three-collinear count
Covering lower
bound
(4, 3), (3, 4), (12/5, 19/5), (11/5, 18/5)
0
0
1
(41/10, 3), (3, 4), (12/5, 19/5), (11/5, 18/5)
−21/1250
0
2
6.7
Rational examples of stable radius 5.7
The stable radius of Theorem 5.2 is explicitly computable. On the two point cluster
configuration of s=6 and h=3 in Table 3, all quantities are calculated using rational
numbers to obtain a numerical radius that can be directly substituted. The parabolic
surface p (x) is equal to (x 1, x 2, 2 minus x 1 2 minus x 2 2), and the centers of the two
clusters are z 1=(3,3) and z 2=(12,12). The basic cluster weights are w 1=(6,6,1) and w
2=(24,24,1). For point x_i in cluster j, let n_i equal to x_i minus z_j, take the tilt
parameter η equal to 4, and define the strict positive weight of this point
W_i is equal to (2z_ {j, 1} plus 4 n2 {i, 1}, 2z_ {j, 2} plus 4 n2 {i, 2}, 1).
Exposed tangentially from the sphere, the tilt term is strictly maximum within the
cluster at x_i; η is equal to 4 and small enough not to disrupt the inter cluster spacing.
Table 5 lists the precise weights and unique support intervals µ _i for six points. All
coordinates and weights are rational numbers, and all six rows satisfy that the three
coordinates of the weights are strictly positive, and the point in that row is uniquely
31
maximized. The minimum interval is µ, which is equal to 4/221 and approximately
0.018100.
Table 5: Pointwise Strict Positive Weights and Support Intervals for s = 6
Point i
Cluster
Coordinates
Strict positive weight wi
Interval µi
1
First
(4, 3)
(10, 6, 1)
4
2
First
(3, 4)
(6, 10, 1)
4/5
3
First
(12/5, 19/5)
(18/5, 46/5, 1)
4/5
4
Second
(56/5, 63/5)
(104/5, 132/5, 1)
4/85
5
Second
(189/17, 212/17)
(348/17, 440/17, 1)
4/221
6
Second
(144/13, 161/13)
(264/13, 332/13, 1)
4/221
Calculate the determinant quantity again. Since each cluster only has three points, any
four points must span two clusters. Therefore, all C (6,4) equal to 15 quaternary
subsets are bad subsets that are not included in the same cluster sphere as stated in
Theorem 5.2. Substitute the parabolic elevation coordinates into the augmented matrix
and take the determinant det (1, x, y, x 2 plus y 2), which differs from det (1, p) by at
most one column transformation sign and has the same absolute value. Calculate 15
determinants item by item, with the minimum absolute value of δ equal to 288/1105
and approximately equal to 0.260633, taken on subsets {1,4,5,6} and {2,4,5,6}. For all
15 quaternion subsets, calculate the cofactor vectors for each row according to the four
columns of matrix (1, p), take the Euclidean norm, and sum the four rows. The
maximum value obtained is denoted as ∧; After precise substitution, ∧is approximately
equal to 3591.9338.
Table 6: Quantitative Stability-Radius Readings for s = 6, h = 3
Quantity
Numerical value
Explanation
δ
288/1105 ≈0.260633
Minimum absolute augmented determinant over 15 mixed
quadruple subsets
Λ
≈3591.9338
Maximum row sum of cofactor-vector norms in a quaternion
augmented determinant
µ
4/221 ≈0.018100
Minimum of the six unique support intervals in Table 5
δ/(2Λ)
≈3.6280 × 10−5
Determinant nondegeneracy threshold
µ/4
1/221 ≈0.0045249
Support uniqueness interval threshold
ϵ
δ/(2Λ) ≈3.6280 × 10−5
Minimum of the three thresholds, ensuring radius
Since δ divided by 2 ∧is approximately equal to the negative 5th power of 3.6280 times
10, and µ divided by 4 is approximately equal to 1/221, which is approximately equal to
the negative 3rd power of 4.5249 times 10, the minimum value in Theorem 5.2 is
obtained by dividing δ by 2 ∧. Therefore, ϵ is approximately equal to the negative 5th
power of 3.6280 multiplied by 10. For any point set Q that satisfies the condition that
the distance from each point to the corresponding origin is less than ϵ, Theorem 5.2
guarantees that h (Q) does not exceed 3, Par (Q) and Supp (Q) are both equal to Q,
and cov_stup (Q) and cov_stgn (Q) are both not less than 6 divided by 3 and rounded
to 2. The coverage upper bound of the original configuration P from Theorem 5.1 is
cov_Sup (P) equal to cov_Sgn (P) equal to 2; The upper bound after disturbance is
not directly given by the stable radius, and the theorem only ensures that the lower
bound does not degrade with the supporting structure. This example illustrates that
the radius of Theorem 5.2 is not a purely existential quantifier: δ, ∧, and µ can all be
calculated item by item and substituted on a given rational configuration.
32
7
Unified Discussion, Boundary Explanation, and
Recheckability
7.1
Common Structure of the Three Main Lines
The seven main theorems belong to three main lines, but there are only three types of
proof tools. The first type is the matching of local principal terms and tail truncation:
the interior expansion of Theorem 3.1 gives a positive first-order expansion integral of 1,
the cube boundary truncation gives a negative three face contribution, and subtracting
the two gives a negative 2. The second type is complement size stratification and join
irreducible element counting: Theorem 4.1 first excludes single deficient families, and
then fully classifies double deficient families, comparing the two types of join irreducible
numbers 3n-5 and 2n −3; Theorem 4.2 further advances the layering of the complement
set to three vacancies, dividing it into four categories based on the number of missing
single points and missing binary sets, and counting each category. The third type is the
persistence and convexity exposure of a finite number of non-zero determinants:
Theorem 5.1 exposes each point with strict convexity and tangent plane of the sphere,
Theorem 5.2 gives the stable radius using the determinant residue bound and support
interval, and Theorem 5.3 uses a linear determinant expansion to prove that the
spherical equal sign immediately fails under cross-sectional perturbations.
The three main lines echo each other in some details. The tail calculation of Theorem
3.1 and the capacity counting of Theorem 5.1 are both structured as "low dimensional
cross-sections on a finite dimensional coordinate plane"; The complement classification
of Theorem 4.1 and Theorem 4.2, as well as the cluster size allocation of Theorem 5.1,
are both bounded by ’missing sets with a maximum of h points or a fixed number’;
Theorems 5.2 and 5.3 respectively demonstrate the stability of the equal sign from both
positive and negative perspectives: small perturbations on the positive side maintain
support and lower bounds, while cross-sectional perturbations on the negative side
break the spherical equal sign. The three deficiency classification and the two deficiency
classification still form a strict hierarchy on the budget of 2n −3: the two deficiency
layer can reach an equal sign by subtracting 2 from the nth power of cardinality 2, and
only star shaped classes can reach the same budget lower bound by subtracting 3 from
the nth power of cardinality 2 in the three deficiency layer.
7.2
Positioning with external literature
The classic research on the probability of victory in Condorcet can be found in
Condorcet [1], Fishburn [3], and Gehrlein [2]. The existing work mainly focuses on the
precise probability when a small number of candidates or voters are fixed, the
monotonicity and probability table when the number of voters increases; The difference
between Theorems 3.1 and 3.2 in this article is that they advance the three voter
probability to a second-order closed form and write the two candidate endpoints as a
single equation with central binomial coefficients for all even numbered voters. The
local expansion and integration tail surface method of asymptotic analysis belong to the
general framework of Laplace method and asymptotic integration, which can be
compared with Blestein and Handelsman [4], Olver [5], and Flajolet and Sedgewick [6];
The specific contribution of this article is to calculate the third-order kernel term and
cube truncation as 1 and 3, respectively, and obtain the second-order coefficient
negative 2.
33
The literature on closed families and union closed structures can be found in Poonen [7]
and Balla, Bollob á s, Eccles [8]; The latter precisely determines the extremum
relationship between the given number of ensembles and the average element size, while
Theorems 4.1 and 4.2 in this paper deal with the cardinality extremum and standard
form under the constraints of generating element budget, joint irreducible element
number, and complement set size. The objects are different: they are not the average
element size or the coverage structure of a given family size, but the fixed upper bound
of joint irreducible element number or the maximum cardinality, equal sign standard
form, and class by class counting of closed families when the number of missing sets is
fixed. The systematic description of formal background and concept lattice can be
found in Ganter and Wille [9]. This article only uses their zero set closure language in
Section 2.1 to illustrate the correspondence between closed families and backgrounds.
The standard tools for high-dimensional support coverage and convex polyhedra,
hyperplane arrangement, and discrete geometry are described by Ziegler [10] and Matou
š ek [11]. The difference between Theorem 5.1 and the capacity calculation of "each
hyperplane has at most d points" in the classical general position is that it allows and
implements each capacity h, from d to s, while maintaining the positive weight unique
support and the equality of the two types of coverage numbers simultaneously; Theorem
5.2 quantifies "open neighborhood stability"; Theorem 5.3 states that the equal sign of a
shared sphere is not an open condition, and the cross-sectional perturbation reduces the
capacity from s to d, thereby causing the coverage number to jump from 1 to at least 2.
7.3
Boundary Explanation and Pending Issues
The following issues have not been resolved within the framework of this article and are
listed as pending accounts with restart conditions provided. Firstly, when k is greater
than or equal to 4, the closed form and second-order coefficients of the limit constant C
{k, s} have not yet been calculated; At present, there are only finite numerical and
integral representations for constants with k equal to 4 and s equal to 2. Restart
condition: Local expansion of quaternion polynomial kernel and four-dimensional
positive quadrant integration can be used, or the spherical coordinate integration with k
equal to 4 can be calculated first. Secondly, all extreme values in the intermediate
interval n of the generated meta budget, which is less than or equal to m and less than
or equal to 2n −4, have not yet been characterized; This article has solved all structures
with m equal to 2n −3 cells closest to the upper end and a complement size of 3, but
there is still no general classification for middle cells with a complement size of 4 or
more or budget closer to the lower end. Restart condition: First, continue to classify the
four deficient families according to the size and intersection structure of Lemma 4.4 and
4.5, or elevate the census readings of n=4 and m=4 to the general structural theorem of
n. Thirdly, the stability radius of Theorem 5.2 is a sufficient condition, and it has not
been proven whether a more refined support polyhedron geometry can provide the
necessary and sufficient radius. Fourthly, Theorem 5.3 only proves the non openness of
the equal sign of d plus one point in a spherical single weight system; For any cluster
configuration where s is greater than d, finer support hyperplane classification is needed
to determine which perturbations maintain or break the equal sign.
The above-mentioned outstanding accounts do not affect the validity of the seven main
theorems. Each proof of the main theorem provides a complete deductive chain;
Limited readings are only used to verify small-scale precise values and rational
coordinate symbols. The common sources of the problem of outstanding accounts are:
34
high-dimensional local expansion of multivariate tails, multiple classifications with
complement sizes of 4 or more, and combination structures that support polyhedral
degenerate boundaries; They can all continue to advance within the existing framework,
but this article will not write the unfinished parts as conclusions.
7.4
Recheckability Explanation
All limited readings in this article can be rerun by two scripts that rely solely on the
Python standard library. The main script verify_main.by uses exponential vector
dictionary convolution to calculate p (3, n), uses bit masks to enumerate and close the
family, and directly checks whether any two elements are in the family. It uses
Fractional Gaussian elimination to calculate the augmented four point determinant.
The independent script verifiy_independent. py uses Boolean point M ö bius inversion
to obtain the polynomial coefficients of P3, and then encodes the exponential vector
into an integer basis for convolution; Closed family enumeration using lower bound
elements to check join irreducibility; The geometric part uses another set of rational
center points and another set of parameter sequences, and directly expands them using
a fourth order determinant according to the cofactor. Two sets of scripts output JSON
and are compared item by item by cross_check. py; All 57 readings are consistent and
there are no failed items. The specific list, hash, reading table, and itemized list of 57
items can be found in Appendix A, B, C, and F.
The complex calculation, reading ledger, and hash of this article are concentrated in
Appendix G: Table G.1, where each row corresponds to a numbered statement above.
Table G.2 provides the first twelve digits of SHA256 for the two files. Any assertion
that has not been included in the table is not within the scope of recalculation and is
not based on the recalculation result.
Ledger and consistency verification
The ledger is arranged in the order of appearance: first the chapters in the main text,
and then the numbered statements in the appendix; Labels only take three values:
certified, measured, and guideline. The number of rows in the ledger is equal to the
number of numbered theorems, propositions, lemmas, inferences, systems, observations,
rules, and readings in the main text and appendix; Any situation where the ledger is
present but the main text is missing, or where the main text is present but the ledger is
missing, is considered a defect.
Ledger of Numbered Statements
Number. Statement; tag; The section where it is located; caliber
Lemma 2.1. Lemma 2.1 (The minimum generating element is equal to the join
irreducible element) H can be generated by j (H) elements and cannot be generated by
less than j (H) elements.; [ Verified ]; Closed family, join irreducible element, and
generative element budget; The meaning of saving: The minimum union generating set
of the closed family H is exactly all non-zero join irreducible elements, and the number
of generating elements is equal to j (H)/which is easily misunderstood as: reading "can
be generated by j" as "can be generated by any j elements", or including non join
irreducible elements in the minimum generating set.
Lemma 3.1. Lemma 3.1 (Second order expansion of third-order kernels) states that e 2
(y) is equal to y 1 y 2 plus y 1 y plus y 2 y , q (y) is equal to 2y 1 y 2 y , and D_n is
equal to [0, √n] ^ 3. There exists a constant C greater than 0 that is independent of n
and y, such that for all n greater than or equal to 4 and all y belonging to D_n, the n-1
35
power of P3 (y/√n) is equal to exp (- e 2 (y)) multiplied by (1 plus q (y)/√n) plus Rn
(y), and the remainder satisfies | Rn (y) | not exceeding the negative first power of C n
multiplied by (1 plus e 2 (y) 2 plus q (y)) multiplied by exp (- e 2 (y)/2).; [ Verified ];
Internal Point Second Order Unfolding and Tail Term Control; The meaning of saving:
On cube D_n, P (1 −y_i/√n) ^ (n-1) is expanded to e ^ (−e 2) (1+q/√n+O (1/n)
), and the remainder is uniformly controlled for n and y/easily misinterpreted as:
directly treating the formal expansion as uniformly asymptotic for the entire cube,
ignoring the tail contributions outside of D_n.
Lemma 3.2. Lemma 3.2 (Principal Constant and First Order Unfolding Integral)
states that the positive eight quadrant is R + 3. Therefore, C is equal to
R
_ {R + 3}
exp (- e 2 (y)), dy is equal to π’s 3/2 power divided by 2, J is equal to
R
_ {R + 3} q
(y) exp (- e 2 (y)), dy is equal to 1, where q (y) is equal to 2y 1 y 2 y .; [ Verified ]; Two
basic integrals and three tails; The meaning of saving: The two principal integrals on
the full positive quadrant are
R
e ^ (- e 2)=π ^ (3/2)/2 and
R
q e ^ (- e 2)=1/, which
can be easily misunderstood as confusing the values of first-order and second-order
integrals, or treating
R
q e ^ (- e 2) as 0.
Lemma 3.3. Lemma 3.3 (Three tailed Area) states that Tn is
R
over R + 3 minus
D_n, exp (- e 2 (y)) dy, and Tn ’is the integral of q (y) exp (- e 2 (y)) dy on the same
difference set. Then Tn is equal to 3 divided by the root n plus O (negative 3/2 power
of n), and Tn ’is equal to O (negative 1 power of n).; [ Verified ]; Two basic integrals
and three tails; The meaning of saving: the integration of the tails of three coordinate
planes, Tn=3/√n+O (n ^ (-3/2)), while the tail with q, Tn ’=O (1/n), provides all
sources of second-order terms/can be easily misunderstood as: treating the three tails
as one tail or ignoring the n ^ (-3/2) - order residual terms.
Theorem 3.1. Theorem 3.1 (Second order asymptotic behavior of Condorcet
probability with three voters): Let P (x 1, x 2, x ) be equal to 1 minus x 1 x 2 minus x 1
x minus x 2 x plus 2 x 1 x 2 x , where p (3, n) is equal to
R
on [0,1] ^ 3 to the nth power
dx of P . Then, multiplying the 3rd/2nd power of n by p (3, n) is equal to dividing the
3rd/2nd power of π by 2 minus 2 divided by the root n plus O (the negative first power
of n). The sentence is:.; [ Verified ]; Proof of Theorem 3.1; The meaning of saving: The
three voter Condorcet probability satisfies n ^ (3/2) p (3, n)=π ^ (3/2)/2 −2/√n+O
(n ^ (−1)), and the second-order coefficient is given by the interior point cubic term
and three coordinate plane truncation together. It is easy to misunderstand as: only
retaining the main constant and missing negative 2/√n, or canceling out the sign of
the cubic term and truncation term.
Theorem 3.2. Theorem 3.2 (Closed form for endpoints of two candidates and odd
voters) states that for any k greater than or equal to 1, the fixed probability of winning
for two candidates satisfies: when k is odd, p (k, 2) equals 1/2; When k is an even
number equal to 2m, p (2m, 2) is equal to 1/2 multiplied by bracket 1 minus C (2m, m)
divided by 2 to the power of 2m.; [ Verified ]; Two candidate endpoints closed form; The
meaning of saving: When there are two candidates, the probability of odd voters is 1/2,
and when there are even numbers k=2m, it is equal to (1 −C (2m, m)/2 ^ (2m))/2.
The endpoint values can be accurately calculated/easily misunderstood as: treating
even number voters as 1/2 and ignoring the central binomial term.
Lemma 3.4. Lemma 3.4 (Elementary Bilateral Boundaries of the Central Binomial
Ratio) For any integer m greater than or equal to 1, denote a_m as C (2m, m) divided
by 2 to the power of 2m. If 1 is divided by 2 and the root sign m does not exceed a_m,
then divide 1 by 2m below the root sign and add 1.; [ Verified ]; Explicit two-sided
36
bounds of two candidate probabilities; The meaning of preservation: The central
binomial ratio a_m=C (2m, m)/2 ^ (2m) satisfies the elementary bipartite boundary of
1/(2 √m) ≤a_m ≤1/√(2m+1), which is easily misinterpreted as treating Stirling
asymptotic only as an equivalent quantity and ignoring the explicit boundary that holds
for each finite m.
Inference 3.3. Inference 3.3 (Explicit Bilateral Boundaries of Two Candidate
Probability) For any m greater than or equal to 1, the probability of two candidate even
voters satisfies the condition of 1/2 minus 1 divided by 2 roots, where 2m plus 1 does
not exceed p (2m, 2) not exceeding 1/2 minus 1 divided by 4 roots m.; [ Verified ];
Divide by 2, m not exceeding a_m not exceeding 1, divide by 2m below the root and
add 1.; The meaning of saving: The probability of two candidates with even numbers of
voters satisfies the explicit upper and lower bounds derived from the two-sided bounds
of a_m, and this bound holds for each finite m/is easily misinterpreted as: treating the
asymptotic equivalent 1/(2 √(π m)) as an exact equation for all m.
Lemma 4.1. Lemma 4.1 (Single Deficiency Family): Let H be equal to the power of 2
minus a set M, and H is finite and closed. Then M must be a single point set, and j (H)
is equal to 2n −2.; [ Verified ]; The structure when the complement is one or two; The
meaning of preservation: A single missing family H=2 ^ X \ {M} is closed if and only if
M={x} is a single point, at which point j (H)=2n −2/is easily misinterpreted as:
assuming that any non empty set can be kept closed if it is missing, or mistaking the
value of j for 2n −1.
Lemma 4.2. Lemma 4.2 (Binary Classification of Double Deficiency Families) states
that H is equal to the power X of 2 minus two different sets A and B, and H is finite
and closed. There are exactly two possibilities: first, both A and B are single point sets;
Secondly, one of them is a single point set {x}, and the other is a binary set containing
x. Conversely, both types of complements are given and closed families.; [ Verified ];
The structure when the complement is one or two; The meaning of preservation: There
are only two types of complements for a doubly deficient and closed family: two single
points, or a single point along with its binary set containing it; Conversely, both types
are closed/easily misinterpreted as: missing the intersection condition of a binary set
must include that single point, or treating two disjoint binary sets as valid double
deficient families.
Lemma 4.3. Lemma 4.3 (join irreducible numbers of doubly deficient families) In both
cases of Lemma 4.2, if both missing sets are single point sets, then j (H) is equal to
3n-5; If the missing set is {x} and the binary set {x, y} containing x, then j (H) is equal
to 2n −3.; [ Verified ]; The structure when the complement is one or two; The meaning
of saving: The joint irreducible elements of the two types of complements in the double
deficiency family are 3n-5 (two single points) and 2n −3 (a single point plus a binary
set containing points), respectively. It is easy to misunderstand as swapping the values
of the two types of j, or assuming that the j value only depends on the number of
missing sets.
Theorem 4.1. Theorem 4.1 (Extreme Values of Budget 2n −3 and Equal Form): Let
n be greater than or equal to 3, X be an n-ary set, H be contained in an empty set to
the power of 2, be finite and closed, and H not be equal to the power of 2. If j (H) does
not exceed 2n −3, then | H | does not exceed the nth power of 2 minus 2. The equal
sign holds if and only if x belongs to X and the binary subset Y belongs to X and x
belongs to Y, such that H is equal to the power X of 2 minus the set family {{x}, Y}.
There are a total of n times n-1 standard forms, each with exactly 2n −3 non-zero join
37
−irreducible elements.; [ Verified ]; Proof of Theorem 4.1; The meaning of preservation:
When n ≥3, if the true closed family satisfies j (H) ≤2n −3, then | H | ≤2 ^ n −2; If
and only if {x} and {x, y} are missing, and the quantity is n (n-1), it can be easily
misinterpreted as: treating the budget upper bound 2n −3 as the cardinality upper
bound, or treating the equal sign family as any binary deficiency family.
Inference 4.1.1. Inference 4.1.1 (Comparison of n=3 and n=4) When n=3, the equal
sign of budget 3 is exactly the six standard forms H_ {x, y}, which are families lacking
{x} and {x, y}, with cardinality 6 and j equal to 3. When n equals 4, the equal sign for
budget 5 is exactly 12 standard shapes of the same type, with a base of 14 and j equal
to 5. The two numbers 6 and 12 are the values of n (n-1) where n equals 3 and 4,
respectively, consistent with the census reading. We need to explain the boundary
situation where n equals 2. At this point, 2n −3 equals 1, and all true closed families
whose j does not exceed 1 have a cardinality of 2 to the power of 2 minus 2, which
equals 2; But in addition to the two families of "missing single points and binary sets
containing them", the equal sign also includes the empty set of families obtained by
missing two single points, X}. The reason is that when n equals 2, 3n-5 equals 1 and 2n
−3, both types meet the budget requirements. Theorem 4.1 states that n is greater
than or equal to 3 precisely to exclude this small dimensional degradation; The complete
count of n equal to 2 is given in the census table.; [ Verified ]; Proof of Theorem 4.1; The
meaning of saving: When n=3, the equal sign family base of budget 3 is 6 j=3, Quantity
6; When n=4, the equal sign family base of budget 5 is 14 j=5, Quantity 12, all given
by n (n-1)/easily misinterpreted as: applying the range of n ≥3 in Theorem 4.1 to n=2,
or assuming that the small dimensional boundary is completely consistent with the
general formula; There are also two equal sign cases of single point degradation for n=2.
Lemma 4.4. Lemma 4.4 (Size Limitation of Three Deficiency Families): Let K contain
three different non empty sets, where H is equal to the power X of 2 minus K and is
finite and closed. The size of each set in K is at most 2.; [ Verified ]; The complete
classification of the three deficient tribes is equivalent to the budget; The meaning of
saving: Each missing set in a three deficiency closed family can have a maximum size of
2, and a size of at least 3 will conflict with the closure of the other two missing sets/
easily misinterpreted as: mistaking "at most 2" for "exactly 2", or ignoring that a three
deficiency set can contain a single point.
Lemma 4.5. Lemma 4.5 (Four Types of Supplements of Three Deficiency Families)
Under the conditions of Lemma 4.4, K is exactly one of the following four types: the
first type, K is composed of three different single point sets; The second type, K is equal
to {{a}, {b}, {a, b}}; The third type, K is equal to {{a}, {c}, {a, b}}, where a, b, and c
are different from each other; The fourth category, K is equal to {{s}, {s, a}, {s, b}},
where s, a, and b are different from each other. Conversely, all four types of
complements make H finite and closed.; [ Verified ]; The complete classification of the
three deficient tribes is equivalent to the budget; The meaning of preservation: The
complement sets of a closed family with three missing points can be divided into four
categories: a binary set with three single points, a binary set with two single points
combined, a binary set with two single points combined with only one of them, and a
binary set with two common points added to one single point. It is easy to
misunderstand as: missing the single point of the third category and only intersecting
with the binary set at one point, or repeating the counting of the second and third
categories.
Lemma 4.6. Lemma 4.6 (Join Irreducible Elements of Three Deficiency Four
38
Categories) In Lemma 4.5, among the four categories, the join irreducible elements of
the first category are 4n-9; The second and third categories are both 3n-6; The fourth
category is 2n −3.; [ Verified ]; The complete classification of the three deficient tribes
is equivalent to the budget; The meaning of preservation: The join irreducible elements
of the three missing and four categories are 4n-9, 3n-6, 3n-6, and 2n-3 respectively. It is
easy to misunderstand as: mismatching the different structures of the second and third
categories with different j values, or mismatching the fourth category with 2n −2.
Theorem 4.2. Theorem 4.2 (Complete Classification of Three Deficiency Families
Equal to Budget): Let n be greater than or equal to 4, X be an n-ary set, H be a power
of 2 minus K, K contain three different non empty sets, and H contain an empty set
that is finite and closed. Then K is exactly one of the following four categories: the first
category, K is composed of three different single point sets, where j (H) is equal to 4n-9;
The second type, K consists of a binary set and its two singleton subsets, where j (H) is
equal to 3n-6; The third type, K consists of a binary set and two single point sets,
where the binary set contains exactly one of these two single points, and j (H) is equal
to 3n-6; The fourth type, K consists of the same single point s and two binary sets
containing s, where j (H) is equal to 2n −3. The fourth category has n times n-1 times
n-2 divided by 2, and the first three categories all satisfy that j (H) is greater than 2n −
3. Therefore, when n is greater than or equal to 4, the three deficient and closed family
satisfies that j (H) does not exceed 2n −3 if and only if it belongs to the fourth class;
At this point, its cardinality is equal to the nth power of 2 minus 3, and j (H) is exactly
2n −3.; [ Verified ]; The complete classification of the three deficient tribes is equivalent
to the budget; The meaning of preservation: When n ≥4, the three deficient and closed
families are precisely divided into four categories, with j values of 4n-9, 3n-6 (two
categories), and 2n −3, respectively. Each category is given a corresponding count/
easily misunderstood as: merging the second and third categories of the four categories,
or assuming that the j values of all three deficient families are the same.
Inference 4.2.1. Inference 4.2.1 (Minimum Budget of Three Deficiency Layers): Let n
be greater than or equal to 4, and H be a closed family of three deficiency layers, that
is, the size of the complement set is equal to 3. Then j (H) is at least 2n −3; The equal
sign holds if and only if the missing set of H is {{s}, {s, a}, {s, b}} and s, a, b are
different from each other.; [ Verified ]; The complete classification of the three deficient
tribes is equivalent to the budget; The meaning of saving: When n ≥4, any three
deficient and closed family j ≥2n −3, the equal sign is only if the complement set is a
single point and two common point binary sets/easily misunderstood as: assuming that
all three deficient families can reach 2n −3, or misinterpreting the equal sign family as
a shape outside of any fourth class labeled copy.
Proposition 4.3. Proposition 4.3 (Four Element Critical Budget Census Readings)
Complete enumeration of all 2480 closed families containing empty sets with n equal to
4, resulting in the following reading: filtered by j (H) not exceeding 4 and H being a true
family, with a maximum cardinality of 12, exactly 12 families are reached, and all 12
families are near top standard forms H {s, t} equal to {A contained in X: t belongs to A
containing s belonging to A}, corresponding to 12 ordered pairs (s, t). As a comparison,
when j (H) does not exceed 5 and H is a true family, the maximum cardinality is 14, and
exactly 12 families have reached it, all of which are standard forms of Theorem 4.1’s
"single point missing and binary set containing it". When n equals 3, all 61 families are
closed, and the maximum cardinality of the true families according to the budget of 0,
1, 2, and 3 is 1, 2, 4, and 6, respectively; When n equals 4, the maximum cardinality of
39
the true family based on budget 0, 1, 2, 3, and 4 is 1, 2, 4, 8, and 12, respectively. The
above proposition is a census type reading and does not undertake the deductive proof
of the main theorem. It is only used to confirm the numerical boundary of Theorem 4.1
at n=3 and 4 and its connection with the near top family. All subfamilies containing
empty sets of 2 to the power of 15 are checked for closure and joint irreducible elements
are calculated for each family in both scripts; Two sets of implementations use bit mask
closures and set lower bounds to enumerate the total numbers 2480 and 61, as well as
all j distributions, which are completely consistent. A finer cardinality distribution is
also compared item by item with Theorem 4.2: when n equals 4, j equals 5, and the 12
families of cardinality 13 are the fourth type of star deficient family, with a quantity of
4 multiplied by C (3,2) equal to 12; The 30 families with j equal to 6 and cardinality 13
consist of 6 from the second category and 24 from the third category. The number C (4,
2) is equal to 30 when added to 4 times 3 times 2; The four families with j equal to 7
and cardinality 13 belong to the first category, and the quantity C (4,3) is equal to 4.
The three types of quantities match the numbers 30 and 4 one by one, indicating that
the join irreducible formula for the three missing and four types is not omitted in a
complete enumeration with n equal to 4.; Measurement; Four element critical budget
census reading; The meaning of saving: A complete enumeration of 2480 closed families
containing empty sets for n=4, providing the maximum cardinality and reachability for
budgets j ≤4 and j ≤5, consistent with the equal sign family of Theorem 4.1/easily
misinterpreted as: treating the census readings of finite n=4 as a general proof for all n.
Inference 4.3.1. Inference 4.3.1 (Strict Hierarchy of Generating Meta Budget) For n
greater than or equal to 3, if H is a true closed family and j (H) does not exceed 2n −3,
then | H | is reduced by 2 to the nth power of 2; If | H | is equal to the nth power of 2
minus 2, then j (H) is exactly equal to 2n −3. Therefore, there is no family where the
cardinality is equal to 2 multiplied by 2 and j (H) is less than 2n −3.; [ Verified ]; Small
budget and structural inference; The meaning of preservation: If j ≤2n −3 in a true
closed family, then | H | ≤2 ^ n −2; When reaching 2 ^ n −2, there must be j=2n −
3, and there is no equal sign family for smaller generator budgets. It is easy to
misunderstand as mixing the upper bound of the cardinality and the lower bound of the
budget into a two-way equation, ignoring the fact that the cardinality is smaller when
the budget is smaller.
Inference 4.3.2. Inference 4.3.2 (Extreme structural uniqueness of budget 2n −3) If
H is a true closed family, j (H) is equal to 2n −3, and | H | is equal to the nth power of
2 minus 2, then there exists a unique ordered pair (x, y) (x is not equal to y) that
subtracts {{x}, {x, y}} from the Xth power of H equal to 2. In other words, the equal
sign family has only one isomorphic type under object re labeling, and there are exactly
n (n-1) different labeled implementations on a given X.; [ Verified ]; Small budget and
structural inference; The meaning of preservation: True and closed families that reach |
H |=2 ^ n −2 and j=2n −3 are unique under re labeling, all of which are standard
forms with missing {x} and {x, y} (x̸ = y). Given a total of n (n −1) on X, they are
easily misread as: reading uniqueness as fixed point by point, or miscalculating ordered
pair counting as C (n, 2).
Lemma 5.1. Lemma 5.1 (Capacity Lower bound): Let P be contained in a
d-dimensional Euclidean space, where | P | is equal to s. Let h (P) be the maximum
number of intersections between P and any affine hyperplane. Then any weight family
that covers P must include at least the sum of s divided by h (P) to obtain the entire
weight, and this conclusion holds for both strict positive weights and arbitrary symbolic
40
weights.; [ Verified ]; Lower bound of hyperplane capacity; The meaning of preservation:
Any weight family that covers P has at least ceil (s/h (P)) weights, and this lower
bound holds for both strict positive weights and arbitrary symbolic weights. It is easy
to misinterpret as: treating this lower bound as always achievable or as a symbol weight
that can break through capacity limitations.
Lemma 5.2. Lemma 5.2 (Construction of Cluster General Positions) Let d be greater
than or equal to 3, s be greater than or equal to d, and h be an integer that satisfies d is
less than or equal to h and less than or equal to s. Let k be equal to s divided by h,
rounded to the nearest integer. Divide s into k positive integer clusters with sizes a 1,
a_k, Each one should not exceed h, and at least one should be equal to h (for example,
subtracting 1 from the first k takes h, and taking the remaining positive integer from
the last k). In (d-1) dimensional Euclidean space, k non intersecting spheres S 1 can be
taken, S_k, And take a_j points on S j to form X, so that the following two conditions
hold: first, any affine hyperplane in (d-1) dimensional Euclidean space contains at most
d-1 points in X; Secondly, any sphere that is not equal to a certain S j can contain at
most d points in X, and S j exactly contains a set of a_j points in this cluster.; [
Verified ]; Clustered general position lemma; The meaning of saving: for d ≥3, s ≥d, d
≤h ≤s, s can be divided into k=ceil (s/h) clusters and k spheres can be constructed in
R ^ (d −1), so that the cluster size distribution, hyperplane capacity, and coverage are
controlled simultaneously/easily misread as: treating clustering construction as simply
placing the center of the sphere arbitrarily, ignoring the general position and upper
limit of cluster size across clusters.
Theorem 5.1. Theorem 5.1 (Full Capacity Spectral Sharpness) Let d be greater than
or equal to 3 and s be greater than or equal to d. For every integer h that satisfies d is
less than or equal to h and less than or equal to s, there exists a set P of s distinct points
contained in a d-dimensional Euclidean space, such that h (P) is equal to h; Par (P) is
equal to Supp (P) is equal to P; each point has a strict positive weight that makes it the
unique maximization point; COV_SUP (P) is equal to COV_SGN (P), which is equal
to s divided by h and rounded up.; [ Verified ]; Proof of Theorem 5.1; The meaning of
saving: For any d ≥3 and d ≤h ≤s, there are s points that make each hyperplane
contain at most h points and indeed h points, Par=Supp=P, And the positive weight
support coverage number is exactly ceil (s/h)/which is easily misinterpreted as: treating
the capacity upper bound as automatically reached only by general positions, ignoring
the capacity saturation condition that contains exactly h points.
Theorem 5.2. Theorem 5.2 (Quantitative Stable Radius of Support and Coverage) In
the clustered construction of Theorem 5.1, denoted as P={p 1, p_s}, Each cluster size
does not exceed h, and each point pui carries a strict positive weight w_i (which can be
normalized to Euclidean norm equal to 1) such that pui is the unique maximization
point of w_i on P. Definition: δ is the minimum absolute value of the augmented
determinant ∆_S of the d plus 1-dimensional subset S that satisfies the condition of
"not included in the same cluster sphere", which is equal to det (the row vector of 1,
puj); The interval µ _i between each i is equal to the minimum value of the product of
w_i point and p-ui minus the maximum value {w_i point multiplied by p-uj: j is not
equal to i}; ∧is the maximum sum of the Euclidean norms obtained by taking partial
derivatives of all the aforementioned augmented determinants for each row. If Q is
equal to {q 1,..., q_2} and | | q_i minus p.ui | | is less than ϵ for all i, and ϵ is less than
the minimum of 1, δ divided by 2 ∧, and µ divided by 4, then h (Q) does not exceed h,
Par (Q) is equal to Supp (Q) is equal to Q, and cov_stup (Q) and cov_stgn (Q) are
41
both not less than s divided by h, rounded up.; [ Verified ]; Quantitative stable radius;
The meaning of preservation: In a clustered configuration, the explicit stable radius is
given by the minimum value of the augmented determinant δ, the support weight gap µ,
and the cofactor constant ∧, so that sufficiently small perturbations still maintain
coverage and unique positive weight support for each point. This can be easily
misinterpreted as: reading the existence of an open neighborhood as any large
perturbation still stable, or ignoring the joint constraint of δ and µ.
Theorem 5.3. Theorem 5.3 (Non Openness of Common Sphere Single Weight Equals)
For any d greater than or equal to 3, there exists a set P consisting of d and 1 point,
which is contained in a d-dimensional Euclidean space such that h (P) equals d plus 1,
Par (P) equals Supp (P) equals P, and cov_stup (P) equals cov_stgn (P) equals 1. If
one of the points is moved in a direction that is not parallel to its supporting
hyperplane by a sufficiently small but non-zero movement to obtain Q, then h (Q) does
not exceed d, and therefore cov_Sup (Q) and cov_Sgn (Q) are both not less than 2;
And for sufficiently small movements, there is still Par (Q) equal to Supp (Q) equal to
Q.; [ Verified ]; The non openness of the equal sign of shared ball and single weight; The
meaning of saving: There exists a d+1 point spherical configuration such that h=d+1,
Par=Supp=P, and cov_Sup=cov_Sgn=1; Moving a little along the tangential direction
can render the equal sign of support and coverage ineffective/easily misinterpreted as:
treating the equal sign of shared sphere and single weight as an open property, or
assuming that the capacity and coverage must be maintained simultaneously after
disturbance.
Table 7: Consistency Check
Check item
Verification method
Criterion
Result
Unified terminology
Full-text search for paper-specific
names
Each proper name is defined once, at first
definition or in the appendix symbol list
Pass
Complete labels
Extract the last label of each
numbered statement
Each statement has exactly one label family
Pass
Complete caliber
lines
Compare each statement with the
following line
Every statement has a preservation and a
misreading line
Pass
Ledger coverage
Compare statement count with
ledger rows
The two numbers are equal
Pass
Citation reachability
Extract numbered citations from
the text
Every reference has a matching entry
Pass
Forbidden
expressions
Search for unlabeled theorem-style
statements
Zero hits
Pass
42
Table 8: Proof Blocks and Logical Rows
Proof block
Logical lines
Review conclusion
Lemma 2.1 (Minimum generating set equals
join-irreducibles)
11
Pass; consistent with statement and ledger
Lemma 3.1 (Second-order expansion of three-voter
kernel)
10
Pass; consistent with statement and ledger
Lemma 3.2 (Principal constant and first-order expansion
integral)
15
Pass; consistent with statement and ledger
Lemma 3.3 (Three-tail surface area)
10
Pass; consistent with statement and ledger
Theorem 3.1 (Second-order asymptotics of three-voter
Condorcet probability)
4
Pass; consistent with statement and ledger
Theorem 3.2 (Closed form for two-candidate endpoints
and odd voters)
10
Pass; consistent with statement and ledger
Lemma 3.4 (Elementary two-sided bounds for central
binomial ratio)
14
Pass; consistent with statement and ledger
Inference 3.3 (Explicit two-sided bounds for
two-candidate probability)
2
Pass; consistent with statement and ledger
Lemma 4.1 (Single-deficiency families)
9
Pass; consistent with statement and ledger
Lemma 4.2 (Binary classification of double-deficiency
families)
18
Pass; consistent with statement and ledger
Lemma 4.3 (Join-irreducible counts for double-deficiency
families)
22
Pass; consistent with statement and ledger
Theorem 4.1 (Extreme value of budget 2n −3 and
equality standard form)
17
Pass; consistent with statement and ledger
Inference 4.1.1 (Comparison of n = 3 and n = 4)
6
Pass; consistent with statement and ledger
Lemma 4.4 (Size limits for triple-deficiency families)
14
Pass; consistent with statement and ledger
Lemma 4.5 (Four supplement types for triple-deficiency
families)
21
Pass; consistent with statement and ledger
Lemma 4.6 (Join-irreducibles of the four classes of
triple-deficiency families)
39
Pass; consistent with statement and ledger
Theorem 4.2 (Complete classification of triple-deficiency
families at equality budget)
9
Pass; consistent with statement and ledger
Inference 4.2.1 (Minimum budget for the three-deficiency
layers)
3
Pass; consistent with statement and ledger
Inference 4.3.1 (Strict hierarchy for the generator budget)
4
Pass; consistent with statement and ledger
Inference 4.3.2 (Structural uniqueness of the extreme at
budget 2n −3)
4
Pass; consistent with statement and ledger
Lemma 5.1 (Capacity lower bound)
5
Pass; consistent with statement and ledger
Lemma 5.2 (Cluster-like general position construction)
18
Pass; consistent with statement and ledger
Theorem 5.1 (Sharpness of the full capacity spectrum)
30
Pass; consistent with statement and ledger
Theorem 5.2 (Quantitative stability radius of support
and coverage)
18
Pass; consistent with statement and ledger
Theorem 5.3 (Non-openness of equality for common
sphere and single weight)
22
Pass; consistent with statement and ledger
the ledger consists of 26 rows: each row corresponds to a numbered statement in the
main text. The six checks in Table 7 provide criteria, actual readings, and pass rates for
each item; Table 8 shows the number of logical lines and review conclusions for each
proof block in the main text. The complete hash of the accompanying copy can be
found in Appendix G, Table G.2.
Falsification and correction records
Each line of this record is arranged in three categories: original idea, falsification
method, and assetization direction. Only register ideas that have been actually
overturned or narrowed down; The established conclusions are not included in this list.
None.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
43
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger and
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] M. J. A. N. de Condorcet. Essai sur l’application de l’analyse à la probabilité des
décisions rendues à la pluralité des voix. Imprimerie Royale, Paris, 1785.
[2] W. V. Gehrlein. Condorcet’s Paradox. Theory and Decision Library C 40, Springer,
2006.
[3] P. C. Fishburn. The Theory of Social Choice. Princeton University Press, 1973.
[4] N. Bleistein, R. A. Handelsman. Asymptotic Expansions of Integrals. Dover, 1986.
[5] F. W. J. Olver. Asymptotics and Special Functions. Academic Press, 1974.
[6] P. Flajolet, R. Sedgewick. Analytic Combinatorics. Cambridge University Press,
2009.
[7] B. Poonen. Union-closed families. Journal of Combinatorial Theory, Series A, 59
(1992), 253–268.
[8] I. Balla, B. Bollobás, T. Eccles. Union-closed families of sets. Journal of
Combinatorial Theory, Series A, 120(3) (2013), 531–544.
[9] B. Ganter, R. Wille. Formal Concept Analysis: Mathematical Foundations.
Springer, 1999.
[10] G. M. Ziegler. Lectures on Polytopes. Graduate Texts in Mathematics 152,
Springer, 1995.
[11] J. Matoušek. Lectures on Discrete Geometry. Graduate Texts in Mathematics 212,
Springer, 2002.
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger A:
Incomparability of Multi-Coordinate Partial Orders and Limits of Single-Scalar
Aggregation.” Zenodo. https://doi.org/10.5281/zenodo.25618309
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger B: Partial-Order
Ledgers for Three Precedence Relations and Common Linear Extensions.” Zenodo.
https://doi.org/10.5281/zenodo.25618508
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger C:
Order-Theoretic Tools: Galois Connections, Order Dimension, and Formal Concept
Lattices.” Zenodo. https://doi.org/10.5281/zenodo.25618980
44
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger D: Decision
Criteria and Combinatorial Enumeration of Three-Order Branching.” Zenodo.
https://doi.org/10.5281/zenodo.25619074
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger E: Minimal
Formal Contexts, Rectangular Standard Examples, and Isometric Three-Order
Constructions.” Zenodo. https://doi.org/10.5281/zenodo.25643921
[17] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger F: One-Sided
Minimal Contexts, Three-Order Distance Domains, and High-Dimensional
Positive-Weight Covering.” Zenodo. https://doi.org/10.5281/zenodo.25644421
[18] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger G: Threshold
Kernels, Concept Gaps, Chain Spectra, and High-Dimensional Covering.” Zenodo.
https://doi.org/10.5281/zenodo.25644708
[19] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger H: Critical
Exponents of Threshold Kernels, Generator Enumeration for Union-Closed
Families, and Rigidity of High-Dimensional Covering.” Zenodo.
https://doi.org/10.5281/zenodo.25644840
Appendix A. Dual Channel Computation Architecture, File
Hashing, and Cross Comparison
This appendix records the operational layer information for recheckability. All scripts
are located in the build subdirectories of the same directory as this article, with the
following file names and purposes. Verify_main. py is responsible for the exact
polynomial convolution of the main path p (3, n), two candidate equation checking,
complete enumeration of closed families with n equal to 2, 3, and 4, two sets of rational
circle cluster tests with d equal to 3, and four point collinearity and perturbation
determinant tests. Verifiy_independent. py is responsible for independent paths: M ö
bius inversion plus integer base encoding polynomial, set lower bound for enumerating
join irreducible elements, another set of rational centers and perturbation step sizes.
Cross_check.exe reads two JSON files, compares 57 common readings one by one, and
records the pass count, fail count, and script hash prefix.
The output files of the two scripts are readings_main.json, readings_independ. json,
and cross_check. json. The cross comparison results showed a total of 57 items
checked, with 57 items passing and 0 items failing. The main common terms include: p
(3, n) with 9 exact rational values ranging from 2 to 10; The two candidates have 10
exact scores ranging from 2 to 20 in k; The total number of closed families with n equal
to 2, 3, and 4 is 7, 61, and 2480; Nested dictionary distributed by j; The maximum base
and count of the true family budget with n equal to 2, 3, and 4; The budget with n
equal to 3 counts 6 and all are standard shapes; Budget 4 with n equal to 4 has a
maximum count of 12 and all are near the top; The budget 5 with n equal to 4 has a
maximum count of 14 and 12, all of which are standard forms of Theorem 4.1; All three
45
sets of rational geometry tests passed; The determinant after four point perturbation is
non-zero; The floating-point p-value difference of n=80 is less than the negative 7th
power of 10.
The script hash prefix is written back to JSON by cross_check.by when generating cross
comparisons: the first 16 bits of SHA-256 in the main script verify_main.by are 89d4e5
27d85219ce, and the first 16 bits of SHA-256 in the independent script verify_iependent.
py are 8803926bf3646cc6; The first 16 bits of the main reading JSON are c9fcc262c3ce
3405, and the first 16 bits of the independent reading JSON are cd691a6178a9ed6e.
Each time the script is rerun, these prefixes will be recalculated and overwritten. The
main text will use the cross check results locked during Word generation, and the final
value will be based on the current value of cross_checkjson in the same directory.
Appendix B. Reading Table
Table B.1 provides a summary of the total number of closed families with n equal to 2,
3, and 4 and their distribution according to j; Table B.2 provides the maximum budget
base for the true ethnic group; Table B.3 provides the complete cardinality distribution
for j equal to 3 and j equal to 4 when n is equal to 4, which can be used to verify
Theorem 4.1, Theorem 4.2, and Proposition 4.3. All numbers in the table are provided
by two identical scripts without any manual processing.
Table B.1: Distribution of Join-Irreducible Counts for Closed Families with n = 2, 3, 4
n
Total closed families
j = 0
j = 1
j = 2
j = 3
j = 4
j = 5
j = 6
j = 7
2
7
1
3
3
0
0
0
0
0
3
61
1
7
21
28
3
0
0
0
4
2480
1
15
105
400
816
854
291
34
The columns in Table B.1 are summarized by j from the complete distribution. Among
the 21 families where n equals 3 and j equals 2, there are 12 with cardinality 3 and 9
with cardinality 4; Among the 28 families where j equals 3, there are 6 with cardinality
4, 13 with cardinality 5, 6 with cardinality 6, and 1 with cardinality 8; The cardinality
of the three families with j equal to 4 is 6 or 7. Among the 816 families where n equals
4 and j equals 4, there are 12 families with a cardinality of 12, all of which are near top
families; There is one cardinality of 16, which is a full power set.
Table B.2: Maximum Family Size and Count at Each Generator Budget m
n
m = 0
m = 1
m = 2
m = 3
m = 4
m = 5
2
1 (1)
2 (3)
—
—
—
—
3
1 (1)
2 (7)
4 (9)
6 (6)
—
—
4
1 (1)
2 (15)
4 (55)
8 (26)
12 (12)
14 (12)
The parentheses in Table B.2 indicate the number of true and closed families that reach
the maximum cardinality. The lattice where n equals 2 and m equals 2 is not listed as a
true family budget lattice in this article, as all true families with cardinality 3 can
already be generated by 1 or 2 generators; Use dashes in the table to indicate cells that
exceed the upper bound in question. The 12 families with n equal to 4 and m equal to 4
correspond to the near vertex H {s, t}, and the 12 families with n equal to 4 and m
equal to 5 correspond to the n times n-1 standard form of Theorem 4.1.
46
Table B.3: Cardinality Distribution for Join-Irreducible Count j at n = 4
j
Cardinality distribution (cardinality: number)
3
4:60, 5:182, 6:120, 7:12, 8:26
4
5:24, 6:195, 7:300, 8:120, 9:96, 10:55, 12:12, 16:1
5
7:82, 8:252, 9:168, 10:118, 11:114, 12:24, 13:12, 14:12
6
8:15, 9:94, 10:84, 11:48, 12:65, 13:30, 15:4
7
10:12, 11:12, 13:4, 14:6
In the last row of Table B.3, where j is equal to 7 in the cardinality distribution, the six
families with cardinality 14 are exactly the double missing families with two missing
single point sets; The 12 families with a cardinality of 14 in a cardinality distribution
equal to 5 are exactly the standard form of Theorem 4.1, which states that ’a single
point is missing and a binary set contains it’. The cardinality of both is 14, but the join
irreducible elements are different, which directly verifies the distinction between the two
missing families in complement classification and also indicates that only looking at the
cardinality cannot determine the budget lower bound.
Appendix C. Seven Main Theorems Prove and Verify One by
One
Table C.1 lists the key proof steps, dependency lemmas, and machine check support for
each main theorem. The verification criteria are: to prove whether the chain is closed,
whether the equal sign condition is bidirectional, and whether the finite reading is
consistent with the statement.
Table C.1: Proof and Machine-Check Checklist of the Seven Main Theorems
Theorem
Level and status
Key steps
Machine-check support
3.1
L4; Proved +
Measured
Local second-order expansion; C and J integrals; three-tail
area; symbol merging
Exact values p(3, n) for
n = 2–10; residual table for
n = 20, 40, 80
3.2
L2; Proved +
Measured
Odd symmetry; even central term and right-tail symmetry;
Lemma 3.4 two-sided bounds
k = 2–20 consistent scores
(10 items); m = 1, 2, 3
boundary checks
4.1
L4; Proved +
Measured
Single-deficiency exclusion; double-deficiency binary
classification; two j-count types; unique equality sign
Complete enumeration for
n = 3, 4; equality-family
test
4.2
L4; Proved +
Measured
Triple-deficiency maximum size 2; four classes by missing
singles and pairs; j by class; star-class equivalence
In n = 4: 12 of size 13 with
j = 5, 30 with j = 6, 4
with j = 7; agree with
four-class counts
5.1
L4; Proved +
Measured
Capacity lower bound; cluster general position; parabolic
lift; cluster weights and tangent exposure
Determinant test for
s = 6, h = 3 and
s = 8, h = 4 rational circle
clusters
5.2
L3; Proved
Determinant residue bound; support interval; capacity
lower bound transfer
Example s = 6:
δ = 288/1105,
Λ ≈3591.9338, µ = 4/221,
ϵ ≈3.6280 × 10−5
5.3
L2; Proved +
Measured
Common-sphere ownership; first-order transverse
determinant; capacity reduces to d; capacity lower bound
Four-point common circle
and nonzero perturbed
determinant; covering
lower bound 2
The verification of chain closure is as follows. Theorem 3.1 only calls Lemma 3.1, 3.2,
and 3.3, which are proven in Sections 3.2 and 3.3 respectively; Theorem 3.2 only uses
binomial distribution symmetry, while Corollary 3.3 only calls the inductive bound of
47
Lemma 3.4; Theorem 4.1 only calls Lemma 2.1, 4.1, 4.2, 4.3; Theorem 4.2 only calls
Lemma 4.4, 4.5, 4.6; Theorem 5.1 only calls Lemma 5.1, 5.2 and the parabolic constant
equation; Theorem 5.2 uses only determinant multilinearity and Cauchy inequality;
Theorem 5.3 only uses parabolic constant equation, spherical strict convexity, and linear
determinant expansion. The equal sign conditions of the seven theorems are all
bidirectional statements, with no gaps in proving only necessary or only sufficient.
Appendix D. Symbol Table
Table D.1 summarizes the main symbols and their first appearance positions
throughout the text. To avoid symbol ambiguity, "prime number" is not used as any
variable name in the main text; P represents Condorcet probability p (k, n) and
parabolic mapping p (x) in different contexts, distinguished by the number of
parameters and the content of parentheses.
Table D.1: Main Symbol Table
Symbol
Meaning
First appearance
p(k, n)
Probability that a fixed candidate is the Condorcet winner
Section 2.2
P(k, r; x)
Threshold kernel: conditional probability of defeating an opponent
given a voter threshold vector
Section 2.2
es
s-order elementary symmetric polynomial
Section 2.2
J(H), j(H)
Set of non-zero join-irreducibles of the closed family H and its
cardinality
Section 2.1
Hs,t
Near-top family: t ∈A implies s ∈A
Section 4.4
h(P)
Maximum number of points of P on an affine hyperplane
Section 2.3
Par(P), Supp(P)
Pareto-optimal set and positive-weight support set
Section 2.3
covsup, covsgn
Positive-weight coverage and arbitrary signed-weight coverage
Section 2.3
δ, µ, Λ
Minimum determinant value, minimum support interval, and cofactor
upper bound in the stability radius
Section 5.4
Appendix E. Failure Records, Withdrawal Records, and Version
Keys
This article recorded two types of failures during the construction process and both
were addressed before finalizing the main text. The first type is the sign error of the
asymptotic behavior of the three voters: in the early days, only the integral q exp (- e 2)
with the full positive limit was calculated, resulting in a positive 1 divided by the root
n, ignoring the truncation of the three tails of the cube, leading to the sign of the
second-order coefficients being positive. This error was discovered by precise readings of
n equal to 20, 40, and 80: the root n multiplied by (A_n minus C) tends from the
negative side towards negative 2, rather than positive 2; Subsequently, calculate the
three tails of Lemma 3.3 and confirm that positive 1 and negative 3 merge to form
negative 2. The second type is geometric tag reuse error: in the initial version of the
main script, when constructing clusters with s equal to 8, the cluster variable with s
equal to 6 was overwritten, resulting in the coordinates with s equal to 6 in JSON being
written as four points; The lower bound of the independent script set was found to be
inconsistent with the number of coordinates in two sets of coordinate tests.
Subsequently, the two clusters were stored separately in independent variables and ran
48
again. All 57 cross comparisons passed.
This article does not retract the proven main theorem. The above two situations are
construction layer failures and do not involve mathematical proposition truth values;
The failure record is kept here so that the reviewer knows which readings have triggered
branch checks. The version key is: build directory, terminate final draft machine check
and build_2; Main script verify_main.by; The independent script verify_indident.py;
Cross_check. py cross script; Main reading readings_main.json; Independent
Readings_indiependion.json; The cross result is cross_check. json. After each rewrite
or rerun of the script, the three commands are rerun in order and generate a new cross
result. The main table only references the last consistent reading.
Appendix F. Cross Comparison Checklist of 57 Items
This appendix lists all 57 checks in cross_check. json line by line, making it easier for
reviewers to check the consistent range of two sets of readings without running the
script. The term ’two paths consistent’ in the table indicates that the item is a
composite structure, and the nested dictionaries of the main script and independent
scripts are equal by key; ’Passed’ indicates that the Boolean check is true; The
remaining numbers are either exact readings given by both sides or common
floating-point readings. All 57 items passed without any failures.
Cross-Comparison Checklist of 57 Items
Serial number. Check key; Two common readings
1. p3_exact_2; 1/2
2. p3_exact_3; 17/54
3. p3_exact_4; 2/9
4. p3_exact_5; 21/125
5. p3_exact_6; 359/2700
6. p3_exact_7; 33569/308700
7. p3_exact_8; 67/735
8. p3_exact_9; 13913/178605
9. p3_exact_10; 67079/992250
10. two_candidate_2; 1/4
11. two_candidate_4; 5/16
12. two_candidate_6; 11/32
13. two_candidate_8; 93/256
14. two_candidate_10; 193/512
15. two_candidate_12; 793/2048
16. two_candidate_14; 1619/4096
17. two_candidate_16; 26333/65536
18. two_candidate_18; 53381/131072
19. two_candidate_20; 215955/524288
20. closed_total_n2; 7
21. by_j_n2; Two paths are consistent
22. budget_n2_m0; {’max_size’: 1, ’count’: 1}
23. budget_n2_m1; {’max_size’: 2, ’count’: 3}
24. budget_n2_m2; {’max_size’: 4, ’count’: 1}
49
25. closed_total_n3; 61
26. by_j_n3; Two paths are consistent
27. budget_n3_m0; {’max_size’: 1, ’count’: 1}
28. budget_n3_m1; {’max_size’: 2, ’count’: 7}
29. budget_n3_m2; {’max_size’: 4, ’count’: 9}
30. budget_n3_m3; {’max_size’: 8, ’count’: 1}
31. closed_total_n4; 2480
32. by_j_n4; Two paths are consistent
33. budget_n4_m0; {’max_size’: 1, ’count’: 1}
34. budget_n4_m1; {’max_size’: 2, ’count’: 15}
35. budget_n4_m2; {’max_size’: 4, ’count’: 55}
36. budget_n4_m3; {’max_size’: 8, ’count’: 26}
37. budget_n4_m4; {’max_size’: 16, ’count’: 1}
38. n3_eq_count; 6
39. n3_eq_low_type; True
40. n4_m4_count; 12
41. n4_m4_near_top; True
42. n4_m5_count; 12
43. n4_m5_low_type; True
44. proper_budget_n3_m0; {’max_size’: 1, ’count’: 1}
45. proper_budget_n3_m1; {’max_size’: 2, ’count’: 7}
46. proper_budget_n3_m2; {’max_size’: 4, ’count’: 9}
47. proper_budget_n3_m3; {’max_size’: 6, ’count’: 6}
48. proper_budget_n4_m0; {’max_size’: 1, ’count’: 1}
49. proper_budget_n4_m1; {’max_size’: 2, ’count’: 15}
50. proper_budget_n4_m2; {’max_size’: 4, ’count’: 55}
51. proper_budget_n4_m3; {’max_size’: 8, ’count’: 26}
52. proper_budget_n4_m4; {’max_size’: 12, ’count’: 12}
53. geo_s6; True
54. geo_s8; True
55. geo_s4_before; True
56. geo_s4_after; -21/1250
57. p3_n80_numeric; 0.003573711416843217
Items 1 to 9 in the cross-comparison list correspond to the precise scores of the three
voters in Table 1; Theorem 3.2 corresponds to 10 to 19 terms, with scores ranging from
2 to 20 at the ten even endpoints of k; 20 to 43 items correspond to the total number of
closed families with n equal to 2, 3, and 4, distributed by j, checked for the maximum
budget base and equal sign type; Items 44 to 52 are the nine grid readings of the true
ethnic budget table B.2; Items 53 to 55 correspond to two groups of rational circle
clusters and a four point common circle front check; 56 items correspond to four
perturbation determinants; 57 items correspond to floating-point values where n equals
80. Reading together with Table B.3, we can locate the three sets of cardinality 13
counts for the three missing classifications in a complete enumeration of n=4: j=5, 6,
and 7 are 12, 30, and 4 respectively, corresponding to the fourth, second, third, and first
classes of Theorem 4.2.
50
Appendix G. Complex Components, Readings, and Hashes
The three recalcitrable materials in this article are submitted along with the
manuscript: the recalculation script recheck-QRE-py, the reading ledger
readings-QRE.csv, and the reading theorem correspondence in Table G.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
number, and readings without a corresponding theorem will not be recorded.
Table G.1: Correspondence between Readings and Theorems
Reading
Value
Theorem
How to read
p(3, n), n = 2 to 10
exact values
2: 1/2; 3: 17/54; 4: 2/9; 5: 21/125; 6:
359/2700; 7: 33569/308700; 8: 67/735;
9: 13913/178605; 10: 67079/992250
3.1
Sequential power integration of the
threshold kernel polynomial; agrees
with the exact-value table
Two candidates, even
k = 2 to 16
2: 1/4; 4: 5/16; 6: 11/32; 8: 93/256;
10: 193/512; 12: 793/2048; 14:
1619/4096; 16: 26333/65536
3.2
Evaluate (1 −
 2m
m

/22m)/2; endpoints
match
True closed families
with empty set, n = 4
2479
4.1
Enumerate 215 empty-set families;
remove the full family: 2480 −1 = 2479
j-distribution of n = 4
triple-deficiency
families
j = 5: 12; j = 6: 30; j = 7: 4
4.2
Screen size-13 closed families and
compute join-irreducibles; star family
with j = 5 has 12 members
Maximum size and
count for n = 4,
budget j ≤5
14; 12
4.1
Full enumeration, filter by j;
maximum size 14 attained by exactly
12 standard forms
Table G.2: Hashes of Complex Components
File
Content
First 12 hex digits of SHA-256
recheck-QRE.py
Recalculation script for this paper
cc362e3b258e
readings-QRE.csv
Reading ledger for this paper
7abccc05a733
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table G.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
51
