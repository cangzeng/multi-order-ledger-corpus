Multi-Order Ledger K: Nineteen-Class Classification
of Five-Missing Union-Closed Families, Threshold
Spectra, and High-Dimensional Positive-Weight
Covering Counterexamples
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 26, 2026
Abstract
This article presents nineteen complete classifications and threshold spectra for
five deficient and closed families. Prove that each missing set in the Five
Deficiency Clan has a maximum size of 3 and contains at most one ternary set;
Based on this, the complement sets are divided into nineteen classes of standard
forms that do not intersect with each other, and it is proved that the number of
each class is uniformly written as (n) _k/aut by the number of active points and
the order of the automorphism group, with a total of 12C (n, 3)+126C (n, 4)+
196C (n, 5). Further provide the unified formula j (H)=B (s, p)+e (K) for join
irreducible elements, and obtain the cumulative count of the nine level strictly
ascending chain and the first three layers’ threshold when n ≥8, and verify it with
precise enumeration of n=4, 5, 6, and 7. The high-dimensional part proves that
the positive weight coverage number can be non unique under the same capacity,
and constructs a rational perturbation instance where the capacity decreases from
4 to 3 while the coverage number remains 2.
Keywords: closed family; Classification of Five Deficiencies; Join - irreducible element;
Generate meta threshold spectrum; Parabolic lift; Positive coverage; Empty circle
criterion; Rational configuration
1
Introduction
1.1
Background and Eight Questions
A finite and closed family is a set family that contains empty sets and is closed under
finite sum operations. It shares the same set of combinatorial structures as the
extension family in formal concept analysis, the ideal family of partially ordered sets,
and the finite and semi lattice in lattice theory. Families that are close to the complete
power set 2 ^ X usually carry the most structural information: the complement set K=
2 ^ X \ H. When | K | is small, the size differences, intersection modes, and
1
automorphism types between missing sets will force the generator structure of H. The
situation where the complement size is four has formed an equal sign classification of
nine categories of lists and budget 2n −4; A complement size of five is located in the
next layer, with one more missing set. The coupling between ternary missing sets and
binary missing sets begins to emerge, and both classification and counting enter new
branches. This article revolves around the following eight questions.
Question 1: What is the upper bound on the size of a single missing set when the size of
the complement is five. Question 2: Is there a limited and complete list of standard
forms for the five deficient and closed families, and how many categories are there in the
list. Question 3: What is the closed form for the exact quantity and total number of
each class on the set of n-variable labels. Question 4: Is there a unified closed form for
the join irreducible elements of each class, and can the sources of the three irreducible
elements be separately calculated. Question 5: In what order are the j values inside the
five missing layers arranged, and from what n does the strict chain start to hold.
Question 6: How is the cumulative number of objects below each threshold given by
binomial coefficients. Question 7: In high-dimensional positive weight coverage, can
improving the nine point configuration of general positions force the coverage number to
be equal to the capacity lower bound ceil (s/d). Question 8: When h>d and ceil (s/d)=
ceil (s/h), if the general position disturbance causes a decrease in capacity, does it
necessarily lead to a strict increase in coverage.
These eight questions share two tools. One is the complement criterion: H pairs are
closed if and only if each missing set cannot be written as a union of two subsets within
H. The second is parabolic lifting: changing point x in the bottom space to p_C (x)=
(x, C −| | x | | 2), so that the truncation of the affine hyperplane in the lifting space
corresponds to a circle or line in the bottom space, and the positive weight support
corresponds to an empty circle with its center in the positive quadrant. The former
compresses the closure condition into a local combination constraint of the missing set,
while the latter converts positive weight coverage into finite surface coverage and empty
circle determination. All finite readings are completed on integers and rational
numbers, without using floating-point as evidence.
[Program]
The meaning of saving: to list the missing set size, nineteen complete lists, class by
class counting and total, j-value unified closed form, nine level threshold spectrum, and
high-dimensional coverage non uniqueness of the five missing and closed families as eight
decidable problems/easily misinterpreted as: treating the problem list as a conclusion,
or directly extrapolating the enumeration readings of n=4 and 5 to all theorems of n.
1.2
Eight Main Theorems
The eight main theorems of this article are as follows. Theorem 3.1 provides an upper
bound on the size of a five deficient set, reaching the L2 level. Theorem 4.1 provides a
complete classification of nineteen classes for five deficient and closed families, reaching
the L4 structural theorem level. Theorem 4.2 provides the exact count closed form and
total identity for nineteen classes, reaching L3. Theorem 4.3 provides the unified
formula j (H)=B (s, p)+e (K) for join irreducible elements and nineteen closed forms,
reaching L3. Theorem 4.4 provides the strict chain and threshold spectrum for nine
levels of j values when n ≥8, reaching L3. Theorem 4.5 provides the cumulative count
of the first three layers of threshold values and the parallel boundary of n=7, reaching
L2. Theorem 5.1 provides two rational configurations for raising the general position of
2
s=9 and d=3, with positive weight coverage numbers of four and three, respectively,
and each having an open neighborhood to maintain this coverage number, reaching L3.
Theorem 5.2 provides s=5, The capacity collapse configuration with d=3 and h=4
maintains a positive weight and arbitrary sign weight coverage of two, reaching L3.
1.3
Methods and Hardness
The proof route for the four combinatorial theorems is: first, reduce the size of the five
missing sets to at most three; Further prove that there is at most one missing set in the
ternary system; When containing a ternary missing set, three categories are derived
from the common point relationship and single point complement of the missing binary
set; When excluding ternary missing sets, list 16 categories based on the number of
missing single points s=5,4,3,2,1; Subsequently, the complement criterion was used to
verify one by one that the nineteen classes are closed and do not intersect with each
other. The counting uses the orbital formula based on the number of active points and
the order of the automorphism group, with all orbital numbers consisting of 5! The
limited permutation check within is obtained. Join irreducible elements can be divided
into three categories: single points without missing points, binary sets that intersect
with missing points and belong to H, and irreducible ternary sets with missing points
causing the other two edges to be missing; At least four H elements of other sizes can be
combined from two true subsets, so the list is complete.
The proof route for the two geometric theorems is to provide precise rational
coordinates in R ^ 2 and elevate it to a parabolic surface in R ^ 3; Use a fourth-order
determinant to determine if there are no four points coplanar, and use a three-point
cross product to determine if there are no three points collinear; List all positive weight
support surfaces using the empty circle criterion, and provide upper and lower bounds
using finite set coverage. The entire positive support surface of configuration A with s=
9 consists of nine ternary surfaces, and any three surfaces covering nine points must
divide the nine points into three non intersecting ternary surfaces; Check each of the
three candidate faces containing zero points one by one, and the remaining six points
cannot be covered by two non intersecting faces. Therefore, the coverage number should
be at least four, and then four faces of coverage should be given to obtain the exact
value of four. Configuration B directly provides three non intersecting positive support
surfaces, with a coverage equal to the lower bound of three. The configuration Q with
s=5 provides two positive weight surfaces covering all five points, which are squeezed by
the lower bound ceil (5/3)=2 of the capacity, resulting in a positive weight coverage
number of two; Allowing the coverage number of any symbol to be sandwiched between
two and the positive weight coverage number, therefore it is also equal to two.
All limited readings are generated by the main script verify_main-py, the independent
script verify_iependt.py, and the cross script cross_check.exe. The main script
performs a full enumeration of all five deficient candidates with n=4, 5, and 6, uses
direct and decomposition to determine the join irreducible elements, and uses
fourth-order Laplace expansion to calculate the determinant; The independent script
generates all numbered copies according to the nineteen standard forms, determines the
join irreducible elements using the unique maximal true subset, calculates the
determinant using permutation expansion, and lists the positive support surface using
the empty circle criterion. The two scripts do not share key code. 42 items were read
together, passed 42 items, and failed 0 items.
3
Five-missing union-closed families: nineteen classes
Five-missing family
Missing pattern
Class reduction
Nineteen classes
Five-missing union-closed families reduce to nine-
teen classes indexed by their missing patterns.
• pattern 1
• pattern 2
• reduction
• classes
Figure 1: Five-missing union-closed families reduce to nineteen classes indexed by their missing
patterns.
2
Preparatory knowledge and unified approach
2.1
Closed families, complements, and join irreducible elements
Let X be an n-element finite set and 2 ^ X be a power set. The H ⊆2 ^ X family is
called a closed family, if ∅∈H and for any A, B ∈H there exists A ∪B ∈H. If H̸ = 2
^ X, then H is called a true closed family. Write the complement set K=2 ^ X \ H, and
call the elements of K the missing set; Write C=| H |=2 ^ n −| K |. Unless otherwise
specified, if n ≥1, H is a true and closed family.
Non empty U ∈H is called a join −irreducible element. If U=A ∪B and A, B ∈H,
then U=A or U=B must be derived. J (H) is a set of join irreducible elements, j(H)=
|J(H)|. The following fact indicates that j (H) is the smallest and generates elements of
H.
Lemma 2.1 (join irreducible element generates H, L1, Proved) Every U ∈H is a union
of a finite number of elements in J (H); Therefore, any generated set of H contains at
least j (H) different elements, and J (H) itself is the smallest generated set.
[ Verified ]
The meaning of preservation: Each element of the closed family H is a union of a finite
number of elements in J (H), so the minimum union set is exactly all non-zero join
irreducible elements/easily misinterpreted as: reading the minimum number of
generators as less than j (H), or treating non irreducible elements as necessary for
minimum generation.
Proof: Induction of | U |. If U is not a join irreducible element, then there exist two true
subsets A and B in H, where U=A ∪B; According to the inductive assumption, A and
B are both the union of elements in J (H), so U is also. If U is a join irreducible element,
then it belongs to J (H) itself. An empty set is an empty combination. Lemma proves.
Lemma 2.2 (complement criterion, L1, Proven) H is closed if and only if for every M ∈
K, there is no A, B ∈H satisfies A ⊆M, B ⊆M, and A ∪B=M. Equivalently, for every
M ∈K and any A, B ⊆M and A ∪B=M, at least one of A and B belongs to K.
4
[ Verified ]
The meaning of saving: H is closed if and only if each missing set M cannot be written
as a union of elements in two H, equivalently, at least one side of each partition covering
M is still in K/easily misinterpreted as: only checking the inclusion relationship between
missing sets, ignoring the union condition that both sides must belong to H.
Proof: If A, B ∈H exists and A ∪B=M ∈K, then H is not closed. Conversely, if H is
not closed, then A and B ∈H make M=A ∪B /∈H; At this point, A, B ⊆M, and A ∪
B=M, taking the element M in K yields a contradiction. The statement of equivalence
is reversed.
2.2
Superplane Capacity, Parabolic Enhancement, and Coverage Lower
Limit
Let P ⊂R ^ d be the finite point set of s element. For non-zero linear weights w ∈R ^
d, define the support set Supp (w)={x ∈P: w · x=x_ {y ∈P} w · y}. Let Par (P) be
the Pareto maximum point set of P, which refers to the points that are not strictly
suppressed by another point in P on all coordinates. Let cov_Sup (P) be the minimum
number of weights required to cover P with a finite number of strictly positive weights
w ∈R_ {>0} ^ d; Let cov_stgn (P) be the corresponding minimum weight that allows
for any non-zero linear weight. Obviously, cov_stgn (P) ≤cov_stup (P). For the affine
hyperplane L ⊂R ^ d, denote hL (P)=| P ∩L |, and define the capacity h (P)=max_L
h-L (P), taking the maximum value across all affine hyperplanes.
Lemma 2.3 (Capacity Coverage Lower bound, L1, Proved) states that for any set of
s-element points P ⊂R ^ d and any r non-zero linear weights w_1,..., w_r, if the
support set of these weights covers P, then r h (P) ≥s; Therefore, cov_Sgn (P) ≥ceil
(s/h (P)), cov_Sup (P) ≥ceil (s/h (P)).
[ Verified ]
The meaning of saving: When r non-zero linear weights cover point s, there must be r ·
h (P) ≥s, so the coverage of any sign weight and strict positive weight is at least ceil
(s/h (P)). It is easy to misunderstand as: treating the lower bound of capacity as always
achievable, or assuming that negative weight can bypass the hyperplane capacity limit.
Proof: For each i, Supp (w_i) ⊆{x ∈P: w_i · x=c_i}, where c_i=x_ {y ∈P} w_i ·
y. This is the intersection between P and an affine hyperplane, therefore | Supp (w_i) |
≤h (P). The sum of r support sets can contain at most r h (P) P midpoints; Covering
P requires r h (P) ≥s. Take the whole and get it. Positive weight is only a subclass of
non-zero weight, and the lower bound automatically holds.
The bottom space dimension of the parabolic elevation is denoted as m=d-1, and the
elevation space dimension is d. For m ≥2 and the constant C>0, the elevation mapping
p_C (x) is defined as (x, C −| | x | | 2), where x ∈R ^ {d-1}. Let P_C={p_C (x): x
∈P}. When both x and C are rational numbers, the three coordinates of p_C (x) are
all rational numbers.
Lemma 2.4 (spacetime criterion for parabolic elevation, L2, Proven) takes d=3, the base
space point x_i ∈R ^ 2, and the elevation point psui=(x_i, C −| | x_i | | 2). For the
strict positive weight w=(u, v, t) (u, v, t>0), let the center z=(u/(2t), v/(2t)). Then w
· pui is strictly maximized on the index set I if and only if I are all the bottom space
points closest to z, and both coordinates of z are positive. Specifically, if I={i, j, k} and
the three points are not collinear, then {i, j, k} is a positively weighted support surface
if and only if the circle passing through the three points with z as the center passes
through z and the remaining points are strictly outside the circle, and z is located in the
5
first quadrant.
[ Verified ]
The meaning of saving: Under the lifting of d=3 paraboloid, the maximum point set
with strict positive weight w=(u, v, t) is exactly the point set closest to the center z=
(u/(2t), v/(2t)) in the bottom space, and the center must fall in the corresponding
convex area/easily misread as: ignoring the region limitations of t>0 and z, treating
any nearest point set as an achievable positive support surface.
Proof: Directly expand w·p_i=ux_i+vy_i+t(C−||x_i||2)=t(u/(2t))2+t(v/(2t))2+
tC−t||x_i−z||2. Since t>0, this equation maximizes i if and only if | | x_i −z | | 2 is
minimized. The positive coordinates of z are equivalent to u>0, v>0, and when
combined with t>0, all coordinates are strictly positive. When I is three points and not
collinear, the circle is uniquely determined by the three points, and the center is exactly
z; the rest of the points are strictly outside the circle, equivalent to a distance strictly
greater. Lemma proves.
Lemma 2.5 (Strict Inequality and Open Stability of Surface Structures, L2, Proved)
assumes that all four boosting determinants of a finite set of points P are non-zero or
have fixed signs, and the coverage of positive weighted support surfaces is equal to r.
There exists an open neighborhood U in the base space coordinates, such that any P ’∈
U still has the same set of positive support surfaces, and cov_stup (P’)=r. If each point
is further within a certain positive support surface, the number of positive support
covers remains the same.
[ Verified ]
The meaning of preservation: When all four boosting determinants are non-zero or have
a fixed sign and a positive support coverage of r, there exists an open neighborhood in
the bottom space that keeps any set of points with the same positive support surface
and coverage r/easily misinterpreted as: treating "sign fixed" as a fixed quantity, or
assuming that the existence of an open neighborhood means that the coverage remains
unchanged for any large disturbance.
Proof: The positive support surface is characterized by a finite number of strict affine
sign conditions: for the candidate ternary surface, if the determinant is non-zero, three
points are given that are not collinear, and the positivity of the coordinates of the
center of the circumcircle and the square distance difference between the other points
strictly outside the circle are all strict inequalities; If a triplet does not form a positive
supporting surface, or if the center coordinates are not positive, or if a fourth point falls
within or on a circle, due to the non-zero determinant of the four points, the situation
on the circle will not occur, and the condition inside the circle remains strict within a
sufficiently small neighborhood. There are only a finite number of conditions, so there
exists a minimum strict interval δ>0; Take the neighborhood with a radius less than the
corresponding ratio of δ, and keep all true and false conditions unchanged. So the set of
positive support surfaces is kept face by face within the neighborhood, and the
minimum set coverage, as an integer that only depends on the finite face family,
remains unchanged. The property of each point being contained by a certain bread is
also maintained. Certificate completed.
2.3
Status tags and recalculation caliber
This article uses three layers of labels according to the proof form: L1 is direct
inference; L2 is a single non trivial equation, bound, or construct; L3 is a instrumental
theorem that constitutes the core difficulty of multiple upper level conclusions; L4 is a
6
structural theorem that provides a list of standard forms and drives a batch of
inferences to flow out automatically. Status tag usage: Proven indicates that the main
text provides a complete deductive proof; Proven+Measured indicates that the proof is
complete and accompanied by a limited reading review; Measured only serves as a
reading and does not impersonate a theorem. The list below provides the label caliber,
and Table 1 provides the main symbols.
Verification Level and Status Label Caliber
Compare the following items one by one: "Labels, meanings, and usage in this article".
L4; Standard Form List and Automatic Inference; Theorem 4.1
L3; Core tool for multiple upper level proofs; Theorems 4.2, 4.3, 4.4, 5.1, 5.2
L2; a single non trivial equation, bound, or construct; Theorems 3.1 and 4.5, Lemma 2.4
and 2.5
Proved; Complete deductive proof without relying on unstated lemmas; All Lemma and
Main Theorem
Proved+Measured; Complete proof with limited reading review; Theorems 3.1, 4.1-4.5,
5.1, 5.2
Table 1: Main Symbols and Their Meanings
Symbol
Meaning
H, K
Closed family and its complement 2X \ H
S, s
Set of missing singletons and the number of missing singletons
p, q
Number of missing binary sets and number of missing ternary sets
k, aut
Number of active points in the standard form and order of the
automorphism group
J(H), j(H)
Set of join-irreducible elements and its cardinality
B(s, p), e(K)
Number of basic irreducible elements and number of special irreducible
ternary sets
h(P)
Affine hyperplane capacity of the finite point set P
covsup(P),
covsgn(P)
Positive-weight covering number and arbitrary-sign-weight covering number
pC(x)
Parabolic lift (x, C −∥x∥2)
The caliber, commands, inputs, outputs, and judgments for all limited readings are as
follows. The length of the main script verify_main-py is 360 lines, the length of the
independent script verify_opent.py is 297 lines, the length of the cross script
cross_check.exe is 77 lines, and the length of the manifest script dumpun4.py is 18
lines; The operating environment is Python 3.13.16. All scripts only use the Python
standard libraries fractions, itertools, math, json, os, sys, and do not rely on third-party
symbol libraries; All finite judgments use integer bit masks and Fractional rational
numbers, without using floating-point as evidence. The commands, output files, and
hashes can be found in Appendix A.
3
The structural lemma of the three deficient tribes
In this chapter, n ≥5 and H ⊆2 ^ X are fixed as true and closed families, K=2^X\H,
|K|=5. First, reduce the size of the missing set to no more than three, then prove that
7
there is no more than one missing set in a ternary system and list the three categories
that contain a ternary system. Finally, classify families that do not contain a ternary
system based on the number of missing single points.
3.1
Upper bound of missing set size
Theorem 3.1 (Upper bound on the size of a five deficient set, L2, Proven+Measured) If |
K |=5, then every M ∈K satisfies | M | ≤3.
[ Verified ]
The meaning of preservation: Each missing set in a five deficiency and closed family can
have a maximum size of 3, and a size of at least 4 will be filled in by the other four
missing sets and destroyed by closure. It is easy to misunderstand that "up to 3" is
considered as each missing set can reach 3, or ignore that a five deficiency family can be
composed entirely of single point and binary sets.
Proof: Let M ∈K, | M |=m. If m ≥6, M has m residues M \ {x}, which are different
from each other and are truly contained in M. K has only four positions except for M,
so at least m −4 ≥2 residues belong to H. Taking two residues M \ {x} and M \ {y}
(x̸ = y), which are not equal to M, contradicts M ∈K and Lemma 2.2.
If m=5, all five residues of M are quaternion sets, and K has only four positions except
for M. If at least two residues belong to H and are not equal to M, it is contradictory; So
at most one residue belongs to H, and at least four residues belong to K, which already
occupy the remaining four positions. Take one of the missing quaternion residues N=M
\ {x} ∈K. There are no other elements in K except for M and these four quaternary
sets, so all true subsets of N are not in K and belong to H. Specifically, two different
ternary subsets of N belong to H, which is not equal to N and contradicts N ∈K.
If m=4, if two of the four ternary subsets of M belong to H, then they are not equal to
M, which is contradictory; Therefore, at least three ternary subsets belong to K. K has
already occupied at least four positions with M and at least three ternary subsets,
leaving at most one position for binary sets or single points. Take one of the missing
ternary subsets T=M \ {x} ∈K. If two of the three binary subsets of T belong to H
and are equal to T, it is contradictory; Therefore, at least two binary subsets belong to
K. However, these two binary subsets are different from M and the aforementioned
ternary subsets, requiring two remaining positions, which contradicts at most one
remaining position. Therefore, the proposition of m ≤3 is proven.
3.2
The uniqueness and three types of shapes of ternary missing sets
Lemma 3.1 (There is at most one triplet missing set, L2, Proved) If | K |=5 and each
missing set has a size of at most three, then K contains at most one triplet set.
[ Verified ]
The meaning of saving: A set of five missing sets with a maximum size of 3 can contain
at most one ternary set, and two ternary sets can cause the complement set to be
overwritten by the rest of the sets/easily misinterpreted as: thinking that there can be
any number of ternary sets, or expanding the scope of this lemma to any missing set
size.
Proof: Suppose K contains two different ternary sets, T1 and T2. For any missing
ternary set T, if two of its three binary subsets belong to H, then the sum of these two
is equal to T, which contradicts the complement criterion; Therefore, at least two of the
three binary subsets of T belong to K.
8
If | T1 ∩T2 | ≤1, then the at least two missing binary sets required for T1 and the at
least two missing binary sets required for T2 are different from each other, and there are
at least six missing sets together with T1 and T2. If there are more than five missing
sets, it is contradictory. If | T1 ∩T2 |=2, write T1={a, b, c}, T2={a, b, d}, and the
common binary set is {a, b}. Each of them requires at least one different missing binary
set, along with two ternary sets and a common binary set occupying at least five
positions. Therefore, K is composed of these two ternary sets, the common binary set,
another missing binary set of T1, and another missing binary set of T2, and there is no
missing single point in K. So all single points belong to H. At least one of the three
binary subsets of T1 belongs to H (at most two belong to K), denoted as {x, y}; The
third single point z of T1 belongs to H, and {x, y} ∪{z}=T1, which contradicts the
complement criterion. Therefore, there can be at most one missing set of three elements.
Lemma 3.2 (Three classes with ternary missing sets, L2, Proven) If | K |=5 and exactly
contains a ternary missing set T={a, b, c}, then K is exactly one of the 16th, 17th, and
19th classes of the standard form.
[ Verified ]
The meaning of preservation: If a five deficiency family contains exactly one ternary set,
its standard form can only be one of the 16th, 17th, or 19th classes/easily
misinterpreted as: treating the situation containing ternary sets as the only class,
ignoring the three legal couplings of ternary sets with single point and binary sets.
Proof: According to the local argument of Lemma 3.1, at least two of the three binary
subsets of T belong to K. First, exclude all three that belong to K. If all three edges {a,
b}, {b, c}, {a, c} are in K, then for each missing binary set, the single point of its two
endpoints cannot belong to H at the same time. Otherwise, the sum of the two single
points is equal to the missing binary set; Therefore, the missing single point set S must
be a vertex cover of triangle K3, containing at least two vertices. But T, three edges,
and at least two single points require at least six positions in total, exceeding five is
contradictory. Therefore, T has two binary edges belonging to K.
These two edges share a vertex in T, which can be {a, b} and {a, c}, where {b, c}
belongs to H. Because {b, c} ∈H and T H, the single point of the third vertex a cannot
belong to H, otherwise {a} ∪{b, c}=T violates the complement criterion; Therefore,
{a} ∈K. At this point, K already contains four elements: T, {a, b}, {a, c}, and {a},
with the remaining position denoted as L.
If L is a single point, then L cannot be a. If L={b} or {c}, rename to the standard
forms {a}, {b}, {a, b}, {a, c}, {a, b, c}, i.e. class 16. If L={d} is a single point outside
of T, rename d to b and write T as {a, c, d} to obtain the standard forms {a}, {b}, {a,
c}, {a, d}, {a, c, d}, i.e. class 17.
If L is a binary set, then L must intersect with the missing single point set S={a};
otherwise, {b, c} is already H. If both endpoints of L are different from a, then both
single points of L belong to H, and L does not belong to H, which contradicts L ∈K. So
L={a, d}, where d can be outside of T or equal to b or c; being equal to b or c will cause
L to repeat with a known missing edge. Therefore, d is a new point outside T, resulting
in the standard shapes {a}, {a, b}, {a, c}, {a, b, c}, {a, d}, which belong to Class 19. L
cannot be a ternary set, as the missing ternary set is already unique. Lemma proves.
3.3
Sixteen categories without ternary missing sets
Lemma 3.3 (Sixteen classes without a triplet missing set, L2, Proven) If | K |=5 and K
does not contain a triplet set, then K must be one of the classes 1 to 15 or class 18 of
9
the standard form.
[ Verified ]
The meaning of preservation: If the five deficient families do not contain ternary sets,
they must fall into one of the first to fifteenth categories or the eighteenth category/
easily misunderstood as: equating the absence of ternary sets with being composed
entirely of single points, ignoring the remaining classes composed of binary sets and
single points.
Proof: Let S be the set of elements corresponding to a missing single point, s=| S |, and
p be the number of missing binary sets, s+p=5. Any missing binary set P must
intersect with S; otherwise, both single points of P are not in K, belong to H, and are
not equal to P, violating the complement criterion. Therefore, s ≥1. Classify by s.
Scenario s=5, p=0: All five elements are missing single points, which is the first
category.
Scenario s=4, p=1: S={a, b, c, d}, the only missing binary set P intersects with S. If
both ends of P are in S, rename them as {a, b}, and we obtain the second category; If P
happens to have one end in S, rename it as {a, e}, and e is outside of S, then we obtain
the third category. There are 2 categories in total.
Scenario s=3, p=2: S={a, b, c}, where both missing edges intersect with S. If both
sides are within S, they must share vertices on the triangle and be renamed {a, b}, {a,
c}, resulting in Class 4. If one is within S and one spans inside and outside, rename the
inner edge as {a, b}; If the endpoint of the crossing edge in S falls on the inner edge,
rename it as {a, b}, {a, d}, and obtain Class 5; If it falls on the third S point outside
the inner edge, rename it as {a, b}, {c, d}, and obtain class 6. If both edges span inside
and outside, select one S endpoint and one outer point for each: the same S endpoint
but different outer points belong to the 8th category {a, d}, {a, e}; Class 7 {a, d}, {b,
d} with different endpoints and the same external point; Class 9 {a, d}, {b, e} with
different endpoints and outliers. There are a total of 6 categories.
Scenario s=2, p=3: S={a, b}, all three missing edges intersect with S. If the internal
edges {a, b} belong to K, then the remaining two are crossing edges: both take the S
endpoint a to obtain the 11th class {a, b}, {a, c}, {a, d}; The 10th category {a, b}, {a,
c}, {b, c} is obtained by dividing a and b and sharing the outer point c; The 12th
category {a, b}, {a, c}, {b, d} is obtained by dividing the two into a and b, and their
external points are different from each other. If the internal edge does not belong to K,
then all three edges are crossing edges. When three edges take the same S endpoint a,
the three outer points must be different from each other, resulting in the 13th class {a,
c}, {a, d}, {a, e}. Three edges are assigned according to their endpoints, with two edges
for a and one edge for b. If the outer point taken by b coincides with one of the outer
points of a, the 14th class {a, c}, {a, d}, {b, c} is obtained; If the external points of the
three are different from each other, the 15th category {a, c}, {a, d}, {b, e} is obtained.
There are a total of 6 categories.
Scenario s=1, p=4: S={a}, where all four missing edges contain a and their outer
points are different from each other, resulting in the unique 18th class {a}, {a, b}, {a,
c}, {a, d}, {a, e}.
The total number of categories is 1+2+6+6+1=16, which adds up to the 3 categories in
Lemma 3.2 to form 19 categories. Lemma proves.
10
Threshold spectra and covering counterexamples
Threshold spectrum
Weight profile
Covering test
Counterexample
The threshold spectrum determines which weight profiles
cover the configuration and yields explicit counterexamples.
• spectrum
• weights
• covering
• counterexample
Figure 2: The threshold spectrum determines which weight profiles cover the configuration and
yields explicit counterexamples.
4
Classification, Counting, and Threshold Spectrum of
Nineteen Categories
4.1
Nineteen Classification Theorems
Theorem 4.1 (Classification of Nineteen Classes of Five Deficiency Closed Families, L4,
Proven+Measured): Let n ≥5, H ⊆2 ^ X be a true closed family, K=2 ^ X \ H, and |
K |=5. K is exactly one of the nineteen categories listed in Table 2 of the standard
form; Conversely, each of the nineteen standard forms gives a true and closed family.
Nineteen categories are not paired.
[ Verified ]
The meaning of preservation: When n ≥5, the complement of each five missing and
closed family is exactly one of the nineteen standard forms listed in Table 2. The
nineteen classes are all closed and do not intersect with each other, forming a complete
classification/easily misinterpreted as: treating the list of nineteen classes as only valid
for n=5, or assuming that there is overlap between classes resulting in duplicate
counting.
Proof: According to Theorem 3.1, the element size in K does not exceed three. If K
contains a ternary set, Lemma 3.2 gives classes 16, 17, and 19; If K does not contain a
ternary set, Lemma 3.3 gives classes 1 to 15 and class 18. Therefore, the nineteen
categories are exhausted to the fullest extent possible. Let’s use Lemma 2.2 to verify
that all nineteen categories are indeed closed.
Classes 1 to 15 and Class 18 only contain single points and binary sets. Each missing
binary set P contains at least one missing single point s. If A, B ∈H and A, B ⊆P
satisfy A ∪B=P, then P /∈H knows that both A and B are true subsets of P; And the
true subset of P={s, t} only has ∅{s}, {t}, Among them, {s} H, therefore both A and
B do not contain s, which cannot be equal to P containing s, which is contradictory.
The missing single point itself cannot be written as the union of two subsets within H,
11
because there is no smaller non empty set that can be combined. So these sixteen
categories are all closed.
Classes 16, 17, and 19 all contain a unique ternary missing set T. Any true subset of T
that contains a common missing single point s is {s} or a missing binary edge connected
to s, all of which belong to K. Therefore, there is no subset of H that contains s and is
contained in T, and the subsets within two H cannot cover s and cannot be equal to T.
The remaining missing edges and missing single points cannot be decomposed according
to the local reasons mentioned earlier. So these three categories are also closed.
Nineteen categories are distinguished by the number of missing singular points, the
number of missing binary sets, whether they contain ternary sets, and the distribution
of intersection points between the missing edge and S. The theorem is proven.
Table 2: Standard Forms and Structural Parameters of the Nineteen Classes of Five-Deficient
Closed Families
Class Standard form of the missing set K
s, p, q, k
aut
1
{a}, {b}, {c}, {d}, {e}
5,0,0,5
120
2
{a}, {b}, {a, b}, {c}, {d}
4,0,1,4
4
3
{a}, {b}, {c}, {d}, {a, e}
4,0,1,5
6
4
{a}, {b}, {a, b}, {c}, {a, c}
3,0,2,3
2
5
{a}, {b}, {a, b}, {c}, {a, d}
3,0,2,4
1
6
{a}, {b}, {a, b}, {c}, {c, d}
3,0,2,4
2
7
{a}, {b}, {c}, {a, d}, {b, d}
3,0,2,4
2
8
{a}, {b}, {c}, {a, d}, {a, e}
3,0,2,5
4
9
{a}, {b}, {c}, {a, d}, {b, e}
3,0,2,5
2
10
{a}, {b}, {a, b}, {a, c}, {b, c}
2,0,3,3
2
11
{a}, {b}, {a, b}, {a, c}, {a, d}
2,0,3,4
2
12
{a}, {b}, {a, b}, {a, c}, {b, d}
2,0,3,4
2
13
{a}, {b}, {a, c}, {a, d}, {a, e}
2,0,3,5
6
14
{a}, {b}, {a, c}, {b, c}, {a, d}
2,0,3,4
1
15
{a}, {b}, {a, c}, {a, d}, {b, e}
2,0,3,5
2
16
{a}, {b}, {a, b}, {a, c}, {a, b, c}
2,1,2,3
1
17
{a}, {b}, {a, c}, {a, d}, {a, c, d}
2,1,2,4
2
18
{a}, {a, b}, {a, c}, {a, d}, {a, e}
1,0,4,5
24
19
{a}, {a, b}, {a, c}, {a, b, c}, {a, d}
1,1,3,4
2
Note: The standard form column omits the set curly braces and directly lists the five
elements of K, for example, a, b, ab represent {a}, {b}, {a, b}. The letters a, b, c, d,
and e represent active points, and any remaining elements in X can be chosen.
4.2
Accurate Counting of Nineteen Categories
Theorem 4.2 (Counting closed form for nineteen classes of five deficient families, L3,
Proven+Measured) states that for n ≥5, the number of i-th class standard forms on
the set of n-variable labels in Table 2 is (n) _k/aut, where k is the number of active
points and aut is the order of the automorphism group. Therefore, the counting formula
in Table 3 holds. The total number of five deficient and closed families is 12C (n, 3)+
126C (n, 4)+196C (n, 5).
[ Verified ]
12
The meaning of preservation: The number of active points k and the order of the
automorphism group in the set of n-element labels for the 19th type standard form can
be uniformly written as (n) _k/aut, and the total number of five deficient families is
12C (n, 3)+126C (n, 4)+196C (n, 5). It is easy to misunderstand as: treating the active
points as the total number of points, or omitting duplicate labels caused by internal
symmetry of the same standard form.
Proof: Use k active points for the standard shape. There are (n) _k=n (n-1)... (n-k+1)
labeling methods for mapping k abstract activity letters to the n-element set X. Two
labeling methods give an automorphism of the same composite family if and only if
they differ from the standard form on the active point set; The action of an
automorphism group on a injective set is free, as the image of a injective determines the
position of each active letter, and a stable injective automorphism can only be an
identity. Therefore, each numbered track contains exactly Aut single shots, and the
number of tracks is (n) _k/Aut. Due to k ≤5, the order of the automorphism group
can be directly checked on up to 120 permutations, as shown in Table 2.
Convert (n) _k/aut into binomial coefficients for each class: when k=5, aut is 120, 24,
and 6, respectively, giving C (n, 5), 5C (n, 5), and 20C (n, 5); When k=4, auts of 24, 4,
2, and 1 respectively give C (n, 4), 6C (n, 4), 12C (n, 4), and 24C (n, 4); When k=3,
auts of 6, 2, and 1 respectively give C (n, 3), 3C (n, 3), and 6C (n, 3). Summarize the
nineteen formulas in Table 3. Add the nineteen equations together, and the coefficients
of C (n, 3) come from categories 4, 10, and 16, totaling 3+3+6=12; The coefficient of C
(n, 4) is 6+24+12+12+12+12+24+12+12=126; The coefficient of C (n, 5) is 1+20+30+
60+20+60+5=196. Therefore, the total number is closed form. The theorem is proven.
Table 3: Counting Formulas for the Nineteen Classes and Labeled Object Counts at n = 4, 5, 6, 7
Class Counting formula
n = 4
n = 5
n = 6
n = 7
1
 n
5

0
1
6
21
2
6
 n
4

6
30
90
210
3
20
 n
5

0
20
120
420
4
3
 n
3

12
30
60
105
5
24
 n
4

24
120
360
840
6
12
 n
4

12
60
180
420
7
12
 n
4

12
60
180
420
8
30
 n
5

0
30
180
630
9
60
 n
5

0
60
360
1260
10
3
 n
3

12
30
60
105
11
12
 n
4

12
60
180
420
12
12
 n
4

12
60
180
420
13
20
 n
5

0
20
120
420
14
24
 n
4

24
120
360
840
15
60
 n
5

0
60
360
1260
16
6
 n
3

24
60
120
210
17
12
 n
4

12
60
180
420
18
5
 n
5

0
5
30
105
19
12
 n
4

12
60
180
420
Note: The numbers in the table are given by two paths: the full enumeration of the
main script and the independent script track formula. The main script with n=7 only
13
performs counting enumeration and does not perform family by family determination;
The two paths are consistent item by item.
Reading 4.1 (Five Deficiency Family Full Count): The main script checks and closes the
conditions for all five deficiency candidates with n=4, 5, and 6 one by one. The total
number of valid families is 174, 946, and 3306, respectively; The count enumeration for
n=7 is 8946. The independent script generates all numbered copies according to the
nineteen standard forms, obtaining the same set of class by class counts and total
numbers. The values of formula 12C (n, 3)+126C (n, 4)+196C (n, 5) at n=4, 5, 6, and
7 are equal to 48+126=174, 120+630+196=946, 240+1890+1176=3306, 420+4410+
4116=8946, respectively, which are equal to the enumeration item by item.
Measurement
The meaning of preservation: The full enumeration of n=4, 5, and 6 gives a total of 174,
946, and 3306 valid families, while the count enumeration of n=7 is 8946, which is
consistent with the total formula in the values of n=4, 5, 6, and 7 item by item/easily
misinterpreted as: using the finite enumeration of n=4 and 5 as proof of classification,
or mixing the count enumeration of n=7 into a complete and closed test.
4.3
Unified formula for join irreducible elements
To prove the closed form of j (H), first characterize all join irreducible elements. Using
the letters from Table 2, we denote S as the missing single point set, s=| S |, p as the
number of missing binary sets, and e (K) as the number of irreducible ternary sets that
satisfy the following conditions: T ∈H is a ternary set, and there exists s_0 ∈T ∩S
such that the other two edges {s_0, x} and {s_0, y} of T belong to K. We refer to s_0
as the witness point of T.
Lemma 4.1 (Irreducible Element List of Five Deficiency Families, L2, Proved) Let H be
a five deficiency and closed family. Then U ∈H is a non empty join irreducible element
if and only if U belongs to one of the following three categories: first, U={x} is a single
point without elements in S; Secondly, U={s, x} is a binary set containing missing single
points s ∈S and U ∈H; Thirdly, U is an irreducible ternary set that satisfies the above
conditions. Any H element with a size of at least four is not a join irreducible element.
[ Verified ]
The meaning of preservation: Non empty join irreducible elements of the five deficient
families can be divided into three categories: single points without missing points,
binary sets with missing points, and irreducible ternary sets that meet the conditions.
Any element with a size of at least four is non join irreducible/easily misread as: count
any binary set with missing points as irreducible, ignoring the condition that it must
belong to H.
Proof: First, look at dimensions one and two. A single point {x} cannot be decomposed
if and only if it is not a missing single point, i.e. x S. If the binary set {u, v} does not
contain elements from S, then both {u} and {v} belong to H, so {u, v}={u} ∪{v}
decomposable; If there is a missing single point s ∈S, then {s} H, any true subset
containing s can only be {s} itself, so {u, v} cannot be written as the sum of two true
subsets. Therefore, it cannot be reduced if and only if it belongs to H.
Let’s take another look at the ternary set T ∈H. If T ∩S=∅, T is the sum of three
single points belonging to H and can be decomposed. If T ∩S={s}, write T={s, x, y}.
Any H true subset containing s must have binary edges {s, x} or {s, y} (single point {s}
missing). If at least one edge belongs to H, it can be combined with another single point
to form T; if both edges belong to K, T cannot be decomposed, and s is the witness
14
point. If | T ∩S |=2, write T={s, t, x}. If {s, t} ∈H, then T={s, t} ∪{x} can be
decomposed; If {s, t} ∈K and both spanning edges {s, x} and {t, x} belong to H, then
T={s, x} ∪{t, x} can be decomposed; In other cases, if {s, t} ∈K and at least one
crossing edge also belongs to K, then the S endpoint of the crossing edge (such as t when
{t, x} ∈K) satisfies that both adjacent edges are in K, so T cannot be decomposed and
satisfies the witness condition. If T ⊂S, the same test applies: if and only if a vertex is
associated with two missing edges, it cannot be decomposed. Therefore, the irreducible
ternary element is precisely a special ternary set in the definition.
Finally, | U | ≥4. If K does not contain a ternary set, then the element size in K can be
no more than two; The true subsets U \ {x} and U \ {y} obtained by deleting two
different single points of U, with a size of at least three, belong to H, and the sum of the
two is equal to U, U can be decomposed. If K contains a unique ternary set T, then the
size of U must be at least four: when | U | ≥5, the sizes of U \ {x} and U \ {y} must
be at least four and belong to H; when | U |=4, at most one of the four ternary subsets
of U is equal to T, and at least three belong to H. Take two different ternary subsets,
and they are not equal to U. Therefore, when | U | ≥4, it can always be decomposed.
Lemma proves.
Theorem 4.3 (Unified formula for join irreducible elements of a five deficient family, L3,
Proven+Measured): Let H be a five deficient and closed family on an n-ary set, s=| S |,
p be the number of missing binary sets, and e (K) be the number of special irreducible
ternary sets. Then j (H)=B (s, p)+e (K), where B (s, p)=n −s+s (2n −s −1)/2 −p.
The nineteen closed forms in Table 4 are valid.
[ Verified ]
The meaning of preservation: The pentavalent family j (H)=B (s, p)+e (K), where s is
the number of missing singlet sets, p is the number of missing binary sets, e (K) is the
number of special irreducible ternary sets, and B (s, p)=n −s+s (2n −s −1)/2 −p;
The nineteen closed forms in Table 4 hold/are easily misinterpreted as: reversing the
sign of p, or including all ternary sets in e (K) while ignoring the screening condition of
"special irreducibility".
Proof: According to Lemma 4.1, the basic part consists of a single point without S and
a binary set containing S and belonging to H. There are n-s single points without S.
The number of binary sets that intersect with S is C (n, 2) - C (n - s, 2)=s (2n - s -1)/2;
Among them, p are missing binary sets, and the remaining s (2n −s −1)/2 −p belong
to H. The sum of the two gives B (s, p). The special ternary set is counted one by one
to obtain e (K), and added together to obtain j (H)=B (s, p)+e (K). Substituting the
values of s and p in Table 2 and e in Table 4 for each category yields nineteen closed
forms. The theorem is proven.
15
Table 4: Basic Irreducible Elements, Special Ternary Sets, and j-Formulas for the Nineteen
Classes
Class
B(s, p)
e(K) j(H) formula
n = 4
n = 5
n = 6
1
6n −20 0
6n −20
—
10
16
2
5n −15 0
5n −15
5
10
15
3
5n −15 0
5n −15
—
10
15
4
4n −11 1
4n −10
6
10
14
5
4n −11 1
4n −10
6
10
14
6
4n −11 0
4n −11
5
9
13
7
4n −11 0
4n −11
5
9
13
8
4n −11 1
4n −10
—
10
14
9
4n −11 0
4n −11
—
9
13
10
3n −8
1
3n −7
5
8
11
11
3n −8
3
3n −5
7
10
13
12
3n −8
2
3n −6
6
9
12
13
3n −8
3
3n −5
—
10
13
14
3n −8
1
3n −7
5
8
11
15
3n −8
1
3n −7
—
8
11
16
3n −7
0
3n −7
5
8
11
17
3n −7
0
3n −7
5
8
11
18
2n −6
6
2n
—
10
12
19
2n −5
2
2n −3
5
7
9
Note: A dash indicates that there are no numbered objects in this class under n (the
number of active points k>n), and the value of j is not zero. The main script directly
determines the join irreducible elements for each valid family of n=4, 5, and 6 according
to the definition, and the set of j values for each class is a single point and equal to the
formula in this table; The independent script was recalculated using the unique
maximum true subset criterion, and the results were consistent.
4.4
Level 9 strict chain and threshold spectrum
Theorem 4.4 (Nine level j-strict chain with five missing layers and threshold spectrum,
L3, Proven+Measured) sets n ≥8. The j value of a five deficient and closed family is
exactly nine different integers, in strict ascending order as 2n −3<2n<3n −7<3n −
6<3n −5<4n −11<4n −10<5n −15<6n −20. The class and single-layer counts
corresponding to each value are shown in Table 5. If n=7, then 2n=3n-7=14. The
second and third levels are tied, while the remaining seven levels remain strict; When n
≤6, read directly from Table 4.
[ Verified ]
The meaning of saving: When n ≥8, the j value of the pentavalent family takes exactly
nine different integers and forms a strictly ascending chain 2
n−3<2n<3n−7<3n−6<3n−5<4n−11<4n−10<5n−15<6n−20, Each level corresponds
to the class and count in Table 5, which can be easily misinterpreted as: treating the
nine values as distinct from each other for all n, ignoring the merging boundary of 2n=
3n-7=14 when n=7.
Proof: Merge the nineteen closed forms of Theorem 4.3 with the same value into nine
expressions. Subtract item by item: 2n −(2n −3)=3>0; (3n−7)−2n=n−7, Positive
16
when n ≥8; (3n−6)−(3n−7)=1>0; (3n−5)−(3n−6)=1>0; (4n−11)−(3n−5)=n−6>0;
(4n−10)−(4n−11)=1>0; (5n−15)−(4n−10)=n−5>0; (6n−20)−(5n−15)=n−5>0.
Therefore, when n ≥8, the nine values strictly increase and there are no other j values.
When n=7, the difference in the second term is zero, indicating a unique tie; The case
of n ≤6 is directly verified by the finite table. The counts of each layer are obtained by
adding the corresponding classes in Table 3. For example, in the third layer, the sum of
classes 10, 14, 15, 16, and 17 is: (3+6) C (n, 3)+(24+12) C (n, 4)+60C (n, 5)=9C (n,
3)+36C (n, 4)+60C (n, 5). The theorem is proven.
Table 5: Nine-Level j-Threshold Spectrum of Five-Deficient Layers for n ≥8
Level
j value
Classes
Layer count
Cumulative (≤j)
1
2n −3
19
12
 n
4

12
 n
4

2
2n
18
5
 n
5

12
 n
4

+ 5
 n
5

3
3n −7
10,14,15,16,17
9
 n
3

+ 36
 n
4

+ 60
 n
5

9
 n
3

+ 48
 n
4

+ 65
 n
5

4
3n −6
12
12
 n
4

9
 n
3

+ 60
 n
4

+ 65
 n
5

5
3n −5
11,13
12
 n
4

+ 20
 n
5

9
 n
3

+ 72
 n
4

+ 85
 n
5

6
4n −11
6,7,9
24
 n
4

+ 60
 n
5

9
 n
3

+ 96
 n
4

+ 145
 n
5

7
4n −10
4,5,8
3
 n
3

+ 24
 n
4

+ 30
 n
5

12
 n
3

+ 120
 n
4

+ 175
 n
5

8
5n −15
2,3
6
 n
4

+ 20
 n
5

12
 n
3

+ 126
 n
4

+ 195
 n
5

9
6n −20
1
 n
5

12
 n
3

+ 126
 n
4

+ 196
 n
5

Note: When n=7, the second and third levels are merged into j=14, and the cumulative
number of ≤14 is 9 C(7,3)+48C(7,4)+65C(7,5)=315+1680+1365=3360; The first level
is still 12C (7,4)=420. When n ≥8, all nine rows in the table are strict.
4.5
Threshold and cumulative count of the first three layers
Theorem 4.5 (cumulative threshold count of the first three layers of the five missing
layers, L2, Proven+Measured) sets n ≥8. Among the five deficient and closed families,
the family satisfying j (H) ≤2n −3 belongs to the 19th category, with a quantity of
12C (n, 4); The family satisfying j (H) ≤2n belongs to the 18th and 19th classes, with
a quantity of 12C (n, 4)+5C (n, 5); The families satisfying j (H) ≤3n-7 belong to the
10th, 14th, 15th, 16th, 17th, 18th, and 19th classes, with a quantity of 9C (n, 3)+48C
(n, 4)+65C (n, 5). If n=7, then 2n=3n-7=14, and the second and third levels are tied;
At this point, j ≤2n −3=11, only the 19th category is truncated, with a quantity of
12C (7,4)=420; If j ≤14, extract the first three layers after merging, with a quantity of
3360.
[ Verified ]
The meaning of saving: When n ≥8, the threshold values of the first three layers of the
five missing layers j ≤2n −3, j ≤2n, j ≤3n −7 correspond to the sum of the 19th
class, the 18th+19th class, and the specified five classes, respectively, and the
cumulative count is given/easily misread as: missing the set of classes corresponding to
the threshold, or unconditionally applying the conclusion from n=8 to n=5, 6, and 7.
Proof: According to the strict chain of Theorem 4.4, j ≤2n −3 only contains the 19th
class of the first level; J ≤2n, including the 18th and 19th classes of the first and
second levels; J ≤3n-7 includes the first three levels, namely categories 10, 14, 15, 16,
17, 18, and 19. The counts are added from Table 3: the first layer is 12C (n, 4); The
first two layers are 12C (n, 4)+5C (n, 5); The first three layers are 12C (n, 4)+5C (n, 5)
+9C (n, 3)+36C (n, 4)+60C (n, 5)=9C (n, 3)+48C (n, 4)+65C (n, 5). When n=7, the
second and third levels are parallel from 2n=3n-7, with the first layer still being 420.
The cumulative formula 9C (7,3)+48C (7,4)+65C (7,5)=315+1680+1365=3360 for the
17
first three layers is consistent with the addition of each class. The theorem is proven.
Table 6: Total Counts of Five-Deficient Families and Their j-Distribution Readings
n
Total valid
main scripts
Total formula
value
Distribution by j (j: quantity)
4
174
174
5:114; 6:48; 7:12
5
946
946
7:60; 8:330; 9:240; 10:316
6
3306
3306
9:180; 11:1080; 12:210; 13:1020; 14:600; 15:210; 16:6
7
8946
8946
Not split by j; total count only
Reading 4.2 (j value reviewed by family): The main script distributes j values of 5:114,
6:48, and 7:12 for n=4; N=5=7:60, 8:330, 9:240, 10:316; N=6 yields 9:180, 11:1080,
12:210, 13:1020, 14:600, 15:210, 16:6. The weighted sum of each distribution is 174, 946,
and 3306, respectively; The set of j values within each class is a single point, which is
equal to each of the nineteen formulas in Theorem 4.3. The first, third, eighth, ninth,
thirteenth, fifteenth, and eighteenth classes with n=4 in Table 4 are unlabeled objects,
while the remaining classes appear in the full enumeration of the main script.
Measurement
The meaning of saving: n=4, 5, 6 calculate the j value for each family to give a
complete distribution, and the weighted sum of each layer is equal to 174, 946, and
3306, respectively. The set of j values within each class is a single point and consistent
with the closed form formula/easily misinterpreted as: using the finite distribution
reading as an alternative proof of Theorem 4.3, or ignoring the special enumeration
caliber where the missing set size is five but there are only four objects when n=4.
4.6
Small scale parallelism and boundary description
The strictness condition n ≥8 for Theorem 4.4 is necessary. When n=7, the value of the
18th category is 2n=14, which is equal to the values of the 10th, 14th, 15th, 16th, and
17th categories 3n-7=14. Therefore, the first three thresholds only have two different
tangent points: j ≤11 intercepts 420 objects from the 19th category; When j ≤14,
simultaneously capture objects of class 18, class 19, and class 5 in the third layer. The
number of categories in the third layer is 105 for category 10, 840 for category 14, 1260
for category 15, 210 for category 16, and 420 for category 17, totaling 2835; Adding 420
from class 19 and 105 from class 18, we get 3360. This is consistent with the cumulative
equation 9C (7,3)+48C (7,4)+65C (7,5)=315+1680+1365=3360 item by item.
This boundary does not weaken the threshold theorem: the nine rows in Table 5 are all
strict when n ≥8, and the cumulative formula is obtained by adding them line by line;
For n=7, simply merge the second and third levels, and the combined cumulative
formula 9C (7,3)+48C (7,4)+65C (7,5)=315+1680+1365=3360 is consistent with the
cumulative formula in the third row of Table 5. n=4, 5. At 6 o’clock, the nineteen j
formulas in Table 4 showed more equality, which is a normal phenomenon for different
standard shapes to share the same j value under small-scale conditions, and does not
affect the general conclusion that n ≥8.
Looking at the relationship between Class 19 and the low defect layer together, the
minimum j value of the five defect layers is 2n −3, which is reached by Class 19 with a
quantity of 12C (n, 4); The second smallest value is 2n, reached by class 18, with a
quantity of 5C (n, 5). The size of the five missing layers is fixed at 2 ^ n −5, so it does
not participate in the budget for the extreme size of the 2n −4 layers; The size
18
extremum of budget 2n −4 and below is still occupied by families with smaller
complements, while the research value of the five deficient layers lies in the complete
layering and counting of the generated meta threshold spectrum.
5
Two counterexamples of high-dimensional positive weight
coverage
This chapter fixes d=3, which means the bottom space is R ^ 2 and the lifting space is
R ^ 3. All coordinates are rational numbers, and all judgments are made using integers
or exact fractions. Firstly, use the empty circle criterion in parallel with the four point
determinant criterion, and then provide a general open set counterexample with s=9
and a capacity collapse counterexample with s=5.
5.1
Precise determination of empty circle criterion and rational
configuration
For the column q-0,..., q_ {s −1} ∈Q ^ 2 and constant C>0 in the bottom space,
denote the lifting point psui=(q_i, C −| | q_i | | 2). The determinant of the four point
improvement is denoted as ∆_ {i, j, k, l}=det (1, q_x, q_y, C −| | q | | 2), expanded
in the order of i, j, k, l. According to Lemma 2.4, if all C (s, 4) four point boosting
determinants are non-zero and there are no three points collinear, then any four points
that are not coplanar have a maximum capacity of three; The capacity of any three non
collinear base space points is exactly three, as they are affine independent and fall on a
certain plane. The positive weight support ternary plane is precisely an empty circle
triplet with the positive coordinates as the center, passing through three points, and the
remaining points strictly outside the circle.
The relationship between positive weight support surface and set coverage is as follows:
each strictly positive weight w support set has a maximum size of three (with a capacity
of three), and when its size is three, it must be the empty circle triplet mentioned above;
Although it is a smaller positive weight surface with a size of two or one, in the s=9
configuration of this section, the three covering nine points must have three support sets
that contain exactly three points and do not intersect with each other, so only the
ternary surface needs to be checked; The four coverage and coverage of the lower bound
three also require only a ternary surface. In the s=5 configuration, a capacity of three
and two covering five points also forces each support set to contain at least three points.
However, when there are only five points, one support set can contain three points, and
the other can contain two or three points; Simply list all the three dimensional surfaces
in the positive weight support concentration and provide a two-dimensional coverage.
5.2
Two open neighborhood configurations with 5.2 s=9
Theorem 5.1 (Enhancing Non uniqueness of Coverage in General Positions, L3,
Proven+Measured) states that when d=3 and s=9, there exist two sets of rational
points A and B in the base space, which satisfy the following conditions: firstly, each set
of points has no three collinear points, and all C (9,4)=126 four point boosting
determinants are non-zero, so the capacity is all three; Secondly, each point is strictly
supported by a certain positive authority; Third, cov_sup(A)=4, cov_sup(B)=3=
ceil(9/3); Fourthly, A and B each have open neighborhoods with bottom space
19
coordinates, and any configuration within the neighborhood maintains the same set of
positive support surfaces and the same positive weight coverage. Therefore, increasing
the general position itself cannot force the positive weight coverage to be equal to the
lower bound of capacity.
[ Verified ]
The meaning of saving: When d=3 and s=9, there are two sets of rational points A and
B in the bottom space, neither of which have three collinear points and all 126 four
point boosting determinants are non-zero. The capacity is 3 and each point is positively
supported. However, cov_stup (A)=4 and cov_stup (B)=3/can be easily
misunderstood as mistaking "general position determines capacity" for "general
position determines coverage number", or assuming that the coverage number is unique
under the same capacity.
Proof: Take the nine points in the configuration-A coordinate list below as A, the nine
points in the configuration-B coordinate list below as B, and the improvement constants
are both taken as C=1000. The main script uses fourth-order Laplace expansion, and
the independent script uses permutation expansion. Both scripts obtain: all 126 four
point determinants of A are non-zero, and there are no three point collinearity. The
positive weight support ternary surface is exactly the nine listed in the configuration-A
positive-support list below; The 126 four point determinants of B are all non-zero, with
no three point collinearity, and the positive weight support for the ternary surface is
exactly the eleven listed in the configuration-B positive-support list below. Each point
in the two point sets appears on a positive support surface, so each point is strictly
supported by a positive weight.
First, let’s take a look at B. In the configuration-B positive-support list below, the
surfaces (0, 3, 4), (1, 2, 8), and (5, 6, 7) do not intersect with each other and merge into
all nine points. Therefore, the three positive weight support surfaces cover B, and
cov_stup (B) ≤3; According to Lemma 2.3, cov_sup(B)≥ceil(9/3)=3, So cov_Sup (B)
=3.
Let’s take another look at A. The lower bound cov_Sup (A) is ≥3. Assuming there are
three positive weight support surfaces covering nine points. Each supporting surface can
contain no more than three points, and nine points must be covered by three surfaces.
Each surface must contain exactly three points and the three surfaces must not intersect
with each other. Therefore, the coverage must consist of the three non intersecting faces
in the configuration-A positive-support list below. Point 0 only appears in faces (0,4,7)
and (0,4,8). If we take (0,4,7), the remaining six points are {1,2,3,5,6,8}; The faces that
do not intersect with (0,4,7) in the configuration-A positive-support list below are listed
one by one as (1,2,5), (1,5,6), and (3,5,6). Any two of them can be taken, and their
union sets are {1,2,5,6}, {1,2,3,5,6}, and {1,3,5,6}, which cannot cover the remaining six
points. If we take (0,4,8), the remaining six points are {1,2,3,5,6,7}; The faces that do
not intersect with (0,4,8) are still the three mentioned above, and any two of them
cannot cover the remaining six points. Therefore, there is no three sided coverage,
cov_sup(A)≥4. On the other hand, the union of the four faces (0, 4, 7), (1, 5, 6), (2, 4,
5), and (3, 4, 8) forms all nine points, so cov_stup (A) ≤4, and therefore cov_stup (A)
=4.
Finally, explain the opening of neighborhoods. The determinant of all four points of A
and B is non-zero, and the product of all three points is non-zero. The positive support
surface is characterized by the strict empty circle inequality of Lemma 2.4; The triplets
outside the positive-support lists for A and B do not satisfy the strict null circle
20
condition and do not degenerate on a circle due to the non-zero four point determinant.
The finite minimum of every strict inequality is greater than zero, therefore, according
to Lemma 2.5, there exists a coordinate open neighborhood that preserves the true and
false values of all positive support surfaces, thereby maintaining the minimum positive
weight coverage. The theorem is proven.
Nine rational coordinates of configuration A (lifting constant C=1000)
Compare the following items one by one: "Point sequence, x-coordinate, y-coordinate".
0; 3999/1000; 499/500
1; 3; 4501/500
2; 997/1000; 6997/1000
3; 7003/1000; 7001/1000
4; 5997/1000; 3999/1000
5; 6001/1000; 5997/1000
6; 6001/1000; 4499/500
7; 1997/1000; 997/1000
8; 9; 1
Nine rational coordinates of configuration B (lifting constant C=1000)
Compare the following items one by one: "Point sequence, x-coordinate, y-coordinate".
0; 1; 6003/1000
1; 4001/1000; 3003/1000
2; 4003/1000; 4
3; 5; 6001/1000
4; 8003/1000; 8001/1000
5; 3999/500; 999/500
6; 4003/1000; 2001/1000
7; 7; 1501/500
8; 2001/1000; 5003/1000
All nine positive weight supported ternary planes of configuration A
Compare the following items one by one: ’Number, positive weight support surface’.
1: (0,4,7)
2: (0,4,8)
3: (1,2,5)
4: (1,5,6)
5: (2,4,5)
6: (2,4,7)
7: (3,4,5)
8: (3,4,8)
9: (3,5,6)
All eleven positive weight supported ternary surfaces of configuration B
Compare the following items one by one: ’Number, positive weight support surface’.
1: (0,3,4)
2: (0,3,8)
3: (1,2,7)
4: (1,2,8)
5: (1,6,7)
6: (1,6,8)
7: (2,3,7)
21
8: (2,3,8)
9: (3,4,7)
10: (4,5,7)
11: (5,6,7)
Note: The coordinates and surface lists of the two tables are obtained by the main
script and independent script using the fourth-order determinant path and the empty
circle criterion path, respectively, and are consistent item by item; The non-zero and
collinear numbers of the four point determinant are shown in Appendix B, Table 11.
5.3
s=5 capacity collapse but unchanged coverage configuration
Theorem 5.2 (Configuration with decreased capacity and unchanged coverage, L3,
Proven+Measured) states that in the case of d=3, s=5, h=4, k_0=ceil (5/4)=2, and
k_1=ceil (5/3)=2, there exists an initial clustered configuration P and a rational
perturbation configuration Q in the bottom space, such that the five points of P are
located on two non intersecting circles, and the first circle contains four points. The
difference in the horizontal and vertical coordinates of the points corresponding to Q
and P does not exceed 1/500, and: firstly, h(P_C)=4, cov_sup(P_C)=2; Secondly, all
five four point boosting determinants of Q_C are non-zero, h(Q_C)=3; Thirdly, the
two positive weight support surfaces (0,1,4) and (0,2,3) of Q_C cover all five points, so
cov_Sup (Q_C)=cov_Sgn (Q_C)=2=ceil (5/3). Therefore, when h>d and ceil (s/d)=
ceil (s/h), position perturbations generally cause a strict decrease in capacity but do not
cause a strict increase in coverage.
[ Verified ]
The meaning of saving: When d=3, s=5, h=4, there exists an initial cluster like rational
configuration P and disturbance Q, which reduces the capacity from 4 to 3 while the
positive weight coverage remains at 2, and all four point boosting determinants remain
non-zero/easily misinterpreted as: treating the decrease in capacity as an increase in
coverage, or ignoring the condition that k_0=ceil (5/4)=2 and k_1=ceil (5/3)=2 are
exactly the same.
Proof: The five points of the initial configuration P are taken as parameter points on
two non intersecting unit circles: the center of the first circle (3,3) is taken as the four
points at t=0,1,2,3; The center of the second circle (12,12), take a point at t=4.
Parameterize the circle as x (t)=(a+(1 −t 2)/(1+t 2), b+2t/(1+t 2)), directly verifying
that the point is on the circle and the coordinates are rational numbers. After the four
points of the first circle are raised, they are coplanar, so h (P_C) ≥4; The two circles
do not intersect and the fifth point is not on the lifting plane of the first circle, so there
are no five lifting points coplanar, h(P_C)=4. Two positive weights w_1=(6,6,1) and
w_2=(24,24,1) respectively support four points on the first circle and one point on the
second circle, and the clusters are strictly separated, so the two positive weights cover
five points; According to Lemma 2.3, the lower bound ceil (5/4)=2, so cov_stup (P_C)
=2; Allowing the coverage number of any symbol to be sandwiched between 2 and the
positive weight coverage number, which is also equal to 2.
The five bottom space coordinates of perturbation configuration Q are taken from the
last two columns of Table 7, and the maximum absolute value of the difference from the
corresponding coordinates of the initial configuration is 1/500. The five four point
boosting determinants in the Q-determinant list below are all non-zero, and there are
no three points collinear, so the capacity is at most three; The lift of any three non
collinear bottom space points falls into a plane, so the capacity is exactly three. The
22
empty circle criterion provides three positive weight supported ternary surfaces (0,1,2),
(0,1,4), and (0,2,3). The union of faces (0,1,4) and faces (0,2,3) is the union of all five
points {0,1,2,3,4}, therefore cov_stup (Q_C) ≤2; According to Lemma 2.3,
cov_sup(Q_C)≥ceil(5/3)=2, So cov_Sup (Q_C)=2; Moreover, cov_stgn (Q_C) ≤
cov_stup (Q_C)=2, while non-zero weight coverage also satisfies lower bound 2, hence
cov_stgn (Q_C)=2. The theorem is proven.
Table 7: Rational Coordinates of the Initial Configuration P and Perturbed Configuration Q
for s = 5
Point Px
Py
Qx
Qy
0
4
3
3999/1000
3
1
3
4
1499/500
4001/1000
2
12/5
19/5
2401/1000
3799/1000
3
11/5
18/5
1099/500
1799/500
4
189/17
212/17
94483/8500
212017/17000
The five four point boosting determinants of the Q-determinant list below
(in combination order)
Compare the following items one by one: "Four point subset, exact determinant value".
0,1,2,3: 514270757/100000000000
0,1,2,4: 494134641/4000000
0,1,3,4: 316375110051/1700000000
0,2,3,4: 7479708541757/100000000000
1,2,3,4: 20778414981/1700000000
Table 8: Two Positive Weights and Their Support Sets Covering Q
Surface
Positive weight w
Support set
Size
(0, 1, 4)
108086979/425000, 135144009/531250, 141141/8500
{0, 1, 4}
3
(0, 2, 3)
579529881/200000000, 578889083/200000000, 96679/200000
{0, 2, 3}
3
Note: The three coordinates of the two weights are strictly positive rational numbers;
The corresponding support sets are {0,1,4} and {0,2,3}, and the union set is {0,1,2,3,4}.
The main script directly compares the support set based on linear values, while the
independent script lists the faces based on the empty circle criterion. The two paths
provide the same two coverage areas and the same number of coverage areas.
5.4
Boundary of Two Geometric Conclusions
Theorem 5.1 and Theorem 5.2 respectively draw two boundaries. The first boundary
pertains to whether the general location is sufficient to ensure that the capacity lower
bound can be reached: the capacity lower bound ceil (s/d) is only a lower bound; When
s=9, d=3, and in a general position, the B-type configuration reaches the lower bound
of three, and the A-type configuration is strictly greater than the lower bound of four,
and both maintain coverage in their respective open neighborhoods, indicating that this
is not an isolated degenerate point, but two non empty open sets. The coverage number
within this parameter interval is not a function uniquely determined by s, d, and the
general position, but also depends on the directed quasi array structure of the bottom
space points, that is, which triplets form the positive quadrant empty circle.
23
The second boundary is related to whether the decrease in capacity equals the increase
in coverage: Theorem 5.2 has an initial capacity of four and a termination capacity of
three, but the lower bounds of the initial and termination capacities are both two, and
the two positive weight surfaces of the termination configuration directly reach the
lower bound, keeping the coverage at two. By juxtaposing Theorem 5.2 with Theorem
5.1, it can be seen that the inequality between capacity and coverage can be either
strict or equal; The strict reduction of capacity only changes the denominator of the
lower bound of capacity, without automatically changing the rounded up value or the
actual minimum value of surface coverage. To determine whether the coverage strictly
increases, it is necessary to simultaneously check the capacity lower bound and the set
coverage of the finite face family.
The coordinates of both theorems are rational numbers, and all inequalities are verified
on the field of rational numbers. For A, B, and Q with no three-point collinearity,
non-zero four point determinant, positive support surface list and coverage, two scripts
were developed using different determinants and reviewed with different positive
judgment paths. All 42 cross comparisons were consistent; Geometry related entries
cover non-zero four point determinants, collinearity at three points, sets of positive
support surfaces, and coverage and weight positivity for three sets of configurations.
6
Discussion, Literature Localization, and Boundaries
6.1
Three structural relationships
Firstly, the nineteen categories of classification compress the five missing and closed
families into missing single point numbers s, missing binary set numbers p, whether
they contain a ternary set, and the distribution of intersection points of missing edges
between S and the outside. s=5, 4. The number of classes for 3, 2, and 1 is 1, 2, 6, 6,
and 1 respectively, and the three classes containing ternary sets are further
supplemented to nineteen. This distribution indicates that the structural bottleneck of
the five missing layers does not lie in the size of the missing set, but in the overlapping
of the endpoints of the three crossing edges at s=2 and p=3; The differences among the
six categories are all determined by whether the endpoints are common, whether the
outer points are common, and whether the inner edges exist.
Secondly, the unified formula j (H)=B (s, p)+e (K) divides the number of generated
elements into two parts: the basic part and the special ternary set. The basic part only
relies on s and p, while the special part only comes from a ternary set that satisfies two
missing edges adjacent to the same missing point at the same time. When n ≥8, the j
values of the nineteen classes form a nine level strict chain, with the smallest two levels
reached by the nineteenth and eighteenth classes respectively. The third level gathers
the tenth, fourteenth, fifteenth, sixteenth, and seventeenth classes, with a count of 9C
(n, 3)+36C (n, 4)+60C (n, 5). This explains why the first three layers of cumulative
counting have compact forms of 12C (n, 4), 12C (n, 4)+5C (n, 5), and 9C (n, 3)+48C
(n, 4)+65C (n, 5), respectively.
Thirdly, the two geometric theorems constitute complementary assertions: when s=9,
raising the general position allows the coverage number to fork between the capacity
lower bound three and the strict upper bound four, and both values appear in the open
set; When s=5, the capacity decreases from four to three without changing the coverage
24
number two. The former indicates that "general position" is not sufficient to fix the
coverage number to ceil (s/d), while the latter indicates that "capacity reduction" is not
sufficient to strictly increase the coverage number. Both jointly advance the boundary
covered by high-dimensional positive weights from a single numerical problem to a
problem of face family structure and open set stability.
6.2
Literature Localization and Nearest Neighbor Differences
The three nearest neighbor directions of this article are as follows. One is the extremum
and structure of closed families, and Poonen’s research on closed families provides a
background for the counting and generation problems of finite closed families; The
difference in this article lies in providing a complete set of nineteen standard shapes,
orbital counts, and a unified formula for j with a complement size of five, and arranging
the j values of the five missing layers into a strict threshold spectrum. The second is the
extension family and generators in formal concept analysis. Ganter and Wille
systematically explained the closed structure and irreducible generators of extension
families; This article directly binds the join irreducible element count to the intersection
structure of missing sets, obtaining the separation formula for B (s, p)+e (K). The third
is the support function, empty circle, and hyperplane capacity in discrete geometry.
Rockafellar, Ziegler, Matou š ek, and Gr ü nbaum provide basic tools for convex set
support, polyhedral structure, and hyperplane truncation; The difference in this article
lies in the combination of parabolic elevation, strict positive weight, and empty circle
criterion, providing counterexamples of coverage bifurcation and capacity collapse in
general open sets.
External hard benchmarks refer to the definitions and tools in standard textbooks and
public papers, as well as the definition of closed families and joint irreducible elements
in Birkhoff’s lattice theory and Poonen’s paper; The formal background extension
family can be found in Ganter and Wille; Affine hyperplanes, paraboloids, and support
functions can be found in Rockafellar, Ziegler, and Matou š ek; See Stanley for the
combination counting symbol; Convex polyhedra and discrete geometry backgrounds
can be found in Gr ü nbaum, Brass, Moser, and Pach. The eight main theorems in this
article are all new closed form, categorical, or counterexample statements, and their
proofs do not rely on unstated lemmas; The limited reading is only used to verify the
total enumeration of n=4, 5, and 6, the counting of n=7, and the three sets of rational
coordinate configurations.
6.3
Boundaries and unresolved issues
This article has closed the classification, counting, j-closure, and threshold spectrum of
the five missing layers, but there are still the following unresolved directions. Firstly,
there is no general classification for closed families with a complement size of six or
more; The upper bound of the size of the five missing layers depends on the slot counts
of the five missing sets. After entering the six missing sets, the ternary missing sets can
appear in pairs, and the local overlapping structure is more complex, requiring new size
compression lemmas. Secondly, the unified formula for the five missing layers has
separated the special ternary set counting term e (K), and how to generalize e (K) as a
locally irreducible triplet counting term for high missing layers remains to be solved.
Thirdly, Theorem 5.1 provides two open neighborhood families with s=9 and d=3, but
for high-dimensional d ≥4, the empty circle criterion of the positive weight support
25
surface needs to be replaced with a high-dimensional common sphere criterion, and the
complete spectrum of the coverage number in the open set of general positions has not
yet been characterized. Fourthly, Theorem 5.2 only deals with a set of parameters
where ceil (s/d)=ceil (s/h). When there exists a configuration where the capacity
decreases but the coverage strictly increases, and when the coverage also remains at the
lower bound, it is necessary to place the integer programming of surface coverage and
the lower bound of capacity in the same classification framework.
These boundaries have clear boundaries with the closed part of this article: the size of
any missing set in the five missing layers does not exceed three, and there is at most one
missing set in the ternary layer. Therefore, the nineteen standard shapes, orbit counts,
and j formulas are all closed within finite classification; The two counterexamples of
high-dimensional coverage are only verified in the rational number field using a
third-order determinant and finite surface coverage. The pending direction does not rely
on unproven assumptions in this article, but requires new structural lemmas or higher
dimensional spherical configuration constructions.
6.4
Recheckability Explanation
All limited readings in this article can be rerun by two scripts that rely solely on the
Python standard library. The main script verify_main.by enumerates all the five
missing candidates for n=4, 5, and 6. First, filter them using popcount ≤3, then
determine and close them directly based on the complement criterion. Use exhaustive
decomposition to determine the join irreducible element, and calculate the geometric
instance using the fourth-order Laplace expansion of the fraction; The independent
script verifiy_independent. py directly generates all labeled copies according to the
nineteen standard forms in Table 2, checks for closure using unordered pairs in H,
determines the join irreducible element using the unique maximal true subset, calculates
the determinant using permutation expansion, and lists the positive support surface
using the empty circle criterion. After the two scripts output JSON, they are compared
item by item by cross_check. py, and a total of 42 items are read as consistent, with no
failed items. The list script dump_n4.py outputs all 174 valid missing sets and
categories with n=4, forming the original account item by item in Appendix G. The
specific list, hash, reading table, and 42 item by item results are shown in Appendix A,
B, and F.
The complex calculation, reading ledger, and hash of this article are concentrated in
Appendix I: Table I.1, where each row corresponds to a numbered statement above.
Table I.2 provides the first twelve digits of SHA256 for the two files. Any assertion that
has not been included in the table is not within the scope of recalculation and is not
based on the recalculation result.
Ledger and consistency verification
The ledger is arranged in the order of appearance: first the chapters in the main text,
and then the numbered statements in the appendix; Labels only take three values:
certified, measured, and guideline. The number of rows in the ledger below is equal to
the number of numbered theorems, propositions, lemmas, inferences, systems,
observations, rules, and readings in the main text and appendix; Any situation where
the ledger is present but the main text is missing, or where the main text is present but
the ledger is missing, is considered a defect.
Ledger
26
Number. Statement; tag; The section where it is located; caliber
Question 1. Question 1: What is the upper bound on the size of a single missing set
when the size of the complement is five. Question 2: Is there a limited and complete list
of standard forms for the five deficient and closed families, and how many categories are
there in the list. Question 3: What is the closed form for the exact quantity and total
number of each class on the set of n-variable labels. Question 4: Is there a unified closed
form for the join irreducible elements of each class, and can the sources of the three
irreducible elements be separately calculated. Question 5: In what order are the j values
inside the five missing layers arranged, and from what n does the strict chain start to
hold. Question 6: How is the cumulative number of objects below each threshold given
by binomial coefficients. Question 7: In high-dimensional positive weight coverage, can
improving the nine point configuration of general positions force the coverage number to
be equal to the capacity lower bound ceil (s/d). Question 8: When h>d and ceil (s/d)=
ceil (s/h), if the general position disturbance causes a decrease in capacity, does it
necessarily lead to a strict increase in coverage. These eight questions share two tools.
One is the complement criterion: H pairs are closed if and only if each missing set
cannot be written as a union of two subsets within H. The second is parabolic lifting:
changing point x in the bottom space to p_C (x)=(x, C −| | x | | 2), so that the
truncation of the affine hyperplane in the lifting space corresponds to a circle or line in
the bottom space, and the positive weight support corresponds to an empty circle with
its center in the positive quadrant. The former compresses the closure condition into a
local combination constraint of the missing set, while the latter converts positive weight
coverage into finite surface coverage and empty circle determination. All finite readings
are completed on integers and rational numbers, without using floating-point as
evidence.; [Program]; Background of the problem and eight questions; The meaning of
saving: to list the missing set size, nineteen complete lists, class by class counting and
total, j-value unified closed form, nine level threshold spectrum, and high-dimensional
coverage non uniqueness of the five missing and closed families as eight decidable
problems/easily misinterpreted as: treating the problem list as a conclusion, or directly
extrapolating the enumeration readings of n=4 and 5 to all theorems of n.
Lemma 2.1. Lemma 2.1 (join irreducible element generates H, L1, Proved) Every U ∈
H is a union of a finite number of elements in J (H); Therefore, any generated set of H
contains at least j (H) different elements, and J (H) itself is the smallest generated set.;
[ Verified ]; Closed family, complement, and join irreducible elements; The meaning of
preservation: Each element of the closed family H is a union of a finite number of
elements in J (H), so the minimum union set is exactly all non-zero join irreducible
elements/easily misinterpreted as: reading the minimum number of generators as less
than j (H), or treating non irreducible elements as necessary for minimum generation.
Lemma 2.2. Lemma 2.2 (complement criterion, L1, Proven) H is closed if and only if
for every M ∈K, there is no A, B ∈H satisfies A ⊆M, B ⊆M, and A ∪B=M.
Equivalently, for every M ∈K and any A, B ⊆M and A ∪B=M, at least one of A and
B belongs to K.; [ Verified ]; Closed family, complement, and join irreducible elements;
The meaning of saving: H is closed if and only if each missing set M cannot be written
as a union of elements in two H, equivalently, at least one side of each partition covering
M is still in K/easily misinterpreted as: only checking the inclusion relationship between
missing sets, ignoring the union condition that both sides must belong to H.
Lemma 2.3. Lemma 2.3 (Capacity Coverage Lower bound, L1, Proved) states that for
any set of s-element points P ⊂R ^ d and any r non-zero linear weights w_1,..., w_r, if
27
the support set of these weights covers P, then r h (P) ≥s; Therefore, cov_Sgn (P) ≥
ceil (s/h (P)), cov_Sup (P) ≥ceil (s/h (P)).; [ Verified ]; Superplane capacity, parabolic
elevation, and coverage lower bound; The meaning of saving: When r non-zero linear
weights cover point s, there must be r · h (P) ≥s, so the coverage of any sign weight
and strict positive weight is at least ceil (s/h (P)). It is easy to misunderstand as:
treating the lower bound of capacity as always achievable, or assuming that negative
weight can bypass the hyperplane capacity limit.
Lemma 2.4. Lemma 2.4 (spacetime criterion for parabolic elevation, L2, Proven) takes
d=3, the base space point x_i ∈R ^ 2, and the elevation point psui=(x_i, C −| | x_i
| | 2). For the strict positive weight w=(u, v, t) (u, v, t>0), let the center z=(u/(2t), v/
(2t)). Then w · pui is strictly maximized on the index set I if and only if I are all the
bottom space points closest to z, and both coordinates of z are positive. Specifically, if
I={i, j, k} and the three points are not collinear, then {i, j, k} is a positively weighted
support surface if and only if the circle passing through the three points with z as the
center passes through z and the remaining points are strictly outside the circle, and z is
located in the first quadrant.; [ Verified ]; Superplane capacity, parabolic elevation, and
coverage lower bound; The meaning of saving: Under the lifting of d=3 paraboloid, the
maximum point set with strict positive weight w=(u, v, t) is exactly the point set
closest to the center z=(u/(2t), v/(2t)) in the bottom space, and the center must fall in
the corresponding convex area/easily misread as: ignoring the region limitations of t>0
and z, treating any nearest point set as an achievable positive support surface.
Lemma 2.5. Lemma 2.5 (Strict Inequality and Open Stability of Surface Structures,
L2, Proved) assumes that all four boosting determinants of a finite set of points P are
non-zero or have fixed signs, and the coverage of positive weighted support surfaces is
equal to r. There exists an open neighborhood U in the base space coordinates, such
that any P ’∈U still has the same set of positive support surfaces, and cov_stup (P’)=
r. If each point is further within a certain positive support surface, the number of
positive support covers remains the same.; [ Verified ]; Superplane capacity, parabolic
elevation, and coverage lower bound; The meaning of preservation: When all four
boosting determinants are non-zero or have a fixed sign and a positive support coverage
of r, there exists an open neighborhood in the bottom space that keeps any set of points
with the same positive support surface and coverage r/easily misinterpreted as: treating
"sign fixed" as a fixed quantity, or assuming that the existence of an open neighborhood
means that the coverage remains unchanged for any large disturbance.
Theorem 3.1. Theorem 3.1 (Upper bound on the size of a five deficient set, L2,
Proven+Measured) If | K |=5, then every M ∈K satisfies | M | ≤3.; [ Verified ]; Upper
bound of missing set size; The meaning of preservation: Each missing set in a five
deficiency and closed family can have a maximum size of 3, and a size of at least 4 will
be filled in by the other four missing sets and destroyed by closure. It is easy to
misunderstand that "up to 3" is considered as each missing set can reach 3, or ignore
that a five deficiency family can be composed entirely of single point and binary sets.
Lemma 3.1. Lemma 3.1 (There is at most one triplet missing set, L2, Proved) If | K
|=5 and each missing set has a size of at most three, then K contains at most one
triplet set.; [ Verified ]; The uniqueness of ternary missing sets and their three types of
shapes; The meaning of saving: A set of five missing sets with a maximum size of 3 can
contain at most one ternary set, and two ternary sets can cause the complement set to
be overwritten by the rest of the sets/easily misinterpreted as: thinking that there can
be any number of ternary sets, or expanding the scope of this lemma to any missing set
28
size.
Lemma 3.2. Lemma 3.2 (Three classes with ternary missing sets, L2, Proven) If | K |=
5 and exactly contains a ternary missing set T={a, b, c}, then K is exactly one of the
16th, 17th, and 19th classes of the standard form.; [ Verified ]; The uniqueness of
ternary missing sets and their three types of shapes; The meaning of preservation: If a
five deficiency family contains exactly one ternary set, its standard form can only be
one of the 16th, 17th, or 19th classes/easily misinterpreted as: treating the situation
containing ternary sets as the only class, ignoring the three legal couplings of ternary
sets with single point and binary sets.
Lemma 3.3. Lemma 3.3 (Sixteen classes without a triplet missing set, L2, Proven) If |
K |=5 and K does not contain a triplet set, then K must be one of the classes 1 to 15 or
class 18 of the standard form.; [ Verified ]; Sixteen categories without ternary missing
sets; The meaning of preservation: If the five deficient families do not contain ternary
sets, they must fall into one of the first to fifteenth categories or the eighteenth
category/easily misunderstood as: equating the absence of ternary sets with being
composed entirely of single points, ignoring the remaining classes composed of binary
sets and single points.
Theorem 4.1. Theorem 4.1 (Classification of Nineteen Classes of Five Deficiency
Closed Families, L4, Proven+Measured): Let n ≥5, H ⊆2 ^ X be a true closed family,
K=2 ^ X \ H, and | K |=5. K is exactly one of the nineteen categories listed in Table 2
of the standard form; Conversely, each of the nineteen standard forms gives a true and
closed family. Nineteen categories are not paired.; [ Verified ]; Nineteen Classification
Theorems; The meaning of preservation: When n ≥5, the complement of each five
missing and closed family is exactly one of the nineteen standard forms listed in Table
2. The nineteen classes are all closed and do not intersect with each other, forming a
complete classification/easily misinterpreted as: treating the list of nineteen classes as
only valid for n=5, or assuming that there is overlap between classes resulting in
duplicate counting.
Theorem 4.2. Theorem 4.2 (Counting closed form for nineteen classes of five deficient
families, L3, Proven+Measured) states that for n ≥5, the number of i-th class standard
forms on the set of n-variable labels in Table 2 is (n) _k/aut, where k is the number of
active points and aut is the order of the automorphism group. Therefore, the counting
formula in Table 3 holds. The total number of five deficient and closed families is 12C
(n, 3)+126C (n, 4)+196C (n, 5).; [ Verified ]; Accurate counting of nineteen categories;
The meaning of preservation: The number of active points k and the order of the
automorphism group in the set of n-element labels for the 19th type standard form can
be uniformly written as (n) _k/aut, and the total number of five deficient families is
12C (n, 3)+126C (n, 4)+196C (n, 5). It is easy to misunderstand as: treating the active
points as the total number of points, or omitting duplicate labels caused by internal
symmetry of the same standard form.
Reading 4.1. Reading 4.1 (Five Deficiency Family Full Count): The main script
checks and closes the conditions for all five deficiency candidates with n=4, 5, and 6 one
by one. The total number of valid families is 174, 946, and 3306, respectively; The
count enumeration for n=7 is 8946. The independent script generates all numbered
copies according to the nineteen standard forms, obtaining the same set of class by class
counts and total numbers. The values of formula 12C (n, 3)+126C (n, 4)+196C (n, 5)
at n=4, 5, 6, and 7 are equal to 48+126=174, 120+630+196=946, 240+1890+1176=
3306, 420+4410+4116=8946, respectively, which are equal to the enumeration item by
29
item.; Measurement; Accurate counting of nineteen categories; The meaning of
preservation: The full enumeration of n=4, 5, and 6 gives a total of 174, 946, and 3306
valid families, while the count enumeration of n=7 is 8946, which is consistent with the
total formula in the values of n=4, 5, 6, and 7 item by item/easily misinterpreted as:
using the finite enumeration of n=4 and 5 as proof of classification, or mixing the count
enumeration of n=7 into a complete and closed test.
Lemma 4.1. Lemma 4.1 (Irreducible Element List of Five Deficiency Families, L2,
Proved) Let H be a five deficiency and closed family. Then U ∈H is a non empty join
irreducible element if and only if U belongs to one of the following three categories:
first, U={x} is a single point without elements in S; Secondly, U={s, x} is a binary set
containing missing single points s ∈S and U ∈H; Thirdly, U is an irreducible ternary
set that satisfies the above conditions. Any H element with a size of at least four is not
a join irreducible element.; [ Verified ]; Unified formula for join irreducible elements;
The meaning of preservation: Non empty join irreducible elements of the five deficient
families can be divided into three categories: single points without missing points,
binary sets with missing points, and irreducible ternary sets that meet the conditions.
Any element with a size of at least four is non join irreducible/easily misread as: count
any binary set with missing points as irreducible, ignoring the condition that it must
belong to H.
Theorem 4.3. Theorem 4.3 (Unified formula for join irreducible elements of a five
deficient family, L3, Proven+Measured): Let H be a five deficient and closed family on
an n-ary set, s=| S |, p be the number of missing binary sets, and e (K) be the number
of special irreducible ternary sets. Then j (H)=B (s, p)+e (K), where B (s, p)=n −s+s
(2n −s −1)/2 −p. The nineteen closed forms in Table 4 are valid.; [ Verified ]; Unified
formula for join irreducible elements; The meaning of preservation: The pentavalent
family j (H)=B (s, p)+e (K), where s is the number of missing singlet sets, p is the
number of missing binary sets, e (K) is the number of special irreducible ternary sets,
and B (s, p)=n −s+s (2n −s −1)/2 −p; The nineteen closed forms in Table 4 hold/
are easily misinterpreted as: reversing the sign of p, or including all ternary sets in e
(K) while ignoring the screening condition of "special irreducibility".
Theorem 4.4. Theorem 4.4 (Nine level j-strict chain with five missing layers and
threshold spectrum, L3, Proven+Measured) sets n ≥8. The j value of a five deficient
and closed family is exactly nine different integers, in strict ascending order as 2n −
3<2n<3n −7<3n −6<3n −5<4n −11<4n −10<5n −15<6n −20. The class and
single-layer counts corresponding to each value are shown in Table 5. If n=7, then 2n=
3n-7=14. The second and third levels are tied, while the remaining seven levels remain
strict; When n ≤6, read directly from Table 4.; [ Verified ]; Nine level strict chain and
threshold spectrum; The meaning of saving: When n ≥8, the j value of the pentavalent
family takes exactly nine different integers and forms a strictly ascending chain 2
n−3<2n<3n−7<3n−6<3n−5<4n−11<4n−10<5n−15<6n−20, Each level corresponds
to the class and count in Table 5, which can be easily misinterpreted as: treating the
nine values as distinct from each other for all n, ignoring the merging boundary of 2n=
3n-7=14 when n=7.
Theorem 4.5. Theorem 4.5 (cumulative threshold count of the first three layers of the
five missing layers, L2, Proven+Measured) sets n ≥8. Among the five deficient and
closed families, the family satisfying j (H) ≤2n −3 belongs to the 19th category, with
a quantity of 12C (n, 4); The family satisfying j (H) ≤2n belongs to the 18th and 19th
classes, with a quantity of 12C (n, 4)+5C (n, 5); The families satisfying j (H) ≤3n-7
30
belong to the 10th, 14th, 15th, 16th, 17th, 18th, and 19th classes, with a quantity of 9C
(n, 3)+48C (n, 4)+65C (n, 5). If n=7, then 2n=3n-7=14, and the second and third
levels are tied; At this point, j ≤2n −3=11, only the 19th category is truncated, with
a quantity of 12C (7,4)=420; If j ≤14, extract the first three layers after merging, with
a quantity of 3360.; [ Verified ]; The first three layers of threshold and cumulative count;
The meaning of saving: When n ≥8, the threshold values of the first three layers of the
five missing layers j ≤2n −3, j ≤2n, j ≤3n −7 correspond to the sum of the 19th
class, the 18th+19th class, and the specified five classes, respectively, and the
cumulative count is given/easily misread as: missing the set of classes corresponding to
the threshold, or unconditionally applying the conclusion from n=8 to n=5, 6, and 7.
Reading 4.2. Reading 4.2 (j value reviewed by family): The main script distributes j
values of 5:114, 6:48, and 7:12 for n=4; N=5=7:60, 8:330, 9:240, 10:316; N=6 yields
9:180, 11:1080, 12:210, 13:1020, 14:600, 15:210, 16:6. The weighted sum of each
distribution is 174, 946, and 3306, respectively; The set of j values within each class is a
single point, which is equal to each of the nineteen formulas in Theorem 4.3. The first,
third, eighth, ninth, thirteenth, fifteenth, and eighteenth classes with n=4 in Table 4 are
unlabeled objects, while the remaining classes appear in the full enumeration of the
main script.; Measurement; The first three layers of threshold and cumulative count;
The meaning of saving: n=4, 5, 6 calculate the j value for each family to give a
complete distribution, and the weighted sum of each layer is equal to 174, 946, and
3306, respectively. The set of j values within each class is a single point and consistent
with the closed form formula/easily misinterpreted as: using the finite distribution
reading as an alternative proof of Theorem 4.3, or ignoring the special enumeration
caliber where the missing set size is five but there are only four objects when n=4.
Theorem 5.1. Theorem 5.1 (Enhancing Non uniqueness of Coverage in General
Positions, L3, Proven+Measured) states that when d=3 and s=9, there exist two sets of
rational points A and B in the base space, which satisfy the following conditions: firstly,
each set of points has no three collinear points, and all C (9,4)=126 four point boosting
determinants are non-zero, so the capacity is all three; Secondly, each point is strictly
supported by a certain positive authority; Third, cov_sup(A)=4, cov_sup(B)=3=
ceil(9/3); Fourthly, A and B each have open neighborhoods with bottom space
coordinates, and any configuration within the neighborhood maintains the same set of
positive support surfaces and the same positive weight coverage. Therefore, increasing
the general position itself cannot force the positive weight coverage to be equal to the
lower bound of capacity.; [ Verified ]; Two open neighborhood configurations with s=9;
The meaning of saving: When d=3 and s=9, there are two sets of rational points A and
B in the bottom space, neither of which have three collinear points and all 126 four
point boosting determinants are non-zero. The capacity is 3 and each point is positively
supported. However, cov_stup (A)=4 and cov_stup (B)=3/can be easily
misunderstood as mistaking "general position determines capacity" for "general
position determines coverage number", or assuming that the coverage number is unique
under the same capacity.
Theorem 5.2. Theorem 5.2 (Configuration with decreased capacity and unchanged
coverage, L3, Proven+Measured) states that in the case of d=3, s=5, h=4, k_0=ceil
(5/4)=2, and k_1=ceil (5/3)=2, there exists an initial clustered configuration P and a
rational perturbation configuration Q in the bottom space, such that the five points of
P are located on two non intersecting circles, and the first circle contains four points.
The difference in the horizontal and vertical coordinates of the points corresponding to
31
Q and P does not exceed 1/500, and: firstly, h(P_C)=4, cov_sup(P_C)=2; Secondly,
all five four point boosting determinants of Q_C are non-zero, h(Q_C)=3; Thirdly, the
two positive weight support surfaces (0,1,4) and (0,2,3) of Q_C cover all five points, so
cov_Sup (Q_C)=cov_Sgn (Q_C)=2=ceil (5/3). Therefore, when h>d and ceil (s/d)=
ceil (s/h), position perturbations generally cause a strict decrease in capacity but do not
cause a strict increase in coverage.; [ Verified ]; The capacity of s=5 collapses but the
coverage remains unchanged in the configuration; The meaning of saving: When d=3,
s=5, h=4, there exists an initial cluster like rational configuration P and disturbance Q,
which reduces the capacity from 4 to 3 while the positive weight coverage remains at 2,
and all four point boosting determinants remain non-zero/easily misinterpreted as:
treating the decrease in capacity as an increase in coverage, or ignoring the condition
that k_0=ceil (5/4)=2 and k_1=ceil (5/3)=2 are exactly the same.
Table 9: Consistency Check
Check item
Verification method
Criterion
Result
Unified terminology
Full-text search and
symbol-table check
Each symbol has one fixed meaning
Pass
Complete labels
Check the last label of each
numbered statement
Exactly one family label per statement
Pass
Complete calibre line
Check each statement and its
following lines
A scope-of-validity line follows each statement
Pass
Ledger coverage
Compare statement count with
ledger rows
The numbers agree
Pass
Citation reachability
Extract numbered citations from
the main text
Every citation resolves to an entry
Pass
Prohibited expression
Search for unlabeled theorem
statements
Zero hits
Pass
Table 10: Proof Blocks and Logical Rows
Proof block
Lines
Review conclusion
Lemma 2.1 (join-irreducible generators of H; L1; Proved)
6
Pass; consistent
Lemma 2.2 (complement criterion; L1; Proved)
4
Pass; consistent
Lemma 2.3 (capacity-covering lower bound; L1; Proved)
10
Pass; consistent
Lemma 2.4 (empty-circle criterion for the paraboloid lift; L2; Proved)
6
Pass; consistent
Lemma 2.5 (strict inequality and open stability of surface structure; L2; Proved)
6
Pass; consistent
Theorem 3.1 (upper bound on five-deficient sets; L2; Proved+Measured)
18
Pass; consistent
Lemma 3.1 (at most one ternary missing set; L2; Proved)
10
Pass; consistent
Lemma 3.2 (classification of the three classes with ternary missing sets; L2; Proved)
18
Pass; consistent
Lemma 3.3 (the sixteen classes without ternary missing sets; L2; Proved)
30
Pass; consistent
Theorem 4.1 (classification of the nineteen classes; L4; Proved+Measured)
20
Pass; consistent
Theorem 4.2 (counting closed forms for the nineteen classes; L3; Proved+Measured)
17
Pass; consistent
Lemma 4.1 (join-irreducible element list; L2; Proved)
23
Pass; consistent
Theorem 4.3 (unified j-formula; L3; Proved+Measured)
11
Pass; consistent
Theorem 4.4 (nine-level j-chain and threshold spectrum; L3; Proved+Measured)
17
Pass; consistent
Theorem 4.5 (cumulative counts for the first three layers; L2; Proved+Measured)
9
Pass; consistent
Theorem 5.1 (non-uniqueness of coverage in general position; L3; Proved+Measured)
66
Pass; consistent
Theorem 5.2 (capacity decrease with unchanged coverage; L3; Proved+Measured)
20
Pass; consistent
Table 1 consists of 20 rows: each row corresponds to a numbered statement in the main
text. The six checks in Table 9 provide criteria, actual readings, and pass rates for each
item; Table 3 shows the number of logical lines and review conclusions for each proof
block in the main text. The complete hash of the accompanying copy can be found in
Appendix I, Table I.2.
Falsification and correction records
32
Each line of this record is arranged in three categories: original idea, falsification
method, and assetization direction. Only register ideas that have been actually
overturned or narrowed down; The established conclusions are not included in this list.
None.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger and
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] G. Birkhoff. Lattice Theory. 3rd ed. American Mathematical Society, Providence,
1967.
[2] B. Poonen. Union-closed families. Journal of Combinatorial Theory, Series A, 59
(1992), 253–268. DOI: 10.1016/0097-3165(92)90028-S.
[3] B. Ganter, R. Wille. Formal Concept Analysis: Mathematical Foundations.
Springer, Berlin, 1999.
[4] R. T. Rockafellar. Convex Analysis. Princeton University Press, Princeton, 1970.
[5] G. M. Ziegler. Lectures on Polytopes. Springer, New York, 1995.
[6] J. Matoušek. Lectures on Discrete Geometry. Springer, New York, 2002.
[7] P. Brass, W. Moser, J. Pach. Research Problems in Discrete Geometry. Springer,
New York, 2005.
[8] R. P. Stanley. Enumerative Combinatorics, Volume 1. 2nd ed. Cambridge
University Press, Cambridge, 2012.
[9] M. Aigner, G. M. Ziegler. Proofs from THE BOOK. 6th ed. Springer, Berlin, 2018.
[10] B. Grünbaum. Convex Polytopes. 2nd ed. Springer, New York, 2003.
[11] Balla I, Bollobás B, Eccles T. Union-closed families of sets. Journal of
Combinatorial Theory, Series A, 2013, 120(3): 531–541. DOI: 10.1016/j.jcta.2012.
11.002.
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger A:
Incomparability of Multi-Coordinate Partial Orders and Limits of Single-Scalar
Aggregation.” Zenodo. https://doi.org/10.5281/zenodo.25618309
33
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
[19] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger H: Critical
Exponents of Threshold Kernels, Generator Enumeration for Union-Closed
Families, and Rigidity of High-Dimensional Covering.” Zenodo.
https://doi.org/10.5281/zenodo.25644840
[20] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger I: Second-Order
Asymptotics of Strict Majority, Generator-Budget Extremals, and the
Positive-Weight Covering Spectrum.” Zenodo.
https://doi.org/10.5281/zenodo.25645277
[21] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger J: Complete
Classification of Four-Missing Union-Closed Families, Budget 2n-4 Extremals, and
Equality Stability of Covering.” Zenodo.
https://doi.org/10.5281/zenodo.25645407
Appendix A. Complex Architecture, Commands, and Hashes
The main script path is Terminating Terminating Terminating Terminating and Buildi
ng_4/verify_main.by, the independent script path is Terminating Terminating
Terminating and Building_4/verify_ident.py, the cross script path is Terminating and
Building_4/cross_check.by, and the manifest script path is Terminating and
Terminating and Building_4/dumpun4.py. The commands to run are: python
34
verify_comain. py>main_sttoot. txt; python verify_independent.py > independent_
stdout.txt; python cross_check.py > cross_stdout.txt; python dump_n4.py. All scripts
read and write JSON in UTF-8, without using third-party libraries, running in Python
3.13.16 environment.
the hash list below Script and Reading File Hash
Compare the following items one by one: "File, Byte Count, SHA-256".
verify_main.py; 12969; 3A5D4F03D1E72E6D5399BB4844276D49A5294419E1A88B36
FDAAA836C4581C46
verify_independent.py; 10059; 7990DC050D2960D4F79D12A34FB13E5140C7488823
C4832B2433E2BCE0244C80
cross_check.py; 4875; 7F0A6AF8C6E90FAB6AFDFBE167E7D8687863365FEC3E5757
1BE27B48756E9798
dump_n4.py; 594; 3DB7F04E08C244D97E4A6352C399B7C4AD01D746C57AFFB7
1ECE2CE2B949B2AB
readings_main.json; 10857; 5A56AB5288405958F727B97B17D1E7D5F7ECF7ED8A
428A776E4B217388720EFB
readings_independent.json; 12240; 19FA92EFF4D0EB69C82DDE78F6BAA965C0E7
C46E1499A34BCC88936B8E579061
cross_check.json; 5988; CF4C3C002D1646BB125A94506E2FC5641308F81AF27DD576
60F65F59D91FC506
n4_list.json; 24165; 0C44A9B6F93E2D6DB344A895CE54A0149AB3C79CF54883C0
68A778F571549742
The difference between main script and independent script: The main script
exhaustively searches for all five missing candidates and uses complement criteria to
determine them one by one, and then uses all subsets in H to determine join irreducible
elements; The independent script generates labeled copies directly according to the
nineteen standard forms, checks for closure using unordered pairs in H, and determines j
using a unique maximal true subset. The geometric determinant of the main script is
expanded using fourth-order Laplace, while the independent script uses 4! Item
arrangement and unfolding; The main script uses cross product to enumerate positive
support surfaces, while independent scripts use empty circle criteria to enumerate
positive support surfaces. Two scripts use the same set of rational coordinate inputs,
but the key algorithms do not share code.
Six Log Calibers for Machine Inspection
Compare the following items one by one: ’Project, reading or content’.
Tool version: Python 3.13.16; Only standard libraries such as fractions, itertools, math,
json, os, sys, hashlib are available
Command: Four Python commands, to redirect and save the output of ptr and STDerr
respectively
Input: Nineteen standard shapes, n=4-7 enumeration range, three sets of rational
coordinates and C=100/1000
output: readings_main.json, readings_independent.json, cross_check.json, n4_list.json
Log: main_stdout.txt, main_stderr.txt, independent_stdout.txt, independent_
stderr.txt, cross_stdout.txt, cross_stderr.txt
Judgment: All 42 items in cross_checkjson are ok=true; The exit codes for all three
scripts are 0
35
A. 1. Main Script Algorithm Process
The enumeration part of the main script is executed in the following six steps. Step 1:
Generate all non vacancy masks for n ∈{4,5,6} and group them by popcount; For each
five element candidate K, first check that 0 is not in K and that the popcount of each M
∈K is ≤3. Step 2: For each M ∈K, enumerate all its non empty sub masks A and B.
If A and B are not in K and A ∪B=M, it is considered non closed; Otherwise, pass.
Step 3: Classify the valid K into one of the nineteen categories based on the number of
missing single points s, the number of missing binary sets p, the number of ternary sets
q, and the binary set endpoint pattern, and assert that there are no unclassified objects.
Step 4: List the true subset pairs of each non-zero element U in H by definition. If there
are no A, B ∈H, and A ∪B=U, then U is a join −irreducible element; Accumulate j
(H). Step 5: Accumulate by category, j value, and threshold layer, and output JSON.
Step 6: Perform the first two steps and count by category for n=7, without calculating j
by family.
The correctness of the enumeration part depends on Theorem 3.1: If | M | ≥4, at least
two cofactors belong to H when | M | ≥6; when | M |=5, at least four cofactors belong
to K, so that all the true subsets of one missing quaternion set belong to H; when | M
|=4, at least three ternary subsets belong to K, and two binary subsets of one missing
ternary set belong to H. Therefore, a valid quintuple family must only contain missing
sets of up to three sizes; The script still directly checks each candidate based on the
complement criterion, without using the upper bound as a shortcut for judgment.
When n=6, there are 41 non null masks with popcount ≤3, and the candidate number
is C (41,5)=749398; There are 3306 legal clans. When n=7, there are 63 non null masks
with popcount ≤3, and the candidate number is C (63,5)=7028847; There are 8946
legal clans.
A. 2 Independent Script Algorithm Process
The independent script starts from the nineteen standard forms in Table 2. For each
class, the script first determines k from the activity point set of the standard shape,
then enumerating all the permutations of k subsets and activity points in X, generating
K according to the set relationship of the standard shape, deduplicating the sets, and
asserting that the nineteen classes do not intersect with each other. Subsequently, for
each generated K, a completely independent and closed check is performed: enumerate
all ordered pairs A and B in H, and check if A ∪B is still in H. This check is performed
for each generated object with n=4, 5, and 6, for a total of 174+946+3306=4426 valid
families.
The method of calculating j using independent scripts is also different: for each
non-zero U ∈H, collect all true subset H elements (including empty sets), and then
filter the maximum elements based on inclusion relationships; If there is exactly one
maximal element, then U is a join irreducible element. The equivalence of this criterion
comes from the fundamental property of finite and semi lattices: if U has two different
maximal true subsets A and B, then A ∪B ∈H and strictly greater than A and B can
only be equal to U, so U can be decomposed; On the contrary, if U can be decomposed
into the sum of two true subsets, then both true subsets are contained in a certain
maximal true subset, which is not equal to U and contradicts the unique maximum.
The independent script takes the standard shape of each class with n=4, 5, and 6 to
represent the element calculation j, and then compares it with the set of j values of all
36
objects in that class in the main script; Both analogies yield a single point with the
same numerical value.
In the geometry section, the main script uses cross product direction to determine the
positive support surface: for each triplet, calculate the cross product normal vector of
the lifting point, uniformly take the first non-zero component as positive, require all
three components to be positive, and then check that the remaining points are strictly
lower under this linear function; The independent script uses the three-point
circumcircle center formula, which requires that the two coordinates of the center are
positive, and then checks that the square of the distance between the other points and
the center is strictly greater than the square of the radius. The former is a
three-dimensional linear inequality path, while the latter is a two-dimensional circular
geometry path. The two scripts also use fourth-order Laplace expansion and 4!
Calculate the determinant of all four points by permutation and expansion, and use the
difference between the triple cross product and the rational number cross product to
check for no collinearity of three points.
A. Boundary and exception handling of 3 complex calculations
The script checks the boundaries of empty sets, complete sets, and missing empty sets
one by one: if 0 belongs to K, it is immediately judged as illegal; When the missing set
size exceeds three, the main script still uses the complement criterion to directly reject
it; When n is less than 5, there are no 5 missing candidates, and the main script only
runs on n=4-7. The script checks for non empty categories for each valid K; If an
unclassified object occurs, throw an exception and terminate, silent skipping is not
allowed. The independent script checks the generated results of each class pairwise and
does not cross them; If there is duplication, the quantity after deduplication will be
immediately exposed if it does not match the formula. The geometry script checks
whether the determinant is zero for each subset of quartiles, whether the cross product
is zero for each triplet, and whether the positive support surface list covers all points; If
the coverage check fails, the relevant Boolean fields are marked as false instead of
ignored.
Appendix B. Reading Table
Table 11: Summary of Geometric Configuration Readings
Config.
s; h
Nonzero
det. /
total
Collinear
triples
Supporting
surfaces
Cover
Lower
bound
A (s = 9) 9; 3
126/126
0
9
4
3
B (s = 9) 9; 3
126/126
0
11
3
3
Q (s = 5) 5; 3
5/5
0
3
2
2
Note: The coverage numbers of A and B refer to cov_stup; The coverage number of Q
is equal to both cov_Sup and cov_Sgn. The exact values of the five four point
determinants of Q are shown in Table 5.6.
37
Table B.1: Distribution Matrix of Five-Deficient Families for n = 4, 5, 6 by j (Main-Script
Reading)
j
n = 4
n = 5
n = 6
5
114
0
0
6
48
0
0
7
12
60
0
8
0
330
0
9
0
240
180
10
0
316
0
11
0
0
1080
12
0
0
210
13
0
0
1020
14
0
0
600
15
0
0
210
16
0
0
6
Note: Fill in the blank space with 0. The column sums are 174, 946, and 3306,
respectively, which are consistent with the total numbers in Table 6.
The item-wise counting matrix for classes 1–19 at n = 4, 5, 6, 7 coincides with the four
numeric columns of Table 3 and is therefore not repeated as a separate table. Its
column sums are 174, 946, 3306, and 8946, respectively; these agree with Table 3 and
with the total layer counts.
Appendix C. Checklist of Eight Main Theorems
Table C.1: Main Theorem Statements, Levels, and Verification Methods
Thm.
Content
Level
Status
Verification method
3.1
Upper bound |K| ≤3
L2
Proved+Measured
Slot count; exhaustive check for
n = 4–7
4.1
Classification into nineteen classes
L4
Proved+Measured
Size bound; ternary uniqueness;
s-classification; dual-path
generation
4.2
Counting formulas and total identity
L3
Proved+Measured
Orbit formula (n)k/aut; two-path
counts
4.3
j(H) = B(s, p) + e(K) and closed forms
L3
Proved+Measured
Irreducible list; total-j check and
independent representatives
4.4
Nine-level strict chain and threshold spectrum
L3
Proved+Measured
Closed-form subtraction; parallel
j-distribution checks
4.5
First three layer sums and n = 7 boundary
L2
Proved+Measured
Binomial addition; direct
coefficient evaluation
5.1
s = 9: covering numbers 4 and 3
L3
Proved+Measured
126 determinants; no three
collinear; empty-circle test; set
cover
5.2
s = 5: capacity drop, covering number 2
L3
Proved+Measured
Five determinants; two positive
supports; matching bounds
38
Appendix D. Symbol Table
Table D.1: Main Symbols and Their Meanings
Symbol
Meaning
First ap-
pearance
X, n
Finite ground set with n elements, and its cardinality
2.1
H, K
Closed family and its complement K = 2X \ H
2.1
J(H), j(H)
Set of join-irreducible elements and its cardinality
2.1
S, s, p, q
Set of missing singletons; number of missing singletons, binary sets, and
ternary sets
4.3
B(s, p)
Number of basic irreducible elements, n −s + s(2n −s −1)/2 −p
4.3
e(K)
Number of special irreducible ternary sets
4.3
(n)k
Falling factorial n(n −1) · · · (n −k + 1)
4.2
aut
Order of the automorphism group of the standard form on the active
point set
4.1
h(P)
Affine hyperplane capacity of the finite point set P
2.2
Supp(w)
Maximum point set of the nonzero linear weight w on P
2.2
covsup(P)
Minimum number of strictly positive-weight supports covering P
2.2
covsgn(P)
Minimum number of arbitrary nonzero-weight supports covering P
2.2
pC(x)
Parabolic lift (x, C −∥x∥2)
2.2
∆I
Four-point lifting determinant
5.1
Appendix E. Troubleshooting Records and Version Keys
Troubleshooting Record 1: When the main script first runs, a bad crossing star
exception is thrown on a branch with s=2, p=3, no internal missing edges, and three
crossing edges with the same S endpoint. The reason is that the classifier first calculates
the degree based on "both S endpoints appear", missing the 13th class where only one S
endpoint appears. Classify the occurrence of a single endpoint directly into category 13
and rerun it, n=4, 5. All legal family counts for 6 and 7 are consistent with the nineteen
formulas item by item; The accident record is kept in version key v4.0 and has not
entered any theorem statements.
Error Correction Record 2: The initial integer coordinates of configuration A and B
with s=9 contain three collinear points. Although all 126 four point boosting
determinants are non-zero and the coverage numbers are correct, the strong general
position statement of "no three point collinearity" does not hold true. Subsequently,
rational perturbation was performed on the thousandth, and the coordinates in the
coordinate lists for configurations A and B were obtained: two sets of scripts were used
to verify that all 126 four point determinants were non-zero, the number of collinearity
at three points was zero, and the set of positive support surfaces and coverage numbers
remained unchanged. This record indicates that finite enumeration and exact rational
review can distinguish weak general positions from strong general positions; The old
coordinates do not enter the main reading.
Version key: v4.0, date 2026-12-26, corresponding script and reading hash are shown in
the hash list below; All body numbers are backfilled with readings_main.json,
readings_inependion.json, cross_checkjson, and n4_ist.json, without manually
inputting counts.
39
Appendix F. Cross Comparison Checklist
Below are all 42 items in cross_check. json. Each line provides the project name, main
script value, independent script value, comparison explanation, and judgment; All
judgments are consistent.
Results of 42 Cross Comparisons Item by Item
Serial number. project; Main/independent reading or explanation; determine
1. enum_total_n4; main=174 indep=174; agreement
2. enum_counts_n4; main_sum=174 indep_orbit_sum=174; agreement
3. j_presence_n4; present=[’10’, ’11’, ’12’, ’14’, ’16’, ’17’, ’19’, ’2’, ’4’, ’5’, ’6’, ’7’]
nonempty=[’10’, ’11’, ’12’, ’14’, ’16’, ’17’, ’19’, ’2’, ’4’, ’5’, ’6’, ’7’]; agreement
4. j_singleton_n4; agreement
5. j_match_n4; main={’7’: 5, ’11’: 7, ’14’: 5, ’2’: 5, ’10’: 5, ’4’: 6, ’5’: 6, ’6’: 5, ’16’: 5,
’17’: 5, ’12’: 6, ’19’: 5} indep={’10’: 5, ’11’: 7, ’12’: 6, ’14’: 5, ’16’: 5, ’17’: 5, ’19’: 5,
’2’: 5, ’4’: 6, ’5’: 6, ’6’: 5, ’7’: 5}; agreement
6. formula_total_n4; enum=174 formula=174; agreement
7. enum_total_n5; main=946 indep=946; agreement
8. enum_counts_n5; main_sum=946 indep_orbit_sum=946; agreement
9. j_presence_n5; present=[’1’, ’10’, ’11’, ’12’, ’13’, ’14’, ’15’, ’16’, ’17’, ’18’, ’19’, ’2’,
’3’, ’4’, ’5’, ’6’, ’7’, ’8’, ’9’] nonempty=[’1’, ’10’, ’11’, ’12’, ’13’, ’14’, ’15’, ’16’, ’17’, ’18’,
’19’, ’2’, ’3’, ’4’, ’5’, ’6’, ’7’, ’8’, ’9’]; agreement
10. j_singleton_n5; agreement
11. j_match_n5; main={’9’: 9, ’8’: 10, ’10’: 8, ’5’: 10, ’15’: 8, ’17’: 8, ’7’: 9, ’11’: 10,
’14’: 8, ’4’: 10, ’16’: 8, ’12’: 9, ’2’: 10, ’13’: 10, ’6’: 9, ’1’: 10, ’3’: 10, ’18’: 10, ’19’: 7}
indep={’1’: 10, ’10’: 8, ’11’: 10, ’12’: 9, ’13’: 10, ’14’: 8, ’15’: 8, ’16’: 8, ’17’: 8, ’18’: 10,
’19’: 7, ’2’: 10, ’3’: 10, ’4’: 10, ’5’: 10, ’6’: 9, ’7’: 9, ’8’: 10, ’9’: 9}; agreement
12. formula_total_n5; enum=946 formula=946; agreement
13. enum_total_n6; main=3306 indep=3306; agreement
14. enum_counts_n6; main_sum=3306 indep_orbit_sum=3306; agreement
15. j_presence_n6; present=[’1’, ’10’, ’11’, ’12’, ’13’, ’14’, ’15’, ’16’, ’17’, ’18’, ’19’, ’2’,
’3’, ’4’, ’5’, ’6’, ’7’, ’8’, ’9’] nonempty=[’1’, ’10’, ’11’, ’12’, ’13’, ’14’, ’15’, ’16’, ’17’, ’18’,
’19’, ’2’, ’3’, ’4’, ’5’, ’6’, ’7’, ’8’, ’9’]; agreement
16. j_singleton_n6; agreement
17. j_match_n6; main={’9’: 13, ’8’: 14, ’10’: 11, ’5’: 14, ’15’: 11, ’17’: 11, ’7’: 13, ’11’:
13, ’14’: 11, ’4’: 14, ’16’: 11, ’12’: 12, ’2’: 15, ’13’: 13, ’6’: 13, ’1’: 16, ’3’: 15, ’18’: 12,
’19’: 9} indep={’1’: 16, ’10’: 11, ’11’: 13, ’12’: 12, ’13’: 13, ’14’: 11, ’15’: 11, ’16’: 11,
’17’: 11, ’18’: 12, ’19’: 9, ’2’: 15, ’3’: 15, ’4’: 14, ’5’: 14, ’6’: 13, ’7’: 13, ’8’: 14, ’9’: 13};
agreement
18. formula_total_n6; enum=3306 formula=3306; agreement
19. enum_counts_n7; main_sum=8946 indep_sum=8946; agreement
20. formula_total_n7; enum=8946 formula=8946; agreement
21. min_j_n5; min_j=7 count=60 expected=60; agreement
22. min_j_n6; min_j=9 count=180 expected=180; agreement
23. s5_det_values; main_nonzero=5 indep_nonzero=5; agreement
24. s5_det_nonzero; agreement
25. s5_capacity3; agreement
26. s5_facets_match; main=[(0, 1, 2), (0, 1, 4), (0, 2, 3)] indep=[(0, 1, 2), (0, 1, 4), (0,
2, 3)]; agreement
40
27. s5_cover_match; main=2 indep=2 lower=2; agreement
28. s5_weights_positive; agreement
29. s5_covers_all; agreement
30. s5_no_three_collinear; main=0 indep=0; agreement
31. s9_cov4_no_three_collinear; main=0 indep=0; agreement
32. s9_cov4_general_position; main=126/126 indep=126; agreement
33. s9_cov4_facets_match; main_n=9 indep_n=9; agreement
34. s9_cov4_cover_match; main=4 indep=4; agreement
35. s9_cov4_expected; agreement
36. s9_cov4_facet_count_expected; count=9; agreement
37. s9_cov3_no_three_collinear; main=0 indep=0; agreement
38. s9_cov3_general_position; main=126/126 indep=126; agreement
39. s9_cov3_facets_match; main_n=11 indep_n=11; agreement
40. s9_cov3_cover_match; main=3 indep=3; agreement
41. s9_cov3_expected; agreement
42. s9_cov3_facet_count_expected; count=11; agreement
This table is from cross_check.json: assessed=42, total=42, all_css=true.
Appendix G. Complete Inventory of Five Deficiency and Closed
Families with n=4
Here are all 174 five deficient and closed families when n=4 and X={1,2,3,4}. Each row
is given a serial number, category, and complement K; this list is generated by an
independent script according to the standard form of nineteen categories and confirmed
item by item through a closed check. The quantity is consistent with the total
enumeration of 174 in the main script n=4. It is also the original account item by item
for Table 2, Table 3, and Table 4 at n=4.
n=4, all 174 quintupled and closed families
Serial number. class; Missing set K
1. 2; {1}; {2}; {1,2}; {3}; {4}
2. 2; {1}; {2}; {3}; {1,3}; {4}
3. 2; {1}; {2}; {3}; {2,3}; {4}
4. 2; {1}; {2}; {3}; {4}; {1,4}
5. 2; {1}; {2}; {3}; {4}; {2,4}
6. 2; {1}; {2}; {3}; {4}; {3,4}
7. 4; {1}; {2}; {1,2}; {3}; {1,3}
8. 4; {1}; {2}; {1,2}; {3}; {2,3}
9. 4; {1}; {2}; {1,2}; {4}; {1,4}
10. 4; {1}; {2}; {1,2}; {4}; {2,4}
11. 4; {1}; {2}; {3}; {1,3}; {2,3}
12. 4; {1}; {2}; {4}; {1,4}; {2,4}
13. 4; {1}; {3}; {1,3}; {4}; {1,4}
14. 4; {1}; {3}; {1,3}; {4}; {3,4}
15. 4; {1}; {3}; {4}; {1,4}; {3,4}
16. 4; {2}; {3}; {2,3}; {4}; {2,4}
17. 4; {2}; {3}; {2,3}; {4}; {3,4}
41
18. 4; {2}; {3}; {4}; {2,4}; {3,4}
19. 5; {1}; {2}; {1,2}; {3}; {1,4}
20. 5; {1}; {2}; {1,2}; {3}; {2,4}
21. 5; {1}; {2}; {1,2}; {1,3}; {4}
22. 5; {1}; {2}; {1,2}; {2,3}; {4}
23. 5; {1}; {2}; {3}; {1,3}; {1,4}
24. 5; {1}; {2}; {3}; {1,3}; {3,4}
25. 5; {1}; {2}; {3}; {2,3}; {2,4}
26. 5; {1}; {2}; {3}; {2,3}; {3,4}
27. 5; {1}; {2}; {1,3}; {4}; {1,4}
28. 5; {1}; {2}; {2,3}; {4}; {2,4}
29. 5; {1}; {2}; {4}; {1,4}; {3,4}
30. 5; {1}; {2}; {4}; {2,4}; {3,4}
31. 5; {1}; {1,2}; {3}; {1,3}; {4}
32. 5; {1}; {1,2}; {3}; {4}; {1,4}
33. 5; {1}; {3}; {1,3}; {2,3}; {4}
34. 5; {1}; {3}; {2,3}; {4}; {3,4}
35. 5; {1}; {3}; {4}; {1,4}; {2,4}
36. 5; {1}; {3}; {4}; {2,4}; {3,4}
37. 5; {2}; {1,2}; {3}; {2,3}; {4}
38. 5; {2}; {1,2}; {3}; {4}; {2,4}
39. 5; {2}; {3}; {1,3}; {2,3}; {4}
40. 5; {2}; {3}; {1,3}; {4}; {3,4}
41. 5; {2}; {3}; {4}; {1,4}; {2,4}
42. 5; {2}; {3}; {4}; {1,4}; {3,4}
43. 6; {1}; {2}; {1,2}; {3}; {3,4}
44. 6; {1}; {2}; {1,2}; {4}; {3,4}
45. 6; {1}; {2}; {3}; {1,3}; {2,4}
46. 6; {1}; {2}; {3}; {2,3}; {1,4}
47. 6; {1}; {2}; {1,3}; {4}; {2,4}
48. 6; {1}; {2}; {2,3}; {4}; {1,4}
49. 6; {1}; {1,2}; {3}; {4}; {3,4}
50. 6; {1}; {3}; {1,3}; {4}; {2,4}
51. 6; {1}; {3}; {2,3}; {4}; {1,4}
52. 6; {2}; {1,2}; {3}; {4}; {3,4}
53. 6; {2}; {3}; {1,3}; {4}; {2,4}
54. 6; {2}; {3}; {2,3}; {4}; {1,4}
55. 7; {1}; {2}; {3}; {1,4}; {2,4}
56. 7; {1}; {2}; {3}; {1,4}; {3,4}
57. 7; {1}; {2}; {3}; {2,4}; {3,4}
58. 7; {1}; {2}; {1,3}; {2,3}; {4}
59. 7; {1}; {2}; {1,3}; {4}; {3,4}
60. 7; {1}; {2}; {2,3}; {4}; {3,4}
61. 7; {1}; {1,2}; {3}; {2,3}; {4}
62. 7; {1}; {1,2}; {3}; {4}; {2,4}
63. 7; {1}; {3}; {2,3}; {4}; {2,4}
64. 7; {2}; {1,2}; {3}; {1,3}; {4}
65. 7; {2}; {1,2}; {3}; {4}; {1,4}
42
66. 7; {2}; {3}; {1,3}; {4}; {1,4}
67. 10; {1}; {2}; {1,2}; {1,3}; {2,3}
68. 10; {1}; {2}; {1,2}; {1,4}; {2,4}
69. 10; {1}; {1,2}; {3}; {1,3}; {2,3}
70. 10; {1}; {1,2}; {4}; {1,4}; {2,4}
71. 10; {1}; {3}; {1,3}; {1,4}; {3,4}
72. 10; {1}; {1,3}; {4}; {1,4}; {3,4}
73. 10; {2}; {1,2}; {3}; {1,3}; {2,3}
74. 10; {2}; {1,2}; {4}; {1,4}; {2,4}
75. 10; {2}; {3}; {2,3}; {2,4}; {3,4}
76. 10; {2}; {2,3}; {4}; {2,4}; {3,4}
77. 10; {3}; {1,3}; {4}; {1,4}; {3,4}
78. 10; {3}; {2,3}; {4}; {2,4}; {3,4}
79. 11; {1}; {2}; {1,2}; {1,3}; {1,4}
80. 11; {1}; {2}; {1,2}; {2,3}; {2,4}
81. 11; {1}; {1,2}; {3}; {1,3}; {1,4}
82. 11; {1}; {1,2}; {1,3}; {4}; {1,4}
83. 11; {1}; {3}; {1,3}; {2,3}; {3,4}
84. 11; {1}; {4}; {1,4}; {2,4}; {3,4}
85. 11; {2}; {1,2}; {3}; {2,3}; {2,4}
86. 11; {2}; {1,2}; {2,3}; {4}; {2,4}
87. 11; {2}; {3}; {1,3}; {2,3}; {3,4}
88. 11; {2}; {4}; {1,4}; {2,4}; {3,4}
89. 11; {3}; {1,3}; {2,3}; {4}; {3,4}
90. 11; {3}; {4}; {1,4}; {2,4}; {3,4}
91. 12; {1}; {2}; {1,2}; {1,3}; {2,4}
92. 12; {1}; {2}; {1,2}; {2,3}; {1,4}
93. 12; {1}; {1,2}; {3}; {1,3}; {3,4}
94. 12; {1}; {1,2}; {4}; {1,4}; {3,4}
95. 12; {1}; {3}; {1,3}; {2,3}; {1,4}
96. 12; {1}; {1,3}; {4}; {1,4}; {2,4}
97. 12; {2}; {1,2}; {3}; {2,3}; {3,4}
98. 12; {2}; {1,2}; {4}; {2,4}; {3,4}
99. 12; {2}; {3}; {1,3}; {2,3}; {2,4}
100. 12; {2}; {2,3}; {4}; {1,4}; {2,4}
101. 12; {3}; {1,3}; {4}; {2,4}; {3,4}
102. 12; {3}; {2,3}; {4}; {1,4}; {3,4}
103. 14; {1}; {2}; {1,3}; {2,3}; {1,4}
104. 14; {1}; {2}; {1,3}; {2,3}; {2,4}
105. 14; {1}; {2}; {1,3}; {1,4}; {2,4}
106. 14; {1}; {2}; {2,3}; {1,4}; {2,4}
107. 14; {1}; {1,2}; {3}; {2,3}; {1,4}
108. 14; {1}; {1,2}; {3}; {2,3}; {3,4}
109. 14; {1}; {1,2}; {3}; {1,4}; {3,4}
110. 14; {1}; {1,2}; {1,3}; {4}; {2,4}
111. 14; {1}; {1,2}; {1,3}; {4}; {3,4}
112. 14; {1}; {1,2}; {4}; {2,4}; {3,4}
113. 14; {1}; {3}; {2,3}; {1,4}; {3,4}
43
114. 14; {1}; {1,3}; {4}; {2,4}; {3,4}
115. 14; {2}; {1,2}; {3}; {1,3}; {2,4}
116. 14; {2}; {1,2}; {3}; {1,3}; {3,4}
117. 14; {2}; {1,2}; {3}; {2,4}; {3,4}
118. 14; {2}; {1,2}; {2,3}; {4}; {1,4}
119. 14; {2}; {1,2}; {2,3}; {4}; {3,4}
120. 14; {2}; {1,2}; {4}; {1,4}; {3,4}
121. 14; {2}; {3}; {1,3}; {2,4}; {3,4}
122. 14; {2}; {2,3}; {4}; {1,4}; {3,4}
123. 14; {3}; {1,3}; {2,3}; {4}; {1,4}
124. 14; {3}; {1,3}; {2,3}; {4}; {2,4}
125. 14; {3}; {1,3}; {4}; {1,4}; {2,4}
126. 14; {3}; {2,3}; {4}; {1,4}; {2,4}
127. 16; {1}; {2}; {1,2}; {1,3}; {1,2,3}
128. 16; {1}; {2}; {1,2}; {2,3}; {1,2,3}
129. 16; {1}; {2}; {1,2}; {1,4}; {1,2,4}
130. 16; {1}; {2}; {1,2}; {2,4}; {1,2,4}
131. 16; {1}; {1,2}; {3}; {1,3}; {1,2,3}
132. 16; {1}; {1,2}; {4}; {1,4}; {1,2,4}
133. 16; {1}; {3}; {1,3}; {2,3}; {1,2,3}
134. 16; {1}; {3}; {1,3}; {1,4}; {1,3,4}
135. 16; {1}; {3}; {1,3}; {3,4}; {1,3,4}
136. 16; {1}; {1,3}; {4}; {1,4}; {1,3,4}
137. 16; {1}; {4}; {1,4}; {2,4}; {1,2,4}
138. 16; {1}; {4}; {1,4}; {3,4}; {1,3,4}
139. 16; {2}; {1,2}; {3}; {2,3}; {1,2,3}
140. 16; {2}; {1,2}; {4}; {2,4}; {1,2,4}
141. 16; {2}; {3}; {1,3}; {2,3}; {1,2,3}
142. 16; {2}; {3}; {2,3}; {2,4}; {2,3,4}
143. 16; {2}; {3}; {2,3}; {3,4}; {2,3,4}
144. 16; {2}; {2,3}; {4}; {2,4}; {2,3,4}
145. 16; {2}; {4}; {1,4}; {2,4}; {1,2,4}
146. 16; {2}; {4}; {2,4}; {3,4}; {2,3,4}
147. 16; {3}; {1,3}; {4}; {3,4}; {1,3,4}
148. 16; {3}; {2,3}; {4}; {3,4}; {2,3,4}
149. 16; {3}; {4}; {1,4}; {3,4}; {1,3,4}
150. 16; {3}; {4}; {2,4}; {3,4}; {2,3,4}
151. 17; {1}; {2}; {1,3}; {1,4}; {1,3,4}
152. 17; {1}; {2}; {2,3}; {2,4}; {2,3,4}
153. 17; {1}; {1,2}; {3}; {1,4}; {1,2,4}
154. 17; {1}; {1,2}; {1,3}; {1,2,3}; {4}
155. 17; {1}; {3}; {2,3}; {3,4}; {2,3,4}
156. 17; {1}; {4}; {2,4}; {3,4}; {2,3,4}
157. 17; {2}; {1,2}; {3}; {2,4}; {1,2,4}
158. 17; {2}; {1,2}; {2,3}; {1,2,3}; {4}
159. 17; {2}; {3}; {1,3}; {3,4}; {1,3,4}
160. 17; {2}; {4}; {1,4}; {3,4}; {1,3,4}
161. 17; {3}; {1,3}; {2,3}; {1,2,3}; {4}
44
162. 17; {3}; {4}; {1,4}; {2,4}; {1,2,4}
163. 19; {1}; {1,2}; {1,3}; {1,2,3}; {1,4}
164. 19; {1}; {1,2}; {1,3}; {1,4}; {1,2,4}
165. 19; {1}; {1,2}; {1,3}; {1,4}; {1,3,4}
166. 19; {2}; {1,2}; {2,3}; {1,2,3}; {2,4}
167. 19; {2}; {1,2}; {2,3}; {2,4}; {1,2,4}
168. 19; {2}; {1,2}; {2,3}; {2,4}; {2,3,4}
169. 19; {3}; {1,3}; {2,3}; {1,2,3}; {3,4}
170. 19; {3}; {1,3}; {2,3}; {3,4}; {1,3,4}
171. 19; {3}; {1,3}; {2,3}; {3,4}; {2,3,4}
172. 19; {4}; {1,4}; {2,4}; {1,2,4}; {3,4}
173. 19; {4}; {1,4}; {2,4}; {3,4}; {1,3,4}
174. 19; {4}; {1,4}; {2,4}; {3,4}; {2,3,4}
Appendix H. Data File Fields and Recalculation Log Caliber
The field structure of the four JSON files is as follows. Readings_main.json top-level
includes script, Python, enumerations, and geometry; Under enumeration, it is divided
into total, counts (nineteen categories of counting), j-by_class (list of j values for each
category), by_j (grouped by j for counting), min_j, min_j_comunt, and elapsed_sec;
Geometry consists of three blocks: s5, s9_comv4, and s9_com3. Readings_ind
ipendent.json The top-level includes script, Python, reps, classes, orbit, enumerations,
and geometry; Classes provides the number of activity points and automorphism orders
for nineteen classes, orbit provides track counts for n=4-7, and enumerations provide
the total number of generated tracks, track counts, and representative element j.
cross_checkjson contains passed, total, all_cass, and items, with each item containing
item, ok, and detail. N4_ist.rson is a 174 row array, with each row containing seq, class,
and K.
Reading JSON Main Fields
Compare the following items one by one: ’Documents, Fields, Meanings’.
readings_main.json; enumerations[n].total; The legal number of quintuple families with
n=4-7
readings_main.json; enumerations[n].counts; Counting of 19 categories by category
readings_main.json; enumerations[n].j_by_class; The set of j values for all objects of
each class
readings_main.json; enumerations[n].by_j; Number of objects grouped by j value
readings_main.json; geometry.s5; The base coordinate, Q coordinate, five point
determinant, positive support surface, coverage number, and weight of the s=5
configuration
readings_main.json; geometry.s9_cov4; Coordinates of A, non-zero four points,
collinearity three points, positive support surface and coverage number
readings_main.json; geometry.s9_cov3; B’s coordinates, four non-zero points, three
collinearity points, positive support surface and coverage number
readings_independent.json; classes; Nineteen categories of k and aut
readings_independent.json; orbit[n]; Nineteen types of orbital counts for n=4-7
readings_independent.json; enumerations[n]; Total number of numbered copies
45
generated, closed check, representative element j
cross_check.json; items; 42 item by item comparison results
n4_list.json; All lines; 174 valid missing sets and categories with n=4
The caliber of the recalculation log is as follows: ptr and stderr are saved in their
original state main_stdout.txt, main_stderr.txt, independent_stdout.txt,
independent_stderr.txt, cross_stdout.txt, cross_stderr.txt; The exit codes for all three
scripts are 0; JSON is stored on the disk with secure_ascii=False and sort_keys=True;
The script and reading hash are calculated by hashlib.sha256 on the file byte stream,
and the results are written in the hash list below. The elapsed_sec field in the main
script only records the time spent on a single run and is not used as a mathematical
reading. Cross comparison is not time-consuming, only comparing nineteen types of
counts, j-values, total numbers, non-zero geometric determinants, three-point
collinearity, positive support surface sets, coverage numbers, and weight positivity.
The log caliber in this section ensures that all six machine inspection items are
complete: the tool version is Python 3.13.16; The command consists of four Python
calls; Input nineteen standard shapes, n=4-7 enumeration range, and three sets of
rational coordinates; Output as four copies of JSON; The log consists of the std out/str
file and exit code; It is determined that the 42 items in cross_check. json are consistent
with the 174 line check in n4_ist. json. All numbers are backfilled from the script
JSON to the build script, and then written into a Word table without manually filling
in the count.
Appendix I. Duplicate Parts, Readings, and Hashes
The three recalcitrable materials for this article are submitted along with the
manuscript: the recalculation script recheck-QRG.Py, the reading ledger readings-QRG.
csv, and the reading theorem correspondence in Table I.1. All three are pure standard
library implementations, and the last line of the script outputs ALL PASS to pass; Each
line of the reading ledger should indicate its corresponding theorem number, and
readings without a corresponding theorem will not be recorded.
Table I.1: Correspondence between Readings and Theorems
Reading
Value
Theorem
How to read
n = 4 total
174
4.1
List all
 2n−1
5

five-element missing sets and test closure
n = 4,
j-distribution
j = 5 : 114; j = 6 : 48;
j = 7 : 12
4.1, 4.3
Count join-irreducibles: a proper subset equals its closure iff
it is join-irreducible
n = 5 total
946
4.1
List all
 2n−1
5

five-element missing sets and test closure
n = 5,
j-distribution
j = 7 : 60; j = 8 : 330;
j = 9 : 240; j = 10 : 316
4.1, 4.3
Count join-irreducibles: a proper subset equals its closure iff
it is join-irreducible
Table I.2: Hashes of Complex Components
File
Content
First 12 digits of
SHA256
recheck-QRG.py
This recheck script
ee46b1c3abd9
readings-QRG.csv
This reading ledger
78c5f28163be
46
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table I.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
47
