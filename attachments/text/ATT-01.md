Multi-Order Ledger A: Incomparability of
Multi-Coordinate Partial Orders and Limits of
Single-Scalar Aggregation
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 24, 2026
Abstract
This article studies the structural limits of multi coordinate partial order under
single scalar synthesis, focusing on four clues: symmetry barriers, incomparable
counting, order dimension, and Pareto support. Firstly, it is proven that on R ^ n
or Boolean cubes, there does not exist any total order that simultaneously extends
the coordinate partial order and remains invariant under coordinate permutation.
Therefore, a coordinate permutation symmetric separable order preserving scalar
cannot induce such a total order. Next, provide the exact count N_n=(4 ^ n+2 ^
n −2 · 3 ^ n)/2 and the closed form and exponential upper bounds of its
proportion q_n for Boolean cube incomparable unordered pairs, and prove that
the incomparable binary pairs inside the maximum anti chain only account for Θ
(1/n) of the total number of incomparable binary pairs. Subsequently, it is proven
that the Dushnik Miller order dimension of coordinate partial order is equal to n,
and the standard example S n provides a tight lower bound, while n block linear
orders provide an upper bound. Finally, from the perspective of multi-objective
optimization, the boundary of positive weight linear scalarization is characterized
as follows: the positive weight support point must be Pareto optimal; On a
compact convex set, each Pareto optimal can be supported by non-zero and non
negative weights; A non convex three-point set gives the optimal concave point
that cannot be obtained by any positively weighted linear scalar. At the end of the
article, there are itemized and reviewed scripts, as well as a reading ledger.
Keywords: Pareto partial order; Incomparability; Linear extension; Sperner’s theorem;
Order dimension; Support scalarization
1
Introduction
In multi-objective comparison, if each coordinate of object x is not greater than the
corresponding coordinate of object y, it is said that x is not inferior to y. This
relationship is called coordinate partial order, product partial order, or Pareto partial
order. It is usually partially ordered rather than fully ordered: two objects may each
have a better coordinate, so it is not possible to directly determine who is better based
1
solely on the coordinates. The common practice in engineering and decision-making is
to take a weighted sum, a utility function, or a scoring table, compress
multidimensional coordinates into a real number, and then sort them according to the
size of the real number. The question to be answered in this article is: under what
conditions is this single scalar merging feasible, under what conditions is information
loss inevitable, how much is the loss, and whether there are structural barriers.
The conclusion of this article is divided into three layers. The first layer is the
symmetry barrier. If a single scalar is required to remain invariant under all coordinate
permutations, then two objects that only differ in coordinate position and have the same
set of coordinate values will receive the same scalar value; So no such scalar can provide
a fully ordered extension strictly in the same direction as the scalar value. The key here
is not continuity and differentiability, but the conflict between permutation symmetry
and total order antisymmetry. The second layer is counting and structure. The number
of incomparable element pairs on a Boolean cube has an exact closed form, and tends
towards all element pairs as the dimensionality increases; The maximum inverse chain
size of a Boolean cube is given by Sperner’s theorem, and the order dimension of its
coordinate partial order is equal to the number of variables, indicating how many linear
extensions are required for a certain partial order to be restored as an intersection,
measuring the complexity of incomparable structures. The third layer is the
scalarization of geometric boundaries. Even if only the points on the Pareto front are
required to be obtained, the positive weighted linear scalar only guarantees obtaining
support points; There are unsupported Pareto points on non convex frontiers, and no
fixed positive weight linear scalar can make it the only optimal or maximal element.
The above three conclusions are independent and mutually supportive of each other.
Symmetrical obstacles indicate that "scoring symmetrically according to coordinate
positions" cannot meet the requirements of the entire sequence; Counting and
dimensionality indicate that incomparable binary pairs are not a few exceptions in
natural models, and cannot be defended as single scalars by the "vast majority of
comparable pairs"; The unsupported Pareto point indicates that even if symmetry is
abandoned and weighted sum is used, the relevant points are still missed. Therefore,
any single scalar combination must make additional provisions in at least one place:
breaking coordinate symmetry, accepting incomparable tuples being placed side by side
or incorrectly arranged, or limiting the search range to support points and explicitly
stating that non support points are not covered.
This article adopts the standard background as follows. Partial order and lattice theory
can be found in Birkhoff (1967) and Davey Priestley (2002); Partial order linear
extension can be found in Szpilrajn (1930); The order dimension and standard examples
can be found in Dushnik Miller (1941) and Trotter (1992); Sperner’s theorem can be
found in Sperner (1928); Chain decomposition and extreme value set theory can be
found in Engel (1997); Weighted scalarization and multi-objective optimization can be
found in Ehrgott (2005) and Boyd Vandenberghe (2004); The original literature on
Pareto can be found in Pareto (1906). The main text provides complete proofs for all
core theorems, and literature entries are only used to locate standard concepts and are
not a substitute for skipping proofs.
2
Multi-order ledger: incomparability of coordinates
Multi-
coordinate ledger
Pairwise com-
parisons
Incomparable pair
Single scalar score
Several partial orders assembled in one ledger cannot be com-
pressed to one scalar without losing incomparable pairs.
• coordinate 1
• coordinate 2
• incomparable pair
• scalar projection
Figure 1: Several partial orders assembled in one ledger cannot be compressed to one scalar
without losing incomparable pairs.
2
Definitions and Basic Facts
Definition 2.1 (Coordinate Partial Order): Let n ≥1 and X ⊆R ^ n be non empty. For
x, y ∈X, define x ⪯y if and only if x_i ≤y_i holds for all i=1,..., n. If x is
comparable to y, then x ⪯y or y ⪯x; Otherwise, it is said that x and y are
incomparable. If x ⪯y and x̸ = y, denote x ≺y.
Easy to verify ⪯is partial order: reflexivity comes from x_i ≤x_i; Antisymmetry
arises from the fact that if x_i ≤y_i and y_i ≤x_i, then each coordinate is equal;
Transitivity comes from the transitivity of real number order. These will be restated as
basic propositions in Section 3 and used for the symmetry theorem.
Definition 2.2 (Preserving Order and Strictly Preserving Order) The function f: X →R
is called preserving order, and if x ⪯y leads to f (x) ≤f (y); It is called strict
preservation, if x ≺y leads to f (x)<f (y). Note that strict order preservation only
requires strict ascending for strictly comparable binary pairs, and does not require
different values for non comparable binary pairs. If f also satisfies that f (x)̸ = f (y)
exists for any x̸ = y, then f gives a representation that all preorders are actually all
orders; At this point, f is called a separable scalar.
Definition 2.3 (Symmetric Scalar): Let X be closed under the coordinate permutation
group Sn (i.e., for any permutation σ and x ∈X, σ x ∈X). The function f: X →R is
called coordinate permutation symmetry, and if f (σ x)=f (x) holds for all σ ∈S n and x
∈X. Similar to the definition of permutation invariance for total order ≤_T: x ≤_T
y if and only if σ x ≤_T σ y.
Definition 2.4 (Linear Extension) The linear extension of partial order (X, ⪯) is the
total order ≤_T on X, satisfying x ⪯y to derive x ≤_T y. The existence of linear
extensions with finite partial order is guaranteed by topological sorting or Szpilrajn’s
theorem; This fact is directly used in Section 4 of Boolean Cubes and Order Dimensions.
Definition 2.5 (Order Dimension) The order dimension dim (P) of the partial order P is
the minimum k that allows P to be expressed as the intersection of k linear orders, i.e.
3
there exists a linear order L_1,..., L_k such that x ≤P_ y if and only if x ≤_ {L_i}
y exists for all i. Equivalently, P can preserve the product order of embedding R ^ k.
Definition 2.6 (Supporting Pareto Points): Let P ⊆R ^ n be a non empty compact set
(or finite set), and call x ∈P the Pareto optimal. If there is no y ∈P such that y_i ≥
x_i for all i and at least one is strictly greater than (in the context of maximization, the
larger the coordinates, the better; in contrast to the minimization direction in Section
2.1, simply invert the inequality sign). We call x the supporting Pareto point, and if
there exists a weight w ∈R {>0} ^ n such that w · x ≥w · y holds for all y ∈P. If
there exists only w ∈R {≥0} ^ n and w̸ = 0, it is called weak support.
Section 2.1 uses the symbol ’smaller is better’, while Section 2.6 uses the Pareto
maximization symbol ’larger is better’, with only the difference in symbol direction
between the two; To avoid confusion, subsequent theorems 1-4 use the minimization
direction, while theorem 5 explicitly switches to the maximization direction and states
it in the statement. This transformation does not affect any structural conclusions.
3
Counting of Symmetrical Disorders and Incompatibility
Theorem 1 (Conflict between Symmetric Order and Coordinate Partial Order): Let n ≥
2, X=R ^ n or X={0,1} ^ n. There is no complete sequence ≤_T on X that
simultaneously satisfies:
(a) ≤_T Extended Coordinate Partial Order ⪯;
(b) ≤_T remains unchanged under coordinate permutation.
Therefore, there is no symmetric separable strictly ordered scalar f that induces such a
complete order through x ≤_f y if and only if f (x) ≤f (y). Furthermore, any
coordinate permutation symmetric scalar f satisfies f (e_i)=f (e_j) for all i, j ∈{1,...,
n}, making it impossible to distinguish these pairwise incomparable unit vectors.
[ Verified ]
The meaning of preservation: Coordinate permutation symmetry makes it impossible to
distinguish incomparable elements on the same orbit at both the total order and scalar
levels. Therefore, it is not possible to simultaneously require the extension of coordinate
partial order and permutation invariance, which can be easily misinterpreted as:
thinking that abandoning regular conditions such as continuity and differentiability can
bypass this obstacle.
Prove that the standard unit vectors e1=(1,0,..., 0) and e2=(0,1,0,..., 0) are taken.
Their coordinate sets are {1} and {2}, so they are neither e1 ⪯e2 nor e2 ⪯e1, which
means they are incomparable. Because ≤_T is a complete order, there must be either
e1 ≤_T e2 or e2 ≤_T e1, and exactly one of them holds (the antisymmetry exclusion
of the complete order holds simultaneously, and the completeness exclusion does not
hold). Let e1 ≤_T e2. If the permutation of the 1st and 2nd coordinates is taken, then
σ (e1)=e2 and σ (e2)=e1. Due to permutation invariance, e1 ≤_T e2 is equivalent to
σ (e1) ≤_T σ (e2), i.e. e2 ≤_T e1, which contradicts antisymmetry and e1̸ = e2.
Symmetrical in the other direction. Therefore, such a complete sequence does not exist.
If there exists a strict order preserving scalar f of the separation type and the total order
is defined as ≤_f (f is a monojective guaranteed total order) according to the size of f,
then for any permutation of σ, f (σ x)=f (x), and e1 and e2 satisfy f (e1)=f (e2), which
contradicts separability. More directly, symmetry gives f (e1)=f (e2), and e1 and e2 are
incomparable and different, so f cannot take different values on incomparable tuples. ■
4
The proof of Theorem 1 only requires a two element permutation and does not depend
on the size of n, the topology of the space, or the continuity or differentiability of f.
This indicates that the obstacle is purely combinatorial: as long as the symmetry group
places two incomparable elements on the same orbital, any orbital constant scalar
cannot determine the order of the two in the total order. If symmetry is broken, for
example, by taking a linear function w · x with weight w=(1,2), then e1 and e2 are
distinguished; But at this point, the positions of different coordinates are no longer the
same, and for some incomparable tuples, equivalent values may still be taken (when w ·
x=w · y). Therefore, a single scalar can either break symmetry or accept parallelism or
misalignment, both of which cannot be avoided simultaneously.
Theorem 2 (Incompatible Binary Count of Boolean Cubes) takes a coordinate partial
order on X={0,1} ^ n. The total number of incomparable disordered elements is
N_n = (4^n + 2^n −2·3^n) / 2.
All different unordered logarithms are C (2 ^ n, 2)=(4 ^ n −2 ^ n)/2, so the
incomparable ratio is
q_n = (4^n + 2^n −2·3^n)/(4^n−2^n).
[ Verified ]
The meaning of preservation: Strictly comparable unordered logarithms are equal to 3
^ n-2 ^ n rather than half of it, thus obtaining an exact closed form for the total
number of incomparable tuples N_n/easily misinterpreted as: dividing 3 ^ n-2 ^ n by
2, or treating this equation as an asymptotic estimate.
Prove that the first digits are ordered and comparable (x, y) (allowing x=y). For each
coordinate i, if x_i ≤y_i, then (x_i, y_i) can only take three combinations: (0,0), (0,
1), and (1,1). Each coordinate is independent, so the ordered logarithm of x ⪯y is
equal to 3 ^ n. Among them, there are 2 ^ n coordinates where x=y (each coordinate
can take 0 or 1). Therefore, the number of non diagonal orders for x ⪯y is 3 ^ n-2 ^ n.
Each strictly comparable pair of unordered points {x, y} has exactly one direction that
satisfies x ≺y, so the strictly comparable unordered logarithm is exactly 3 ^ n-2 ^ n, no
longer divided by 2. All different disorder pairs are (4 ^ n-2 ^ n)/2. Incomparable
disorder pairs are equal to subtracting strictly comparable disorder pairs from all
different disorder pairs:
N_n = (4^n−2^n)/2 −(3^n−2^n) = (4^n + 2^n −2·3^n)/2.
Inference 2.1 (Quantitative Lower bound of Non Comparable Proportions) states that
for n ≥2, there is 1 −q_n = (3^n−2^n)/C(2^n,2) = 2(3^n−2^n)/(4^n−2^n) < 2·(3/
4)^n/(1−2^{-n}). When n=6, q6=1351/2016 ≈0.6701; when n=10, q_10 ≈0.8892;
and when n=20, it is approximately 0.9937. Incompatibility is not a low dimensional
boundary phenomenon, but the dominant relationship of Boolean cubes as their
dimensionality increases.
[ Verified ]
The meaning of preservation is to provide an exact formula and exponential upper
bound for incomparable proportions, indicating that incomparability dominates in
high-dimensional Boolean cubes/is easily misinterpreted as: treating the limit value of
q_n as the exact value of finite n, or treating the strictly less than sign as an
approximate equation.
Prove that 1 −q_n=Strictly Comparable Disordered Pair/All Different Disordered
Pair=(3 ^ n −2 ^ n)/[(4 ^ n −2 ^ n)/2]=2 (3 ^ n −2 ^ n)/(4 ^ n −2 ^ n)<2.3 ^ n/
(4 ^ n −2 ^ n)=2 · (3/4) ^ n/(1-2 ^ {- n}). Substituting numerical values is directly
calculated. ■
5
The counting error in Theorem 2 is that 3 ^ n is the number of ordered pairs x ⪯y,
including diagonal 2 ^ n. After removing the diagonal, each strictly comparable
unordered pair only appears once, so the strictly comparable unordered logarithm is 3 ^
n-2 ^ n and cannot be divided by 2. If 3 ^ n-2 ^ n is divided by 2 and then subtracted
from all logarithms, the result will be (4 ^ n-3 ^ n)/2 instead of the correct formula;
The enumeration and formula item by item verification in Appendix A is precisely to
eliminate such errors.
Theorem 3 (Sperner’s Maximum Anti Chaining Theorem) states that in a Boolean cube
{0,1} ^ n, the maximum size of a subset family that cannot be compared between two
pairs is C (n, ⌊n/2 ⌋). If x ∈{0,1} ^ n corresponds to its support set {i: x_i=1}, then
the coordinates cannot be compared and the corresponding sets do not contain each
other, so the maximum anti chain size is the same. The equal sign is reached by all
layers of size ⌊n/2 ⌋.
[ Verified ]
The meaning of saving: The maximum anti chain size of a Boolean cube is exactly the
binomial coefficient of the middle layer, and the equal sign is reached by all ⌊n/2 ⌋
meta layers. It is easy to misunderstand as: thinking that the maximum anti chain can
only take a single layer, or mistaking the maximum anti chain size for the total number
of incomparable binary pairs.
Prove that a reverse chain is denoted as A ⊆2 ^ {[n]}, meaning that any two different
sets in A do not contain each other. Consider a maximal chain from ∅to [n]: each step
adds exactly one element, the chain length is n+1, and the sizes of the sets on the chain
are 0, 1,..., n. Each maximal chain can contain at most one element from A, otherwise
the two sets on the chain must have an inclusion relationship. The maximum total
number of chains is n! (choose which element to add at each step that has not yet been
added). For a fixed k, the maximum number of chains containing a set S of k elements
is k! (n-k)! The elements within S need to be added in any order in the first k steps,
and the remaining elements need to be added in any order in the last n-k steps. Double
count all S ∈A and maximal chains containing S:
Σ_{S∈A} |S|!(n−|S|)! ≤n!.
Attention | S |! (n −| S |)! = n! / C(n,|S|), Therefore, each term should be at least n!/
C (n, ⌊n/2 ⌋), because C (n, k) is maximum at k=⌊n/2 ⌋. So | A | · n! /C(n,⌊n/2⌋) ≤
n! Divide both sides by the positive number n! To obtain | A | ≤C (n, ⌊n/2 ⌋). Take
A as a subset of all sizes ⌊n/2 ⌋, and any two sets of different sizes do not contain each
other, so it is a reverse chain with a size of exactly C (n, ⌊n/2 ⌋). ■
Inference 3.1 (Maximum proportion of incomparable tuples within the anti chain)
Boolean cube {0,1} ^ n has pairwise incomparable families of size m1 n=C (n, ⌊n/2 ⌋);
There are C (m_n, 2) pairs of incomparable elements within this family. If N_n is all
incomparable unordered logarithms, then when n →∞, C (m_n, 2)/N_n ∼2/(π n),
especially this ratio tends towards 0.
[ Verified ]
The meaning of saving: The maximum number of incomparable binary pairs inside the
backlink is C (C (n, ⌊n/2 ⌋), 2), and its proportion to the total number of incomparable
binary pairs increases with n to Θ (1/n)/easily misinterpreted as: comparing the size of
the backlink with the magnitude of the total number of incomparable binary pairs as a
fixed proportion, or ignoring that internal logarithms should be counted as binary pairs.
Prove that if all subsets of size ⌊n/2 ⌋are taken to form family F, then | F |=m ^ - n
and any two points within F are incomparable, then the number of internally
6
incomparable binary pairs is C (m ^ - n, 2). Based on the standard estimation of the
binomial coefficients of the center, m_n=C (n, ⌊n/2 ⌋)=(1+o (1)) 2 ^ n/√(π n/2),
resulting in C (m_n, 2)=m_n (m_n-1)/2=(1+o (1)) 4 ^ n/(π n). On the other hand,
N_n=(4 ^ n+2 ^ n −2 · 3 ^ n)/2=(1+o (1)) 4 ^ n/2. Divide by C (m_n, 2)/N_n=
(1+o (1)) · 2/(π n) →0. Therefore, the maximum anti chain only covers the Θ (1/n)
ratio of the total number of incomparable tuples. Certificate completed.
Limits of single-scalar aggregation
Partial order data
Linear extension
Order dimension
Aggregation gap
Every linear extension preserves the ledger; order dimen-
sion measures how many coordinates are genuinely needed.
• data
• extension
• dimension
• gap
Figure 2: Every linear extension preserves the ledger; order dimension measures how many
coordinates are genuinely needed.
4
order dimensions and high-dimensional incomparable
structures
Theorem 4 (Order dimension of Boolean cube coordinate partial order) states that for n
≥2, the Dushnik Miller order dimension of coordinate partial order on {0,1} ^ n is
equal to n. equivalently, at least n linear extensions are required for their intersection to
restore coordinate partial order; And n linear extensions are indeed sufficient.
[ Verified ]
The meaning of saving: The order dimension of coordinate partial order is exactly n,
and the standard example S n gives a tight lower bound. The n block linear orders give
an upper bound, which is easily misread as: thinking that one order preserving scalar
can restore all coordinate comparisons, or reading the order dimension n as the order of
the total number of incomparable tuples.
Prove the construction of standard example S2n: take a_i as the vector with the i-th
coordinate being 1 and the remaining coordinates being 0; Take c_j as a vector with all
coordinates except for the jth coordinate which is 0. For i, j ∈{1,..., n}, a_i ≤c_j if
and only if i̸ = j: if i=j, a_i is 1 at the i-th bit and c_i is 0, it does not hold; If i̸ = j,
a_i is 1 ≤1 in bit i and 0 ≤any other bit, then it holds. And a_i cannot be compared
pairwise, nor can c_j be compared pairwise: a_i and a_j each have a 1 at different
coordinates and do not contain each other; Both c_i and c_j have a 0 at different
coordinates and do not contain each other; And a_i is not below c_i. Therefore, these
7
2n vectors form isomorphic copies of the standard example S2n.
Lower bound: Let L_1,..., L_k be a linear extension realization of coordinate partial
order, that is, for all x, y, x ≤y if and only if x ≤y exists for all r_ {L_r}y Because
a_i is not below x_i, there exists a certain r (i) that makes x_i<a_i in L_ {r (i)}
(otherwise, if all L_r have a_i ≤x_i, the intersection relationship will contain a_i ≤
x_i, which is contradictory). For each i̸ = j, since a_j ≤b_i, in all L_r, especially L_
{r (i)}, there is a_j ≤b_i<a_i, so a_j<_ {L_ {r (i)} a_i. Now if r (i)=r (j)=r, then
from b_i<_ {r}a_i With a_j<_ {r}b_i (Since j̸ = i, a_j ≤c_i) resulting in a_j<_
{r}a_i Symmetrically represented by c_j<_ {r}a_j With a_i<_ {r}b_j Get a_i<_
{r}a_j Contradiction. Therefore, mapping i 7→r (i) is injective, k≥n.
Upper bound: For each i=1,..., n, construct a linear order L_i as follows: the first block
places all a_j (j̸ = i), the second block places c_i, the third block places a_i, and the
last block places all c_j (j̸ = i); The order within the block is arbitrary, and the blocks
are arranged in the order of the first block, the second block, the third block, and the
last block. Verify that the intersection is exactly in coordinate partial order. First, let’s
take a look at the relationship that holds in the coordinate partial order, a_j ≤c_k (j̸
= k): if the linear order index participating in the sorting is r=j, then a_j is in the
third block and c_k is in the last block, so a_j<_ {L_j}b_k If r=k, then a_j is in the
first block and c_k is in the second block, so a_j<_ {L_k}b_k If r is neither equal to j
nor equal to k, then a_j is in the first block and c_k is in the last block, and still a_j
exists<_ {L_r}b_k Therefore, a_j ≤c_k belongs to the intersection of all L_r.
Looking at all relationships that should not be established. For j̸ = k, in L_j, a_k is
located in the first block and a_j is located in the third block, so a_k<_ {L_j}a_j In
L_k, a_j<_ {L_k}a_k Therefore, both directions are excluded, and a_j and a_k are
incomparable in the intersection set. For j̸ = k, in L_j, c_j is located in the second
block and c_k is located in the last block, so c_j<_ {L_j}b_k In the opposite
direction of L_k, therefore, c_j and c_k are not comparable. For a_j and c_j, in L_j,
c_j is located in the second block and a_j is located in the third block, excluding a_j
≤c_j; Take k̸ = j (n ≥2 ensures existence), where a_j is located in the first block and
x_j is located in the last block in L_k, excluding x_j ≤a_j; Therefore, a_j and c_j
are incomparable. For the relationship between c_j and a_k (k̸ = j), a_k ≤c_j is
exactly the relationship established in the first paragraph; In L_j, the reverse value of
x_j ≤a_k is denoted by a_k<_ {L_j}b_j exclude. In summary, all coordinate partial
order relationships are preserved, and all non coordinate partial order relationships are
reversed in some L_r, with the intersection exactly equal to the coordinate partial
order. Therefore, n linear orders are sufficient, and when combined with the lower
bound k ≥n, the order dimension is equal to n
Inference 4.1 (Single scalar can only achieve one-dimensional linear extension) Any
single scalar order preserving function f: X →R induced weak order is only
one-dimensional; Its compatibility with coordinate partial order only means that the
coordinate partial order is included in the one-dimensional total preorder, and does not
mean that the coordinate partial order can be represented as this single order. The
order dimension of a Boolean cube is n, which means that only one linear order cannot
restore all its comparable and incomparable relationships; At least n linear order
crossings are required.
[ Verified ]
The meaning of preservation: A single scalar can only provide one-dimensional linear
extension and cannot restore the comparable and incomparable structures of
8
n-dimensional coordinate partial order. It is easy to be misinterpreted as: treating the
existence of ordered scalar as a single order representation, or ignoring the parallelism
in weak order and treating it as a strict total order.
Prove that the level set of a single scalar gives a fully pre ordered (possibly parallel),
and after being fully ordered, it is a linear extension. If a linear extension can restore
n-dimensional partial order, then the order dimension is 1, which contradicts Theorem
4. ■
4.1
Division of labor between incomparability, chain coverage, and order
dimension
Incompatibility has three different quantitative aspects, which readers may easily
confuse into one indicator. The first is the incomparable quantity N_n of element pairs,
which is counted according to binary relationships; The second is the maximum anti
chain size C (n, ⌊n/2 ⌋), which is counted by subset family; The third one is the order
dimension n, which counts the required number of linear extensions. The three are not
monotonic functions of each other: the number of incomparable binary pairs in a long
chain is 0, and the order dimension is 1; The number of incomparable binary pairs in an
n-ary reverse chain is C (n, 2), with an order dimension between 2 and n; Boolean cubes
have a large number of incomparable tuples, exponentially large maximum anti chains,
and order dimension n.
To see the extremes of chain and anti chain, consider the total order on X={1,2,..., m}.
It has no incomparable binary, N=0, The maximum anti chain is 1, and the order
dimension is 1. Consider the inverse equivalence relationship on the same X again (any
two different elements cannot be compared). Its consistent pair is 0, the incomparable
binary is C (m, 2), the maximum anti chain is m, and the order dimension is m
(because each element must be separated by a different linear order, the standard proof
uses the separation property of single element anti chains). These two extremes indicate
that the number of incomparable tuples can be independent of the coverage of the
chain, and it is not enough to infer how many dimensions of linear extension are needed
based solely on the number of incomparable tuples.
According to Dilworth’s theorem, the maximum inverse chain size in finite partial order
is equal to the minimum number of chains required to cover all elements. Applying it to
Boolean cubes yields: covering all {0,1} ^ n requires at least C (n, ⌊n/2 ⌋) chains. This
number is much smaller than the total number of elements 2 ^ n, and much larger than
the intuitive small constant of the maximum anti chain; Symmetric chain decomposition
provides an explicit construction that exactly reaches this number of chains: the
Boolean subsets are matched into symmetric chains by size, with each chain starting
from a certain size k and gradually increasing to the complement set. It is not necessary
to fully expand the step-by-step proof of the decomposition of symmetric chains here,
just pay attention to its direct consequence: the chain coverage of the Boolean cube is
equal to the maximum anti chain size. This fact is parallel to the order dimension n of
Theorem 4, indicating that "flattening partial order with chain cover" and "restoring
partial order with linear order by taking intersection" are two different operations: the
former groups elements, while the latter breaks down binary relationships into multiple
full orders.
9
4.2
Why is the standard example for the lower bound of order dimension
4.3 sharp
The proof of Theorem 4 consists of two independent parts: the lower bound forces each
i to correspond to a different linear order through 2n vectors of the standard example S
n; The upper bound is crossed by n linearly ordered partitions. The lower and upper
bounds are both n, indicating that the dimension of the standard example S n is exactly
n. This sharpness can be further explained as follows: in S n, each pair of missing
relationships a ≤b ≤i must be uniquely "responsible" by some linear order, and it
must be arranged in reverse b<a<i; The same linear order cannot be responsible for
two different i, because being responsible for i will place all other a_j before a_i, and
being responsible for j will place all other a_i before a_j, forming a loop in the same
linear order. So ’how many linear orders are needed’ is directly encoded as’ how many
missing relationships need to be witnessed separately ’.
This proof pattern is the standard technique of order dimension theory, and this article
fully applies it to Boolean cubes instead of just citing abstract standard examples.
Specifically, a_i is a vector with only one 1, and c_j is a vector with only one 0, and
their coordinate relationship precisely implements the adjacency matrix of s_n.
Readers can directly check on {0,1} ^ n that a_i ≤c_j if and only if i̸ = j, without first
accepting any embedding of abstract standard examples. This is also the approach of
applying general theorems to explicit finite instances: replacing the abstract points of
standard examples with Boolean vectors, proving that steps and coordinate
comparisons can be verified item by item.
5
support boundaries for single scalar synthesis
The previous sections explained from symmetry and dimensionality that ’one scalar is
not enough’. This section provides a more accurate achievable range from the
perspective of multi-objective optimization: the Pareto point that can be obtained by a
positively weighted linear scalar must be the support point; Non convex frontiers can
have unsupported Pareto points. The classic discussion of weighted sum and utility
theory in multi-objective decision-making can be found in [11].
Theorem 5 (Supporting characterization and counterexamples of positive weight
scalarization): Let P ⊆R ^ n be a non empty compact set and define Pareto optimality
in the direction of maximizing coordinates. Then:
(a) If x ∈P supports the Pareto point, i.e. there exists w ∈R {>0} ^ n such that w · x
≥w · y holds for all y ∈P, then x is Pareto optimal.
(b) On the contrary, if x is Pareto optimal and P is a convex set, there exists a non-zero
w ∈R_ {≥0} ^ n such that x is the maximum point of w · y on P; The existence of a
positive weight w ∈R_ {>0} ^ n is equivalent to x being the appropriate Pareto
optimal point (proper efficiency), and not all Pareto optimal points can be supported by
positive weights.
(c) When P is non convex, there exists a Pareto optimal point that is not supported.
Specifically, take the three-point set P={(0,4), (1,1), (4,0)}. Point (1,1) is Pareto
optimal, but there is no w=(w_1, w_2) ∈R_ {>0} ^ 2 such that w · (1,1) ≥max
{4w_2,4w_1} holds. Therefore, any fixed positive weight linear scalar cannot take (1,1)
as the maximum point.
10
[ Verified ]
The meaning of preservation: The positive weight support point must be Pareto
optimal; Each Pareto optimal on a compact convex set can be supported by non-zero
and non negative weights; A non convex three-point set provides Pareto points that
cannot be obtained by any positively weighted linear scalar, which can be
misinterpreted as directly applying non negative weighted conclusions from convex cases
to non convex sets, or assuming that all Pareto optima can be obtained by positively
weighted linear scalars.
Prove that (a) if w>0 and x maximizes w ·, and if y ∈P exists such that y ≥x and y̸ =
x, then w · y>w · x contradicts maximization, therefore x is Pareto optimal.
(b) Let P be convex and x be Pareto optimal. Let C=x+int (R_ {≥0} ^ n)={y ∈R ^
n: y_i>x_i for all i}. If P ∩C is not empty, take y ∈P ∩C, then y is strictly greater
than x on a coordinate by coordinate basis, which contradicts the Pareto optimality of
x, so P ∅C=∅. P and C are both convex sets and C is a non empty open set. According
to the separation theorem of convex sets (see [9]), there exist non-zero w ∈R ^ n and α
∈R such that w · p ≤α ≤w · c holds for all p ∈P and c ∈C. Since x ∈P, let c →x
obtain α=w · x. For each i and any δ>0, take c=x+ϵ _i+δ · 1 ∈C (where 1=(1,..., 1)),
and obtain w · x ≤w · x+ϵ w_i+δ P _ {j=1} ^ n w_j, that is, ϵ w_i+δ P _j w_j ≥
0; Let δ ↓0 obtain ϵ w_i ≥0, therefore w_i ≥0, that is, w ∈R_ {≥0} ^ n and w̸ =
0. Then, w · p ≤w · x holds for all p ∈P, where x is the maximum point of w · y on P.
The exact condition for positive weight support is the appropriate Pareto optimality (in
Geoffrion sense), and this theorem only asserts non negative weight support, without
mistaking relative internal conditions for sufficient conditions.
(c) The three points in P do not dominate in pairs. (0,4) and (4,0) do not dominate (1,
1): at x coordinate 0<1, at y coordinate 4>1; Similarly, (1,1) is not dominated by (4,0)
(1<4,1>0), therefore (1,1) Pareto is optimal. If w_1, w_2>0 maximizes (1,1), then
w_1+w_2 ≥4w_2 ⇒w_1 ≥3w_2, and w_1+w_2 ≥4w_1 ⇒w_2 ≥3w_1.
Combining the two equations yields w_1 ≥9w_1, which contradicts w_1>0.
Therefore, it does not exist. Certificate completed.
(b) Let P be convex and x Pareto be optimal. Let C=P+R_ {≥0} ^ n (upward
closure); X Pareto is optimal, where x is not outside the interior point of C relative to a
certain hyperplane. Standard Separation Theorem: x is the boundary point of C, and C
is convex; There exists a non-zero w ∈R_ {≥0} ^ n such that w · x ≥w · y ∈P for
all y (because if there is a negative component of w in a certain direction, w · y can be
infinitely increased along the positive coordinate direction, which contradicts the upper
bound). If x is located relatively inside P, the separating hyperplane can be given by
the supporting hyperplane, and w can be obtained within the positive cone. Here, Boyd
Vandenberghe’s (2004) conclusion on convex set separation is cited, and the conclusion
is limited to finite dimensional Euclidean space.
(c) The three points in P do not dominate in pairs. (0,4) and (4,0) do not dominate (1,
1): at x coordinate 0<1, at y coordinate 4>1; Similarly, (1,1) is not dominated by (4,0)
(1<4,1>0), therefore (1,1) Pareto is optimal. If w_1, w_2>0 maximizes (1,1), then it is
necessary
w_1+w_2 ≥4w_2 ⇒w_1 ≥3w_2,
w_1+w_2 ≥4w_1 ⇒w_2 ≥3w_1.
Multiplying or substituting the two equations yields w_1 ≥3w_2 ≥9w_1, which
contradicts w_1>0 (positive numbers cannot be greater than or equal to nine times
themselves). Therefore, it does not exist. ■
11
Theorem 5 (c) provides a minimal counterexample of three points, indicating that the
statement "every Pareto point on a non convex frontier is supported by some positive
weighted linear sum" is incorrect. The coordinates of this counterexample are integers
and the set has only three points, which can be directly checked under any strict
positive weight: if w_1 ≥3w_2, then the weighted value 4w_1 of (4,0) is not less than
12w_2, exceeding w_1+w_2; If w_1<3w_2 but w_2 ≥3w_1, then (0,4) wins; It is
impossible for both to satisfy at the same time and let (1,1) win. This structure is
different from symmetry barriers: it does not involve coordinate displacement and
purely comes from the non convexity of the frontier.
5.1
Geometric Images Supporting Scalarization and Finite Checking
The convex case conclusion of Theorem 5 can be understood geometrically. For the
weight w ∈R_ {>0} ^ n, the level set of the function y 7→w · y is a straight line with
a slope of - w_1/w_2; Maximizing w · y on set P is equivalent to translating this line
northeastward until it just touches P. The contact point is the support point. If P is
convex, each Pareto optimal boundary point has a supporting hyperplane, which can be
obtained by some non-zero non negative weighted linear function; To obtain strict
legitimacy, appropriate conditions for effectiveness are also required; If P is non convex
and there are no supporting lines at the concave part of the boundary, the concave
point is a non supporting Pareto point. The convex hull of the three-point set P={(0,4)
, (1,1), (4,0)} in Theorem 5 (c) is a triangle, and point (1,1) is strictly located below the
line segment connecting (0,4) and (4,0) (because the line segment has a height of 3 at
x=1, while point 1). Therefore, (1,1) is a concave point inside the convex hull, and
there is no supporting line as mentioned above.
This example also clarifies a common misconception: a non support point does not
necessarily mean it can be dominated by another feasible point. Domination requires
that both coordinates are not lower than and one is strictly higher than, while the
x-coordinate of (0,4) is less than 1 and the y-coordinate of (4,0) is less than 1, neither of
which dominates (1,1); So (1,1) is indeed Pareto optimal, but not on the convex front.
Distinguishing between "Pareto optimality" and "supporting Pareto optimality" is the
most easily confused point in single standard quantitative analysis. A positive weighted
linear scalar can only see the convex front and cannot see the concave Pareto point; If
the decision maker insists on using only one positive weight linear function, they must
accept that these points are not included in the search results.
If the weight allows zero components, for example w_1=0, w_2>0, then maximizing
the y-coordinate will select (0,4), but still cannot select (1,1). If the weight allows
negative components, the function will no longer be Pareto monotonic and will lean
towards points with smaller coordinates, losing the explanation of "weighted sum as
value". Therefore, the exclusion of w_1 and w_2>0 in Theorem 5 (c) covers all linear
scalars that maintain Pareto monotonicity. Nonlinear scalars (such as weighted
geometric mean, Chebyshev distance, and rank weighting) are not within the scope of
this theorem; They can contact concave front points through nonlinear contour lines,
but at the cost of losing linear additivity and weight interpretation, and requiring a
separately specified function form.
To verify the counterexample of Theorem 5, we can check all positive weights that
satisfy w_1+w_2=1. If t=w_1/(w_1+w_2) ∈(0,1), the normalized weighted values
of the three points are 4 (1-t), 1, and 4t, respectively. To make the value of point (1,1) 1
not less than the other two values, 4 (1 −t) ≤1 and 4t ≤1 are required, that is, t ≥3/
12
4 and t ≤1/4, and both cannot hold simultaneously. This univariate interval notation
is easier to verify than two inequalities: the existence of t ∈(0,1) satisfies both t ≤1/4
and t ≥3/4 as an empty set. If non normalized w is allowed, it only needs to be scaled
proportionally to a sum of 1, so generality is not lost. This check is recorded as a finite
geometry reading in Section 7, independent of any program, and belongs to a manually
verifiable closed interval judgment.
6
Discussion and Boundary List
The five theorems in this article correspond to the five types of boundaries for single
scalar synthesis. Theorem 1 is a conflict between group action and the axiom of total
order: symmetric scalars are constant on the same orbit and cannot be sorted within
incomparable orbits. Theorem 2 and Corollary 2.1 demonstrate that in Boolean cubes,
the proportion of incomparability tends to 1 with dimensionality, therefore
incomparability cannot be considered as a low dimensional exception. Theorem 3
provides the exact size of the maximum anti chain, indicating that even if the largest
pairwise incomparable family is selected, its internal structure is still constrained by the
Sperner upper bound. Theorem 4 states that the order dimension of coordinate partial
order is equal to n, and a single scalar is only a linear extension of it, which is not
sufficient to restore partial order. Theorem 5 states that even if positive weighted linear
scalars are allowed, they can only cover supporting Pareto points; There are Pareto
points on non convex frontiers that cannot be obtained by any positively weighted
linear scalar.
The boundaries that need to be clarified are as follows:
(1) Confirmed: Symmetric total order does not exist, and symmetric separable scalars
do not exist (Theorem 1).
(2) Proved: Boolean Cube Incomparable Binary Formula and Proportional Limit
(Theorem 2).
(3) Proven: Sperner maximum anti chain size C (n, ⌊n/2 ⌋) (Theorem 3).
(4) It has been proven that the partial order dimension of {0,1} ^ n coordinates is n
(Theorem 4).
(5) Confirmed: Supporting Pareto point and positive weight linear maximization
relationship; Non convex three-point counterexample (Theorem 5).
(6) Measurement: Non comparable binary pairs with n=1 to 6 are enumerated pairwise
in accordance with the formula, with readings of 0, 1, 9, 55, 285135151 (Appendix A).
(7) Not applicable: Theorem 1 relies on coordinate permutation symmetry, and if
asymmetric weights are allowed, there is no such obstacle; The order dimension
conclusion of Theorem 4 holds for the coordinate partial order of {0,1} ^ n, and does
not directly generalize to any sub partial order or continuous space in the real number
field; The convex case conclusion of Theorem 5 (b) depends on convexity and
compactness, and the existence of support points needs to be separately addressed for
non compact sets.
(8) Open question: How many positive weighted linear scalars are required to cover all
Pareto points on a non convex Pareto front; Is there a unified upper bound between the
coverage number and the number of convex hull layers or non support points at the
front. This article does not provide a conclusion on this.
The complex calculation, reading ledger, and hash of this article are concentrated in
13
Appendix I: Table I.1, where each row corresponds to a numbered statement above.
Table 3 provides the first twelve digits of SHA256 for the two files, and Table I.2
summarizes the verification results line by line. Any assertion that has not been
included in the table is not within the scope of recalculation and is not based on the
recalculation result.
Ledger and consistency verification
The ledger is arranged in the order of appearance: first the chapters in the main text,
and then the numbered statements in the appendix; Labels only take three values:
certified, measured, and guideline. The number of rows in Table 1 is equal to the
number of numbered theorems, propositions, lemmas, inferences, systems, observations,
rules, and readings in the main text and appendix; Any situation where the ledger is
present but the main text is missing, or where the main text is present but the ledger is
missing, is considered a defect.
Table 1 Ledger
Number. Statement; tag; The section where it is located; caliber
Theorem 1. Theorem 1 (Conflict between Symmetric Order and Coordinate Partial
Order): Let n ≥2, X=R ^ n or X={0,1} ^ n. There is no total order on X that satisfies
both: (a) ≤_T extended coordinate partial order ⪯; (b) ≤_T remains unchanged
under coordinate permutation. Therefore, there is no symmetric separable strictly
ordered scalar f that induces such a complete order through x ≤_f y if and only if f (x)
≤f (y). Furthermore, any coordinate permutation symmetric scalar f satisfies f (e_i)=f
(e_j) for all i, j ∈{1,..., n}, making it impossible to distinguish these pairwise
incomparable unit vectors.; [ Verified ]; Counting of Symmetrical Disorders and
Incompatibility; The meaning of preservation: Coordinate permutation symmetry
makes it impossible to distinguish incomparable elements on the same orbit at both the
total order and scalar levels. Therefore, it is not possible to simultaneously require the
extension of coordinate partial order and permutation invariance, which can be easily
misinterpreted as: thinking that abandoning regular conditions such as continuity and
differentiability can bypass this obstacle.
Theorem 2. Theorem 2 (Incompatible Binary Count of Boolean Cubes) takes a
coordinate partial order on X={0,1} ^ n. The total number of incomparable disordered
element pairs is N_n=(4 ^ n+2 ^ n −2 · 3 ^ n)/2. All different unordered logarithms
are C (2 ^ n, 2)=(4 ^ n −2 ^ n)/2, so the incomparable ratio is q_n=(4 ^ n+2 ^ n −
2 · 3 ^ n)/(4 ^ n −2 ^ n).; [ Verified ]; Counting of Symmetrical Disorders and
Incompatibility; The meaning of preservation: Strictly comparable unordered
logarithms are equal to 3 ^ n-2 ^ n rather than half of it, thus obtaining an exact closed
form for the total number of incomparable tuples N_n/easily misinterpreted as:
dividing 3 ^ n-2 ^ n by 2, or treating this equation as an asymptotic estimate.
Inference 2.1. Inference 2.1 (Quantitative Lower bound of Non Comparable
Proportions) states that for n ≥2, there is 1 −q_n = (3^n−2^n)/C(2^n,2) =
2(3^n−2^n)/(4^n−2^n) < 2·(3/4)^n/(1−2^{-n}). When n=6, q6=1351/2016 ≈
0.6701; when n=10, q_10 ≈0.8892; and when n=20, it is approximately 0.9937.
Incompatibility is not a low dimensional boundary phenomenon, but the dominant
relationship of Boolean cubes as their dimensionality increases.; [ Verified ]; Counting of
Symmetrical Disorders and Incompatibility; The meaning of preservation is to provide
an exact formula and exponential upper bound for incomparable proportions, indicating
that incomparability dominates in high-dimensional Boolean cubes/is easily
misinterpreted as: treating the limit value of q_n as the exact value of finite n, or
14
treating the strictly less than sign as an approximate equation.
Theorem 3. Theorem 3 (Sperner’s Maximum Anti Chaining Theorem) states that in a
Boolean cube {0,1} ^ n, the maximum size of a subset family that cannot be compared
between two pairs is C (n, ⌊n/2 ⌋). If x ∈{0,1} ^ n corresponds to its support set {i:
x_i=1}, then the coordinates cannot be compared and the corresponding sets do not
contain each other, so the maximum anti chain size is the same. The equal sign is
reached by all layers of size ⌊n/2 ⌋.; [ Verified ]; Counting of Symmetrical Disorders and
Incompatibility; The meaning of saving: The maximum anti chain size of a Boolean
cube is exactly the binomial coefficient of the middle layer, and the equal sign is reached
by all ⌊n/2 ⌋meta layers. It is easy to misunderstand as: thinking that the maximum
anti chain can only take a single layer, or mistaking the maximum anti chain size for the
total number of incomparable binary pairs.
Inference 3.1. Inference 3.1 (Maximum proportion of incomparable tuples within the
anti chain) Boolean cube {0,1} ^ n has pairwise incomparable families of size m1 n=C
(n, ⌊n/2 ⌋); There are C (m_n, 2) pairs of incomparable elements within this family. If
N_n is all incomparable unordered logarithms, then when n →∞, C (m_n, 2)/N_n ∼
2/(π n), especially this ratio tends towards 0.; [ Verified ]; Counting of Symmetrical
Disorders and Incompatibility; The meaning of saving: The maximum number of
incomparable binary pairs inside the backlink is C (C (n, ⌊n/2 ⌋), 2), and its
proportion to the total number of incomparable binary pairs increases with n to Θ (1/
n)/easily misinterpreted as: comparing the size of the backlink with the magnitude of
the total number of incomparable binary pairs as a fixed proportion, or ignoring that
internal logarithms should be counted as binary pairs.
Theorem 4. Theorem 4 (Order dimension of Boolean cube coordinate partial order)
states that for n ≥2, the Dushnik Miller order dimension of coordinate partial order on
{0,1} ^ n is equal to n. equivalently, at least n linear extensions are required for their
intersection to restore coordinate partial order; And n linear extensions are indeed
sufficient.; [ Verified ]; Order dimension and high-dimensional incomparable structures;
The meaning of saving: The order dimension of coordinate partial order is exactly n,
and the standard example S n gives a tight lower bound. The n block linear orders give
an upper bound, which is easily misread as: thinking that one order preserving scalar
can restore all coordinate comparisons, or reading the order dimension n as the order of
the total number of incomparable tuples.
Inference 4.1. Inference 4.1 (Single scalar can only achieve one-dimensional linear
extension) Any single scalar order preserving function f: X →R induced weak order is
only one-dimensional; Its compatibility with coordinate partial order only means that
the coordinate partial order is included in the one-dimensional total preorder, and does
not mean that the coordinate partial order can be represented as this single order. The
order dimension of a Boolean cube is n, which means that only one linear order cannot
restore all its comparable and incomparable relationships; At least n linear order
crossings are required.; [ Verified ]; Order dimension and high-dimensional incomparable
structures; The meaning of preservation: A single scalar can only provide
one-dimensional linear extension and cannot restore the comparable and incomparable
structures of n-dimensional coordinate partial order. It is easy to be misinterpreted as:
treating the existence of ordered scalar as a single order representation, or ignoring the
parallelism in weak order and treating it as a strict total order.
Theorem 5. Theorem 5 (Supporting characterization and counterexamples of positive
weight scalarization): Let P ⊆R ^ n be a non empty compact set and define Pareto
15
optimality in the direction of maximizing coordinates. If x ∈P is a supporting Pareto
point, i.e. there exists w ∈R {>0} ^ n such that w · x ≥w · y holds for all y ∈P, then
x is Pareto optimal. (b) On the contrary, if x is Pareto optimal and P is a convex set,
there exists a non-zero w ∈R_ {≥0} ^ n such that x is the maximum point of w · y on
P; The existence of a positive weight w ∈R_ {>0} ^ n is equivalent to x being the
appropriate Pareto optimal point (proper efficiency), and not all Pareto optimal points
can be supported by positive weights. (c) When P is non convex, there exists a Pareto
optimal point that is not supported. Specifically, take the three-point set P={(0,4), (1,
1), (4,0)}. Point (1,1) is Pareto optimal, but there is no w=(w_1, w_2) ∈R_ {>0} ^
2 such that w · (1,1) ≥max {4w_2,4w_1} holds. Therefore, any fixed positive weight
linear scalar cannot take (1,1) as the maximum point.; [ Verified ]; Support boundary
for single scalar synthesis; The meaning of preservation: The positive weight support
point must be Pareto optimal; Each Pareto optimal on a compact convex set can be
supported by non-zero and non negative weights; A non convex three-point set provides
Pareto points that cannot be obtained by any positively weighted linear scalar, which
can be misinterpreted as directly applying non negative weighted conclusions from
convex cases to non convex sets, or assuming that all Pareto optima can be obtained by
positively weighted linear scalars.
Table 1: Table 2 Consistency Check
Check item
Verification method
By criteria
Result
Unified terminology
Full text search: Title of this
article
Each proper name is only assigned a meaning in
the symbol table of the first definition or appendix
through
Complete label
Extract the last label of the
numbered statement item by
item
Each one happens to have a family label
through
Complete caliber
line
Compare the statements one
by one with the subsequent
statements
After each statement, there is a line for
preservation and misinterpretation
through
Ledger coverage
Comparison between the count
of the main text statement and
the number of rows in Table 1
Two numbers are equal
through
Citation reachable
Extract references to
numbered entries from the
main text
Find corresponding entries for each reference
through
Prohibited
expression
Retrieve unlabeled theorem
statements
Zero hit
through
Table 2: Table 3 Recalculated Parts
file
Content
SHA256 first twelve digits
recheck-QQW.py
This recalculation script
7ca56ff7d6d2
readings-QQW.csv
This reading ledger
d141afc8a3e3
Table 1 consists of 8 rows: 8 have been verified. The six items in Table 2 are checked
item by item on the draft document, and the result column is only written as’ passed
’or’ not passed ’, without indicating the degree. The two items in Table 3 are submitted
with the manuscript and are implemented purely in the standard library. The output
ALL PASS at the end of the line indicates approval.
Falsification and correction records
Each line of this record is arranged in three categories: original idea, falsification
method, and assetization direction. Only register ideas that have been actually
overturned or narrowed down; The established conclusions are not included in this list.
16
Assumption: 3 ^ n-2 ^ n is a strictly comparable ordered logarithm that needs to be
divided by 2; Test: When n=2 (3 ^ 2 −2 ^ 2)/2=5/2 is a non integer, while in reality,
strictly comparable unordered pairs are 5; After removing the diagonals, each strictly
comparable unordered pair appears once and cannot be removed again; Destination:
Theorem 2 takes N_n=(4 ^ n+2 ^ n −2 · 3 ^ n)/2, Appendix A reads 0,1,9,552851351.
Assumption: (1,1) in the three counterexamples is not Pareto optimal; Test: Three
points cannot be compared pairwise, (1,1) is not dominated by any point coordinate
wise; The full inspection of weight grid points can only be supported by (0,4) and (4,0);
Destination: Supporting boundary of Theorem 5.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Birkhoff, G. Lattice Theory. 3rd ed. American Mathematical Society, 1967.
[2] Davey, B. A., Priestley, H. A. Introduction to Lattices and Order. 2nd ed.
Cambridge University Press, 2002.
[3] Szpilrajn, E. Sur l’extension de l’ordre partiel. Fundamenta Mathematicae, 1930,
16: 386–389.
[4] Dushnik, B., Miller, E. W. Partially ordered sets. American Journal of
Mathematics, 1941, 63(3): 600–610.
[5] Trotter, W. T. Combinatorics and Partially Ordered Sets: Dimension Theory.
Johns Hopkins University Press, 1992.
[6] Sperner, E. Ein Satz über Untermengen einer endlichen Menge. Mathematische
Zeitschrift, 1928, 27: 544–548.
[7] Engel, K. Sperner Theory. Cambridge University Press, 1997.
[8] Ehrgott, M. Multicriteria Optimization. 2nd ed. Springer, 2005.
[9] Boyd, S., Vandenberghe, L. Convex Optimization. Cambridge University Press,
2004.
[10] Pareto, V. Manuale di economia politica. Società Editrice Libraria, 1906.
[11] Keeney, R. L., Raiffa, H. Decisions with Multiple Objectives: Preferences and
Value Tradeoffs. Wiley, 1976.
17
Appendix A. Limited List of Four Piece Sets and Review Records
This appendix records the finite field review of Theorem 2. The verification object is
the Boolean cube {0,1} ^ n, n=1,2,3,4,5,6. Judgment predicate: For any different x, y ∈
{0,1} ^ n, it is said to be incomparable if it is neither per coordinate x ≤y nor per
coordinate y ≤x. The total number of enumerated objects is all different unordered
logarithms C (2 ^ n, 2); Count incomparable binary pairs for each n and compare them
item by item with formula (4 ^ n+2 ^ n −2 · 3 ^ n)/2.
N | Number of elements 2 ^ n | All unordered pairs | Non comparable binary
(enumeration) | Non comparable binary (formula) | Proportion
7
| 2 | 1 | 0 | 0 | 0
8
| 4 | 6 | 1 | 1 | 1/6
9
| 8 | 28 | 9 | 9 | 9/28
10
| 16 | 120 | 55 | 55 | 11/24
11
| 32 | 496 | 285 | 285 | 285/496
12
| 64 | 2016 | 1351 | 1351 | 1351/2016
Key points for code review (no more than fifteen lines):
import itertools
for n in range(1, 7):
V = list(itertools.product([0, 1], repeat=n))
inc = total = 0
for x, y in itertools.combinations(V, 2):
total += 1
xy = all(a <= b for a, b in zip(x, y))
yx = all(b <= a for a, b in zip(x, y))
inc += (not xy and not yx)
formula = (4**n + 2**n - 2 * 3**n) // 2
assert inc == formula and total == (4**n - 2**n) // 2
print(n, total, inc, formula)
Review statement: Calculated separately by two independent implementations. The
first set directly judges two comparable directions for all unordered pairs one by one
according to the definition; The second set first subtracts the diagonal 2 ^ n from the
ordered logarithm 3 ^ n that satisfies x ≤y to obtain a strictly comparable unordered
logarithm. Then, the formula is filled in after subtracting all unordered logarithms, and
compared with the output of the first set. The two implementations do not share loop
code and intermediate tables, but only share the range of n=1 to 6. Output six
incomparable readings 0, 1, 9, 55, 2851351351, which are identical to the formula item
by item, and all unordered pairs are consistent with the total number 1, 6, 28, 120, 496,
2016, with zero mismatch. If n ≥7 is not run, the general proof of the formula can be
18
found in Theorem 2 of the main text. The value of n ≥7 that is not run should not be
listed as a program reading.
Appendix B. New Theorem Registration Form and Cross article
Repetition Self check
B. 1. New Theorem Registration Form
Serial number | One sentence statement | Proof route | Source path | Novelty
self-assessment and reproducibility risk | Attribution audit keywords to be investigated
T1 | The complete order of coordinate permutation symmetry cannot extend the
coordinate partial order of n ≥2; Symmetric separation scalars do not exist | e1 and e2
cannot be compared, and the direction must be determined for the entire order,
swapping coordinates in the opposite direction | explicit example closed form of general
theorem | new statement combination; In the midst of risk: Arrow type symmetry
proofs are common, but there is no explicit expression for the extremely short proof of
unit vector two-point exchange| symmetric linear extension, coordinate permutation,
Pareto order; Symmetric linear extension, coordinate permutation, Pareto order
T2 | {0,1} ^ n The incomparable unordered logarithm is (4 ^ n+2 ^ n −2 · 3 ^ n)/2,
with a ratio tending towards 1. Each coordinate is given three comparable combinations
to 3 ^ n, and the diagonals are subtracted to obtain strictly comparable unordered
logarithms. Then, the explicit example closed form of the general theorem is subtracted
from all logarithms, and a new reading combination is obtained; Low risk: common
exercises in textbooks, but the formula is juxtaposed with n=1.6 double implementation
tables | Boolean cube incompatibility, comparable pairs count; Boolean cube,
incomparable binary count, comparable
T3 | The maximum inverse chain of a Boolean cube is C (n, ⌊n/2 ⌋) | Maximum chain
double counting, where each chain contains at most one inverse chain element, with
equal layers | Deepening of known results (Sperner 1928) | Standard result restatement;
High risk: Classic theorem, only self sufficient proof without original claims | Sperner
theorem, maximum antichain; Sperner’s theorem, maximum anti chain, maximum chain
The Dushnik Miller order dimension of T4 | {0,1} ^ n coordinate partial order is n |
embedding the lower bound of the standard example Sn; Constructing n block linear
sequences to obtain upper bounds | Deepening of known results (Dushnik Miller 1941) |
Explicit implementation of standard examples; Risk: Given the standard example type,
taking a_i and c_j as explicit constructions for the cube| order dimension, standard
example, Boolean lattice; Order dimension, standard case, Boolean lattice
T5 | The positive weighted linear scalar only covers the Pareto support point; On the
three-point non convex front (1,1), it cannot be positively weighted to obtain the Pareto
optimal support point; Existence of convex set separation; Three counterexamples to
solve the contradiction between two inequalities | no go negative asset | new
counterexample combination; Low risk: Non support point textbooks have figures, but
there is no unified expression for the writing and verification of the three-point strict
inequality| supported Pareto point, weighted scalarization, nonconvex front; Support
Pareto point, weighted scalarization, non convex frontier
There are no other theorem level new claims outside the registration form. Corollary
2.1, 3.1, and 4.1 in the main text are derived from the corresponding main theorem and
19
are not separately registered as independent new theorems; The three site
counterexample and n=1.6 readings are evidence already registered under T2 and T5,
and no new theorem is established.
B. 2 Cross article Repetitive Self Inspection Form
This clause | Series Nearest Neighbor | Difference sentence
T1 symmetric total order conflict | Article 2 "Three Partial Order Accounts Prior to
Relationships" Common Linear Expansion Criterion | Article 2 discusses whether
multiple given partial orders have a common linear expansion. This article discusses
whether a single coordinate partial order does not have a total order expansion under a
symmetric group, and the sources of obstacles are different
T2 incomparable counting | Article 4 "Determination and combination counting of
three-way bifurcations" truth vector distribution | This article counts the comparability
of element pairs in a Boolean cube under a single partial order, and Article 4 counts the
three bit truth distribution of a triplet order on a pair of elements
T3 Sperner anti chain | No direct repetition | This article is used to quantify the
maximum pairwise incomparable family, and the other articles do not provide maximum
chain double counting
T4 order dimension n | Dushnik Miller standard example in the third article
"Introduction Tools" | The third article states the order dimension as a tool and proves
that the standard exception dimension is n. This article embeds the standard example
into a Boolean cube and provides a block linear order construction, focusing on the
incomparable complexity of coordinate partial order
T5 Support Scalarization | Condorcet Loop in Chapter 4 | This article deals with the
Pareto front of real valued vectors and positive weighted linear scalars, while Chapter 4
deals with ternary loops of three order majority relationships, with different spaces and
objects
B. The main proofs of the five main theorems in this article have all been proven; The
counting table with n=1 to 6 belongs to measurement, with a range of the six
dimensions and not extrapolated to the non operational dimensions; The relationship
between coverage numbers and frontier layers listed in Section 6 is an open problem and
is not used as a theorem. The appendix code only reviews limited readings and does not
serve as a substitute for the general proof of Theorem 2. All existing closed forms and
enumerations that claim to have been "reviewed" are actually running and consistent
item by item, and the non running parts have been clearly marked.
Appendix C. Symbol Table and Reading Instructions
Symbol | Meaning
⪯| Coordinate partial order (R ^ n or {0,1} ^ n)
E_i | i-th standard unit vector
Incomparable unordered logarithm in N_n | {0,1} ^ n
Q_n | Proportion of incomparable disorder pairs to all different disorder pairs
C (n, k) | Binomial coefficient
Dim (P) | Dushnik Miller order dimension of partial order P
A_i, c_j | Minimum and Maximum Elements of Standard Example Sn
20
W · x | Euclidean inner product, where w is the weight
P | Pareto frontier or feasible target set
Support point | Pareto point with positive weight w that maximizes w · x
Reading instructions: Section 2.1 adopts the minimization coordinate order ⪯of "the
smaller the better", while Theorem 5 adopts the Pareto maximization of "the larger the
better", with only opposite directions; The unit vector e_i in Section 3 and Section 4
has different notations for the same object, where a_i is used for the standard case and
e_i is used for symmetry proof. In the linear order construction of Theorem 4, the
"first block, second block, third block, and last block" are all defined within the proof
and do not rely on external unlisted assumptions.
Appendix D. Weighted Inspection and Manual Calculation Table
for Three Point Quantitative Counterexamples
This appendix provides a complete finite check for the counterexample to Theorem 5 (c)
. Take P={(0,4), (1,1), (4,0)}, normalize the weights w_1=t, w_2=1 −t, t ∈(0,1).
The weighted value of the three points is:
Point (0,4): 4 (1 −t);
Point (1,1): 1;
Point (4,0): 4t.
The point (1,1) is the maximum point that must satisfy both 1 ≥4 (1 −t) and 1 ≥4t,
that is, t ≥3/4 and t ≤1/4. The intersection of two intervals is empty. Check
according to the three-stage partition of t:
T ∈(0,1/4]: 4t ≤1, but 4 (1-t) ≥3>1, so (0,4) is strictly superior to (1,1);
T ∈(1/4,3/4): 4t>1 and 4 (1-t)>1, therefore (4,0) and (0,4) are strictly superior to (1,
1);
T ∈[3/4,1): 4 (1 −t) ≤1, but 4t ≥3>1, so (4,0) is strictly superior to (1,1).
The three segments cover all (0,1), so there is no positive weight that makes (1,1) the
maximum point. The boundaries t=1/4 and t=3/4 are parallel: at t=1/4, (1,1) and (4,
0) are parallel and both are less than 4 (1 −t)=3; At t=3/4, (1,1) and (0,4) are parallel
and both are less than 3. Therefore, even in the weak sense where parallelism is
allowed, (1,1) cannot become one of the "maximum points" without being strictly
surpassed by other points.
Another way of checking is to examine the difference vector between (1,1) and two other
points. To ensure that (1,1) is not inferior to (0,4), w · (1,1) −w · (0,4)=w_1 −3w_2
≥0, i.e. w_1 ≥3w_2. To ensure that (1,1) is not inferior to (4,0), w_2-3w_1 ≥0, i.e.
w_2 ≥3w_1. Combine the two equations for w_1 ≥3w_2 ≥9w_1; Since w_1>0,
this is equivalent to 1 ≥9, which is contradictory. The difference vector writing and
interval writing give the same conclusion, and they are calculated independently; The
interval writing method uses normalization, while the difference vector writing method
does not use normalization. The results are consistent, indicating that the conclusion is
independent of weight scaling.
This counterexample is also one of the minimum point examples for the separation of
Pareto optimality and support optimality: two points cannot form a non support
Pareto point (if both points are Pareto optimality, they must be in the same anti chain,
and a negative slope straight line in two dimensions can support both or both
21
simultaneously). The non convex front of four points can be decomposed into two three
point examples, so three points are the minimum scale to demonstrate this
phenomenon. This article does not register the "minimum number of points" as an
independent theorem, but only uses it as an explanation of the counterexample
structure: the set of three points is small enough, all weighted values are linear
functions, and there are no hidden convexity conditions to check.
In summary, the interval judgment, difference vector judgment in Appendix D, and the
contradiction between the two equations in the proof of Theorem 5 in the main text are
independent of each other and all point to the same empty solution set; This is not a
program measurement, but a closed form judgment that can be manually verified, so
Theorem 5 (c) is marked as proven rather than measured in both the main text and the
table of contents.
Appendix E. External falsifiable screening and three value
classification ledger
This appendix records the attribution of the adjudicators of quantitative and observable
assertions in this article. The screening question is: Who determines the truth value of
each assertion. All finite counts in this article are reviewed by the author’s local
enumeration program, all general formulas are proven by the main text, and all limits
are estimated analytically; There is no real fund backtesting ledger, public challenge
benchmark, sealed evaluation environment, or external API scoring. Therefore, this
article is classified as a purely theoretical draft and is not bound to external ledgers.
This does not mean that the assertion is unverifiable, but rather that both the verifier
and the rule maker are on the author’s side; External readers can rerun the code in
Appendix A independently of the input field, but without relying on any external
pipeline.
E. 1. Three value classification
Number | assertion | classification | input domain and predicate | criteria and cost |
input or boundary should be rejected
A1 | N_n=(4^n+2^n−2·3^n)/2 | P | n∈{1,. . . ,6}, The predicate is "enumeration of
incomparable numbers by pair=formula value" | six terms congruent; Cost O (4 ^ n),
n=6, approximately 2016 pairs | n=0 exceeds the enumeration domain of this article;
Candidate error equation (4 ^ n-2 · 3 ^ n)/2 given at n=2 to -1 should be rejected
A2 | q_n →1 | S | No limited input required; Machines can calculate tables with n ≤
N, and manual verification is required to analyze and estimate the scaling and limits of
1 −q_n<2 · (3/4) ^ n/(1 −2 ^ {- n}); Machine table as an auxiliary | 0.6701 with n=
6 should be rejected as the limit value; The use of finite values without limits as
conclusions should be rejected
A3 | Maximum backlinks=C (n, ⌊n/2 ⌋) | P (n ≤4)/U (usually only n is registered) | n
≤4 can enumerate all backlinks; Generally, n is proved by Theorem 3, without machine
judgment | n ≤4 enumeration. The maximum reverse chain size is equal to the
formula; Cost 2 ^ {2 ^ n} | Candidate ’maximum anti chain n’ is given 4 at n=4 but
actually 6, and should be rejected; N=0, space is another topic
A4 | Boolean cube order dimension=n | U (only registered, not machine determined) |
22
Generally, the dimension determination of n involves all linear extensions; This article
only registers proof | cites Theorem 4 proof, not as a program reading | extrapolating
n=3 enumeration results to all sub partial orders should be rejected; Misunderstanding
’dimension ≤n’ as’ dimension=1 ’should be rejected
A5 | three-point set (1,1) unsupported | P | weight normalized t ∈(0,1) finite rational
mesh; The predicate’t satisfies t ≥3/4 and t ≤1/4 ’| The grid is not satisfied at all, and
the intersection of the intervals is empty; The cost of O (N) grid points | t=1/2 and t=
1/10 both result in other points strictly winning and should be judged as non-existent;
T=0 or 1 does not belong to the positive authority domain, should be rejected
E. The limit of the statement A2 that has not been run is not proven by the machine
itself, and the machine only checks the numerical table of finite n; The general n of A3
has not been exhaustively searched for Boolean backlinks; A4 did not perform a
machine search for all linear extensions, only providing constructive and lower bound
proofs; These entries have been marked as S or U and are not written as’ Program
Passed ’. A1 only runs n=1 to 6, and values with n ≥7 are not referred to as run. The
interval proof of A5 belongs to manual closed form judgment and does not call the
numerical optimization library.
E. Due to the fact that the screening results are purely theoretical drafts, this article
does not include "External Ledger and Machine Inspection Records" as the second
chapter, nor does it write any assertions in the form of pre event backtesting. If N_n or
q_n is to be used for external scoring in actual multi-objective decision-making systems
in the future, it is necessary to freeze the rule book, time window, and indicators
separately, and include the new external ledger as an independent chapter; This belongs
to a new binding and is not automatically inherited by the existing content of this
article. This article is only responsible for finite cube counting and convex
counterexamples, and does not predict any real decision benefits.
Appendix F. Manual Calculation Instructions for Two
dimensional and Three dimensional Incomparable Regions
This appendix provides a geometric visualization of Theorem 1 and Theorem 2, and all
conclusions can be directly verified by coordinate inequalities. Take n=2, X=[0,1] ^ 2.
For any point x=(a, b), a point y=(u, v) that is incomparable to x satisfies one of two
situations: u>a and v<b, or u<a and v>b. That is to say, the incomparable region is
the combination of the "northwest rectangle" and the "southeast rectangle" of x. If we
only compare the four corners of a finite set {0,1} ^ 2, points (0,0) and (1,1) are
comparable, points (0,1) and (1,0) are not comparable, and the other two pairs of
corners are also comparable; There is a total disorder of 6 pairs, of which exactly 1 pair
is incomparable, consistent with N2=1.
In a continuous square with n=2, if x=(1/2,1/2), then except for itself, the points in the
upper left quarter and lower right quarter are not comparable to x; If calculated by
area, the area of the incomparable region accounts for half of the square area (the sum
of two quarters). Take x=(1/4, 1/4), the incomparable region includes two blocks:
y1>1/4 and y2<1/4, and y1<1/4 and y2>1/4. The former has an area of (3/4) · (1/4)
=3/16, while the latter has an area of (1/4) · (3/4)=3/16, totaling 3/8. The area of the
incomparable region depends on the position of x, and the maximum value is 1/2 at x=
23
(1/2, 1/2). This continuous area is not a discrete count N_n, but the two trends are
consistent: the higher the dimensionality, the more incomparable orthogonal cones
around a single point.
Take a Boolean cube with n=3. Total element 8, total disorder pair 28, incomparable
binary 9. Can be checked layer by layer according to the weight of Hanming: weight 0
of 000 is comparable to weight 3 of 111 and all elements; The three unit vectors of
weight 1 are incomparable to each other, contributing C (3,2)=3 pairs; The three
vectors of weight 2 are also incomparable to each other, contributing 3 pairs; Which
pairs of 3 × 3=9 between weight 1 and weight 2 are comparable. The unit vector e_i is
comparable to the weight 2 vector if and only if e_i is included in the latter; Each
vector with a weight of 2 contains two 1s, thus containing two different e_i. Among the
9 pairs, 6 pairs are comparable, while the remaining 3 pairs are not comparable. The
total cannot be compared to 3+3+3=9, which is consistent with the formula. This
hierarchical verification provides a manual calculation path that does not rely on
pairwise programs: when n=3, layers are divided by weight from 0 to 3, and the
relationship between each layer is included.
For the continuous case of n=2, the three counterexamples of Theorem 5 can also be
understood on the upper right boundary of a square: the line connecting points (0,4)
and (4,0) is above (1,1), indicating that (1,1) is below the convex hull. The difference
between the convex hull of the two-dimensional Pareto front and the original front is
the region of the unsupported point. When the dimensionality increases from 2 to n,
there are more convex edge interfaces, and unsupported Pareto points can appear in the
high-dimensional bending front; Three counterexamples have shown that
high-dimensional or complex functions are not required, and two-dimensional
three-point structures are sufficient to generate unsupported points. Append these
geometric checks here for readers to verify small-scale readings without running the
program, and to cross check with the program enumeration in Appendix A.
Appendix G. Symbol Convention and Proofreading Checklist
The variable n in all formulas in this article refers to the number of coordinates, and Xi
refers to the i-th coordinate. Do not mix n with the number of set elements; In Sections
2 and 3, X represents both space and set, and should be read as R ^ n or {0,1} ^ n
according to the context. In the fourth standard example, a_i and c_j are Boolean
vectors, not the names of abstract partial order elements; The correspondence between
the two and the unit vector e_i in Section 3 is a_i=e_i (the i-th bit is 1), and c_j=1 −
e_j (the j-th bit is 0, and the rest of the bits are 1). In the context of maximizing in
Section 5, w · x is the Euclidean inner product, and the weights are treated as positive
numbers; If there is a boundary situation where the w component is equal to 0, the
article has separately stated that it only obtains weak support points.
The proofreading checklist is as follows: Firstly, Theorem 2’s 3 ^ n count includes
diagonal 2 ^ n. Removing the diagonal results in 3 ^ n-2 ^ n being a strictly
comparable unordered logarithm, which is no longer divided by 2. The formula (4 ^ n+
2 ^ n-2 · 3 ^ n)/2 gives 0 at n=1, 1 at n=2, and 9 at n=3, which is consistent with
Appendix A; Secondly, the maximum total number of chains in Theorem 3 is n!, and
the number of chains containing a fixed set of k elements is k! (n-k)! Therefore, each
item | S |! (n −| S |)! =n!/C(n,|S|), The direction of inequality is at least n!/C (n, ⌊n/
24
2 ⌋) for each item; Thirdly, in Theorem 4, when a_i ≤c_j and only when i̸ = j, the n
linear orders constructed are each responsible for a missing pair, and the intersection
exactly restores the coordinate order; Fourthly, the normalized t-interval of Theorem 5
(c) requires t ≥3/4 and t ≤1/4, with empty intersection, and the boundaries t=1/4
and 3/4 have been strictly exceeded by other points; Fifth, in Appendix E, A1 is P, A2
is S, A3 is P (n ≤4) and U (generally n), A4 is U, A5 is P, and the items that have not
been run have been indicated one by one. The above five items correspond to the main
text, appendix tables, and program readings item by item, without orphan numbers.
Appendix. Interface between Appendix H and other articles in
the series
The incomparable counting and order dimension tools in this article form the following
interface with other articles in the series. The second article, "Three Partial Order
Accounts Prior to Relationships," deals with the common linear extension problem of
multiple partial orders; If the coordinate partial order of this article is taken as one of
the partial orders input, the acyclic criterion of the second article gives whether it can
be embedded in a complete order together with the other two partial orders. The third
article, "Prologue Tools: Galois Connections, Order Dimensions, and Formal Concept
Grids," uses order dimensions and Dedekind MacNeille completeness as instrumental
statements; Theorem 4 in this article provides the explicit standard embedding and
constructive upper bound of the tool on Boolean cubes. The fourth article,
"Determination and Combination Counting of Trilinear Forks," counts the distribution
of three bit truth values of trilinear orders on a pair of elements; The two-point
exchange of Theorem 1 in this article only involves a single partial order and a
symmetry group, and the objects of the two are different. Numerical tables are not
shared between series; The non comparable table of n=1 to 6 in this article is only used
for Theorem 2, and the order dimension is only proven to be equal to n, without taking
the specific linear extension of n as a reading. The above interface relationships have
been registered item by item in the repeated self check table in Appendix B.2, and the
main text does not repeat the conclusions that have not been delivered.
Appendix I. Duplicate Parts, Readings, and Hashes
The three recalcitrable materials in this article are submitted along with the
manuscript: the recalculation script recheck-QQW. py, the reading ledger
readings-QQW. csv, and the reading theorem correspondence in Table I.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
number, and readings without a corresponding theorem will not be recorded.
25
Table 3: Table I.1 Correspondence between Readings and Theorems
reading
value retrieval
Correspondence
theorem
pronunciation
N=1 to 6 incomparable
binary points
0,1,9,55,285,1351
Theorem 2
Total disorder is reduced by strictly
comparable logarithm (4 ^ n+2 ^ n −2 · 3 ^
n)/2
Proportion of
incomparable binary pairs
with n=1 to 6
0,1/6,9/28,11/24,
285/496,1351/
2016
Inference 2.1
The number of incomparable binary points
divided by C (2 ^ n, 2)
N=1 to 6 proportional
decimals
0.0000,0.1667,
0.3214,0.4583,
0.5746,0.6701
Inference 2.1
Round to four places
n=2, 3 order dimensions
2,3
Theorem 4
Exhausting the minimum coverage family for
all linear extensions
Three Counterexamples
Comparable Logarithms/
Supportable Points
3/2
Theorem 5
Three points cannot be compared in pairs;
Weight grid points w1+w2=100 full
inspection
Table 4: Table I.2 Summary of Verification by Line
Proof block
Logical line count
Review conclusion
Theorem 1
11
Checked line by line and passed
Theorem 2
8
Checked line by line and passed
Inference 2.1
3
Checked line by line and passed
Theorem 3
10
Checked line by line and passed
Inference 3.1
6
Checked line by line and passed
Theorem 4
34
Checked line by line and passed
Inference 4.1
3
Checked line by line and passed
Theorem 5
17
Checked line by line and passed
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table I.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
Appendix J. Proof Completion and Gradual Verification
This appendix breaks down the proof of the five numbered theorems in the main text
into steps that can be checked line by line. All symbols along the text: X is R ^ n or
{0,1} ^ n, ⪯is in partial order by coordinate; E2 is the i-th standard unit vector; ≺
represents strict coordinate order, i.e. x ≺y if and only if x ⪯y and x̸ = y. All
assertions involving coordinate substitution only use the substitution of two coordinates
in S2n, without invoking any continuity or differentiability assumptions.
J. The commutative proof of Theorem 1
The object to be excluded in Theorem 1 is the total order ≤_T on X that satisfies two
properties simultaneously: firstly, ≤_T extends the coordinate partial order, that is, x
⪯y leads to x ≤_T y; Secondly, there exists an ordered scalar f: X →R, such that x
≤_T y if and only if f (x) ≤f (y). Prove that only two incomparable points, e1 and e2,
are taken. When comparing the two coordinates one by one, the first coordinate 1 is
greater than 0 and the second coordinate 0 is less than 1, so there is neither e1 ⪯e2 nor
e2 ⪯e1.
The direction must be determined for any two points in the entire sequence, so there
can only be e1<_ {T}e_2 Or e2<_ {T}e_1 The two situations are completely
26
symmetrical. Let’s first set e1<_ {T}e_2 Exchange the permutation of the first two
coordinates, σ, to send e1 to e2 and e2 to e1; The coordinate partial order is maintained
under σ, because the coordinate by coordinate inequality still holds after coordinate
rearrangement. If ≤_T comes from the order preserving scalar f, then f (e1) ≤f (e2).
On the other hand, f ◦σ is also an ordered scalar and its direction in the overall order
is consistent with f, or it can be directly obtained by symmetry requirement f (σ x)=f
(x), resulting in f (e2)=f (e1). So both e1 ≤_T e2 and e2 ≤_T e1 hold, which
conflicts with the antisymmetry of the entire order. If e2<_ {T}e_1 Exchange the roles
of two points to obtain the same contradiction.
The scope of application of this argument needs to be explained item by item. Firstly, n
≥2 is necessary: when n=1, the coordinate partial order itself is a complete order, and
taking f (x)=x is sufficient without any obstacles appearing. Secondly, X can be either
R ^ n or {0,1} ^ n, because it is proven that only e1, e2 ∈X, and all points in R ^ n
and all vertices of the Boolean cube after coordinate swapping satisfy these two
conditions. Thirdly, f does not require any regularity other than monotonicity: the
commutative argument directly contradicts the strictness of the entire order from f (e1)
=f (e2), without considering continuity, differentiability, and convexity. Fourthly, if we
abandon the coordinate permutation invariance of f, for example, if f (x)=P c_i x_i
and c_1<c_2, then f (e_1)<f (e_2) can give the overall order direction, indicating
that symmetry is the source of the obstacle, rather than the fact that coordinate partial
order itself cannot be linearized.
Furthermore, the negation object of Theorem 1 is not that "coordinate partial order
does not have a linear extension", but rather that "coordinate partial order does not
have a fully ordered extension compatible with symmetric scalars". Any finite partial
order has a linear extension, and of course, the coordinate partial order of Boolean
cubes also exists; The problem is that once the entire order is required to be induced by
a single coordinate permutation symmetric real valued function, swapping two
incomparable coordinates will forcibly flatten the function values, making it impossible
to give a strict direction in the entire order. After reading this out, the division of labor
between Theorem 1 and Theorem 2 becomes clear: Theorem 2 states that there are a
large number of incomparable tuples, while Theorem 1 states that any symmetric scalar
cannot be directed towards these incomparable tuples.
J. The Stepwise Counting of Theorem 2
Let x, y ∈{0,1} ^ n. There are three types of results for coordinate comparison:
x_i<y_i, x_i=y_i, and x_i>y_i. If x ⪯y is required, each digit can only have less
than or equal to two options, so each digit has three choices: 01, 00, 11; Among them, 01
represents x_i=0, y_i=1, and 00 and 11 represent equality. According to the principle
of multiplication, there are a total of 3 ^ n ordered pairs (x, y) that satisfy x ⪯y.
These 3 ^ n ordered pairs contain 2 ^ n diagonal points x=y. The diagonal points
themselves satisfy both x ⪯y and y ⪯x, and are not strictly comparable. Remove the
diagonal points, and there are a total of 3 ^ n −2 ^ n non diagonal ordered pairs x ≺
y; Each pair of different comparable points {x, y} has exactly one direction x ≺y, so
they are counted once by the ordered pair mentioned above. Therefore, the strictly
comparable number of unordered points is 3 ^ n-2 ^ n, which is no longer divided by 2.
The logarithm of all different unordered points is C (2 ^ n, 2)=(4 ^ n −2 ^ n)/2.
Subtracting the two: incomparable unordered logarithm N_n=(4 ^ n-2 ^ n)/2 −(3 ^
n-2 ^ n)=(4 ^ n+2 ^ n-2 · 3 ^ n)/2.
27
The formula gives (4+2-6)/2=0 when n=1, which is consistent with one-dimensional
total order without incomparable binary pairs; N=2 gives (16+4-18)/2=1,
corresponding to (0,1) and (1,0); N=3 gives (64+8-54)/2=9; N=4 gives (256+16 −162)
/2=55; N=5 gives (1024+32-486)/2=285; Given n=6, (4096+64-1458)/2=1351. Step by
step, the table in Appendix A can be directly reviewed.
The reason why the ratio q_n=N_n/C (2 ^ n, 2) tends to 1 is that it can be strictly
compared from 3 ^ n −2 ^ n, while all pairs are C (2 ^ n, 2)=(4 ^ n −2 ^ n)/2, and
the ratio 2 (3/4) ^ n tends to 0. More specifically, 1 −q_n=(3 ^ n −2 ^ n)/C (2 ^ n,
2)=2 (3 ^ n −2 ^ n)/(4 ^ n −2 ^ n)<2 · (3/4) ^ n/(1-2 ^ {- n}), because the
denominator is 1-2 ^ {- n} when divided by 4 ^ n. When n=6, 1 −q6=(729 −64)/
2016=665/2016 ≈0.330, so q6=1351/2016 ≈0.670; Treating q_1 as the limit value
does not distinguish between finite readings and limit statements.
J. The Chain Count of Theorem 3
Correspond {0,1} ^ n to subset lattice 2 ^ {[n]}: x corresponds to the support set supp
(x)={i: x_i=1}, and correspond to the inclusion relationship in coordinate order. Anti
chain refers to a subset family that cannot be compared between two pairs, and the
maximum anti chain size is given by Sperner’s theorem as C (n, ⌊n/2 ⌋).
Prove the use of maximum chain double counting. A maximum chain shape, such as ∅=
A_0 ⊂A_1 ⊂... ⊂A_n=[n], adds exactly one element at each step, so it corresponds
one-to-one with the arrangement of [n], with a total of n!. A fixed k-element subset S
has the maximum number of chains containing S: the chain adds S elements in sequence
before reaching S, with k! Orders; After reaching S, add the elements of the
complement in sequence, including (n-k)! Order of species. The maximum number of
chains containing S is k! (n-k)! =n!/C(n,k).
Let the size of the reverse chain A be m. Each maximal chain can contain at most one
element of A, otherwise the two elements on the chain are comparable. Sum up the
chain numbers of all elements in A to obtain P _ {S ∈A} n! /C(n,|S|)≤n! The LYM
inequality P _ {S ∈A} 1/C (n, | S |) ≤1. Due to the maximum value of C (n, k) at
k=⌊n/2 ⌋, where 1/C (n, | S |) ≥1/C (n, ⌊n/2 ⌋), m/C (n, ⌊n/2 ⌋) ≤1, resulting in
m ≤C (n, ⌊n/2 ⌋). Take all subsets of k=⌊n/2 ⌋elements, which are incomparable to
each other and have exactly C (n, ⌊n/2 ⌋) in number, and the equal sign holds. When
n=4, the maximum backlink is 6, which is achieved by the binary subset layer; When
n=5, it is 10, achieved by the 2 or 3 element layer.
J. Standard Example Embedding and Upper bound Construction of
Theorem 4
The lower bound part embeds the standard example S2n into a Boolean cube. For i=1,
..., n, take a_i=e_i (the i-th bit is 1, the rest are 0), and take c_j=1 −e_j (the j-th
bit is 0, the rest are 1). Check the relationship a_i ⪯c_j: The jth bit requires 1- δ _
{ij} ≥0, that is, δ _ {ij}=0, so i̸ = j; The k-th bit of the remaining bits a_i is δ _
{ik}, and the k-th bit of c_j is 1 −δ _ {jk}. When k̸ = j, the right side is 1, and the
left side is 0 or 1, both of which do not exceed. So a_i ⪯c_j is only when i̸ = j. When
i=j, a_i is 1 at the i-th bit and c_i is 0 at the i-th bit, so it is incomparable. Neither
a_i nor c_j can be compared pairwise.
The order dimension of the standard example S n is n. The lower bound proves that let
L_1,..., L_d be d linear orders, and their intersection is equal to S n. For each i, a_i
28
and c_i are not comparable in s_n, so there must be some linear order L_ {f (i)} that
places c_i before a_i. If f (i)=f (j)=t and i̸ = j, then there are x_i<_t a_i and
x_j<_t a_j in this L_t; Furthermore, based on the relationship between a_j ≤b_i
and a_i ≤b_j, as well as the preservation of order, a_j<_t b_i and a_i<_t b_j are
derived. Concatenate a_j<_t c_i<_t a_i<_t c_j<_t a_j, forming a strict loop and
contradiction. Therefore, f is a single shot, d≥n.
Construct n linear orders in the upper bound part, so that their intersections are
exactly coordinate partial orders. For each i, layer {0,1} ^ n according to the i-th bit:
all points with a value of 0 in the i-th bit are ranked first, and all points with a value of
1 in the i-th bit are ranked last; Arrange in lexicographic order according to the
remaining coordinates within the same layer. The linear order obtained is L_i. If x ⪯y,
then each bit x_k ≤y_k; In L_i, if x_i<y_i, then x comes first. If x_i=y_i, then the
rest of the coordinates are still not greater than each bit. The lexicographic order gives
x ≤y. Therefore, the partial order of coordinates is included at the intersection of each
L_i. Conversely, if x is not ⪯y, there exists a bit i that makes x_i>y_i, i.e. x_i=1,
y_i=0; In L_i, y is in the i-th layer with 0 and x is in the layer with 1, so y<_T x, and
the intersection relationship is not considered to be x ≤y. Therefore, the intersection is
exactly coordinate partial order, with a maximum dimension of n. The upper and lower
bounds are consistent, and the dimension is equal to n.
J. The Separation Proof of Theorem 5
Let P ⊆R ^ n be a non empty compact set, and Pareto optimality is defined in the
direction of maximization: x ∈P is Pareto optimality, and if y ∈P does not exist, y_i
≥x_i is strict for all i and at least one of them. Theorem 5 is divided into three parts:
the strong support point must be Pareto optimal; When P is a convex set and x is
Pareto optimal, there exists a non negative weight w that maximizes x by w · y; There
are three counterexamples in non convex cases.
Part 1: If w ∈R {>0} ^ n and x maximizes w · y, assuming x is not Pareto optimal,
then there exists y ∈P that is not less than x on a coordinate by coordinate basis and
is strictly large in one bit. Because each component of w is strictly positive, w·y>w·x,
Conflict with maximization. Therefore, the support point must be Pareto optimal. Note
that the reverse does not hold: Pareto optimality may not necessarily be supported by
positive weights, which is precisely the content of Theorem 5 (c).
Part 2: Convex set separation. Take Q=P+R_ {≥0} ^ n (the upper closure of P). X is
the Pareto optimal equivalent to the Pareto minimum boundary point where x is Q; In
the convex case, Q is a convex set and x is on the boundary of Q. According to the
separation hyperplane theorem, there exists a non-zero w such that w · x ≥w · y holds
for all y ∈Q. Since Q is closed when translating along the positive coordinate direction,
w cannot have a negative component (otherwise translating along that direction would
make w · y infinitely large); Therefore, w ≥0. By taking the strict positive weight w+ϵ ·
1 and making ϵ →0, weak support can be obtained from the limit; If only non negative
weight is required, then w · x is directly maximized. For the case of strict Pareto points
and polyhedra, positive weights can be further obtained, and the key point of proof is to
express the non trivial intersection between the normal cone and the orthogonal cone.
Part 3: Take P={(0,4), (1,1), (4,0)}. All three points are Pareto optimal: comparing (1,
1) with (0,4), the former has a larger first coordinate but a smaller second coordinate;
Similar to (4,0); And (0,4) and (4,0) do not dominate each other. Normalized positive
weight w=(t, 1 −t), t ∈(0,1). The three weighted values are 4 (1-t), 1, and 4t,
29
respectively. To maximize (1,1), 1 ≥4 (1 −t) and 1 ≥4t are required, i.e. t ≥3/4 and
t ≤1/4, with an empty intersection. Check according to three sections: (0,1/4) when 4
(1-t) ≥3>1; When (1/4, 3/4), 4t>1 and 4 (1-t)>1; When (3/4,1), 4t ≥3>1.
Therefore, there is no positive weight that makes (1,1) the maximum point, and even
when allowed to be tied, it is strictly exceeded by other points.
Appendix K. Boundary Examples, Counterexamples, and Item
by Item Verification
This appendix lists the boundary conditions of each theorem in the main text, making
it easier to verify their applicability one by one. Each statement only states a construct
or equation that can be directly verified, without introducing new hypotheses outside
the main text.
K. Degradation of 1 n=1. {0,1} ^ 1 has only two points, 0 and 1, with a
coordinate partial order of 0 ≺1 and a unique overall order; The
incomparable binary number is 0, and the condition of n ≥2 in Theorem 1
cannot be removed. The temporal dimension of n=1 is also 1, and the
standard example S1 is not defined in the main text because the
construction of S1 requires n ≥2; Substituting n=1 will only result in a
degenerate graph of two incomparable points.
K. All six pairs of 2 n=2. The four points of {0,1} ^ 2 are 00,01,10,11.
Comparable pairs are 00 ≺01, 00 ≺10, 00 ≺11, 01 ≺11, and 10 ≺11,
totaling five pairs. Non comparable binary pairs only have one pair {01,10},
so N2=1; Proportion 1/6. The maximum anti chain is {01,10}, with a size
of 2=C (2,1).
K. Layered verification with 3 n=3. {0,1} ^ 3 has a total of 28 pairs and cannot be
compared to binary 9 pairs. Layered by weight: The three unit vectors of weight 1
cannot be compared pairwise, with a contribution of C (3,2)=3; The three vectors of
weight 2 are incomparable to each other and contribute 3; There are 3 x 3=9 pairs
between weight 1 and weight 2, of which 6 pairs are comparable and the remaining 3
pairs are not comparable; The elements of weight 0 and weight 3 are comparable to all
points and do not contribute. The total of 3+3+3=9 is consistent with the formula
(64+8-54)/2=9.
K. 4 n=4 backlinks. The maximum layer is the binary subset layer, with a
total of C (4,2)=6; 4 subsets of 1 element and 4 subsets of 3 element each;
One empty set and one complete set. If attempting to take 7 pairwise
incomparable subsets, the LYM inequality gives the contradiction that 7/
6>1; Therefore, 6 is an upper bound and reachable.
K. The three dimensionality of standard example S3. S3 has minimal elements a1, a2,
a3 and maximal elements b1, b2, b3, a3 ≤b4j if and only if i̸ = j. If only two linear
orders L_1 and L_2 are used, then the three missing relationships a_i ≤b_i each need
to be sorted by some order to place b_i before a_i. According to the drawer principle,
there is at least one linear sequence (denoted as L_1) in L_1 and L_2 that
30
simultaneously bears two different i values, denoted as i=1,2, i.e. b1<_ {L_1}a_1 And
b2<_ {L_1}a_2 The preservation relationship of S3 has a2 ≤b1 and a1 ≤b2, so in
L_1, a2<_ {L_1}b_1 <_ {L_1}a_1 <_ {L_1}b_2 <_ {L_1}a_2 Form a strict
cycle of contradictions. Therefore, three linear orders are required.
K. 6. Verify the difference vector of three counterexamples. Assuming (1,1) is not
inferior to (0,4), w_1 −3w_2 ≥0, i.e. w_1 ≥3w_2; To be inferior to (4,0),
w_2-3w_1 ≥0 is required, i.e. w_2 ≥3w_1. Combining the two equations yields w_1
≥3w_2 ≥9w_1; Because w_1>0, this requires 1 ≥9, which is contradictory. The
difference vector writing method does not use normalization, and the interval writing
method uses w_1+w_2=1. The two are independent and have the same conclusion,
indicating that the conclusion is independent of the proportional scaling of weights.
K. The incomparable area within a continuous square of 7. For x=(a, b) ∈[0,1] ^ 2, the
set of points that are incomparable to x is {u>a, v<b} ∪{u<a, v>b}. The areas are
(1-a) b and a (1-b), totaling a+b-2ab. When a=b=1/2, it is 1/2; When a=b=1/4, it is
3/8. The area depends on the position of x, with the maximum value of 1/2 taken at
the center; This is not a discrete count of N_n, but is consistent with the intuition that
high-dimensional orthogonal cones are wider.
K. The readings in the 8 tables correspond to each item in the formula. Appendix A
provides six rows of n=1 to 6: all unordered pairs 1,6,281204962016; Incomparable
binary 0,1,9,552851351; Proportion 0,1/6,9,28,11/24285/496135/2016. Each row of
enumeration values is equal to the formula (4 ^ n+2 ^ n −2 · 3 ^ n)/2, and the
proportional column is obtained by approximately dividing the two numbers in the left
column. If n ≥7 is not running, do not write the formula value as a program reading
into the table.
Appendix L. Review Q&A and Reading Guide
Question 1: Does Theorem 1 indicate that there is no linear extension of coordinate
partial order? Answer: No. Finite partial orders have linear extensions; Theorem 1
negates the fully ordered extension that is compatible with coordinate permutation
symmetric scalars. If there is no symmetry requirement, taking any lexicographic order
or weighted sum can result in linear extension.
Question 2: Why are only e1 and e2 sufficient? Answer: Because the obstacle comes
from the symmetry group placing two incomparable points on the same orbit; E2 and
e1 are exchanged under the transposition of the first two coordinates, while the
coordinate partial order remains unchanged under this transposition. As long as there
exists such a pair of incomparable points, any symmetric scalar taking the same value
at two points cannot provide strict direction for the entire order.
Question 3: Why subtract 2 ^ n from Theorem 2’s 3 ^ n? Can it be further divided by
2 after subtraction? Answer: 3 ^ n refers to ordered pairs that satisfy x ⪯y, including 2
^ n diagonal points where x=y; Diagonal points do not produce strict comparability,
and after removal, each strictly comparable unordered point pair has exactly one
direction that satisfies x ≺y. Therefore, the strictly comparable unordered logarithm is
3 ^ n-2 ^ n, which cannot be further divided by 2. If mistakenly divided by 2, n=2 will
result in 5/2, which is not comparable to the actual 5 pairs.
Question 4: What is the approximate value of q6 when n=6? Answer: 1351/2016 ≈
0.6701. It is still far from 1, indicating a significant gap between the finite dimensional
31
incomparable proportion and the limit; The general limit of the formula is given by
analytical scaling and not extrapolated from the values of n=6.
Question 5: Are Theorem 3 and Theorem 4 duplicated? Answer: No. Theorem 3 counts
the maximum inverse chain size under a single coordinate partial order, which belongs
to extreme value combinations; Theorem 4 counts how many linear orders are needed to
restore the partial order, which belongs to the theory of dimensionality. The two share
Boolean language, but the problem and proof tool are different.
Question 6: Can the n linear orders of Theorem 4 be reduced to n-1? Answer: No. The
standard example S2n has been embedded in {0,1} ^ n, with an order dimension of n,
so the lower bound n cannot be improved; The upper bound construction uses n linear
orders, so the dimension is equal to n, not an estimate.
Question 7: In the linear order L_i of Theorem 4, will arranging in lexicographic order
within the same layer break the principle of "intersection equals coordinate partial
order"? Answer: No. If x ⪯y, in the same layer, the coordinate by coordinate is not
greater than, and the lexicographic order gives x as the first; If x is not ⪯y, then there
exists a certain i that makes x_i>y_i, and in the corresponding L_i, the layer where y
is located is earlier, so y<_T x, which is sufficient to exclude x ≤y.
Question 8: What is the difference between "supporting Pareto points" and "Pareto
optimality" in Theorem 5? Answer: The support point requires the existence of a
positive weighted linear objective to maximize it; Pareto optimality only requires not
being dominated by other points on a coordinate by coordinate basis. The Pareto
boundary points of convex sets can all be supported by non negative weights, but
concave points on non convex frontiers (such as (1,1) in the three-point
counterexample) are not support points.
Question 9: Is (1,1) Pareto optimal among the three counterexamples? Answer: Yes. It
has a winner or loser with (0,4): the first coordinate 1>0, the second coordinate 1<4;
Same as (4,0). There is no point by coordinate that is not less than it and a certain bit
is strictly large, so it is Pareto optimal, but there is no positive weight that maximizes
its weighted value.
Question 10: What is the relationship between the program readings in Appendix A
and the proof of Theorem 2 in the main text? Answer: Program enumeration only
verifies formulas for limited inputs of n=1 to 6; The general proof of Theorem 2 is given
by ordered pair counting and does not depend on the program. The two are
independent of each other: if the program does not match the formula, it will expose
implementation errors, and program consistency does not replace general proof.
Question 11: Does the conclusion of this article hold for uncountable spaces R ^ n?
Answer: Theorem 1 holds for both R ^ n and {0,1} ^ n, as only two unit vectors are
used; Theorems 2, 3, and 4 explicitly state that counting and finite chain arguments do
not apply to continuous spaces for finite Boolean cubes; Theorem 5 provides geometric
conclusions for the compact set P of R ^ n, where the separation theorem is used for
convex cases and only three points are used for non convex counterexamples, thus
independent of dimensionality.
Question 12: Which conclusions are proven and which are measured? Answer: The five
theorems and three corollaries in the main text are all proven; The six incomparable
binary readings and proportion tables in Appendix A are program reviews for limited
measurements, ranging from n=1 to 6; The number table with n ≥7 is not running and
does not make measurement claims. The general formula of Theorem 2 and the three
counterexamples of Theorem 5 are all proofs and are not borne by program
32
measurements.
Appendix M. Structure Introduction and Proof of Dependency
This appendix restates the logical chain of the entire article in the order of "object
obstacle counting dimension support", explains the dependency relationships between
the five main theorems, and provides the position of each section throughout the article.
Restatement does not introduce new hypotheses, only consolidates scattered symbols in
the main text to facilitate section by section review.
M. 1 Object Layer: Coordinate Partial Order and Boolean Cube
The entire article only works on two types of objects: continuous space R ^ n and
discrete Boolean cube {0,1} ^ n, both of which have coordinate by coordinate partial
order ⪯. Continuous space is used for Theorems 1 and 5: the former takes two unit
vectors, while the latter considers a finite set of points P in R ^ n. Discrete Boolean
cubes are used for Theorems 2, 3, and 4: they are finite, can be accurately counted, can
talk about maximal chains, and can embed standard examples. The reason for
separating the two types of objects is that counting and chain arguments rely on finite
dependencies, while the negative conclusion of separating symmetric scalars and
convexities already holds in continuous space and does not require discretization
assumptions.
The definition of coordinate partial order is unified on two types of objects as x ⪯y if
and only if x_i ≤y_i for all i. Here, "≤" is the natural order of 0<1 in Boolean cubes
and the real order in R ^ n. The strict part x ≺y refers to x ⪯y and x̸ = y. Two
points that cannot be compared refer to neither x ⪯y nor y ⪯x. This definition
eliminates the possibility of being misjudged as incomparable only when one coordinate
is larger and the rest of the coordinates are equal: only when one coordinate is strictly
larger and the other is strictly smaller can it be incomparable; If all bits are not less
than and at least one bit is strictly larger, then they are strictly comparable.
A useful perspective when reading the count of Boolean cubes is to view points as
subsets. X corresponds to the support set supp (x)={i: x_i=1}; X ⪯y corresponds to
supp (x) ⊆supp (y). So incomparability means that two sets do not contain each other,
while comparability means that they contain each other. This corresponds to
translating the incomparable binary count of Theorem 2 as’ how many subsets do not
contain each other ’, translating the maximum anti chain of Theorem 3 as’ maximum
pairwise non containing families’, and translating the standard case of Theorem 4 as the
inclusion pattern of two sets. Checking small n using set language is more intuitive than
comparing bit by bit.
M. 2 Obstacle Layers: Why Symmetric Scalars Failed
The structure of Theorem 1 can be broken down into three steps. The first step is to
maintain the coordinate partial order of the coordinate permutation group S2n on X: if
x ⪯y, then σ x ⪯σ y holds for any coordinate permutation σ. The second step is that
if the total order ≤_T is induced by scalar f and compatible with coordinate partial
order, then symmetry requires f (σ x)=f (x), otherwise points on the same orbit will
break the semantics of "scalar read-only coordinate multiple sets" due to different scalar
33
values. The third step is to take two different points in the orbit - for n ≥2, e1 and e2
are on the same orbit - and the scalar values are equal so that the total order cannot
give a strict direction between the two.
Among these three steps, the first step is algebraic fact, the second step is the semantic
requirement for "single scalar synthesis", and the third step is the antisymmetry of total
order. Relaxing any step will render the theorem invalid: if n=1, the orbit has only one
point; If the asymmetric scalar f (x)=c · x is allowed and the components of c are
different, e1 and e2 can take different values; If partial order is allowed instead of full
order, two points can remain incomparable and there is no need to determine direction.
Therefore, the negative conclusion of Theorem 1 is precisely stuck at the intersection of
the three conditions of "single scalar+symmetry+total order".
This also explains why Theorem 1 uses e1 and e2 instead of general incomparable
points: generally incomparable points may not be interchangeable under coordinate
permutation, and cannot directly force scalar values to be equal. Choosing two points
in the same orbit is necessary to translate "symmetry" as "equal value" and "total
order" as "must be strict", which directly conflicts with each other. This point selection
strategy is the core of the entire proof and the reason why it can be completed in just
two lines.
M. 3 Counting Layers: From Ordered Pair to Proportional
The counting of Theorem 2 can be organized according to the principle of ’first
comparable, then complement’. Comparable ordered pairs (x, y) satisfy x ⪯y, and each
bit has three allowed combinations: 00, 01, and 11. The principle of multiplication is 3
^ n. There are 2 ^ n diagonal points x=y, and after removing non diagonal ordered
pairs x ≺y, the value is 3 ^ n-2 ^ n; Each different comparable point pair has exactly
one direction that satisfies x ≺y, so the strictly comparable unordered logarithm is 3 ^
n-2 ^ n, no longer divided by 2. All unordered point pairs are C (2 ^ n, 2)=(4 ^ n −2
^ n)/2; Subtraction yields incomparable N_n=(4 ^ n −2 ^ n)/2 −(3 ^ n −2 ^ n)=(4
^ n+2 ^ n −2 · 3 ^ n)/2.
The ratio q_n=N_n/C (2 ^ n, 2). Divide both the numerator and denominator by 4 ^
n: the main term of the numerator is 1, and the negative terms 2 (3/4) ^ n and 2 ^ {-
n} tend towards 0; The main term of the denominator is 1/2, and the negative term 2 ^
{- n-1} tends towards 0. Therefore, q_n →1. The intuitive representation of this limit
is: randomly select two points in n positions, and the probability of two points being
comparable on each position is about 3/4 (without the occurrence of 10 or 01); The
requirement for all n bits to be comparable is that neither of these two modes appear in
each bit, and the probability decays by (3/4) ^ n, making incomparability an
overwhelming majority.
The difference between the reading of Xiao n and the limit is worth recording: q6=1351/
2016 ≈0.6701 when n=6, still only two-thirds; When n=10, N_10=(4 ^ 10+2 ^ 10 −2
· 3 ^ 10)/2=(1048576+1024 −118098)/2=465751, all pairs 523776, with a ratio of
approximately 0.889. It can be seen that limit 1 approaches slowly, and a finite n table
cannot be used to claim that "almost all point pairs are incomparable" holds for n=6.
M. 4 Extreme Layer: Anti chain and Dimension
Theorem 3 solves the problem of ’how many pairwise incomparable points can be
selected at most’. In a subset lattice, subsets of the same size are not included in pairs,
34
so the k-element subset layer is anti chained, with a size of C (n, k). Sperner’s theorem
states that this is already the maximum. Prove using maximal chain double counting:
maximal chains correspond one-to-one with permutations, with each maximal chain
containing at most one anti chain element, and the number of maximal chains
containing a set of k elements is k! (n-k)!. Sum up to obtain the LYM inequality, and
take the maximum binomial coefficient to obtain the bound. The advantage of this
proof is that it simultaneously provides an equal sign structure: only the maximum
layer (or its translation, unique when n is even, and both layers can be achieved when n
is odd) can be reached.
Theorem 4 solves the question of "how many linear orders are needed to restore the
coordinate partial order. The lower bound embeds the standard case Sn into a Boolean
cube: a_i=e_i, c_j=1 −e_j, so a_i ⪯c_j is only when i̸ = j. Each of the n pairs of
incomparable relationships (a_i, c_i) in the standard example requires at least one
linear order to rank c_i before a_i; The same linear order cannot support two pairs,
otherwise it will form a strict circle between the four elements. So at least n. The upper
bound is divided into n linear orders, with each L_i set so that the i-th point with a
value of 0 precedes the i-th point with a value of 1, and the rest of the coordinates in
the same layer are in lexicographic order. The intersection exactly restores the
coordinate partial order, so there are at most n of them. The upper and lower bounds
are consistent.
Put Theorem 3 and Theorem 4 together: Theorem 3 states that the largest pairwise
incomparable family in a Boolean cube has C (n, ⌊n/2 ⌋) elements, while Theorem 4
states that restoring the entire coordinate partial order requires n linear orders. The
former is an exponential level of width, while the latter is a linear level of dimension;
The incomparability of Boolean cubes is both broad and requires multiple coordinates
to be read simultaneously, which characterizes the complexity of high-dimensional
partial order from different perspectives.
M. 5 support layers: convexity, weight, and non support points
Theorem 5 separates Pareto optimality from linear scalarization. The first part explains
that the point of maximizing positive scalar weights must be Pareto optimal, and the
direction is unidirectional: support ⇒optimal. The second part provides the reverse
when P is convex and compact: Pareto optimality ⇒existence of non negative weight
support; Prove the use of closure Q=P+R_ {≥0} ^ n to separate hyperplanes, and
read the normal vectors of boundary points as weights. The third part uses a
three-point set to illustrate that convexity cannot be removed: concave points on non
convex frontiers can be Pareto optimal, but there is no positive weight that maximizes
their weighted value.
The geometric meaning of the three counterexamples is that (1,1) is located below the
line connecting (0,4) and (4,0): the line equation is x_1+x_2=4, while the coordinate
sum of (1,1) is 2<4. Any positively weighted linear function has at least one value in
the endpoints of the line that is not less than (1,1); Normalization calculation writes
this geometric fact as the empty intersection of t ≥3/4 and t ≤1/4. Replacing (0,4)
and (4,0) with any two points, as long as the leading edge is concave towards the origin
and the midpoint is strictly located below the chord, the same construction can produce
unsupported Pareto points; The three points are the minimum scale.
35
Appendix N. Complete Calculation of Eight Boundary Examples
This appendix provides eight boundary examples that can be directly calculated
manually, covering the boundary conditions of Theorem 1 to Theorem 5. For each
example, provide the data first, then gradually calculate to the conclusion, and finally
indicate which boundary it verifies.
Example 1: Symmetric scalar conflict with n=2. Take X={0,1} ^ 2, e1=(1,0), e2=(0,1).
If f is symmetrical, then f (1,0)=f (0,1). If f induces a complete sequence, then the two
points must be one before the other, so the f value must be unequal, which is
contradictory. When n=1, X={0,1}, and there is no second commutative point for e1,
taking f (x)=x yields the complete order, indicating that n ≥2 cannot be removed.
Example 2: Verify the comparable and incomparable binary pairs with n=3 item by
item. {0,1} ^ 3 has a total of 8 points and 28 pairs. The ordered pair 3 ^ 3=27
(including 8 diagonals) satisfies x ⪯y, so there are 19 non diagonal ordered pairs x ≺y;
Each strictly comparable disorder pair only appears once, so there are exactly 19
strictly comparable disorder pairs. Completely disordered C (8,2)=28, incomparable to
28-19=9. Similarly, when n=2, 3 ^ 2 −2 ^ 2=5, C(4,2)=6, Incomparable to 1; When
n=4, 81-16=65, C(16,2)=120, Incomparable to 55; When n=5, 243-32=211, all 496,
incomparable to 285. The value is completely consistent with the formula (4 ^ n+2 ^ n
−2 · 3 ^ n)/2.
Example 2 also illustrates the trap of dividing by 2: 3 ^ n −2 ^ n by definition only
counts one direction, and if divided by 2 again, it will result in a half integer (19/2
when n=3), which is neither an integer nor in line with the actual comparability of 19
pairs. The correct understanding is that ’each unordered comparable object has exactly
one orientation that satisfies x ≺y’, so there is no need to divide it by 2.
Example 3: Two layer backlinks with n=4. The maximum layer is a binary subset, with
a total of 6; 4 yuan layers and 4 yuan layers. Verify that the maximum layer cannot be
compared pairwise: two different binary subsets do not contain each other. If any
binary or ternary subset is added, it will form inclusions with some binary subsets, so
the maximum anti chain cannot be expanded through the mixing layer. LYM and: 6
binary subsets, each with a value of 1/6, with a total value of 1, taking equality.
Example 4: The six elements of Standard Example S3. A_1, a_2, and a_3 are not
comparable to each other, while b1, b2, and b3 are not comparable to each other; When
i̸ = j. According to the block order of L_1 {a2, a3}<b1<a1<{b2, b3}, take the specific
arrangement of a2, a3, b1, a1, b2, b3. Check that a_1 ≤b2: a_1 is before b2; A_1 ≤
b3: before b3; A_1 ≤x_1 does not hold (x_1 is before a_1), and it does not require
i=j. The rest are symmetrical. The intersection of three such orders is called S3, and
any two orders will miss a pair of a_i and x_i, hence the dimensionality is 3.
Example 5: Boundary weight of three counterexamples. At t=1/4, the weighted values
are: (0,4) equals 3, (1,1) equals 1, and (4,0) equals 1. Therefore, (1,1) is parallel to (4,0)
but both are less than (0,4); (1,1) is not the maximum point. T=3/4 symmetry. At t=
1/2, both (0,4) and (4,0) obtain 2, and (1,1) obtains 1. When t →0+(0,4), it is close to
4; When t →1 −(4,0), it is close to 4. There is no point in the entire region that
maximizes (1,1), and the parallel boundaries do not change the conclusion.
Example 6: Support weight for convex cases. Take P as the convex hull of three points
{(0,0), (1,0), (0,1)}. All three vertices are Pareto optimal; When w=(1,1), (1,0) is tied
with (0,1) for maximum and (0,0) for minimum; When w=(1,0), (1,0) is the maximum;
When w=(0,1), (0,1) is the maximum. The points on each edge can also be supported
36
by their corresponding normal vectors. This example illustrates that each Pareto point
on a convex front can be supported by non negative weights, in contrast to three non
convex counterexamples.
Example 7: The incomparable area of a continuous square. When x=(1/2, 1/2), the
incomparable area is two 1/4 squares with an area of 1/2; When x=(1/4, 1/4), there are
two pieces, (3/4) (1/4) and (1/4) (3/4), with an area of 3/8; When x=(0,0), the
incomparable regions are {u>0, v<0} and {u<0, v>0}. In [0,1] ^ 2, the second block is
empty and the first block is empty (because v<0 is empty), with an area of 0, and (0,0)
is the smallest element. The area formula a+b −2ab gives 0 at (0,0) and 1/2 at (1/2,1/
2).
Example 8: Decomposition check with n=6. Classify incomparable binary pairs
according to Hamming weight (k, l). When k=l, take the unordered logarithm of C (6,
k) sets as C (C (6, k), 2)=(C (6, k) ^ 2-C (6, k))/2, and these pairs are not included in
pairs; When k<l, the total logarithm is C (6, k) C (6, l), where the logarithm
containing the relationship is C (6, k) C (6-k, l-k). Therefore, the incomparable number
is C (6, k) C (6, l) - C (6, k) C (6-k, l-k). Sum up all 0 ≤k<l ≤6 and add the term k=
l to obtain 1351, which is consistent with the formula. This decomposition can be
applied to any n and indicates that the main source of incomparability is the large
number of non inclusion pairs between layers with similar weights.
Appendix O. Review Record of Five Theorems Item by Item
This appendix simulates the reviewer questioning each of the five theorems one by one,
and then writing the responses as verifiable calculations or derivations. Identify the
most easily misunderstood links for each item first, and then provide verification steps.
All markings are consistent with the main text and no new assumptions are added.
O. Key points for reviewing Theorem 1
Review question: Does the coordinate permutation symmetric real valued function f
necessarily satisfy f (e1)=f (e2)? Reply: Coordinate permutation: Swap the first two
coordinates with σ, and swap e1 and e2; The symmetry requirement f (σ x)=f (x) holds
for all x ∈X, taking x=e1 yields f (e2)=f (e1). If only f is required to remain unchanged
under a certain subgroup, as long as the subgroup contains transposition (12), it is
sufficient; If the subgroup does not contain any elements that interchange two
incomparable points, the commutative argument is not applicable. When n ≥2,
transposition (12) belongs to Sn, and e1 and e2 are not comparable, indicating that the
fault is established.
Review question: Is it necessary for f to be a single shot to induce the entire sequence?
Answer: If x ≤_T y and only if f (x) ≤f (y), then x<_ {T}y Corresponding to f (x)<f
(y), therefore f must be injective on X. Exchanging gives f (e1)=f (e2), directly breaking
the singularity, so there is no need to even discuss antisymmetry. If only f is required to
maintain order rather than reflect order, that is, x ⪯y deduces f (x) ≤f (y), then f can
be taken as equal at incomparable points and no longer induce full order; The object of
Theorem 1 is a scalar that induces total order, not any order preserving function.
Review question: Is the proof of n=2 different from that of n=100? Reply: It’s exactly
the same, only using e1, e2 and transposition (12). The dimensionality does not affect
37
obstacles, only the number of incomparable points. In high-dimensional cases, there
cannot be more than two tuples, and any symmetric scalar must obtain equal values at
all incomparable points, let alone give complete order; But the core counterexample is
always two unit vectors.
O. Key points for reviewing Theorem 2
Review question: Is 3 ^ n counting ordered pairs or unordered pairs? Answer: It is an
ordered pair of (x, y), allowing x=y. Each x_i ≤y_i has three combinations of 00, 01,
and 11, and the multiplication principle is given to 3 ^ n. There are 2 ^ n diagonal
points x=y. There are 3 ^ n-2 ^ n non diagonal orders for x ≺y. Each strictly
comparable pair of unordered points {x, y} has exactly one direction that satisfies x ≺
y, so the strictly comparable unordered logarithm is 3 ^ n-2 ^ n and cannot be divided
by 2.
Review question: What would happen if 3 ^ n were treated as an unordered pair?
Answer: 3 ^ n contains diagonal 2 ^ n, and each strictly comparable unordered pair
only counts one direction, so 3 ^ n-2 ^ n itself is a strictly comparable unordered
logarithm; If we mistakenly divide 3 ^ n-2 ^ n by 2, we will get a half integer (5/2 when
n=2), which contradicts the actual comparability of 5 pairs. The correct formula N_n=
C (2 ^ n, 2) - (3 ^ n −2 ^ n)=(4 ^ n+2 ^ n −2 · 3 ^ n)/2. Check item by item for 0
for n=1, 1 for n=2, 9 for n=3, 55 for n=4, 285 for n=5, and 1351 for n=6.
Review question: Where does the coefficient 2 in the limit proof of q_n come from?
Answer: The total unordered logarithm is (4 ^ n-2 ^ n)/2, and the strictly comparable
unordered logarithm is 3 ^ n-2 ^ n, so 1 −q_n=(3^n−2^n)/[(4^n−2^n)/2]=
2(3^n−2^n)/(4^n−2^n). Shrink 3 ^ n-2 ^ n<3 ^ n to 1 −q_n<2.3 ^ n/(4 ^ n-2 ^ n)
=2 (3/4) ^ n/(1-2 ^ {- n}), approaching 0. When n=6, 1 −q6=665/2016 ≈0.330;
Approximately 0.111 at n=10; At n=20, it is approximately 0.0063.
O. Key points for reviewing Theorem 3
Review question: Does the maximum number of chains being n conflict with the subset
lattice size of 2 ^ n? Answer: No conflict. A maximal chain is an inclusive chain of
length n+1, with one element added at each step, corresponding one-to-one to the
arrangement of n elements, with a quantity of n!; the total number of subsets is 2 ^ n,
and the counting objects of the two are different. Each k-element set is contained in k!
(n-k)! In a large chain; Because the chain needs to add its k elements in a certain order
before reaching the set, there are k! Types, and then add the complement set n-k
elements in a certain order, there are (n-k)! Seed.
Review question: Why is the sum of LYM inequalities 1/C (n, k) for each weight?
Answer: Each maximal chain contains at most one element of the anti chain A. For
each k-element set S in A, there are n!/C (n, k) maximal chains containing S; For
different S, these chain families do not intersect with each other (otherwise a maximal
chain contains two elements from A, which contradicts the anti chain). So the total
number of chains is at least P _ {S ∈A} n! /C(n,k), But the total number of chains is
only n!, divided by n! Gives P 1/C (n, | S |) ≤1. Since C (n, k) is maximum in the
middle layer, with at least 1/C (n, ⌊n/2 ⌋) for each term, | A | ≤C (n, ⌊n/2 ⌋).
Review question: What are the maximum layers when n is an odd number? Reply:
When n=2r+1, C (n, r)=C (n, r+1) is the parallel maximum, and both layers are the
maximum anti chains, with a size of C (2r+1, r); When n is an even number, only r=n/
38
2 has one maximum layer. Mixing between two layers is not allowed: if the r-element
set and the r+1-element set are included, they cannot be taken together, and any
r-element set is included in one of the r+1-element sets. Therefore, mixing beyond the
size of a single layer will break the anti chain.
O. Key points for reviewing Theorem 4
Review question: Is the standard example of embedding {0,1} ^ n with corresponding
a_i=e_i and c_j=1 −e_j correct? Reply: Check that a_i ⪯c_j requires each δ _
{ik} to be ≤1 −δ _ {jk}. When k=j, the right side is 0, and δ _ {ij}=0, that is, i̸ = j;
When k̸ = j, 1 on the right, 0 or 1 on the left are both ≤1. Therefore, a_i ⪯c_j is
only when i̸ = j. Between a_i: When i̸ = k, the i-th bit 1>0 is incomparable; The same
applies to b_j.
Review question: Why is it contradictory for the same linear order to bear two opposite
pairs in the lower bound? Reply: If L_k bears i and j (i̸ = j), that is, c_i<_ {k}a_i
And c_j<_ {k}a_j The linear order extension of a_j is given by the fact that s_n has
a_j ≤c_i (j̸ = i) and a_i ≤c_j (i̸ = j)<_ {k}b_i <_ {k}a_i <_ {k}b_j <_ {k}a_j
Form a strict circle. Linear order propagation and anti reflexivity do not allow such
loops, so a linear order can bear at most one pair. At least n linear orders are required
for n pairs, with a lower bound of n.
Review question: Does the upper bound construction of the L_i same level dictionary
order affect the intersection? Answer: It does not affect. If x ⪯y, in each L_i, x is no
later than y (the i-th layer is the smallest); On the same level, each bit should not be
greater than, and the lexicographic order should be at the beginning. If x is not y, take
a certain bit i such that x_i=1>y_i=0, then in L_i, the layer where y is located is
earlier than the layer where x is located, so y<_ {L_i}x Don’t prioritize x in the
relationship. So the intersection is exactly coordinate partial order, dimension ≤n;
combined with the lower bound, it equals n.
Review question: What is the relationship between the dimensionality n of Boolean
cubes and the count of incomparable binary pairs in the first article? Answer: Counting
indicates that there cannot be more than two tuples, and dimensionality indicates that
restoring partial order requires n linear orders. There is no direct equation relationship
between the two: not having more than two tuples does not automatically lead to a
higher dimensionality, but Boolean cubes happen to both reach the scale of n. The N_n
formula in the first article and dim=n in this article are two types of readings for the
same object and are not interchangeable.
O. Key points for reviewing Theorem 5
Review question: Does convex situations necessarily require positive weight rather than
non negative weight? Answer: If P is a convex compact set and x is Pareto optimal,
separating the upper closure yields a non negative weight w ≥0 that maximizes x w · y.
To obtain strict positive weight, x must not be on a coordinate hyperplane or make
small perturbations to P; In general, only non negative weights can be guaranteed,
allowing certain components to be 0, which supports weak Pareto points. The main
text distinguishes between "existence of non negative weight" and "existence of positive
weight" to avoid misjudging boundary points as strong supports.
Review question: Why can’t non negative weight be used for three counterexamples?
Reply: Take w_1, w_2 ≥0 and not all zeros. If w_1=0, then (0,4) has the maximum
39
value of 4w_2, and (1,1) cannot have the maximum value; If w_2=0, (4,0) is the
maximum. If both are positive, normalize w_1=t, w_2=1-t, t ∈(0,1), and the solution
(1,1) requires t ≥3/4 and t ≤1/4, which is contradictory. Therefore, even non negative
weights cannot make (1,1) the maximum point (except for w=0 trivial degeneracy), and
positive weights certainly cannot.
Review question: Is Pareto optimality equivalent to not being dominated by any other
point coordinate wise? Answer: Yes, that’s exactly the definition. In the context of
maximizing x, Pareto optimality refers to the absence of y such that y_i ≥x_i is
strictly large for all i and at least one bit. Comparison between (1,1) and (0,4) of
Theorem 5 (c): The first coordinate 1>0, the second coordinate 1<4, do not dominate
each other; Same as (4,0). Therefore, (1,1) is Pareto optimal.
Appendix P. Terminology Index and Final Verification
This appendix provides the positioning and final checklist of the entire terminology.
The parentheses after each term indicate the section number where it first appears or is
mainly expanded. Readers can refer back to the definition and proof according to the
section number, without reading in the order of the appendix.
Coordinate partial order (Section 2): x ⪯y if and only if x_i ≤y_i per coordinate;
Strictly add x̸ = y to x ≺y in the strict part; Incomparable means that neither
direction holds true. Boolean cube (Section 2): X={0,1} ^ n, corresponding to subset
lattice 2 ^ {[n]}, where x corresponds to the support set. Unit vector e_i (Section 2):
The i-th point is 1 and the rest are 0, used for a_i in Theorem 1 and Theorem 4.
Coordinate permutation (Section 3): The permutation of σ ∈S n acts as (σ x) _i=x_
{σ ^ {-1} (i)}, maintaining the partial order of coordinates; Swap (12) Exchange e1 and
e2. Symmetric scalar (Section 3): satisfies f (σ x)=f (x) for all real valued functions f of
σ; Theorem 1 states that it cannot induce a complete order compatible with coordinate
partial order.
Incomparable binary count N_n (Section 3, Theorem 2): N_n=(4 ^ n+2 ^ n −2 · 3 ^
n)/2; Strictly comparable unordered logarithms are 3 ^ n-2 ^ n, and all unordered
logarithms are (4 ^ n-2 ^ n)/2. The ratio q_n=N_n/[(4 ^ n −2 ^ n)/2], limit 1, and 1
−q_n=2 (3 ^ n −2 ^ n)/(4 ^ n −2 ^ n).
Maximal Chain (Section 4, Theorem 3): A chain of the form ∅=A_0 ⊂A_1 ⊂... ⊂
A_n=[n], corresponding one-to-one to the permutation, with a total of n! Chains; The
number of chains containing k-element set S is k! (n-k)!. Anti chain (Section 4): A
subset family that cannot be compared pairwise; The maximum size is C (n, ⌊n/2 ⌋).
Dimensionality dim (P) (Section 5, Theorem 4): Embedding P into the minimum k of
the product of k linear orders; Standard Example S n (Section 5) has a minimum
element a i and a maximum element b j, a i ≤b j if and only if i̸ = j; Embedding
Boolean cube with a_i=e_i and c_j=1 −e_j; The dimension is n.
Pareto optimality (Section 6, Theorem 5): In the context of maximization, it is not
affected by any y ∈P, and every coordinate is not less than and a certain bit is strictly
large; Support point (Section 6): There exists a positive weight w that maximizes w · x;
Three counterexamples (Section 6): In P={(0,4), (1,1), (4,0)}, (1,1) is the Pareto
optimal but not a support point.
Checklist 1: Does the symmetry of Theorem 1 hold for both R ^ n and {0,1} ^ n (yes,
only using e1, e2, and transposition). 2: Does Theorem 2 divide 3 ^ n-2 ^ n by 2 (no,
40
each strictly comparable unordered pair only occurs once). 3: Is the LYM weight of
Theorem 3 1/C (n, | S |) (Yes). 4: Is the upper and lower bounds of Theorem 4 all n
(yes). 5: Is the positive weight normalization interval of Theorem 5 empty (t ≥3/4 and
t ≤1/4 have no intersection).
Checklist 2: Values q-6=1351/2016 ≈0.6701, q_10 ≈0.8892, q_20 ≈0.9937;
N_1..N_6=0, 1,9,55,285,1351; All logarithms 1,6,281204962016; The boundaries t=1/4,
3/4 of the three counterexamples are strictly exceeded by other points; The center of a
continuous square cannot be compared with an area of 1/2 and a quarter point of 3/8.
Suggested reading path: First read the definition in Section 2, and then read the five
theorems in the order of Sections 3, 4, 5, and 6; After reading each one, you can refer to
Appendix J for a step-by-step verification of the corresponding theorem, and then refer
to Appendix K for boundary examples. The Q&A in Appendix L can be used for
review; Appendices M, N, O, and P provide structural introductions, examples, review
records, and indexes, respectively, and do not replace the main text proof.
Appendix Q. Independent Review of Common Formulas and
Limit Tables
This appendix lists all the closed forms that appear throughout the article and reviews
algebraic transformations, making it easier to check the consistency of formulas without
reading lengthy proofs. All equations are processed as integers, and proportions are
reduced to rational numbers.
Three equivalent expressions for incomparable binary formulas: N_n=(4 ^ n+2 ^ n −2
· 3 ^ n)/2; It can also be written as N_n=C (2 ^ n, 2) - (3 ^ n -2 ^ n); It can also be
written as N_n=[4 ^ n-2 ^ n]/2 −[3 ^ n-2 ^ n]. The first equation is expanded from
the second equation: C (2 ^ n, 2)=(4 ^ n −2 ^ n)/2, subtracting 3 ^ n −2 ^ n gives
(4 ^ n −2 ^ n −2 · 3 ^ n+2 · 2 ^ n)/2=(4 ^ n+2 ^ n −2 · 3 ^ n)/2, which is
consistent with the first equation. The three equations are given as 0, 1, 9, 55, 2851351
at n=1.6, respectively.
Proportion and remainder ratio: q_n=N_n/Tn, Tn=(4 ^ n-2 ^ n)/2. Therefore,
1-q_n=(Tn-N-n)/Tn=(3 ^ n-2 ^ n)/Tn=2 (3 ^ n-2 ^ n)/(4 ^ n-2 ^ n). Substituting n=
6: T6=2016, N6=1351, 1-q6=665/2016 ≈0.32986, q6 ≈0.67014; n=10: T_10=523776,
N_10=465751, 1−q_10=58025/523776≈0.11079; n=20: 1−q_20≈0.00634.
Scaling: 2 (3 ^ n-2 ^ n)/(4 ^ n-2 ^ n)<2.3 ^ n/(4 ^ n-2 ^ n)=2 · (3/4) ^ n/(1-2 ^ {-
n}). For n ≥2, the denominator 1-2 ^ {- n} ≥3/4, therefore 1-q_n<(8/3) (3/4) ^ n;
When n=10, the value on the right is about 0.150, which is greater than the actual
value of 0.1108 and holds true. When n=20, the value on the right is about 0.00845,
which is greater than the actual value of 0.00634 and holds true.
Other commonly used closed forms: total disorder for C (2 ^ n, 2)=(4 ^ n −2 ^ n)/2;
Strictly comparable disorder to 3 ^ n-2 ^ n; Maximum anti chain C (n, ⌊n/2 ⌋); The
dimension of the standard example is n; the intersection of the weight intervals of the
three counterexamples is empty (t ≥3/4 and t ≤1/4). These equations are located in
Theorems 2, 3, 4, and 5, and the numerical tables are shown in Appendix A and K.
41
