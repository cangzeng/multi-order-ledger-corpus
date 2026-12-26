Multi-Order Ledger G: Threshold Kernels, Concept
Gaps, Chain Spectra, and High-Dimensional Covering
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 26, 2026
Abstract
This article focuses on four clues: precise integration of threshold kernel, gap
between formal background concept numbers, rectangular chain spectrum, and
high-dimensional positive weight coverage. Firstly, the winning probability of a
fixed candidate Condorcet is written as the integral of the threshold kernel to the
power of n −1 on the unit cube, and transformed into a finite rational sum;
Provide a symmetric expansion and exact probability table for the four and five
voter kernels, with values consistent with the complete profile enumeration item
by item. Secondly, it is proven that the number of background concepts in n × n
must not exceed 3.2 ^ (n-2) when it is less than 2 ^ n, and the equal sign family is
fully characterized; Simultaneously provide the counting formula A (n, k) A (m, k)
for the concept lattice of a rectangular background as a chain, and the label
counting j! K! For the bilateral reduced background! /|Aut(L)|. Finally, the sharp
bound ceil (s/d) covered by high-dimensional positive weight Pareto is proved
using parabolic lifting and clustered spherical general position construction, and
the conclusion is extended to any sign weight.
Keywords: formal background; Conceptual lattice; Condorcet winner; Threshold kernel;
Chain spectrum; Positive weight scalar coverage; General location; Accurate counting
1
Introduction
This article investigates seven publicly available problems that are independent of each
other but share limited combination tools. They belong to three main lines: precise
probability determined by random majority, concept counting and structural
classification of formal background, and sharp bounds covered by high-dimensional
positive weight Pareto. Each mainline provides a verifiable closed form or precise
construction, accompanied by a limited set of readings that do not rely on third-party
libraries. First, state the precise meanings of the seven questions, and then explain the
content and interrelationships of the seven main theorems.
1.1
Seven Questions
The first question comes from the Condorcet winner probability under strict majority
rule. There are k voters and n candidates, and each voter’s strict preference order is
1
independently and uniformly selected from n linear orders. Call candidate a the
Condorcet winner, if a simultaneously defeats the other n-1 candidates in a majority
comparison of k voters; When k is even, the majority of votes strictly exceed k/2, so
there can be at most one Condorcet winner on the same profile. The problem is to give
a closed form expression for the probability p (k, n) of a fixed candidate a becoming the
winner, and transform it into a finite step exact rational operation; Specifically, provide
precise values of candidate numbers 2 to 8 for k=4 and k=5, and verify them with full
profile enumeration.
The second problem is the same as the first problem, but focuses on algebraic structure:
the threshold kernel P (k, r; x) is a symmetric polynomial about k variables, where r=
floor ((k-1)/2). When k=4, it is 1 −e2+2e3 −3e4, and when k=5, its symmetric
expansion includes five terms: 1, e2, e3, e4, and e5. The problem is not to write the
kernel long, but to explain why the integral of the (n-1) power of this kernel on the unit
cube is exactly equal to the probability of a fixed candidate winning, and how the
coefficients of the symmetric polynomial determine the exact denominator.
The third question is about the formal background corresponding to n × n Boolean
matrices. Consider the columns of a matrix as a support set of n attributes on n
objects, and the concept lattice of the background is composed of all the intersections of
these support sets. The concept number reaches its maximum value of 2 ^ n if and only
if the column support happens to be all the remaining atoms, and this equal sign is
clear. The question is: If the number of concepts is strictly less than 2 ^ n, what is the
maximum it can reach? How many backgrounds have reached this maximum value? Is
its column structure unique to label substitution? In the zero set model, this problem is
equivalent to: what is the maximum size and equal sign structure of the union closure
of n sets if it is not equal to the entire power set.
The fourth question is the spectral version of the third question. How many
backgrounds are there when the concept lattice of an n × m rectangular background is
exactly a k-element chain. Here, n objects and m attributes are not required to be
equal, and the number of layers in the chain k ranges from 1 to n+1. The problem
requires providing a closed form that is consistent for all n, m, and k, and explaining
why it is the product of two independent layer counts, rather than a coincidence that
only holds for n=m.
The fifth issue is the label counting of bilateral reduced backgrounds. Given a finite
lattice L, let J (L) be a join irreducible element set without base elements, and M (L) be
a meet irreducible element set without top elements, j=|J(L)|, k=|M(L)|. Fix the object
set to j labels and the attribute set to k labels. Ask how many background concept
lattices are isomorphic to L, and how many object concepts correspond one-to-one with
J (L) and attribute concepts correspond one-to-one with M (L). The question requires
the answer to be written as a closed form of j, k, and the order of the automorphism
group, and to be reviewed class by class in all contexts of 2 × 2 and 3 × 3.
The sixth question comes from the coverage of positive scalar weights in multi-objective
optimization. Given a finite set of points P ⊂R ^ d, it is said that x ∈P is maximized
under the weight w, if w · x ≥w · y holds for all y ∈P; If all coordinates of w are
strictly positive, w is called a positive weight scalar. The coverage number cov_Sup (P)
of a positive weight scalar is the minimum number of positive weights that maximizes
each x ∈P under a certain positive weight scalar, allowing the same weight to maximize
multiple points simultaneously. The positive weight direction in three-dimensional
corresponds to the center of the plane, and generally, each positive weight hits at most
2
three points at a certain position, so cov_stup (P) ≥ceil (s/3). The problem is: for any
d ≥3 and any point number s ≥1, are there s general positions of points that make the
Pareto optimal point set, positive weight support point set, and origin set coincide, and
cov_stup (P)=ceil (s/d) exactly reaches the lower bound. Here, s does not need to be a
multiple of d, and the remainder cluster must be processed separately. Embedding
three-dimensional structures with constant coordinates cannot be used.
The seventh question is the robust version of the sixth question. If the weight
coordinates are allowed to take any symbol, is it possible for the number of points that
can be maximized simultaneously for a single power to exceed d? If not, for the general
set of position points mentioned above, allowing any symbol weight cannot reduce the
coverage to below ceil (s/d). The problem requires a unified proof for any d ≥3, and
distinguishes between three cases where the last coordinate of the weight is positive,
negative, or zero.
1.2
Content of the Seven Main Theorems
The seven main theorems in this article correspond to the seven questions mentioned
above one by one.
Overview: Theorem 3.1 (Threshold Kernel Integration) defines P (k, r; x) as the
probability of at most r negative judgments among k independent heterogeneous
Bernoulli judgments for any k ≥1, n ≥2, where r=floor ((k-1)/2). The probability of a
fixed candidate becoming a Condorcet winner is p (k, n)=
R
_ [0,1] ^ k P (k, r; x) ^
(n-1) dx, and if P (k, r; x) ^ (n-1)=P _ α c_ α x ^ α, then p (k, n)=P _ α c_ α/Q
_ {i=1} ^ k (α _i+1). The probability of a Condorcet winner is n p (k, n). This
theorem locks continuous integration and finite exact sum simultaneously, proving the
assumption of independence of comparison events between candidates, but obtained by
conditioning the score vector of fixed candidates.
Overview: Theorem 3.2 (exact list of fourth and fifth voters) When k=4, P (4,1; x)=1
−e2 (x)+2e3 (x) −3e4 (x); When k=5, the threshold r=2, and the corresponding
exact probabilities p (4, n) and p (5, n) on n=2,..., 8 are a set of rational numbers,
where p (4,4)=197/2304 and p (5,4)=31/144, respectively. This table is consistent with
the complete profile enumeration of four voters and five voters, including 28368 fixed
candidate wins and 113472 existing winners among 331776 profiles of four voters and
four candidates.
Overview: Theorem 4.1 (Classification of Near Top Gap and Equal Signs): Let n ≥2
and C be the number of concepts in the n × n formal background. If C<2 ^ n, then C
≤3 · 2 ^ (n −2). The equal sign holds if and only if the zero set of the background
column is composed of n-1 different single point sets {v1},..., {vv {n-1}} and a binary
set {s, t} after column permutation, where s ∈{v1,..., vv {n-1}}, t is not in this set; In
other words, n-1 column supports are residual atoms, and the remaining column support
lacks two 1s. Under a fixed label, there are n (n-1) n in the equal sign background! One.
Overview: Theorem 4.2 (Rectangular Chain Spectrum) For any positive integer n, m, k,
let T (n, m, k) be the number of elements in the concept lattice of n x m Boolean
background and the number of background elements in the chain. Let A (n, k)=P _
{j=0} ^ {k-1} (-1) ^ j C (k-1, j) (k-j) ^ n. Then T (n, m, k)=A (n, k) A (m, k). When
k=1, A (n, 1)=1, corresponding to the generation of unit prime lattice for empty zero
set family; When k=n+1, A (n, n+1)=n! Corresponding to the situation where all n
different layers are hit.
Overview: Theorem 4.3 (Bilateral Reduced Label Counting) Let L be a finite lattice, j=
3
|J(L)|, k=|M(L)|. If the object set is fixed to j labels and the attribute set is fixed to k
labels, then the concept lattice is isomorphic to L and the number of backgrounds with
object concepts exactly J (L) and attribute concepts exactly M (L) is j! K! /|Aut(L)|.
The number is calculated separately according to the isomorphism class of L; There are
a total of 6 reduced backgrounds in the 2 × 2 background, and 156 reduced
backgrounds in the 3 × 3 background. The class by class readings of all seven
isomorphic classes satisfy the formula.
Overview: Theorem 5.1 (High dimensional positive weight covering sharp bounds) For
any d ≥3 and any s ≥1, there exists P ⊂R ^ d such that | P |=s, Par (P)=Supp (P)=
P, and cov_stup (P)=ceil (s/d). Construct points on a strictly convex parabolic surface
of R ^ (d-1), place each cluster on the same (d-2) - sphere, and maximize the positive
weighted inner product, which is equivalent to minimizing the Euclidean distance to the
center of the sphere; The centers of each cluster are separated and all coordinates are in
a general position, so that each weight covers at most d points, and k=ceil (s/d) cluster
weights cover exactly all points.
Overview: Theorem 5.2 (Symbolic Weight Robustness) For any d ≥3, if P is
constructed from the general position mentioned above, then for any non-zero weight w
∈R ^ d (coordinates can be positive, negative, or zero), the maximum number of
points that can be simultaneously maximized under w is d. Therefore, when any
symbolic weight is allowed, covering P still requires at least ceil (s/d) weights;
Combining the positive weight coverage of Theorem 5.1, the coverage number of any
symbol weight is exactly ceil (s/d).
1.3
Method and Hardness Description
The proof strength of this article is annotated in three levels to avoid using scale or
term density to impersonate difficulty. Proven means that the main text provides a
complete deductive proof without relying on unstated lemmas; Measured indicates that
the reading is accurately recalculated and cross matched by a dual channel script;
Proposed is only used for unproven extrapolation explicitly listed at the end of the
article, and the main theorem in this article does not use Proposed. L1 to L4 after the
theorem label represent the hierarchical structure of the proof: L1 is direct substitution
and elementary counting, L2 is local algebraic simplification plus finite verification, L3
is a complete proof that requires structural lemmas and inverse construction, L4 is
global extremum classification and locks all structures at the equal sign. According to
this caliber, Theorem 4.1 is L4, Theorems 3.1, 4.2, 4.3, 5.1, and 5.2 are L3, and
Theorem 3.2 is L2. The L mark only describes the organization of the proof and does
not replace line by line verification.
There are only three tools shared by the three main threads: intersection, union, and
closure counting of finite sets; The row column symmetry of Boolean matrices and M ö
bius inversion; Count the intersection points between a sphere and a hyperplane in
Euclidean space. The first two transform discrete problems into finite grids and
polynomial coefficients, while the third transforms continuous support problems into
distance minimization. The difficulty of Theorem 4.1 lies not in enumeration but in
equal sign classification: it is necessary to prove that non fully merged closures maintain
the same gap after recursively removing a single point layer and lock the only possible
binary generator. The difficulty of Theorem 4.3 lies not in the formula, but in whether
the action of the automorphism group is free: it is necessary to generate lattice elements
using both join irreducible and meet irreducible elements, excluding non trivial
4
stabilizers. The difficulty of Theorem 5.1 lies in the remainder cluster: when s is not
divided by d, the last cluster is less than d, but the general position of all points must
still be maintained, and the upper bound of each weight up to d points cannot be broken
by individual vertices. The difficulty of Theorem 5.2 lies in the fact that when the last
coordinate of the weight degenerates, the support set degenerates from a sphere to a
hyperplane, and must be sealed separately with the condition of no d-point coplanarity.
Threshold kernels and concept gaps
Threshold kernel
Chain spectrum
Concept gap
Gap size
Threshold kernels organize concepts by chain spectra, and con-
cept gaps measure the distance between successive layers.
• kernel
• chain
• gap
• spectrum
Figure 1: Threshold kernels organize concepts by chain spectra, and concept gaps measure the
distance between successive layers.
2
Preparatory knowledge and unified approach
2.1
Collections, Closures, and Formal Background
All sets in this article are finite sets. Let G be the object set and M be the attribute
set; A formal background is a triplet (G, M, R), where R ⊂G × M. For A ⊂G and B
⊂M, let A ’={m ∈M: for all g ∈A, gSm}, B’={g ∈G: for all m ∈B, gSm}; The
common attribute of an empty set is all M, and the common object of an empty
attribute set is all G. Mapping A 7→A "is a closure operator, and its closed set is called
the extension of the concept; Dually B 7→B "is an attribute closure operator. Each
concept can be written as (A ′′, A ′), and the concept lattice is sorted by its extension.
If only the extension is recorded, the concept lattice is isomorphic to a closed set family
enclosed by intersection on G; If we consider the column support S m={g: gRm} as a
subset of G, then the extended closed set family is exactly {∩_ {m ∈I} S m: I ⊂M},
where the empty intersection is G.
Equivalently, let the zero set U_m=G −S2m, that is, U_m is the entire set of elements
in G that do not belong to the support of S2m. Supplement sets transform intersection
into union, transform the extended closed set family into a union closed set family H=
{∪_ {m ∈I} U_m: I ⊂M}, and define emptiness as ∅. So the concept number C=| H
|. This zero set model is repeatedly used in Section 4 of this article: the column
information of a background is completely determined by its zero set generators U_1,...,
U_m, and the number of concepts is the number of different results of all subfamilies of
5
these generators. The two obvious but crucial observations are: H pairs and closes; Each
generator U_j itself belongs to H. Conversely, any family containing ∅and generated
from at most m finite and closed sets can be implemented by some n × m background,
so the zero set model corresponds one-to-one with the background enumeration.
For finite lattice L, this article adopts the joint irreducible element without base
element and the meet irreducible element without top element convention: x is called a
joint irreducible element, if x̸ = 0 and x exactly covers one element; X is called a meet
irreducible element, if x̸ = 1 and x happens to be covered by an element. J (L) and M
(L) are sets of these two types of elements, respectively. The reason why the agreement
does not include a base element and a top element is that each element can be uniquely
written as a union of several join irreducible elements, and the base element corresponds
to a null union; Each element can be uniquely written as the intersection of several
meet irreducible elements, with the vertex corresponding to the empty intersection. If
the base element or top element is included, the number of labels in the standard
background will appear to be coincidental on the surface and structurally incorrect. For
the binary chain C2, J (C2) only contains the top element, and M (C2) only contains
the bottom element; For the ternary chain C3, J contains intermediate and top
elements, and M contains base and intermediate elements. Both chains satisfy | J |=| M
|=2, therefore they contribute the same factorial molecules in the reduced count, but
different orders of the automorphism group will give different readings.
This article refers to the background (G, M, R) as bilateral reduction, if | G |=| J (L) |,
| M |=| M (L) |, and each object concept corresponds to a join irreducible element, and
each attribute concept corresponds to a meet irreducible element. The ’reduction’ here
refers to the structural dimension, not simply ’no repeated rows or columns’. For
example, in a 2x2 background, an object can have blank lines but still correspond to
join irreducible elements; Enumeration cannot use non empty lines as filtering criteria,
and must be based on the J and M counts of the concept lattice.
2.2
Strict Majority and Threshold Kernel
There are k voters and n candidates, numbered with [k]={1,..., k} and [n]={1,..., n}.
The preference order of each voter i is independent and uniform over n strict linear
orders. Let r=floor ((k −1)/2), which is the maximum integer that equates "no more
than r votes against" to "strictly more than k/2 votes in favor". Specifically, when k=
2r+1, the strict majority is at least r+1 votes; When k=2r, the strict majority is at
least r+1 votes, and in both cases, the number of opposing votes does not exceed r.
Define a threshold kernel for x=(x_1,..., x_k) ∈[0,1] ^ k
P(k,r;x)=P_{j=0}^{r} P_{|S|=j} Q_{i∈S} x_i Q_{i/∈S}(1−x_i).
When k=1, r=0, P (1,0; x)=1 −x_1; When k=2, r=0, P (2,0; x)=(1-x_1) (1-x_2),
which means that two voters cannot produce a strict majority in a tie vote; When k=3,
r=1, and P (3,1; x) is precisely the probability of at least two referees winning; When
k=4, r=1, and P (4,1; x) is the probability of at least three referees winning. This
kernel is a multiple linear symmetric polynomial of x: each variable has a maximum
degree of 1, and the commutative variables remain unchanged. Treating k voters as "k
independent judges" of fixed candidate a is only a conditional language: conditional on
a’s score vector for each opponent, each voter’s relative judgment becomes independent
Bernoulli, and different opponents are also independent; When unconditional, these
comparative events are not independent, and the main text will clearly address this.
This article stipulates that p (k, n) represents the probability of a fixed candidate a
6
being a Condorcet winner, and q (k, n)=n p (k, n) represents the probability of at least
one Condorcet winner existing. Due to the strict majority relationship, it is impossible
for two different candidates to defeat each other at the same time (if a strictly defeats b,
then b cannot strictly defeat a), and the events of different candidates becoming
Condorcet winners do not intersect with each other, so q=n p does not need to be
excluded. When k=2 and n ≥3, strict majority may still not exist; When k is an odd
number, the symmetry p (k, 2) is equal to 1/2, because one of the two candidates
precisely obtains a strict majority; For any k, n=2, p (k, 2)=1/2, for the same reason.
The endpoints of this symmetry are p=1/2 and q=1 for k=5 and n=2 in the table.
2.3
Domination, Support, and General Position
Given a finite set P ⊂R ^ d. X ∈P is called Pareto optimal, and if there is no y ∈P
such that y_i ≥x_i holds for all i and at least one inequality is strict; Let Par (P) be
the optimal point for all Pareto. For the weight w ∈R ^ d, it is said that x is
maximized under w, and if w · x ≥w · y holds for all y ∈P; If each coordinate of w is
strictly positive, it is called a positive weight scalar. Call x the positive weight support
point, and if there is a positive weight w that maximizes x under w; Supp (P) is the
overall positive weight support point. The coverage number cov_Sup (P) of a positive
weight scalar is the minimum cardinality of the set of positive weight scalars that
maximizes each x ∈P at least under some positive weight scalar; Allow one weight to
maximize multiple points simultaneously.
Two general facts are repeatedly used in the main text. Firstly, Supp (P) ⊂Par (P): If
x is not degraded by y̸ = x coordinates and at least one coordinate is strictly dominant,
then any strict positive weight w satisfies w · y>w · x, so x cannot be maximized by
positive weight. Secondly, if x is not dominated by any y-coordinate, then x ∈Par (P);
However, the points in Par (P) may not necessarily be supported by a unique positive
weight, as points on non convex frontiers may only be supported by non negative weight
key states. Therefore, this paper does not equate Par with Supp in general, but
explicitly verifies in the construction that each point is strictly supported by a positive
weight unique support.
The general position of the point set is stated in this article according to the projection
coordinates. Let d ≥3, and assign x=(x_1,..., x_ {d-1}) ∈R ^ (d-1) to point p (x)=
(x_1,..., x_ {d-1}, C −| x | ^ 2) ∈R ^ d on the parabolic surface. The general
position of X ⊂R ^ (d-1) is defined as if any d points in X are not on the same
hyperplane, and any d+1 points are not on the same sphere. When d −1=2 in three
dimensions, it is conditionally transformed into any three non collinear points and any
four non collinear points; When d −1=3 in four-dimensional space, it is conditioned
that any four points are not coplanar and any five points are not spherical. If the sphere
degenerates into a point or has a radius of zero, we consider it as a degenerate sphere
with a radius of zero; Due to the differences in points, any zero radius sphere containing
at most one point will not affect the counting in the following text.
2.4
Accurate Reading and Status Marking
All integer value readings are generated by Python standard library scripts and do not
use numpy, sympy, or floating-point approximations. The main script verify_main.by
uses polynomial dictionary convolution, zero set closure enumeration, column support
intersection closure enumeration, integer determinant and rational number Gaussian
7
elimination; The independent script verifiy_independent. py uses Boolean truth table
M ö bius inversion with integer based encoding convolution, enumeration by row bit
mask closure, dynamic programming layer counting, direct J/M counting, and
geometric search with different random seeds. Both scripts read only the same
definition and do not share function implementations; All common readings are written
into their respective JSON and compared item by item at the end. The main table only
cites two sets of values with consistent readings.
The reading status is divided into three categories. Proven indicates that the
proposition has a complete proof in the main text; Measured means that the finite value
or finite enumeration is precisely generated by the script and consistent with the
independent implementation; Proven+Measured represents both general proof and
limited instance readings. Extrapolation without proof and precise readings only
appears in Section 6.3 and is clearly marked as unproven observation, not included in
the seven main theorems. The theorem numbering adopts a continuous sequence of 3.1,
3.2, 4.1, 4.2, 4.3, 5.1, and 5.2, with two lines in Section 3, three lines in Section 4, and
two lines in Section 5; The lemmas cited in the proof are numbered by section, and
cross section lemmas are labeled with section numbers.
3
Strict Majority Condorcet Winners: Threshold Kernel and
Precise Integral
3.1
Model, Conditionalization, and Threshold Kernel
This section converts the winning probability of a fixed candidate Condorcet into an
integral of a k-variable symmetric polynomial. Let n ≥2 and k ≥1. Take a uniform
random variable U (i, c) ∈[0,1] independently for each voter i and candidate c, and
rank the candidates in descending order of U (i, c) to obtain the strict preference order
of voter i. Due to the fact that continuous distribution is almost always non parallel,
the preference order of each voter is uniformly distributed on n! Linear orders, and the
preference orders of different voters are independent. Conversely, any independent and
uniform strict preference profile can be represented by this set of independent and
uniform scores; Therefore, calculating probabilities in this model does not compromise
generality.
Fixed candidate a. Let x_i=1 −U (i, a), i.e. x_i is the sum of the scores of candidate
a. X=(x_1,..., x_k) is independent and uniform on [0,1] ^ k. Given x, for any
opponent b̸ = a, the condition for voter i to rank b above a is U (i, b)>U (i, a), with a
conditional probability of 1 −U (i, a)=x_i; Due to the independence of U (i, b) across
voters and opponents, these events are independent across i and b. So for a fixed b, the
number of voters who rank b above a is a heterogeneous Bernoulli sum, with a success
probability of x_1,..., x_k. Candidate A strictly defeats B if and only if the number of
voters who rank B above A does not exceed r=floor ((k-1)/2). Therefore, the
conditional probability is
P(k,r;x)=P_{j=0}^{r} P_{|S|=j} Q_{i∈S} x_i Q_{i/∈S}(1−x_i).
After conditioning, the score vectors of different opponents b are not correlated with
each other, so the conditional probability for a to defeat all n-1 opponents
simultaneously is P (k, r; x) ^ (n-1). Integrating x on the unit cube yields p (k, n).
Write this argument as a theorem and provide a finite sum form.
8
Theorem 3.1 (Threshold Kernel Integration; L3; Proven): Let k ≥1, n ≥2, r=floor
((k-1)/2), and P (k, r; x) be defined by the above equation. The probability of a fixed
candidate becoming the Condorcet winner is
p(k,n)=
R
_[0,1]^k P(k,r;x)^(n−1) dx.
If P (k, r; x) ^ (n-1) is expanded into the sum of multiple monomials P _ α c_ α x ^
α, where α=(α _1,..., α _k) passing through a non negative integer vector, then
p(k,n)=P_α c_α / Q_{i=1}^{k}(α_i+1).
The probability of having at least one Condorcet winner is q (k, n)=n p (k, n).
[ Verified ]
The meaning of saving: The winning probability of a fixed candidate Condorcet is equal
to the integral of the threshold kernel power, and can be written as a finite rational sum
of the cause sub coefficients divided by π (α _i+1). It is easy to misunderstand as:
treating the comparison events of different opponents as unconditionally independent,
or treating the finite sum formula as a similar integral.
prove. According to the above score representation, when a is fixed, the probability of a
defeating each opponent b under the condition of x is P (k, r; x), and the score vectors
of different opponents b are independent. Due to the strict majority relationship being
antisymmetric, it is not possible for a to defeat b and b to defeat a on the same profile
simultaneously. Therefore, the event where a becomes the winner is the intersection
event where "a defeats all b̸ = a". Conditional independence gives the conditional
probability P (k, r; x) ^ (n-1), and the first equation is obtained by integrating x.
For the second equation, consider P (k, r; x) as a polynomial with respect to k
variables; Due to the fact that each variable has a maximum of 1 degree in each
Bernoulli term, P is multilinear. After expanding P ^ (n-1), each monomial takes the
form of c_ α x_1 ^ (α _1)... x_k ^ (α _k). Integral separation variables on unit cube:
R
_[0,1]^k x_1^(α_1). . . x_k^(α_k) dx = Q_{i=1}^{k}
R
_0^1 t^(α_i) dt =
Q_{i=1}^{k} 1/(α_i+1).
Sum up each item to obtain the second equation. The sum is finite and each term is a
rational number, therefore p (k, n) is an exact rational number.
Finally, due to strict majority rule, it is impossible for two different candidates to defeat
each other at the same time, and the events of different candidates winning do not
intersect with each other; The probability of each fixed candidate being the same is p
(k, n), and the sum of n events is the existence of a winner, so q (k, n)=n p (k, n).
Certificate completed.
The proof of Theorem 3.1 does not assume that "a beats b" and "a beats c" are
independent in an unconditional sense; The two are related through a shared a-score
vector. After conditioning on the score vector of a, the opponent’s score vectors are
independent of each other to obtain a power of (n-1). This conditioning is the core of
the proof and also the common mistake of treating unconditional comparison events as
independent to obtain incorrect values. For example, when k=1, r=0, P (1,0; x)=1 −x,
integral
R
0 ^ 1 (1 −x) ^ (n −1) dx=1/n, which is exactly equal to the probability
that the only voter ranks a first; When k=2, r=0, P=(1 −x_1) (1 −x_2), and the
integral is equal to 1/n 2, which is exactly equal to the probability that both voters
rank a first. Both endpoints are consistent with the direct probability, indicating that
there is no mismatch between the kernel and the exponent.
Inference 3.1.1 (Finite Sum Algorithm; L2; Proven): For a given k, n, calculating p (k,
n) only requires three steps: the first step is to use binomial expansion to obtain up to 2
^ k non-zero monomial coefficients of P (k, r; x); The second step is to perform (n-1)
9
dictionary convolutions on this set of monomials and merge similar terms to obtain a
coefficient table for P ^ (n-1); Step three, accumulate c_ α/π (α _i+1) for each
exponential vector α, and approximate it with rational numbers. The entire process
only involves integer addition, integer multiplication, and rational number division,
without the need for numerical integration.
[ Verified ]
The meaning of saving: p (k, n) can be accurately calculated in three steps: binomial
expansion, dictionary convolution, and rational number summation. The entire process
does not require numerical integration/can be easily misread as: reading "can be
accurately calculated" as a closed form with only one denominator, or as a complexity
linear with n.
prove. The coefficients of the first step can be directly read out by the M ö bius
inversion of the Boolean truth table: on x ∈{0,1} ^ k, P (k, r; x) takes the value 1 if
and only if the number of 1s does not exceed r. The truth table is included as a subset
for M ö bius inversion to obtain the monomial coefficients of the multilinear polynomial.
The second step of dictionary convolution is to expand the definition of polynomial
multiplication by merging similar terms without changing the polynomial. The third
step is given by the term by term integration formula of Theorem 3.1. Each step is a
finite precision operation, so the algorithm terminates and outputs an exact rational
number. Certificate completed.
3.2
Symmetrical Kernel of Four Voters and Five Voters
For k=3, r=1, the probability that the kernel P (3,1; x) has at most one opposing vote
is equal to the probability that at least two voters rank a above b. Directly expand P
(3,1; x)=1 −e2 (x)+2e3 (x), where e_j is a j-th order basic symmetric polynomial. For
k=4, r=1, check each item with 0 and 1 opposing votes one by one, and obtain the
following proposition.
Proposition 3.2 (Symmetric Unfolding of the Fourth and Fifth Voter Cores; L2; Proven)
For k=4, let e2 be a j-th order basic symmetric polynomial of the four variables, then
P(4,1;x)=1−e2(x)+2e3(x)−3e4(x).
For k=5, let e_j be a j-th order basic symmetric polynomial of five variables, then
P(5,2;x)=1−e3(x)+3e4(x)−6e5(x).
[ Verified ]
The meaning of preservation: The four and five voter threshold kernels are respectively
expanded into explicit combinations of basic symmetric polynomials, and these
expansions are consistent with the coefficients of complete profile enumeration/easily
misinterpreted as: treating the expansion of basic symmetric polynomials as only formal
identities, ignoring that their coefficients are fixed by strict majority thresholds.
prove. Taking k=4 as an example. P (4,1; x) is the sum of 0 opponent tickets and 1
opponent ticket:
P(4,1;x)=(1−x_1)(1−x_2)(1−x_3)(1−x_4)+P_{i=1}^{4} x_i Q_{j̸=i}(1−x_j).
Fully expand the first term, where the constant term is 1, the sum of coefficients for the
first term is - e1, the sum of coefficients for the second term is+e2, the sum of
coefficients for the third term is - e3, and the sum of coefficients for the fourth term is+
e4. For the second term, where i is fixed, the first term of x_i Q _ {j̸ = i} (1-x_j) is+
x_i, totaling+e1; the second term is - x_i P _ {j̸ = i} x_j=- P _ {j<l} 2x_jx_l,
totaling -2e2; and the third term is+x_i P _ {j<l j, l̸ = i} x_jx_l=+P _ {j<l<q}
3x_jx_lxq, total+3e3; the fourth term is - x_1x1x2x_3x3x4x_4, which appears once
10
for each i, for a total of 4 terms, total -4e4. When the two terms are added, the e1
coefficient -1+1=0; E2 coefficient 1-2=-1; E3 coefficient -1+3=2; The e4 coefficient is
1-4=-3. So P=1 −e2+2e3 −3e4.
For k=5, r=2, P is the sum of three opposing votes: 0, 1, and 2. A fixed subset U of s
elements is used, and the terms containing x_U in the expansion must select j variables
from U to retain x, while the remaining s-j variables take negative constant terms.
Therefore, the coefficient of x_U is (-1) ^ (s-j) C (s, j); Sum up j=0,1,2 again, and the
coefficient of e-s is a_s=P _ {j=0} ^ {min (2, s)} (-1) ^ (s −j) C (s, j). Calculate
item by item: When s=0, a_0=1; When s=1, a1=-1+1=0; When s=2, a2=1 −2+1=0;
When s=3, a_3=-1+3-3=-1; When s=4, a_4=1 −4+6=3; When s=5, a_5=-1+5-10=
-6. Therefore, P (5,2; x)=1 −e3+3e4-6e5. Certificate completed.
The k=4 kernel of Proposition 3.2 takes the value 1 −6/4+2 · 4/8 −3/16=1 −1.5+1
−0.1875=5/16 at x_i=1/2, which is exactly the probability that at least three out of
four voters support a ((C (4,3)+C (4,4))/16=5/16). The value of k=5 kernel at x_i=1/
2 is 1-10/8+3 · 5/16 −6/32=1-1.25+0.9375-0.1875=1/2, which happens to be the
probability of at least three out of five voters supporting a (C (5,3)+C (5,4)+C (5,5))/
32=16/32. The verification of two point values indicates that the coefficients of
symmetric expansion are consistent with the threshold. Note that at x_i=1/2, the
kernel value itself is the probability of winning in a single pairwise comparison, rather
than the probability of a fixed candidate winning among all opponents; The latter also
needs to take (n-1) power and integrate, for example, four voters and two candidates p
(4,2)=
R
P=5/16, while four voters and four candidates p (4,4)=197/2304, not (5/16) ^
3=125/4096. This is also the direct reason why conditioning must preserve the a score
vector.
3.3
Accurate Probability Table for Voters Four and Five
According to Theorem 3.1 and Proposition 3.2, the kernel of four voters only contains
four terms: 1, e2, e3, and e4, and the kernel of five voters only contains four terms: 1,
e3, e4, and e5. Both can be convolved (n-1) times with integer coefficients, and then
summed up with the denominator π (α _i+1). The main script and independent script
were computed using dictionary convolution and M ö bius inversion with integer
encoding convolution, respectively, and the results were consistent item by item.
Theorem 3.2 (exact list of fourth and fifth voters; L2; Proven+Measured) For k=4 and
k=5, the exact values of the fixed candidate Condorcet winning probability p (k, n) and
the existence of a winner probability q (k, n)=n p (k, n) on n=2,..., 8 are shown in
Table 1. Each fraction in the table is the simplest rational number, and the numerator
and denominator given by two independent scripts are the same bit by bit.
Table 1: Condorcet Exact Probabilities for Four and Five Voters
n
p(4, n)
q(4, n)
p(5, n)
q(5, n)
2
5/16
5/8
1/2
1
3
4/27
4/9
67/216
67/72
4
197/2304
197/576
31/144
31/36
5
1107/20000
1107/4000
32019/200000
32019/40000
6
1043/27000
1043/4500
269513/2160000
269513/360000
7
15359/540225
15359/77175
608721061/6050520000
608721061/864360000
8
91745/4214784
91745/526848
767419/9219840
767419/1152480
11
[ Verified ]
The meaning of saving: The threshold kernel for the four and five voters has an explicit
symmetric polynomial, and the table values of p (4, n) and p (5, n) at n=2,..., 8 are
equal to the complete profile enumeration item by item/easily misread as:
approximating the rational numbers in the table as numerical values, or extrapolating
the four and five voters table to all k.
prove. Theorem 3.1 gives integrals and finite sums; Proposition 3.2 provides kernel
expansions for k=4 and k=5. Unfold the kernel into 12 terms (k=4: constant term 1,
six quadratic terms, four cubic terms, one quartic term) or 17 terms (k=5: constant
term 1, ten cubic terms, five quartic terms, one quintic term) in binomial form, perform
n-1 convolutions and merge similar terms, then sum the factorial denominators of α _i
to obtain the rational numbers in the table. The entire process involves precise
operations on integers and rational numbers. The main script uses a polynomial
dictionary to convolve exponential vectors, while the independent script uses a Boolean
truth table M ö bius to invert coefficients and convolve integers with hexadecimal
encoded exponents; Two sets of implementations do not share functions, and the output
is consistent item by item (see Appendix A, Table A.1). Therefore, the status of the
numerical table is Proven+Measured. Certificate completed.
To verify that the integral model in Theorem 3.1 did not mistake the comparison events
for independent, Table 2 provides readings for small-scale complete enumeration. For
the smaller of k and n, enumerate all (n!) ^ k preference profiles and directly determine
whether there is a Condorcet winner and whether a fixed candidate 0 wins based on
strict majority relationships, without using any polynomial or integral codes.
Table 2: Complete Preference-Profile Enumeration Verification of Condorcet Probabilities
Enumeration
k
n
Profiles
Fixed-winner
profiles
Winner-exists
profiles
Check
Independent
script
3
3
216
68
204
68/216 = 17/54
Two scripts
4
2
16
5
10
5/16
Two scripts
4
3
1296
192
576
192/1296 = 4/27
Main script
4
4
331776
28368
113472
28368/331776 =
197/2304
Independent
script
5
2
32
16
32
16/32 = 1/2
Two scripts
5
3
7776
2412
7236
2412/7776 = 67/216
The fixed number of winners for the three voters and three candidates in Table 2 is 68,
and the number of winners is 204, with a fixed probability of 17/54 and an existence
probability of 17/18; Out of the 331776 profiles with four voters and four candidates,
28368 fixed candidates emerged victorious and 113472 existing winners emerged, with
approximately 197/2304 and 197/576 respectively. The total number of profiles for four
voters and three candidates is 1296, not 13824 for 24 ^ 3; When there are three
candidates, each voter only has six linear orders, and four voters independently choose,
so the total number is 6 ^ 4. The total number of five voters and three candidates is 6 ^
5=7776, with a fixed number of 2412 winners, which is exactly 67/216. The total
number of enumerations in each row matches (n!) ^ k, and the fixed number of winners
multiplied by n equals the number of winners (because each candidate is symmetric and
strictly majority unique), which can be used as a self consistent check for the
12
enumeration program.
As shown in Table 1, p (4, n) decreases rapidly with n: 5/16=0.3125 for n=2, 197/2304
≈0.08550 for n=4, and 91745/4214784 ≈0.02177 for n=8; The corresponding values
for the five voters are 1/2 for n=2, 31/144 ≈0.21528 for n=4, and 767419/9219840 ≈
0.08324 for n=8. The term ’decreasing with n’ here serves as an observation record of
the readings in the table, not as a monotonicity theorem; The complete proof of
monotonicity requires a separate analysis of the integral’s variation with n, and this
article does not include unproven observations as the main theorem. The denominators
in Table 1 only contain minor prime factors such as 3, 5, 7, etc., derived from the
product structure of the integral denominator π (α _i+1); The common factor between
the numerator and denominator before rounding is automatically rounded off by the
script.
Chain spectra and high-dimensional covering
Chains
Spectrum
Weight vector
Covering radius
The chain spectrum fixes the weight profile, and the
covering radius is determined by its extremal layer.
• chain 1
• chain 2
• spectrum
• radius
Figure 2: The chain spectrum fixes the weight profile, and the covering radius is determined by
its extremal layer.
4
Concept counting of 4 formal backgrounds: near top gap,
chain spectrum, and reduced labeling
4.1
Zero Set Model and Projection Lemma
The background of this section is (G, M, R), | G |=n, | M |=m; Unless otherwise
specified, the background is represented by an n × m Boolean matrix, with rows
corresponding to objects, columns corresponding to attributes, and 1 representing
association. Let the support set of the mth column be denoted as Sm={g ∈G: gRm},
and the null set be denoted as U_m=G −Sm. According to Section 2.1, the entire
extended closed set of the background is {∩_ {m ∈I} S2m: I ⊂M}, where the empty
intersection is G; after taking the complement, the extended closed set family and the
merged closed set family
H={∪_{m∈I}U_m: I⊂M}
One by one correspondence, and the number of concepts is equal to | H |. Voids do not
belong to H, so ∅∈H. This correspondence is referred to as the zero set model below. It
13
converts the ’concept count’ into the ’union closure size of up to m generators on an
n-ary set’, separating the row and column labels of the matrix.
Lemma 4.1 (Zeroset Model; L1; Proven) assumes that the background has n objects and
m attributes, and the column zero set is U_1,..., U_m ⊂G. The concept number C is
equal to the number of elements in the closed family H generated by U_1,..., U_m.
Specifically, C is not related to the specific numbering of rows and columns, but only to
the role of the generator’s multiple sets on G.
[ Verified ]
The meaning of saving: The number of concepts is equal to the size of the closed family
generated by the zero set column, relying only on the role of the zero set multiple set on
the object set/easily misunderstood as: treating the number of concepts as a simple
union of the zero set column, or thinking that row and column numbering will affect the
number of concepts.
prove. For any subset of attributes I ⊆M, let B=I. Its export set B ’=∩_ {m ∈I}
S2m is the object set; The extension of each concept is formed as B ’(in fact, concept
(A, B) satisfies A=B’). Obtain G −B ′=∪_ {m ∈I} (G −S m)=∪_ {m ∈I} U_m
by taking the complement set; When I=∅, B ’=G, the complement is an empty set, that
is, an empty union, and also belongs to H. Conversely, the complement of any element
∪_ {m ∈I} U_m in H is equal to ∩_ {m ∈I} S2m=(I)’, which is an extension of the
concept (B ’, B "). Therefore, taking the complement set provides a bijective extension
of the concept family to H, while maintaining the number of elements. Certificate
completed.
Here is a projection observation repeatedly used in equal sign classification. Let H be a
closed family on [n], containing ∅, and generated from at most n sets. If {a} ∈H, a is
called an interior single point of H. Let A be the set of all individual points within the
group, r=|A|, B=[n]−A, b=|B|=n−r. Because H is closed, every subset of A is in H.
Also, because {a} ∈H is the union of several generators, at least one generator is equal
to {a}, and different generators correspond to different a. After extracting these r single
point generators, there are at most b remaining generators. Note that H_B={U ∩B: U
∈H}, which is generated from the traces of the remaining generators on B, contains ∅,
and is closed. If H_B is not 2 ^ B, then consider H_B as a closed family generated by
at most b sets on B; If H_B=2 ^ B, then for each β ∈B, a single point {β} ∈H_B
must be generated by a trace of some remaining generator exactly equal to {β}, because
there can only be one non empty set equal to a single point on several sets of B.
Therefore, whether H_B is equal to the power set determines two completely different
counting structures. This observation will be addressed separately in the proof of
Theorem 4.1.
4.2
Near top gap and equal sign structure
Theorem 4.1 (Near Top Gap and Equal Sign Classification; L4; Proven+Measured): Let
n ≥2, the background be an n × n Boolean matrix, and the number of concepts be C.
If C<2 ^ n, then
C≤3·2^(n−2).
The equal sign holds if and only if there is a selected element t ∈G and a partner s ∈G
−{t}, such that the column zero set multiplicity is exactly
{{v}: v∈G−{t}} ∪{{s,t}},
Among them, s ∈G −{t}. In other words, among n sets of zero columns, there are n-1
different single point sets that cover all elements of G - {t}; The remaining one is the
14
binary set {s, t}, whose partner s belongs to the n-1 single point elements, and t is the
only element without a single point zero set. Equivalently, n-1 column supports are
residual atoms of G, and the last column support lacks both s and t 1s. Fixed object
label and column label, equal sign background has a total of n (n-1) n! One.
[ Verified ]
The meaning of saving: When the number of background concepts in n × n is less than
2 ^ n, it must not exceed 3.2 ^ (n-2), and the equal sign classification is exactly n-1
single point zero sets plus one binary zero set. It is easy to be misunderstood as:
treating "less than 2 ^ n" as having no gaps, or misinterpreting the equal sign family as
any n columns of residual atoms plus one column.
prove. According to Lemma 4.1, it is only necessary to prove the closed family H
generated by n generators on an n-ary set. If H̸ = 2 ^ [n], then | H | ≤3 · 2 ^ (n-2), and
lock the equal sign structure. The following is an inductive proof of the upper bound
and equal sign structure: let f (n) be the maximum size of all proper closed families
(including ∅, not equal to 2 ^ [n]) generated by at most n sets on [n], then f (1)=1, f (2)
=3, and f (n)=3 · 2 ^ (n-2) for n ≥2; And the family that reaches f (n) precisely has
n-1 interior single points and one binary generator containing the remaining elements.
The family that reaches 3 when n=2 is directly visible: it must contain ∅, a single point,
and a binary set containing that single point, conforming to the equal sign structure.
Prove the upper bound first. When n=1, the proper closed family only has {∅}, and f
(1)=1. When n=2, if both {1} and {2} are in H, {1,2} ∈H and H is complete;
Therefore, proper H can contain at most one single point, plus ∅and at most two sets of
that single point. If it contains {1,2}, then f (2)=3. Assuming n ≥3 and for integers
less than n, both the upper bound and equal sign structure hold. Take proper and close
the family H, where A is the set of interior single points, r=|A|, B=[n]−A, b=n−r. Due
to H proper, r ≤n-1, therefore b ≥1.
Scenario 1: H_B is a proper and closed family on B. H_B is generated from at most b
traces, therefore the inductive assumption (b<n) states that | H_B | ≤f (b). Mapping
U 7→U ∩B maps H to H_B, and each trace T ∈H_B has at most 2 ^ r original
images, because the A part of the original image can only be a subset of A. Therefore, |
H | ≤2 ^ r | H_B | ≤2 ^ {n −b} f (b). If b=1 and f (1)=1, then | H | ≤2 ^ {n-1}<3.2
^ {n-2}; If b ≥2, assuming f (b) ≤3 · 2 ^ {b −2}, | H | ≤2 ^ {n −b} · 3 · 2 ^ {b −
2}=3 · 2 ^ {n −2}. For subsequent locking of the equal sign, please note that when b
≥2, if | H_B |=f (b), then the induced equal sign structure contains at least one single
point {β} in H_B; When any U ∈H satisfies U ∩B={β}, since β ∈B does not belong
to A, U must contain at least one element in A, otherwise {β}=U ∈H will cause β ∈A.
Therefore, the original image of this trace is at most 2 ^ {r −1}, so | H | ≤2 ^ r f (b)
−2 ^ {r −1}<3.2 ^ {n −2}. So situation one cannot obtain 3.2 ^ {n −2}.
Scenario 2: H_B=2 ^ B. For each β ∈B, there exists a residual generator V_β such
that V_ β ∩B={β}. These V_ β values are different from each other, totaling b, and
up to b remaining generator positions have been used up; If there are any other
generators, they can only be within A, and the set within A has already been generated
by a single generator, without changing H. Therefore, the generators can be written as
{a}( ’a∈A’ ), And V β={β} ∪C β (β ∈B), where C β is a non empty subset of A.
β does not belong to A guarantee that C β is non empty. Take T ⊂B, let C_T=∪_
{β ∈T} C_β, and agree that C_∅=∅. The set with trace T in H is exactly S ∪T ∪
C_T, where S takes all subsets of A, so there are 2 ^ {r −| C_T |} sets of this type.
Therefore
15
|H|=P_{T⊂B} 2^{r−|C_T|}=2^r+P_{∅̸=T⊂B}2^{r−|C_T|}.
For non empty T, C_T is non empty, so | C_T | ≥1, and each term is at most 2 ^ {r
−1}. so
|H|≤2^r+(2^b−1)2^{r−1}=2^r(2^{b−1}+1/2).
If b=1, then | H | ≤2 ^ r · (3/2)=3 · 2 ^ {r −1}=3 · 2 ^ {n −2}, equal if and only if |
C_B |=1. If b ≥2, then 2 ^ {b −1}+1/2 ≤3 · 2 ^ {b −2} strictly holds (2.5<3 when
b=2; When b ≥3, the left side is less than 2 ^ b and the right side is 0.75 · 2 ^ b, so |
H |<3.2 ^ {n −2}. The upper bound is proven.
Lock the equal sign again. Scenario one is strictly less than the upper bound; Scenario 2
only takes an equal sign when b=1, r=n-1, | C_B |=1. At this point, B={t} has only
one element, A=G −{t} has n-1 inliers, and the remaining unique generators are C_B
∪{t}={s, t}, where s ∈A. So the generator of H is exactly n-1 single points {v} (v ∈G
−{t}) and a binary set {s, t}. On the other hand, given t ∈G, s̸ = t, and this set of
generators, H consists of all subsets of A (2 ^ {n-1} in total) and sets containing t and s
(2 ^ {n-2} in total). The two classes do not intersect, with a total of 2 ^ {n-1}+2 ^
{n-2}=3.2 ^ {n-2}, which is indeed proper. Prove the equal sign structure.
Finally, Lemma 4.1 translates the zero set structure back to column support: the zero
set {v} corresponds to column support G −{v}, which is a residue atom; The zero set
{s, t} corresponds to column support G −{s, t}, which is exactly missing the two 1s s
and t. When counting, first select the unique element t that does not have a single
point zero set, which has n types; Choose s ∈G −{t} again, there are n-1 options; The
obtained n sets of zeros are different from each other, and they are arranged into n
numbered columns with n! Types. Therefore, the fixed object label and column label
share n (n-1) n! An equal sign background. Certificate completed.
Note the notation for zero sets and multiple sets in Theorem 4.1: n-1 single point sets
are {v} (v ∈G −{t}), and the remaining one is {s, t}; The total number is n
generators. Due to n ≥2, binary sets are different from single point sets, and n
generators are distinct from each other. Therefore, there are n possible arrangements
for column numbering without dividing by any repeating factors. If a column supported
residual atomic language is used, is it n-1 residual atoms G −{v} (v ∈G −{t}) plus
one residual atom? No, the last one is G - {s, t}, which lacks two 1s and is not a
residual atom. Its size is 1 smaller than the residual atom. This’ n-1 residual atoms plus
a double missing column ’is the complete form of the near top equal sign structure.
Table 3 shows the total enumeration readings for n=2, 3, and 4. Iterate through all 2 ^
(n 2) n × n Boolean matrices, count by zero set and closure, and then count the
maximum number of concepts in the non full background and the number of
backgrounds that obtain that value.
Table 3: Full Enumeration Readings for Near-Top Gaps in n × n Contexts
n
Matrices
Non-full
maximum
concepts
Upper bound
3 · 2n−2
Equal-sign
contexts
Formula
n(n −1)n!
Check
2
16
3
3
4
4
Agree
3
512
6
6
36
36
Agree
4
65536
12
12
288
288
Agree
The three rows in Table 3 simultaneously validate the upper bound and equal sign
count. When n=4, there are a total of 65536 matrices, and the maximum number of
16
concepts in a non full background is 12, which is 4 fewer than the full number of
concepts of 16; There are 288 backgrounds with a size of 12, and formula 4 · 3 · 24=288.
When n=3, the maximum number of non full concepts is 6, of which 36 are obtained;
When n=2, it is 3, and 4 of them are taken. As a supplement, the distribution of all
concepts with n=4 is as follows: 1 appears once, 2 appears 225 times, 3 appears 2500
times, 4 appears 9650 times, 5 appears 15864 times, 6 appears 17640 times, 7 appears
8784 times, 8 appears 6936 times, 9 appears 2304 times, 10 appears 1320 times, 12
appears 288 times, and 16 appears 24 times; The sum of each frequency is 65536, which
is exactly equal to the total number of matrices. Note that concept numbers 11, 13, 14,
and 15 do not appear; This gap is a reading fact for discrete structures, and this article
does not extrapolate it to the general forbidden value theorem for n.
4.3
Chain spectrum of rectangular background
Fixed n, m, k. The concept lattice of n × m background is called a k-element chain, if
its number of concepts is exactly k and the concepts are included in pairwise comparable
extensions; Equivalently, the zero set closed family H is a k-element chain ∅=H_0 ⊂
H_1 ⊂... ⊂H_ {k-1}. This section provides an accurate count of this background.
Theorem 4.2 (Chain Spectrum of Rectangular Background; L3; Proven) Let n, m, and k
be positive integers, and define
A(n,k)=P_{j=0}^{k−1}(−1)^j C(k−1,j)(k−j)^n.
The number of backgrounds where the concept lattice in the n × m Boolean
background is exactly a k-element chain is
T(n,m,k)=A(n,k)A(m,k).
[ Verified ]
The meaning of saving: The number of backgrounds in the k-element chain of the n ×
m background concept lattice is exactly A (n, k) A (m, k), where A (n, k) is the
surjective count reaching k layers/easily misread as: treating the chain condition as a
row column independent condition, missing the surjective constraints in both directions.
prove. First, fix a k-element chain H={H_0, H_1,..., H_ {k-1}}, where H_0=∅, and
H_i strictly contains H_ {i-1}. For each object g ∈G, let the layer label λ (g)=min {i
∈{1,..., k-1}: g ∈H_i}. If g does not belong to H_ {k-1}, let λ (g)=k. Due to strict
chain, each layer in layers 1,..., k-1 has at least one object, otherwise the corresponding
H_i is equal to H_ {i-1}; Layer k is allowed to be empty, corresponding to H {k −1}
not being a complete set. Conversely, given the layer labeling function λ: G →{1,...,
k}, as long as all layers 1,..., k −1 are non empty, let H_i={g: λ (g) ≤i} to obtain a
unique k-element chain. Therefore, the number of k-element chains on an n-element set
is equal to the number of functions that place n labeled objects into k layers and the
first k-1 layers are non empty. From the perspective of tolerance and exclusion, first
remove at least one situation where the first k-1 layer is empty:
Chain number=P _ {j=0} ^ {k −1} (−1) ^ j C (k −1, j) (k −j) ^ n=A (n, k).
Fix chain H again and observe the count of vectors (U_1,..., U_m). H is a closed
family, so each generator U_i must belong to H, that is, U_i=H_ {t_i} for a certain
t_i ∈{0,1,..., k-1}, where t=0 corresponds to an empty set. In order for the union
closure of these m generators to be exactly equal to H, each non empty layer H_1,...,
H_ {k −1} in the chain must appear as at least one generator: because the union of
any number of generators is equal to some H_t, the largest layer label among the
participating generators must be t; if H_t is not in the generator, it is impossible to
merge H_t. On the other hand, as long as each t ∈{1,..., k-1} appears at least once, all
17
H_t can be obtained by a single generator, all of which are still in the chain, so the
union closure is exactly H. Therefore, the generator sequence (t1,..., t_m) is the
sequence {0,1,..., k-1} ^ m that causes each 1,..., k-1 to appear at least once. Similar to
the counting of chains, their number is
A(m,k)=P_{j=0}^{k−1}(−1)^j C(k−1,j)(k−j)^m.
Chain H and the generated meta sequence that satisfy the coverage condition determine
an n × m background one by one: H determines all closed sets, and the generated meta
sequence determines m columns. The two types of choices are independent, so the total
number T (n, m, k)=A (n, k) A (m, k). Certificate completed.
When k=1, the formula gives A (n, 1)=1, A (m, 1)=1, with a total of 1: the only zero
set generator can only be an empty set, the background is all 1, and the concept lattice
is a unit element chain. When k=n+1, A (n, n+1)=n! Because n elements are placed in
n+1 layers and the first n layers are not empty, only one element in each of the first n
layers and one empty element in the last layer can be arranged in n!; at this point, A
(m, n+1)=0. When m<n, T=0 conforms to the fact that the chain length of the n × m
concept lattice is at most min (n, m)+1. For n=m, T (n, n, k)=A (n, k) ^ 2, which is
the square of the same layer count, this is not a fitting but the product of two
independent object sides and attribute sides.
Tables 4.2 and 4.3 provide full enumeration verification. the n × n chain-count display
shows the distribution of the number of chains in n x n (n=2, 3, 4) according to k; the
rectangular chain-count display shows the distribution of chain numbers for several
rectangles n × m. The numbers in each cell are obtained by traversing all 2 ^ (nm)
Boolean matrices of the rectangle and comparing them with T (n, m, k) cell by cell,
with an error of 0.
Chain Counts in n × n Backgrounds
Compare the following items one by one: ’k, n=2, n=3, n=4’.
1; 1; 1; 1
2; 9; 49; 225
3; 4; 144; 2500
4; —; 36; 3600
5; —; —; 576
Chain Counts in Rectangular Backgrounds
Compare the following items one by one: ’n × m, k=1, k=2, k=3, k=4’.
2×3; 1; 21; 24; —
2×4; 1; 45; 100; —
3×2; 1; 21; 24; —
3×4; 1; 105; 600; 360
4×3; 1; 105; 600; 360
The number of k=2 chains with n=4 in the n × n chain-count display is 225=A (4,2) ^
2=(2 ^ 4-1) ^ 2=15 ^ 2; K=3 is 2500=A (4,3) ^ 2=(3 ^ 4-2 · 2 ^ 4+1) ^ 2=50 ^ 2; K=
4 is 3600=60 ^ 2; K=5 is 576=24 ^ 2. The number of chains with k=2 for 2 × 3 in the
rectangular chain-count display is 21=A (2,2) A (3,2)=3 · 7; K=3 is 24=A (2,3) A (3,3)
=2.12; The k=2 of 2 × 4 is 3.15=45, and k=3 is 2.50=100; The k=3 of 3 × 4 is 12 ·
50=600, and k=4 is 6 · 60=360. When n̸ = m in the rectangular case, A (n, k) and A
(m, k) are generally different, but the product structure still holds lattice by lattice,
indicating that the object layer and attribute layer do indeed count independently.
18
4.4
Label counting of bilateral reduced background
In this section, the finite lattice L is fixed. The background (G, M, R) is a bilateral
reduced representation of L. If | G |=j=| J (L) |, | M |=k=| M (L) |, and the concept
lattice of the background is isomorphic to L, under this isomorphism, the object
concepts correspond one-to-one with J (L) and the attribute concepts correspond
one-to-one with M (L). Here, both objects and attributes are numbered with label sets,
comparing whether the relationship matrix is identical bit by bit. First, recall the
existence of the standard reduction background.
Lemma 4.2 (Standard Reduced Background; L2; Proven) Let L be a finite lattice, J=
J(L), M=M(L), Define the relationship j R m on J × M if and only if j ≤m. The
concept lattice of the background is isomorphic to L, with object concepts corresponding
to all elements of J and attribute concepts corresponding to all elements of M.
[ Verified ]
The meaning of saving: Representing L with a standard background defined as j ≤m
on J (L) × M (L), the object concept corresponds to J (L), and the attribute concept
corresponds to M (L). It is easy to misunderstand as: reversing the order relationship
direction of the standard background, or assuming that the standard background is
unique and fixed point by point.
prove. Take A ⊂J, and record the common attribute of A as A ’={m ∈M: for all j ∈
A, j ≤m}. Let x=∨A (empty and take base 0). Since each element m in M satisfies m
≥x if and only if m ≥all j ∈A, A ’={m ∈M: x ≤m}. Take the common object A ′′=
{j ∈J: for all m ∈A ′, j ≤m}. Obviously, every j ≤x belongs to A ′′. On the other
hand, if j ∈J and j is not ≤x, due to the meet irreducible separability property of finite
lattices, there exists m ∈M such that x ≤m but j is not ≤m: taking the maximum
element m in the set {y ∈L: x ≤y and j is not ≤y}; if m can be written as the
intersection of two strictly larger elements m=m1 ∧m2, then both the maximum
elements m1 and m2 satisfy j ≤mi, so j ≤m1 ∧m2=m, which is contradictory.
Therefore, m ∈M. So the corresponding object set of j A ’, that is, j is not in A ", is
contradictory. Therefore, A ′′={j ∈J: j ≤x}. This indicates that the closure A 7→A
"sends A to the principal ideal J {≤∨A}, where different x gives different principal
ideals, and each x=∨{j: j ≤x}, so the extended lattice is isomorphic to L. The dual
argument on the attribute side is the same. Certificate completed.
Theorem 4.3 (Bilateral Reduced Label Counting; L3; Proven+Measured): Let the join
irreducible elements of finite lattice L be j=| J (L) |, and the meet irreducible elements
be k=| M (L) |. If the set of fixed object labels G (| G |=j) and the set of attribute
labels M (| M |=k) are fixed, then the number of backgrounds in the bilateral reduction
representation L is
N(L)=j! k! / |Aut(L)|,
Among them, Aut (L) is the automorphism group of L. This number is not related to
the specific name of the label, only to L.
[ Verified ]
The meaning of saving: When the fixed label object set and attribute set are
isomorphic to L and the object/attribute concepts are exactly J (L) and M (L), the
number of backgrounds is j! K! /|Aut (L) |/is easily misinterpreted as: directly treating
the number of isomorphic classes as the background number of labels, ignoring the role
of automorphic groups.
prove. According to Lemma 4.2, L has a standard reduced background with an object
19
set of J (L), an attribute set of M (L), and a relationship of ≤. Choose any bijective α:
G →J (L) and β: M →M (L), define the labeled background g R m if and only if α (g)
≤β (m). The concept lattice of this background is isomorphic to L, object concepts
correspond to J (L), attribute concepts correspond to M (L), and different (α, β) give
different relationship matrices: if g, m make the comparability of α (g) and β (m)
different, then the corresponding bits of the matrix are different. So at least give j! K! /
|Aut (L) | Before looking at the background, first check the total number j! K! An
orderly pair.
Define the role of Aut (L) on ordered pair sets as follows: ϕ · (α, β)=(ϕ ◦α, ϕ ◦β). If
two ordered pairs (α, β) and (α ’, β’) are given the same labeled background, then for
all g ∈G and m ∈M, there exists α (g) ≤β (m) if and only if α ’(g) ≤β’ (m).
Reconstructing from the standard reduction of two backgrounds, mapping ϕ sends α (g)
to α ’(g), β (m) to β’ (m), and uniquely extends to lattice isomorphism L →L: because
each element is a join irreducible union, ϕ has been determined on J (L), and the lattice
isomorphism is obtained by extending by union operation; The same extension is given
on the attribute side. Therefore, (α ’, β’)=ϕ · (α, β) for a certain ϕ ∈Aut (L).
Conversely, the same orbit clearly provides the same background. Therefore, the
number of backgrounds is equal to the number of orbits.
Finally, explain the freedom of action. If ϕ · (α, β)=(α, β), then for each g, there is ϕ
(α (g))=α (g). α is surjective, so ϕ remains constant on every element of J (L). Each
lattice element is a union of its underlying join irreducible elements, and thus, it is
isomorphic on L. Therefore, it is isomorphic on L. Therefore, each orbit contains | Aut
(L) | ordered pairs, and the number of orbits is j! K! /|Aut(L)|. Certificate completed.
The molecule in Theorem 4.3 is an arrangement of two independent labels; The
denominator is the order of the lattice automorphism group, and multiple lattice labels
from the same background can be absorbed by automorphism. If L has non trivial
automorphisms, different (α, β) will give the same matrix; If the action is not free, the
Burnside lemma must also be used, and here the full lattice is generated by J (L) to
ensure freedom, so division is precise, not approximate. For a 2x2 background, there are
a total of 6 reduced backgrounds in all 16 matrices, belonging to two isomorphic classes:
the ternary chain class j=k=2, | Aut |=1, and the actual 4; Quaternion Boolean lattice
class j=k=2, | Aut |=2, actually 2. For a 3x3 background, there are a total of 156
reduced backgrounds in all 512 matrices, belonging to seven isomorphic classes. Table 4
provides class by class readings.
Table 4: Seven Isomorphic Classes and Formula Verification for 3 × 3 Reduced Contexts
No.
|L|
|J|
|M|
|Aut(L)|
Actual contexts
Formula value
1
4
3
3
1
36
36
2
5
3
3
6
6
6
3
5
3
3
2
18
18
4
5
3
3
2
18
18
5
5
3
3
1
36
36
6
6
3
3
1
36
36
7
8
3
3
6
6
6
The seven rows in Table 4 total 36+6+18+18+36+6=156, which is equal to the number
of matrices that satisfy | J |=| M |=3 among all 512 backgrounds in 3x3. The main
script constructs a lattice based on column support intersection closure, while the
20
independent script constructs a lattice based on row position mask closure. It then
checks the J and M counts and automorphism group order, and the two sets of readings
are completely consistent at 6 for 2 × 2 and 156 for 3 × 3. It should be noted that
Table 4 only lists unlabeled isomorphic classes; The number of matrices of the same
class under fixed labels is given by the formula column, rather than evenly distributing
156. For example, the second type of automorphism group has an order of 6 and only
has 6 fixed label matrices, which is the result of dividing the factorial molecule 36 by 6;
The first type of automorphism is trivial, with a fixed number of labeled matrices of 36.
5
Sharp bounds and symbolic robustness covered by 5-dime
nsional normal weight Pareto
5.1
Parabolic Simplification and General Position Lemma
In this section, we fix d ≥3 and write the point of R ^ d as p (x)=(x_1,..., x_ {d-1}, C
−| x | 2), where x=(x_1,..., x_ {d-1}) ∈R ^ (d-1), | x | 2=P _ {i=1} ^ {d-1} x_i 2,
where C is a sufficiently large constant. The points obtained in this way are all on the
parabolic surface with the opening facing downwards, and all coordinates are positive
when C is greater than all | x_i | 2. For the weight w=(a_1,..., a_ {d-1}, c) ∈R ^ d,
the inner product is
w·p(x)=a·x+c(C−|x|2).
When c̸ = 0, let q=a/(2c), i.e. q_i=a_i/(2c). Substituting a=2c q yields
w·p(x)=cC+c(2q·x−|x|2)=c(C+|q|2−|x−q|2).
This identity maximizes d-dimensional linearity to minimize or maximize d-1-dimensio
nal Euclidean distance: if c>0, w · p (x) max is equivalent to | x-q | 2 min; If c<0, it is
equivalent to the maximum | x-q | 2. When c=0, the inner product degenerates into a ·
x, and the maximum point falls on the supporting hyperplane of R ^ (d-1).
Lemma 5.1 (Parabolic Distance Simplification; L1; Proved) states that for point p (x)
and weight w=(a, c), if c>0, the set of points that maximize w is equal to the set of
points that minimize the Euclidean distance from x to q=a/(2c); If c<0, it is equal to
the set of x that maximizes the distance; If c=0 and a̸ = 0, then it is equal to the
hyperplane truncation that maximizes the linear function a · x. If c=0 and a=0, then
w=0 and is not among the allowed weights.
[ Verified ]
The meaning of saving: After parabolic elevation, the set of points that maximize
positive weight is equivalent to the set of points in the bottom space that are closest to
the center q=a/(2c); When c<0, it is changed to farthest, and when c=0, it degenerates
into a linear functional hyperplane truncation/easily misinterpreted as: ignoring the
sign of the last coordinate c of the weight, treating any affine weight as a spherical
nearest point problem.
prove. Directly substituting it yields the identity w · p (x)=c (C+| q | 2 −| x −q | 2).
c> At 0 o’clock, the right side strictly decreases with | x −q | 2, so maximizing is
equivalent to minimizing the distance; When c<0, the right side strictly increases with |
x-q | 2, so maximizing is equivalent to maximizing the distance; When c=0, only a · x
remains, and the maximum point satisfies a · x=max, located in a hyperplane.
Certificate completed.
The following states the general positional construction lemma used in this section. Its
21
function is not only to ensure that "there are no three points collinear and four points
collinear", but also to ensure that any s points can be divided into k=ceil (s/d) clusters,
each cluster having at most d points and being spherical, with strict separation of
different clusters, while still satisfying the global requirement of no d points being
coplanar and no d+1 points being spherical.
Lemma 5.2 (clustered general positional construction; L3; Proven) For any d ≥3 and
any s ≥1, let k=ceil (s/d). There are k spheres with the same radius (d-2D spheres) S
(q_1, ρ),..., S (q_k, ρ), and s points X={x_1,..., x_s} ⊂R ^ (d-1), satisfying the
following conditions: (1) Each cluster C_j=X ∩S (q_j, ρ) is non empty, | C_j | ≤d,
and | C_j | is d, d,..., d, and the last remainder (if s is not divisible by d); (2) For j̸ = l,
all Cl are located strictly outside the sphere S (q_j, ρ), i.e. | x −q_j |>ρ; (3) All
coordinates of q_j are positive, and all coordinates of X are positive; (4) Any d points
in X are not located on the same hyperplane, and any d+1 points are not located on
the same sphere.
[ Verified ]
The meaning of saving: k=ceil (s/d) equal radius spheres and s points can be
constructed in R ^ (d −1), so that each cluster is non empty, | Cj | ≤d, any d different
clusters of points do not share a hyperplane, and any d+1 non shared spheres/easily
misunderstood as: treating the separation of spherical clusters as an automatic
satisfaction, ignoring the recursive selection of the center and radius of the sphere.
prove. Take radius ρ=1 and k centers q_j=10j (1,..., 1) ∈R ^ (d-1) (j=1,..., k). Each
coordinate is greater than 4, and the distance between the centers of any two spheres is
10 | j-l | √(d-1)>4, so the unit spheres determined by different centers do not intersect
with each other. Let m1=...=m1 {k −1}=d, and m1=s −d (k −1) ∈{1,..., d} (when
k=1, only m1=s). Select m ^ j points one by one on each sphere S ^ j={x: | x −q ^ j
|=1} in the order of j=1,..., k; Let the previously selected point set be X_0.
When selecting a new point x ∈S ∈j, avoid the following finite number of true subsets:
(i) the selected points in X_0; (ii) Affine package of at most d-1 points in X_0- it is at
most an affine subspace of dimension d-2, and its intersection with S2 is the true subset
of S2 (the sphere is not included in any low dimensional affine subspace); (iii) The
sphere determined by any d points in X_0- assuming that these d points are affine
independent, the sphere determined is unique; It cannot be equal to S2, because at
most there are d-1 selected points in this cluster on S2, while the points in other
clusters satisfy | x-q_j | ≥| q_1-q_j | -1>4-1>1 and are not on S2. The intersection of
two different spheres is a sphere or an empty set with a dimension of at most d −2, and
is also a true subset of Sj.
These conditions only generate a finite number of true subsets of S j, and the sphere
cannot be written as a union of a finite number of points or low dimensional spheres
(both of which are zero measurement sets), so there are selectable points at each step.
By selecting all clusters in this way, a set of points X is obtained. Generally, at most d
points in X are affine independent; And when any subset of d+1 points is selected at
the last point, the spheres determined by the remaining d points have already been
avoided, so any d+1 points in X are not spherical. Article (4) is established.
Finally, check items (1) to (3). Each cluster has mj points on S2j, and 1 ≤mj ≤d,
therefore (1) holds. For j̸ = l and x ∈C_l, | x-q_j | ≥| q_1-q_j | −| x-q_1|>4-1=
3>1=ρ, therefore clause (2) holds. The center coordinates of the sphere are 10j ≥10,
and | x-q_j |=1, so each coordinate of x is greater than 10-1>0; The center coordinates
of the sphere are also positive, and clause (3) holds. Certificate completed.
22
The proof of Lemma 5.2 only applies to the fact that a finite number of low dimensional
true subsets cannot cover the sphere, without any limitation on the size relationship
between s and d. Specifically, when the size of the last cluster is the remainder, it is still
placed on the same unit sphere, thus being exposed as a whole by a center weight; It
does not need to be dismantled into individual points and will not damage the general
position. This is the key to advancing the coverage of the Sharp Realm from "s being a
multiple of d" to "all s". If low dimensional structures are embedded with constant
coordinates into high-dimensional structures, the spherical dimension of the cluster will
be reduced to 1, with each weight covering up to 3 points, and the remainder will be
allocated according to the three-dimensional capacity, resulting in only ceil (s/3) instead
of ceil (s/d); Therefore, in high-dimensional cases, the (d-2) - spherical cluster must be
directly constructed in R ^ (d-1), and constant coordinate embeddings cannot be used.
5.2
Right Coverage Ruijie
Theorem 5.1 (High dimensional positive weight Pareto covering sharp bounds; L3;
Proven+Measured) For any d ≥3 and any s ≥1, let k=ceil (s/d). There exists P ⊂R
^ d such that | P |=s, and
Par(P)=Supp(P)=P, cov_sup(P)=ceil(s/d).
[ Verified ]
The meaning of saving: For any d ≥3 and s ≥1, there are s points that make the
Pareto set, support set, and point set coincide, and the positive weight coverage number
is exactly ceil (s/d)/which is easily misunderstood as: assuming that the general
position of the parabolic surface will automatically provide a coverage lower bound after
lifting, ignoring the clustered spherical structure.
prove. Take the point set X ⊂R ^ (d −1) from Lemma 5.2 and the clusters C1,..., Ck,
such that ρ=1 and mj=| Cj |. Let C>1+x_ {x ∈X} | x | 2, define P={p (x): x ∈X} ⊂
R ^ d, where p (x)=(x, C −| x | 2). According to Lemma 5.2 (3), since x is positive, all
coordinates of p (x) are positive, and | P |=| X |=s.
Prove that Supp (P)=P. Take x ∈X, let q=x, and take the weight w=(2x, 1) ∈R ^ d
(the first d-1 coordinates are 2x_i, and the last coordinate is 1). Each coordinate of w
is strictly positive, and according to Lemma 5.1, it corresponds to the center q=x. The
maximum inner product is equivalent to the minimum | y −q | 2. Since the distance is
0 when y=x, and any y ∈X −{x} is different from x and the square of the distance is
strictly greater than 0, p (x) is the only maximization point of w. Therefore, each p (x)
belongs to Supp (P), that is, P ⊂Supp (P).
Prove again that Par (P)=P. The general fact Supp (P) ⊂Par (P) has been explained
in Section 2.3: if p (x) is not inferior to another point y coordinate and at least one
coordinate is strictly dominant, then any strict positive weight w has w · p (x)<w · p
(y), which contradicts the maximization of positive weight p (x). So Supp (P) ⊂Par
(P). According to the definition of Par (P) ⊂P, when combined with P ⊂Supp (P) ⊂
Par (P) ⊂P, the three are equal.
The final number of certificates covered. For any positive weight w=(a, c), since each
coordinate of w is strictly positive, especially c>0. According to Lemma 5.1, the
maximum value of w · p (x) is equivalent to the minimum value of | x-q | 2, where q=a/
(2c). All maximization points are located on a sphere with q as the center and the
minimum distance r_min as the radius; If r_min=0, the sphere degenerates into one
point, naturally at most d; If r_min>0, according to Lemma 5.2 (4), there is no d+1
point common sphere, and the sphere contains at most d points. Therefore, any positive
23
weight scalar can maximize at most d points. To cover all s points, at least ceil (s/d)=k
positive weights are required, so cov_stup (P) ≥k.
Conversely, for each cluster C_j, take its center q_j and weight w_j=(2q_j, 1) ∈R ^
d. The coordinates of w_j are strictly positive, corresponding to the center q_j. The
distance from each point within the cluster to q_j is equal to ρ=1; According to Lemma
5.2 (2), the distance from the points of other clusters to q_j is strictly greater than 1.
Therefore, the minimum distance is only obtained on C_j, and the maximum point set
of w_j happens to be C_j. K weights w_1,..., w_k cover all s points, so cov_stup (P)
≤k. Combining the lower bound, cov_Sup (P)=k=ceil (s/d). Certificate completed.
In the construction of Theorem 5.1, each point is uniquely supported by positive
weights, so Par, Supp, and P coincide; Each cluster weight precisely covers all points of
that cluster, while any positive weight can cover at most d points. If s is not a multiple
of d, the size of the last cluster with the remainder r<s is still covered by the same
spherical weight, so k=ceil (s/d) can still be reached. This solves the problem of whether
the remainder points can maintain the three conditions of "global Pareto optimality,
global positive weight support, and coverage reaching the lower bound" simultaneously.
5.3
Robustness with Symbolic Weights
Theorem 5.2 (Symbolic Weight Robustness; L3; Proven) states that d ≥3, and P is
constructed from the point set in Theorem 5.1. For any non-zero weight w ∈R ^ d
(whose coordinates can be positive, negative, or zero), the maximum number of points
that can be simultaneously maximized under w is d. Therefore, if non-zero weights of
any symbol are allowed, covering P still requires at least ceil (s/d) weights; Combining
the positive weight coverage of Theorem 5.1, any symbol weight coverage number is
exactly equal to ceil (s/d).
[ Verified ]
The meaning of saving: In the general position construction mentioned above, any
non-zero weight can maximize at most d points at the same time, so allowing any
symbol weight to still cover ceil (s/d) can be misinterpreted as: directly using the
positive weight coverage formula as the symbol weight lower bound, or ignoring the
hyperplane truncation of zero coordinate weight.
prove. Write w=(a, c), a ∈R ^ (d-1), c ∈R. There are three situations.
Scenario 1: c>0. According to Lemma 5.1, the maximum point set is located on the
minimum distance sphere centered on q=a/(2c). If there are d+1 points in P on this
sphere, it will contradict Lemma 5.2 (4), which states that there are no d+1 points in
the sphere. Therefore, there are at most d of them.
Scenario 2: c<0. According to Lemma 5.1, maximizing is equivalent to maximizing the
distance to q=a/(2c). All maximization points are located on a sphere with q as the
center and the maximum distance R_max as the radius; If a sphere contains d+1
points, it is also contradictory to have no d+1 points on it. Therefore, there are at most
d of them.
Scenario 3: c=0. At this point, w=(a, 0) and w̸ = 0, so a̸ = 0. w·p(x)=a·x, The
maximization points satisfy the constant value of a · x, all of which fall within an affine
hyperplane of R ^ (d −1). According to Lemma 5.2 (4), any d points are not coplanar,
so the hyperplane can contain at most d-1 points, but not more than d.
In all three cases, a single arbitrary symbol weight can cover up to d points, so covering
s points requires at least ceil (s/d) weights. On the other hand, the positive weight
construction of Theorem 5.1 has already covered all points with k=ceil (s/d) weights;
24
The positive weight is a special case of any symbol weight, so the minimum coverage of
any symbol weight does not exceed k. The upper and lower bounds are consistent, and
the coverage of any symbol weight is equal to k. The proof is complete.
The geometric objects in the three cases of Theorem 5.2 are different: c>0 corresponds
to the nearest sphere, c<0 corresponds to the farthest sphere, and c=0 corresponds to
the supporting hyperplane. If there is no d-point coplanarity condition in Article (4),
when c=0, the hyperplane may contain any number of points, and the coverage number
will decrease; If there is no d+1-point common sphere condition, the sphere may
contain any number of points when c̸ = 0. Two general positional conditions
simultaneously block two ways of degradation. Symbolic weighting does not make the
coverage number lower than the positive weighting coverage number, indicating that the
positive weighting coverage number is sign robust on this construction class.
5.4
Explicit Verification Readings
The main script constructs integer dot clusters for s=1,..., 12, and 15 in 3D, with a
radius of 5 and offset vectors of (5,5), (5, -5), (-5,5) (three-point cluster), (5,0), (-5,0)
(two-point cluster), and (0,0) (single point cluster); Take different positive integer
coordinates for the center of the circle, and verify one by one that any three points are
not collinear, any four points are not collinear, and all cluster weights accurately expose
this cluster. The independent script reconstructs s s=5, 8, 9, 10, and 11 using different
random seeds, and additionally scans 1500 randomly signed integer weights to record
the maximum value of maximizing the number of points simultaneously. Table 5
summarizes the two consistent results: all listed s have zero three-point collinearity, zero
four point collinearity, all cluster weights are accurate, and the maximum number of
hits with any random signed weight does not exceed 3.
Table 5: Case-by-Case Verification of Three-Dimensional Positive-Weight Coverage
s
Cluster sizes
k = ⌈s/3⌉
Collinear triples
Concyclic
quadruples
Exact cluster
weights
Verification
route
1
1
1
0
0
Yes
Main
2
2
1
0
0
Yes
Main
3
3
1
0
0
Yes
Main
4
3,1
2
0
0
Yes
Main
5
3,2
2
0
0
Yes
Two scripts
6
3,3
2
0
0
Yes
Main
7
3,3,1
3
0
0
Yes
Main
8
3,3,2
3
0
0
Yes
Two scripts
9
3,3,3
3
0
0
Yes
Two scripts
10
3,3,3,1
4
0
0
Yes
Two scripts
11
3,3,3,2
4
0
0
Yes
Independent
12
3,3,3,3
4
0
0
Yes
Main
15
3,3,3,3,3
5
0
0
Yes
Main
Choose d=4 for high-dimensional verification. At this point, R ^ (d-1)=R ^ 3. Take a
spherical integer point pool with radius 3 {v ∈Z ^ 3: | v | 2=9}, place 4 affine
independent points in each cluster, and verify that any 4 points are not coplanar and
any 5 points are not spherical. Main script verification s=8 (two clusters 4+4),
independent script verification s=8 and s=9 (three clusters 4+4+1). Table 6 shows the
results: In the four-dimensional space, each cluster of 4 points can still be placed on the
same sphere, and the three cluster case includes a single point cluster, indicating that
the remainder cluster also holds at d=4.
25
Table 6: Verification of Four-Dimensional Positive-Weight Coverage
s
Cluster sizes
k = ⌈s/4⌉
Coplanar
quadruples
Cospherical
quintuples
Exact cluster
weights
Verification
route
8
4,4
2
0
0
Yes
Two scripts
9
4,4,1
3
0
0
Yes
Independent
The readings in Tables 5.1 and 5.2 are not determined by floating-point errors, but by
precise integer determinants: in three dimensions, collinearity is determined to be zero
by a 2x2 determinant, and collinearity is determined to be zero by a 4x4 determinant;
Coplanarity in four-dimensional space is zero using a 3x3 determinant, and a shared
sphere is zero using a 5x5 determinant. Cluster weight verification uses weights (2q, 1)
to calculate the integer inner product of all points (the last term is C −| x | 2, where C
is taken as 10 ^ 15 or 10 ^ 14 to separate the magnitudes of each term), and compares
whether the set of maximum values is exactly equal to the cluster. Therefore, both "0"
and "Yes" in the table are conclusions based on accurate integer readings, not visual
judgments. Appendix F lists all explicit coordinates for 3D s=9 and 4D s=8, which
readers can refer to for review point by point.
6
Localization, Dependence, and Evidence Boundaries
6.1
Dependency Structure of the Seven Main Theorems
Table 7 lists the contents, proof tools, machine check readings, and states of the seven
main theorems. The dependencies in the table only refer to the internal lemmas in this
article; There is no cyclic dependency between the theorems except for the shared
notation and the preliminary facts in Section 2. The two theorems in Section 3 only
rely on conditional probabilities and polynomial integrals; Theorem 4.1 relies on the
zero set model and the induction of union closures, Theorem 4.2 relies on chain layer
decomposition and inclusion exclusion, and Theorem 4.3 relies on the standard
reduction background and the action of automorphism groups; Theorem 5.1 in Section 5
relies on the cluster like general position lemma and parabolic distance reduction, while
Theorem 5.2 relies on the same distance reduction and general position condition. The
dependency graph in graph theory has three layers: the preparatory knowledge layer;
Structural Lemma Layer (Lemma 4.1, Lemma 4.2, Lemma 5.1, Lemma 5.2); Main
theorem layer (Theorems 3.1, 3.2, 4.1, 4.2, 4.3, 5.1, 5.2). The structural lemma layers
are independent of each other, so any main theorem can be independently extracted for
verification.
26
Table 7: Content, Tools, Readings, and States of the Main Theorems
No.
Core content
Proof tool
Key machine reading
Status
3.1
Threshold-kernel integral
and sum (any k)
Conditioning; polynomial
integration
k = 3–6, n = 2–8;
enumeration agrees
L3; Proved
3.2
Exact rational table
(k = 4, 5)
Symmetric expansion;
convolution
44 profiles; 28368
fixed-win
L2; Proved + Measured
4.1
Near-top gap and equality
classification
Zero-set closure; point
projection
n = 2, 3, 4: 4, 36, 288
L4; Proved + Measured
4.2
k-chain count
A(n, k)A(m, k)
Layer decomposition;
inclusion-exclusion
n, m ≤4: error 0
L3; Proved + Measured
4.3
Reduced label count
j!k!/|Aut(L)|
Standard context;
orbit-stabilizer
2 × 2: 6; 3 × 3: 156
L3; Proved + Measured
5.1
Sharp bound ⌈s/d⌉for all
d ≥3, s
Paraboloid; clustered
general position
d = 3: s = 1–12, 15;
d = 4: 8,9
L3; Proved + Measured
5.2
Signed weights hit ≤d
points per weight
Sphere-hyperplane three
cases
Random signed: ≤3 hits
L3; Proved
From Table 7, it can be seen that the three counting theorems (4.1, 4.2, 4.3) are not
simply enumerations: 4.1 requires global equal sign classification, 4.2 requires
independent counting of chain and generator layers, and 4.3 requires freedom of action
for automorphic groups. The division of labor between the two Condorcet theorems
(3.1, 3.2) is "general formula" and "exact numerical verification": 3.1 provides integrals
and finite sums that hold for all k, n, and 3.2 locks symmetric polynomials with rational
tables for k=4,5 and eliminates conditioning errors using complete enumeration. The
division of labor between the two Pareto theorems (5.1, 5.2) is "reachability" and
"upper bound robustness": 5.1 constructs a set of points that reach the lower bound,
and 5.2 proves that even if any symbol is allowed, it cannot break through the same
upper bound. If 5.2 is only regarded as a footnote to 5.1, the general position condition
of the hyperplane required for its degradation at c=0 will be ignored; This article lists it
as the main theorem because the proof covers three cases of weight symbols, and the
conclusion holds for any set of parabolic points at general positions.
6.2
Positioning with Classic Results
The social selection background of the probability of victory in Condorcet can be found
in Condorcet’s original discourse [1] and Borda’s election calculation [2]; The systematic
organization of concepts such as strict majority relations, Condorcet winners, and cyclic
majority can be found in Fishburn [4] and Gehrlein [5], while axiomatic and impossible
directions can be found in Arrow [3]. The core fact used in Theorem 3.1 of this article is
that, when conditioned on a fixed candidate score vector, the comparison events of
different opponents are independent; This makes the fixed candidate winning
probability written as the (n-1) power integral of the threshold kernel. This integral
holds for any k and provides a direct and accurate calculation of the finite sum;
Theorem 3.2 assigns the symmetric kernels and rational tables of k=4 and 5 to the
specific numerator and denominator. Unlike asymptotic estimation in classical
literature, this article does not discuss large n asymptotic behavior, but only provides
the exact identity and finite readings for finite n.
The basic definitions of formal background and concept lattice, closure operator and
reduction background can be found in Ganter and Wille [7], while lattice theory and the
standard representation of join -/meet irreducible elements can be found in Davey and
Priestley [8]. Wille’s original paper [6] provided concept lattice as the starting point for
hierarchical structure restoration. Theorem 4.1 of this article uses a zero set closure
model to transform the concept number near the top gap into a recursive projection of
27
an inner single point; The equal sign structure of "n-1 residual atoms plus a double
missing column" is locked layer by layer in this model. The chain spectrum of Theorem
4.2 comes from the product of the object side layer count and the generator side
coverage count; It is different from the usual Stirling number because the last layer
allows for emptiness. The standard reduction background construction of Theorem 4.3
can be found in [7,8]. In this paper, the count divides the number of permutations of
labeled objects and labeled attributes by the order of the automorphism group, and
proves that the action is free; This count is consistent with the class wise enumeration
of 2 × 2 and 3 × 3 total quantities in Section 4.4.
The Pareto optimality, scalar support, and weight scanning for multi-objective
optimization can be found in Ehrgott [9] and Yu [10]. In a finite set of points, the point
where the positive weight scalar maximizes must be the Pareto optimal point, but the
Pareto optimal point may not necessarily be solely supported by the positive weight;
Theorem 5.1 of this article constructs parabolic and spherical clusters such that each
point is supported by a unique positive weight, resulting in their coincidence. The three
symbol cases in Theorem 5.2 correspond to the nearest sphere, farthest sphere, and
supporting hyperplane, respectively. This classification only applies to the intersection
of Euclidean distance and sphere, and belongs to elementary geometry; It indicates that
the positive weight coverage does not decrease on this construction class due to allowing
negative weight.
6.3
Applicable boundaries and unproven extrapolation
This article separates "proven" and "unproven" and lists the applicable boundaries of
the main theorem to avoid extrapolating finite readings into general conclusions.
Firstly, Theorem 3.1 holds for all k ≥1 and n ≥2, but Table 1 only lists the exact
values of k=4,5 and n=2,..., 8; k=3, More values of 6 can be found in the script reading,
and are not listed one by one in the main text. The complete enumeration of Theorem
3.2 only covers the small-scale cases in Table 2; The 331776 profiles of the four voters
and four candidates have been fully enumerated, but the 24 ^ 5 ≈7.96 million profiles
of the five voters and four candidates have not been fully enumerated in the main text.
Their 31/144 are given by the exact integral of Theorem 3.1 and have not been
exhaustively checked separately. This article does not claim that p (k, n) is monotonic
with respect to n, nor does it provide large n asymptotic behavior; These do not belong
to the seven main theorems.
Secondly, Theorem 4.1 holds for all n ≥2, but the enumeration of total matrices only
achieves n=4; 2 ^ (n 2) matrices with n ≥5 have not been fully traversed, and their
conclusions are guaranteed by general inductive proofs. The absence of concept numbers
11, 13, 14, and 15 in the n=4 distribution is only a fact of the reading of that n, and
this article does not write it as a forbidden value theorem for all n. Theorem 4.2 holds
for all n, m, and k, and the total enumeration covers the finite rectangles in Tables 4.2
and 4.3; Theorem 4.3 holds for all finite lattices, with class wise enumeration covering
all 2x2 and 3x3 reduction backgrounds, without traversing all lattices of greater order.
Thirdly, the proofs of Theorems 5.1 and 5.2 hold for any d ≥3 and any s ≥1, but
explicit coordinate verification only achieves three-dimensional s ≤12, 15 and
four-dimensional s=8, 9; the general position construction of high-dimensional clusters
is avoided by the finite bad condition in Lemma 5.2 and is not enumerated by example.
Lemma 5.2 states that the use of a finite number of low dimensional true subsets on a
sphere does not cover the sphere. This argument is valid and does not provide an
28
explicit coordinate formula for d in general; The explicit formula is only given in the
tables with d=3 and 4. The general positional condition of Theorem 5.2 cannot be
removed: if points are collinear, a linear weight of c=0 can simultaneously maximize
any number of points on the entire line; If points share a sphere, a weight with c̸ = 0
can simultaneously maximize any number of points on that sphere. This article does
not claim that the symbol weight coverage does not decrease for all point sets (including
non general positions).
Except for the boundary explanations mentioned above, the seven main theorems in
this article do not include extrapolation of proposed states; The conclusions listed in
Section 1.2 are supported by textual evidence or precise readings. Section 7 only
summarizes the proven content and does not introduce new hypotheses.
7
Conclusion
This article presents seven main theorems around seven public problems in the direction
of multi order bookkeeping. Firstly, under the strict majority rule for any k voters, the
probability of a fixed candidate becoming the Condorcet winner is equal to the (n-1)
power integral of the threshold kernel P (k, r; x) on a k-dimensional unit cube, and can
be reduced to the sum of a finite number of rational numbers; The probability of a
winner is n times. Secondly, the four voters are nucleated as 1-e2+2e3-3e4, and the five
voters are nucleated as 1-e3+3e4-6e5; The exact rational table with n=2 to 8 is
consistent with the enumeration of complete preference profiles, where the fixed winning
probability of four voters and four candidates is 197/2304, and there are 28368 fixed
winners and 113472 winners among the 177 profiles with 197/576331776 winners.
Thirdly, if the number of concepts in the n × n formal background is strictly less than 2
^ n, then the maximum number of concepts is 3.2 ^ (n-2); The equal sign structure
consists of n-1 columns of residual atoms and a column lacking two 1s, with a total of n
(n-1) n under fixed labels! One, n=2, 3. The total enumeration readings of 4, 36, and
288 are consistent with the formula. Fourthly, the concept lattice of an n × m
rectangular background is a k-element chain with a count of A (n, k) A (m, k), where A
(n, k)=P _ {j=0} ^ {k −1} (−1) ^ j C (k −1, j) (k −j) ^ n; The number of layers
on the object side and the coverage of elements on the attribute side are independent of
each other, explaining the product structure. Fifth, the number of reduced background
labels on both sides of the fixed finite lattice L is | J (L) |! |M(L)|! /|Aut(L)|; The
action of automorphic groups is free, so division is accurate; There are a total of 6 2 × 2
reduced backgrounds and 156 3 × 3 reduced backgrounds, and each of the seven
isomorphic classes satisfies the formula.
Sixth, for any d ≥3 and any s ≥1, there are s general points on the parabolic surface
of R ^ d, so that the Pareto optimal point set, positive weight support point set, and
origin set coincide, and the positive weight scalar coverage number is exactly ceil (s/d);
Construct to place up to d points per cluster on the same (d-2) - sphere, eliminating the
need for individual vertices or sacrificing general positions for remainder clusters.
Seventh, when non-zero weights of any symbol are allowed, a single weight on the same
point set can maximize up to d points simultaneously, because c>0 and c<0 correspond
to the nearest and farthest spheres, respectively, and c=0 corresponds to the supporting
hyperplane; Therefore, symbol relaxation cannot reduce the coverage number to below
ceil (s/d), and the coverage number of any symbol weight is exactly ceil (s/d).
29
The limited tools shared by these results are closure counting, exact rational
polynomials, and spherical intersection; They respectively transform four types of local
obstacles, namely "near top equal sign structure," "layer decomposition of rectangular
chains," "labeled trajectories of reduced backgrounds," and "residue clusters of
high-dimensional coverage," into verifiable non trivial structures. All readings are
recalculated by two independent standard library scripts, and cross comparison is
successful; The proof and readings are listed item by item in the main text and
appendix.
The complex calculation, reading ledger, and hash of this article are concentrated in
Appendix H: each row of Table H.1 corresponds to a numbered statement above, and
Table H.2 provides the first twelve digits of SHA256 for the two files. Any assertion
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
Theorem 3.1. Theorem 3.1 (Threshold Kernel Integration): Let k ≥1, n ≥2, r=floor
((k-1)/2), and P (k, r; x) be defined by the above equation. The probability of a fixed
candidate becoming a Condorcet winner is p (k, n)=
R
_ [0,1] ^ k P (k, r; x) ^ (n-1) dx.
If P (k, r; x) ^ (n-1) is expanded into the sum of multiple monomials P _ α c_ α x ^
α, where α=(α _1,..., α _k) takes a non negative integer vector, then p (k, n)=P _ α
c_ α/π _ {i=1} ^ {k} (α _i+1). The probability of having at least one Condorcet
winner is q (k, n)=n p (k, n).; [ Verified ]; Modeling, Conditionalization, and Threshold
Kernel; The meaning of saving: The winning probability of a fixed candidate Condorcet
is equal to the integral of the threshold kernel power, and can be written as a finite
rational sum of the cause sub coefficients divided by π (α _i+1). It is easy to
misunderstand as: treating the comparison events of different opponents as
unconditionally independent, or treating the finite sum formula as a similar integral.
Inference 3.1.1. Inference 3.1.1 (Finite Sum Algorithm): For a given k and n,
calculating p (k, n) only requires three steps: the first step is to use binomial expansion
to obtain up to 2 ^ k non-zero monomial coefficients of P (k, r; x); The second step is to
perform (n-1) dictionary convolutions on this set of monomials and merge similar terms
to obtain a coefficient table for P ^ (n-1); Step three, accumulate c_ α/π (α _i+1) for
each exponential vector α, and approximate it with rational numbers. The entire
process only involves integer addition, integer multiplication, and rational number
division, without the need for numerical integration.; [ Verified ]; Modeling, Conditionali
zation, and Threshold Kernel; The meaning of saving: p (k, n) can be accurately
calculated in three steps: binomial expansion, dictionary convolution, and rational
number summation. The entire process does not require numerical integration/can be
easily misread as: reading "can be accurately calculated" as a closed form with only one
denominator, or as a complexity linear with n.
30
Proposition 3.2. Proposition 3.2 (Symmetric Unfolding of Fourth and Fifth Voter
Cores) For k=4, let e j be a j-th order basic symmetric polynomial of four variables,
then P (4,1; x)=1 −e2 (x)+2e3 (x) −3e4 (x). For k=5, let e_j be a j-th order basic
symmetric polynomial of five variables, then P (5,2; x)=1 −e3 (x)+3e4 (x) −6e5 (x).; [
Verified ]; The Symmetrical Kernel of Four Voters and Five Voters; The meaning of
preservation: The four and five voter threshold kernels are respectively expanded into
explicit combinations of basic symmetric polynomials, and these expansions are
consistent with the coefficients of complete profile enumeration/easily misinterpreted as:
treating the expansion of basic symmetric polynomials as only formal identities,
ignoring that their coefficients are fixed by strict majority thresholds.
Theorem 3.2. Theorem 3.2 (Accurate Table of Four and Five Voters) For k=4 and k=
5, the exact values of the fixed candidate Condorcet winning probability p (k, n) and
the existence of a winner probability q (k, n)=n p (k, n) on n=2,..., 8 are shown in
Table 1. Each fraction in the table is the simplest rational number, and the numerator
and denominator given by two independent scripts are the same bit by bit. Table 1
Condorcet Precision Probability for Four Voters and Five Voters; [ Verified ]; 4,
Accurate Probability Table of Five Voters; The meaning of saving: The threshold kernel
for the four and five voters has an explicit symmetric polynomial, and the table values
of p (4, n) and p (5, n) at n=2,..., 8 are equal to the complete profile enumeration item
by item/easily misread as: approximating the rational numbers in the table as
numerical values, or extrapolating the four and five voters table to all k.
Lemma 4.1. Lemma 4.1 (Zero Set Model) Suppose the background has n objects and
m attributes, and the zero set is U_1,..., U_m ⊂G. The concept number C is equal to
the number of elements in the closed family H generated by U_1,..., U_m. Specifically,
C is not related to the specific numbering of rows and columns, but only to the role of
the generator’s multiple sets on G.; [ Verified ]; Zero set model and projection lemma;
The meaning of saving: The number of concepts is equal to the size of the closed family
generated by the zero set column, relying only on the role of the zero set multiple set on
the object set/easily misunderstood as: treating the number of concepts as a simple
union of the zero set column, or thinking that row and column numbering will affect the
number of concepts.
Theorem 4.1. Theorem 4.1 (Near Top Gap and Equal Sign Classification): Let n ≥2,
the background be an n × n Boolean matrix, and the number of concepts be C. If C<2
^ n, then C ≤3 · 2 ^ (n −2). The equal sign holds if and only if there exists a selected
element t ∈G and a partner s ∈G −{t}, such that the column zero set multiplicity is
exactly {{v}: v ∈G −{t}} ∪{s, t}}, where s ∈G −{t}. In other words, among n sets
of zero columns, there are n-1 different single point sets that cover all elements of G -
{t}; The remaining one is the binary set {s, t}, whose partner s belongs to the n-1
single point elements, and t is the only element without a single point zero set.
Equivalently, n-1 column supports are residual atoms of G, and the last column support
lacks both s and t 1s. Fixed object label and column label, equal sign background has a
total of n (n-1) n! One.; [ Verified ]; Near top gap and equal sign structure; The
meaning of saving: When the number of background concepts in n × n is less than 2 ^
n, it must not exceed 3.2 ^ (n-2), and the equal sign classification is exactly n-1 single
point zero sets plus one binary zero set. It is easy to be misunderstood as: treating "less
than 2 ^ n" as having no gaps, or misinterpreting the equal sign family as any n
columns of residual atoms plus one column.
Theorem 4.2. Theorem 4.2 (Chain Spectrum of Rectangular Background) Let n, m,
31
and k be positive integers, and define A (n, k)=P _ {j=0} ^ {k-1} (-1) ^ j C (k-1, j)
(k-j) ^ n. The number of backgrounds where the concept lattice in an n × m Boolean
background is exactly a k-element chain is T (n, m, k)=A (n, k) A (m, k).; [ Verified ];
Chain spectrum of rectangular background; The meaning of saving: The number of
backgrounds in the k-element chain of the n × m background concept lattice is exactly
A (n, k) A (m, k), where A (n, k) is the surjective count reaching k layers/easily
misread as: treating the chain condition as a row column independent condition,
missing the surjective constraints in both directions.
Lemma 4.2. Lemma 4.2 (Standard Reduction Background) Let L be a finite lattice,
J=J(L), M=M(L), Define the relationship j R m on J × M if and only if j ≤m. The
concept lattice of the background is isomorphic to L, with object concepts
corresponding to all elements of J and attribute concepts corresponding to all elements
of M.; [ Verified ]; Label counting of bilateral reduced background; The meaning of
saving: Representing L with a standard background defined as j ≤m on J (L) × M (L),
the object concept corresponds to J (L), and the attribute concept corresponds to M
(L). It is easy to misunderstand as: reversing the order relationship direction of the
standard background, or assuming that the standard background is unique and fixed
point by point.
Theorem 4.3. Theorem 4.3 (Bilateral Reduced Label Counting): Let the join
irreducible elements of finite lattice L be j=| J (L) |, and the meet irreducible elements
be k=| M (L) |. If the set of fixed object labels G (| G |=j) and the set of attribute
labels M (| M |=k) are fixed, then the number of backgrounds for the bilateral
reduction representation L is N (L)=j! k! / |Aut(L)|, Among them, Aut (L) is the
automorphism group of L. This number is not related to the specific name of the label,
only to L.; [ Verified ]; Label counting of bilateral reduced background; The meaning of
saving: When the fixed label object set and attribute set are isomorphic to L and the
object/attribute concepts are exactly J (L) and M (L), the number of backgrounds is j!
K! /|Aut (L) |/is easily misinterpreted as: directly treating the number of isomorphic
classes as the background number of labels, ignoring the role of automorphic groups.
Lemma 5.1. Lemma 5.1 (Parabolic Distance Simplification) states that for the above
point p (x) and weight w=(a, c), if c>0, the set of maximum points for w is equal to the
set of x that minimizes the Euclidean distance from x to q=a/(2c); If c<0, it is equal to
the set of x that maximizes the distance; If c=0 and a̸ = 0, then it is equal to the
hyperplane truncation that maximizes the linear function a · x. If c=0 and a=0, then
w=0 and is not among the allowed weights.; [ Verified ]; Parabolic simplification and
general positional lemma; The meaning of saving: After parabolic elevation, the set of
points that maximize positive weight is equivalent to the set of points in the bottom
space that are closest to the center q=a/(2c); When c<0, it is changed to farthest, and
when c=0, it degenerates into a linear functional hyperplane truncation/easily
misinterpreted as: ignoring the sign of the last coordinate c of the weight, treating any
affine weight as a spherical nearest point problem.
Lemma 5.2. Lemma 5.2 (Cluster like General Position Construction) For any d ≥3
and any s ≥1, let k=ceil (s/d). There are k spheres with the same radius (d-2D
spheres) S (q_1, ρ),..., S (q_k, ρ), and s points X={x_1,..., x_s} ⊂R ^ (d-1),
satisfying the following conditions: (1) Each cluster C_j=X ∩S (q_j, ρ) is non empty, |
C_j | ≤d, and | C_j | is d, d,..., d, and the last remainder (if s is not divisible by d);
(2) For j̸ = l, all Cl are located strictly outside the sphere S (q_j, ρ), i.e. | x −q_j |>ρ;
(3) All coordinates of q_j are positive, and all coordinates of X are positive; (4) Any d
32
points in X are not located on the same hyperplane, and any d+1 points are not located
on the same sphere.; [ Verified ]; Parabolic simplification and general positional lemma;
The meaning of saving: k=ceil (s/d) equal radius spheres and s points can be
constructed in R ^ (d −1), so that each cluster is non empty, | Cj | ≤d, any d different
clusters of points do not share a hyperplane, and any d+1 non shared spheres/easily
misunderstood as: treating the separation of spherical clusters as an automatic
satisfaction, ignoring the recursive selection of the center and radius of the sphere.
Theorem 5.1. Theorem 5.1 (High dimensional positive weight Pareto covering sharp
bounds) For any d ≥3 and any s ≥1, let k=ceil (s/d). There exists P ⊂R ^ d such
that | P |=s, and Par (P)=Supp (P)=P, cov_stup (P)=ceil (s/d).; [ Verified ];
Zhengquan covers Ruijie; The meaning of saving: For any d ≥3 and s ≥1, there are s
points that make the Pareto set, support set, and point set coincide, and the positive
weight coverage number is exactly ceil (s/d)/which is easily misunderstood as:
assuming that the general position of the parabolic surface will automatically provide a
coverage lower bound after lifting, ignoring the clustered spherical structure.
Theorem 5.2. Theorem 5.2 (Symbolic Weight Robustness): Let d ≥3, and P be
constructed from the point set in Theorem 5.1. For any non-zero weight w ∈R ^ d
(whose coordinates can be positive, negative, or zero), the maximum number of points
that can be simultaneously maximized under w is d. Therefore, if non-zero weights of
any symbol are allowed, covering P still requires at least ceil (s/d) weights; Combining
the positive weight coverage of Theorem 5.1, any symbol weight coverage number is
exactly equal to ceil (s/d).; [ Verified ]; Robustness with Symbolic Weights; The
meaning of saving: In the general position construction mentioned above, any non-zero
weight can maximize at most d points at the same time, so allowing any symbol weight
to still cover ceil (s/d) can be misinterpreted as: directly using the positive weight
coverage formula as the symbol weight lower bound, or ignoring the hyperplane
truncation of zero coordinate weight.
Table 8: Consistency Check
Check item
Verification method
Criterion
Result
Unified terminology
Full-text search for paper names
Meaning fixed at first definition or appendix list
Pass
Complete labels
Extract label of each statement
Exactly one label family per statement
Pass
Complete caliber
lines
Compare statement with next line
Each statement has a preserved/misread line
Pass
Ledger coverage
Compare count with ledger rows
Both counts are equal
Pass
Citation reachability
Extract numbered citations
Each citation has a matching entry
Pass
Forbidden
expressions
Search unlabeled statements
Zero hits
Pass
33
Table 9: Proof Blocks and Logical Rows
Proof block
Logical lines
Review conclusion
Theorem 3.1 (Threshold-kernel integral)
10
Pass; consistent with statement and ledger
Corollary 3.1.1 (Finite-sum algorithm)
5
Pass; consistent with statement and ledger
Proposition 3.2 (Symmetric expansion for four and five
voters)
22
Pass; consistent with statement and ledger
Theorem 3.2 (Exact table for four and five voters)
7
Pass; consistent with statement and ledger
Lemma 4.1 (Zero-set model)
7
Pass; consistent with statement and ledger
Theorem 4.1 (Near-top gap and equality classification)
49
Pass; consistent with statement and ledger
Theorem 4.2 (Chain spectrum of rectangular contexts)
16
Pass; consistent with statement and ledger
Lemma 4.2 (Standard reduced context)
11
Pass; consistent with statement and ledger
Theorem 4.3 (Labeled count of bilateral reduced
contexts)
16
Pass; consistent with statement and ledger
Lemma 5.1 (Paraboloid distance reduction)
4
Pass; consistent with statement and ledger
Lemma 5.2 (Clustered general-position construction)
20
Pass; consistent with statement and ledger
Theorem 5.1 (Sharp positive-weight Pareto covering
bound)
27
Pass; consistent with statement and ledger
Theorem 5.2 (Signed-weight robustness)
19
Pass; consistent with statement and ledger
the ledger consists of 13 rows: each row corresponds to a numbered statement in the
main text. The six checks in Table 8 provide criteria, actual readings, and pass rates for
each item; Table 9 shows the number of logical lines and review conclusions for each
proof block in the main text. The complete hash of the accompanying copy can be
found in Appendix H, Table H.2.
Falsification and correction records
Each line of this record is arranged in three categories: original idea, falsification
method, and assetization direction. Only register ideas that have been actually
overturned or narrowed down; The established conclusions are not included in this list.
None.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] Marquis de Condorcet. Essai sur l’application de l’analyse à la probabilité des
décisions rendues à la pluralité des voix[M]. Paris: Imprimerie Royale, 1785.
[2] Jean-Charles de Borda. Mémoire sur les élections au scrutin[M]. Histoire de
l’Académie Royale des Sciences, 1781.
[3] Kenneth J. Arrow. Social Choice and Individual Values[M]. New York: Wiley, 1951.
34
[4] Peter C. Fishburn. The Theory of Social Choice[M]. Princeton: Princeton
University Press, 1973.
[5] William V. Gehrlein. Condorcet’s Paradox[M]. Berlin: Springer, 2006.
[6] Rudolf Wille. Restructuring lattice theory: an approach based on hierarchies of
concepts[M]//I. Rival. Ordered Sets. Dordrecht: Reidel, 1982: 445–470.
[7] Bernhard Ganter, Rudolf Wille. Formal Concept Analysis: Mathematical
Foundations[M]. Berlin: Springer, 1999.
[8] B. A. Davey, H. A. Priestley. Introduction to Lattices and Order[M]. 2nd ed.
Cambridge: Cambridge University Press, 2002.
[9] Matthias Ehrgott. Multicriteria Optimization[M]. 2nd ed. Berlin: Springer, 2005.
[10] Po-Lung Yu. Multiple-Criteria Decision Making: Concepts, Techniques and
Extensions[M]. New York: Plenum Press, 1985.
[11] Gehrlein W V. Condorcet’s paradox. Theory and Decision, 1983, 15(2): 161–197.
DOI: 10.1007/BF00143070.
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger A:
Incomparability of Multi-Coordinate Partial Orders and Limits of Single-Scalar
Aggregation.” Zenodo. https://doi.org/10.5281/zenodo.25618309
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger B: Partial-Order
Ledgers for Three Precedence Relations and Common Linear Extensions.” Zenodo.
https://doi.org/10.5281/zenodo.25618508
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger C:
Order-Theoretic Tools: Galois Connections, Order Dimension, and Formal Concept
Lattices.” Zenodo. https://doi.org/10.5281/zenodo.25618980
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger D: Decision
Criteria and Combinatorial Enumeration of Three-Order Branching.” Zenodo.
https://doi.org/10.5281/zenodo.25619074
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger E: Minimal
Formal Contexts, Rectangular Standard Examples, and Isometric Three-Order
Constructions.” Zenodo. https://doi.org/10.5281/zenodo.25643921
[17] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger F: One-Sided
Minimal Contexts, Three-Order Distance Domains, and High-Dimensional
Positive-Weight Covering.” Zenodo. https://doi.org/10.5281/zenodo.25644421
35
Appendix A. Dual path Recalculation Architecture, Readings,
and File Hashing
This appendix records all machine inspection files, running time, cross comparison
items, and hashes. The main script verify_main.by only uses the Python standard
library to perform six types of calculations in sequence: polynomial dictionary
convolution; Condorcet prefers complete enumeration of profiles; Enumeration of row
and column closures for n × n and rectangular background; Chain counting and
reduced background J/M counting; Three dimensional and four-dimensional Pareto
cluster construction and general position verification of integer determinants; JSON
reading drops to the disk. The independent script verifiy_independent. py uses
different representations: Boolean truth table M ö bius inversion plus integer base
encoded convolution; Enumeration of closures based on row masks; Dynamic
programming layer counting; Direct J/M criterion; Geometric search and signed weight
random scanning of different random seeds.
Complex Files, Byte Counts, and SHA-256 Prefixes
Documents; Byte count; SHA-256 first 16 bits; effect
verify_main.py; 17475; 2c954c1608cd433a; Main recalculation script
verify_independent.py; 16325; 867ee37714c5afb0; Independent recalculation script
readings_main.json; 10767; 7d7deaf643113570; Main script reading
readings_independent.json; 6614; 1afd7e5dadb028ab; Independent script reading
build_docx.py; 13346; 69ec0afb8a208db1; This article builds a script for Word
The actual running time of the main script is 43.759 seconds, and the output all_checks
is true. All eight internal check bits are true; The actual running time of the
independent script is 18.945 seconds, and the output is ALL CROSS PASS. All six
types of cross comparisons are true. Both scripts have no standard error output and an
exit code of 0. Table A.1 lists the cross comparison items, scale, and results.
Table A.1: Cross-Comparison of Two Independent Scripts
Item
Coverage
Main-script method
Independent-script method
Result
Condorcet exact
table
k = 3, 4, 5, 6; n = 2 to
8; 28 groups
Dictionary convolution
integral
Möbius inversion with
integer encoding
Identical item by
item
Square-context
concept distribution
n = 2, 3, 4;
65536 + 512 + 16
matrices
Zero-set union closure
Row-mask A′′ closure
Identical key by
key
Chain counts and
formulas
n = 2, 3, 4; rectangles
2 × 3, 2 × 4, 3 × 4
Enumeration and
inclusion-exclusion
formulas
Dynamic programming for
A(n, k)
Error 0
Reduced contexts
2 × 2: all 16; 3 × 3: all
512
Column-intersection
closure with J/M
Row closure with J/M
Totals 6 and 156
match
Three-dimensional
Pareto
s = 1 to 12, 15
Integer circle clusters
with exact determinants
Different seed clusters with
1500 signed-weight scans
No bad
conditions
Four-dimensional
Pareto
s = 8, 9
Radius-3 integer sphere
pool search
Independent search with
different seeds
No four coplanar;
no five
cospherical
A. Section 3 lists the algorithm flow of the main script for easy line by line review. The
first step is to construct an exponential vector dictionary for P (k, r; x) using set
enumeration for a given k and r. For each j ≤r and each j-element subset S, multiply
the variable by x_i or (1-x_i), and convolve and merge the exponents using a
polynomial dictionary. Step two, multiply P by n-1 times to obtain the coefficient table
for P ^ (n-1). The third step is to calculate the denominator π (α _i+1) of the
36
exponential vector α, and use the rational number Fraction to sum and reduce it. Step
four, for n=2, 3, 4 and rectangular background, traverse all matrices, use bit masks to
find intersection closures or row closures, and count the number of concepts and chains;
The total number of backgrounds is 2 ^ (n 2) and 2 ^ (nm) as the cycle upper limit.
Step five, for the reduced background, calculate the join irreducible and meet
irreducible counts of the closure family, summarize them by isomorphism class, and use
automorphism order check. Step six, for a given s, generate a point set by offsetting the
center from an integer circle/sphere. Check if the determinant of any three points
collinear, any four points collinear (three-dimensional), or any four points coplanar, and
any five points collinear (four-dimensional) is zero. Then, use weights (2q, 1) to check if
the maximum value set is exactly equal to the target cluster.
The independent script process uses another representation for all key steps: it does not
expand the terms of P, but takes the truth value of P at 2 ^ k Boolean points x ∈{0,1}
^ k (1 if and only if the number of 1 does not exceed r), performs subset M ö bius
inversion to obtain monomial coefficients, and then encodes the exponential vector into
integers based on the base for ordinary dictionary convolution; The background part
calculates the common attribute directly from the subset of objects according to the
row mask, and then takes A "without going through zero set complement; The chain
part uses dynamic programming to count the number of sequences that appear in the
first k-1 required layers; The reduction part directly calculates the J/M number for each
matrix; The geometric part uses different random seeds to search for point sets and
additionally checks for signed weights. The two sets of paths do not share functions, so
consistent readings can exclude implementation deviations of a single path.
Appendix B. Verification Checklist for Each Item
the checklist lists the key proof steps, basis, and verification conclusions one by one
according to the main theorem. Each line corresponds to a traceable paragraph or
formula in the main text, and the verification conclusion indicates that the deduction in
the main text is valid and does not conflict with the machine reading.
Checklist for Proving the Seven Main Theorems
Theorem. Key steps; According to; check the results
3.1. Conditional on a fixed candidate score vector x; Iid uniform score representation;
establish
3.1. Different opponents have independent conditions, with a probability of P ^ (n-1);
The opponent’s score vector is independent; establish
3.1. Finite and denominator π (α _i+1); Unit cube separation variable integration;
establish
3.1. There is a probability of winning n p; Strict majority uniqueness; establish
3.1. K=1, k=2 endpoint verification; P=1 −x and P=(1 −x1) (1 −x2); Consistent
with direct probability
3.2. K=4 nucleus 1 −e2+2e3 −3e4; Two expansions and e4 coefficient -3; Consistent
with M ö bius inversion
3.2. K=5 nucleus 1 −e3+3e4 −6e5; Calculate the coefficient formula a_s item by
item; Consistent with independent dictionaries
3.2. Accurate table is consistent with exhaustive list; List of profiles such as 331776;
37
Same item by item
4.1. Concept number equals zero set and closure size; Corresponding to De Morgan’s
complement set; establish
4.1. After extracting the internal single point, the H_B classification is performed;
Projection and union closure; establish
4.1. Scenario One H_B Truth: Upper bound and Strictness; Inductive hypothesis and
halving of single point original image; establish
4.1. Scenario 2 H_B Full: Generate a single point trace; And equal to the
decomposition of a single point; establish
4.1. Equal sign b=1, r=n-1; C_B; =1; Equal condition for counting inequality;
establish
4.1. Equal sign background number n (n-1) n!; Select t, s, and column arrangement;
Consistent with the readings of n=2,3,4
4.2. The layer labels and non empty conditions of the chain; Strictly including the
chain; establish
4.2. Object layer count A (n, k); Inclusion–exclusion; establish
4.2. Generate meta sequences to cover each layer; In the chain, it is equal to H_t and
requires layer t to appear; establish
4.2. Product T=A (n, k) A (m, k); Chain corresponds one-to-one with generator
sequence; Consistent with rectangular enumeration
4.3. Standard background concept lattice isomorphism L; The main ideal and meeting
are irreconcilable and inseparable; establish
4.3. Number for total j! K!; Double shot alpha, beta; establish
4.3. Same background corresponds to the same Aut orbit; Standard Refactoring
Unique Extension; establish
4.3. Freedom of action; Fixed all join irreducible elements equal; establish
4.3. Formula and 2 × 2, 3 × 3 readings; 156 divided into seven categories; Consistent
by category
5.1. The identity of the inner product distance of a parabolic surface; Formula C (C)+;
q; 2−; x−q; 2); establish
5.1. Supp(P)=P; Weight (2x, 1) uniquely exposed; establish
5.1. Par(P)=P; Supp ⊂Par and Par ⊂P; establish
5.1. Any positive weight can cover at most d points; General position without d+1
common ball; establish
5.1. K cluster weights cover all points; Cluster spherical radius 1, other cluster
distances>1; establish
5.2. c> The nearest spherical point is at most d points; No d+1 shared ball; establish
5.2. C<0 farthest sphere up to d points; No d+1 shared ball; establish
5.2. C=0 hyperplane up to d-1 points; No d-point coplanar; establish
the checklist consists of 31 rows. The two easiest places to misjudge have been
specifically explained in the main text: firstly, in the second case of Theorem 4.1, H
cannot be simply written as the product of 2 ^ r | H_B |, and must be counted
according to the forced A part of trace T, otherwise the equal sign family with n=2 will
be misjudged as a power set; Secondly, the arbitrary positive weight upper bound in
Theorem 5.1 only uses a non d+1-point common sphere, while in the case of c=0 in
Theorem 5.2, an additional non d point coplanarity must be used. Both conditions are
indispensable. In addition, the automorphic action of Theorem 4.3 depends on the fact
that "each lattice element is a join irreducible union". If the base element error is
38
included in J (L), the freedom argument will fail on the binary chain; This article
adopts the non base element convention, consistent with section 2.1.
Appendix C. Symbols and Calibers
Table C.1 summarizes the main symbols, meanings, and first appearance positions used
in the main text to avoid homonyms.
Table C.1: Symbols and Uniform Caliber
Symbol
Meaning
Caliber and location
G, M
Object set and attribute set
Finite; Section 2.1
Sm, Um
Support and zero set of column m
Um = G −Sm; Section 2.1
H
Union-closed family generated by
zero sets
Concept count C = |H|; Section 4.1
J(L), M(L)
Join- and meet-irreducible
elements
Excluding bottom and top; Section 2.1
j, k
j = |J(L)| and k = |M(L)|
Reduced counting; Section 4.4
Aut(L)
Automorphism group of a finite
lattice L
|Aut(L)|; Section 4.4
P(k, r; x)
Threshold kernel
r = ⌊(k −1)/2⌋; Section 3.1
p(k, n)
Condorcet winning probability of
a fixed candidate
Section 3.1
q(k, n)
Probability that a Condorcet
winner exists
q = np; Section 3.1
ej
Elementary symmetric polynomial
k variables; Section 3.2
A(n, k)
Layer-count closed form
A(n, k) = Pk−1
j=0 (−1)j k−1
j

(k −j)n; Section 4.3
T(n, m, k)
Rectangular chain spectrum
T = A(n, k)A(m, k); Section 4.3
P, Par(P), Supp(P)
Point set, Pareto-optimal set,
positive-weight support set
Section 2.3
covsup(P)
Positive scalar coverage number
Section 2.3
p(x)
Paraboloid point
p(x) = (x, C −∥x∥2); Section 5.1
q
Weight-reduction center
q = a/(2c); Section 5.1
S(q, ρ)
Sphere with center q and radius ρ
Dimension d −2; Section 5.2
⌈s/d⌉
Ceiling
Lower bound on coverage number; Section 5.2
Proved
Proved status
Complete proof in the main text; Section 1.3
Measured
Machine-reading status
Two scripts agree; Section 1.3
Proposed
Unverified extrapolation status
Not used by the main theorems; Section 1.3
L1–L4
Proof-structure levels
L4 is global classification; Section 1.3
The symbols in Table C.1 maintain a fixed meaning in the main text. The three sets of
symbols that need to be specifically distinguished are: P represents the threshold kernel
and point set in the formal background and Condorcet, respectively, and context is used
to limit their occurrence in the main text; M represents both the attribute set and the
meet irreducible meta set M (L), with the latter always having a parameter L in
parentheses; p represents both the point p (x) and the probability p (k, n), with the
latter always having dual parameters. The table adopts the writing method of "symbol
| meaning | caliber" uniformly, without any additional special agreements.
Appendix D. Grouping and Calculation Steps of Condorcet
Finite Sum
This appendix provides a step-by-step calculation explanation for Theorem 3.1 finite
sum. For a given k and n, the first step is to construct a Boolean truth table for kernel
39
P (k, r; x): for each S ⊂[k], let f (S)=1 if | S | ≤r, otherwise f (S)=0. On Boolean
point 1_S, P (k, r; 1_S) is exactly equal to f (S). By including f as a subset and
performing M ö bius inversion, the monomial coefficient c_S=P _ {T ⊂S} (-1) ^ (| S
| - | T |) f (T) is obtained. Therefore, P (k, r; x)=P _S c_S x_S, where x_S=Q _ {i
∈S} x_i. This step is the path adopted by the independent script; The main script
uses item by item product expansion, and the two paths give the same c_S.
The second step is to calculate P ^ (n-1). Due to P being a multilinear polynomial,
each coordinate of the monomial exponential vector α of P ^ (n-1) ranges from 0 to n-1.
The main script maps the exponential vector to integer coefficients using a dictionary,
convolves them one by one, and merges similar terms; The independent script encodes
the exponential vector into integers based on base n+1, and then performs ordinary
integer addition to represent exponential addition. Taking k=4 as an example, the
kernel has 12 non-zero monomials; The kernel with k=5 has 17 non-zero monomials; As
the number N=n-1 increases, the number of non-zero monomials after merging similar
terms is shown in Table D.1.
Table D.1: Number of Nonzero Monomials in P n−1
N = n −1 k = 3, r = 1
k = 4, r = 1
k = 5, r = 2
k = 6, r = 2
1
5
12
17
43
2
15
60
113
477
3
34
196
464
2737
4
64
481
1415
10669
5
111
1016
3541
32418
6
175
1897
7707
82873
7
251
3196
15128
186670
The count in Table D.1 is the number of items combined by non-zero coefficients; For
example, N=1 for k=4 is 12 terms (constant 1, six quadratic terms, four cubic terms,
one quartic term), N=2 is 60 terms, and N=7 is 3196 terms. The increase in the
number of terms is the complexity of the combination, not the amplification of
numerical errors: each term is an exact integer coefficient, and finally divided by π (α
_i+1) is also an exact rational number operation.
The third step is to score item by item. For each non-zero term c_ α x_1 ^ (α _1)...
x_k ^ (α _k), the denominator is π _ {i=1} ^ k (α _i+1). Taking k=4 and n=2 as an
example, the 12 terms of P ^ 1 are summed by the denominator to obtain 5/16; Taking
k=4 and n=4 as an example, the sum of 196 terms in P ^ 3 is approximately divided
into 197/2304. To avoid manual verification of large denominators, Table D.2 provides
the numerator and denominator of k=4 and k=5 that approximate decimals, and the
fraction column is exactly the same as Table 1.
40
Table D.2: Numerators, Denominators, and Decimal Approximations for Four and Five Voters
n
k = 4
numerator
k = 4 de-
nominator
k = 4
decimal
k = 5
numerator
k = 5
denominator
k = 5 decimal
2
5
16
0.312500
1
2
0.500000
3
4
27
0.148148
67
216
0.310185
4
197
2304
0.085503
31
144
0.215278
5
1107
20000
0.055350
32019
200000
0.160095
6
1043
27000
0.038630
269513
2160000
0.124775
7
15359
540225
0.028431
608721061
6050520000
0.100606
8
91745
4214784
0.021767
767419
9219840
0.083236
The small sequence in Table D.2 retains six decimal places and is only used for intuitive
comparison of magnitudes; The main theorem and Table 1 only use exact fractions.
Decimal approximation does not participate in any equation determination, nor is it
used for cross checking; Two way cross validation compares the string representation of
the simplest score object, and only when it is consistent bit by bit is it considered
passed. No numerical integration or Monte Carlo simulation is required beyond the
third step, so there is no sampling error in Table 1.
Appendix E. Formal Background Full Count Readings
This appendix provides the distribution and cumulative verification of n × n
background concept numbers. The rows in the distribution display represent the
concept number c, while the columns are n=2, 3, and 4; The number in the table is the
number of n × n Boolean matrices with concept number c exactly, and the horizontal
line indicates that c cannot appear under n or is enumerated as 0. The sum of each
column is equal to 2 ^ (n 2): n=2 is 16, n=3 is 512, and n=4 is 65536.
Full Distribution of n × n Context Concept Numbers
Compare the following items one by one: ’Concept numbers c, n=2, n=3, n=4’.
1; 1; 1; 1
2; 9; 49; 225
3; 4; 144; 2500
4; 2; 198; 9650
5; —; 78; 15864
6; —; 36; 17640
7; —; —; 8784
8; —; 6; 6936
9; —; —; 2304
10; —; —; 1320
11; —; —; 0
12; —; —; 288
13; —; —; 0
14; —; —; 0
15; —; —; 0
16; —; —; 24
total; 16; 512; sixty-five thousand five hundred and thirty-six
41
The n=2 and n=3 columns of the distribution display can be manually checked: when
n=2, there are 1, 9, 4, and 2 concept numbers in the 16 matrices, respectively; When
n=3, there are 512 matrices with concept numbers 1, 2, 3, 4, 5, 6, and 8, which are 1,
49, 144, 198, 78, 36, and 6 respectively. There is no matrix with concept number 7, and
the maximum concept number of 8 is only obtained from 6 matrices, which are full
backgrounds supported by two columns as residual atoms (zero sets are two different
single points). When n=4, the maximum number of concepts 16 is obtained from 24
matrices, corresponding to 4 columns supported by 4 non congruent atoms, the zero set
is 4 different single points, and the column arrangement is a total of 4! =24 types.
When n=4, the maximum number of non full concepts is 12, and 288 of them are
obtained, which is consistent with the formula 4.3.24=288 in Theorem 4.1.
the cumulative display shows the cumulative distribution of n=4, which facilitates
checking that missing values 11, 13, 14, and 15 will not cause a deviation in the total
number. The cumulative column is the number of matrices with no more than c
concepts.
Cumulative Verification of the 4 × 4 Concept-Number Distribution
Upper bound of concept number c; Cumulative matrix number; Proportion of 65536
1; 1; 0.000015
2; 226; 0.003448
3; 2726; 0.041595
4; 12376; 0.188843
5; 28240; 0.430908
6; 45880; 0.700073
7; 54664; 0.834106
8; 61600; 0.939941
9; 63904; 0.975098
10; 65224; 0.995239
11; 65224; 0.995239
12; 65512; 0.999634
16; 65536; 1.000000
The proportion in the cumulative display is kept to six decimal places for visual
verification only and not for accurate conclusion; Up to 12, there are already 65512
matrices, leaving only 24 full concept matrices, which happens to be all the
backgrounds that have reached 16. Accumulated to 10, there are 65224 matrices,
indicating that there are only 288 non full matrices with concept numbers exceeding 10
(the batch with concept number 12), and there are no matrices with concept numbers
11, 13, 14, and 15. The above readings are consistent with each key in the main script
and independent script, represented by different closures. Please refer to Appendix A,
Table A.1 for details.
Appendix F. Explicit Coordinates Constructed by Pareto
This appendix provides explicit integer coordinates for three-dimensional s=9 and
four-dimensional s=8, with all points elevated to R ^ d according to parabolic mapping.
Three dimensional C=10 ^ 15, point p=(x1, x2, 10 ^ 15 −x1 2 −x2 2); Four
dimensional C=10 ^ 15, point p=(x1, x2, x3, 10 ^ 15 −x1 2 −x2 2 −x3 2). Because
42
the coordinates are all positive integers and the sum of squares is much smaller than 10
^ 15, the final coordinates are positive, and all points are located within the positive
hexagram limit.
Table F.1: Three Integer Point Clusters in Three Dimensions, s = 9
Cluster j
Point index
x1
x2
Squared distance to center
1
1
1006
1029
50
1
2
1006
1019
50
1
3
996
1029
50
2
4
2005
4035
50
2
5
2005
4025
50
2
6
1995
4035
50
3
7
3026
9022
50
3
8
3026
9012
50
3
9
3016
9022
50
The three centers of Table F.1 are q1=(10011024), q2=(20004030), and q3=(30219017).
The three clusters are set with offsets {(5,5), (5, -5), (-5,5)}, so the square of the
distance from each point to the center of the cluster is 50. The three cluster weights are
w1=(20022048,1), w2=(40008060,1), w3=(604218034,1), and all coordinates are strictly
positive. Calculate the inner product of 9 points point by point, where the maximum
value set of w1 is exactly points 1, 2, and 3, the maximum value set of w2 is exactly
points 4, 5, and 6, and the maximum value set of w3 is exactly points 7, 8, and 9. A
total of 84 three-point groups were selected from 9 out of 3, and none of the collinear
determinants were zero; Among the 126 four point groups of 9 out of 4, none of the
determinant of the common circle is zero. Therefore, this example gives cov_Sup=3=
ceil (9/3), and all 9 points are Pareto optimal and positively weighted supports
simultaneously.
Table F.2: Two Clusters of Integer Spherical Points in Four Dimensions, s = 8
Cluster j
Point index
x1
x2
x3
Squared distance to center
1
1
1017
2113
3302
9
1
2
1014
2116
3298
9
1
3
1014
2113
3299
9
1
4
1018
2114
3302
9
2
5
5216
6403
7802
9
2
6
5214
6407
7802
9
2
7
5214
6403
7802
9
2
8
5213
6406
7806
9
The two centers of Table F.2 are q1=(10162153300), q2=(521564057804), and the
squared distance from each point to the center of this cluster is 9. The offset vectors are
(1, -2,2), (-2,1, -2), (-2, -2, -1), (2, -1,2) and (1, -2, -2), (-1,2, -2), (-1, -2, -2), and (-2,1,
2), respectively. The weights of the two clusters are w1=(203242306600,1) and w2=
(104301281015608,1), and all four-dimensional coordinates are strictly positive.
Compute the inner product of 8 four-dimensional points point by point, with the
maximum value set of w1 being points 1 to 4 and the maximum value set of w2 being
43
points 5 to 8. 70 four point groups selected from 8 out of 4 for the total examination,
with none of the coplanar determinants being zero; There are 56 five point groups with
8 out of 5, and none of them have a zero common determinant. Therefore, this example
gives cov_Sup=2=ceil (8/4), where all 8 points are Pareto optimal and positively
weighted supports simultaneously. The coordinates of both tables are obtained from
different random seed searches of the main script and independent script, and the
column in the table is an explicit instance of the main script path; The point set found
by the independent script is also verified by all determinants and cluster weights.
Appendix G. List of Complex Script Functions and Failure
Records
the function list lists the main functions, inputs, and outputs of two scripts, making it
easy to trace back from any reading to the code layer. The function names in the table
are all actual function names within the script; All functions rely solely on the Python
standard libraries math, itertools, fractions, random, json, and time.
Main Functions of the Complex Script
Compare the following items one by one: "Script, Function, Input, Output, and
Function".
Master; poly_mul; Two index vector coefficient dictionaries; Convolution and merging
similar items
Master; build_kernel; k,r; Coefficient table of threshold kernel P (k, r; x)
Master; poly_pow; Kernel and Index N; P ^ N Coefficient Table
Master; condorcet_fixed; k,n; Fixed candidate probability for fraction
Master; condorcet_bruteforce; k,n; List fixed wins, existing wins, and total number of
profiles
Master; union_closure; Zero set generated meta list; Closed family collection
Master; closure_by_intersection; Column support list, n; Intersection closure family
Master; lattice_jm_sizes; Closure family, n; J number, M number
Master; build_clusters_3d; s. Constructing three-dimensional cluster points using
random seeds within the function
Master; concyclic4; Four point coordinates; 4 × 4 determinant for determining co circles
independent; kernel_mobius; k,r; Boolean truth table M ö bius inversion kernel
coefficients
independent; convolve_packed; Two coefficient table, base; Integer encoded exponential
convolution
independent; condorcet_ind; k,n; Fixed candidate probability for fraction
independent; concepts_from_rows; Line mask, n,m; Find the extended closure family
according to A ′′
independent; A_dp; n,k; Dynamic programming layer counting
independent; jm_from_extents; Extended family, n; J number, M number
independent; make3; s,seed; Three dimensional cluster points of different seeds
independent; search4; Cluster size, seed; Four dimensional spherical point search and
verification
Table G.1 records the caliber failures and locking results that occurred during the
recalculation process. The failed items are registered in four columns: "problem, first
44
round phenomenon, caliber locking, and review result" to avoid similar errors from
happening again.
Table G.1: Record and Review of Caliber-Failure Corrections
No.
First-round phenomenon
Locked caliber
Review result
V1
The independent script used row
distinctness, column distinctness,
and no deletable row or column as
its reduction criterion, giving 10
for n = 2 and 210 for n = 3,
inconsistent with 6 and 156 from
the main script
Bilateral reduction is judged by
|J| = j and |M| = k in the
concept lattice; empty rows and
columns are allowed but J and
M must correspond completely
After rerunning with J/M, n = 2 gives
6 and n = 3 gives 156, matching the
main script class by class
V2
At the prototype stage the
strict-majority threshold for four
voters was set to r = 2, and the
point value at x = 1/2 was
computed as 1/2
Strict-majority threshold
r = ⌊(k −1)/2⌋, so r = 1 when
k = 4
Pointwise kernel 5/16; four-voter
two-candidate integral 5/16, consistent
with full enumeration of 16 profiles
V3
Early attempts in four dimensions
used the same directional simplex
for two clusters; all candidates
were rejected because of four
coplanar points
Each cluster rotates
independently, with separated
centers avoiding finitely many
bad conditions
Independent seeds for s = 8 and s = 9
both pass the checks of no four
coplanar points and no five cospherical
points
The three records in Table G.1 are all related to caliber or construction parameter
issues, not numerical result conflicts; After locking the caliber, each one is rerun with a
two-way script and written in JSON. The root cause of V1 is’ reduction ’and cannot be
determined by whether the matrix rows are redundant: for example, an object in a 2x2
background can have empty rows but still correspond to join irreducible elements, which
must be based on the number of J and M in the concept lattice; The root cause of V2 is
the rounding of the strict majority threshold for even numbered voters; The root cause
of V3 is that a simplex in the same direction will make the corresponding edges of
different clusters parallel, resulting in four points being coplanar. All three records
retain the version key, and subsequent recalculations will be based on the locked caliber.
This appendix, along with all readings, tables, and hashes in Appendices A to F,
constitutes the machine inspection evidence chain of this article. The proof of the seven
main theorems in the main text does not rely on any unlisted external data; The upper
bound of all finite enumerations, determinant, and exact fraction can be directly located
in the above function.
Appendix H. Complex Components, Readings, and Hashes
The three recalcitrable materials for this article are submitted along with the
manuscript: the recalculation script recheck-QRC-py, the reading ledger
readings-QRC-csv, and the reading theorem correspondence in Table H.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
number, and readings without a corresponding theorem will not be recorded.
45
Table H.1: Correspondence between Readings and Theorems
Reading
Value
Theorem
How to read
Fixed-winner 4 × 4
28368; 197/2304
Theorem 3.2
Enumerate 244 = 331776 profiles; compare
pairwise by majority
Winner-exists 4 × 4
113472; 197/576
Theorem 3.2
Count profiles where one candidate beats every
opponent
3 × 3 concept counts
1:1; 2:49; 3:144; 4:198;
5:78; 6:36; 8:6
Theorem 4.1
Enumerate 512 contexts; value 6 occurs 36 times
Chain spectra 2 × 2,
2 × 3
2 × 2: 1:1, 2:9, 3:4;
2 × 3: 1:1, 2:21, 3:24
Theorem 4.2
Enumerate matrices; test chain lattice; agree with
A(n, k)A(m, k)
Table H.2: Hashes of Complex Components
File
Content
First 12 hex digits of SHA-256
recheck-QRC.py
Recalculation script for
this paper
cd98a43fd35a
readings-QRC.csv
Reading ledger for this
paper
c54ad74f3877
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table H.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
46
