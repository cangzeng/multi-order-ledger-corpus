Multi-Order Ledger J: Complete Classification of
Four-Missing Union-Closed Families, Budget 2n-4
Extremals, and Equality Stability of Covering
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 26, 2026
Abstract
This article fully classifies the four deficient and closed families and determines
their generated meta budget extremum. If H=2 ^ X \ K is a true closed family
and | K |=4, then K is exactly one of the nine standard forms; Provide the closed
forms for counting each class on an n-ary label set, the closed forms for joining
irreducible elements j (H), and the extremum theorem under budget 2n −4: | H |
≤2 ^ n −4, equal to if and only if K belongs to class IX. Further provide the
j-value threshold spectrum and strict sorting within the four missing layers, and
compare the extreme values of adjacent budget layers 2n −3 and 2n −2.
Construct a clustered parabolic point set in high-dimensional parts, prove the
sharpness of the positive weight coverage number ceil (s/h), the open
neighborhood of equal sign preservation under tangential perturbation, and the
collapse phenomenon of the coverage number increasing while the capacity
decreases to d due to general positional perturbation, and provide determinant
readings of rational examples.
Keywords: closed family; Supplement classification; Join - irreducible element; Generate
meta budget; Parabolic lift; Positive coverage; stability
1
Introduction
1.1
Background and Seven Questions
A finite and closed family is a type of set family that is closed and contains empty sets
under finite addition operations. It shares the same set of combinatorial structures with
the extension family in formal concept analysis, the ideal family of partially ordered
sets, and the finite and semi lattice in lattice theory. For closed families, the most
difficult and informative region is usually not in the small family, but in the near top
region close to the complete power set 2 ^ X. At this time, the complement K=2 ^ X \
H is very small, but the size and overlap of elements in K will force the generator
structure of H. If | K |=r is fixed, r=1, 2. The case of 3 already has a compact
classification, while the structure of r=4 directly determines all extremum objects in the
intermediate lattice of budget 2n −4. This article revolves around seven questions.
1
Question 1: Is there a limited complete list of standard forms for the four deficient and
closed families. Question 2: The exact quantity of each class in the list on the set of
n-ary labels. Question 3: The closed form of the join irreducible element j (H) for each
class. Question 4: In all true and closed families, when the generated meta budget
satisfies j (H) ≤2n −4, the maximum value of | H | and the classification of equal sign
objects. Question 5: The threshold spectrum of j values within the four missing layers
and the corresponding types of thresholds. Question 6: For cluster configurations with
high-dimensional positive weight coverage, does the tangential small perturbation along
the cluster sphere maintain equal capacity and coverage. Question 7: Does a small
disturbance at a general location reduce the capacity from h to d and push the coverage
lower bound to ceil (s/d).
These seven problems share two finite combination tools: one is the complement
criterion, which is that H pairs are closed if and only if each missing set cannot be
written as a union of two subsets within H; The second is parabolic elevation, which
transforms the points in R ^ {d-1} into points in R ^ d, so that the hyperplane
truncation corresponds to the truncation of the sphere and hyperplane. The former
transforms the closure condition into a local constraint on K, while the latter
transforms the positive weight support set into a hyperplane capacity. Both do not rely
on floating-point operations, and all readings can be checked on integers and rational
numbers.
[Program]
The meaning of preservation: Classify the complete standard forms of the four deficient
and closed families, count them class by class, join irreducible elements, budget 2n −4
extremum, threshold spectrum, and high-dimensional coverage stability into seven
decidable problems/easily misinterpreted as: treating the problem list as a proven
conclusion, or directly extrapolating the answer to one of the problems to the rest of the
problems.
1.2
Eight Main Theorems
The eight main theorems of this article are as follows. Theorem 4.1 provides a complete
classification of nine classes of four deficient and closed families, reaching the L4
structural theorem level; Theorem 4.2 provides nine exact closed forms for counting;
Theorem 4.3 provides closed forms for nine types of join irreducible elements; Theorem
4.4 solves the general extremum and equal sign classification of budget 2n −4;
Theorem 4.5 provides the budget threshold spectrum for the four missing layers;
Theorem 4.7 solves the general extremum and equal sign classification of budget 2n −3;
Theorem 5.1 proves that the capacity, unique support, and coverage of tangential small
perturbations maintaining a clustered configuration are equal; Theorem 5.2 proves that
small perturbations in general positions reduce the capacity to d and provide a lower
bound ceil (s/d) for coverage. Theorems 4.1 and 4.4 are L4, Theorems 4.2, 4.3, 4.7, 5.1,
and 5.2 are L3, and Theorems 4.5 are L2.
1.3
Methods and Hardness
The proof route for the four counting and structure theorems is: first, prove that the
size of the missing set in the four missing sets does not exceed three; Further prove that
the fourth missing set is forced to be a common single point when it contains a ternary
missing set, resulting in the ninth category; For families containing only single points
2
and binary sets, divide them into eight categories based on the number of missing single
points s=1,2,3,4; Finally, use the complement criterion to verify one by one that the
nine categories are indeed closed. Counting and joining irreducible elements are
calculated class by class according to the standard form, and all formulas are aligned
with the total enumeration readings of n=4, 5, and 6.
The proof route for the two coverage theorems is to use parabolic lifting to transform
the capacity h (P) into the maximum number of intercepts in the affine hyperplane R ^
d; After the improvement of the cluster sphere, it becomes a hyperplane with a capacity
of at least the maximum cluster size h. The mixed d+1-point determinant remains
non-zero under tangential movement, so no other hyperplane exceeds h. For each point
in the cluster plane, a unique supporting linear functional is taken and a small
perturbation is added to obtain a positive weighted unique support; Finally, the
coverage number is given using the lower bound of hyperplane capacity. The general
position perturbation avoids the zero set simultaneously for a finite number of d+1
determinant points, reducing the capacity to d.
All limited readings are generated by the main script verify_main-py and the
independent script verify_iependt.py, and then compared item by item by
cross_check.exe. The main script adopts full exhaustive search and direct
decomposition judgment, while the independent script uses nine types of standard form
generation and unique maximum subset judgment, and the two do not share key code;
The geometric part uses different parameter sequences and rational perturbations. A
total of 68 items were read together, with 68 items passed and 0 items failed.
Four-missing union-closed families
Four-missing family
Class invariant
Generator count
Classification
Four-missing union-closed families split into finitely
many classes, each determined by its generator invariant.
• missing set
• classes
• generators
• invariant
Figure 1: Four-missing union-closed families split into finitely many classes, each determined by
its generator invariant.
2
Preparatory knowledge and unified approach
2.1
Closed families, complements, and join irreducible elements
Let X be an n-element finite set and 2 ^ X be a power set. The H ⊆2 ^ X family is
called a closed family, if ∅∈H and for any A, B ∈H there exists A ∪B ∈H. If H̸ = 2
3
^ X, then H is called a true closed family. Write the complement set K=2 ^ X \ H, and
call the elements of K the missing set; Write C=| H |=2 ^ n −| K |. Unless otherwise
specified, if n ≥1, H is a true and closed family.
Non empty U ∈H is called a join −irreducible element. If U=A ∪B and A, B ∈H,
then U=A or U=B must be derived. J (H) is a set of join irreducible elements, j(H)=
|J(H)|. The following fact indicates that j (H) is the generating element of H.
Lemma 2.1 (join irreducible element generates H, L1, Proved) Every U ∈H is a union
of a finite number of elements in J (H); Therefore, any generated set of H contains at
least j (H) different elements, and J (H) itself is the smallest generated set.
[ Verified ]
The meaning of preservation: Each element in a closed family is a finite union of its join
irreducible elements, so the minimum union generating set is precisely J (H) itself/easily
misinterpreted as: reading "minimum" as the number of generating elements can be less
than j (H), or treating non irreducible elements as necessary generating elements.
Proof: Induction of | U |. If U is not a join irreducible element, then there exist two true
subsets A and B in H, where U=A ∪B; According to the inductive assumption, A and
B are both the union of elements in J (H), so U is also. If U is a join irreducible element,
then it belongs to J (H) itself. An empty set is an empty combination. Lemma proves.
Lemma 2.2 (complement criterion, L1, Proven) H is closed if and only if for every M ∈
K, there is no A, B ∈H satisfies A ⊆M, B ⊆M, and A ∪B=M. Equivalently, for every
M ∈K and any A, B ⊆M and A ∪B=M, at least one of A and B belongs to K.
[ Verified ]
The meaning of saving: H pairs and closes if and only if each missing set M cannot be
written as a union of elements in two H’s, equivalently, at least one side of each binary
partition covering M is still in K/easily misinterpreted as: only checking the interior of
a single missing set, or ignoring the constraint that A and B must belong to H as well.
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
suppressed by another point in P on all coordinates. Note that cov_Sup (P) is the
minimum number of weights required to cover P with a support set of finite non-zero
linear weights; If all coordinates of the weight vector are required to be positive, the
corresponding minimum weight is denoted as the lower bound comparison object of
cov_Sgn (P). This article mainly uses cov_Sup (P) and positive weight coverage. For
the affine hyperplane L ⊂R ^ d, denote hL (P)=| P ∩L |, and define the capacity h
(P)=max_L h-L (P), taking the maximum value across all affine hyperplanes.
Lemma 2.3 (Capacity Coverage Lower bound, L1, Proved) states that for any set of
s-element points P ⊂R ^ d and any r non-zero linear weights w_1,..., w_r, if the
support set of these weights covers P, then r h (P) ≥s; Therefore, cov_Sup (P) ≥ceil
(s/h (P)). If all w_i are positive weights and h (P) is finite, then the same lower bound
holds.
4
[ Verified ]
The meaning of saving: When r non-zero linear weights cover a set of s points, there
must be r · h (P) ≥s, so the coverage of any sign weight and positive weight must be at
least ceil (s/h (P))/easily misunderstood as: treating the lower bound of capacity as
always achievable, or assuming that sign weight can bypass the restriction of each
hyperplane to multiple h points.
Proof: For each i, Supp (w_i) ⊆{x ∈P: w_i · x=c_i}, where c_i=x_ {y ∈P} w_i ·
y. This is the intersection between P and an affine hyperplane, therefore | Supp (w_i) |
≤h (P). The sum of r support sets can contain at most r h (P) P midpoints; Covering
P requires r h (P) ≥s. Take the whole and get it. Positive weight is only a subclass of
non-zero weight, and the lower bound automatically holds.
To avoid conflicts in dimension notation, the bottom space dimension of parabolic
elevation is denoted as m=d-1, and the elevation space dimension is denoted as d. For
m ≥2 and the constant C>0, the elevation map p_C (x) is defined as (x, C −| | x | |
2), where x ∈R ^ {d-1}. Let P_C={p_C (x): x ∈P}.
Lemma 2.4 (Existence of Cluster Configuration, L2, Proved) states that d ≥3, s ≥d, d
≤h ≤s. Let k=ceil (s/h). There are k non intersecting spherical surfaces S1,..., SK,
positive radius r_j, and center z_j in R ^ {d −1}, as well as s distinct points x_1,...,
x_s distributed on each spherical surface, satisfying that the first cluster has exactly
a1=h points, the remaining clusters have 1 ≤a_j ≤h points, and sum a_j=s; Any
affine hyperplane can contain at most d-1 points in the base space; Any sphere that is
not equal to a certain S j can contain at most d points.
[ Verified ]
The meaning of saving: For d ≥3, s ≥d, and d ≤h ≤s, non intersecting spheres and s
points can be constructed in R ^ (d-1), so that each cluster is not empty and does not
exceed h, and exactly one cluster reaches h, satisfying the general position across
clusters/easily misread as: the cluster size allocation is treated as arbitrary, ignoring the
recursive avoidance condition that the first cluster must be filled with h and the rest of
the clusters.
Proof: First take k=ceil (s/h). Since h ≥d ≥3, s can be divided into k positive
integers a_j ≤h and a_1=h; If h=s, then k=1. Take a sphere and place s points on it.
For k ≥2, take two non intersecting small ball faces S2j within R ^ {d-1}, with their
centers in the positive quadrant. The conditions "any d points are affine independent"
and "any d+1 points are non spherical unless they are all on the same S j" are non-zero
conditions for a finite number of non-zero polynomials, respectively; When selecting
points point by point on a given sphere, the complement set that satisfies these
conditions simultaneously is open dense dense, so points can be selected sequentially to
avoid all degradation scenarios. Finally, make the radius small enough to ensure that
the spheres do not intersect with each other.
Existence can also be expressed more directly in probabilistic terms. After fixing the size
of clusters a_j and the non intersecting spherical surfaces of each pair, independently
select points uniformly and randomly based on the spherical measurement on each
surface. The affine independent failure condition for any d points is that these points
fall within a hyperplane and satisfy the algebraic condition that the determinant of d ×
d is zero; For any d+1 points from different clusters, the common sphere failure
condition is also a non-zero polynomial equal to zero. Due to the continuous infinite
number of points on each sphere, these polynomials are not always zero, so the spherical
product measure for each failed event is 0; The sum of a limited number of zero test
5
events is still zero test. Therefore, almost every choice satisfies all non degenerate
conditions. Then use rational parameters to make arbitrary small approximations near
the points that satisfy the conditions, because when the spherical parameter t is a
rational number, the coordinates are rational numbers and dense on the sphere, and the
inference can fall on the rational points, which facilitates finite reading review.
Lemma 2.5 (Capacity and Coverage Spectrum of Cluster Configuration, L2, Proved)
takes the bottom space configuration P ⊂R ^ {d-1} of Lemma 2.4 and elevates it to
P-C ⊂R ^ d. Then h (P_C)=h. For each cluster j, the positive weight w_j=(2Z_j, 1)
maximizes all points of the jth cluster exactly on P_C and is strictly less than this
value on other clusters. Furthermore, k=ceil (s/h) weights w_1,..., w_k covers P_C;
Each point in P_C can be uniquely supported by a positive weight; Therefore, Par
(P_C)=Supp (P_C)=P_C, and cov_ sup (P_C)=cov_ sgn (P_C)=k (where the
positive weight coverage number takes a value equal to the coverage lower bound).
[ Verified ]
The meaning of preservation: The capacity of the point set after parabolic elevation is
exactly h, and each cluster is precisely maximized by a positive weight, with k=ceil (s/
h) positive weights covering all points. Therefore, the positive weight coverage number
is equal to k/, which is easily misunderstood as: mixing the capacity h with the coverage
number k, or ignoring the strict separation between positive weights of different clusters.
Proof: For x ∈S ∈j, the spherical equation | | x −z_j | | 2=r 2 leads to C −| | x | | 2=
C+| z_j | | 2 −r 2 −2z_j · x, which is an affine function of x. Therefore, the j-th
cluster lifting point is located in an affine hyperplane, h(P_C)≥a_1=h. Conversely,
any affine hyperplane β t+α · x=γ in R ^ d, if β=0, corresponds to a bottom space
hyperplane containing at most d-1 points; If β̸ = 0, it corresponds to a spherical surface
in the bottom space. If the spherical surface is equal to a certain S j, it only contains a
cluster a_j ≤h points. Otherwise, it contains at most d points, and d ≤h. Therefore,
h (P_C) ≤h, and thus h (P_C)=h.
Directly calculate w_j · p_C (x)=2Z_j · x+C −| | x | | 2=C+| | | z_j | | 2 −| | x −
z_j | | 2. On S2, the value is a constant C+| | z_j | | 2 −r 2; On Sl (l̸ = j), since the
spheres do not intersect, | | x −z_j | | 2>r_j 2, this value is strictly less than a
constant. The coordinates of w_j are positive, so the support set of each w_j is exactly
the jth cluster, with k weights covering all points. According to Lemma 2.3,
cov_sup(P_C)≥ceil(s/h)=k, So cov_stup (P_C)=k. The positive coverage number is
sandwiched between k and cov_stup, which is also equal to k.
The only supporting argument is as follows. Fixed cluster j and one of its points p=
p_C (x). The lifting points of this cluster are all on the same circle in the plane H_j,
and the circle is a strictly convex curve. Therefore, any finite number of mutually
different points on the circle are the vertices of its convex hull; So there exists a linear
functional M on H_j that only maximizes at p in the lifting point of cluster j. Extend
M to a linear functional on R ^ d, taking w=w_j+η M, where η>0 is small enough.
Then the coordinates of w remain positive and are uniquely maximized to p within the
jth cluster, while the original positive spacing between the jth cluster and other clusters
ensures that other clusters remain strictly lower. Therefore, p is solely supported by the
right. For all points, Supp (P_C)=P_C and Par (P_C)=P_C.
2.3
Status tags and recalculation caliber
This article uses three layers of labels according to the proof form: L1 is direct inference;
L2 is a single non trivial equation, bound, or construct; L3 is a instrumental theorem
6
that constitutes the core difficulty of multiple upper level conclusions; L4 is a structural
theorem that provides a list of standard forms and drives a batch of inferences to flow
out automatically. Status tag usage: Proven indicates that the main text provides a
complete deductive proof; Proven+Measured indicates that the proof is complete and
accompanied by a limited reading review; Measured only serves as a reading and does
not impersonate a theorem. The list below provides the label caliber of this article.
Verification Level and Status Label Caliber
Compare the following items one by one: "Labels, meanings, and usage in this article".
L4; Standard Form List and Automatic Inference; Theorem 4.1, Theorem 4.4
L3; Core tool for multiple upper level proofs; Theorems 4.2, 4.3, 5.1, 5.2
L2; a single non trivial equation, bound, or construct; Theorem 4.5, Lemma 2.4, 2.5
Proved; Complete deductive proof without relying on unstated lemmas; All main
theorems
Proved+Measured; Complete proof with limited reading review; Theorems 4.1-4.5, 5.1,
5.2
The caliber, commands, inputs, outputs, and judgments for all limited readings are as
follows. The length of the main script verify_main-py is 284 lines, the length of the
independent script verify_iependent-py is 264 lines, and the length of the cross script
cross_check-py is 48 lines; The operating environment is Python 3.13.16. The two
scripts only use the Python standard libraries fractions, itertools, math, json, os, sys,
hashlib, and do not rely on third-party symbol libraries; All finite judgments use integer
bit masks and Fractional rational numbers, without using floating-point as evidence.
The commands, output files, and hashes can be found in Appendix A.
3
The structural lemma of the three deficient clans
In this chapter, n ≥4 and H ⊆2 ^ X are fixed as true and closed families, K=2^X\H,
|K|=4. We first compress the size of the four missing sets to a maximum of three, then
deal with cases containing ternary missing sets, and finally provide the first eight
categories of nine standard forms for families containing only single points and binary
sets.
3.1
Upper bound of missing set size
Lemma 3.1 (Upper bound on the size of a four deficient set, L2, Proved) If | K |=4,
then every M ∈K satisfies | M | ≤3.
[ Verified ]
The meaning of preservation: Each missing set in a four deficient and closed family can
have a maximum size of 3. If the size is at least 4, it will be supplemented by the other
three missing sets to form a union and break the closure. It is easy to misunderstand as
"at most 3" as "exactly 3", or ignore that a four deficient family can contain both single
point and binary sets.
Proof: Let M ∈K. If | M | ≥5, then for each x ∈M, the set M \ {x} is a pair of
different true subsets. At most three of them belong to K \ {M}, so at least | M | −3
≥2 belong to H. Take two of them, M \ {x} and M \ {y} (x̸ = y), which are not equal
to M, are closed to H, and contradict M. Therefore, | M | ≤4.
If | M |=4, let M={a, b, c, d}. If two of its four ternary subsets belong to H, then the
7
sum of these two is equal to M, which is contradictory; Therefore, at least three of the
four ternary subsets belong to K. Thus, K is composed of M and its three ternary
subsets. At this point, there are no binary sets or single point sets in K, so each binary
subset of M belongs to H. Let one of the missing ternary subsets be M \ {d}={a, b, c};
Specifically, at most one of the four ternary subsets belongs to H, so there is at least one
ternary subset M \ {a} ∈K of the form {b, c, d}. Its binary subsets {b, c} and {b, d}
are both at H, while {b, c} ∪{b, d}={b, c, d} /∈H, which is contradictory. Therefore, |
M |̸ = 4, the lemma is proven.
3.2
Standard Form with Nine Categories and Four Deficiencies
Below are nine types of standard shapes. Each class is described by a quaternion
missing set K, where letters a, b, c, d, and s represent distinct elements in X.
Unspecified elements can be taken from any other element in X.
Table 1: Standard Forms of Nine Classes of Four-Deficient Families
Class
Standard form of the missing set K
Missing
singletons
Missing pairs
Missing triples
I
{a}, {b}, {c}, {d} (a, b, c, d distinct)
4
0
0
II
{a}, {b}, {c}, {a, b} (a, b, c distinct)
3
1
0
III
{a}, {b}, {c}, {a, d} (a, b, c, d distinct)
3
1
0
IV
{a}, {b}, {a, c}, {b, d} (a, b, c, d distinct)
2
2
0
V
{a}, {b}, {a, c}, {b, c} (a, b, c distinct)
2
2
0
VI
{a}, {b}, {a, c}, {a, d} (a, b, c, d distinct)
2
2
0
VII
{a}, {b}, {a, b}, {a, c} (a, b, c distinct)
2
2
0
VIII
{s}, {s, a}, {s, b}, {s, c} (s, a, b, c distinct)
1
3
0
IX
{s}, {s, a}, {s, b}, {s, a, b} (s, a, b distinct)
1
2
1
3.3
Mandatory shapes with ternary missing sets
Lemma 3.2 (Mandatory shape of ternary missing sets, L2, Proven) If there is a ternary
set in K, then K must be class IX in Table 1.
[ Verified ]
The meaning of saving: If the four missing sets contain a ternary missing set, the
remaining four sets are forced into the unique shape of Class IX/easily misread as:
assuming that there are still multiple independent choices when containing ternary sets,
ignoring the chain forcing of binary sets and single points.
Proof: Let M={a, b, c} ∈K. Let’s first look at its three binary subsets. If two of them
belong to H, then the sum of these two is equal to M, which contradicts H; Therefore,
at most one binary subset belongs to H, and at least two binary subsets belong to K. If
all three binary subsets belong to K, then K is already occupied by M and these three
binary subsets. At this point, the three single points {a}, {b}, and {c} are not in K, so
they all belong to H; but {a} ∪{b}={a, b} ∈K, which is contradictory. Therefore,
there are exactly two binary subsets belonging to K.
Consider these two missing binary sets {a, b} and {a, c}, whose common single point is
a. The fourth element of K is denoted as L. For the missing binary sets {a, b}, if both
{a} and {b} belong to H, then they do not {a, b} ∈K, which is contradictory;
Therefore, at least one of {a} or {b} belongs to K. Similarly, for {a, c}, {a}, or {c}, at
least one of them belongs to K. K has only one remaining position L, so L must assume
both of these conditions simultaneously; The only possibility is L={a}. So K={a}, {a,
b}, {a, c}, {a, b, c}, i.e. class IX (let s=a and rename b, c).
8
3.4
Eight types of structures without ternary missing sets
Lemma 3.3 (Classification without a triplet missing set, L2, Proven) If K does not
contain a triplet set, then K must be one of the classes I to VIII in Table 1.
[ Verified ]
The meaning of preservation: If the four deficiency family does not contain a ternary
set, the complement must fall into one of the classes I to VIII/easily misinterpreted as:
treating "without a ternary set" as having only a single point deficiency and ignoring
the other classes composed of single points and binary sets.
Proof: According to Lemma 3.1, the size of each set in K is 1 or 2. Let S be the set of
elements corresponding to all missing single points, s=|S|; If the number of missing
binary sets is p, then s+p=4. Take any missing binary set P. If P ∩S=∅, then neither
of P’s two singleton subsets is in K, so they are in H, which is not equal to P ∈K,
which is contradictory. Therefore, each missing binary set intersects with S. Therefore, s
cannot be 0; There are four situations.
Scenario s=4, p=0: The four missing sets are four different single points, which belong
to Class I.
Scenario s=3, p=1: Write S={a, b, c}, with the only missing binary set being P. P
intersects with S. If | P ∩S |=2, then P is a binary subset of S, renamed as {a, b} to
obtain Class II; If | P ∩S |=1, then P={a, d}, d is not in S, resulting in Class III.
Scenario s=2, p=2: Write S={a, b}, the missing binary sets are P and Q, both of which
intersect with S. If one of them is equal to S, P={a, b}, then Q intersects with S and Q̸
= P; If Q and S intersect at two points, Q=P is impossible. Therefore, Q and S intersect
at one point and are renamed {a, c}, resulting in Class VII. If P and Q are not equal to
S, then they each intersect with S exactly at the same point. If both intersect with S on
the same element and both contain a, then since P̸ = Q, there must be P={a, c}, Q=
{a, d}, and c̸ = d, resulting in Class VI. If two intersect with S at different elements, let
P={a, c}, Q={b, d}; If c=d, we obtain Class V; If c̸ = d, it belongs to Class IV.
Scenario s=1, p=3: Write S={s}, where each missing binary set intersects with S and
therefore contains s; they are different from each other, hence {s, a}, {s, b}, {s, c}, and
a, b, c are different from each other, resulting in Class VIII. Lemma proves.
3.5
Complete classification and budget lower bound for low defect layers
In order to exclude families with smaller complements in Theorem 4.4, precise values of
j in the low missing layer are required, not just the lower bound. The complete
classification of | K |=1, | K |=2, and | K |=3 is given below; These results themselves
are also the natural boundaries of the four deficiency classification.
Lemma 3.4 (Complete Classification of One Deficiency and Two Deficiency, L2, Proved)
Let H be a true closed family on an n-ary set, n≥4. If | K |=1, then K can only be a
single point {s}, and j (H)=2n −2. If | K |=2, then K can only be one of the following
two types: two single point type K={s}, {t} (s̸ = t), j (H)=3n-5, with a quantity of C
(n, 2); Single point plus point binary type K={s}, {s, a} (a̸ = s), j (H)=2n −3,
quantity n (n −1).
[ Verified ]
The meaning of saving: A missing family can only be a single point missing and j=2n −
2; There are only two types of binary systems in the binary system: single point type
(j=3n-5) and single point plus point binary type (j=2n −3), and their respective
quantities are given, which can be easily misunderstood as: missing the condition that a
9
binary set must contain a single point, or reversing the j values of the two types.
Proof: First, look at | K |=1, let K={M}. If | M | ≥2, take a non empty true subset A
of M and its complement B=M \ A; A. B are all true subsets of M, therefore they all
belong to H, and A ∪B=M, which is contradictory to H. Therefore, M={s} is a single
point. At this point, all single points in H that do not contain s are join irreducible
elements, totaling n-1; The binary set {s, u} (u̸ = s) containing s is also a joint
irreducible element, with a total of n-1, because its only true subset {s} containing s
belongs to K. Any larger set in H can be derived from these binary sets and external
single points, so j (H)=2n −2.
Look again, | K |=2. Firstly, prove that there is at least one single point in K. If the
size of two missing sets is at least two, take one of them M. If | M |=2, both of its single
points are not in K, so they are in H, which is not equal to M. This is contradictory. If |
M | ≥3, take a ∈M and divide M into {a} and M \ {a}; If one of them is another
missing set, then the size of this missing set is 1 or | M | -1; The size of 1 contradicts the
assumption; If another missing set is equal to M \ {a}, and another x ∈M \ {a} is used
to divide {x} and M \ {x}, neither of which is equal to the two missing sets (because
when one of them is equal to M \ {a}, its size | M | −1, while M \ {x} contains a and
is not equal to M \ {a}), then both belong to H and are not equal to M, which is
contradictory. Therefore, K contains at least one single point.
Let K={s} be one of the single points. Look at another missing set M. If | M | ≥3, take
a ∈M \ {s}, then {s, a} and M \ {a} are both true subsets of M and not equal to {s}
or M, so they both belong to H and are not equal to M, which is contradictory.
Therefore, | M | ≤2. If M={t} is another single point, then the join irreducible
elements of H are: n −2 single points without s and t; All binary sets that intersect
with {s, t} are 2n −3 (they contain missing single points and are therefore irreducible;
binary sets {s, t} with two S points also contain missing single points s, and their true
subsets cannot be merged by a single point). The total number is 3n-5. In terms of
quantity, randomly selecting two single points results in C (n, 2).
If M does not contain s, then the two single points a and b of M are not equal to s, so
{a} and {b} do not belong to K={s}, M}, and thus {a}, {b} ∈H; But {a} ∪{b}=M ∈
K, which is contradictory to H. So M must contain s, write M={s, a} (a̸ = s). So the
join irreducible elements of H are: n-1 single points without s (including a); A binary
set {s, u} containing s but not equal to {s, a} (u̸ = s, a), with a total of n-2; Any set
containing s and with a size of at least three can be merged with an external single
point by these binary sets. The only possible exception is that a ternary set containing
a and other elements can also be merged with a single point by {s, u}, so there are no
more. The total number (n-1)+(n-2)=2n −3. In terms of quantity, there are n options
for s and n −1 options for a̸ = s, totaling n (n −1). Lemma proves.
Lemma 3.5 (Complete Classification of Three Deficiencies, L2, Proven) Let H be a true
closed family on an n-ary set, n≥4, |K|=3. Then K falls into one of the following three
categories: triple point type K={a}, {b}, {c}, j=4n-9, quantity C (n, 3); Two single
point plus binary type (binary set intersecting with single point set, including two types
equal to the intersection of the two single point sets and only intersecting with one
point), j=3n−6, Quantity C (n, 2)+n (n-1) (n-2); A single point plus two common
points binary type K={s}, {s, a}, {s, b}, j=2n −3, quantity nC (n −1,2).
[ Verified ]
The meaning of saving: Three missing and closed families can be classified into three
categories: three single points, two single points plus binary sets (including intersection
10
and equal to two types), one single point plus two common binary sets, and provide j
values and class by class counting. It is easy to misunderstand as: merging different
intersection methods in the second category into the same count, or missing the
common point structure in the third category.
Proof: First, prove that there is no ternary missing set when | K |=3. If M={a, b, c} ∈
K, which is the same size compression as Lemma 3.2, at most one of M’s three binary
subsets belongs to H, so at least two belong to K. If all three binary subsets belong to
K, then along with M, there are already four elements belonging to K, which
contradicts | K |=3. So there are exactly two binary subsets belonging to K, which can
be {a, b}, {a, c}; At this point, K={M, {a, b}, {a, c}}, and the three single points {a},
{b}, and {c} are not in K, so they all belong to H. However, {a} ∪{b}={a, b} ∈K is
contradictory to H. Therefore, K does not contain ternary sets.
Let S be the missing single point set, s=| S |, and p be the number of missing binary
sets, s+p=3. Choose any missing binary set P. If P ∩S=∅, then both single points of P
are in H, and P does not belong to K, which is contradictory; Therefore, every missing
binary set intersects with S. If s=0, all three are binary sets and cannot intersect with
the empty set S, so s ≥1.
Scenario s=3, p=0: K are three single points. The join irreducible elements of H consist
of three single points without S and 3n-6 binary sets intersecting with S, totaling 4n-9.
Quantity C (n, 3). Scenario s=2, p=1: Write S={a, b}, where the only missing binary
set P intersects with S. If P={a, b}, then the join irreducible elements of H are n −2
single points without S and all binary sets intersecting with S except for {a, b} (2n −3)
−1=2n −4, totaling 3n −6; If P and S intersect exactly, then P={a, c}, then join −
irreducible elements are n −2 single points without S and 2n −4 binary sets that
intersect with S except for {a, c}, totaling 3n −6. The two types of quantities are C (n,
2) and the selection of S, as well as the participation points and outlier points in S: C
(n, 2) · 2 (n −2)=n (n −1) (n −2). Scenario s=1, p=2: Write S={s}, where both
missing binary sets contain s, hence {s, a}, {s, b}. The join irreducible elements of H
are: n-1 single points without s; There are a total of n-3 binary sets {s, u} containing s
but not a, b; A ternary set {s, a, b} (whose true subsets {s}, {s, a}, {s, b} containing s
all belong to K, and subsets of H without s cannot be merged into s). Total (n-1)+(n-3)
+1=2n −3. Quantity nC (n −1,2).
Lemma 3.6 (Lower bound of budget when complement does not exceed three, L2,
Proved) Let H be a true closed family, 1 ≤| K | ≤3, n ≥4. Then j (H) ≥2n −3, and
the equal sign only appears in the binary form of adding two common points to a single
point with three defects.
[ Verified ]
The meaning of saving: The true and closed families of complement sizes 1 to 3 all
satisfy j ≥2n −3, and the equal sign only appears in a binary form with two common
points added to a single point of the triple deficiency/easily misinterpreted as: assuming
that the budget lower bound of the low deficiency layer changes with the number of
deficiencies, or classifying the equal sign into a binary deficiency family.
Proof: All j values listed by Lemma 3.4 and 3.5 are 2n −2 when | K |=1; |When K |=2,
it is 3n-5 and 2n −3; |When K |=3, it is 4n-9, 3n-6, and 2n-3. For n ≥4, 3n-5 ≥2n −
3, 3n-6 ≥2n −3, 4n-9 ≥2n −3, and 2n −2>2n −3; Therefore, all are not less than
2n −3, and only 2n −3 reaches an equal sign.
Summary of Low-Defect Layer Classification, Counting, and j-Values
Compare the following items one by one: ’Supplement size, type, quantity, j’.
11
1. Single point {s}; n; 2n−2
2. Two single points {s}, {t}; C(n,2); 3n−5
2. Single point binary set with points {s}, {s, a}; n(n−1); 2n−3
3. Three single points; C(n,3); 4n−9
3. Two single point intersection binary sets; C(n,2)+n(n−1)(n−2); 3n−6
3. A binary set consisting of one single point and two common points; nC(n−1,2); 2n−3
Budget 2n-4 extremals and equality stability
Budget 2n-4
Extremal family
Covering equality
Stability condition
Extremal families attaining budget 2n-4 are classified, and
the equality case of covering is stable under perturbation.
• budget
• extremal
• equality
• stability
Figure 2: Extremal families attaining budget 2n-4 are classified, and the equality case of covering
is stable under perturbation.
4
Complete classification and budget extremum of four
deficient and closed families
4.1
Nine Classification Theorems
Theorem 4.1 (Classification of Nine Classes of Four Deficiency Closed Families, L4,
Proven+Measured): Let n ≥4, H ⊆2 ^ X be a true closed family, K=2 ^ X \ H, and |
K |=4. Then K is exactly one of the nine standard forms listed in Table 1; Conversely,
each of the nine standard forms gives a true and closed family. Nine categories are not
paired.
[ Verified ]
The meaning of preservation: When n ≥4, the complement of each four missing and
closed family is exactly one of the nine standard forms in Table 1. All nine classes are
closed and do not intersect with each other, giving a complete classification/easily
misunderstood as: reading the list of nine classes as only valid for n=4, or assuming
that classes can overlap and count.
Proof: According to Lemma 3.1, the element size in K does not exceed three. If K
contains a ternary set, Lemma 3.2 gives the ninth class. If K does not contain a ternary
set, Lemma 3.3 gives classes I to VIII. Therefore, all nine categories are exhausted to
the fullest extent possible. Let’s use Lemma 2.2 to verify that all nine categories are
indeed closed.
Type I: Missing sets are all single points and cannot be written as a union of two subsets
12
within H. Categories II to VII: Each missing binary set P contains at least one missing
single point s. If A, B ∈H and A, B ⊆P satisfy A ∪B=P, then P /∈H knows that
both A and B are true subsets of P; And the true subset of P={s, t} only has ∅{s},
{t}, Among them, {s} H (because s is a missing single point), so both A and B do not
contain s, which cannot be equal to P containing s, which is contradictory. Class VIII is
the same, where three missing binary sets are shaped like {s, u} and contain the same
missing single point s. Class IX: Unique missing ternary set M={s, a, b}; Any subset
containing s in M is one of {s}, {s, a}, {s, b}, M, all of which belong to K, so there is no
subset in H that contains s and is contained in M; Two subsets within H cannot cover s
and cannot be equal to M. The missing single point itself cannot be merged from
subsets within H. Therefore, all nine categories are closed. Nine types of pairwise non
intersection are distinguished by the intersection structure of missing single point points,
missing binary sets, and missing single point sets, and whether there is a ternary set.
4.2
Accurate Counting of Nine Categories
Theorem 4.2 (Counting Closed Form for Nine Classes of Four Deficiency Families, L3,
Proven+Measured) states that for n ≥4, the quantities of the nine types of standard
forms on the set of n-variable labels in Table 1 are: Class I C (n, 4); Type 2 3C (n, 3);
The third type is 3 (n-3) C (n, 3); The fourth type C (n, 2) (n −2) (n −3); Class V C
(n, 2) (n −2); The sixth type n (n-1) C (n-2,2); The seventh type n (n-1) (n-2); The
eighth type nC (n-1, 3); The ninth type nC (n-1, 2).
[ Verified ]
The meaning of preservation: The number of the nine types of four deficient standard
forms on the n-element label set each has a binomial closed form, and can be written as
(n) _k/aut by unifying the number of active points and the order of the automorphism
group. It is easy to misunderstand as: treating the number of active points as the total
number n, or omitting duplicate labels caused by internal symmetry within the same
class.
Proof: Counting by class. Type 1: Choose four single points, C(n,4). Type 2: Choose
three single points C (n, 3) and then select one of their three binary subsets as the
missing binary set, for a total of 3C (n, 3). Type 3: Choose three single points C (n, 3)
and combine one of them with an outlier to form a missing binary set. There are three
(n −3) types, totaling three (n −3) C (n, 3).
Type 4: First select two missing single points S={a, b}, C (n, 2); After fixing S, the
missing binary set can only take the form of {a, c} and {b, d}, where c and d are
mutually different elements outside S and c̸ = d. They are uniquely determined by the
roles of a and b, so there are (n −2) (n −3) types, totaling C (n, 2) (n −2) (n −3).
Type 5: After fixing S, there are n −2 common elements c outside of S, with a total of
C (n, 2) (n −2). Category 6: After fixing S, select two common elements within S, and
then choose two disordered pairs of C (n-2,2) with two different S elements, for a total
of 2C (n, 2) C (n-2,2)=n (n-1) C (n-2,2).
Type 7: After fixing S, a missing binary set must be S itself, and another set must
select an element and an outlier from S: 2 (n −2) types, totaling C (n, 2) · 2 (n −2)=n
(n −1) (n −2). Category 8: Select missing single point s, n types; Select three leaves
from the remaining n-1 elements, C (n-1, 3) species, for a total of nC (n-1, 3). Category
9: Choose s, n types; Select two leaves from the remaining n-1 elements, C (n-1, 2)
species, totaling nC (n-1, 2). The theorem is proven.
Reading 4.1 (Four Deficiency Family Full Count and Nine Category Count): The main
13
script checks and closes the conditions for all four deficiency candidates with n=4, 5,
and 6 one by one. The total number of valid families is 101, 355, and 915, respectively;
The nine types of counts are consistent with the formula in Theorem 4.2 item by item,
and the independent script generates the same set of counts directly from the nine types
of standard forms.
Measurement
The meaning of preservation: The full enumeration of n=4, 5, and 6 yields a total of
101, 355, and 915 valid families, and the counting by class is consistent with the formula
in Theorem 4.2 item by item/easily misinterpreted as: using finite enumeration readings
as alternative proofs for classification theorems, or using 101 as the total number for all
n.
4.3
Nine types of join irreducible elements
To prove the closed form of j (H), first list the join irreducible elements for each class.
Following the letters in Table 1, C (S, 2) is designated as the binary subset family.
(I) S={a, b, c, d} are four missing single points. J (H) is a single point (n −4) without
elements in S and all binary sets intersecting with S (C (n, 2) −C (n −4,2)=4n-10).
The former and the latter are both join irreducible elements: any binary set intersecting
with S contains a missing single point, and its true subset can only be an empty set or
another endpoint single point, which cannot be merged; Any other set in H that does
not intersect with S is merged by a single point, and if it intersects with S and has a
size of at least three, it is merged by a binary set containing that S point. Therefore, j=
5n-14.
(II) S={a, b, c} are three missing single points, and the missing binary set P={a, b} ⊂
S. J (H) is a binary set consisting of a single point (n −3) without S and all binary sets
intersecting with S except for P (3n −6 −1=3n −7). These binary sets all contain
missing single points, so join −is irreducible; Any other set in H can be merged with an
external single point based on its interaction with S. Therefore, j=(n-3)+(3n-7)=4n-10.
(III) S={a, b, c} are three missing single points, and the missing binary set P={a, d}
intersects with S. J (H) is also a single point without S (n-3) and all binary sets
intersecting with S except P (3n-7), for the same reason as (II); When the size of any
H-set containing a and d is at least three, a binary set composed of a and another S
point, as well as an external single point, can be used to merge. Therefore, j=4n-10.
(IV) S={a, b} are two missing single points, and the missing binary sets are {a, c}, {b,
d}, where c̸ = d are all elements outside of S. J (H) is a binary set consisting of a single
point (n −2) without S and all binary sets intersecting with S except for {a, c}, {b, d}
(2n −3 −2=2n −5). These binary sets all contain the missing single point a or b, so
join −is irreducible; Other H-sets can be merged with external single points from these
binary sets. Therefore, j=3n-7.
( ’V’ )S={a,b}, The missing binary sets are {a, c}, {b, c}. J (H) is still a single point
without S (n −2) and all binary sets intersecting with S except for these two (2n −5).
Note that the ternary set {a, b, c} does not belong to J (H) because it is equal to {a, b}
∪{c}, and {a, b} and {c} are both in H. Therefore, j=3n-7.
( ’VI’ )S={a,b}, The missing binary sets are {a, c}, {a, d}, where c and d are distinct
elements outside of S. Except for the single point without S (n −2) and all binary sets
intersecting with S except for these two (2n −5), the ternary set T={a, c, d} is also a
join −irreducible element: the true subset of T containing a only has {a}, {a, c}, {a,
d}, all of which belong to K; the subset of H without a can only be {c, d} or its subsets,
14
and cannot be merged into a. Therefore, j=(n −2)+(2n −5)+1=3n-6.
( ’VII’ )S={a,b}, The missing binary sets are {a, b} and {a, c}. Except for the single
points without S (n −2) and all binary sets intersecting with S except for these two (2n
−5), the ternary set T={a, b, c} is also a join −irreducible element: the true subsets
of T containing a only belong to K, with {a}, {a, b}, {a, c}. Therefore, j=3n-6.
(VIII) Missing single point {s}, missing binary sets {s, a}, {s, b}, {s, c}. J (H) is: n-1
single points without s; There are n-4 binary sets with shapes such as {s, u} and u is
not in {a, b, c}; And a ternary set C (3,2) consisting of s and two leaves=3. The final
set of these three elements is a join irreducible element, because the true subset
containing s is a {s} or {s, a} type binary set, both of which are K; subsets without s
cannot be merged with s. Larger sets can be merged with the above elements.
Therefore, j=(n-1)+(n-4)+3=2n −2.
(IX) Missing single point {s}, missing binary sets {s, a}, {s, b}, missing ternary sets {s,
a, b}. J (H) is: n-1 single points without s; There are n-3 binary sets with the shape {s,
u} and u not in {a, b}. Any H-set containing s belongs to K if it contains {s, a, b}; if it
contains an external element u, it can be written as the union of {s, u} and several
single points. Therefore, j=(n-1)+(n-3)=2n −4.
Theorem 4.3 (Joint Irreducible Elements of Nine Types of Four Deficiency Families, L3,
Proven+Measured) For n ≥4, the joint irreducible elements of the nine types of four
deficiency families in Table 1 are as follows: I: 5n-14; II: 4n−10; III: 4n−10; IV: 3n−7;
V: 3n−7; VI: 3n−6; VII: 3n−6; VIII: 2n−2; IX: 2n−4.
[ Verified ]
The meaning of preservation: The join irreducible elements of the nine types of four
deficient families are 5n-14, 4n-10 (two types), 3n-7 (two types), 3n-6 (two types), 2n −
2, 2n −4. It is easy to misunderstand as mistaking pairs of classes with the same j
value for the same class or missing the lowest value of 2n −4 in class IX.
Proof: The above nine paragraphs provide a complete list of J (H) by category and
explain that each listed element is a join irreducible element, and that any H element
outside the list can be merged from the list. Therefore, the list is indeed J (H).
Counting item by item yields the nine closed forms in Table 3.
Reading 4.2 (full verification of nine types of j-values): The main script directly
determines the join irreducible element for each valid tetrad family with n=4, 5, and 6
according to the definition, and obtains that the j-value set for each class is a single
point, which is equal to the formula in Theorem 4.3; The independent script is
recalculated based on the criterion of the unique maximum true subset, and the results
are the same.
Table 2: Counting Formulas for the Nine Four-Deficient Classes and Values at n = 4, 5, 6
Class
Counting formula
n = 4
n = 5
n = 6
I
 n
4

1
5
15
II
3
 n
3

12
30
60
III
3(n −3)
 n
3

12
60
180
IV
 n
2

(n −2)(n −3)
12
60
180
V
 n
2

(n −2)
12
30
60
VI
n(n −1)
 n−2
2

12
60
180
VII
n(n −1)(n −2)
24
60
120
VIII
n
 n−1
3

4
20
60
IX
n
 n−1
2

12
30
60
15
Measurement
The meaning of saving: n=4, 5, 6 determine join irreducible elements by definition for
each family, and the set of j values for each class is a single point that is consistent with
the formula in Theorem 4.3. Independent script recalculation is the same/easily misread
as: using the reading of a single point j value as a proof of all n, or ignoring the cross
check between the definition determination and the criterion for the unique maximal
true subset.
Table 3: Join-Irreducible Counts for the Nine Four-Deficient Classes at n = 4, 5, 6
Class
Formula for j(H)
n = 4
n = 5
n = 6
I
5n −14
6
11
16
II
4n −10
6
10
14
III
4n −10
6
10
14
IV
3n −7
5
8
11
V
3n −7
5
8
11
VI
3n −6
6
9
12
VII
3n −6
6
9
12
VIII
2n −2
6
8
10
IX
2n −4
4
6
8
Table 4: Four-Deficient Families, Budget Layers, and j-Distribution Readings
n
Total
four-deficient
Budget
Within budget
Max j within
budget
j-distribution
4
101
4
12
4
4:12; 5:24; 6:65
5
355
6
30
6
6:30; 8:110; 9:120; 10:90; 11:5
6
915
8
60
8
8:60; 10:60; 11:240; 12:300; 14:240;
16:15
4.4
General Extreme Values of Budget 2n −4
Theorem 4.4 (Classification of Extremes and Equals for Budget 2n −4, L4, Proven+
Measured): Let n ≥4 and H be a true closed family on X, j(H)≤2n−4. Then | H | ≤2
^ n −4. The equal sign holds if and only if | K |=4 and K is the standard form of Class
IX; The number of such families is nC (n −1,2)=n (n −1) (n −2)/2, and their j value
is exactly 2n −4.
[ Verified ]
The meaning of preservation: When n ≥4, if j ≤2n −4, then | H | ≤2 ^ n −4; If and
only if the complement is of class IX, with a quantity of n (n-1) (n-2)/2, it can be easily
misinterpreted as mixing the budget 2n −4 with the cardinality 2 ^ n −4 into the
same parameter, or missing the counting factor of the equal sign family.
Proof: If | K | ≥5, then | H | ≤2 ^ n-5<2 ^ n-4, the conclusion is directly valid. If 1 ≤
| K | ≤3, according to Lemma 3.4, j (H) ≥2n −3>2n −4 contradicts the hypothesis,
therefore there is no such object. The remaining | K |=4. According to Theorem 4.1, H
belongs to one of the nine categories; According to Theorem 4.3, among the nine classes
of j values, only the value of 2n −4 in Class IX does not exceed 2n −4, while the
values of the other eight classes are strictly greater than 2n −4 (when n ≥4: Classes
IV and V have 3n-7 ≥5>4, Class VIII has 2n −2>2n −4, and the rest are even
greater). Therefore, j (H) ≤2n −4 forces K to be of class IX.
16
The C=2 ^ n −4 of the IX family reaches the upper bound; The quantity is nC (n −1,
2) according to Theorem 4.2. Conversely, if we take the ninth class, j=2n −4 and | H
|=2 ^ n −4, all conditions must be met. Equal sign classification and quantity
verification.
This theorem completely closes the intermediate lattice of budget 2n −4: in a truly
closed family, to generate the largest possible family using at most 2n −4 join −
irreducible elements, the maximum value is not 2 ^ n −3 or 2 ^ n −2, but 2 ^ n −4;
The only structure that achieves it is the ninth category of "a missing single point plus
two common binary sets plus one ternary set".
4.5
Budget threshold spectrum for the four missing layers
Theorem 4.5 (Budget threshold spectrum of four missing layers, L2, Proven+Measured)
assumes n ≥5. In the four deficient true and closed families, j (H) ≤2n −3 if and only
if H belongs to class IX, with a quantity of nC (n −1,2). If n is greater than or equal to
6, then j (H) ≤2n −2 if and only if H is of class VIII or IX, and the quantity is nC (n
−1,2)+nC (n −1,3)=n 2 (n −1) (n −2)/6.
[ Verified ]
The meaning of preservation: when n ≥5, j ≤2n −3 in the four deficiency family is
only applicable if it belongs to Class IX; When n ≥6, j ≤2n −2 if and only if it
belongs to class VIII or IX, and provides a cumulative count/easily misinterpreted as:
treating the threshold condition as solely dependent on the size of the missing set, or
applying the boundary conclusions of n=5 and n=6 to each other.
Proof: According to Theorem 4.3, all nine types of j values are not less than 2n −4
when n ≥5. The value of Class IX is 2n −4 ≤2n −3; Class VIII is 2n −2>2n −3;
Classes IV and V are 3n-7 ≥2n −2>2n −3 (when n ≥5, 3n-7 −(2n −2)=n −5 ≥0)
; The rest is bigger. Therefore, j ≤2n −3 only includes Class IX. For n ≥6, 3n-7>2n
−2 (difference n −5>0), therefore, except for Class VIII and Class IX, all other seven
classes are greater than 2n −2; The value of 2n −2 for Class VIII and 2n −4 for Class
IX shall not exceed. The quantity is added by Theorem 4.2: nC(n−1,2)+nC(n−1,3)=
n·(n−1)(n−2)/2+n·(n−1)(n−2)(n−3)/6=n2(n−1)(n−2)/6.
4.6
Strict sorting of nine categories of j values and small-scale
representative elements
The nine closed forms of Theorem 4.3 give a strict ascending chain when n ≥6. Merge
the same values to obtain the following sorting: Class IX has the smallest 2n −4; Class
VIII, 2n −2 times; Classes IV and V are both 3n-7; Classes VI and VII are both 3n-6;
The second and third categories are both 4n-10; Class I 5n-14 is the largest. Verify the
difference item by item: 2n −2 −(2n −4)=2; 3n−7−(2n−2)=n−5>0; 3n−6−(3n−7)
=1; 4n−10−(3n−6)=n−4>0; 5n−14−(4n−10)=n−4>0. Therefore, for n ≥6 and
budget layer j ≤2n −2, the first two classes are precisely truncated, while budget layer
j ≤2n −3 only intercepts the smallest class.
Inference 4.6 (Strict sorting of j values in four deficient layers, L1, Proven) When n ≥6,
the join irreducible elements of nine classes of four deficient and closed families satisfy 2
n−4<2n−2<3n−7<3n−6<4n−10<5n−14, Among them, equal values appear in pairs:
3n-7 for Class IV and V, 3n-6 for Class VI and VII, and 4n-10 for Class II and III.
[ Verified ]
The meaning of saving: When n ≥6, nine classes of j values form a strictly ascending
17
chain of 2n −4<2n −2<3n −7<3n −6<4n −10<5n −14. Only specified class pairs
take the same value/easily misread as: treating non strictly equal pairs as all classes can
be merged, or assuming that sorting also holds for n=4.
Proof: By directly comparing the ninth equation of Theorem 4.3 and substituting the
difference between n ≥6, the strict chain mentioned above can be verified item by item.
The first category takes 5n-14, and the other eight categories fall on the first five values
in sequence.
Table 5: Representative Missing Sets, j-Values, and Counts for the Nine Classes at n = 4
Class Representative K on X = {1, 2, 3, 4} (with j)
Count
I
{1}, {2}, {3}, {4} (j = 6)
1
II
{1}, {2}, {3}, {1, 2} (j = 6)
12
III
{1}, {2}, {3}, {1, 4} (j = 6)
12
IV
{1}, {2}, {1, 3}, {2, 4} (j = 5)
12
V
{1}, {2}, {1, 3}, {2, 3} (j = 5)
12
VI
{1}, {2}, {1, 3}, {1, 4} (j = 6)
12
VII
{1}, {2}, {1, 2}, {1, 3} (j = 6)
24
VIII
{1}, {1, 2}, {1, 3}, {1, 4} (j = 6)
4
IX
{1}, {1, 2}, {1, 3}, {1, 2, 3} (j = 4)
12
4.7
Total verification of nine types of formulas
Evaluate the counting formula in Table 2 class by class at n=4 and add them together
to obtain 1+12+12+12+12+24+4+12=101, which is consistent with the total count of
the four missing full counts for n=4 in the main script. At n=5, the formula value is 5+
30+60+60+30+60+60+20+30=355; At n=6, the formula value is 15+60+180+180+
60+180+120+60+60=915. The sum of the three groups is equal word for word to the
total field of n=4, 5, and 6 in readings_main.json.
The distribution of j values can also be calculated from Table 3. When n=4, the class
with j=6 is taken as Class I, II, III, VI, VII, and VIII, and the total number is 1+12+
12+24+4=65; Take the class with j=5 as class IV and V, with a quantity of 12+12=24;
Take the class with j=4 as Class IX, with a quantity of 12. The sum of the three groups
is 65+24+12=101, which is completely consistent with the 4:12, 5:24, and 6:65 values
given in the by_j field of the main script. The by_j fields for n=5 and n=6 can be
summarized and reviewed by category in Table 3.
4.8
Extreme Value Comparison of Adjacent Budget Layers
By combining Theorem 4.4 with low vacancy level classification, the maximum truly
closed families of three adjacent lattices with budgets of 2n −4, 2n −3, and 2n −2
can be sorted out at once. When the budget is 2n −2, the family with a single missing
point {s} satisfies j=2n −2 and | H |=2 ^ n −1, which is obviously the maximum;
When the budget is 2n −3, the single point plus point containing binary set type K=
{s}, {s, a} satisfies j=2n −3 and | H |=2 ^ n −2, reaching the possible maximum
value of a true closed family in the absence of two sets; When the budget is 2n −4,
according to Theorem 4.4, the maximum value is 2 ^ n −4, which is reached by Class
IX. The maximum values of the three lattices are continuously 2 ^ n-1, 2 ^ n-2, and 2 ^
n-4, with the absence of the 2 ^ n-3 field. The reason for this is that the minimum j
values for the four and three sets are 2n −4 and 2n −3, respectively, while families
18
without two sets can reach 2 ^ n-2.
Theorem 4.7 (Classification of Extremes and Equals for Budget 2n −3, L3, Proven+
Measured): Let n ≥4, H be a true and closed family, and j (H) ≤2n −3. Then | H | ≤
2 ^ n −2. The equal sign holds if and only if K={s}, {s, a} and s̸ = a; The number of
such families is n (n-1), and their j value is equal to 2n −3.
[ Verified ]
The meaning of preservation: When n ≥4, if j ≤2n −3, then | H | ≤2 ^ n −2; If and
only if the complement is {s}, {s, a} (s̸ = a), and the quantity is n (n-1), its j=2n −3/
can be easily misinterpreted as: treating the family of equal signs as the fourth missing
class IX, or miscalculating the quantity as C (n, 2).
Proof: If | K | ≥5, then | H | ≤2 ^ n-5<2 ^ n-2. If | K |=4, according to Theorem 4.1
and 4.3, | H |=2 ^ n-4<2 ^ n-2 for all tetravalent families; They may satisfy j ≤2n −3
(for example, j=5=2n −3 for classes IV and V when n=4, or j=2n −4 for class IX
when n ≥5), but the size does not reach the upper bound. If | K |=3, according to
Lemma 3.5, the j values 4n-9, 3n-6, and 2n −3 are all not less than 2n −3 (where the
last term is equal), and the size | H |=2 ^ n −3<2 ^ n −2. If | K |=2, according to
Lemma 3.4, two single point types j=3n-5>2n −3 (n ≥4 time difference n −2>0),
single point plus point binary type j=2n −3 and size | H |=2 ^ n −2, quantity n (n −
1). If | K |=1, according to Lemma 3.4, j=2n−2>2n−3, Not meeting the budget.
|When K |=0, H=2 ^ X is not a true and closed family, which has been excluded.
Therefore, the upper bound holds, and the equal sign is only reached by a single point
plus a binary form containing points, with a quantity of n (n-1).
Table 6: Maximum True Closed Families and Equality Cases across Three Adjacent Budget
Layers
Budget
Maximum |H|
Equality case
Number of families
2n −4
2n −4
Class IX: K = {s}, {s, a}, {s, b}, {s, a, b}
n
 n−1
2

2n −3
2n −2
K = {s}, {s, a} with s̸ = a
n(n −1)
2n −2
2n −1
K = {s}
n
The three rows in Table 6 are directly derived from the lemmas and theorems in this
article. Distinguishing it from a complete power set with a complement size of 0 is the
complete upper end spectrum under the true and closed family caliber: if a complete
power set is allowed, j (2 ^ X)=n will occupy all budget layers by 2 ^ n, rendering the
extremum problem meaningless; Therefore, ’true non closure’ is a necessary prerequisite
for using all budget conclusions in this article.
Inference 4.8 (Extreme value of budget 2n −2, L1, Proven): Let n ≥4, H be a true
closed family, and j (H) ≤2n −2. Then | H | ≤2 ^ n-1. The equal sign holds if and
only if K={s} is a single missing point; The number of such families is n, and their j
value is equal to 2n −2.
[ Verified ]
The meaning of preservation: When n ≥4, if j ≤2n −2, then | H | ≤2 ^ n −1; If and
only if the complement is a single point {s} with a quantity of n, j=2n −2/, it can be
easily misinterpreted as: misinterpreting the single missing equal sign family as
containing duplicate labels, or writing the upper bound of | H | as 2 ^ n.
Proof: True closed families have | K | ≥1. If | K |=1, according to Lemma 3.4, K can
only be a single point {s}, j=2n −2, and | H |=2 ^ n −1, quantity n. If | K | ≥2, then
| H | ≤2 ^ n −2<2 ^ n −1, and even if j meets the budget, it cannot reach the upper
bound. Therefore, the maximum value is 2 ^ n −1, and the equal sign is only obtained
19
at a single missing point.
4.9
Direct interface for generating meta group counts
The four deficiency classification and j-value closed form can also be directly converted
into generating element group counts. Let H have C elements and j join irreducible
elements. How many ordered m-tuples (U_1,..., U_m) ∈H ^ m such that the union
closure of U_1,..., U_m is exactly H. According to Lemma 2.1, this is equivalent to a
tuple containing all j join −irreducible elements.
Lemma 4.2 (Generate Element Count, L2, Proved) states that H has C elements and j
join irreducible elements. The number of ordered m-tuples that generate H is T (C, j,
m)=sum_ {i=0} ^ {j} (-1) ^ i C (j, i) (C-i) ^ m. This number only depends on C, j,
and m.
[ Verified ]
The meaning of saving: A closed family with C elements and j join irreducible elements,
whose ordered m elements generate groups of P (-1) ^ i C (j, i) (C-i) ^ m, relying only
on C, j, m/can be easily misunderstood as: directly writing the number of generated
groups as C ^ m, ignoring the exclusion of all elements that are not covered.
Proof: A tuple generates H if and only if each join irreducible element appears at least
once in the tuple. Sufficiency arises from Lemma 2.1: After all elements in J (H)
appear, their arbitrary union can be formed by combining tuple elements, so the union
contains H. Necessity: If a join irreducible element U does not appear in the tuple, then
each element in the tuple is a true subset of U or incomparable to U; The elements that
can be contained in U in a union closure all come from the true subsets of U, and the
finite number of true subsets cannot be equal to U (otherwise, the union is divided into
two parts, and by joint irreducibility, one part of the union is already equal to U,
leading to a contradiction where a single term is equal to U). Therefore, when at least
one join irreducible element is missing, U cannot be generated. To count ordered m
tuples containing all j specified elements, use the complement: subtract the missing
specified element from all C ^ m tuples to obtain the above equation.
For example, for class IX with n=4, C=16−4=12, j=4. Taking m=4, the formula gives
12 ^ 4 −4 · 11 ^ 4+6 · 10 ^ 4 −4 · 9 ^ 4+8 ^ 4=20736 −58564+60000 −26244+
4096=24; This is exactly the total number of permutations where each of the four join
irreducible elements appears once. This interface explains that the nine class counting
and j-value closed form in this article not only solves the problem of structural
classification, but also provides the accurate number of generated element groups for
the near top family under a fixed number of columns.
Table 7: Generating Tuples T(12, 4, m) for Class IX at n = 4
m
4
5
6
9
T(12, 4, m)
24
1200
36120
312525360
The values in Table 7 are directly calculated on integers using the inclusion exclusion
formula; M=4 rows and 4 permutations! =24 matches. When m increases, the tuple can
reuse any element in H. The first term of the inclusion exclusion formula is C ^ m=12 ^
m, and the subsequent terms are lower order powers of C-i. The value remains a
positive integer and rapidly increases; This table is only used for formula verification
and is not intended as an asymptotic conclusion.
20
5
The tangential stability and general position collapse of the
equal sign covering 5
This chapter fixes d ≥3, s ≥d, d ≤h ≤s, k=ceil (s/h), and uses the cluster
configuration P_C of Lemma 2.4 and 2.5 with spherical surfaces S1,..., Sk. To simplify
the notation, the upgraded point set is still denoted as P.
5.1
Quantitative determinant stability radius is equal to tangential
disturbance
The continuity proof of Theorems 5.1 and 5.2 can be expressed as an explicit
determinant stability radius. Let q_1,..., q_2 be points in the bottom space R ^ {d-1},
and the rows of the raised homogeneous matrix are denoted as R_i=(1, q_i, C −| |
q_i | | 2), with an order of d+1. For each d+1 element subset I, denoted as ∆_i=det
(R_i: i ∈I).
Lemma 5.1 (Quantitative determinant stable radius, L2, Proved): Let min_ {| I |=d+
1} | ∆_i |=∆>0, and the absolute coordinates of all base space points do not exceed
M. Replace each q_i with q_i+e_i, and | e_i | _ ∞≤η ≤1. There exists a constant
∧that only depends on d, M, s and point coordinates, such that when η<∆/(2 ∧), the
determinant of all d+1 subsets remains non-zero.
[ Verified ]
The meaning of saving: When the minimum absolute value of the augmented
determinant ∆>0, the base space coordinates are bounded M, and the perturbation
amplitude η<∆/(2 ∧), the determinant of all d+1 subsets is still non-zero/easily
misread as: treating the quantitative radius as independent of the point set scale, or
ignoring the dependence of the constant ∧on d, M, and s.
Prove that the third component of the coordinate transformation satisfies | (C −| | q+e
| | 2) - (C −| | q | | 2) | ≤2 | | q | | _2 | | e | | _2+| | e | | _2 2 ≤(2M √(d-1)+√(d-1)
) η. Therefore, the infinite norm variation of each row R_i does not exceed β η, where
β=1+√(d-1) (2M+1). Expand the determinant into the sum of d+1 d-order residues
in the first row; Performing multiple linear expansions on each row one by one, the
variation of any d+1-order determinant can be written as the sum of a finite number of
determinants with "several rows taking the original row and several rows taking the
perturbed row". The absolute value of each such determinant shall not exceed the
product of (d+1) ^ {(d+1)/2} multiplied by the sum of the corresponding row’s infinite
norms; These products have upper bounds independent of η within the immediate
vicinity of η ≤1. Sum up these upper bounds for all subsets and all expansion terms,
denoted as ∧, so that the total change in the determinant does not exceed ∧η. Taking
η<∆/(2 ∧) yields that the absolute value of each determinant is at least ∆/2>0.
Lemma 5.1 provides an explicit bell shaped neighborhood: as long as the perturbation
amplitude is less than the above η, the determinant of all mixed d+1 points does not
degenerate. The tangential movement in Theorem 5.1 satisfies q_i (t) continuity and
q_i (0)=q_i, therefore there exists δ that makes the amplitude less than η; and the
same cluster coplanar determinant is always zero, which does not enter the mixing
condition. The general positional perturbation in Theorem 5.2 can be taken within the
η neighborhood, thus maintaining non degenerate conditions.
Lemma 5.2 (Unique Supported Quantitative Gap, L2, Proved) states that there are a_j
distinct points on the spherical surface of cluster j, and weight w_j is set to a constant
on S2 and strictly lower than that constant on other clusters, with an interval of g>0.
21
For each point p within the cluster, let M be the unique maximum linear functional at
that point in the cluster lifting plane, and the difference between the maximum value of
M at other points within the cluster and M (p) is δ M>0; Assuming that the absolute
value of M on the cluster and nearby points does not exceed B. Therefore, as long as
0<η<min (g/(2B), δ _ M/(2B)), the weight w=w_j+η M remains positive for each
coordinate and is uniquely maximized at p among all points.
[ Verified ]
The meaning of preservation: Under the joint control of the unique support weight, the
maximum linear functional gap within the cluster, and the outer cluster spacing, small
perturbations maintain the uniqueness of the support weight at each point while keeping
the coverage number unchanged/easily misinterpreted as: ignoring the δ M condition of
intra cluster uniqueness as long as g>0, or reading local stability as globally unique.
Proof: For any point q̸ = p within a cluster, w · q −w · p=η (M (q) −M (p)) ≤- η δ
M<0, therefore p is uniquely maximum within the cluster. For points r in other
clusters, w_j · r ≤w_j · p −g; And | η (M (r) - M (p)) | ≤2 η B<g, therefore w · r<w
· p. The positivity is ensured by the fact that each coordinate of w_j is strictly positive
and η B is sufficiently small. When the moving point continuously changes on the
sphere, M can be selected continuously with the point, and δ _ M and g are continuous
with the position, so there is a positive lower bound, which is only supported within a
sufficiently small tangential disturbance.
Theorem 5.1 (Equal sign preservation of tangential perturbation, L3, Proven+
Measured): Let P be the clustered configuration of Lemma 2.4 and 2.5, with cluster
spheres S1,..., SK, and maximum cluster size h. Let Q (t) be obtained by continuously
moving each point along its corresponding sphere S2j, Q(0)=P, And during the
movement, the same cluster points remain distinct from each other. If δ>0 exists, then
for any | t |<δ: firstly, h(Q(t))=h; Second, Par(Q(t))=Supp(Q(t))=Q(t), And each
point is uniquely supported by a certain positive weight; Third, cov_sup(Q(t))=
cov_sgn(Q(t))=k.
[ Verified ]
The meaning of preservation: When a clustered configuration undergoes continuous
tangential perturbations along its spherical surface and the same cluster points remain
different from each other, there exists δ>0 to maintain the capacity h within | t |<δ,
and each point has a unique positive support and coverage number ceil (s/h). This can
be easily misinterpreted as: treating tangential perturbations as not affecting the
determinant sign, or assuming that δ depends only on h and not on the specific point
coordinates and cluster structure.
Proof: Firstly, the cluster sphere remains unchanged, so all lifting points of each cluster
still fall within the same affine hyperplane; The maximum cluster still gives h coplanar
points, so h (Q (t)) ≥h. On the other hand, all determinants of "mixed d+1 points not
coplanar" and all determinants of "base space d points affine independent" are non-zero
at t=0 (Lemma 2.4); These determinants are continuous with respect to t and have only
a finite number, so there exists δ>0 that makes them non-zero within | t |<δ. So if an
affine hyperplane contains d+1 lifting points, either all of these points come from the
same cluster sphere (in this case, the hyperplane can only be the lifting plane of the
cluster, with a maximum of h points), or it produces a non-zero mixed determinant,
which is contradictory; The bottom space hyperplane corresponds to the vertical
hyperplane in the lifting space, which also contains at most d-1 points due to the
preservation of the d-point affine independence condition. Therefore, h (Q (t)) ≤h,
22
from h (Q (t))=h.
Secondly, for each cluster j, the weight w_j=(2z_j, 1) remains a normal number and is
only determined by the spherical surface. Therefore, the same maximum value is still
taken at all points in the jth cluster and strictly smaller on other clusters. For each
point x ∈Q (t), it is located on the circle of cluster j; The points on a finite number of
mutually different circles are all convex vertices, and they continue to move
continuously over time while maintaining their heterogeneity and convexity. Therefore,
there exists a linear functional M on the cluster lifting plane that is uniquely maximum
at this point. If w=w_j+η M and η>0 is small enough, then each coordinate of w is
positive, and it is uniquely maximized at that point within the cluster, while
maintaining strict spacing from other clusters. Therefore, each point is uniquely
supported by the positive weight, Supp(Q(t))=Q(t), Thus Par (Q (t))=Q (t).
Thirdly, the k positive weights w_1,..., w_k cover all points, so cov_stup (Q (t)) ≤k;
Furthermore, h (Q (t))=h and Lemma 2.3, cov_sup(Q(t))≥ceil(s/h)=k, So cov_stup
(Q (t))=k. The positive coverage number is sandwiched between k and cov_stup, which
is also equal to k.
5.2
General position disturbance reduces capacity to d
Theorem 5.2 (Capacity collapse of general position perturbation, L3, Proven+
Measured): Let P be a clustered configuration of Lemma 2.4 and 2.5 with h>d. For any
ϵ>0, there exists Q ⊂R ^ {d-1} that satisfies the Euclidean distance from each point to
the corresponding point to be less than ϵ, such that: firstly, h(Q_C)=d; Second,
Par(Q_C)=Supp(Q_C)=Q_C, And each point is uniquely supported by positive
authority; Third, cov_sup(Q_C)≥ceil(s/d), cov_sgn(Q_C)≥ceil(s/d).
[ Verified ]
The meaning of preservation: For cluster configurations with h>d, there exists a general
positional disturbance Q with a distance less than ϵ for any ϵ>0, which reduces the
capacity to d, Par=Supp=Q_C, and each point is uniquely supported and the coverage
number increases to ceil (s/d). It is easy to misunderstand as: treating the general
positional disturbance as a continuous maintenance of capacity h, or assuming that the
coverage number will decrease synchronously with the decrease of capacity; The
decrease in capacity leads to a maximum coverage of fewer points per weight, resulting
in an increase in coverage.
Proof: According to Lemma 2.5, every point in P is strictly supported by a positive
weight, and the difference in value between this weight and other points is positive. For
a finite number of points, these strict inequalities hold true within a sufficiently small
neighborhood of positions; Therefore, there exists ϵ 0>0, which means that as long as
the distance between the corresponding points of Q and P is less than ϵ 0, there is still
Par (Q_C)=Supp (Q_C)=Q_C, and each point is uniquely supported by positive
weights. Take ϵ _1=min (ϵ, ϵ _0).
Within the ϵ _1 neighborhood, consider the coplanar determinants corresponding to all
d+1 subsets. Each determinant is a non-zero polynomial with point coordinates, and its
zero set is a closed, nowhere dense algebraic metasurface; The sum of a finite number of
such zero sets still has nowhere dense, so its complement is open dense dense. Take Q
as belonging to the complement set and simultaneously make d points affine
independent (this is also the open density condition). So there are no d+1 coplanar
points in Q_C, so h (Q_C) ≤d; If any d affine independent points uniquely determine
an affine hyperplane, then h (Q_C) ≥d, then h (Q_C)=d. Finally, based on Lemma
23
2.3, cov_sup(Q_C)≥ceil(s/d); Positive weight coverage is a subclass, and there is also
cov_Sgn (Q_C) ≥ceil (s/d).
Comparison between Theorem 5.1 and Theorem 5.2: The tangential disturbance along
the cluster sphere maintains the maximum capacity h, which is equal to the coverage
k=ceil (s/h); And the general position disturbance breaks all spherical relationships,
compresses the capacity to d, and pushes the coverage lower bound to ceil (s/d). When
h>d and ceil (s/d)>ceil (s/h), the latter is strictly greater than the original coverage
number, indicating that the coverage equal sign is not an open property in the
environmental space; But it has an open property within each cluster along the
tangential direction of the sphere.
5.3
Rational examples and determinant readings
Take d=3, s=8, h=4, k=2. Take two circles with a radius of 1 in the bottom space R ^
2: the first center (3,3) and the second center (12,12), and the two circles do not
intersect. The points on the parameterized circle are z+((1 −t 2)/(1+t 2), 2t/(1+t 2)).
The initial values for the first cluster are t=0, 1, 2, 3, and the second cluster t=4, 5, 6,
7, with a constant C of 100. In the initial configuration, each cluster has 4 points that
are coplanar, and out of a total of 70 four point subsets, 2 of them are coplanar (exactly
two clusters), without any mixed four point coplanarity.
Tangential perturbation takes the first cluster t=0, 1/2, 2, 3, and the second cluster t=
4, 5, 11/2, 7; All points remain on their original circles, with the center and radius
unchanged. The reading of the exact rational determinant shows that the four points
inside the two clusters are still coplanar (pure cluster coplanar number 2), and the
mixed four point coplanar number is 0; The minimum absolute value of a non-zero four
point determinant is 4104/203125. The intra cluster values of two cluster weights w_1=
(6,6,1) and w_2=(24,24,1) are 117 and 387, respectively, with intervals of 3744/25 and
684/5, indicating that the two weights cover all 8 points; The capacity remains at 4,
with a coverage lower bound of 2 and an upper bound of 2, consistent with Theorem 5.1.
The general position perturbation adds small rational displacements listed in the
general-position perturbation table to each point on the initial configuration. Accurate
reading display: The number of coplanar points in the 70 point concentration is 0, and
the minimum absolute value of the non-zero determinant is 22473662970713/
392496000000000, approximately 5.7258 × 10 ^ (-7); Therefore, the capacity is reduced
to 3, and according to Lemma 2.3, the coverage lower bound is ceil (8/3)=3, which is
consistent with Theorem 5.2.
Tangential-Perturbation Rational-Example Readings (s = 8, h = 4, d = 3)
Compare the following items one by one: "Project, Reading".
The first cluster parameters t: 0, 1/2, 2, 3
The second cluster parameters t: 4, 5, 11/2, 7
Four point coplanarity of pure clusters: 2
Mixed four point coplanar number: 0
Minimum absolute value of non-zero four point determinant: 4104/203125
Value/interval within w_1 cluster: 117/3744/25
Value/interval within w_2 cluster: 387/684/5
Capacity h/coverage: 4/2
The precise rational coordinates of the 8 points of tangential disturbance in the
tangential-perturbation table are shown in the following table. Circle parameterization
24
makes the denominator of the coordinate a multiple of 1+t 2, and both the horizontal
and vertical coordinates are rational numbers; Any four point coplanar discriminant can
be directly expanded using a fourth-order determinant.
Table 8: Exact Rational Coordinates of the Eight Tangential-Perturbation Points
Cluster
Point
Parameter t
x-coordinate
y-coordinate
1
1
0
4
3
1
2
1/2
18/5
19/5
1
3
2
12/5
19/5
1
4
3
11/5
18/5
2
5
4
189/17
212/17
2
6
5
144/13
161/13
2
7
11/2
1383/125
1544/125
2
8
7
276/25
307/25
General-Position Perturbation Rational-Example Readings (initial points
from the tangential-perturbation table)
Point number: Displacement (dx, dy)
1: (0,0)
2: (1/5000,0)
3: (0,1/5000)
4: (1/7000,1/6000)
5: (0,0)
6: (-1/5000,0)
7: (0,-1/7000)
8: (-1/6000,1/8000)
Reading 5.1 (general location example): All 70 four point determinants are non-zero,
and the minimum absolute value is as above; The capacity is 3 and the coverage lower
bound is 3. In tangential examples, the mixed four point determinant is non-zero, while
the pure cluster four point determinant has exactly two zeros; The capacity is 4 and the
coverage is 2. Two sets of scripts are recalculated using different parameter sequences
and rational displacements, and the common invariants are consistent.
Measurement
Meaning of saving: Provide precise determinant readings for two rational instances: 70
four point determinants with non-zero values, capacity 3, and coverage lower bound 3
for general positional instances; The mixed four point determinant of tangential
instances is non-zero, while the pure cluster four point determinant has exactly two
zeros, which can be easily misinterpreted as: treating the non-zero determinant of finite
instances as a general symbolic proof, or ignoring the fact that the pure cluster
determinant is zero is the tangential degenerate channel.
5.4
Arithmetic conditions for covering lower bound jumps
Theorem 5.1 maintains the coverage number k_0=ceil (s/h), while Theorem 5.2 only
provides the lower bound k_1=ceil (s/d) after general position perturbation. When
d<h, k_1 ≥k_0, but strictly greater than is not true for all parameters. Let’s fix d=3
and h=4, and examine the values of s from 5 to 12; This is the simplest combination of
dimensions that can accommodate two different capacities. Table 9 lists the integer
25
values in two columns.
Table 9: Covering Lower Bounds for d = 3 and h = 4: ⌈s/4⌉versus ⌈s/3⌉
s
⌈s/4⌉
⌈s/3⌉
Relationship
5
2
2
Same
6
2
2
Same
7
2
3
Jump transition
8
2
3
Jump transition
9
3
3
Same
10
3
4
Jump transition
11
3
4
Jump transition
12
3
4
Jump transition
Table 9 shows that when s=5, 6, and 9, the two columns are the same. Generally, the
position disturbance only reduces the capacity from 4 to 3, but the lower bound value
does not strictly increase; s=7, 8. At 10, 11, and 12 o’clock, the lower bound strictly
jumps, where s=8 is exactly the example in Tables 5.1 and 5.3. From this, it can be
seen that "capacity decline" and "strict increase in coverage lower bound" are two
different levels of events: the former is determined by the size of h and d, and the latter
also depends on the remainder distribution of s under modulus d and modulus h.
Furthermore, if only the lower bound is required to strictly rise, the condition is that
there exists an integer q such that ceil (s/h)<q ≤ceil (s/d), which is equivalent to ceil
(s/h)<ceil (s/d). This condition only depends on three integers s, d, and h, and is
independent of the specific direction of the disturbance; Theorem 5.2 proves that for any
cluster configuration satisfying h>d, there exists an arbitrarily small general positional
perturbation that reduces the capacity to d, thereby extending the lower bound to k_1.
As for whether the general position disturbance can still strictly increase the coverage
number through other mechanisms when k_1=k_0, further analysis of the integer
coverage duality of the support set is needed. This article lists it as a pending account.
The calculation formula for circle parameterization is as follows for review purposes. For
a circle with a center (a, b) and a radius of 1, the parameter t ∈R gives the point x (t)
=(a+(1 −t 2)/(1+t 2), b+2t/(1+t 2)). Directly expanding (x-a) 2+(y-b) 2=((1-t 2) 2+
4t 2)/(1+t 2) 2=1, so the point is strictly on a circle; When t is a rational number, the
coordinates are rational numbers. After taking C=100, elevate the coordinates to (x (t),
y (t), 100 −x (t) 2 −y (t) 2), still being rational numbers; The coplanar discriminant
for any four points is a fourth-order determinant, and the capacity discriminant for any
five points can be transformed into a non-zero determinant for every four points.
Therefore, the readings in Tables 5.1 and 5.3 can be accurately calculated in the
rational number field without the need for floating-point approximation.
6
Discussion, Literature Localization, and Boundaries
6.1
Three structural relationships
Firstly, the nine class classification completely compresses the combination structure of
the four deficient and closed families into the size distribution and overlapping method
of the complement set K: four single points, three single points plus one binary set, two
26
single points plus two binary sets, one single point plus three common point binary sets,
one single point plus two common point binary sets, and one triple set. Secondly, the
extreme objects with a budget of 2n −4 happen to fall into the ninth category,
indicating that the bottleneck of the intermediate budget is not the first category with
the largest missing set size, but the ninth category with the smallest number of missing
single points and a ternary missing set; The values of j in the third to seventh categories
are concentrated at 3n-7 and 3n-6, but are actually larger. Thirdly, the tangential
stability of the equal sign and the collapse of the general position form a
complementary pair of assertions: the equal sign is open along the tangential direction
of the sphere and has no interior points in the general position direction.
6.2
Literature Localization and Nearest Neighbor Differences
The three nearest neighbor directions of this article are as follows. One is the extremum
and structure of closed families, and Poonen’s research on closed families provides a
background for the counting and generation problems of finite closed families; The
difference in this article lies in the equal sign classification of the complete nine types of
standard forms with a complement size of four and a budget of 2n −4, rather than just
a single bound or estimate. The second is the extension family and generator in formal
concept analysis. Ganter and Wille’s system elaborates on the closed structure of
extension families; This article directly binds the intersection structure of join
irreducible element count and complement set, obtaining nine types of j-value closed
forms and four missing layer threshold spectra. The third is the support function and
hyperplane capacity in discrete geometry. Matou š ek, Ziegler, and others have provided
basic tools for convex set support and hyperplane truncation; The difference in this
article lies in the combination of parabolic lifting with tangential and lateral
perturbations of the sphere, providing the maintainable direction and collapse direction
of the coverage equal sign.
External hard benchmarks refer to the definitions and tools in standard textbooks and
public papers, as well as the definition of closed families and joint irreducible elements
in Birkhoff’s lattice theory and Poonen’s paper; The formal background extension
family can be found in Ganter and Wille; Affine hyperplanes, paraboloids, and support
functions can be found in Rockafellar, Ziegler, and Matou š ek; See Stanley for the
combination counting symbol. The eight theorems in this article are all new closed form
or categorical statements, and their proofs do not rely on unstated lemmas; The limited
reading is only used to verify the total enumeration of n=4, 5, and 6 with a set of
rational coordinate instances.
6.3
Boundaries and unresolved issues
The unresolved or only partially resolved issues in this article are as follows. Firstly, the
closed form and second-order coefficients of the threshold kernel constant C {k, s} for k
≥4 have not yet been provided; The numerical integral of the four-dimensional
principal constant is approximately 1.1719536193447294453, which has not yet been
converted into an elementary constant. Secondly, there is no general classification for
closed families with a complement size of five or more; The four missing nine categories
and budget of 2n −4 in this article have been closed, but the complete extremum of | K
| ≥5 still requires new size compression and cross structure lemmas. Thirdly, Theorems
5.1 and 5.2 provide sufficient preservation conditions along the tangent of the cluster
27
sphere and the existence of collapse at general positions, but the necessary and
sufficient stable radius in the sense of supporting polyhedra has not yet been
characterized. Fourthly, when h>d and ceil (s/d)=ceil (s/h), whether the general
position perturbation still strictly increases the coverage number needs to be discussed
according to the arithmetic relationship between s, d, and h in different situations. The
above are all listed as outstanding accounts, and the restart conditions are: sphere
coordinate integration simplification with k=4, enumeration and structural lemma with
complement size of five, mesh classification supporting polyhedra, and integer
programming duality of coverage numbers.
6.4
Recheckability Explanation
All limited readings in this article can be rerun by two scripts that rely solely on the
Python standard library. The main script verify_main.by enumerates all four missing
candidates for n=4, 5, and 6 (first excluding candidates with a size of at least four
based on the missing set’s ternary subset count, and then directly determining and
closing them based on the complement set criterion), uses exhaustive decomposition to
determine joint irreducible elements, and uses the fourth-order determinant of a Section
to expand and compute geometric instances. The independent script verifiy_inde
pendent. py directly generates candidates according to the nine standard forms in Table
1, uses the unique maximal true subset to determine the join irreducible elements, and
uses Bareiss elimination to calculate geometric instances; The geometric part uses
different parameter sequences and rational displacements. After the two scripts output
JSON, they are compared item by item by cross_check. py, and a total of 68 items are
read as consistent, with no failed items. The specific list, hash, reading table, and
itemized list of 68 items can be found in Appendix A, B, C, and F.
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
Question 1. Question 1: Is there a limited complete list of standard forms for the four
deficient and closed families. Question 2: The exact quantity of each class in the list on
the set of n-ary labels. Question 3: The closed form of the join irreducible element j (H)
for each class. Question 4: In all true and closed families, when the generated meta
budget satisfies j (H) ≤2n −4, the maximum value of | H | and the classification of
equal sign objects. Question 5: The threshold spectrum of j values within the four
missing layers and the corresponding types of thresholds. Question 6: For cluster
28
configurations with high-dimensional positive weight coverage, does the tangential small
perturbation along the cluster sphere maintain equal capacity and coverage. Question 7:
Does a small disturbance at a general location reduce the capacity from h to d and push
the coverage lower bound to ceil (s/d). These seven problems share two finite
combination tools: one is the complement criterion, which is that H pairs are closed if
and only if each missing set cannot be written as a union of two subsets within H; The
second is parabolic elevation, which transforms the points in R ^ {d-1} into points in R
^ d, so that the hyperplane truncation corresponds to the truncation of the sphere and
hyperplane. The former transforms the closure condition into a local constraint on K,
while the latter transforms the positive weight support set into a hyperplane capacity.
Both do not rely on floating-point operations, and all readings can be checked on
integers and rational numbers.; [Program]; Background of the problem and seven
questions; The meaning of preservation: Classify the complete standard forms of the
four deficient and closed families, count them class by class, join irreducible elements,
budget 2n −4 extremum, threshold spectrum, and high-dimensional coverage stability
into seven decidable problems/easily misinterpreted as: treating the problem list as a
proven conclusion, or directly extrapolating the answer to one of the problems to the
rest of the problems.
Lemma 2.1. Lemma 2.1 (join irreducible element generates H, L1, Proved) Every U ∈
H is a union of a finite number of elements in J (H); Therefore, any generated set of H
contains at least j (H) different elements, and J (H) itself is the smallest generated set.;
[ Verified ]; Closed family, complement, and join irreducible elements; The meaning of
preservation: Each element in a closed family is a finite union of its join irreducible
elements, so the minimum union generating set is precisely J (H) itself/easily
misinterpreted as: reading "minimum" as the number of generating elements can be less
than j (H), or treating non irreducible elements as necessary generating elements.
Lemma 2.2. Lemma 2.2 (complement criterion, L1, Proven) H is closed if and only if
for every M ∈K, there is no A, B ∈H satisfies A ⊆M, B ⊆M, and A ∪B=M.
Equivalently, for every M ∈K and any A, B ⊆M and A ∪B=M, at least one of A and
B belongs to K.; [ Verified ]; Closed family, complement, and join irreducible elements;
The meaning of saving: H pairs and closes if and only if each missing set M cannot be
written as a union of elements in two H’s, equivalently, at least one side of each binary
partition covering M is still in K/easily misinterpreted as: only checking the interior of
a single missing set, or ignoring the constraint that A and B must belong to H as well.
Lemma 2.3. Lemma 2.3 (Capacity Coverage Lower bound, L1, Proved) states that for
any set of s-element points P ⊂R ^ d and any r non-zero linear weights w_1,..., w_r, if
the support set of these weights covers P, then r h (P) ≥s; Therefore, cov_Sup (P) ≥
ceil (s/h (P)). If all w_i are positive weights and h (P) is finite, then the same lower
bound holds.; [ Verified ]; Superplane capacity, parabolic elevation, and coverage lower
bound; The meaning of saving: When r non-zero linear weights cover a set of s points,
there must be r · h (P) ≥s, so the coverage of any sign weight and positive weight must
be at least ceil (s/h (P))/easily misunderstood as: treating the lower bound of capacity
as always achievable, or assuming that sign weight can bypass the restriction of each
hyperplane to multiple h points.
Lemma 2.4. Lemma 2.4 (Existence of Cluster Configuration, L2, Proved) states that d
≥3, s ≥d, d ≤h ≤s. Let k=ceil (s/h). There are k non intersecting spherical surfaces
S1,..., SK, positive radius r_j, and center z_j in R ^ {d −1}, as well as s distinct points
x_1,..., x_s distributed on each spherical surface, satisfying that the first cluster has
29
exactly a1=h points, the remaining clusters have 1 ≤a_j ≤h points, and sum a_j=s;
Any affine hyperplane can contain at most d-1 points in the base space; Any sphere
that is not equal to a certain S j can contain at most d points.; [ Verified ]; Superplane
capacity, parabolic elevation, and coverage lower bound; The meaning of saving: For d
≥3, s ≥d, and d ≤h ≤s, non intersecting spheres and s points can be constructed in
R ^ (d-1), so that each cluster is not empty and does not exceed h, and exactly one
cluster reaches h, satisfying the general position across clusters/easily misread as: the
cluster size allocation is treated as arbitrary, ignoring the recursive avoidance condition
that the first cluster must be filled with h and the rest of the clusters.
Lemma 2.5. Lemma 2.5 (Capacity and Coverage Spectrum of Cluster Configuration,
L2, Proved) takes the bottom space configuration P ⊂R ^ {d-1} of Lemma 2.4 and
elevates it to P-C ⊂R ^ d. Then h (P_C)=h. For each cluster j, the positive weight
w_j=(2Z_j, 1) maximizes all points of the jth cluster exactly on P_C and is strictly
less than this value on other clusters. Furthermore, k=ceil (s/h) weights w_1,..., w_k
covers P_C; Each point in P_C can be uniquely supported by a positive weight;
Therefore, Par (P_C)=Supp (P_C)=P_C, and cov_ sup (P_C)=cov_ sgn (P_C)=k
(where the positive weight coverage number takes a value equal to the coverage lower
bound).; [ Verified ]; Superplane capacity, parabolic elevation, and coverage lower
bound; The meaning of preservation: The capacity of the point set after parabolic
elevation is exactly h, and each cluster is precisely maximized by a positive weight, with
k=ceil (s/h) positive weights covering all points. Therefore, the positive weight coverage
number is equal to k/, which is easily misunderstood as: mixing the capacity h with the
coverage number k, or ignoring the strict separation between positive weights of
different clusters.
Lemma 3.1. Lemma 3.1 (Upper bound on the size of a four deficient set, L2, Proved)
If | K |=4, then every M ∈K satisfies | M | ≤3.; [ Verified ]; Upper bound of missing
set size; The meaning of preservation: Each missing set in a four deficient and closed
family can have a maximum size of 3. If the size is at least 4, it will be supplemented by
the other three missing sets to form a union and break the closure. It is easy to
misunderstand as "at most 3" as "exactly 3", or ignore that a four deficient family can
contain both single point and binary sets.
Lemma 3.2. Lemma 3.2 (Mandatory shape of ternary missing sets, L2, Proven) If
there is a ternary set in K, then K must be class IX in Table 1.; [ Verified ]; Forced
shape with ternary missing sets; The meaning of saving: If the four missing sets contain
a ternary missing set, the remaining four sets are forced into the unique shape of Class
IX/easily misread as: assuming that there are still multiple independent choices when
containing ternary sets, ignoring the chain forcing of binary sets and single points.
Lemma 3.3. Lemma 3.3 (Classification without a triplet missing set, L2, Proven) If K
does not contain a triplet set, then K must be one of the classes I to VIII in Table 1.; [
Verified ]; Eight types of structures without ternary missing sets; The meaning of
preservation: If the four deficiency family does not contain a ternary set, the
complement must fall into one of the classes I to VIII/easily misinterpreted as: treating
"without a ternary set" as having only a single point deficiency and ignoring the other
classes composed of single points and binary sets.
Lemma 3.4. Lemma 3.4 (Complete Classification of One Deficiency and Two
Deficiency, L2, Proved) Let H be a true closed family on an n-ary set, n≥4. If | K |=1,
then K can only be a single point {s}, and j (H)=2n −2. If | K |=2, then K can only
be one of the following two types: two single point type K={s}, {t} (s̸ = t), j (H)=3n-5,
30
with a quantity of C (n, 2); Single point plus point binary type K={s}, {s, a} (a̸ = s), j
(H)=2n −3, quantity n (n −1).; [ Verified ]; Complete classification and budget lower
bound for low defect layers; The meaning of saving: A missing family can only be a
single point missing and j=2n −2; There are only two types of binary systems in the
binary system: single point type (j=3n-5) and single point plus point binary type (j=2n
−3), and their respective quantities are given, which can be easily misunderstood as:
missing the condition that a binary set must contain a single point, or reversing the j
values of the two types.
Lemma 3.5. Lemma 3.5 (Complete Classification of Three Deficiencies, L2, Proven)
Let H be a true closed family on an n-ary set, n≥4, |K|=3. Then K falls into one of the
following three categories: triple point type K={a}, {b}, {c}, j=4n-9, quantity C (n, 3);
Two single point plus binary type (binary set intersecting with single point set,
including two types equal to the intersection of the two single point sets and only
intersecting with one point), j=3n−6, Quantity C (n, 2)+n (n-1) (n-2); A single point
plus two common points binary type K={s}, {s, a}, {s, b}, j=2n −3, quantity nC (n −
1,2).; [ Verified ]; Complete classification and budget lower bound for low defect layers;
The meaning of saving: Three missing and closed families can be classified into three
categories: three single points, two single points plus binary sets (including intersection
and equal to two types), one single point plus two common binary sets, and provide j
values and class by class counting. It is easy to misunderstand as: merging different
intersection methods in the second category into the same count, or missing the
common point structure in the third category.
Lemma 3.6. Lemma 3.6 (Lower bound of budget when complement does not exceed
three, L2, Proved) Let H be a true closed family, 1 ≤| K | ≤3, n ≥4. Then j (H) ≥2n
−3, and the equal sign only appears in the binary form of adding two common points
to a single point with three defects.; [ Verified ]; Complete classification and budget
lower bound for low defect layers; The meaning of saving: The true and closed families
of complement sizes 1 to 3 all satisfy j ≥2n −3, and the equal sign only appears in a
binary form with two common points added to a single point of the triple deficiency/
easily misinterpreted as: assuming that the budget lower bound of the low deficiency
layer changes with the number of deficiencies, or classifying the equal sign into a binary
deficiency family.
Theorem 4.1. Theorem 4.1 (Classification of Nine Classes of Four Deficiency Closed
Families, L4, Proven+Measured): Let n ≥4, H ⊆2 ^ X be a true closed family, K=2 ^
X \ H, and | K |=4. Then K is exactly one of the nine standard forms listed in Table 1;
Conversely, each of the nine standard forms gives a true and closed family. Nine
categories are not paired.; [ Verified ]; Nine Classification Theorems; The meaning of
preservation: When n ≥4, the complement of each four missing and closed family is
exactly one of the nine standard forms in Table 1. All nine classes are closed and do not
intersect with each other, giving a complete classification/easily misunderstood as:
reading the list of nine classes as only valid for n=4, or assuming that classes can
overlap and count.
Theorem 4.2. Theorem 4.2 (Counting Closed Form for Nine Classes of Four
Deficiency Families, L3, Proven+Measured) states that for n ≥4, the quantities of the
nine types of standard forms on the set of n-variable labels in Table 1 are: Class I C (n,
4); Type 2 3C (n, 3); The third type is 3 (n-3) C (n, 3); The fourth type C (n, 2) (n −
2) (n −3); Class V C (n, 2) (n −2); The sixth type n (n-1) C (n-2,2); The seventh type
n (n-1) (n-2); The eighth type nC (n-1, 3); The ninth type nC (n-1, 2).; [ Verified ];
31
Accurate counting of nine categories; The meaning of preservation: The number of the
nine types of four deficient standard forms on the n-element label set each has a
binomial closed form, and can be written as (n) _k/aut by unifying the number of
active points and the order of the automorphism group. It is easy to misunderstand as:
treating the number of active points as the total number n, or omitting duplicate labels
caused by internal symmetry within the same class.
Reading 4.1. Reading 4.1 (Four Deficiency Family Full Count and Nine Category
Count): The main script checks and closes the conditions for all four deficiency
candidates with n=4, 5, and 6 one by one. The total number of valid families is 101,
355, and 915, respectively; The nine types of counts are consistent with the formula in
Theorem 4.2 item by item, and the independent script generates the same set of counts
directly from the nine types of standard forms.; Measurement; Accurate counting of
nine categories; The meaning of preservation: The full enumeration of n=4, 5, and 6
yields a total of 101, 355, and 915 valid families, and the counting by class is consistent
with the formula in Theorem 4.2 item by item/easily misinterpreted as: using finite
enumeration readings as alternative proofs for classification theorems, or using 101 as
the total number for all n.
Theorem 4.3. Theorem 4.3 (Joint Irreducible Elements of Nine Types of Four
Deficiency Families, L3, Proven+Measured) For n ≥4, the joint irreducible elements of
the nine types of four deficiency families in Table 1 are as follows: I: 5n-14; II: 4n−10;
III: 4n−10; IV: 3n−7; V: 3n−7; VI: 3n−6; VII: 3n−6; VIII: 2n−2; IX: 2n−4. ; [ Verified
]; Nine types of join irreducible elements; The meaning of preservation: The join
irreducible elements of the nine types of four deficient families are 5n-14, 4n-10 (two
types), 3n-7 (two types), 3n-6 (two types), 2n −2, 2n −4. It is easy to misunderstand
as mistaking pairs of classes with the same j value for the same class or missing the
lowest value of 2n −4 in class IX.
Reading 4.2. Reading 4.2 (full verification of nine types of j-values): The main script
directly determines the join irreducible element for each valid tetrad family with n=4, 5,
and 6 according to the definition, and obtains that the j-value set for each class is a
single point, which is equal to the formula in Theorem 4.3; The independent script is
recalculated based on the criterion of the unique maximum true subset, and the results
are the same. Table 2 Counting Formulas for Nine Types of Four Deficiency Families
and Actual Measurements for n=4, 5, and 6; Measurement; Nine types of join
irreducible elements; The meaning of saving: n=4, 5, 6 determine join irreducible
elements by definition for each family, and the set of j values for each class is a single
point that is consistent with the formula in Theorem 4.3. Independent script
recalculation is the same/easily misread as: using the reading of a single point j value as
a proof of all n, or ignoring the cross check between the definition determination and
the criterion for the unique maximal true subset.
Theorem 4.4. Theorem 4.4 (Classification of Extremes and Equals for Budget 2n −4,
L4, Proven+Measured): Let n ≥4 and H be a true closed family on X, j(H)≤2n−4.
Then | H | ≤2 ^ n −4. The equal sign holds if and only if | K |=4 and K is the
standard form of Class IX; The number of such families is nC (n −1,2)=n (n −1) (n −
2)/2, and their j value is exactly 2n −4.; [ Verified ]; The general extremum of budget
2n −4; The meaning of preservation: When n ≥4, if j ≤2n −4, then | H | ≤2 ^ n −
4; If and only if the complement is of class IX, with a quantity of n (n-1) (n-2)/2, it can
be easily misinterpreted as mixing the budget 2n −4 with the cardinality 2 ^ n −4
into the same parameter, or missing the counting factor of the equal sign family.
32
Theorem 4.5. Theorem 4.5 (Budget threshold spectrum of four missing layers, L2,
Proven+Measured) assumes n ≥5. In the four deficient true and closed families, j (H)
≤2n −3 if and only if H belongs to class IX, with a quantity of nC (n −1,2). If n is
greater than or equal to 6, then j (H) ≤2n −2 if and only if H is of class VIII or IX,
and the quantity is nC (n −1,2)+nC (n −1,3)=n 2 (n −1) (n −2)/6.; [ Verified ];
Budget threshold spectrum of four missing layers; The meaning of preservation: when n
≥5, j ≤2n −3 in the four deficiency family is only applicable if it belongs to Class IX;
When n ≥6, j ≤2n −2 if and only if it belongs to class VIII or IX, and provides a
cumulative count/easily misinterpreted as: treating the threshold condition as solely
dependent on the size of the missing set, or applying the boundary conclusions of n=5
and n=6 to each other.
Inference 4.6. Inference 4.6 (Strict sorting of j values in four deficient layers, L1,
Proven) When n ≥6, the join irreducible elements of nine classes of four deficient and
closed families satisfy 2 n−4<2n−2<3n−7<3n−6<4n−10<5n−14, Among them, equal
values appear in pairs: 3n-7 for Class IV and V, 3n-6 for Class VI and VII, and 4n-10
for Class II and III.; [ Verified ]; Strict sorting of nine types of j values and small-scale
representative elements; The meaning of saving: When n ≥6, nine classes of j values
form a strictly ascending chain of 2n −4<2n −2<3n −7<3n −6<4n −10<5n −14.
Only specified class pairs take the same value/easily misread as: treating non strictly
equal pairs as all classes can be merged, or assuming that sorting also holds for n=4.
Theorem 4.7. Theorem 4.7 (Classification of Extremes and Equals for Budget 2n −3,
L3, Proven+Measured): Let n ≥4, H be a true and closed family, and j (H) ≤2n −3.
Then | H | ≤2 ^ n −2. The equal sign holds if and only if K={s}, {s, a} and s̸ = a;
The number of such families is n (n-1), and their j value is equal to 2n −3.; [ Verified ];
Extreme value comparison of adjacent budget layers; The meaning of preservation:
When n ≥4, if j ≤2n −3, then | H | ≤2 ^ n −2; If and only if the complement is {s},
{s, a} (s̸ = a), and the quantity is n (n-1), its j=2n −3/can be easily misinterpreted as:
treating the family of equal signs as the fourth missing class IX, or miscalculating the
quantity as C (n, 2).
Inference 4.8. Inference 4.8 (Extreme value of budget 2n −2, L1, Proven): Let n ≥4,
H be a true closed family, and j (H) ≤2n −2. Then | H | ≤2 ^ n-1. The equal sign
holds if and only if K={s} is a single missing point; The number of such families is n,
and their j value is equal to 2n −2.; [ Verified ]; Extreme value comparison of adjacent
budget layers; The meaning of preservation: When n ≥4, if j ≤2n −2, then | H | ≤2
^ n −1; If and only if the complement is a single point {s} with a quantity of n, j=2n
−2/, it can be easily misinterpreted as: misinterpreting the single missing equal sign
family as containing duplicate labels, or writing the upper bound of | H | as 2 ^ n.
Lemma 4.2. Lemma 4.2 (Generate Element Count, L2, Proved) states that H has C
elements and j join irreducible elements. The number of ordered m-tuples that generate
H is T (C, j, m)=sum_ {i=0} ^ {j} (-1) ^ i C (j, i) (C-i) ^ m. This number only
depends on C, j, and m.; [ Verified ]; Direct interface for generating meta group counts;
The meaning of saving: A closed family with C elements and j join irreducible elements,
whose ordered m elements generate groups of P (-1) ^ i C (j, i) (C-i) ^ m, relying only
on C, j, m/can be easily misunderstood as: directly writing the number of generated
groups as C ^ m, ignoring the exclusion of all elements that are not covered.
Lemma 5.1. Lemma 5.1 (Quantitative determinant stable radius, L2, Proved): Let
min_ {| I |=d+1} | ∆_i |=∆>0, and the absolute coordinates of all base space points
do not exceed M. Replace each q_i with q_i+e_i, and | e_i | _ ∞≤η ≤1. There
33
exists a constant ∧that only depends on d, M, s and point coordinates, such that when
η<∆/(2 ∧), the determinant of all d+1 subsets remains non-zero.; [ Verified ]; The
stability radius of a quantitative determinant remains equal to tangential disturbances;
The meaning of saving: When the minimum absolute value of the augmented
determinant ∆>0, the base space coordinates are bounded M, and the perturbation
amplitude η<∆/(2 ∧), the determinant of all d+1 subsets is still non-zero/easily
misread as: treating the quantitative radius as independent of the point set scale, or
ignoring the dependence of the constant ∧on d, M, and s.
Lemma 5.2. Lemma 5.2 (Unique Supported Quantitative Gap, L2, Proved) states that
there are a_j distinct points on the spherical surface of cluster j, and weight w_j is set
to a constant on S2 and strictly lower than that constant on other clusters, with an
interval of g>0. For each point p within the cluster, let M be the unique maximum
linear functional at that point in the cluster lifting plane, and the difference between
the maximum value of M at other points within the cluster and M (p) is δ M>0;
Assuming that the absolute value of M on the cluster and nearby points does not
exceed B. Therefore, as long as 0<η<min (g/(2B), δ _ M/(2B)), the weight w=w_j+η
M remains positive for each coordinate and is uniquely maximized at p among all
points.; [ Verified ]; The stability radius of a quantitative determinant remains equal to
tangential disturbances; The meaning of preservation: Under the joint control of the
unique support weight, the maximum linear functional gap within the cluster, and the
outer cluster spacing, small perturbations maintain the uniqueness of the support
weight at each point while keeping the coverage number unchanged/easily
misinterpreted as: ignoring the δ M condition of intra cluster uniqueness as long as
g>0, or reading local stability as globally unique.
Theorem 5.1. Theorem 5.1 (Equal sign preservation of tangential perturbation, L3,
Proven+Measured): Let P be the clustered configuration of Lemma 2.4 and 2.5, with
cluster spheres S1,..., SK, and maximum cluster size h. Let Q (t) be obtained by
continuously moving each point along its corresponding sphere S2j, Q(0)=P, And
during the movement, the same cluster points remain distinct from each other. If δ>0
exists, then for any | t |<δ: firstly, h(Q(t))=h; Second, Par(Q(t))=Supp(Q(t))=Q(t),
And each point is uniquely supported by a certain positive weight; Third, cov_sup(Q(t)
)=cov_sgn(Q(t))=k. ; [ Verified ]; The stability radius of a quantitative determinant
remains equal to tangential disturbances; The meaning of preservation: When a
clustered configuration undergoes continuous tangential perturbations along its
spherical surface and the same cluster points remain different from each other, there
exists δ>0 to maintain the capacity h within | t |<δ, and each point has a unique
positive support and coverage number ceil (s/h). This can be easily misinterpreted as:
treating tangential perturbations as not affecting the determinant sign, or assuming
that δ depends only on h and not on the specific point coordinates and cluster structure.
Theorem 5.2. Theorem 5.2 (Capacity collapse of general position perturbation, L3,
Proven+Measured): Let P be a clustered configuration of Lemma 2.4 and 2.5 with h>d.
For any ϵ>0, there exists Q ⊂R ^ {d-1} that satisfies the Euclidean distance from each
point to the corresponding point to be less than ϵ, such that: firstly, h(Q_C)=d;
Second, Par(Q_C)=Supp(Q_C)=Q_C, And each point is uniquely supported by
positive authority; Third, cov_sup(Q_C)≥ceil(s/d), cov_sgn(Q_C)≥ceil(s/d). ; [
Verified ]; General position disturbance reduces capacity to d; The meaning of
preservation: For cluster configurations with h>d, there exists a general positional
disturbance Q with a distance less than ϵ for any ϵ>0, which reduces the capacity to d,
34
Par=Supp=Q_C, and each point is uniquely supported and the coverage number
increases to ceil (s/d). It is easy to misunderstand as: treating the general positional
disturbance as a continuous maintenance of capacity h, or assuming that the coverage
number will decrease synchronously with the decrease of capacity; The decrease in
capacity leads to a maximum coverage of fewer points per weight, resulting in an
increase in coverage.
Reading 5.1. Reading 5.1 (general location example): All 70 four point determinants
are non-zero, and the minimum absolute value is as above; The capacity is 3 and the
coverage lower bound is 3. In tangential examples, the mixed four point determinant is
non-zero, while the pure cluster four point determinant has exactly two zeros; The
capacity is 4 and the coverage is 2. Two sets of scripts are recalculated using different
parameter sequences and rational displacements, and the common invariants are
consistent.; Measurement; Rational examples and determinant readings; Meaning of
saving: Provide precise determinant readings for two rational instances: 70 four point
determinants with non-zero values, capacity 3, and coverage lower bound 3 for general
positional instances; The mixed four point determinant of tangential instances is
non-zero, while the pure cluster four point determinant has exactly two zeros, which can
be easily misinterpreted as: treating the non-zero determinant of finite instances as a
general symbolic proof, or ignoring the fact that the pure cluster determinant is zero is
the tangential degenerate channel.
Table 10: Consistency Check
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
Every statement has a preservation line and a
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
35
Table 11: Proof Blocks and Logical Rows
Proof block
Logical lines
Review conclusion
Lemma 2.1 (join-irreducibles generate H; L1; Proved)
6
Pass; consistent with statement and ledger
Lemma 2.2 (complement criterion; L1; Proven)
4
Pass; consistent with statement and ledger
Lemma 2.3 (capacity covering lower bound; L1; Proven)
9
Pass; consistent with statement and ledger
Lemma 2.4 (existence of cluster configuration; L2; Proved)
15
Pass; consistent with statement and ledger
Lemma 2.5 (capacity and coverage spectrum of cluster
configuration; L2; Proven)
18
Pass; consistent with statement and ledger
Lemma 3.1 (upper bound on four-deficient set size; L2;
Proved)
14
Pass; consistent with statement and ledger
Lemma 3.2 (forced shape of ternary missing sets; L2;
Proven)
15
Pass; consistent with statement and ledger
Lemma 3.3 (classification without ternary missing sets; L2;
Proven)
24
Pass; consistent with statement and ledger
Lemma 3.4 (complete classification of one- and
two-deficiency families; L2; Proven)
34
Pass; consistent with statement and ledger
Lemma 3.5 (complete classification of three-deficiency
families; L2; Proven)
24
Pass; consistent with statement and ledger
Lemma 3.6 (budget lower bound for complement size at
most three; L2; Proven)
25
Pass; consistent with statement and ledger
Theorem 4.1 (classification of nine four-deficient closed
classes; L4; Proven+Measured)
16
Pass; consistent with statement and ledger
Theorem 4.2 (counting closed forms for the nine classes;
L3; Proven+Measured)
14
Pass; consistent with statement and ledger
Theorem 4.3 (join-irreducible elements of the nine classes;
L3; Proven+Measured)
2
Pass; consistent with statement and ledger
Theorem 4.4 (extremes and equality for budget 2n −4; L4;
Proven+Measured)
12
Pass; consistent with statement and ledger
Theorem 4.5 (budget threshold spectrum of four-deficiency
layers; L2; Proven+Measured)
9
Pass; consistent with statement and ledger
Inference 4.6 (strict ordering of j-values in four-deficient
layers; L1; Proved)
3
Pass; consistent with statement and ledger
Theorem 4.7 (extremes and equality for budget 2n −3; L3;
Proven+Measured)
11
Pass; consistent with statement and ledger
Inference 4.8 (extreme value for budget 2n −2; L1; Proved)
4
Pass; consistent with statement and ledger
Lemma 4.2 (generating element count; L2; Proven)
14
Pass; consistent with statement and ledger
Lemma 5.1 (quantitative stable-radius determinant; L2;
Proven)
12
Pass; consistent with statement and ledger
Lemma 5.2 (unique support quantitative gap; L2; Proven)
5
Pass; consistent with statement and ledger
Theorem 5.1 (equality preservation under tangential
perturbation; L3; Proven+Measured)
15
Pass; consistent with statement and ledger
Theorem 5.2 (capacity collapse under general-position
perturbation; L3; Proven+Measured)
16
Pass; consistent with statement and ledger
the ledger consists of 28 rows: each row corresponds to a numbered statement in the
main text. The six checks in Table 10 provide criteria, actual readings, and pass rates
for each item; Table 11 shows the number of logical lines and review conclusions for
each proof block in the main text. The complete hash of the accompanying copy can be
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
36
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
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger B: Partial-Order
Ledgers for Three Precedence Relations and Common Linear Extensions.” Zenodo.
https://doi.org/10.5281/zenodo.25618508
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger C:
Order-Theoretic Tools: Galois Connections, Order Dimension, and Formal Concept
Lattices.” Zenodo. https://doi.org/10.5281/zenodo.25618980
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger D: Decision
Criteria and Combinatorial Enumeration of Three-Order Branching.” Zenodo.
https://doi.org/10.5281/zenodo.25619074
37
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
Appendix A. Complex Architecture, Commands, and Hashes
The main script path is Terminating Terminating Terminating Terminating and Buildi
ng_3/verify_main.Py, the independent script path is Terminating Terminating
Terminating and Building_3/verify_inependent. py, and the cross script path is
Terminating and Building_3/cross_check. py. The commands to run are: python
verify_comain. py>main_sttoot. txt; python verify_independent.py > independent_
stdout.txt; python cross_check.py. All three scripts read and write JSON in UTF-8,
without using third-party libraries, and run in Python 3.13.16 environment.
Script and Reading File Hash
Compare the following items one by one: "File, Line Count or Description, SHA-256".
verify_main.py; 284; d23c2228dd39425cbbd5ae5ab30ac7a51d7747c987db0dda8b82af
c51916e61c
verify_independent.py; 264; 4c264163acb6f0d10b9993b4abcffaaa46b11dc98807d661
20e29b24d0fb8551
cross_check.py; 48; 456c8237ab36f22cf9bb8b891d6439fd44ebb914b1669051cc200cc89b6a
580f
readings_main.json; Main script reading; 4349330593c9f1a111448a57323e20070bae
9057db2927c121e2e437092b817f
readings_independent.json; Independent script reading; e0de9694638da0222d4682c8
ebc3f1eacad70fe32b12167db173ab72af6b7a97
cross_check.json; Cross comparison results; 11a5a8459c4e714cee83b0a947393eca4d55
9b82796fa9817e6127b7f8f181b6
38
The difference between main script and independent script: The main script
exhaustively searches for all four missing candidates and uses complement criteria to
determine them one by one; The independent script generates candidates directly
according to the nine standard forms and calculates j using the unique maximum true
subset criterion. The geometric determinant of the main script is expanded using
fourth-order Laplace expansion; Independent scripts use rational numbers to eliminate
elements. The main script has tangential parameters of 0, 1/2, 2, 3 and 4, 5, 11/2, 7;
The independent scripts are 0,1/3,2,3 and 4,9/2,6,7. The two sets of general position
displacement vectors are also different.
This run has no recall entries and no failed readings. The two scripts are completely
consistent in terms of the nine types of counts, j values, and geometric common
invariants for n=4, 5, and 6; Please refer to Appendix F for detailed itemized results.
A. 1. Main Script Algorithm Process
The enumeration part of the main script is executed in the following six steps. Step 1:
Generate all non vacancy masks for n ∈{4,5,6} and group them by popcount; For each
quaternary candidate K, first check that 0 is not in K. Step 2: Check for popcount (M)
≤3 for each M ∈K; If there is a missing set with popcount ≥4, it is directly judged as
unclosed because at least one of the four ternary subsets is not in K, thus falling into H
and merging with the complement set to produce M. Step 3: For each M ∈K,
enumerate all its sub masks A and B. If A and B are not in K and A ∪B=M, it is
judged as unclosed; Otherwise, pass. Step 4: Classify the valid K into one of the nine
categories based on the number of missing single points, missing binary sets, and
ternary sets, and assert that there are no unclassified objects. Step 5: List the true
subset pairs of each non-zero element U in H according to the definition. If there are no
A, B ∈H, and A ∪B=U, then U is a join −irreducible element; Accumulate j (H).
Step 6: Accumulate by category, j value, and budget layer, and output JSON.
The correctness of the enumeration part depends on an elementary counting fact: if | M
| ≥4, take any four different ternary subsets of M; K has at most three positions besides
M, so at least one of the four ternary subsets belongs to H, and this subset, along with
another element in M, forms an inner subset of H, which is not equal to M, violating the
complement criterion. Therefore, only enumerating candidates with popcount ≤3 will
not miss any valid tetrad families; At the same time, the script still directly checks each
candidate based on the complement criterion, and does not consider this fact as a
shortcut for judgment. When n=6, the total number of candidates is C (63,4)=595665,
where the number of candidates with popcount ≤3 is C (41,4)=101270; There are 915
legitimate families, and the verification time is about a few seconds.
A. 2 Independent Script Algorithm Process
The independent script does not start from complement candidates, but directly
generates set families from the nine standard forms in Table 1. For each category, the
script selects all possible K combinations according to the definition: the first category
enumerates the quaternion subset; The second and third categories respectively
enumerate ternary subsets and binary subsets or outliers; The fourth to seventh
categories enumerate binary subsets, inliers, outliers, and unordered pairs; The eighth
and ninth categories enumerate single point and leaf combinations. After each class is
generated, use a set to deduplicate and assert that the nine classes do not intersect with
39
each other. Subsequently, for each generated K, a completely independent and closed
check is used (enumerating all ordered pairs A and B in H, checking whether A ∪B is
still in H) to confirm its validity.
The method of calculating j using independent scripts is also different: for each
non-zero U ∈H, collect all the elements of the true subset H, and then filter the
maximum elements according to their inclusion relationships; If there is exactly one
maximal element, then U is a join irreducible element. The equivalence of this criterion
comes from the fundamental property of finite and semi lattices: if U has two different
maximal true subsets A and B, then A ∪B ∈H and strictly greater than A and B can
only be equal to U, so U can be decomposed; On the contrary, if U can be decomposed
into the sum of two true subsets, then both true subsets are contained in a certain
maximal true subset, which is not equal to U and contradicts the unique maximum.
The two types of judgments use completely different subset enumeration logic.
In the geometry section, the main script uses fourth-order Laplace expansion to
calculate the determinant, while the independent script uses rational numbers Bareiss
for elimination; The former is directly expanded according to the combination formula,
while the latter converts the determinant into an upper triangular determinant by
column elimination. The two scripts use different tangential parameters and different
general position displacements, so the cross comparison of geometric readings only
compares structural quantities that are independent of parameters: pure cluster four
point coplanarity, mixed four point coplanarity, capacity, coverage lower bound,
coverage upper bound, and support dissimilarity flag; Without comparing the absolute
value of the minimum determinant itself, this value is recorded separately in two JSON
files.
The JSON output from both scripts is saved in UTF-8 without BOM, and the field
names are consistent with the nested structure; Cross_check. py takes values item by
item according to the same field path, records the main script value, independent script
value, and Boolean consistency judgment, and outputs four fields: total, passed, failed,
and items. This time total=68, passed=68, failed=0.
A. Boundary and exception handling of 3 complex calculations
The script checks the boundaries of empty sets, complete sets, and missing empty sets
one by one: when 0 belongs to K, it is immediately judged as illegal (because H must
contain empty sets); When the missing set equals the complete set, it is rejected due to
its size exceeding three; When the number of elements in X is less than four, the four
missing candidates do not exist, and the main script only runs on n=4, 5, and 6. The
script checks for non empty categories for each valid K; If an unclassified object occurs,
throw an exception and terminate, silent skipping is not allowed. The independent
script checks the generated results of each class pairwise and does not cross them; If
there is duplication, the number of sets after deduplication will be immediately exposed
if it does not match the formula. The geometry script checks whether the determinant
of each subset of four points is zero and whether the eight points are different from each
other; If the support check fails, weights_cover_clusters will be marked as false instead
of ignored.
40
Appendix B. Reading Table
The total number of four deficiency families in the main script reading and the budget
layer reading are as follows: n=4, a total of 101 four deficiency families, and within the
budget of 2n −4=4, a total of 12 families (all of which are Class IX); There are a total
of 355 units for n=5, and a total of 30 units within the budget of 6; There are a total of
915 units with n=6, and a total of 60 units within the budget of 8. The three readings
are consistent with the calculated values of nC (n −1,2) at 12, 30, and 60. The nine
types of counting and the class by class readings of j are shown in Tables 4.1 and 4.2.
Summary of Geometric Readings
Compare the following items one by one: "Reading, Tangential Example, General
Position Example".
Pure cluster four point coplanar number; 2; 0
Mixed four point coplanar number; 0; 0
All four points are coplanar; 2; 0
Minimum non-zero determinant absolute value; 4104/203125; 22473662970713/392496
00000000000000
Capacity h (Q_C); 4; 3
Covering the lower bound; 2; 3
Coverage upper bound (by cluster weight); 2. Not applicable
Table B.1 expands the by_j field of the main script into a matrix, with columns of n=4,
5, and 6, representing the j values where the behavior occurs; Blank space indicates that
there is no value for j under this n. This matrix is cross checked with the class by class
formula summary in Table 3.
Table B.1: Distribution Matrix of Four-Deficient Families by j (Main-Script Reading)
n\j
4
5
6
8
9
10
11
12
14
16
n = 4
12
24
65
—
—
—
—
—
—
—
n = 5
—
—
30
110
120
90
5
—
—
—
n = 6
—
—
—
60
—
60
240
300
240
15
41
Appendix C. Checklist of Eight Main Theorems
Table C.1: Main Theorem Statements, Levels, and Verification Methods
No.
Content summary
Level
Status
Verification method
4.1
Complete classification of the nine four-deficient
closed classes
L4
Proved +
Measured
Structural lemma with
complete enumeration for
n = 4, 5, 6
4.2
Closed-form counts for the nine classes
L3
Proved +
Measured
Binomial selection count
plus dual-path
enumeration
4.3
Closed forms for join-irreducible counts in the
nine classes
L3
Proved +
Measured
Case-by-case list with
dual-path j-check
4.4
Equality case for the 2n −4 extremum is class IX
L4
Proved +
Measured
Low-deficiency lower
bound plus sorting of the
nine classes
4.5
Budget threshold spectrum for four-deficiency
layers
L2
Proved +
Measured
Sorting of the nine
j-values
4.7
Equality case for the 2n −3 extremum is the
point-plus-companion-pair type
L3
Proved +
Measured
Low-deficiency
classification compared
with the nine-class list
5.1
Tangential perturbation preserves capacity and
coverage
L3
Proved +
Measured
Determinant continuity
with rational examples
5.2
General-position perturbation reduces capacity
to d
L3
Proved +
Measured
Open condition with
rational instances
Appendix D. Symbol Table
Table D.1: Main Symbols and Their Meanings
Symbol
Meaning
X, n
Finite set with n elements, and its cardinality
H, K
Closed family H, and its complement family K = 2X \ H
C
Cardinality |H| = 2n −|K|
j(H), J(H)
Number of non-zero join-irreducibles of H, and their set
h(P)
Maximum number of points of P in an affine hyperplane (capacity)
pC(x)
Parabolic lift (x, C −∥x∥2)
Sj, zj, rj
j-th cluster sphere, its center, and its radius
wj
(2zj, 1), the positive weight supporting cluster j
k
⌈s/h⌉
covsup, covsgn
Positive-weight coverage and signed-weight coverage
C(n, r)
Binomial coefficient
Appendix E. Failure Records and Version Keys
Failure record 1: I attempted to convert the four-dimensional threshold kernel constant
into a combination of elementary constants. After reaching a precision of 40 bits, I used
integer relationships to detect and did not find any lower order relationships. Therefore,
I did not write this constant as a closed form theorem and only kept it as an account.
This failure does not occupy the main theorem quota, to avoid elevating numerical
coincidences to general rules.
Failure record 2: During manual verification of class VI join irreducible elements, the
ternary set {a, c, d} was missed, resulting in candidate j values 3n-7 not matching the
enumeration reading 6 of n=4. By forcing a class by class review with n=4 full
enumeration readings, the ternary set was included to obtain 3n-6, consistent with the
42
dual path script. The accident illustrates the corrective effect of limited enumeration on
the structural list; The accident record is retained in version key v3.0.
Version key: v3.0, date 2026-12-24, corresponding script hash as shown in the file-hash
table; All body numbers are backfilled with readings_main.json, readings_ine
pendion.json, and cross_checkjson, without manually inputting counts.
Appendix F. Cross Comparison Checklist
Below are all 68 items in cross_check. json. If the main script value of each line is the
same as the independent script value, it is judged to be consistent.
Cross-Comparison List of 68 Items
Serial number. project; Main script; standalone script; determine
1. n4.total; 101; 101; agreement
2. n4.type_I.count; 1; 1; agreement
3. n4.type_II.count; 12; 12; agreement
4. n4.type_III.count; 12; 12; agreement
5. n4.type_IV.count; 12; 12; agreement
6. n4.type_V.count; 12; 12; agreement
7. n4.type_VI.count; 12; 12; agreement
8. n4.type_VII.count; 24; 24; agreement
9. n4.type_VIII.count; 4; 4; agreement
10. n4.type_IX.count; 12; 12; agreement
11. n4.type_I.j; 6; 6; agreement
12. n4.type_II.j; 6; 6; agreement
13. n4.type_III.j; 6; 6; agreement
14. n4.type_IV.j; 5; 5; agreement
15. n4.type_V.j; 5; 5; agreement
16. n4.type_VI.j; 6; 6; agreement
17. n4.type_VII.j; 6; 6; agreement
18. n4.type_VIII.j; 6; 6; agreement
19. n4.type_IX.j; 4; 4; agreement
20. n5.total; 355; 355; agreement
21. n5.type_I.count; 5; 5; agreement
22. n5.type_II.count; 30; 30; agreement
23. n5.type_III.count; 60; 60; agreement
24. n5.type_IV.count; 60; 60; agreement
25. n5.type_V.count; 30; 30; agreement
26. n5.type_VI.count; 60; 60; agreement
27. n5.type_VII.count; 60; 60; agreement
28. n5.type_VIII.count; 20; 20; agreement
29. n5.type_IX.count; 30; 30; agreement
30. n5.type_I.j; 11; 11; agreement
31. n5.type_II.j; 10; 10; agreement
32. n5.type_III.j; 10; 10; agreement
33. n5.type_IV.j; 8; 8; agreement
34. n5.type_V.j; 8; 8; agreement
43
35. n5.type_VI.j; 9; 9; agreement
36. n5.type_VII.j; 9; 9; agreement
37. n5.type_VIII.j; 8; 8; agreement
38. n5.type_IX.j; 6; 6; agreement
39. n6.total; 915; 915; agreement
40. n6.type_I.count; 15; 15; agreement
41. n6.type_II.count; 60; 60; agreement
42. n6.type_III.count; 180; 180; agreement
43. n6.type_IV.count; 180; 180; agreement
44. n6.type_V.count; 60; 60; agreement
45. n6.type_VI.count; 180; 180; agreement
46. n6.type_VII.count; 120; 120; agreement
47. n6.type_VIII.count; 60; 60; agreement
48. n6.type_IX.count; 60; 60; agreement
49. n6.type_I.j; 16; 16; agreement
50. n6.type_II.j; 14; 14; agreement
51. n6.type_III.j; 14; 14; agreement
52. n6.type_IV.j; 11; 11; agreement
53. n6.type_V.j; 11; 11; agreement
54. n6.type_VI.j; 12; 12; agreement
55. n6.type_VII.j; 12; 12; agreement
56. n6.type_VIII.j; 10; 10; agreement
57. n6.type_IX.j; 8; 8; agreement
58. tangential.pure_four_zero; 2; 2; agreement
59. tangential.mixed_four_zero; 0; 0; agreement
60. tangential.weights_cover_clusters; true; true; agreement
61. tangential.capacity; 4; 4; agreement
62. tangential.cover_lower; 2; 2; agreement
63. tangential.cover_upper_by_cluster_weights; 2; 2; agreement
64. tangential.support_all_distinct; true; true; agreement
65. generic.all_four_zero; 0; 0; agreement
66. generic.capacity; 3; 3; agreement
67. generic.cover_lower; 3; 3; agreement
68. generic.support_all_distinct; true; true; agreement
Appendix G. Complete Inventory of Four Deficiency and Closed
Family with n=4
Here are all 101 four deficient and closed families when n=4 and X={1,2,3,4}. Each line
provides a sequence number, category, complement K, and join - irreducible element j.
The list is generated by an independent script according to the nine class standard form
and confirmed item by item through a closed check. The quantity is consistent with the
total enumeration of 101 in the main script with n=4; It is the original account item by
item for both Table 2 and Table 3 at n=4.
Complete Inventory of 101 Four-Deficient Closed Families
Serial number. class; Supplement K; j
44
1. I; {1}; {2}; {3}; {4}; 6
2. II; {1}; {2}; {3}; {1,2}; 6
3. II; {1}; {2}; {4}; {1,2}; 6
4. II; {1}; {2}; {3}; {1,3}; 6
5. II; {1}; {2}; {3}; {2,3}; 6
6. II; {1}; {2}; {4}; {1,4}; 6
7. II; {1}; {2}; {4}; {2,4}; 6
8. II; {1}; {3}; {4}; {1,3}; 6
9. II; {1}; {3}; {4}; {1,4}; 6
10. II; {1}; {3}; {4}; {3,4}; 6
11. II; {2}; {3}; {4}; {2,3}; 6
12. II; {2}; {3}; {4}; {2,4}; 6
13. II; {2}; {3}; {4}; {3,4}; 6
14. III; {1}; {2}; {3}; {1,4}; 6
15. III; {1}; {2}; {3}; {2,4}; 6
16. III; {1}; {2}; {3}; {3,4}; 6
17. III; {1}; {2}; {4}; {1,3}; 6
18. III; {1}; {2}; {4}; {2,3}; 6
19. III; {1}; {2}; {4}; {3,4}; 6
20. III; {1}; {3}; {4}; {1,2}; 6
21. III; {1}; {3}; {4}; {2,3}; 6
22. III; {1}; {3}; {4}; {2,4}; 6
23. III; {2}; {3}; {4}; {1,2}; 6
24. III; {2}; {3}; {4}; {1,3}; 6
25. III; {2}; {3}; {4}; {1,4}; 6
26. IV; {1}; {2}; {1,3}; {2,4}; 5
27. IV; {1}; {2}; {1,4}; {2,3}; 5
28. IV; {1}; {3}; {1,2}; {3,4}; 5
29. IV; {1}; {4}; {1,2}; {3,4}; 5
30. IV; {1}; {3}; {1,4}; {2,3}; 5
31. IV; {1}; {4}; {1,3}; {2,4}; 5
32. IV; {2}; {3}; {1,2}; {3,4}; 5
33. IV; {2}; {4}; {1,2}; {3,4}; 5
34. IV; {2}; {3}; {1,3}; {2,4}; 5
35. IV; {2}; {4}; {1,4}; {2,3}; 5
36. IV; {3}; {4}; {1,3}; {2,4}; 5
37. IV; {3}; {4}; {1,4}; {2,3}; 5
38. V; {1}; {2}; {1,3}; {2,3}; 5
39. V; {1}; {2}; {1,4}; {2,4}; 5
40. V; {1}; {3}; {1,2}; {2,3}; 5
41. V; {1}; {4}; {1,2}; {2,4}; 5
42. V; {1}; {3}; {1,4}; {3,4}; 5
43. V; {1}; {4}; {1,3}; {3,4}; 5
44. V; {2}; {3}; {1,2}; {1,3}; 5
45. V; {2}; {4}; {1,2}; {1,4}; 5
46. V; {2}; {3}; {2,4}; {3,4}; 5
47. V; {2}; {4}; {2,3}; {3,4}; 5
48. V; {3}; {4}; {1,3}; {1,4}; 5
45
49. V; {3}; {4}; {2,3}; {2,4}; 5
50. VI; {1}; {2}; {1,3}; {1,4}; 6
51. VI; {1}; {2}; {2,3}; {2,4}; 6
52. VI; {1}; {3}; {1,2}; {1,4}; 6
53. VI; {1}; {4}; {1,2}; {1,3}; 6
54. VI; {1}; {3}; {2,3}; {3,4}; 6
55. VI; {1}; {4}; {2,4}; {3,4}; 6
56. VI; {2}; {3}; {1,2}; {2,4}; 6
57. VI; {2}; {4}; {1,2}; {2,3}; 6
58. VI; {2}; {3}; {1,3}; {3,4}; 6
59. VI; {2}; {4}; {1,4}; {3,4}; 6
60. VI; {3}; {4}; {1,3}; {2,3}; 6
61. VI; {3}; {4}; {1,4}; {2,4}; 6
62. VII; {1}; {2}; {1,2}; {1,3}; 6
63. VII; {1}; {2}; {1,2}; {2,3}; 6
64. VII; {1}; {2}; {1,2}; {1,4}; 6
65. VII; {1}; {2}; {1,2}; {2,4}; 6
66. VII; {1}; {3}; {1,2}; {1,3}; 6
67. VII; {1}; {4}; {1,2}; {1,4}; 6
68. VII; {1}; {3}; {1,3}; {2,3}; 6
69. VII; {1}; {3}; {1,3}; {1,4}; 6
70. VII; {1}; {3}; {1,3}; {3,4}; 6
71. VII; {1}; {4}; {1,3}; {1,4}; 6
72. VII; {1}; {4}; {1,4}; {2,4}; 6
73. VII; {1}; {4}; {1,4}; {3,4}; 6
74. VII; {2}; {3}; {1,2}; {2,3}; 6
75. VII; {2}; {4}; {1,2}; {2,4}; 6
76. VII; {2}; {3}; {1,3}; {2,3}; 6
77. VII; {2}; {3}; {2,3}; {2,4}; 6
78. VII; {2}; {3}; {2,3}; {3,4}; 6
79. VII; {2}; {4}; {2,3}; {2,4}; 6
80. VII; {2}; {4}; {1,4}; {2,4}; 6
81. VII; {2}; {4}; {2,4}; {3,4}; 6
82. VII; {3}; {4}; {1,3}; {3,4}; 6
83. VII; {3}; {4}; {2,3}; {3,4}; 6
84. VII; {3}; {4}; {1,4}; {3,4}; 6
85. VII; {3}; {4}; {2,4}; {3,4}; 6
86. VIII; {1}; {1,2}; {1,3}; {1,4}; 6
87. VIII; {2}; {1,2}; {2,3}; {2,4}; 6
88. VIII; {3}; {1,3}; {2,3}; {3,4}; 6
89. VIII; {4}; {1,4}; {2,4}; {3,4}; 6
90. IX; {1}; {1,2}; {1,3}; {1,2,3}; 4
91. IX; {1}; {1,2}; {1,4}; {1,2,4}; 4
92. IX; {1}; {1,3}; {1,4}; {1,3,4}; 4
93. IX; {2}; {1,2}; {2,3}; {1,2,3}; 4
94. IX; {2}; {1,2}; {2,4}; {1,2,4}; 4
95. IX; {2}; {2,3}; {2,4}; {2,3,4}; 4
96. IX; {3}; {1,3}; {2,3}; {1,2,3}; 4
46
97. IX; {3}; {1,3}; {3,4}; {1,3,4}; 4
98. IX; {3}; {2,3}; {3,4}; {2,3,4}; 4
99. IX; {4}; {1,4}; {2,4}; {1,2,4}; 4
100. IX; {4}; {1,4}; {3,4}; {1,3,4}; 4
101. IX; {4}; {2,4}; {3,4}; {2,3,4}; 4
Appendix H. Data File Fields and Recalculation Log Caliber
The field structures of the two reading JSON and cross JSON are shown in the table
below. The total field ’total’ represents the number of valid four deficient families;
Counts are nine types of counts; J-by_type is a list of nine categories of j values; By_j
is the number of families grouped by the value of j; The budget is 2n −4; Budget-count
_four_missing is the number of families with four vacancies within the budget;
Budgetmax_j_mang_four_missing is the maximum value of j that has occurred within
the budget (for verification purposes only, does not mean that all of these families meet
the budget). The geometric fields are divided into three blocks: base, tangent, and
generic, which respectively record the determinant statistics, weights, and capacities of
the initial configuration, tangential perturbation, and general position perturbation.
Table H.1: Main Fields of the Reading JSON Files
File
Field
Meaning
Value in this paper
readings_main.json
enumerations.n.total
Total number of
four-deficient families for n
101, 355, 915
readings_main.json
enumerations.n.counts
Nine-class counts
Counting table
readings_main.json
enumerations.n.j_by_type
Nine-class j-values
j-value table
readings_main.json
geometry.tangential.det
Tangential determinant
statistics
pure = 2, mixed = 0
readings_main.json
geometry.tangential.capacity
Tangential capacity
4
readings_main.json
geometry.generic.det
General-position
determinant statistics
all_four_zero = 0
readings_main.json
geometry.generic.capacity
General-position capacity
3
cross_check.json
total / passed / failed
Cross-comparison counts
68 / 68 / 0
The caliber of the recalculation log is as follows: LSN and STDerr are saved as they are
in main_sttdOut.exe and independent_sttdOut.exe; Exit code is 0; JSON is stored on
the disk with secure_ascii=False and sort_keys=True; The script hash is calculated by
hashlib.sha256 on the file byte stream, and the results are written in the file-hash table
and the build output. The elapsed_sec field in the main script only records the time
spent on a single run and is not used as a mathematical reading; Cross comparison does
not compare time-consuming or specific values of the smallest non-zero determinant
(due to different geometric parameters), only comparing structural quantities that are
independent of the parameters.
The log caliber in this section ensures that all six machine inspection items are
complete: the tool version is Python 3.13.16; The command consists of three Python
calls; The input includes nine types of definitions, four deficient enumeration, and
rational parameters; Output as three JSON files; The log consists of the std out/str file
and exit code; It is determined that the 68 items in cross_check. json are consistent.
All numbers are backfilled from the script JSON to the build script, and then written
into a Word table without manually filling in the count.
47
Appendix I. Duplicate Parts, Readings, and Hashes
The three recalculation materials for this article are submitted along with the
manuscript: the recalculation script recheck-QRF.by, the reading ledger
readings-QRF.csv, and the reading theorem correspondence in Table I.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
number, and readings without a corresponding theorem will not be recorded.
Table I.1: Correspondence between Readings and Theorems
Reading
Value
Theorem
How to read
N = 4, total
four-deficient closed
families
101
4.1
Complete enumeration of all 215
empty-set families, followed by closure
and size-12 filtering
N = 4, counts of the
nine standard classes
I: 1; II: 12; III: 12; IV: 12; V: 12; VI:
12; VII: 24; VIII: 4; IX: 12
4.1, 4.2
Classify by missing singletons,
overlapping pairs, and triples; the
nine classes total 101
N = 4, j-values of the
nine classes
I: 6; II: 6; III: 6; IV: 5; V: 5; VI: 6;
VII: 6; VIII: 6; IX: 4
4.3
Determine join-irreducibles by
definition; agrees with 5n −14,
4n −10, 3n −7, 3n −6, 2n −2, 2n −4
at n = 4
Table I.2: Hashes of Complex Components
File
Content
First 12 hex digits of SHA-256
recheck-QRF.py
Recalculation script for this
paper
12fba9022054
readings-QRF.csv
Reading ledger for this paper
18f93642e187
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table I.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
48
