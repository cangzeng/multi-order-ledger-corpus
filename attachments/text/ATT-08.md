Multi-Order Ledger H: Critical Exponents of
Threshold Kernels, Generator Enumeration for
Union-Closed Families, and Rigidity of
High-Dimensional Covering
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 26, 2026
Abstract
This article provides the exact integration, critical exponent, and limit
constant of the threshold kernel, and proves that the fixed candidate winning
probability strictly decreases with the number of candidates and is strictly
logarithmically convex. The two candidate endpoints are given a closed form by
parity; Simultaneously determine the divergence order of the probability ratio
between different numbers of voters. Establish a fixed and closed family of
generating element group counting formula P (-1) ^ i C (j, i) (C-i) ^ m for the
combination part, and provide the labeled background count, extreme values at
both ends of the generating element budget, and equal sign standard form for the
block chain product family. The high-dimensional coverage part proves the lower
bound of hyperplane capacity, positive diagonal invariance, and open
neighborhood support stability, and constructs a set of common sphere collapse
points to demonstrate that the lower bound of capacity can be relaxed, thus
distinguishing the failure of the lower bound of capacity caused by general position
reaching the coverage sharp boundary and common sphere degradation.
Keywords: threshold kernel; Condorcet winner; And close the clan; Join irreducible
element; Blockchain product; Conceptual lattice; Positive power support; General
location; Superplane capacity
1
Introduction
1.1
Seven Questions
This article studies seven publicly available problems that are independent of each other
but share finite combination tools, which belong to three main lines: random majority
decision, finite and closed family counting, and high-dimensional support coverage.
Each mainline provides a verifiable closed form, precise count, or structural
classification, accompanied by a limited set of readings that do not rely on third-party
1
libraries. First, state the precise meanings of the seven questions, and then explain the
content and interrelationships of the seven main theorems.
The first question is about the decay law of the Condorcet winner probability under
strict majority rule. There are k voters and n candidates, and each voter’s strict
preference order is independently and uniformly selected from n linear orders.
Candidate a is called the Condorcet winner, if a simultaneously defeats the other n-1
candidates in a majority comparison of k voters; When k is even, it mostly refers to
strictly exceeding k/2 votes, so there can be at most one Condorcet winner on the same
profile. The probability p (k, n) of a fixed candidate winning has been expressed as a
threshold kernel integral. What this article aims to answer is its exact critical exponent:
what power law does p (k, n) decay to as n increases, what power does it multiply to
tend towards a positive finite constant, and which symmetric polynomial determines
this constant.
The second question is about the moment structure of p (k, n) with respect to n. The
threshold kernel value is between 0 and 1, so when x is fixed, P (x) ^ (n-1) decreases
with n. Does this point by point monotonicity give strict monotonicity to the integral?
Furthermore, does the sequence p (k, n) exhibit logarithmic convexity? What is the
closed form for endpoints k=1, k=2, and n=2? These questions elevate the probability
integral from a numerical table to a complete moment sequence analysis about n.
The third question is about the generator count of finite and closed families. Assuming
that H ⊆2 ^ X contains an empty set, is finite and closed, | X |=n, | H |=C, and the
join irreducible element is j. If H is fixed, how many ordered m-tuples (U_1,..., U_m)
∈H ^ m such that the union closure of U_1,..., U_m is exactly equal to H? Does it
only depend on C and j? If the answer is yes, then the counting of full power set
backgrounds, chain backgrounds, and near top equal sign backgrounds should all be
special cases of the same formula.
The fourth question is the structural version of the third question. Given a positive
integer partition λ=(a_1,..., a_r), a set of n elements is partitioned into r blocks. Each
block takes the largest chain from the empty set to that block, and then the sum of the
chain elements in each block is taken to form a block chain product family. Its concept
number is π (a_i+1), and the join irreducible element number is n. Fixed on the set of
labeled objects, how many such closed families are there? How many m-column
backgrounds are there with one fixed family as the exact zero set family? Does
multiplying two counts give an exact total?
The fifth question is about generating extreme values at both ends of the meta budget.
Let m sets generate a true and closed family H on X. If m ≤n-1, what is the maximum
value of | H |? What is the standard form of the family that reaches its maximum
value? What is the maximum value of | H | if m ≥2n −2? Is the family that reaches
its maximum value unique to the single point that is removed? These two endpoints
correspond to the structures of freely generated and nearly complete power sets, and
the answer should provide a verifiable equal sign classification.
The sixth question is about the capacity lower bound and stability of high-dimensional
positive weight support coverage. For a finite set of points P ⊂R ^ d, the maximum
point set of each non-zero linear weight on P falls within an affine hyperplane; If any
affine hyperplane contains at most h points, then covering all points requires at least ceil
(s/h) weights. When the point set is located on a strictly convex parabolic surface and
has a clustered general position with no d-point coplanarity and no d+1-point spheres,
h≤d, Therefore, the lower bound is ceil (s/d). What properties does this construction
2
retain under any small perturbation? Is each point still supported by positive
authority? Does the coverage of the lower bound still hold? What are the effects of
diagonal affine transformations on support sets, Pareto sets, and coverage numbers?
The seventh question is about the necessity of general location conditions themselves. If
we remove the condition of no d+1 point shared sphere, can we construct any number
of points that are simultaneously maximized by a positive weight, while each point itself
is still supported by another positive weight? Does this point set still have Par (P)=
Supp (P)=P? At this point, a weight has covered all points. Does the coverage directly
collapse from ceil (s/d) to 1? This problem provides an accurate boundary between the
lower bound of capacity and the general location conditions.
1.2
Content of the Seven Main Theorems
Overview: Theorem 3.1 (Threshold Kernel Integral, Critical Exponent, and Limit
Constant; L3; Proven) defines the threshold kernel for any k ≥1, n ≥2, where r=floor
((k-1)/2), s=r+1
P(k,r;x)=P_{j=0}^{r}P_{|S|=j}Q_{i∈S}x_iQ_{i/∈S}(1−x_i).
The probability of a fixed candidate becoming the Condorcet winner is
p(k,n)=
R
_[0,1]^k P(k,r;x)^(n−1) dx=P_α c_α / Q_{i=1}^k(α_i+1),
Among them, P (k, r; x) ^ (n-1)=P _ α c_ α x ^ α is a multiple monomial expansion,
and the probability of at least one winner is q (k, n)=n p (k, n). Furthermore, if e_s is
an s-degree elementary symmetric polynomial, then
lim_{n→∞} n^(k/s) p(k,n)=C_{k,s}=
R
_{[0,∞)^k} exp(−e_s(y_1,. . . ,y_k)) dy,
And C {k, s} is a positive finite constant. When k=1 and k=2, s=1, C {k, s}=1, and p
(1, n)=1/n and p (2, n)=1/n 2 hold exactly for all n ≥2.
Overview: Theorem 3.2 (Strictly Monotonic, Strictly Logarithmically Convex, and
Endpoint Closed Form; L2; Proven+Measured) strictly reduces the probability sequence
p (k, n) with respect to n ≥2 for any k ≥1, and satisfies the strict Logarithmically
Convex inequality
p(k,n)^2 < p(k,n−1)p(k,n+1), n≥3.
When k is odd, p (k, 2)=1/2; When k is even, p (k, 2)<1/2, specifically p (2,2)=1/4, p
(4,2)=5/16. All n ≥2 satisfy p (1, n)=1/n and p (2, n)=1/n 2.
Overview: Theorem 4.1 (Fixed and Closed Family Generative Element Count; L3;
Proven) Let X be a finite set, H ⊆2 ^ X contain empty sets, are finite and closed, C=|
H |, and j be a non-zero join irreducible element of H. For m ≥0, the number of ordered
m tuples (U_1,..., U_m) ∈H ^ m whose closure is exactly equal to H is:
N(H,m)=P_{i=0}^{j}(−1)^i C(j,i)(C−i)^m.
Specifically, H can be generated from j elements and cannot be generated with less than
j elements; When m=j, the number of tuples generated is j!.
Overview: Theorem 4.2 (Background Count of Block Chain Product Family; L3;
Proven+Measured) Let λ=(a_1,..., a_r) be a positive integer partition of n, and m_s
be the number of parts equal to s in the partition, C(λ)=Q_{i=1}^r(a_i+1). On a
fixed set of labeled objects, the number of block chain product families H_ λ is n!/Q _
{s ≥1} m_s!; Fix a H_ λ as the exact zero set family, with m columns of background
numbers
N_λ(m)=P_{i=0}^{n}(−1)^i C(n,i)(C(λ)−i)^m.
Therefore, the total number of n × m backgrounds with a certain blockchain product
family as the exact zero set family is
(n!/Q_{s≥1}m_s!)·N_λ(m).
3
Obtain the chain spectrum formula by taking λ=(n); Take λ=(1,..., 1) to obtain the full
power set background count; Take λ=(2,1,..., 1) to obtain the arbitrary column count of
the near top equal sign family; Take λ=(a, b) to obtain the count of two chain product
families.
Overview: Theorem 4.3 (Generating the extremum at both ends of the meta budget
and equal sign standard form; L4; Proven+Measured) assumes that X has n ≥2
elements, H ⊆2 ^ X is a true closed family, and is generated from at most m sets.
( ’1’ ) If m ≤n-1, then | H | ≤2 ^ m. The equal sign holds if and only if there are m
generators G1,..., G_m, each with a private element pui that does not belong to any
other generators. At this point, the mapping 2 ^ [m] →H, S 7→∪_ {i ∈S} G_i is
bijective, and H is isomorphic to the Boolean lattice Bm as a semilattice.
( ’2’ ) If m ≥2n −2, then | H | ≤2 ^ n −1. The equal sign holds if and only if there
exists x ∈X such that H=2 ^ X −{{x}}; This family has exactly 2n −2 join
irreducible elements, namely n −1 single point set {u} (u̸ = x) and n −1 binary set {x,
u} (u̸ = x). Therefore, 2n −2 is the minimum number of generators, which is achieved
by repeated or redundant generators when m ≥2n −2.
Overview: Theorem 5.1 (Superplane Capacity, Diagonal Invariance, and Open
Neighborhood Support Stability; L3; Proven+Measured) Let P ⊂R ^ d be s distinct
points, and h (P)=max {| P ∩H |: H is the affine hyperplane of R ^ d}.
( ’1’ ) The maximum point set of any non-zero weight w ∈R ^ d is contained in an
affine hyperplane, so any weight family that covers all points requires at least ceil (s/h
(P)) weights; This lower bound holds for both positive weight and arbitrary sign weight
simultaneously.
( ’2’ ) If T (p)=a+D p, where a ∈R ^ d, D=diag (c_1,..., c_d), and each c_i>0, then
Par(T(P))=T(Par(P)), Supp(T(P))=T(Supp(P)), And both the positive weight
coverage and the arbitrary symbol weight coverage are the same as P.
( ’3’ ) There exists a P with the following properties: | P |=s, for each psui ∈P, there
exists a strict positive weight w_i such that psui is the unique maximization point of
w_i on P, there are no d+1 points located on the same affine hyperplane, and Par (P)=
Supp (P)=P, cov_stup (P)=ceil (s/d). For such a P, there exists ϵ>0, so that any point
set Q={q_1,..., q_2} that satisfies | q_i-pui |<ϵ still satisfies Par (Q)=Supp (Q)=Q,
and the positive weight coverage and any sign weight coverage are not less than ceil (s/
d). Whether the equal sign under small perturbations is retained is not within the
assertion of this theorem.
Overview: Theorem 5.2 (spherical collapse; L2; Proven+Measured) states that for any d
≥3 and any s ≥d+1, there are s distinct points P ⊂R ^ d such that Par (P)=Supp
(P)=P, and a strict positive weight simultaneously maximizes all s points, thus
cov_stup (P)=1. All points in this construction are located in the same affine
hyperplane, so h (P)=s, and the lower bound of capacity is only given as ceil (s/s)=1;
This indicates that the lower bound of ceil (s/d) depends on the general positional
condition h (P) ≤d and cannot be separated from this condition statement.
1.3
Method and Hardness Description
The proof strength of this article is marked in three layers. Proven means that the main
text provides a complete deductive proof without relying on unstated lemmas;
Measured indicates that the limited reading is accurately recalculated and cross
matched by two independent scripts; Proven+Measured represents both general proof
and limited precision readings. L1 to L4 after the theorem label represent the
4
hierarchical structure of the proof: L1 represents direct substitution and elementary
counting, L2 represents a single equation, bound, or construction, L3 represents a
complete proof that requires structural lemmas and bidirectional counting or limit
arguments, and L4 represents a classification theorem that classifies all equal sign
objects into standard components in extreme cases. According to this caliber, Theorem
4.3 is L4, Theorems 3.1, 4.1, 4.2, and 5.1 are L3, and Theorems 3.2 and 5.2 are L2.
There are only three shared tools for the three main lines: the union and closure of
finite sets, the unique generativity of join irreducible elements, and the capacity
counting of affine hyperplanes and linear functionals. The first main line is to write
probability as a sequence of moments and use local monomials to expand and lock the
critical exponent; The second main line categorizes the counting of generating elements
in closed families as inclusion exclusion, and then decomposes the block chain product
family into two layers: chain embedding and generating element coverage; The third
main line places the linearly maximized point set into an affine hyperplane and obtains
open neighborhood support stability through the persistence of a finite number of
non-zero determinants under perturbations. All limited readings are generated by the
main script verify_main-py and the independent script verify_dependent.py, and the
two scripts do not share key implementations. The exact scores for each of the 35
Condorcet items are the same; All four types of combinatorial enumeration and two
types of rational determinant verification have passed.
Critical exponents of threshold kernels
Kernel parameter
Critical threshold
Exponent law
Phase boundary
The critical exponent of a threshold kernel is located at
the exact phase boundary and read from the exponent law.
• parameter
• threshold
• exponent
• boundary
Figure 1: The critical exponent of a threshold kernel is located at the exact phase boundary and
read from the exponent law.
2
Preparatory knowledge and unified approach
2.1
Collections, Parallel Clans, and Formal Background
All sets in this article are finite sets. A closed family H ⊆2 ^ X refers to a set family
that contains empty sets and has A ∪B ∈H for any A, B ∈H. The non-zero join
irreducible element of H refers to U ∈H that satisfies the following conditions: U̸ =∅,
and there is no A, B ∈H such that A̸ = U, B̸ = U, A ∪B=U. J (H) represents all
5
non-zero join irreducible elements, j=|J(H)|. In a finite union semilattice, each non-zero
element is a union of several join irreducible elements: if x is not a join irreducible
element, it can be written as the union of two H elements strictly smaller than x. These
two elements are separately induced, and the process terminates because | H | is finite.
A background in the form of n × m is a triplet (G, M, R), where | G |=n, | M |=m, R
⊆G × M. For A ⊆G, B ⊆M, denoted as A ’={m ∈M: gRm for all g ∈A}, B’={g ∈
G: gRm for all m ∈B}; The common attribute of the empty set is M, and the common
object of the empty attribute set is G. Mapping A 7→A "is a closure operator, whose
closed set is called the concept extension, and the concept lattice is sorted by the
extension. The support set for column m is denoted as Sm={g: gRm}, and the null set
is denoted as U_m=G-S-m. All extended closed sets are {∩_ {m ∈I} S2m: I ⊆M},
and the complement set is taken to obtain
H={∪_{m∈I}U_m: I⊆M},
Empty and take ∅. The complement mapping is applied to the bijections of the
extended closed set family and H, hence the concept number C=| H |. Conversely, any
closed family generated from up to m sets can be implemented by some n × m
background: take these m sets as column zero sets, and the remaining column zero sets
as empty sets. Therefore, background counting and closed family counting are
completely equivalent in this caliber.
If H is given by the union closure of U_1,..., Uzm, then (U_1,..., Uzm) is called an
m-element tuple of H. Generative elements can be repeated or equal to empty sets;
Repetition and empty sets do not change and are closed. After fixing H, this article
only counts ordered m-tuples whose values fall within H, because if a U_i does not
belong to H, it itself appears in a union closure, and the resulting union closure cannot
be exactly equal to H.
2.2
Strict Majority, Threshold Kernel, and Moment Representation
There are k voters and n candidates, numbered [k] and [n] respectively. The strict
preference order of each voter is independently and uniformly selected from n! Linear
orders. Candidate A strictly defeats candidate B, if the number of voters ranking b
above A does not exceed r=floor ((k-1)/2); This is equivalent to ’strictly exceeding k/2
in the number of voters ranking a above b’. Call a the Condorcet winner if a strictly
defeats all b̸ = a. For a fixed candidate a and each voter i, independently take a
uniform random variable U (i, a) ∈[0,1]; Let x_i=1 −U (i, a). Then x_1,..., x_k are
independently and uniformly distributed on [0,1].
Given x=(x_1,..., x_k), for any opponent b̸ = a, the conditional probability for voter i
to rank b above a is x_i, and these events are independent of i and b. So the
conditional probability for a to strictly defeat a fixed b is
P(k,r;x)=P_{j=0}^{r}P_{|S|=j}Q_{i∈S}x_iQ_{i/∈S}(1−x_i).
The score vectors of different opponents b are independent of each other given x, so the
conditional probability for a to defeat all n-1 opponents simultaneously is P (k, r; x) ^
(n-1). Let p (k, n) be the probability of a fixed candidate winning, and q (k, n) be the
probability of at least one candidate winning. Due to strict majority symmetry, it is
impossible for two candidates to simultaneously defeat each other on the same profile.
The events in which different candidates win do not intersect, so q (k, n)=n p (k, n).
The threshold kernel can also be seen as the generating function of a sequence of
moments: assuming that X=(X_1,..., X_k) is uniformly distributed on [0,1] ^ k, then p
(k, n)=E [P (k, r; X) ^ (n-1)] is the (n-1) moment of the random variable with a value
6
of [0,1]. In Section 3, we will use this moment to prove strict monotonicity and
logarithmic convexity, and use the local expansion of e-s to prove the critical exponent.
2.3
Domination, Support, Superplane Capacity, and Ball Clusters
Given a finite set of points P ⊂R ^ d. X ∈P is called Pareto optimal, and if there is
no y ∈P such that y_i ≥x_i holds for all i and at least one inequality is strict; Let
Par (P) be the optimal point for all Pareto. For the weight w ∈R ^ d, it is said that x
is maximized under w, and if w · x ≥w · y holds for all y ∈P; If every coordinate of w
is strictly positive, it is called positive weight. Call x the positive weight support point,
and if there is a positive weight w that maximizes x under w; Supp (P) is the overall
positive weight support point. The positive weight scalar coverage number cov_Sup (P)
is the minimum cardinality of the positive weight set that maximizes each x ∈P at
least under some positive weight; Allow one authority to maximize multiple points
simultaneously. If the weight coordinates are allowed to take any sign and w̸ = 0, the
corresponding minimum cardinality is denoted as cov_stgn (P). Obviously, cov_stgn
(P) ≤cov_stup (P), because positive weight is a special case of sign weight.
Two general facts are repeatedly used in the main text. Firstly, Supp (P) ⊂Par (P): If
x is not degraded by y̸ = x coordinates and at least one coordinate is strictly dominant,
then any strict positive weight w satisfies w · y>w · x, so x cannot be maximized by
positive weight. Secondly, if w̸ = 0, the maximum point set P_w={x ∈P: w · x=x_ {y
∈P} w · y} is contained in the affine hyperplane {z: w · z=x_ {y ∈P} w · y}, because
when w̸ = 0, the equation defines a true hyperplane. If h (P) is the maximum number
of intersections between P and any affine hyperplane, then | P_w | ≤h (P) holds for all
non-zero w.
The high-dimensional construction uses an open parabolic surface p (x)=(x_1,..., x_
{d-1}, C −| x | 2) in R ^ d, where x ∈R ^ (d-1) and C is a constant greater than 1+
max | x | 2. There is an identity for w=(a, c) ∈R ^ d
w·p(x)=a·x+c(C−|x|2).
When c̸ = 0, q=a/(2c), then w · p (x)=c (C+| q | 2 −| x −q | 2). Therefore, when
c>0, maximizing is equivalent to minimizing the Euclidean distance to q, when c<0 is
equivalent to maximizing the distance, and when c=0, it degenerates into maximizing
the linear functional on R ^ (d-1). The set of points X ⊂R ^ (d −1) is called a general
position if any d points are not on the same hyperplane and any d+1 points are not on
the same sphere. If X is in a general position, then any d+1 points in the set of lifting
points P={p (x): x ∈X} are not located in the same affine hyperplane: if the coefficient
c of z in the hyperplane equation is 0, then the hyperplane of R ^ (d-1) contains d+1 X
points; If c̸ = 0, then the sphere of R ^ (d −1) contains d+1 X points, both of which
contradict the general position. Therefore, h (P) ≤d.
2.4
Accurate Reading, Status Marking, and Machine Inspection Caliber
All finite integer and rational number readings are generated by Python standard
library scripts, without using numpy, sympy, or floating-point approximations. The
main script verify_main.by uses an exponential vector dictionary to perform
polynomial convolution, enumeration and closure of matrices, calculation of element
numbers based on splitting and inclusion exclusion, and calculation of rational
determinants using Fractions; The independent script verifiy_independent. py uses a
Boolean truth table M ö bius to invert and encode convolutions with integer bases, uses
7
a row bit mask closure and independent enumeration, and verifies geometric conditions
with another set of rational points. The two scripts do not share key functions, and all
common readings are written into their respective JSON and compared item by item in
cross_check.exe. The main table only cites two sets of values with consistent readings.
The reading status is divided into three categories: Proven indicates that the text has
complete proof; Measured represents a finite number or finite enumeration generated
precisely by the script and consistent with the independent implementation; Proven+
Measured means both are present. Observations that do not enter the main theorem
only appear in Section 6.3 and are clearly marked as boundary explanations, and are
not included in the seven main theorems. Theorems are numbered using continuous
sequences 3.1, 3.2, 4.1, 4.2, 4.3, 5.1, and 5.2; Lemma is numbered by section, and cross
section lemmas indicate section numbers.
3
Critical exponents and moment structures of strict majority
Condorcet probabilities
3.1
Threshold Kernel Integral and Finite Sum
Fixed k ≥1, n ≥2, let r=floor ((k-1)/2), s=r+1. According to the conditioning in
Section 2.2, given x=(x_1,..., x_k), the conditional probability of each opponent b̸ = a
being strictly defeated by a is P (k, r; x), and the score vectors of different opponents
are conditionally independent. Therefore, the conditional probability of a fixed
candidate defeating all n-1 opponents simultaneously is P (k, r; x) ^ (n-1). Integrating
x gives a fixed probability of the candidate winning. To prove the critical exponent, first
give the global comparison lemma of the kernel.
Lemma 3.1 (Global comparison of kernels; L1; Proven) states that F (x)=1 −P (k, r; x)
, s=r+1. There exists a constant c>0 that depends only on k and s, such that for all x
∈[0,1] ^ k
c e_s(x)≤F(x)≤e_s(x),
Among them, e_s is an s-order elementary symmetric polynomial.
[ Verified ]
The meaning of preservation: The complement function F (x)=1 −P (k, r; x) of the
threshold kernel is globally comparable to the monomial e (s) (x) on the unit cube, and
the comparison constant only depends on k and s/. It is easy to misinterpret global
comparability as being equal point by point or ignoring the degradation when x
approaches the vertex.
prove. Upper bound: F is the conditional probability that at least s voters rank a fixed
opponent above a. The event is a union ∪_ {| S |=s} A_S, where A_S represents that
each voter in S ranks the opponent above a. The conditional probability of each A_S is
π _ {i ∈S} x_i, which is bounded by F ≤P _ {| S |=s} π _ {i ∈S} x_i=e_s (x).
Lower bound: When P x_i ≤1/2, F contains at least s disjoint events with exactly s
failures
F≥P_{|S|=s}Q_{i∈S}x_iQ_{i/∈S}(1−x_i)≥e_s(x)·Q_{i=1}^k(1−x_i)
≥(1−Px_i)e_s(x)≥e_s(x)/2.
On the compact set {x ∈[0,1] ^ k: P x_i ≥1/2}, the common zero point set of F and
e-s is at most s-1 coordinate subspaces with non-zero coordinates. For one of the points,
let the non-zero coordinate set be J (| J | ≤s −1), denote the remaining small
8
coordinates as y in the neighborhood, and limit the coordinates in J to near the positive
lower bound for multilinear expansion. To make up for s failures, s −| J | coordinates
must be selected from outside J, and the lowest non-zero homogeneous term of F has
the same small coordinate factor e {s −| J |} (y) and positive coefficient as the
corresponding term in e2; Therefore, in this neighborhood, a constant c_J>0 makes F
≥c_J e_s. The compact set is covered by a finite number of such neighborhoods, and
the smaller of the minimum c_J and 1/2 is denoted as c, which gives the global lower
bound. Certificate completed.
Theorem 3.1 (Threshold Kernel Integral, Critical Exponent, and Limit Constant; L3;
Proven) k≥1, n≥2, r=floor((k−1)/2), s=r+1. Then:
( ’1’ ) The probability of a fixed candidate becoming the Condorcet winner is
p(k,n)=
R
_[0,1]^k P(k,r;x)^(n−1) dx.
( ’2’ ) If P (k, r; x) ^ (n-1)=P _ α c_ α x ^ α is a multiple monomial expansion,
where α=(α _1,..., α _k) takes a non negative integer vector, then
p(k,n)=P_α c_α / Q_{i=1}^{k}(α_i+1),
And the sum is a finite sum, with each term being a rational number.
( ’3’ ) The probability of at least one candidate becoming a Condorcet winner is q (k, n)
=n p (k, n).
( ’4’ ) Let e_s (y)=P _ {1 ≤i_1<...<i_s ≤k} y_ {i_1}... y_ {i_s}, then
lim_{n→∞} n^(k/s) p(k,n)=C_{k,s}=
R
_{[0,∞)^k} exp(−e_s(y_1,. . . ,y_k)) dy,
And C {k, s} is a positive finite constant.
( ’5’ ) When k=1, p (1, n)=1/n, when k=2, p (2, n)=1/n 2, and C {1,1}=C {2,1}=1.
[ Verified ]
The meaning of preservation: The threshold kernel integral, finite rational sum, and q
(k, n)=n p (k, n) all hold true, and when n →∞, n ^ (k/s) p (k, n) tends towards a
positive finite limit constant C {k, s}/, which can be easily misread as: treating the
limit constant as an exponential scale that can be directly read by elementary integrals,
or ignoring s=floor ((k −1)/2)+1.
prove. ( ’1’ ) Provided by the conditional argumentation in Section 2.2. ( ’2’ ) Single
term integral separation on unit cube:
R
_[0,1]^k x_1^(α_1). . . x_k^(α_k) dx=Q_{i=1}^{k}
R
_0^1 t^(α_i)dt=Q_{i=
1}^{k}1/(α_i+1).
Sum up each item to obtain the second equation; P is multilinear, so the non-zero
monomial of P ^ (n-1) is finite, with each coefficient being an integer and the integral
being a rational number. ( ’3’ ) Strict majority relationships are anti symmetric, and it
is impossible for two candidates on the same profile to strictly defeat each other; The
winning events of each candidate do not intersect with each other and have a
probability of p (k, n), indicating the existence of a winner event. Therefore, the
probability is n p (k, n).
( ’4’ ) Note that F (x)=1 −P (k, r; x). According to Lemma 3.1, c e_s(x)≤F(x)
≤e_s(x), therefore
0≤P(k,r;x)^(n−1)≤exp(−(n−1)c e_s(x)).
Make a scale transformation x=n ^ (-1/s) y, and take the integrand function to zero at
y [0, n ^ (1/s)] ^ k. Since x ∈[0,1] ^ k, there is e-s (x)=e-s (y)/n, therefore
0≤P(k,r;n^(−1/s)y)^(n−1)≤exp(−c(1−1/n)e_s(y))≤exp(−c e_s(y)/2)
This holds for n ≥2. Prove that exp (- c e_s (y)/2) is integrable on [0, ∞) ^ k. The
case of k=1 is directly given by (5); Let k be greater than or equal to 2. From r=floor
((k −1)/2) and s=r+1, s ≤(k+1)/2<k, therefore k/s>1. Divide [0, ∞) ^ k into k!
9
Regions in the order of k! Sizes of coordinates; On z1 ≥... ≥z_k ≥0, e_s(z)
≥z_1. . . z_s. Let u=zfs, w_i=z_i/u (1 ≤i ≤s −1), then w_i ≥1, and z_ {s+1},...,
z_k ∈[0, u]. So
R
_ {z1 ≥... ≥z_k ≥0} exp (- c e_s (z)/2) dz ≤
R
_ {[1, ∞) ^
{s-1}}
R
0 ^ ∞u ^ {k-1} exp (- (c/2) u ^ s w_1... w_ {s-1}) du dw=(2/c) ^ {k/s}
(1/s) Gamma (k/s)
R
_ {[1, ∞) ^ {s-1}} (w_1... w_ {s-1}) ^ {- k/s} dw<∞, because
when k/s>1, each one-dimensional integral
R
_1 ^ ∞w ^ {- k/s} dw is finite.
Therefore, exp (- c e_s (y)/2) is integrable on [0, ∞) ^ k. For a fixed y, when n is
sufficiently large, x=n ^ (-1/s) y falls within the cube; By the multiple linear expansion
of F, F(x)=e_s(x)+R(x), Among them, R only contains terms with a degree of at least
s+1, so | R (x) | ≤M e_s (x) P x_i. When n →∞, F (x)=e-s (y)/n+O (n ^ (−1-1/s)
e-s (y)), thus
(n−1)log P(k,r;x)=(n−1)log(1−F(x))→−e_s(y),
That is, P (k, r; x) ^ (n-1) →exp (- e_s (y)). According to the convergence theorem of
control,
R
_[0,n^(1/s)]^k P(k,r;n^(−1/s)y)^(n−1)dy→
R
_[0,∞)^k exp(−e_s(y))dy.
The left end is equal to n ^ (k/s) p (k, n), so the limit equation holds. The integrand
function is strictly positive, so C {k, s}>0; The upper bound indicates its limitation.
( ’5’ ) When k=1, P (1,0; x)=1 −x_1, the integral is 1/n. When k=2, r=0, P (2,0; x)=
(1 −x_1) (1 −x_2), the integral is 1/n 2. There are two cases where s=1, e1 (y)=y1+
...+y_k,
R
_ {[0, ∞) ^ k} exp (−P y_i) dy=1, so C {1,1}=C {2,1}=1. Certificate
completed.
The proof of Theorem 3.1 divides the probability problem into three layers:
conditionally giving the integral; The multiple linear expansion gives a finite rational
sum; The local principal term e-s gives the critical exponent and positive limit constant.
The exponent can be directly read from the limit equation: when k=4, s=2, n 2 p (4, n)
converges to a normal number; When k=5, s=3, n ^ (5/3) p (5, n) converges to a
normal number.
Inference 3.1.1 (Critical Index Comparison; L2; Proven) is denoted as α (k)=k/(floor
((k-1)/2)+1). Then α (1)=1, α (2)=2, α (3)=3/2, α (4)=2, α (5)=5/3, and α (6)=2. If
α (k_1)<α (k_2), then p (k_1, n)/p (k_2, n) →∞. Specifically, p (3,n)/p (4,n) →∞
and p (5,n)/p (4,n) →∞; Therefore, for sufficiently large n, p (3, n)>p (4, n) and p (5,
n)>p (4, n).
[ Verified ]
The meaning of preservation: The critical index α (k)=k/(floor ((k-1)/2)+1) strictly
determines the divergence order of the ratio of probabilities of different numbers of
voters. The smaller the α, the slower the decay/is easily misunderstood as: reading the
order of α in reverse, or assuming that the α of all odd numbered voters is the same.
prove. p(k_i,n)∼C_ {k_i,s_i}n ^(- α (k_i)), both constants are positive; The smaller
the index, the slower the decay, and the ratio tends towards infinity according to n ^ (α
(k_2) - α (k_1)). Certificate completed.
3.2
Strict monotonicity, strict logarithmic convexity, and endpoint closure
Theorem 3.2 (Strictly Monotonic, Strictly Logarithmic Convex, and Endpoint Closed
Form; L2; Proven+Measured) applies to any k ≥1 and n ≥2:
( ’1’ ) P (k, n+1)<p (k, n), that is, p (k, n) strictly decreases with respect to n.
( ’2’ ) There is a strict logarithmic convex inequality p (k, n) ^ 2<p (k, n-1) p (k, n+1)
for n ≥3.
( ’3’ ) When k is odd, p (k, 2)=1/2; When k is even, p (k, 2)<1/2; Specifically, p (2,2)=
10
1/4 and p (4,2)=5/16.
( ’4’ ) For all n ≥2, p (1, n)=1/n and p (2, n)=1/n 2 exist.
[ Verified ]
The meaning of preservation: p (k, n) is strictly decreasing with respect to n and
strictly logarithmically convex. The two candidate endpoints are given by parity as 1/2
or the central binomial closed form, which can be easily misinterpreted as: treating
strict monotonicity and logarithmically convex as obvious n-order decay, ignoring the
central binomial term when the two candidate endpoints are even.
prove. Assuming X is uniformly distributed on [0,1] ^ k, f(X)=P(k,r;X), Then p (k, n)=
E [f (X) ^ (n-1)]. ( ’4’ ) Given by Theorem 3.1 (5). Since P is a probability and r ≤k −
1, there is 0 ≤f (x) ≤1 for each x. The point that makes f (x)=1 must satisfy the event
probability of "at least s coordinates are positive at the same time" being zero, that is,
at most s −1 coordinates are positive; This set is a union of finite coordinate
subspaces, with a Lebesgue measure of 0. Therefore, f (X)<1 is almost everywhere, and
f is not a constant. For each n ≥2, f (X) ^ n<f (X) ^ (n-1) holds on the positive
measurement set, and the integral is p (k, n+1)<p (k, n).
For n ≥3, let mj=E [f ^ j], then p (k, n)=m {n-1}. According to the Cauchy Schwarz
inequality,
m_{n−1}^2=(E[f^((n−2)/2)·f^(n/2)])^2≤E[f^(n−2)]E[f^n]=m_{n−2}m_n.
The equal sign requires that f ^ ((n-2)/2) is almost proportional to f ^ (n/2)
everywhere, which is equivalent to f taking a constant almost everywhere, which
contradicts the non degeneracy of f. Therefore, the inequality is strict.
When n=2, there are only two candidates, a and b. When k is odd, a strict majority
cannot tie the votes, and due to preference symmetry, the probability of a defeating b is
equal to that of b defeating a, so p (k, 2)=1/2. When k is even, the probability of a tie
is positive, so p (k, 2)<1/2; When k=2, p (2,2)=1/4 is obtained by (4), and when k=4,
p (4,2)=5/16 is directly obtained by finite sum or integration. Certificate completed.
The strict monotonicity of Theorem 3.2 does not depend on asymptotic behavior and
only applies almost everywhere when f<1; Strictly logarithmically convex views p (k, n)
as a sequence of moments of f (X), given by quadratic positive definiteness. These two
properties hold for each fixed k separately and do not imply that p (k, n) is monotonic
with respect to k; Inference 3.1.1 has given a non monotonic asymptotic boundary
across k.
3.3
Accurate Probability Table and Finite Verification
According to Theorem 3.1, p (k, n) can be transformed into an exact rational number.
For k=3, 4, and 5, Table 1 provides fixed candidate winning probabilities for n=2 to 8.
All scores are calculated separately by the main script and independent scripts and
compared item by item, with all 35 items being the same; k=1, The column of 2 is
given by closed forms 1/n and 1/n 2, and is not repeated.
11
Table 1: Fixed-Candidate Condorcet Winning Probabilities p(k, n) for k = 3, 4, 5
n
p(3, n)
p(4, n)
p(5, n)
2
1/2
5/16
1/2
3
17/54
4/27
67/216
4
2/9
197/2304
31/144
5
21/125
1107/20000
32019/200000
6
359/2700
1043/27000
269513/2160000
7
33569/308700
15359/540225
608721061/6050520000
8
67/735
91745/4214784
767419/9219840
The p (4,4)=197/2304 and p (5,4)=31/144 in Table 1 are consistent with the complete
preference profile enumeration. Four voters and four candidates have a total of (4!) ^
4=331776 profiles, with 28368 fixed candidates winning, resulting in 28368/331776=
197/2304; Each candidate is symmetric and strictly majority unique, with a winner
count of 4 × 28368=113472 and a probability of 197/576. The enumeration script also
obtained 192 fixed winners and 576 existing winners on 1296 profiles of four voters and
three candidates, namely 4/27 and 4/9; Out of 216 profiles with three voters and three
candidates, 68 fixed winners and 204 existing winners were obtained, namely 17/54 and
17/18. The independent script uses the truth table M ö bius inversion and integer based
encoding convolution to independently calculate the same score.
Table 2: Exact Values of n2p(4, n), Strict Decrease, and Logarithmic Convexity Verification
n
n2p(4, n)
p(4, n + 1) < p(4, n)
p(4, n)2 < p(4, n −1)p(4, n + 1)
2
5/4
Yes
—
3
4/3
Yes
Yes
4
197/144
Yes
Yes
5
1107/800
Yes
Yes
6
1043/750
Yes
Yes
7
15359/11025
Yes
Yes
8
91745/65856
—
Yes
The last column of Table 2 holds for n=3 to 8 item by item; The main script checks for
strict decreasing and strict logarithmic convexity for k=3, 4, and 5, all of which are
true. The finite term of n 2 p (4, n) shows its magnitude, and the constant exists and is
finite as guaranteed by Theorem 3.1. The finite values in the table are not used as
evidence for the constant values.
3.4
Finite Sum Computation and Complete Enumeration Architecture
The process of calculating p (k, n) in the main script is as follows: first, construct an
exponential vector dictionary of P (k, r; x) using a set enumeration, then perform n-1
dictionary convolutions on P and merge similar terms, and finally multiply the
exponential denominator by P c_ α/π (α _i+1) and use Fraction to sum and
approximate. The independent script uses another path: at the Boolean point {0,1} ^
k, take the value of P f (S)=1 if and only if | S | ≤r, perform subset M ö bius inversion
to obtain monomial coefficients, then encode the exponential vector into integers based
on the base n for integer convolution, and finally take the number of the base n bit by
bit to calculate the denominator. The two paths do not share the convolution function
and coefficient generation function; The scores of 35 k ∈{1,2,3,4,5} and n ∈{2,..., 8}
12
are the same for each string. The complete enumeration script also enumerates all (n!)
^ k preference profiles for k=3, 4, n=3 and k=4, n=4, and directly counts them
according to the strict majority, which is consistent with the integration result.
The above calculations only use integer addition, integer multiplication, rational
number division, and integer exponentiation, and do not include floating-point
operations. The scores in Table 1 are the simplest rational numbers, and the divisor is
automatically completed in the Fraction object. Both the main script and the
standalone script do not use numerical integration or Monte Carlo, so there is no
sampling error in the readings in the table.
Generator enumeration and covering rigidity
Union-closed family
Generators
Enumeration
Covering rigidity
Generators of a union-closed family are enumerated sharply,
and extremal families saturate the covering rigidity bound.
• family
• generators
• count
• rigidity
Figure 2: Generators of a union-closed family are enumerated sharply, and extremal families
saturate the covering rigidity bound.
4
-Parallel Closed Family Generative Element Count and Block
Chain Product Standard Form
4.1
Fixed and Closed Generative Element Count
Let X be a finite set, H ⊆2 ^ X contains an empty set and is finite and closed. U ∈H
is called a non-zero join irreducible element. If U̸ =∅and there is no A, B ∈H makes A̸
= U, B̸ = U, and A ∪B=U. J (H) represents all non-zero join irreducible elements, j=
|J(H)|. The first main theorem of this section states that after fixing H, the number of
ordered m-tuples that generate H is only determined by C=| H | and j.
Theorem 4.1 (Fixed and Closed Family Generative Element Count; L3; Proved) Let H
⊆2 ^ X contain an empty set, be finite and closed, | H |=C, | J (H) |=j. For any m ≥
0, the number of ordered m tuples (U_1,..., U_m) ∈H ^ m whose union closure is
exactly equal to H is:
N(H,m)=P_{i=0}^{j}(−1)^i C(j,i)(C−i)^m.
Specifically, H can be generated from j elements and cannot be generated with less than
j elements; When m=j, N(H,j)=j!.
[ Verified ]
The meaning of saving: Given a closed family H and its j join irreducible elements, the
13
number of ordered m-tuples that generate H is P (-1) ^ i C (j, i) (C-i) ^ m/, which is
easily misinterpreted as estimating the number of generating element groups only based
on C ^ m, ignoring the inclusion and exclusion terms that do not generate all H.
prove. First, prove that a tuple generates H if and only if every element in J (H)
appears in the tuple. Sufficiency: Each non-zero element in a finite union lattice can be
written as a union of several join irreducible elements. If x ∈H is not a join irreducible
element, then there exists A, and B ∈H is truly included in x such that A ∪B=x;
Repeatedly decompose A and B separately, as H is finite and strictly decreases, the
process terminates, and x is ultimately written as a join irreducible element. If a tuple
contains all join irreducible elements, then any x can be constructed and obtained from
these elements; The empty set is obtained by empty union, so the union closure is H.
Necessity: Let the tuple generate H, taking J ∈J (H). Because J is the sum of several
tuple elements, and not equal to J requires that every set of participating elements be
included in J. If there are no elements in the tuple equal to J, then J is written as the
sum of several H elements strictly less than J. Take two items A and B (if there are
more than two items, merge the first two items first: if the merge result is equal to J,
immediately obtain the sum of two true ones; If it is strictly less than J, continue to
merge with the next item. After a finite number of times, in the first step equal to J,
the sum of two elements strictly less than J is equal to J, which contradicts J as a join
irreducible element. Therefore, J must appear as a component of a tuple.
So the generated tuple is exactly an m-tuple with a range containing all j join
irreducible elements. Using inclusion exclusion: For a tuple of i specified join irreducible
elements that do not appear, each component can only take the remaining C-i elements
in H, totaling (C-i) ^ m. Sum up N (H, m)=P _ {i=0} ^ j (-1) ^ i C (j, i) (C-i) ^ m.
Due to necessity, it is impossible for less than j components to contain all j join
irreducible elements; When taking exactly j components, each join irreducible element
must appear and only appear once, so there are j! Permutations. Certificate completed.
Theorem 4.1 compresses the structural information of a closed family into two numbers
C and j. It immediately gives three important special cases. Firstly, the full power set
H=2 ^ [n] has C=2 ^ n and j=n (join irreducible elements are exactly n single point
sets), so the count of m columns in the full concept background is
B(n,m)=P_{i=0}^{n}(−1)^i C(n,i)(2^n−i)^m. ( ’4.1’ )
Secondly, the chain H={∅=H_0 ⊂H_1 ⊂... ⊂H_ {k −1}} has C=k and j=k −1, so
the generator count is P _ {i=0} ^ {k −1} (−1) ^ i C (k −1, i) (k −i) ^ m=A (m,
k), which is consistent with the generator side count of the chain spectrum. Thirdly, the
near top equal sign family H_ {s, t}={A ⊆[n]: t ∈A ⇒s ∈A} (where s̸ = t) has C=
3.2 ^ (n-2), and Join (H_ {s, t}) consists of n-1 single points {v} (v ∈[n −{t}) and a
binary set {s, t}, with a total of j=n; When fixed (s, t), the generated element count is
E(n,m)=P_{i=0}^{n}(−1)^i C(n,i)(3·2^(n−2)−i)^m. ( ’4.2’ )
When m=n, E (n, n)=n! There are a total of n (n-1) ordered pairs (s, t), with a total of
n (n-1) n!.
Full Power-Set Background Counts B(n, m)
Compare the following items one by one: ’n, m=n, m=n+1, m=n+2’.
2; 2; 18; 110
3; 6; 156; 2550
4; 24; 1680; 70680
The nine grids in the full power-set background counts are calculated precisely by the
powers of integers in (4.1) and including exclusion; Among them, the n=2 and 3 cells
14
that enter the subsequent proof chain and the m=4 and 5 cells that enter n=4 were
checked item by item by the main script and independent script, and the results showed
no difference. The last column of the three rows displays 110, 2550, and 70680
respectively; The zero set closure enumeration for 156 full concept backgrounds with n=
3 and m=4 is consistent with the zero set closure enumeration for all 2 ^ (12)=4096
backgrounds in three rows and four columns.
4.2
Blockchain product family and embedding count
Let λ=(a_1,..., a_r) be a positive integer partition of n, arranged in descending order,
and m_s be the number of parts equal to s in the partition. The construction of the
blockchain product family H_ λ is as follows: Split the n-element set X into r disjoint
blocks B1,..., B1, | B1 |=a_i; Take a maximum chain from the empty set to block B1 in
each block
∅=B_{i,0}⊂B_{i,1}⊂. . . ⊂B_{i,a_i}=B_i;
Define H_ λ={∪_ {i=1}^ {r}B_ {i,t_i}: 0≤t_i≤a_i}. Each block has a_i+1 chain
layers, and each block is selected independently, so | H_ λ |=Q _ {i=1} ^ {r} (a_i+1)
=C (λ). The non-zero join irreducible elements in H_ λ are exactly the non empty
layers B {i, t_i} on each block chain (only one non empty layer is taken on a block, and
the rest of the blocks are taken on the 0th layer), totaling P a_i=n.
Theorem 4.2 (Background Count of Blockchain Product Family; L3; Proven+Measured)
: Let λ=(a_1,..., a_r) be a positive integer partition of n, and m_s be the number of
parts equal to s in the partition, C(λ)=Q_{i=1}^{r}(a_i+1). On the fixed label
object set X:
( ’1’ ) The different numbers of the blockchain product family H_ λ are
M(λ)=n!/Q_{s≥1}m_s!.
( ’2’ ) Fix a H_ λ as the exact zero set family, with m columns of background numbers
N_λ(m)=P_{i=0}^{n}(−1)^i C(n,i)(C(λ)−i)^m.
( ’3’ ) The total number of n × m backgrounds with a certain H_ λ as the exact zero
set family is M (λ) N_ λ (m).
[ Verified ]
The meaning of saving: The number of blockchain product family H_ λ on a fixed
object set is n!/Q m_s! The background number of m columns with H_ λ as the exact
zero set family has an explicit product closed form, which can be easily misinterpreted
as treating the split block chain family as an arbitrary lattice or omitting some
duplicate blocks for weight removal.
prove. ( ’2’ ) According to Theorem 4.1, it is only necessary to determine C=| H_ λ |=
π (a_i+1) and j=| J (H_ λ) |=n. The former is multiplied by the number of layers in
each blockchain, while the latter has been explained after construction: each non-zero
join irreducible element happens to be a non empty layer on a certain blockchain;
Conversely, any such layer cannot be decomposed into the sum of two smaller H
elements, so all of them are included and exactly P a_i=n. Substituting N (H, m)
yields (2).
( ’1’ ) First, count the number of data in the "ordered block decomposition+each
maximum chain". First, select the ordered blocks B1,..., B1 (with sizes a1,..., a2), and
then take the maximum chain on each block. Fix the size of each block, and the total
number of ordered partitions of the block is n!/Q a_i!; The maximum chain on an a_i
block is uniquely determined by the order in which the elements enter, with a total of
a_i! Article; So the total number of data is (n!/Q a_i!) ·Q a_i! =How many sets of
15
data does the same family H_ λ correspond to? The join irreducible element set J (H_
λ) of H_ λ is composed of non empty layers of each blockchain; Under the inclusion
relationship, the maximum element of J (H_ λ) is exactly at the top of each block, B1,
..., Br. Therefore, block partitioning is uniquely restored by H_ λ as a set family {B1,
..., B_r}; The chain on each block is also uniquely restored by the layer located below
the top of the block in J (H_ λ). The only ambiguity occurs when swapping two
equally sized blocks, as swapping results in the same unordered block family; There are
m ^ s blocks of size s, swapping produces m ^ s! Same data. Therefore, the number of
different H_ λ is n!/Q m_s!.
( ’3’ ) Multiply the number of families in (1) by the number of tuples generated in each
family in (2). Certificate completed.
Table 3: Integral Splitting Counts of Block Chains with n = 2, 3, 4
n
Split λ
M(λ)
C(λ)
Nλ(n)
M(λ)Nλ(n)
2
2
2
3
2
4
2
1 + 1
1
4
2
2
3
3
6
4
6
36
3
2 + 1
6
6
6
36
3
1 + 1 + 1
1
8
6
6
4
4
24
5
24
576
4
3 + 1
24
8
24
576
4
2 + 2
12
9
24
288
4
2 + 1 + 1
12
12
24
288
4
1 + 1 + 1 + 1
1
16
24
24
Each row in Table 3 is verified by two paths: the main script calculates M (λ) and N_
λ (n) according to the splitting formula; The independent script and background
enumeration directly calculate the zero set closure size of 512 3x3 backgrounds with n=
3 and 65536 4x4 backgrounds with n=4. When n=3, there are 36 backgrounds for
concept number 6 and 6 backgrounds for concept number 8, which are consistent with
36 for λ=(2,1) and 6 for λ=(1,1,1), respectively; When n=4, there are 288 backgrounds
for concept number 12 and 24 backgrounds for concept number 16, which are consistent
with 288 for λ=(2,1,1) and 24 for λ=(1,1,1,1), respectively. Concept numbers 4, 5, 8,
and 9 also contribute to other non isomorphic families, so Table 3 only compares those
equal sign layers exhausted by the blockchain product family.
Concept-Number Distribution for All Backgrounds with n = 3 and 4
n: Concept number distribution (concept number: background number)
3: 1:1, 2:49, 3:144, 4:198, 5:78, 6:36, 8:6
4: 1:1, 2:225, 3:2500, 4:9650, 5:15864, 6:17640, 7:8784, 8:6936, 9:2304, 10:1320, 12:288,
16:24
The sum of each row in the concept-number distribution is 2 ^ (n 2): n=3 is 512, and
n=4 is 65536. It indicates that the blockchain product count only accounts for a subset
of the corresponding concept numbers, while the equation in Theorem 4.2 is an accurate
count of the generated tuples of the fixed standard family H_ λ, rather than treating
all the same concept numbers as an isomorphic class. When λ=(n), N_ λ (m)=A (m,
n+1), M (λ)=n! The total number is n! A (m, n+1), which is equal to the number of
object side chains A (n, n+1) in the chain spectrum! Multiply to generate consistent
coverage of the element side. When λ=(1,..., 1), M (λ)=1, C=2 ^ n, the total number
degenerates into B (n, m).
16
4.3
Generate extreme values and equal sign standard forms at both ends of
the meta budget
Theorem 4.3 (Generating the extremum at both ends of the meta budget and the equal
sign standard form; L4; Proven+Measured) assumes that X has n ≥2 elements, H ⊆2
^ X is a true closed family, and is generated from at most m sets.
( ’1’ ) If m ≤n-1, then | H | ≤2 ^ m. The equal sign holds if and only if there are m
generators G1,..., G_m, each with a private element psui ∈G_i −∪_ {j̸ = i} G_j; At
this point, the mapping S 7→∪_ {i ∈S} G_i is bijective from 2 ^ [m] to H, which is
isomorphic to the Boolean lattice Bm as a union lattice.
( ’2’ ) If m ≥2n −2, then | H | ≤2 ^ n −1. The equal sign holds if and only if there
exists x ∈X such that H=2 ^ X −{{x}}. This family has exactly 2n −2 join
irreducible elements: n −1 single point set {u} (u̸ = x) and n −1 binary set {x, u} (u̸
= x); Therefore, the minimum number of generated elements is 2n −2, and it can be
achieved when m ≥2n −2.
[ Verified ]
The meaning of saving: When n ≥2, the extremum of the true closed family at both
ends of the generated meta budget and the standard form of the equal sign are
completely determined. The equal sign family at the low budget end has a unique
structure/can be easily misunderstood as: treating the lower bound of the generated
meta budget as the upper bound of the cardinality, or assuming that the equal sign
family is not unique under re labeling.
prove. ( ’1’ ) The union of 2 ^ m subfamilies from up to m sets, with a maximum of 2 ^
m elements in H. If the equal sign holds, the union mapping from 2 ^ [m] to H must be
bijective; At this point, each G_i must contain an element pui that does not belong to
∪_ {j̸ = i} G_j. Otherwise, G_i ⊆∪_ {j̸ = i} G_j will make the "sum of all
generators" the same as the "sum of the remaining generators after removing G_i",
breaking singularity. On the other hand, if each G_i has a private element pui, the
union of different indicator subsets S can be restored by "containing pui if and only if i
∈S", thus taking and mapping to injective; The generating relationship is surjective,
therefore it is bijective. At this point, the union structure defined on the indicator set is
isomorphic to H, and H is isomorphic to Bm as a union lattice. Since m ≤n-1, | H | ≤2
^ (n-1)<2 ^ n, the proper condition automatically holds; Take m non intersecting single
points (the remaining n −m elements do not appear in any generator) to reach 2 ^ m.
( ’2’ ) A true closed family cannot be equal to 2 ^ X, therefore | H | ≤2 ^ n-1. If the
equal sign holds, then 2 ^ X −H exactly contains a set M. Let | M | ≥2, and if x ∈M,
then M −{x} and {x} are not equal to M, and therefore both are in H; From and
enclosed, (M−{x})∪{x}=M∈H, Contradiction. Therefore, | M |=1, that is, H=2 ^ X −
{{x}} holds for the unique x ∈X. Conversely, fix x, Hx=2 ^ X −{{x}} pairs and
enclose them: if A and B ∈Hx, then neither A nor B is equal to {x}; If A ∪B={x},
then both A and B can only be ∅or {x}, and {x} is not in H_x, so A=B=∅and still
∅̸= {x}; Therefore, H_x is a true closed family of size 2 ^ n −1. It can be generated by
{u} (u̸ = x) and {x, u} (u̸ = x): the set without x is obtained by the union of {u}; The
set containing x and at least one other element u is obtained by combining {x, u} with
the rest {v}. The required generating elements are (n-1)+(n-1)=2n −2.
Finally, it is proven that the join irreducible elements of H_x are exactly the above 2n
−2 sets. A single point {u} (u̸ = x) is obviously join irreducible; If the binary set {x,
u} is written as the union of two H_x elements, since it does not contain {x}, there
17
cannot be a set containing only x between the two elements, and {x} needs to be
merged, only one of them can be exactly {x, u}, so it is irreducible. Conversely, any set
that does not contain x and has a size ≥2 is a union of several {u}; Any set containing
x and at least two non x elements is a union of several {x, u}; They can all be arranged.
Therefore, the size of J (H_x) is exactly 2n −2, and according to Theorem 4.1, it
cannot be generated by less than 2n −2 elements. When m ≥2n −2, take these 2n −
2 elements and repeat until m components are reached. Certificate completed.
The two ends of Theorem 4.3 respectively provide L4 equal sign classification for free
generation and removal of single point power sets. When m ≤n-1, all equal sign objects
are freely generated by the standard component "m generators with private elements";
When m ≥2n −2, there are only n equal sign objects, all of which are complete power
sets without single points. The intermediate generator budget n ≤m ≤2n −2 is not
included in the assertion of this theorem, and its extreme value family exhibits a
hierarchical missing sub cubic structure, which is left as a boundary explanation in
Section 6.3 and is not included in the seven main theorems.
Table 4: Full Enumeration Verification of Extremal Values at Both Ends of the Generator Budget
n
m
Combinations
Max concepts
Formula value
Max families
2
2
15
3
22 −1 = 3
2
2
3
35
3
3
2
3
2
36
4
22 = 4
9
3
4
330
7
23 −1 = 7
3
4
3
816
8
23 = 8
26
4
6
54264
15
24 −1 = 15
4
In Table 4 the main script uses combinations_with_deplacement to traverse all m
elements and generate meta combinations (the number of combinations is in order)
C(4+2−1,2)=15, C(4+3−1,3)=35, C(8+2−1,2)=36, C(8+4−1,4)=330, C(16+3−1,3)=
816, C(16+6−1,6)=54264’ ) And calculate and close it to obtain. The maximum
number of families reached in three rows with m ≤n-1 corresponds to the count of
"selecting m private element positions from n elements and arranging the structure";
The number of families that reach the maximum value in three rows with m ≥2n −2 is
exactly n (n=2 is 2, n=3 is 3, n=4 is 4), which is consistent with Theorem 4.3 (2)
regarding the removal of single point families.
5
affine hyperplane capacity and high-dimensional positive
weight coverage rigidity
5.1
Lower bound of hyperplane capacity and positive diagonal affine
invariance
The first two clauses of Theorem 5.1 are purely geometric facts and do not rely on
general positional constructions. They provide coverage lower bounds and
transformation invariance, and the third point further proves that this lower bound can
be reached on the general position point set of the ball cluster and maintains lower
bounds and full point support under small perturbations.
18
Theorem 5.1 (Superplane Capacity, Diagonal Invariance, and Open Neighborhood
Support Stability; L3; Proven+Measured) Let P ⊂R ^ d be s distinct points, and h (P)
=max {| P ∩H |: H is the affine hyperplane of R ^ d}.
( ’1’ ) The maximum point set of any non-zero weight w ∈R ^ d is contained in an
affine hyperplane, so any weight family that covers all points requires at least ceil (s/h
(P)) weights; This lower bound holds for both positive weight and arbitrary sign weight
simultaneously.
( ’2’ ) If T (p)=a+Dr, where a ∈R ^ d, D=diag (c_1,..., c_d), and each c_i>0, then
Par(T(P))=T(Par(P)), Supp(T(P))=T(Supp(P)), And both the positive weight
coverage and the arbitrary symbol weight coverage are the same as P.
( ’3’ ) There exists a P with the following properties: | P |=s; For each psui ∈P, there
exists a strict positive weight w_i that makes psui the unique maximization point of
w_i on P; No d+1 points are located on the same affine hyperplane; Par(P)=Supp(P)=
P; cov_sup(P)=ceil(s/d). For such P, there exists ϵ>0, so that any point set Q={q_1,
..., q_2} that satisfies | q_i −pui |<ϵ still satisfies Par (Q)=Supp (Q)=Q, and
cov_stup (Q) and cov_stgn (Q) are both not less than ceil (s/d).
[ Verified ]
The meaning of preservation: The hyperplane capacity h (P) provides a consistent
coverage lower bound, and the diagonal transformation preserves the capacity and
support structure. In general, the positive support coverage is stable within the open
neighborhood, which can be easily misunderstood as treating the capacity lower bound
as the total achievable or ignoring disturbances that may allow non support points to
enter the boundary.
prove. ( ’1’ ) Let w̸ = 0, let M=x_ {y ∈P} w · y. Maximizing the point set P_w={x ∈
P: w · x=M} contained in the hyperplane {z: w · z=M}; Since w̸ = 0, this hyperplane is
a true affine hyperplane, therefore | P_w | ≤h (P). If the weight family W covers P,
then P=∪_ {w ∈W} P_w, taking the cardinality s ≤| W | h (P), therefore | W | ≥
ceil (s/h (P)). Prove that only w̸ = 0 holds true for both positive weights and weights
with arbitrary signs.
( ’2’ ) Since all diagonal elements of D are positive, T is a strictly increasing affine
function with respect to each coordinate. For any x, y ∈P, x is not dominated by y
coordinate and at least one coordinate strictly dominates, if and only if T (x) is not
dominated by T (y) coordinate and at least one coordinate strictly dominates;
Therefore, Pare (T (P))=T (Par (P)). Let v ∈R ^ d be a strictly positive weight on T
(P), and define w=Dv. Then the coordinates of w are strictly positive, and for any x ∈
P,
v·T(x)=v·a+v·Dp=v·a+w·x.
Therefore, the maximum point set of v on T (P) is exactly the image of the maximum
point set of w on P through T. Conversely, when w is positive on P, taking v=D ^ (-1)
w yields the same identity. The correspondence is bijective between the positive weights
on P and T (P) while maintaining the maximum point set, so Supp (T (P))=T (Supp
(P)), and cov_stup (T (P))=cov_stup (P)). If non-zero weights of any symbol are
allowed, the same D ^ (-1) transformation maintains non-zero properties and the
maximum point set, so cov_stgn (T (P))=cov_stgn (P). Certificate completed.
5.2
Cluster General Position Lemma
To prove Theorem 5.1 (3), it is necessary to divide s points into k=ceil (s/d) clusters,
each cluster having at most d points and sharing a sphere, with each cluster strictly
19
separated and all points in strictly general positions. The following lemma does not
require s to be a multiple of d. The remainder cluster and the full cluster are placed on
the same radius sphere, so that one weight can expose a cluster as a whole.
Lemma 5.1 (clustered general positional construction; L3; Proven) states that for any d
≥3 and any s ≥1, k=ceil (s/d). There are k centers q_1,..., q_k in R ^ (d-1), and a
spherical surface S (q_j, 1) with a radius of ρ=1, and s distinct points X={x_1,...,
x_s} ⊂R ^ (d-1), satisfying:
(1) Each cluster C_j=X ∩S (q_j, 1) is non empty, | C_j | ≤d, and the first k-1
clusters have a size of d, while the last cluster has a size of s-d (k-1) ∈{1,..., d};
(2) For j̸ = l and x ∈C_l, | x −q_j |>1;
(3) All coordinates of q_j and X are positive;
(4) Any d points in X are not located on the same hyperplane, and any d+1 points are
not located on the same sphere.
[ Verified ]
The meaning of saving: There are k=ceil (s/d) spheres and s points, so that each
cluster is not empty and does not exceed d, and satisfies the general position condition
across clusters/easily misread as: treating sphere parameters as freely selectable,
ignoring the recursive avoidance condition required to ensure non-zero determinant.
prove. Take radius 1 and center q_j=10j (1,..., 1) ∈R ^ (d-1) (j=1,..., k). If each
coordinate is greater than 4 and the distance between the centers of any two spheres is
10 | j-l | √(d-1)>4, then the unit spheres determined by different centers do not
intersect with each other. Let m1=...=m1 {k −1}=d, and m1=s −d (k −1) ∈{1,...,
d} (when k=1, only m1=s). Select mj points on each sphere S (q_j, 1) point by point
in the order of j=1,..., k.
Let the previously selected point set be X_0. When selecting a new point x ∈S (q_j,
1), avoid: (i) points in X_0; (ii) Affine packages of at most d-1 points in X_0- with a
dimension of at most d-2, intersecting with the sphere S (q_j, 1) as a true subset of the
sphere; (iii) The sphere determined by any d points in X_0- assuming by induction that
these d points are affine independent and the sphere is unique; It is not equal to S (q_j,
1), because there are at most d-1 selected points in this cluster on the sphere, while
points in other clusters with a distance greater than 4-1>1 from q_j are not on the
sphere; The intersection of two different spheres is a sphere or an empty set with a
dimension of at most d −2, which is still a true subset.
These conditions only provide true subsets of a finite number of spheres. Each true
subset is a point, a finite set of points, or a sphere with a maximum dimension of d −2,
which is zero measured in S (q_j, 1), so its finite nature cannot cover the entire sphere;
So each step can lead to a new point. After selection, at most d points in X are affine
independent; And when any subset of d+1 points is selected at the last point, the
spheres determined by the remaining d points have already been avoided, so any d+1
points are not spherical. Article (4) is established.
The non emptiness and size in Article (1) are directly derived from the definition of mj.
For j̸ = l and x ∈C_l, | x-q_j | ≥| q_1-q_j | −| x-q_1|>4-1=3>1, therefore clause
(2) holds. The coordinates of the center of the sphere are at least 10, and | x −q_j |=
1, so each coordinate of x is greater than 9>0, and the third rule holds. Certificate
completed.
The key to Lemma 5.1 is that the remainder cluster does not break down into single
points: although the size of the last cluster is smaller than d, it still shares the same
radius and sphere as the full cluster, so a sphere centered weight can cover the entire
20
remainder cluster at once; At the same time, the non d-point coplanarity of all points
and the non d+1-point shared sphere are guaranteed by finite avoidance when selecting
point by point. This proof holds for any s ≥1, where k=1 when s<d. In this case, there
is only one cluster, and the bad condition is only the affine independence of the vertices
of the regular simplex within the cluster. The construction automatically satisfies this
condition.
5.3
Parabolic lifting and covering sharp boundaries
Now prove Theorem 5.1 (3). Take X ⊂R ^ (d-1) from Lemma 5.1 and the clusters C1,
..., Ck, let ρ=1 and mj=| Cj |. Take the constant C>1+x_ {x ∈X} | x | 2, define the
lifting point
p(x)=(x_1,. . . ,x_{d−1},C−|x|2)∈R^d, P={p(x):x∈X}.
According to Lemma 5.1 (3), if the coordinates of x are positive and C is chosen, all
coordinates of p (x) are positive and | P |=s. According to the identity equation in
Section 2.3, for w=(a, c) ∈R ^ d,
w·p(x)=a·x+c(C−|x|2).
When c̸ = 0, q=a/(2c), then w · p (x)=c (C+| q | 2 −| x −q | 2). Therefore, when
c>0, maximizing is equivalent to minimizing the distance to q, and when c<0, it is
equivalent to maximizing the distance. When c=0, w · p (x)=a · x degenerates into a
linear functional maximization on R ^ (d −1).
Each p (x_i) is uniquely maximized by strict positive weight w_i=(2x_i, 1): the
coordinates of w_i are all positive, and
w_i·p(x)=2x_i·x+C−|x|2=C+|x_i|2−|x−x_i|2,
When x ∈X and x̸ = x_i, it is strictly less than the value C+| x_i | 2 at x_i.
Therefore, P ⊆Supp (P), and Supp (P) ⊆P is defined, so Supp (P)=P. Supp (P) ⊆
Par (P) ⊆P, therefore Par (P)=P.
Examine any non-zero weight w=(a, c). If c>0, the maximum point set is located on a
sphere with q=a/(2c) as the center and the minimum distance as the radius; If the
radius is 0, it can contain at most one point; If the radius is positive, according to
Lemma 5.1 (4), there are no d+1 points on a spherical surface that contains at most d
points in X. If c<0, maximizing is equivalent to maximizing the distance, and the set of
maximizing points is located on a sphere with q as the center and the maximum
distance as the radius, with at most d points. If c=0 and a̸ = 0, the maximum point set
is located on the affine hyperplane {x: a · x=M} of R ^ (d −1); According to Lemma
5.1 (4), the hyperplane without d-points is coplanar and contains at most d-1 points.
Therefore, any non-zero weight (regardless of sign) can maximize at most d points in P.
so
cov_sup(P)≥ceil(s/d), cov_sgn(P)≥ceil(s/d).
On the other hand, for each cluster C_j, the weight w_j=(2q_j, 1) ∈R ^ d. All
coordinates of w_j are strictly positive; Simplifying by distance, maximizing w_j is
equivalent to minimizing | x −q_j | 2. The distance from each point in the cluster to
q_j is 1, and according to Lemma 5.1 (2), the distance from points in other clusters to
q_j is strictly greater than 1. Therefore, the maximum point set of w_j is exactly C_j.
K weights cover all s points, so cov_stup (P) ≤k=ceil (s/d). Combining the lower
bound, cov_Sup (P)=k. Moreover, cov_stgn (P) ≤cov_stup (P)=k and cov_stgn (P)
≥k, therefore cov_stgn (P)=k. The coverage of any symbol weight is equal to the
coverage of positive weight on P.
Further verify the stability of small disturbances. For each psui, w_i is uniquely
21
maximized and strictly positive, with a gap of µ _i=min_ {j̸ = i} w_i · (psui −pj)>0
(any value of µ _1=1 can be taken when s=1). Take ϵ 0>0 such that ϵ 0<µ _i/(4 | |
w_i | |) holds for all i, and ϵ 0 is less than half the distance between any two points in
P, so that the s points in Q are different from each other. For any point set Q with |
q_i-pui |<ϵ _0, when j̸ = i
w_i·(q_i−q_j)≥µ_i−2ϵ_0||w_i||>µ_i/2>0.
Therefore, w_i still maximizes q_i uniquely in Q, and w_i is strictly positive; So Q ⊆
Supp (Q), i.e. Supp (Q)=Q, and from Supp (Q) ⊆Par (Q) ⊆Q, Par (Q)=Q. On the
other hand, any d+1 points in P are affine independent, equivalent to all (d+1) - order
affine determinants being non-zero. These determinants have only a finite number, and
each one is continuous and non-zero at P. Therefore, when ϵ _1>0 causes | q_i-pui |<ϵ
_1, it corresponds to all non-zero values, meaning that any d+1 point in Q still does
not share a hyperplane, h(Q)≤d. According to Theorem 5.1 (1),
cov_sup(Q)≥ceil(s/h(Q))≥ceil(s/d), cov_sgn(Q)≥ceil(s/d).
Theorem 5.1 (3) is obtained by taking ϵ=min (ϵ 0, ϵ 1)>0. Certificate completed.
Theorem 5.1 (3) only asserts that after a small perturbation, the support set remains all
points and the coverage lower bound remains ceil (s/d), and continues to state that
cov_Sup (Q)=ceil (s/d). In fact, under disturbance, the weight w_j=(2q_j, 1) that
originally maximized the entire cluster simultaneously is generally no longer equivalent
to each point after disturbance; Each point still has its own unique support, but to
merge these points into a group of at most d points, re selection is required, and the
coverage may increase. Therefore, the equal sign is not an open condition, while
supporting stability and lower bound stability are open conditions.
5.4
The necessity of common ball collapse and general position conditions
Theorem 5.2 (spherical collapse; L2; Proven+Measured) states that for any d ≥3 and
any s ≥d+1, there are s distinct points P ⊂R ^ d such that Par (P)=Supp (P)=P,
and a strict positive weight simultaneously maximizes all s points, thus cov_stup (P)=
1. All points in this construction are located in the same affine hyperplane, so h (P)=s,
and the lower bound of capacity is only given as ceil (s/s)=1; This indicates that the
lower bound of ceil (s/d) depends on the general positional condition h (P) ≤d and
cannot be separated from this condition statement.
[ Verified ]
The meaning of saving: Any d ≥3 and s ≥d+1 have a set of common spherical points
such that Par=Supp=P, and a strict positive weight simultaneously maximizes all
points. Therefore, cov_stup=1 and the lower bound of capacity is only given ceil (s/s)
=1, which is not tight/easy to be misunderstood as: treating the collapse of the
common sphere as a high-dimensional coverage number generally 1, ignoring the
construction of a common hyperplane for all points leads to h (P)=s.
prove. Take q=(3,..., 3) ∈R ^ (d −1), and take any s mutually different points x_1,...,
x_s on the sphere S (q, 1). Because d ≥3 and d −1 ≥2, the spherical surface has an
infinite number of points, so it can be taken. The coordinates of each x_i are all
positive within [2,4]. Take C>1+max_i | x_i | 2, press
p(x)=(x_1,. . . ,x_{d−1},C−|x|2)
Upgrade to obtain P={p (x_1),..., p (x_s)} ⊂R ^ d.
For each i, the positive weight w_i=(2x_i, 1) satisfies
w_i·p(x)=C+|x_i|2−|x−x_i|2,
The strict maximum value is taken at x=x_i, so p (x_i) is uniquely supported by
22
positive weights, Supp(P)=P, Furthermore, Par (P)=P. On the other hand, taking the
positive weight w_0=(2q, 1), its coordinates are all positive; For any x on a sphere, | x
−q | 2=1, therefore
w_0·p(x)=2q·x+C−|x|2=C+|q|2−|x−q|2=C+|q|2−1,
Take the same maximum value for all s points, that is, w_0 simultaneously maximizes
all s points. Therefore, cov_Sup (P)=1.
Finally, the equation w_0 · p (x)=C+| q | 2 −1 defines the affine hyperplane in R ^ d,
and all P falls on it, so h (P)=s. The lower bound of the capacity in Theorem 5.1 (1)
degenerates to ceil (s/s)=1, which is consistent with cov_stup (P)=1; But if ceil (s/d)
≥2 (because s ≥d+1), then if the no d+1 point sphericity condition is removed, the
lower bound of ceil (s/d) no longer holds. Certificate completed.
The juxtaposition of Theorem 5.2 and Theorem 5.1 provides a bidirectional effect of the
general position condition: no d-point coplanar blocks the linear weight of c=0, no d+
1-point common sphere blocks the nearest or farthest spherical weight of c̸ = 0; The
simultaneous establishment of both ensures that h (P) ≤d, so that each weight can
cover at most d points. Theorem 5.2 only removes the condition that there are no d+1
points on the same sphere, and all points fall on the same sphere. Therefore, the weight
w_0 with c>0 covers all points at once; At this point, it is also impossible for point d
to be coplanar, as all points are already in the same hyperplane. This construction
indicates that the lower bound of capacity ceil (s/h (P)) always holds, and replacing h
(P) with d requires a general positional premise.
Three-Dimensional Geometric Verification Point Sets
Compare the following items one by one: "Point set, scale and structure, verification
items, readings".
Example P: Two clusters each have 3 points, with centers of (10,10) and (100130) and a
radius of 5; No 4 points coplanar; Point by point exclusive rights are unique; All true
Disturbance Q; P plus ϵ=1/1000 rational offset; No 4 points coplanar; Point by point
exclusive rights are unique; Each right is limited to a maximum of 3 points; All true
Common sphere P5; circle x 2+y 2 −20x −20y+175=0 with 5 points above; Equal
weight value; Single authority coverage of 5 points; Point by point support; Value=
1000000175; All true
The three rows in the three-dimensional geometric verification list are from the
independent coordinates of the main script and the independent script: in the base
example, after adding ϵ to six coordinates, all 15 four point affine determinants are still
non-zero; After disturbance, each point is still uniquely maximized by (2x, 2y, 1); The
five points of the ball are given the same inner product 1000000175 by w_0=(20,20,1),
and each point is supported by itself (2x, 2y, 1). The offset sets (5,0), (4,3), (3,4) and
(0,5), (-3,4), and (-4,3) of the two clusters in the base example are located on a circle
with a radius of 5, respectively; If two clusters use the same offset, the four points are
concentric and lifted to be coplanar, indicating that the general position cannot be
obtained by copying the same cluster template, and different rotations must be made
for the two clusters. The independent script repeats the same set of assertions with
another set of rational points, and the results are consistent.
23
6
Unified Discussion, Boundary Explanation, and
Recheckability
6.1
Division of labor and dependencies of the seven main theorems
The seven main theorems belong to three main lines, each with two or three theorems
inside, and there is no cyclic dependence on each other. The two theorems in Section 3
only use the conditional probability and lemma 3.1 in Section 2.2; The three theorems
in Section 4 only apply to the closed families and join irreducible factorization in
Section 2.1; The two theorems in Section 5 only apply to the parabolic constant
equation in Section 2.3 and Lemma 5.1. Table 5 summarizes the hierarchy, state, core
conclusions, proof tools, and corresponding machine check readings for each theorem.
Table 5: Division of Labor, Hardness, and Machine Inspection Correspondence of the Seven
Main Theorems
Theorem
Level and status
Core conclusion
Proof tool
Machine inspection
reading
3.1
L3; Proved
Threshold-kernel integral, rational
sum, exponent k/s, constant Ck,s
Conditioning; Lemma
3.1; sorting substitution;
dominated convergence
35 exact scores;
C1,1 = C2,1 = 1
3.2
L2; Proved +
Measured
Strict decrease, log-convexity,
endpoint closed form
Moment form;
Cauchy–Schwarz;
symmetry
k = 3, 4, 5: decrease
and log-convexity hold
4.1
L3; Proved
Generator count depends only on C,
j
Join-irreducibles;
inclusion-exclusion
n = 2: 7; n = 3: 61;
one-by-one agreement
4.2
L3; Proved +
Measured
Product-family count, fixed
generators, total
Block-top recovery; block
exchange; Theorem 4.1
n = 4: 24/24/12/12/1;
agrees with N = 24
4.3
L4; Proved +
Measured
Endpoint extremes and equality
classification
Private-element
bijection; join-irreducible
classification
Six endpoints agree
with equality counts
5.1
L3; Proved +
Measured
Capacity bound, diagonal invariance,
support stability
Affine hyperplane;
Lemma 5.1; parabolic
reduction
Base, perturbation,
common-sphere cases
true
5.2
L2; Proved +
Measured
Cospherical positive-weight collapse
to 1
Sphere construction;
parabolic inner product
Five-point circle;
common value
1000000175
From Table 5, it can be seen that the hardness of Theorem 3.1 is at its limit: the
algebraic expression of finite sum is raised to the critical exponent and limit constant of
any k; The hardness of Theorem 3.2 in the moment method: Upgrade the point by
point monotonicity to integral strict monotonicity and logarithmic convexity; The
hardness of Theorem 4.1 in necessity: generating tuples must appear word for word for
each join irreducible element; The hardness of Theorem 4.2 in bidirectional counting:
the number of family embeddings is separated from the number of directions and only
repeats when exchanging small blocks of the same size; The hardness of Theorem 4.3 in
equal sign classification: convert the size bound into a standard shape; The hardness of
Theorem 5.1 is constructed as follows: remainder clusters, no coplanarity, no shared
spheres simultaneously hold, and open neighborhood support is maintained; The
hardness of Theorem 5.2 in boundary construction: Use an explicit spherical identity to
compress cov_stup to 1 while keeping each point supported by positive weights.
6.2
Structural Inference
The first inference is the non monotonicity of the critical exponent. According to
Theorem 3.1 and Corollary 3.1.1, α(3)=3/2, α(4)=2, α(5)=5/3, Therefore, both p (3,
24
n)/p (4, n) and p (5, n)/p (4, n) tend towards infinity. This indicates that the decay
rate of the fixed candidate winning probability with respect to the number of
candidates n is not monotonic with the number of voters k: when there are four voters,
the correlation structure between the two opponents causes the kernel to degenerate
into a quadratic e2 on the main term, and the critical exponent reaches 2; When there
are five voters, the main item returns to e3 three times, and the index drops to 5/3. In
the finite table, p (4,2)=5/16<p (3,2)=1/2 and p (5,2)=1/2 provide clues for n=2,
while the critical exponent gives a strict order when n is sufficiently large.
The second inference is the counting consequence of generating the meta budget. The
inclusion exclusion formula of Theorem 4.1 holds for any closed family, so the full power
set background, chain background, near top equal sign background, and block chain
product background do not need to establish their own generator counts, and they are
all substituted into the same formula. The readings in Tables 4.2 and 4.4 indicate that
the formula is consistent across all small-scale families with n=2, 3, and 4; If n=5 or
above, the enumeration of the entire family will exceed the feasible range, and the
formula will still be calculated as an exact integer without the need for enumeration.
The third inference is the stability of covering the lower bound. The lower bound ceil
(s/h (P)) of Theorem 5.1 holds for any finite set of points; On the general position point
set of the ball cluster, h (P) ≤d, the lower bound is raised to ceil (s/d), and the
construction reaches an equal sign. Theorem 5.2 also provides a common sphere
construction with h (P)=s, which collapses the coverage number to 1, indicating that
ceil (s/d) is not a universal lower bound for all point sets, but a lower bound under the
"general position assumption". The two theorems combine to match the upper bound,
lower bound, and non deletable condition.
6.3
Boundary description and unresolved hard bones
The following six items are the boundaries that this article proves to be uncovered,
listed here to distinguish between "proven main theorem" and "unproven
extrapolation". These entries are not included in the seven main theorems and are not
used as conclusions in this article.
Firstly, the critical constant C {k, s} is only defined as a positive finite integral over [0,
∞) ^ k. This article does not provide an elementary closed form for k ≥3. k=1, At 2
o’clock, C=1 is the exact value; When k=3, the numerical value and closed form of C_
{3,2}=
R
_ {[0, ∞) ^ 3} exp (- (xy+yz+zx)) dxdydz are not within the scope of this
proof. To provide a closed form or numerical high-precision for this integral, another
type of special function analysis is required, which belongs to the category of
independent hard bones.
Secondly, the monotonicity problem of p (k, n) with respect to k has not been solved.
Inference 3.1.1 only provides an asymptotic comparison of the critical exponent: when α
(k_1)<α (k_2), the ratio tends towards infinity; It does not exclude local reversals of p
(k, n) and p (k+1, n) over finite n. The finite table shows that p (3,2)=p (5,2)=1/2>p
(4,2)=5/16, indicating that the probability does not simply increase as k increases; The
complete order relationship for all n is still an open problem.
Thirdly, the classification of extreme value families in the intermediate interval n ≤m
≤2n −2 of the generated meta budget has not been completed. Theorem 4.3 only
deals with the two ends of m ≤n-1 and m ≥2n −2; The extreme value family in the
middle interval presents a hierarchical missing sub cubic structure, and there may be
multiple non isomorphic families competing. The endpoint method in this paper cannot
25
directly provide the standard form. The enumeration in Table 4 only covers endpoints
with n ≤4 and does not constitute classification evidence for intermediate intervals.
Fourthly, blockchain product families are only a small part of fully closed families. the
concept-number distribution shows that when n=4, there are 17640 backgrounds with
concept number 6, and the blockchain product family only covers a part of them; The
counting in Theorem 4.2 is an accurate counting of the fixed standard family H_ λ, not
a classification of all conceptual numerical backgrounds. The general finite and semi
lattice generator count is solved by Theorem 4.1, but the isomorphism classification,
standard form, and embedding number of general families have not yet been solved.
Fifth, the boundary of the completeness and necessity of general location conditions is
not delineated. Theorem 5.2 only proves that removing the d+1-point common sphere
condition will invalidate the lower bound of ceil (s/d); This article does not answer
whether there are weaker conditions that allow for a small number of shared spheres
while maintaining a lower bound between 1 and ceil (s/d). Similarly, the difference
between the symbol weight coverage and the positive weight coverage on non general
position point sets remains unresolved.
Sixth, there is no proof whether the equal sign of coverage under small perturbations
remains. Theorem 5.1 (3) only asserts that the support set remains all points and the
coverage lower bound remains ceil (s/d); It keeps saying that after disturbance,
cov_Sup (Q)=ceil (s/d). In fact, disturbances often disrupt the precise alignment
within the original cluster, and the weight of the center of the sphere that originally
covered the entire cluster at once is generally no longer maximized for all cluster points
simultaneously; The coverage number may be strictly greater than ceil (s/d). The
construction of accurate thresholds and compensation weights for equal sign stability is
an independent problem.
6.4
Recheckability and Data Boundaries
All limited readings are generated by two sets of scripts that rely solely on the Python
standard library: the main script verify_main-py and the independent script
verify_iependent. py. The two scripts do not share key implementations such as
polynomial convolution, closure enumeration, generator count, geometric determinant,
etc; The main script uses rational number fractions for precise operations, while the
independent script uses Boolean truth table M ö bius inversion, row mask closure,
integer base encoded convolution, and another set of rational geometric coordinates.
The cross comparison script compares 35 Condorcet exact scores, combination
enumeration flags, and geometric check flags item by item in two sets of JSON. The
difference is empty, and the total check flag of both parties is true.
File and Reading Scale of Dual-Channel Recalculation
Compare the following items one by one: ’Document or reading, content, scale or value’.
verify_main.py; Main script; Time consumption is 0.597 seconds; All checks are true
verify_independent.py; Independent script; Took 0.110 seconds; All checks are true
readings_main.json; Main script reading; 35 scores, 2 sets of closed family numbers, 6
endpoints, 2 sets of distributions, 8 geometric checks
readings_independent.json; Independent script reading; Independent path same item
reading
cross_check.json; Cross comparison; There are a total of 35 scores; Difference 0; The
overall logo of both parties is true
26
the dual-channel scale list only presents the measured readings and does not consider
script time as proof length. Each finite value in the main text comes from two sets of
readings that are consistent; Every general assertion has a textual deductive proof.
Theorems with a state of Proven do not rely on scripts, while those with a state of
Proven+Measured possess both deductive proof and dual path reading. Finite
enumeration cannot replace general proof: the six endpoints in Table 4 only verify
small-scale readings of Theorem 4.3, and the general conclusion of Theorem 4.3 is given
by the equal sign classification proof in Section 4.3; The three sets of rational points in
the three-dimensional geometric verification list only verify the geometric conditions of
Theorems 5.1 and 5.2, and the construction of any d ≥3 is given by the parameter
space avoidance proof of Lemma 5.1.
The complex calculation, reading ledger, and hash of this article are concentrated in
Appendix I: Table I.1, where each row corresponds to a numbered statement above.
Table I.2 provides the first twelve digits of SHA256 for the two files. Any assertion that
has not been included in the table is not within the scope of recalculation and is not
based on the recalculation result.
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
Lemma 3.1. Lemma 3.1 (Global comparison of kernels) states that F (x)=1 −P (k, r;
x), s=r+1. There exists a constant c>0 that depends only on k and s, such that for all
x ∈[0,1] ^ k, there exists c e2 (x) ≤F (x) ≤e2 (x), where e2 is an s-order elementary
symmetric polynomial.; [ Verified ]; Threshold Kernel Integral and Finite Sum; The
meaning of preservation: The complement function F (x)=1 −P (k, r; x) of the
threshold kernel is globally comparable to the monomial e (s) (x) on the unit cube, and
the comparison constant only depends on k and s/. It is easy to misinterpret global
comparability as being equal point by point or ignoring the degradation when x
approaches the vertex.
Theorem 3.1. Theorem 3.1 (Threshold Kernel Integral, Critical Exponent, and Limit
Constant): Let k ≥1, n ≥2, r=floor ((k-1)/2), s=r+1. Then: (1) The probability of a
fixed candidate becoming a Condorcet winner is p (k, n)=
R
_ [0,1] ^ k P (k, r; x) ^
(n-1) dx. ( ’2’ ) If P (k, r; x) ^ (n-1)=P _ α c_ α x ^ α is a multiple monomial
expansion, where α=(α _1,..., α _k) takes a non negative integer vector, then p (k, n)
=P _ α c_ α/π _ {i=1} ^ {k} (α _i+1), and the sum is a finite sum with each term
being a rational number. ( ’3’ ) The probability of at least one candidate becoming a
Condorcet winner is q (k, n)=n p (k, n). ( ’4’ ) Let e_s (y)=P _ {1 ≤i_1<...<i_s ≤
k} y_ {i_1}... y_ {i_s}, then lim_ {n →∞} n ^ (k/s) p (k, n)=C {k, s}=
R
_ {[0, ∞)
^ k} exp (- e_s (y_1,..., y_k)) dy, and C {k, s} is a positive finite constant. ( ’5’ )
When k=1, p (1, n)=1/n, when k=2, p (2, n)=1/n 2, and C {1,1}=C {2,1}=1.; [
Verified ]; Threshold Kernel Integral and Finite Sum; The meaning of preservation: The
27
threshold kernel integral, finite rational sum, and q (k, n)=n p (k, n) all hold true, and
when n →∞, n ^ (k/s) p (k, n) tends towards a positive finite limit constant C {k, s}/,
which can be easily misread as: treating the limit constant as an exponential scale that
can be directly read by elementary integrals, or ignoring s=floor ((k −1)/2)+1.
Inference 3.1.1. Inference 3.1.1 (Comparison of critical indices) is denoted as α (k)=
k/(floor ((k-1)/2)+1). Then α (1)=1, α (2)=2, α (3)=3/2, α (4)=2, α (5)=5/3, and α
(6)=2. If α (k_1)<α (k_2), then p (k_1, n)/p (k_2, n) →∞. Specifically, p (3,n)/p
(4,n) →∞and p (5,n)/p (4,n) →∞; Therefore, for sufficiently large n, p (3, n)>p (4, n)
and p (5, n)>p (4, n).; [ Verified ]; Threshold Kernel Integral and Finite Sum; The
meaning of preservation: The critical index α (k)=k/(floor ((k-1)/2)+1) strictly
determines the divergence order of the ratio of probabilities of different numbers of
voters. The smaller the α, the slower the decay/is easily misunderstood as: reading the
order of α in reverse, or assuming that the α of all odd numbered voters is the same.
Theorem 3.2. Theorem 3.2 (Strictly Monotonic, Strictly Logarithmically Convex, and
Endpoint Closed) states that for any k ≥1 and n ≥2: (1) p (k, n+1)<p (k, n), i.e. p
(k, n) strictly decreases with respect to n. ( ’2’ ) There is a strict logarithmic convex
inequality p (k, n) ^ 2<p (k, n-1) p (k, n+1) for n ≥3. ( ’3’ ) When k is odd, p (k, 2)=
1/2; When k is even, p (k, 2)<1/2; Specifically, p (2,2)=1/4 and p (4,2)=5/16. ( ’4’ )
For all n ≥2, p (1, n)=1/n and p (2, n)=1/n 2 exist.; [ Verified ]; Strict monotonicity,
strict logarithmic convexity, and endpoint closure; The meaning of preservation: p (k,
n) is strictly decreasing with respect to n and strictly logarithmically convex. The two
candidate endpoints are given by parity as 1/2 or the central binomial closed form,
which can be easily misinterpreted as: treating strict monotonicity and logarithmically
convex as obvious n-order decay, ignoring the central binomial term when the two
candidate endpoints are even.
Theorem 4.1. Theorem 4.1 (Fixed and Closed Family Generative Element Count):
Let H ⊆2 ^ X contain an empty set, be finite and closed, | H |=C, | J (H) |=j. For any
m ≥0, the number of ordered m tuples (U_1,..., U_m) ∈H ^ m whose union closure is
exactly equal to H is: N(H,m)=P_{i=0}^{j}(−1)^i C(j,i)(C−i)^m. Specifically, H can
be generated from j elements and cannot be generated with less than j elements; When
m=j, N(H,j)=j!. ; [ Verified ]; Fixed and closed family generator count; The meaning of
saving: Given a closed family H and its j join irreducible elements, the number of
ordered m-tuples that generate H is P (-1) ^ i C (j, i) (C-i) ^ m/, which is easily
misinterpreted as estimating the number of generating element groups only based on C
^ m, ignoring the inclusion and exclusion terms that do not generate all H.
Theorem 4.2. Theorem 4.2 (Background Count of Blockchain Product Family): Let
λ=(a_1,..., a_r) be a positive integer partition of n, and m_s be the number of parts
equal to s in the partition, C(λ)=Q_{i=1}^{r}(a_i+1). On the fixed label object set
X: (1) The different numbers of the block chain product family H_ λ are M (λ)=n! /Q
_ {s ≥1} m_s!. ( ’2’ ) Fix a H_ λ as the exact zero set family with m columns of
background numbers N_ λ (m)=P _ {i=0} ^ {n} (-1) ^ i C (n, i) (C (λ) - i) ^ m. (
’3’ ) The total number of n × m backgrounds with a certain H_ λ as the exact zero set
family is M (λ) N_ λ (m).; [ Verified ]; Blockchain product family and embedding
counting; The meaning of saving: The number of blockchain product family H_ λ on a
fixed object set is n!/Q m_s! The background number of m columns with H_ λ as the
exact zero set family has an explicit product closed form, which can be easily
misinterpreted as treating the split block chain family as an arbitrary lattice or omitting
some duplicate blocks for weight removal.
28
Theorem 4.3. Theorem 4.3 (Generating the extremum at both ends of the meta
budget and the equal sign standard form) assumes that X has n ≥2 elements, H ⊆2 ^
X is a true and closed family, and is generated from at most m sets. ( ’1’ ) If m ≤n-1,
then | H | ≤2 ^ m. The equal sign holds if and only if there are m generators G1,...,
G_m, each with a private element psui ∈G_i −∪_ {j̸ = i} G_j; At this point, the
mapping S 7→∪_ {i ∈S} G_i is bijective from 2 ^ [m] to H, which is isomorphic to the
Boolean lattice Bm as a union lattice. ( ’2’ ) If m ≥2n −2, then | H | ≤2 ^ n −1.
The equal sign holds if and only if there exists x ∈X such that H=2 ^ X −{{x}}. This
family has exactly 2n −2 join irreducible elements: n −1 single point set {u} (u̸ = x)
and n −1 binary set {x, u} (u̸ = x); Therefore, the minimum number of generated
elements is 2n −2, and it can be achieved when m ≥2n −2.; [ Verified ]; Generate
extreme values and equal sign standard forms at both ends of the meta budget; The
meaning of saving: When n ≥2, the extremum of the true closed family at both ends of
the generated meta budget and the standard form of the equal sign are completely
determined. The equal sign family at the low budget end has a unique structure/can be
easily misunderstood as: treating the lower bound of the generated meta budget as the
upper bound of the cardinality, or assuming that the equal sign family is not unique
under re labeling.
Theorem 5.1. Theorem 5.1 (Superplane Capacity, Diagonal Invariance, and Open
Neighborhood Support Stability) Let P ⊂R ^ d be s distinct points, and h (P)=max {|
P ∩H |: H is the affine hyperplane of R ^ d}. ( ’1’ ) The maximum point set of any
non-zero weight w ∈R ^ d is contained in an affine hyperplane, so any weight family
that covers all points requires at least ceil (s/h (P)) weights; This lower bound holds for
both positive weight and arbitrary sign weight simultaneously. ( ’2’ ) If T (p)=a+Dr,
where a ∈R ^ d, D=diag (c_1,..., c_d), and each c_i>0, then Par(T(P))=T(Par(P)),
Supp(T(P))=T(Supp(P)), And both the positive weight coverage and the arbitrary
symbol weight coverage are the same as P. ( ’3’ ) There exists a P with the following
properties: | P |=s; For each psui ∈P, there exists a strict positive weight w_i that
makes psui the unique maximization point of w_i on P; No d+1 points are located on
the same affine hyperplane; Par(P)=Supp(P)=P; cov_sup(P)=ceil(s/d). For such P,
there exists ϵ>0, so that any point set Q={q_1,..., q_2} that satisfies | q_i −pui |<ϵ
still satisfies Par (Q)=Supp (Q)=Q, and cov_stup (Q) and cov_stgn (Q) are both not
less than ceil (s/d).; [ Verified ]; Lower bound of hyperplane capacity and positive
diagonal affine invariance; The meaning of preservation: The hyperplane capacity h (P)
provides a consistent coverage lower bound, and the diagonal transformation preserves
the capacity and support structure. In general, the positive support coverage is stable
within the open neighborhood, which can be easily misunderstood as treating the
capacity lower bound as the total achievable or ignoring disturbances that may allow
non support points to enter the boundary.
Lemma 5.1. Lemma 5.1 (Cluster like General Position Construction) states that for
any d ≥3 and any s ≥1, k=ceil (s/d). There are k spherical centers q_1,..., q_k with
radius ρ=1 in R ^ (d-1), and s distinct points X={x_1,..., x_s} ⊂R ^ (d-1), satisfying:
(1) Each cluster Cj=X ∩S (q_j, 1) is non empty, | Cj | ≤d, and the first k-1 cluster is
d in size, and the last cluster is s −d (k-1) ∈{1,..., d}; (2) For j̸ = l and x ∈C_l, | x −
q_j |>1; (3) All coordinates of q_j and X are positive; (4) Any d points in X are not
located on the same hyperplane, and any d+1 points are not located on the same
sphere.; [ Verified ]; Clustered general position lemma; The meaning of saving: There
are k=ceil (s/d) spheres and s points, so that each cluster is not empty and does not
29
exceed d, and satisfies the general position condition across clusters/easily misread as:
treating sphere parameters as freely selectable, ignoring the recursive avoidance
condition required to ensure non-zero determinant.
Theorem 5.2. Theorem 5.2 (spherical collapse) states that for any d ≥3 and any s ≥
d+1, there are s distinct points P ⊂R ^ d such that Par (P)=Supp (P)=P, and a strict
positive weight simultaneously maximizes all s points, thus cov_stup (P)=1. All points
in this construction are located in the same affine hyperplane, so h (P)=s, and the lower
bound of capacity is only given as ceil (s/s)=1; This indicates that the lower bound of
ceil (s/d) depends on the general positional condition h (P) ≤d and cannot be
separated from this condition statement.; [ Verified ]; The necessity of common ball
collapse and general positional conditions; The meaning of saving: Any d ≥3 and s ≥
d+1 have a set of common spherical points such that Par=Supp=P, and a strict
positive weight simultaneously maximizes all points. Therefore, cov_stup=1 and the
lower bound of capacity is only given ceil (s/s)=1, which is not tight/easy to be
misunderstood as: treating the collapse of the common sphere as a high-dimensional
coverage number generally 1, ignoring the construction of a common hyperplane for all
points leads to h (P)=s.
Table 6: Consistency Check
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
Table 7: Proof Blocks and Logical Rows
Proof block
Logical lines
Review conclusion
Lemma 3.1 (Global comparison of kernels)
9
Pass; consistent with statement and ledger
Theorem 3.1 (Threshold kernel integral, critical
exponent, and limit constant)
29
Pass; consistent with statement and ledger
Inference 3.1.1 (Comparison of critical indices)
2
Pass; consistent with statement and ledger
Theorem 3.2 (Strict monotonicity, strict logarithmic
convexity, and endpoint closed form)
15
Pass; consistent with statement and ledger
Theorem 4.1 (Fixed and closed family generative element
count)
17
Pass; consistent with statement and ledger
Theorem 4.2 (Background count of block-chain product
family)
17
Pass; consistent with statement and ledger
Theorem 4.3 (Extremal generation at both ends of the
meta budget and equality standard form)
27
Pass; consistent with statement and ledger
Theorem 5.1 (Hyperplane capacity, diagonal invariance,
and open-neighborhood support stability)
14
Pass; consistent with statement and ledger
Lemma 5.1 (Cluster-like general position construction)
19
Pass; consistent with statement and ledger
Theorem 5.2 (Cospherical collapse)
11
Pass; consistent with statement and ledger
the ledger consists of 10 rows: each row corresponds to a numbered statement in the
main text. The six checks in Table 6 provide criteria, actual readings, and pass rates for
30
each item; Table 7 shows the number of logical lines and review conclusions for each
proof block in the main text. The complete hash of the accompanying copy can be
found in Appendix I, Table I.2.
Falsification and correction records
Each line of this record is arranged in three categories: original idea, falsification
method, and assetization direction. Only register ideas that have been actually
overturned or narrowed down; The established conclusions are not included in this list.
None.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger
https://github.com/cangzeng/falsification-ledger and
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] Marquis de Condorcet. Essai sur l’application de l’analyse à la probabilité des
décisions rendues à la pluralité des voix[M]. Paris: Imprimerie Royale, 1785.
[2] Jean-Charles de Borda. Mémoire sur les élections au scrutin[M]. Histoire de
l’Académie Royale des Sciences, 1781.
[3] Kenneth J. Arrow. Social Choice and Individual Values[M]. New York: Wiley, 1951.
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
31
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
[18] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger G: Threshold
Kernels, Concept Gaps, Chain Spectra, and High-Dimensional Covering.” Zenodo.
https://doi.org/10.5281/zenodo.25644708
Appendix A. Dual Channel Computation Architecture, File
Hashing, and Cross Comparison
A. Division of labor between main script and independent script
The main script verify_main.by only relies on the Python standard libraries fractions,
itertools, json, math, hashlib, and time. Its calculation is divided into five parts. The
first block is the threshold kernel and exact probability: first enumerate the set S ⊆[k]
to construct an exponential vector dictionary for P (k, r; x), then repeat the dictionary
convolution to obtain P ^ (n-1), and finally divide the coefficients of each exponential
vector α by π (α _i+1) and sum them with a fraction. The second block is a complete
enumeration of preference profiles: for k=3, n=3 and k=4, n=3, as well as k=4, n=4,
and n=4, traverse all (n!) ^ k strict preference profiles, and determine whether a fixed
candidate wins and whether there is a winner based on strict majority. The third block
is the enumeration of closed families: calculate the zero set closure family for all 2 ^ (n
32
2) n × n Boolean backgrounds of n=2 and n=3, and check that the count of all m
elements generated by each family for m=1 and 2 is consistent with the formula in
Theorem 4.1; Also, for each background with n=3 and 4, calculate the distribution of
concept numbers. The fourth block is to generate meta budget endpoint enumeration:
use combinations_with-replacement to traverse all m meta combinations of the six
endpoints with n ≤4, calculate and close them, and record the maximum number of
concepts and the number of families that reach the maximum value; Simultaneously
calculate the block chain products M (λ), C (λ), N_ λ (n), and the total number of n=
2, 3, and 4 using the splitting formula. The fifth block is geometric verification: using
Fraction to accurately construct three-dimensional six point base cases, one thousandth
perturbation cases, and five point spherical cases, calculate 15 four point affine
determinants, and check that each point is uniquely maximized by an exclusive positive
weight.
The independent script verifiy_independent. py uses different representations and
implementations. On the polynomial integration side, it takes the value of P at the
Boolean lattice point of {0,1} ^ k, uses the subset M ö bius to invert and restore the
monomial coefficient dictionary, encodes the exponential vector into integers based on
the base n, convolves the coefficients with integers, and finally takes the number of the
base n bit by bit to calculate the denominator. On the closure side, it represents the
zero set of each background column as a row bit mask, generates and closes it iteratively
using bits or, and separates it from the main script by storing it as a collection frozen
set. On the generation side, it independently implements exclusion formulas and
splitting counts, and adopts another set of enumeration order. On the geometric side, it
uses another set of rational points and signed weight scans to independently check for
no four points being coplanar, point by point exclusive positive weight maximization,
shared sphere five point single weight coverage, and each weight covering up to three
points. Neither script uses numpy, sympy, scipy, nor floating-point approximations.
A. 2 File List and Hash
Complex Files, Sizes, and SHA-256 Prefixes
Documents; Byte count; SHA-256 first 16 bits
verify_main.py; 10064; d6734262be5cc922
verify_independent.py; 6375; f65a9caa091b328a
readings_main.json; 3533; 609121dd3f0af0b2
readings_independent.json; 1407; 583635bc03a568c6
cross_check.py; 525; fb5ff1061536e252
cross_check.json; 109; 336668a8d1030408
verify_main_stdout.txt; 1030; 45afea432f9abece
verify_main_stderr.txt; 0; e3b0c44298fc1c14
verify_independent_stdout.txt; 355; c5395b4cd9abaa64
verify_independent_stderr.txt; 0; e3b0c44298fc1c14
The hash of the complex-file list takes the first 16 hexadecimal characters of the
complete SHA-256; Two STDerr files are empty, with hashes of e3b0c44298fc1c14,
consistent with the prefix of the empty files. The main script actually took 0.597
seconds, and the standalone script actually took 0.110 seconds, both of which were
completed by single threading on a regular personal computer. The file size only records
the number of bytes when the disk is dropped, and the text references the reading itself.
33
A. 3 Cross Comparison Caliber
Cross_check. py reads two copies of JSON and compares 35 Condorcet exact score
strings (k=1 to 5, n=2 to 8) item by item, and compares the consistency between the
total check flag of both sides and the background distribution of n=3.
Appendix B. Seven Main Theorems Prove and Verify One by
One
the proof-chain weak-point list lists the key proof steps, possible weak points, and
corresponding solutions for each main theorem item by item. This table is for reference
only and does not provide duplicate proof of the entire text.
Proof Chain and Weak Points of the Seven Main Theorems
Theorem. Key steps; Possible weak points; Main text handling and status
3.1. Conditional integration; The finite sum of multiple linear expansions; Lemma 3.1
provides a global comparison between F and e-s; Scale transformation and control
convergence limit; Is the disappearance order near the origin correct; Is the outer tail of
the cube integrable; Is the limit constant positively finite; Lemma 3.1: P x ≤1/2 and
the remaining compact sets are divided into two sections; Sorting variable substitution
provides integrable control; The positivity is strictly positive by the integrand function;
Proved
3.2. p=E[f(X)^(n−1)]; F<1 is almost always strictly monotonic; Cauchy Schwarz gives
logarithmic convexity; N=2 symmetry gives p (k, 2); Is the set with f=1 being tested
correctly; Is the equal sign reachable; Is there a positive probability for even k tie
tickets; F=1 is a finite number of coordinate subspaces with zero measure; The equal
sign requires constant f almost everywhere, which contradicts the non degenerate nature
of f; The probability of even k tie tickets is positive; Proved+Measured
4.1. Necessity: J is a join irreducible element that must appear in the generator;
Sufficiency: Each element is a union of join irreducible elements; Include exclusion;
Whether to handle empty sets and duplicate tuples; J=0 situation; In the case of m=0;
Empty sets do not enter J; repetition does not affect inclusion exclusion; When j=0, the
formula is C ^ m; M=0 stipulates that 0 ^ 0=1, and the formula is given as δ _ {j, 0};
Proved
4.2. The top of the block is a join irreducible element, and the block partition and each
block chain are uniquely restored by H; Wait for the large and small pieces to be
exchanged with Ms! Repetition; Fixed Family Theorem 4.1; Is it possible for different
splits to be isomorphic to the same family; Are there any duplicates outside of the same
size and size; Is the fixed family j indeed n; The block size of multiple sets and block
partitioning are recovered by the maximum join irreducible element; Only equal size
block replacement is available; The total number of non empty layers in each chain is P
a_i=n; Proved+Measured
4.3. H; ≤2 ^ m is bijective with private elements; The absence set of true and closed
families is unique and can only be 1 in size; Go single point family join - irreducible
meta classification; Does the equal sign require proper when m ≤n-1; Is it possible for
the equal sign family to be empty or otherwise when m ≥2n −2; Is j (H_x) exactly 2n
−2; 2 ^ m ≤2 ^ (n-1)<2 ^ n, therefore prop is automatic; Lack of multiple elements
34
leads to complement and contradiction; Verify the reducibility/irreducibility of a single
point family by class; Proved+Measured
5.1. Maximizing the point set in the hyperplane; The diagonal transformation
maintains Pareto, support, and coverage numbers; Construct ball clusters for Par=
Supp=P and cov_Sup=ceil (s/d); Small disturbances maintain point by point support
with h (Q) ≤d; Does the co planar/co spherical avoidance of point d+1 hold for
general d; Does the remainder cluster break the equal sign; Should the equal sign under
small perturbations be retained; Lemma 5.1 uses finite proper in SO (d-1) ^ k to
analyze subset avoidance; The remainder cluster remains the same as the sphere; Only
proving support and lower bounds, not proving equal stability; Proved+Measured
5.2. Take point s on sphere S (q, 1) and elevate it; Each point is uniquely supported by
(2x_i, 1); W_0=(2q, 1) Take the same value at all points; All points are on the same
hyperplane; Whether the coordinates of each point are correct or not; Can different
points be taken when s is arbitrarily large; How does the lower bound change after the
general location condition is deleted; When d ≥3, there are infinitely many spheres;
Q=(3,..., 3) makes the coordinates positive; H (P)=s degrades the lower bound of
capacity to 1; Proved+Measured
The "State" column in the proof-chain weak-point list is consistent with the titles of the
theorems in the main text. Among the seven theorems, one is Proved, which is
Theorem 3.1, and six are Proved+Measured; There are no Measured items that rely
solely on scripts, and there are no jumps that rely on unstated lemmas. Lemma 3.1 and
Lemma 5.1 both have independent proofs and do not contain cyclic dependencies.
Appendix C. Symbol Caliber
Table C.1 lists the symbols repeatedly used in the main text. Symbols only maintain
fixed meanings within the same section; Cross section duplication is limited by context.
Table C.1: Main Symbols and Their Meanings
Symbol
Meaning
Caliber and location
k, n
Number of voters, number of candidates
Section 3
r, s
r = ⌊(k −1)/2⌋, s = r + 1
Section 3
P(k, r; x)
Threshold kernel: probability that a fixed candidate defeats a
single opponent given score vector x
Sections 2 and 3
p(k, n)
Probability that a fixed candidate is the Condorcet winner
Section 3
q(k, n)
Probability that at least one candidate is a Condorcet winner,
q = np
Sections 2 and 3
es
s-order elementary symmetric polynomial
Section 3
Ck,s
Critical limit constant
R
[0,∞)k exp(−es(y)) dy
Section 3
α(k)
Critical index k/s
Section 3
X, H
Finite object set and union-closed family
Sections 2 and 4
C, j
C = |H| and j = |J(H)|: family size and number of
join-irreducibles
Section 4
J(H)
Non-zero join-irreducible elements of H
Sections 2 and 4
N(H, m)
Number of ordered m-tuples generating H
Section 4
λ, ms, C(λ)
Partition, number of parts equal to s, and C(λ) = Q
i(ai + 1)
Section 4
M(λ), Nλ(m)
Number of block-chain product families; tuples generated by a
fixed family
Section 4
P, Par(P), Supp(P)
Point set, Pareto-optimal point set, positive-weight support set
Section 5
h(P)
Maximum number of points of P on an affine hyperplane
Section 5
covsup, covsgn
Positive-weight coverage; arbitrary signed-weight coverage
Section 5
C
Parabolic constant C > 1 + max xi; distinct from concept
number by section
Sections 2 and 5
35
In Table C.1, C has two meanings: Section 4 represents the concept number | H |, and
Section 5 represents the parabolic lift constant. When appearing simultaneously in the
main text, it should be written as | H | or C (λ) with subscript. Section 5 should use C
separately and be adjacent to the "parabolic" constraint. P represents the function P
(k, r; x) in the threshold kernel and the point set in geometry; The 5th node set uses
uppercase P, the boosting mapping uses lowercase p (x), and the threshold kernel
always includes parameters (k, r; x). Such duplicate names do not enter the same
formula and do not cause ambiguity.
Appendix D. Condorcet Precision Table, Monotonic and
Logarithmic Convex Verification
Table D.1 provides all 35 exact scores for k=1 to 5 and n=2 to 8. Column k=1 is 1/n,
column k=2 is 1/n 2, and columns k=3, 4, and 5 are the same as Table 1 in the main
text. Each score in the table is the simplest score.
Table D.1: Fixed-Candidate Winning Probabilities p(k, n) for k = 1 to 5 and n = 2 to 8
n
k = 1
k = 2
k = 3
k = 4
k = 5
2
1/2
1/4
1/2
5/16
1/2
3
1/3
1/9
17/54
4/27
67/216
4
1/4
1/16
2/9
197/2304
31/144
5
1/5
1/25
21/125
1107/20000
32019/200000
6
1/6
1/36
359/2700
1043/27000
269513/2160000
7
1/7
1/49
33569/308700
15359/540225
608721061/6050520000
8
1/8
1/64
67/735
91745/4214784
767419/9219840
the Condorcet property verification list presents the item by item results of
monotonicity, logarithmic convexity, and complete enumeration verification. The main
script checks p (k, n+1)<p (k, n) for each column from k=1 to 5; Test the strict
logarithmic convexity of n=3 to 8 for each column of k=1 to 5; And conduct a full
profile enumeration within a feasible scale. Independent script independently
recalculates the same project.
Condorcet Property Verification
Compare the following items one by one: "Verification items, scope, results".
K=1 closed form p=1/n; N=2 to 8; Each item is true
K=2 closed form p=1/n 2; N=2 to 8; Each item is true
When k is odd, p (k, 2)=1/2; k=1, 3,5; Each item is true
Strictly decreasing; K=1 to 5, n=2 to 7; Each item is true
Strict logarithmic convexity; K=1 to 5, n=3 to 8; Each item is true
Complete enumeration of three voters and three candidates; 216 profiles, with a fixed
winner of 68 and a winner of 204; 4/27 and 17/54; 4/9 and 17/18
Complete enumeration of four voters and three candidates; 1296 profile, with a fixed
winner of 192 and a winner of 576; 4/27 is consistent with 4/9
Complete enumeration of four voters and four candidates; Profile 331776, with a fixed
winner of 28368 and a winner of 113472; 197/2304 is consistent with 197/576
The complete enumeration in the Condorcet property verification list uses strict
majority rule without calling integration formulas or polynomial dictionaries; Its score
is consistent with each item in Table D.1, indicating that the conditional and finite sum
36
paths did not mistake the comparison between opponents for unconditional
independence. The principle to distinguish is: given a score vector x, the comparison
conditions of different opponents are independent, and when x is not given, they are
generally correlated; The integral formula is precisely the use of this conditional
independent structure.
Appendix E. Closed Family Enumeration, Blockchain Splitting,
and Endpoint Readings
E. 1. Full background enumeration and distribution of family numbers
When n=2, there are a total of 16 2 × 2 backgrounds in 2 ^ 4, and there are 7 different
zero set closure families; When n=2, m=1, and m=2, the total count of generated
tuples for each family is consistent with the formula in Theorem 4.1. When n=3, there
are a total of 512 3 × 3 backgrounds and 61 different zero set closure families; When
m=1 and m=2, all family formulas are verified to be true. The distribution of concept
numbers for n=3 is shown in Table E.1; When n=4, the distribution of 2 ^ 16=65536
backgrounds is shown in Table E.2.
Table E.1: Distribution of Concept Numbers for All 3 × 3 Backgrounds
Concept number C
1
2
3
4
5
6
8
Background number
1
49
144
198
78
36
6
Table E.2: Distribution of Concept Numbers for All 4 × 4 Backgrounds
Concept number
C
1
2
3
4
5
6
7
8
9
10
12
16
Background
number
1
225
2500
9650
15864
17640
8784
6936
2304
1320
288
24
The rows of Table E.1 and Table E.2 are as follows: Table E.1 has 512 and Table E.2
has 65536, both equal to 2 ^ (n 2). There are 36 3 × 3 backgrounds with concept
number 6 in the distribution, which is exactly equal to the total number of block chain
product families with λ=(2,1) in Theorem 4.2; There are 6 3 × 3 backgrounds with
concept number 8, which is exactly equal to the total number of blockchain product
families with λ=(1,1,1). At 4 × 4, there are 288 backgrounds for concept number 12
and 24 backgrounds for concept number 16, which are consistent with 288 for λ=(2,1,1)
and 24 for λ=(1,1,1,1), respectively. The remaining concept numbers also include non
block chain product structures, so Tables E.1 and E.2 are only used to verify the
corresponding standard families and are not considered as the sole source of block chain
product families.
E. 2 blockchain splits and endpoint enumeration
Table E.3 summarizes the readings of all blockchain splits for n=2, 3, and 4; Table E.4
summarizes the full enumeration readings of the six endpoints at both ends of the
generated meta budget.
37
Table E.3: Summary of Block-Chain Splitting Counts
n
Split λ
M(λ)
C(λ)
Nλ(n)
Total
2
2
2
3
2
4
2
1 + 1
1
4
2
2
3
3
6
4
6
36
3
2 + 1
6
6
6
36
3
1 + 1 + 1
1
8
6
6
4
4
24
5
24
576
4
3 + 1
24
8
24
576
4
2 + 2
12
9
24
288
4
2 + 1 + 1
12
12
24
288
4
1 + 1 + 1 + 1
1
16
24
24
Table E.4: Full Enumeration of Generator-Budget Endpoint Generation
n
m
Combinations
Max concepts
Formula value
Max families
2
2
15
3
22 −1 = 3
2
2
3
35
3
3
2
3
2
36
4
22 = 4
9
3
4
330
7
23 −1 = 7
3
4
3
816
8
23 = 8
26
4
6
54264
15
24 −1 = 15
4
The "total number of generator combinations" in Table E.4 is the number of
combinations C (2 ^ n+m −1, m) that can be repeated from all 2 ^ n subsets of the
n-element set; For example, when n=4 and m=6, C (16+6-1,6)=54264. Each
combination is enclosed and calculated iteratively until stable; Max is the maximum
number of concepts in a true closed family after removing the complete power set 2 ^
X; The number of families that reach the maximum value is exactly n for the three rows
of m ≥2n −2, which is consistent with Theorem 4.3 (2) for removing single point
families. For the three rows of m ≤n −1, which are 2, 9, and 26, it is consistent with
the number of different labels implemented for generating half grids with free m.
Appendix F. Geometric Coordinates and Determinant
Verification
F. 1. Three dimensional base example and disturbance example
The base example is C=10 ^ 9, and the parabolic surface p (x, y)=(x, y, C-x 2 - y 2).
The centers of the two clusters are (10, 10) and (100, 130), with a radius of 5; The first
cluster is offset by (5,0), (4,3), and (3,4), while the second cluster is offset by (0,5), (-3,
4), and (-4,3). The coordinates and exclusive positive weights (2x, 2y, 1) of the six
points in R ^ 3 are shown in Table F.1.
38
Table F.1: Six-Point Coordinates and Exclusive Weights for the Three-Dimensional Base Ex-
ample
Point
x
y
z = C −x2 −y2
Weight w = (2x, 2y, 1)
1
15
10
999999675
(30, 20, 1)
2
14
13
999999635
(28, 26, 1)
3
13
14
999999635
(26, 28, 1)
4
100
135
999971775
(200, 270, 1)
5
97
134
999972635
(194, 268, 1)
6
96
133
999973095
(192, 266, 1)
The perturbation example adds a rational offset of ϵ=1/1000 to the six points in Table
F.1: point 1 adds (ϵ, 0,0), point 2 adds (- ϵ, ϵ, 0), point 3 adds (0, - ϵ, ϵ), point 4 adds
(ϵ, 0, - ϵ), point 5 adds (0, ϵ, 0), and point 6 adds (- ϵ, 0, ϵ). After the offset, the
exclusive right w_i=(2x_i, 2y_i, 1) is still taken. The main script uses Fraction to
determine that w_i · q_i is strictly greater than w_i · q_j for all j̸ = i; Simultaneously
calculate all 15 four point affine determinants (the first column of a 4x4 matrix is 1, and
the remaining three columns are point coordinates), all non-zero. This indicates that
after disturbance, there are no four points coplanar and each point is still strictly
supported by positive weights.
F. 2. Five point ball sharing example
The common sphere example still takes five points on p (x, y)=(x, y, C-x 2 - y 2), whose
(x, y) coordinates are (15,10), (10,15), (7,14), (6,13), and (7,6) on a circle (x-10) 2+
(y-10) 2=25. The inner product of the five point coordinates and weight w_0=(20,20,1)
is shown in Table F.2.
Table F.2: Coordinates and Common Weights for the Five-Point Cospherical Example
Point
x
y
z
W0 inner product
1
15
10
999999675
1000000175
2
10
15
999999675
1000000175
3
7
14
999999755
1000000175
4
6
13
999999795
1000000175
5
7
6
999999915
1000000175
The five points are all on a circle with a center (10,10) and a radius of 5, so w_0=(2 ·
10, 2 · 10, 1) takes the same inner product 1000000175 for the five points after elevation.
Each point is uniquely maximized by itself (2x_i, 2y_i, 1); The main script checks point
by point to ensure that the maximum point set is a single point. All five points lie on
the affine hyperplane 20x+20y+z=1000000175 of R ^ 3, therefore h (P)=5; If the lower
bound is predicted as ceil (s/d)=ceil (5/3)=2, then the actual cov_stup is 1, indicating
that the lower bound becomes invalid after the general position condition is removed.
F. Summary of 3 verification items
the eight geometric verification items lists all eight items and readings of the main
script geometri_checks.
Eight Geometric Verification Items
39
Compare the following items one by one: "Verification key, meaning, reading".
base_no4coplanar; Basic example six points without four points coplanar; true
perturbed_no4coplanar; Disturbance example six points without four points coplanar;
true
individual_support_base; Each point in the basic example is maximized by exclusive
positive rights; true
individual_support_perturbed; Each point of disturbance is uniquely maximized by
exclusive positive weights; true
perturbed_hits_at_most3; Disturbance examples can have up to 3 points per weight;
true
cospherical_all_equal; The inner product of the five point shared ball example w_0 is
equal; true
cospherical_one_weight_covers5; Maximize all five points of w_0; true
cospherical_all_supported; Each of the five points is supported by exclusive authority;
true
These eight terms correspond to the support stability and non coplanar persistence of
Theorem 5.1 (3), as well as the single weight coverage and all point support of Theorem
5.2. The independent script repeats these assertions with another set of rational
coordinates, and the results are consistent.
Appendix G. Failure Records and Version Keys
This appendix records the four failures that occurred during the registration certificate
and machine inspection process using version key TGJ-20261224, along with the reasons
for the failures and their corresponding handling results. Registration failure is not for
decoration, but to leave a verifiable troubleshooting trajectory: each failure corresponds
to a specific script output or algebraic check, and after disposal, it is jointly reviewed by
two sets of scripts and the main text proof.
G. 1 V1: Failed set factor misplacement in threshold kernel expansion
When initially constructing the exponential vector dictionary of P (k, r; x), the term
"exactly j voters rank their opponents above a" was written as Q _ {i ∈S} x_i, and
the contribution of the complement factor Q _ {i S} (1 −x_i) was omitted, which is
equivalent to mistakenly taking the constant 1 in S. This error causes P to exceed 1 in
multiple places on the cube, resulting in p (k, n) values greater than 1, and the strict
decrement check fails. The positioning method is to directly compare the enumeration
value of P with the threshold kernel definition at x=(1,..., 1): according to the
definition, when there are at most r failures, P should be equal to 0 (when r<k), but the
error dictionary gives a positive number. Disposal: Unfold the complement factor in the
exponential vector dictionary using the terms 1 and - x_i of (1-x_i), record the
combination of taking x inside S and taking 1 or - x outside S for each S, and then
perform dictionary convolution. After disposal, all P values from k=1 to 5 and n=2 to 8
fall within [0,1], and decreasing, logarithmically convex, and 35 item scores all pass,
consistent with the independent script’s M ö bius path item by item.
40
G. 2 V2: Two candidate tie votes are only valid for odd numbered voters
Initially, ’p (k, 2)=1/2’ was used as a check term for all k, but failed at k=2 and k=4
after running. The reason is that when n=2, there are only two candidates, and even
numbers k allow for a tie vote profile where exactly half of the voters support each
candidate; When tied, there is no strict majority winner, so p (k, 2)<1/2. The specific
readings p (2,2)=1/4 and p (4,2)=5/16 are both strictly less than 1/2. Disposal: Limit
the scope of identity checking to odd numbers k=1,3,5, and set a strict inequality check
for "p (k, 2)<1/2 when even numbers k"; Using k=2 closed form 1/n 2 and k=4 finite
and independent rechecks. After disposal, both checks were true. This failure also
indicates that the premise of "symmetry given to 1/2" must be accompanied by "zero
probability of tie" and cannot be omitted.
G. 3 V3: The equal sign of coverage under small disturbances is not an open
condition
The initial plan was to write the stability of Theorem 5.1 (3) as’ any sufficiently small
disturbance still maintains cov_Sup=ceil (s/d) ’. The geometric check negates the
assertion that a spherical weight w_j=(2q_j, 1) in the original construction precisely
causes d points within the cluster to take the same maximum value; After making small
perturbations to a point, the inner product of these d points is generally no longer
equal, and the original weight can only maximize one or some of the points at most. If
it is still required to cover a maximum of d points per weight, then re grouping the
perturbed s points for coverage usually requires more weights; For example, if there are
three points in each of the two clusters of six points in three dimensions, after
disturbance, the original center weights of the two spheres no longer cover all three
points in their respective clusters at the same time, and the equal sign is lost.
Disposition: Limit the stability conclusion of Theorem 5.1 (3) to two certain properties:
each point is still uniquely maximized by the original exclusive positive weight, so Par
(Q)=Supp (Q)=Q; All (d+1) order affine determinants are still non-zero, so h (Q) ≤d,
and the capacity lower bound is still given to cov_ sup (Q), cov_ sgn (Q) ≥ceil (s/d).
The main text clearly states that ’whether the equal sign remains under small
perturbations is not within the assertion of this theorem’, and does not consider the
equal sign as a stable conclusion.
G. 4 V4: Two clusters using the same offset result in four points being
concentric
When constructing a three-dimensional stability example, initially set the same three
offsets (5,0), (4,3), and (3,4) for each center of the two spheres. Upon inspection, it was
found that two clusters of corresponding points, along with one point from another
cluster, exhibit a four point common circle: two points come from different translations
with the same relative offset, and the circumferential angle condition makes the four
points common circles; After parabolic elevation, these four points are coplanar, and the
four point affine determinant is zero, breaking the condition of no four point coplanarity.
Disposal: Use different offset sets (0,5), (-3,4), and (-4,3) for the second cluster, so that
the relative directions of the two clusters are no longer repeated; Recalculating all 15
four point affine determinants is non-zero, and the point by point exclusive positive
weight unique maximization still holds. This failure indicates that the general position
cannot be obtained by copying the same local cluster template, and the relative
41
directions of different clusters must be in the general position; The point by point
avoidance proof of Lemma 5.1 elevates this experience to the construction of any d, s.
Table G.1: Record of Four Failed Versions
Version key
No.
Failure phenomenon
Disposal result
TGJ-20261224
V1
Missing complement factor; P
exceeds 1; decreasing fails
Expand complement factor into 1 and −x; all checks pass
TGJ-20261224
V2
Even k gives a tie of k −2
candidates; p(k, 2) = 1/2 fails
Restrict identity to odd k; even k is strictly below 1/2
TGJ-20261224
V3
Perturbation breaks cluster
parallelism; coverage equality
fails
Claim changed to support and lower-bound stability, not
equality
TGJ-20261224
V4
Same offset gives four
concyclic points; lifted points
coplanar
Second cluster uses a different offset; 15 determinants
nonzero
The four disposals in Table G.1 are all implemented in the main text: V1 corresponds
to the dictionary expansion in Section 3.4; V2 corresponds to Theorem 3.2 (III) and the
Condorcet property verification list; V3 corresponds to the last sentence of Theorem 5.1
(3) and the end of Section 5.3; V4 corresponds to the two cluster offset explanations in
the three-dimensional geometric verification list and the general rotation avoidance in
Lemma 5.1. The script input, output, and JSON reading of the four records are saved
in the build directory and can be verified by the hash in the complex-file list. If any
rerun after the version key produces different readings, the full file hash and JSON
difference should be used for positioning, and no verbal description should be used to
overwrite existing records.
Appendix H. Key Algebra Unfolding and Supplementary
Verification
H. Explicit expansion of the background count of a full power set
According to (4.1), the exact number of tuples generated by a full power set background
with n objects and m columns is B (n, m)=P _ {i=0} ^ n (-1) ^ i C (n, i) (2 ^ n −i)
^ m. Small scale expansion
B(2,m)=4^m−2·3^m+2^m,
B(3,m)=8^m−3·7^m+3·6^m−5^m,
B(4,m)=16^m−4·15^m+6·14^m−4·13^m+12^m.
By substituting each item, we can obtain B(3,4)=4096−7203+3888−625=156, B(3,5)=
32768−50421+23328−3125=2550, B(4,5)=1048576−3037500+3226944−1485172+
248832=1680, B(4,6)=16777216−45562500+45177216−19307236+2985984=70680.
These equations only use integer multiplication, addition, and subtraction, and all
intermediate numbers are within the range of 64 bit integers; The main script and
independent script have checked the key cells using different enumeration paths to avoid
mistaking large integer operations for finite enumerations.
H. Expand and verify the product count of 2 chains
For n=4 and λ=(2,2): m2=2, therefore M (λ)=4! /2!=12; C(λ)=(2+1)2=9; N_λ(4)=
P_{i=0}^4(−1)^i C(4,i)(9−i)^4=94−4·84+6·74−4·64+54=6561−16384+14406−5184+
625=24; The total number is 288, which is 12 × 24. For λ=(2,1,1): m1=2, M=12; C=
42
(3)(2)(2)=12; N=124−4·114+6·104−4·94+84=20736−58564+60000−26244+4096=24;
The total number is 288. For λ=(3,1): M=24; C=4·2=8; N=84−4·74+6·64−4·54+44=
4096−9604+7776−2500+256=24; The total number is 576. For λ=(4): M=24; C=5;
N=54−4·44+6·34−4·24+1=625−1024+486−64+1=24; The total number is 576. For λ=
(1,1,1,1): M=1; C=24=16; N=24; The total number is 24. The five element readings are
consistent with each item in Table E.3.
H. Table D.1 Verification of Two Leading Scores
The p (4,4) of four voters and four candidates is 197/2304: The main script is obtained
by convolving the dictionary of P (4,1; x) ^ 3 and integrating each item to obtain 197/
2304; A total of 331776 preference profiles were fully enumerated, with 28368 fixed
candidates winning and 28368/331776 receiving approximately 197/2304; The number
of winners is 4 × 28368=11347213472/331776=197/576. The p (5,4) of five voters and
four candidates is 31/144: the main script is scored by P (5,2; x) ^ 3, resulting in 31/
144 points; Completely enumerating (4!) ^ 5=7962624 profiles is computationally
infeasible, so this lattice is only verified by two algebraic paths (the main script
dictionary convolution and the independent script M ö bius encoding convolution) and
does not require a complete enumeration claim. All lattices with k=5 in Table D.1
belong to the latter category: exact algebraic double path verification without full
profile enumeration. Clearly state this range in the main text to avoid treating
infeasible enumerations as readings already taken.
H. Independent verification criteria for geometric determinants
Taking the first cluster of three points (15,10999999675), (14,13999999635), and (13,
14999999635) and the first point of the second cluster (10013599999971775) as
examples, the four point affine determinant is a fourth-order determinant, with the first
column being 1. The main script uses Fraction to eliminate 15 combinations of four
points one by one; The independent script uses integer elimination and row bit masking
to store coordinates for each line, both of which require non-zero determinants. The
exclusive right verification in Table F.1 does not calculate the floating-point inner
product, but instead converts w_i · puj into an integer: w_i=(2x_i,2y_i,1), p_j=(x_j,
y_j,C−x_j2−y_j2), The inner product is 2x_i x_j+2y_i y_j+C −x_j 2 −y_j 2, all
integers. The common value of 1000000175 for the common sphere example can also be
directly calculated using this integer formula: for example, point (15,10) gives a value of
200000175, which is calculated as 20 · 15+20 · 10+1000000000 −225 −100; Point (7,6)
gives 140+120+100000000 −49 −36=1000000175. Integer verification eliminates the
possibility of floating-point rounding misjudging "approximately equal" as strictly
equal, as well as misjudging "approximately coplanar" as a non-zero determinant.
Appendix I. Duplicate Parts, Readings, and Hashes
The three recalcitrable materials for this article are submitted along with the
manuscript: the recalculation script recheck-QRD.cpy, the reading ledger
readings-QRD.csv, and the reading theorem correspondence in Table I.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
43
number, and readings without a corresponding theorem will not be recorded.
Table I.1: Correspondence between Readings and Theorems
Reading
Value
Theorem
How to read
p(3, n), n = 2–6,
strictly monotonic
1/2 > 17/54 > 2/9 > 21/125 >
359/2700
Theorem 3.2
Integrate threshold kernel; adjacent
differences positive
Total closed families
with empty set,
n = 2, 3, 4
7, 61, 2480
Theorem 4.1
Check closure of all subfamilies;
agree with Moore sequence
Max true-family size by
join-irreducible count j
n = 3: j = 0 →1(1), 1 →2(7),
2 →4(9), 3 →6(6), 4 →7(3); n = 4:
j = 0 →1(1), 1 →2(15), 2 →4(55),
3 →8(26), 4 →12(12), 5 →14(12),
6 →15(4), 7 →14(6)
Theorems 4.1,
4.3
Full enumeration; join-irreducibles
per family; record each j layer
Table I.2: Hashes of Complex Components
File
Content
First 12 hex digits of SHA-256
recheck-QRD.py
Recalculation script for
this paper
ea566647a060
readings-QRD.csv
Reading ledger for this
paper
62cb33e1d537
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table I.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
44
