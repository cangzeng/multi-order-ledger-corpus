Multi-Order Ledger D: Decision Criteria and
Combinatorial Enumeration of Three-Order
Branching
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 25, 2026
Abstract
This article studies the monotonic subsequence, truth vector distribution,
Kendall distance, and majority relation count of three linear orders. Firstly, the
labeling method is used to prove that the Erd ő s – Szekeres product bound LIS
(π) · LDS (π) ≥m, so that any two m-variable linear orders must be in the same
or opposite direction on a subset of at least ceil (sqrt m), and the block wise
decreasing arrangement is used to illustrate that the lower bound is tight at m=k
2. Secondly, for independent uniform random three orders, it is proved that the
eight truth vectors on a single pair of elements have equal probabilities, and the
exact probabilities of the three orders being different from each other are given as
p=1-3/m! +2/(m!)2; The constant vector probability of fixed ordered pairs under
different pairwise conditions is reduced to 1/10. Subsequently, it is proven that the
Kendall distance sum of any three orders does not exceed 2C (m, 2), the minimum
distance does not exceed floor (2C (m, 2)/3), and the time bound is reachable
when m=3. Finally, a precise enumeration of 13824 profiles with four candidates
and three voters was conducted: there were 12288 Condorcet winners (8/9), 11472
passes, 2352 including the third ring, and 1536 no winners; And give seven
weighted checks based on the fixed candidate winner probability of 2/9 calculated
by the opponent.
Keywords: three-way fork; Erd ő s – Szekeres theorem; Kendall distance; Most
relationships; Condorcet winner; Finite enumeration
1
Introduction
Three linear orders on the same finite set can be fully recorded using a pair wise three
bit vector. In the second article, it has been proven that three partial orders have a
common linear extension if and only if the graph is acyclic. The truth vector can take
all eight values of {0,1} ^ 3 on a single pair of elements, and three pairwise different
linear orders must fork at some pair of elements. The bifurcation disorder logarithm is
at least ceil (log_2 m), and there are exactly 12 profiles in the three candidate three
voter majority cycle. On top of these accounting tools, this article turns to three
1
previously unexplored combinatorial problems: how many subsets of two linear orders
are consistent in the same or opposite direction, how the truth vectors of random three
orders are distributed with pairwise different probabilities, and what are the precise
readings of the pairwise distance between three orders and the four candidate majority
relationship.
The first question is given by the Erd ő s – Szekeres theorem: Write the second linear
order relative to the first as permutation, where the common ordered subsequence in the
same direction is the increasing subsequence of permutation, and the opposite common
ordered subsequence corresponds to the decreasing subsequence; Any arrangement of
length (r-1) (s-1)+1 must have an increasing column of length r or a decreasing column
of length s. Taking r=s, any two m-variable linear orders must be in the same direction
on a subset of size at least ceil (sqrt m), or in the opposite direction on a subset of the
same size; The block permutation (k, k-1,..., 1, 2k,..., k+1,...) has the longest increment
and the longest decrement exactly k when m=k 2, so the lower bound cannot be reduced
at the perfect square number. This article will write these two theorems as Theorem 1
and Theorem 2, and provide item by item numbered proofs that do not rely on tables.
The second issue is the precise distribution of random third-order. A fixed pair of
elements a̸ = b, each linear order is independent and uniform, so the probability of a
before b in each order is 1/2. The three coordinates are independent, so each of the
eight truth vectors appears as 1/8; The total probability of the constant vectors (0,0,0)
and (1,1,1) is 1/4. Furthermore, the count for each pair of three orders is m! (m! -1)
(m! -2), and when m=3, it is 120/216=5/9. These are Theorem 3.
The third question combines the distances of the three sequences. Kendall distance
records how many unordered pairs have opposite directions between two orders. For any
three linear orders, fix an unordered pair {a, b}: the directional positions of the three
orders on this pair have only two values, and according to the drawer principle, at least
two orders are in the same direction. Therefore, the contribution of the distance of the
three pairs on this pair can only be 0 (all three orders are in the same direction) or 2
(one order is opposite to the other two orders), and cannot be 1 or 3. So the sum of
three pairs of distances is equal to twice the number of "non identical element
logarithms", at most 2C (m, 2); The minimum distance between the three pairs is at
most floor (2C (m, 2)/3). When m=3, take three loop sequences 123, 231, and 312, and
all three pairs of distances are equal to 2, reaching the upper bound. This is Theorem 4.
The fourth issue is the majority relationship between the four candidates and three
voters. The second article has obtained a cycle ratio of 12/216 for the three candidates;
This article enumerates 13824 profiles of four candidates one by one and verifies them
with the manually calculated "probability of fixed candidate being the Condorcet
winner": fixed candidate a has k_1, k_2, and k_3 opponents ranked after it in three
independent rankings, and k_i is independent and uniform to {0,1,2,3}; Require each
opponent to be ranked after ’a’ in at least two rounds of sorting. Sum up the seven
categories of multiple integrals of ’k’ to obtain 2/9. The four candidates are mutually
exclusive, so the probability of a Condorcet winner is 4 × 2/9=8/9, with a count of
12288. Further enumeration yields the transitive majority relationship 11472 and the
containing three rings 2352, which are decomposed into containing exactly one ring
1632 and containing exactly two rings 720. These are Theorem 5.
Full text arrangement: Section 2 defines linear order, common ordered sub columns,
Kendall distance, and majority relationships; Section 3: Proving the Erd ő s – Szekeres
lower bound and compactness; Section 4 presents the random three order distribution
2
and pairwise different probabilities; Section 5: Proving the Third Order Distance and
Boundary; Section 6 presents four alternative enumeration theorems and their manual
verification; Section 7 discusses boundaries; The appendix provides an enumeration of
four sets, code, new theorem registration form, cross article self check form, P/S/U
ledger, symbol table, and item by item verification details.
Three-order branching decision diagram
Three-order input
Branch criterion
Admissible branch
Combinatorial
count
A three-order configuration branches according to ex-
plicit criteria, and each admissible branch is counted exactly.
• orders
• criterion
• branch
• count
Figure 1: A three-order configuration branches according to explicit criteria, and each admissible
branch is counted exactly.
2
Definitions and Symbols
Definition 2.1 (Linear Order and Arrangement) The linear order ≤of a finite set X is a
reflexive, antisymmetric, transitive, and complete binary relationship. After fixing X=
{1,..., m}, the linear order corresponds one-to-one with the arrangement π=(π (1),..., π
(m)): π (i) represents the i-th smallest element; Also note that x<_ {π} y is only when
π ^ {-1} (x)<π ^ {-1} (y).
Definition 2.2 (Common Ordered Sub Column) Two linear orders L_1 and L_2 are in
the same direction on the subset S ⊆X. If there are enumerations s_1,..., s_t such that
s_1<_ {L_1}<_ {L_1}s_t And s_1<_ {L_2}<_ {L_2}s_t Let t be the length of a
common ordered sub column in the same direction. If L_2 is written as arranged π
relative to L_1, then the common ordered subsequence in the same direction is the
increasing subsequence of π, and the maximum length is denoted as LIS (π). Similarly,
if s_1<_ {L_1}<_ {L_1}s_t And s_t<_ {L_2}<_ {L_2}s_1 , called reverse
common ordered subsequence, with the maximum length denoted as LDS (π).
Definition 2.3 (Kendall distance): The Kendall distance d (L, L ’) between two linear
orders L, L’ is the number of unordered pairs {x, y} (x̸ = y) that make the two orders
opposite in direction. If L ’relative to L is written as permutation π, then d (L, L’)=inv
(π), which is the inverse logarithm of π.
Definition 2.4 (Majority Relations and Condorcet Winners) Three linear orders L_1,
L_2, and L_3 define the majority relationship a ≻_ m b (a̸ = b) on X if and only if at
least two i satisfy a<_ {L_i}b A is called the Condorcet winner, if there is a ≻M b for
3
all b̸ = a. Most relationships are completely and asymmetrically directed competitive
graphs; It may not necessarily be transmitted.
Definition 2.5 (Three Order Truth Vector) for ordered pairs (a, b), where τ (a, b)=(1_
{a)<_ {L_1}b },1_{a<_ {L_2}b },1_{a<_ {L_3}b }∈{0,1} ^ 3. For a̸ = b,
because every linear order holds exactly one direction, τ(a,b)+τ(b,a)=(1,1,1).
3
Erd ő s – Szekeres lower bound and compactness
Theorem 1 (Erd ő s – Szekeres unitary subsequence lower bound) states that for any two
linear orders L_1 and L_2 of m elements, there must exist subsets of size at least ceil
(sqrt m) on which the two orders are in the same direction, or subsets of size at least ceil
(sqrt m) on which the two orders are in opposite directions. Equivalently, each m-term
permutation π satisfies LIS (π) · LDS (π) ≥m, thus max (LIS, LDS) ≥ceil (sqrt m).
[ Verified ]
The meaning of saving: The product of the increasing and decreasing sub column
lengths of any m item arrangement is at least m, so at least one of the single sub
column lengths reaches ceil (sqrt m); In geometry, two orders must be in the same
direction or opposite direction on a certain subset, which can be easily misunderstood
as: misreading the lower bound of max (LIS, LDS) as the lower bound of a single LIS,
or assuming that any two orders always have a common sub column of the same length
in the same direction.
Prove that L2 is relative to L1 in the arrangement π=(p1,..., psum), where psui is the
position of the i-th smallest element in L1 in L2. For each position i, let a_i be the
longest increasing subsequence length ending in i (in p1,..., psui), and d_i be the
longest decreasing subsequence length ending in i. Assumption: For i̸ = j, ordered pairs
(a_i, d_i) are different from each other. In fact, if i<j: when psui<pjj, concatenating
pjj after an increasing subsequence ending in i of length a_i results in an increasing
subsequence ending in j. Therefore, a_j ≥a_i+1, and a_i<a_j; When p-ai>p-aj,
concatenate p-aj with a decreasing subsequence ending in i of length d_i to obtain a
decreasing subsequence ending in j. Therefore, d_j ≥d_i+1, and d_i<d_j. Therefore,
mapping i 7→(a_i, d_i) to m different pairs of positive integers. Let A=max_i a_i=
LIS (π), D=max_i d_i=LDS (π), then all (a_i, d_i) fall within the A · D grid points
of {1,..., A} × {1,..., D}, so m ≤A · D. So max (LIS, LDS) 2 ≥LIS · LDS ≥m, that is,
max (LIS, LDS) ≥ceil (sqrt m); When LIS reaches this lower bound, it obtains a
common ordered subsequence in the same direction, and when LDS reaches it, it
obtains a common ordered subsequence in the opposite direction. Certificate completed.
Theorem 2 (compactness of lower bound): Let k ≥1 and m=k ^ 2. There exists a
linear order L_1, L_2 of m elements, such that LIS=LDS=k, meaning that both the
longest common ordered subsequence in the same direction and the longest common
ordered subsequence in the opposite direction are exactly k. Therefore, the lower bound
ceil (sqrt m) of max (LIS, LDS) in Theorem 1 cannot be reduced at the perfect square
number.
[ Verified ]
The meaning of saving: The block wise decreasing arrangement of m=k 2 makes LIS=
LDS=k. Therefore, the unified bound of ceil (sqrt m) in Theorem 1 cannot be reduced
at the perfect square number, which is easily misinterpreted as: taking the length of the
common sub column in the same direction as k (in reality, LIS=k and LDS=k
4
correspond to the same direction and opposite direction, respectively).
Prove that the arrangement of π is sequentially arranged by k decreasing blocks of
length k: π=(k, k −1,..., 1, 2k, 2k −1,..., k+1,..., k ^ 2, k ^ 2 −1,..., k ^ 2 −k+1).
Equivalently, block r is (rk, rk −1,..., (r −1) k+1), r=1,..., k. Longest increasing
subsequence: Strictly decreasing within a block, so the increasing subsequence takes at
most one element in each block; Cross block increases by block number, and any
element taken forms an increasing subsequence, so LIS=k. Longest decreasing
subsequence: All k elements within the block themselves decrease, so LDS ≥k; If the
decreasing subsequence jumps from block r to a later block s>r, then all elements of
block r are smaller than all elements of block s and arranged from left to right in the
block, and the values must rise. Therefore, the decreasing subsequence cannot cross
blocks, and LDS ≤k. So LIS=LDS=k. The two linear orders corresponding to this
arrangement are the natural order of L_1 and the π rank order of L_2, with the
longest common ordered sub columns in both directions being k.
π = (k,k-1,. . . ,1, 2k,2k-1,. . . ,k+1, . . . , k^2,k^2-1,. . . ,k^2-k+1).
Equivalently, block r is (rk, rk-1,..., (r-1) k+1), r=1,..., k. Longest increasing
subsequence: Strictly decreasing within a block, so the increasing subsequence takes at
most one element in each block; Cross block increases by block number, and any
element taken forms an increasing subsequence, so LIS=k. Longest decreasing
subsequence: For any decreasing subsequence, the block number where its elements are
located changes from left to right; If jumping from block r to a later block s>r, there
must be a numerical increase (because the elements of block r are all smaller than those
of block s and arranged in block order from left to right), so the decreasing subsequence
cannot cross blocks and can only be all within one block, with a maximum length of k.
All k elements within the block themselves decrease, so LDS=k. So LIS · LDS=k ^ 2=
m, both sides are exactly k. The two linear orders corresponding to this arrangement
are the natural order of L_1 and the π order of L_2, with the longest common ordered
subsequence being k. That’s it.
Inference 3.1 (reverse order) If L_2 is the complete reverse of L_1, then LIS=1 and
LDS=m. The longest common ordered subsequence in the same direction is only 1, but
there exists a reverse common ordered subsequence of length m. Therefore, max (LIS,
LDS)=m, and the product equation of Theorem 1 is equal.
[ Verified ]
The meaning of saving: When L_2 is the complete reverse order of L_1, the longest
common sub column in the same direction is only 1, but the length of the reverse
common sub column is m. Max (LIS, LDS)=m/is easily misunderstood as:
understanding "the existence of a common ordered sub column" as having a length of
at least ceil (sqrt m) in the same direction.
Prove that when L_2 is the complete reverse order of L_1, the relative order of any two
different elements in L_1 and L_2 is opposite, so there is no common ordered sub
column of length 2 in the same direction, LIS=1; And all m elements increase in L_1
and decrease in L_2 to give a reverse common ordered subsequence of length m, which
cannot exceed m, so LDS=m. The product 1 · m=m, the product equation of Theorem
1 is equal. Certificate completed.
5
Enumeration of three-order branches
Finite data
Branch types
Recurrence
Closed count
All branch types are enumerated by a finite recurrence,
yielding closed-form counts for the admissible cases.
• data
• types
• recurrence
• formula
Figure 2: All branch types are enumerated by a finite recurrence, yielding closed-form counts
for the admissible cases.
4
The true value distribution of 4 random three orders and
their pairwise different probabilities
Theorem 3 (Accurate Distribution of Random Third Order): Let L_1, L_2, and L_3
be independent uniform random linear orders on X, | X |=m, and a̸ = b is fixed.
( ’1’ ) τ (a, b) is uniformly distributed on the eight vectors of {0,1} ^ 3, with a
probability of 1/8 for each vector; The total probability of the constant vectors (0,0,0)
and (1,1,1) is 1/4.
( ’2’ ) The probability that the three orders are different from each other is
p_m = 1 - 3/m! + 2/(m!)^2,
Corresponding to count m! (m! -1) (m! -2). When m=3, p_3=5/9, count 120; When
m=2, p2=0 (there are only two linear orders, not three that are different from each
other).
[ Verified ]
The meaning of preservation: eight truth vectors with equal probability on fixed
ordered pairs of random three orders; The exact probability of the three orders being
different from each other is psum=1-3/m! +2/(m!) 2/is easily misinterpreted as:
treating the three sequences as independent in each direction, or ignoring the
probability of zero when m=2.
Prove (1) that for any two different elements a, b, in a uniform random linear order, the
probability of a before b is 1/2 (symmetric with b before a). The three orders are
independent, so the three indicators are independent and take 0 and 1 as 1/2 each. The
probability of all eight vectors is (1/2) ^ 3=1/8. The total of two types of constant
vectors is 2/8=1/4.
( ’2’ ) Count according to ordered triplets (L_1, L_2, L_3). The total number is (m!)
^ 3. Requirement for pairwise differences: L_1 can take m! Species; L_2 cannot be
equal to L_1, there are m! -1 types; L_3 cannot be equal to the first two, there are m!
-2 types. Therefore, the count is m! (m! -1) (m! -2), and the probability is (m! -1) (m!
6
-2)/(m!) ^ 2=1-3/m! +2/(m!) ^ 2. When m=3, 6 × 5 × 4/216=120/216=5/9; When
m=2, m!=2, product 2 × 1 × 0=0. Certificate completed.
Proposition 4.1 (Conditional Probability): Under the condition of m=3 and the three
orders are different from each other, the constant vector probability of a fixed directed
pair (a, b) is 1/10, and the non constant vector probability is 9/10.
[ Verified ]
The meaning of preservation: In 120 ordered triplets with m=3 and different three
orders, the constant vector probability of fixed ordered pairs is 1/10, and the total
probability of extraordinary vectors is 9/10. It is easy to misunderstand as: mixing the
conditional probability of 1/10 with the unconditional probability of 1/4, or treating
symmetry as eight vector conditions with equal probability.
Prove that there are a total of 120 ordered triplets in three pairwise different linear
orders. Take τ (a, b)=(1,1,1), requiring all three orders to place a before b, and the
three orders are different from each other; There are exactly 3 linear orders of a before b
among the 3 elements, and there are 6 ordered triplets from these 3 that are pairwise
different; Similarly, there are 6 cases where τ=(0,0,0). So there are a total of 12
constant vectors, with a probability of 12/120=1/10; The remaining 108 profiles are non
normal vectors with a probability of 9/10. The conditional distribution is different from
the unconditional 1/4, indicating that the "pairwise difference" condition makes the
constant vector sparse.
5
The sum of three order distances and the minimum distance
boundary
Theorem 4 (Triple Order Kendall Distance and Boundary): Let L_1, L_2, and L_3 be
three linear orders on X, | X |=m. Let d_12=d (L_1, L_2), d_13=d (L_1, L_3),
d_23=d (L_2, L_3). then
( ’1’ ) For each unordered pair {a, b}, the sum of the indicators d_12, d_13, d_23 on
that pair is 0 or 2; Therefore, d_12+d_13+d_23 is even and does not exceed 2C (m, 2).
( ’2’ ) Min (d_12, d_13, d_23) ≤floor (2C (m, 2)/3).
( ’3’ ) When m=3, the upper bound 2 can be reached: the distances between the three
cyclic orders 123, 231, and 312 are all equal to 2.
[ Verified ]
The meaning of saving: The sum of three pairs of Kendall distances for any three linear
orders is even and does not exceed 2C (m, 2), and the minimum distance does not
exceed floor (2C (m, 2)/3). It is easy to misunderstand as: treating the average upper
bound (2/3) C (m, 2) as a random expectation, or generalizing the reachability of m=3
to all m.
Prove (1) that for a fixed disorder pair {a, b}, each of the three linear orders gives a
directional bit, denoted as ϵ _1, ϵ _2, and ϵ _3 ∈{0,1}, where 1 represents a reference
direction (such as a before b). Among the three pairs of distances, d_12 contributes 1 if
and only if ϵ _1̸ = ϵ _2; The contribution of d_13 is 1 if and only if ϵ _1̸ = ϵ _3; The
contribution of d_23 is 1 if and only if ϵ 2̸ = ϵ 3. At least two of the three binary
vectors are the same (drawer principle), and if they are all the same, they contribute 0;
If two individuals are the same and one is different, then the other two individuals
contribute 1 each, totaling 2. It is impossible to contribute 1 or 3. So the total is 2 × N,
7
where N is an unordered logarithm with three different bits, 0 ≤N ≤C (m, 2).
( ’2’ ) The sum of the three is ≤2C (m, 2), so the minimum value is ≤mean value ≤
2C (m, 2)/3; Since the distance is an integer, min≤floor(2C(m,2)/3).
( ’3’ ) For m=3, C (3,2)=3, upper bound floor (2)=2. Take L_1=(1,2,3), L_2=(2,3,1),
L_3=(3,1,2). Pair wise calculation: L_1 and L_2 are reversed on {1,2} and {1,3}, with
a distance of 2; L_1 and L_3 are opposite on {1,3} and {2,3}, with a distance of 2; L_2
and L_3 are opposite on {1,2} and {2,3} ({1,3} in the same direction), with a distance
of 2. Therefore, all three are equal to 2, and the equal sign holds. Certificate completed.
Inference 5.1 (Average Distance) According to Theorem 4, the sum of three pairs of
distances is at most 2C (m, 2), so the average of three pairs of distances is at most (2/
3) C (m, 2). The expected pairwise distance of a random triplet is C (m, 2)/2, which is
less than the deterministic upper bound; When m=3, the upper bound is reached by
the cyclic order, and generally the reachability of m is not included in the assertions of
this article.
[ Verified ]
The meaning of preservation: The average upper bound of the three pairs of distances is
(2/3) C (m, 2), which is higher than the expected random two order distance C (m, 2)/
2; The upper bound is reached at m=3, but generally the reachability of m is not
included in the assertions of this article/it is easily misinterpreted as: treating the
average upper bound as a tight bound, or treating the random expectation as a
deterministic upper bound.
Prove by Theorem 4, d_12+d_13+d_23≤2C(m,2), The average distance obtained by
dividing both sides by 3 is ≤(2/3) C (m, 2). For independent and uniform random two
orders, the two directions on each unordered pair appear at 1/2 each, so the expected
contribution of the pair is 1/2. Summing up the expected distance between the random
two orders is C (m, 2)/2; Because C (m, 2)/2 ≤(2/3) C (m, 2) and strictly less than
when m ≥2, the expected average distance of the random third-order is also strictly
less than this upper bound. When m=3, the cycle order reaches the upper bound, and
generally the reachability of m is not within the scope of the assertion in this article.
Certificate completed.
6
Accurate readings of the majority relationship between four
candidates and three voters
Definition 6.1 (Four alternative profiles) X={1,2,3,4}, linear sequence total 4! =24 of
them. The three voter profiles are ordered triplets (L_1, L_2, L_3), totaling 13824.
Define the majority relationship ≻_S for each profile and state that its propagation
does not exist in the three loops of a ≻_S b ≻_S c ≻_S a.
Theorem 5 (exact enumeration of four alternative three voters) on all 13824 profiles:
( ’1’ ) The number of profiles with Condorcet winners is 12288, with a probability of 8/
9; The probability of fixed candidate a becoming the Condorcet winner is 2/9, and the
four candidate events are mutually exclusive.
( ’2’ ) The number of profiles transmitted by most relationships is 11472, with a
probability of 239/288; The number of profiles containing three rings is 2352, with a
probability of 49/288. Among those containing three rings, there are 1632 that contain
exactly one ring, and 720 that contain exactly two rings; The transmitter contains
8
11472 three rings with zero.
( ’3’ ) The number of profiles without Condorcet winners is 1536, with a probability of
1/9; Among them, there are 816 cases with one triple ring but no winner, and 720 cases
with two triple rings.
[ Verified ]
The meaning of saving: Among the 13824 profiles of the four candidates and three
voters, there are 12288 Condorcet winners, 11472 passes, 2352 with three rings, and
1536 no winners. This can be easily misinterpreted as treating "with three rings" and
"without Condorcet winners" as the same event, or directly extending 1/18 of the three
candidates to the four candidates.
Prove (1) that candidate a is fixed. For the i-th voter, let k_i be the number of
candidates ranked after a, and k_i ∈{0,1,2,3} be independent and uniform, because a
has a uniform ranking in the random arrangement. Given k_i, the subset consisting of
k_i candidates ranked after a is uniformly selected from the other three candidates. A
becomes the winner of Condorcet if and only if each opponent B appears in at least two
subsets after ’a’. Classified and counted by triplet of k:
(3,3,3): Three subsets are all full, conditional probability 1; K triplet multiplicity 1;
(3,3,2): The first two are all full, and the third one is missing one element, with a
conditional probability of 1; K triplet has a multiplicity of 3;
(3,3,1): Two full conditions, conditional probability 1; K triplet has a multiplicity of 3;
(3,3,0): Two full conditions, conditional probability 1; K triplet has a multiplicity of 3;
(3,2,2): Full complement once, two binary sets need to cover the remaining elements,
the missing elements are different, and the conditional probability is 2/3; K triplet has a
multiplicity of 3;
(3,2,1): A ternary set needs to be supplemented once, a binary set needs to be
supplemented with one element, and a binary set needs to be supplemented with that
element. The conditional probability is 1/3; K triplet has a multiplicity of 6;
(2,2,2): Three binary sets each have one missing element, and the three missing
elements must be different from each other, with a conditional probability of 6/27=2/9;
The triplet has a multiplicity of 1.
The probability of each k triplet is 1/4 ^ 3=1/64. The total probability is 1/64
multiplied by [1+3+3+3+3 × (2/3)+6 × (1/3)+1 × (2/9)]=1/64 multiplied by [10+2+
2+2/9]=1/64 multiplied by [126/9+2/9]=128/(576)=2/9. The four candidates are
mutually exclusive (strict majority cannot allow two people to win the same opponent
at the same time), so there is a probability of a winner of 4 × 2/9=8/9, with a count of
13824 × 8/9=12288.
( ’2’ ) (3) Use an exhaustive program to check each of the 6 pairs of majority directions
and 4 triplets of each profile one by one, and obtain the values of 11472, 1632 for the
first and third rings, and 720 for the second and third rings; Total 11472+1632+720=
13824. The number of no winners is 13824-12288=1536; An exhaustive list of 1536 non
winners, including 816 from the first three rings and 720 from the second three rings, is
obtained by cross classification based on whether there are winners or not; Among the
winners, there are exactly one third ring 816 and zero third ring 11472, totaling 12288.
The exhaustive code can be found in Appendix B, and the predicate and four piece set
can be found in Appendix A. The manual calculation part (1) is consistent with the
exhaustive result. Certificate completed.
Note 6.2: There are more 2352 profiles with three rings in this theorem than 1536
without a winner, because some profiles have both Condorcet winners and form three
9
rings between the other three candidates (816). Therefore, ’most relationships have
loops’ and’ no Condorcet winner ’are not the same condition; This is particularly
important when there are four or more candidates, and when there are three
candidates, the two are equivalent. The three candidate reading 12/216 in the second
article is a special case of the three candidates in this article, and the four candidate
reading 2352/13824=49/288 is a new finite reading.
[ Verified ]
The meaning of saving: there are 2352 profiles with three rings more than 1536 profiles
without a winner, because 816 profiles have both Condorcet winners and loops between
the other three candidates, which can be easily misinterpreted as mixing up profiles with
no winners or assuming that the two are still equivalent when there are four candidates.
Prove from Theorem 5 (2) (3) that there are 2352 profiles with three rings and 536
profiles without winners, with 1632+720=2352 and 816+720=1536, respectively; There
are 816 profiles with a winner and one third ring, so the number of profiles with three
rings is 816 more than the number of profiles without a winner. There are 720 profiles
containing two three rings and no winner, both belonging to two categories; When there
are three candidates, three rings are equivalent to no winner (12/216=1/18), and this
equivalence becomes invalid when there are four candidates. Certificate completed.
7
Discussions and Boundaries
Theorems 1 and 2 provide length rulers for two ordered identical subsets in the same or
opposite direction: the lower bound ceil (sqrt m) is derived from the product LIS · LDS
≥m, and compactness is achieved by block wise decreasing arrangement. This turns
the qualitative problem of "whether three orders are the same" into a quantitative
problem of "at least on what subset are any two orders consistent in the same or
opposite direction; When m is very large, only sqrt m can be guaranteed, indicating
that relying solely on pairwise public chains cannot restore complete order.
Theorem 3 states that the three bit vectors of a random trinode on a single pair of
elements have no bias; But the condition ’three orders are different from each other’ will
reduce the probability of a constant vector from 1/4 to 1/10 (m=3). This conditional
probability, together with the distance and bound of Theorem 4, indicates that
bifurcations between three orders can be sparse at the element pair level, but the
pairwise differences in the overall order will force enough pairs to have directional
differences. The statistical modeling of sorted data can be found in [5].
Theorem 5 only exhaustively applies to m=4 and three voters; Do not extrapolate to m
≥5 or the number of voters ≥4. The manual calculation only covers the probability of
Condorcet winning, and the transitive number and tricyclic number depend on the
exhaustive program; The code is executed using exact integer operations without
random sampling. There is currently no closed form for the majority relationship count
of m ≥5, and this article does not claim it.
The complex calculation, reading ledger, and hash of this article are concentrated in
Appendix I: Table I.1, where each row corresponds to a numbered statement above.
Table 3 provides the first twelve digits of SHA256 for the two files, and Table I.2
summarizes the verification results line by line. Any assertion that has not been
included in the table is not within the scope of recalculation and is not based on the
recalculation result.
10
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
Theorem 1. Theorem 1 (Erd ő s – Szekeres unitary subsequence lower bound) states
that for any two linear orders L_1 and L_2 of m elements, there must exist subsets of
size at least ceil (sqrt m) on which the two orders are in the same direction, or subsets
of size at least ceil (sqrt m) on which the two orders are in opposite directions.
Equivalently, each m-term permutation π satisfies LIS (π) · LDS (π) ≥m, thus max
(LIS, LDS) ≥ceil (sqrt m).; [ Verified ]; Erd ő s – Szekeres lower bound and
compactness; The meaning of saving: The product of the increasing and decreasing sub
column lengths of any m item arrangement is at least m, so at least one of the single
sub column lengths reaches ceil (sqrt m); In geometry, two orders must be in the same
direction or opposite direction on a certain subset, which can be easily misunderstood
as: misreading the lower bound of max (LIS, LDS) as the lower bound of a single LIS,
or assuming that any two orders always have a common sub column of the same length
in the same direction.
Theorem 2. Theorem 2 (compactness of lower bound): Let k ≥1 and m=k ^ 2. There
exists a linear order L_1, L_2 of m elements, such that LIS=LDS=k, meaning that
both the longest common ordered subsequence in the same direction and the longest
common ordered subsequence in the opposite direction are exactly k. Therefore, the
lower bound ceil (sqrt m) of max (LIS, LDS) in Theorem 1 cannot be reduced at the
perfect square number.; [ Verified ]; Erd ő s – Szekeres lower bound and compactness;
The meaning of saving: The block wise decreasing arrangement of m=k 2 makes LIS=
LDS=k. Therefore, the unified bound of ceil (sqrt m) in Theorem 1 cannot be reduced
at the perfect square number, which is easily misinterpreted as: taking the length of the
common sub column in the same direction as k (in reality, LIS=k and LDS=k
correspond to the same direction and opposite direction, respectively).
Inference 3.1. Inference 3.1 (reverse order) If L_2 is the complete reverse of L_1,
then LIS=1 and LDS=m. The longest common ordered subsequence in the same
direction is only 1, but there exists a reverse common ordered subsequence of length m.
Therefore, max (LIS, LDS)=m, and the product equation of Theorem 1 is equal.; [
Verified ]; Erd ő s – Szekeres lower bound and compactness; The meaning of saving:
When L_2 is the complete reverse order of L_1, the longest common sub column in the
same direction is only 1, but the length of the reverse common sub column is m. Max
(LIS, LDS)=m/is easily misunderstood as: understanding "the existence of a common
ordered sub column" as having a length of at least ceil (sqrt m) in the same direction.
Theorem 3. Theorem 3 (Accurate Distribution of Random Third Order): Let L_1,
L_2, and L_3 be independent uniform random linear orders on X, | X |=m, and a̸ = b
is fixed. ( ’1’ ) τ (a, b) is uniformly distributed on the eight vectors of {0,1} ^ 3, with a
probability of 1/8 for each vector; The total probability of the constant vectors (0,0,0)
and (1,1,1) is 1/4. ( ’2’ ) The probability of the three orders being different from each
11
other is psum=1-3/m! +2/(m!) ^ 2, corresponding to counts m! (m! -1) (m! -2). When
m=3, p_3=5/9, count 120; When m=2, p2=0 (there are only two linear orders, not
three that are different from each other).; [ Verified ]; The true value distribution of
random third-order and pairwise different probabilities; The meaning of preservation:
eight truth vectors with equal probability on fixed ordered pairs of random three orders;
The exact probability of the three orders being different from each other is psum=1-3/
m! +2/(m!) 2/is easily misinterpreted as: treating the three sequences as independent
in each direction, or ignoring the probability of zero when m=2.
Proposition 4.1. Proposition 4.1 (Conditional Probability): Under the condition of
m=3 and the three orders are different from each other, the constant vector probability
of a fixed directed pair (a, b) is 1/10, and the non constant vector probability is 9/10.; [
Verified ]; The true value distribution of random third-order and pairwise different
probabilities; The meaning of preservation: In 120 ordered triplets with m=3 and
different three orders, the constant vector probability of fixed ordered pairs is 1/10, and
the total probability of extraordinary vectors is 9/10. It is easy to misunderstand as:
mixing the conditional probability of 1/10 with the unconditional probability of 1/4, or
treating symmetry as eight vector conditions with equal probability.
Theorem 4. Theorem 4 (Triple Order Kendall Distance and Boundary): Let L_1,
L_2, and L_3 be three linear orders on X, | X |=m. Let d_12=d (L_1, L_2), d_13=d
(L_1, L_3), d_23=d (L_2, L_3). Then (1) for each unordered pair {a, b}, the sum of
the indicators d_12, d_13, d_23 on that pair is 0 or 2; Therefore, d_12+d_13+d_23
is even and does not exceed 2C (m, 2). ( ’2’ ) Min (d_12, d_13, d_23) ≤floor (2C (m,
2)/3). ( ’3’ ) When m=3, the upper bound 2 can be reached: the distances between the
three cyclic orders 123, 231, and 312 are all equal to 2.; [ Verified ]; Sum of Three
Sequence Distances and Minimum Distance Boundary; The meaning of saving: The
sum of three pairs of Kendall distances for any three linear orders is even and does not
exceed 2C (m, 2), and the minimum distance does not exceed floor (2C (m, 2)/3). It is
easy to misunderstand as: treating the average upper bound (2/3) C (m, 2) as a
random expectation, or generalizing the reachability of m=3 to all m.
Inference 5.1. Inference 5.1 (Average Distance) According to Theorem 4, the sum of
three pairs of distances is at most 2C (m, 2), so the average of three pairs of distances is
at most (2/3) C (m, 2). The expected pairwise distance of a random triplet is C (m, 2)/
2, which is less than the deterministic upper bound; When m=3, the upper bound is
reached by the cyclic order, and generally the reachability of m is not included in the
assertions of this article.; [ Verified ]; Sum of Three Sequence Distances and Minimum
Distance Boundary; The meaning of preservation: The average upper bound of the
three pairs of distances is (2/3) C (m, 2), which is higher than the expected random two
order distance C (m, 2)/2; The upper bound is reached at m=3, but generally the
reachability of m is not included in the assertions of this article/it is easily
misinterpreted as: treating the average upper bound as a tight bound, or treating the
random expectation as a deterministic upper bound.
Theorem 5. Theorem 5 (exact enumeration of four alternative three voters) on all
13824 profiles: (1) The number of profiles with Condorcet winners is 12288, with a
probability of 8/9; The probability of fixed candidate a becoming the Condorcet winner
is 2/9, and the four candidate events are mutually exclusive. ( ’2’ ) The number of
profiles transmitted by most relationships is 11472, with a probability of 239/288; The
number of profiles containing three rings is 2352, with a probability of 49/288. Among
those containing three rings, there are 1632 that contain exactly one ring, and 720 that
12
contain exactly two rings; The transmitter contains 11472 three rings with zero. ( ’3’ )
The number of profiles without Condorcet winners is 1536, with a probability of 1/9;
Among them, there are 816 cases with one triple ring but no winner, and 720 cases with
two triple rings.; [ Verified ]; Accurate reading of the majority relationship among four
candidates and three voters; The meaning of saving: Among the 13824 profiles of the
four candidates and three voters, there are 12288 Condorcet winners, 11472 passes, 2352
with three rings, and 1536 no winners. This can be easily misinterpreted as treating
"with three rings" and "without Condorcet winners" as the same event, or directly
extending 1/18 of the three candidates to the four candidates.
Note 6.2. Note 6.2: There are more 2352 profiles with three rings in this theorem than
1536 without a winner, because some profiles have both Condorcet winners and form
three rings between the other three candidates (816). Therefore, ’most relationships
have loops’ and’ no Condorcet winner ’are not the same condition; This is particularly
important when there are four or more candidates, and when there are three
candidates, the two are equivalent. The three candidate reading 12/216 in the second
article is a special case of the three candidates in this article, and the four candidate
reading 2352/13824=49/288 is a new finite reading.; [ Verified ]; Accurate reading of the
majority relationship among four candidates and three voters; The meaning of saving:
there are 2352 profiles with three rings more than 1536 profiles without a winner,
because 816 profiles have both Condorcet winners and loops between the other three
candidates, which can be easily misinterpreted as mixing up profiles with no winners or
assuming that the two are still equivalent when there are four candidates.
Table 1: Table 2 Consistency Check
Check item
Verification method
By criteria
Result
Unified terminology
Full text search: Title of this article
Each proper name is only assigned a
meaning in the symbol table of the first
definition or appendix
through
Complete label
Extract the last label of the numbered
statement item by item
Each one happens to have a family label
through
Complete caliber line
Compare the statements one by one
with the subsequent statements
After each statement, there is a line for
preservation and misinterpretation
through
Ledger coverage
Comparison between the count of the
main text statement and the number
of rows in Table 1
Two numbers are equal
through
Citation reachable
Extract references to numbered entries
from the main text
Find corresponding entries for each
reference
through
Prohibited expression
Retrieve unlabeled theorem statements
Zero hit
through
Table 2: Table 3 Recalculated Parts
file
Content
SHA256 first twelve digits
recheck-QQZ.py
This recalculation script
40589bf3274d
readings-QQZ.csv
This reading ledger
cf40df8ee2ea
Table 1 consists of 9 rows: 9 have been verified. The six items in Table 2 are checked
item by item on the draft document, and the result column is only written as’ passed
’or’ not passed ’, without indicating the degree. The two items in Table 3 are submitted
with the manuscript and are implemented purely in the standard library. The output
ALL PASS at the end of the line indicates approval.
Falsification and correction records
Each line of this record is arranged in three categories: original idea, falsification
method, and assetization direction. Only register ideas that have been actually
overturned or narrowed down; The established conclusions are not included in this list.
13
Assumption: Four candidates have Condorcet winners if and only if the majority
relationship is passed; Inspection: There are 816 profiles outside the ring where there is
a winner but no transmission; Destination: Theorem 5 and Appendix I readings.
Assumption: The proportion of no winners for the three candidates is the same as that
for the four candidates; Inspection: Three candidates 12/216=1/18, four candidates
1536/13824=1/9; Destination: Theorem 5 and Appendix N Example 9 Regression.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] P. Erdős, G. Szekeres, A combinatorial problem in geometry, Compositio
Mathematica 2 (1935), 463–470.
[2] M. G. Kendall, A new measure of rank correlation, Biometrika 30 (1938), 81–93.
[3] M. J. A. N. de Condorcet, Essai sur l’application de l’analyse à la probabilité des
décisions rendues à la pluralité des voix, Imprimerie Royale, Paris, 1785.
[4] K. J. Arrow, Social Choice and Individual Values, Wiley, New York, 1951.
[5] Marden, J. I. Analyzing and Modeling Rank Data. Chapman & Hall, London, 1995.
[6] W. T. Trotter, Combinatorics and Partially Ordered Sets: Dimension Theory,
Johns Hopkins University Press, 1992.
[7] B. A. Davey, H. A. Priestley, Introduction to Lattices and Order, 2nd ed.,
Cambridge University Press, 2002.
[8] D. E. Knuth, The Art of Computer Programming, Volume 3: Sorting and
Searching, 2nd ed., Addison-Wesley, 1998.
[9] H. Moulin, Axioms of Cooperative Decision Making, Cambridge University Press,
1988.
[10] D. Black, The Theory of Committees and Elections, Cambridge University Press,
1958.
[11] Fishburn, P. C. The Theory of Social Choice. Princeton University Press, 1973.
14
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger A:
Incomparability of Multi-Coordinate Partial Orders and Limits of Single-Scalar
Aggregation.” Zenodo. https://doi.org/10.5281/zenodo.25618309
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger B: Partial-Order
Ledgers for Three Precedence Relations and Common Linear Extensions.” Zenodo.
https://doi.org/10.5281/zenodo.25618508
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger C:
Order-Theoretic Tools: Galois Connections, Order Dimension, and Formal Concept
Lattices.” Zenodo. https://doi.org/10.5281/zenodo.25618980
Appendix A. Limited enumeration of four piece sets and item by
item readings
A. 1. Four alternative three voter enumeration (1) Total number of enumeration objects:
X=all linear orders on {1,2,3,4} 4! =24, the total number of ordered profiles with three
voters is 13824. (2) Judgment predicate: The majority relation ≻_ M defines a ≻_ M
b if and only if at least two of the three voters rank a before b; Passing predicate: There
are no three different candidates for a ≻_ M b ≻_ M c ≻_ M a; Condorcet winner
predicate: There exists a such that for all b̸ = a, there exists a ≻_ m b; Triple ring
counting predicate: The number of four ternary subsets that satisfy a ≻_ M b ≻_ M
c ≻_ M a or vice versa. (3) Key points of recalculation code: see Appendix B, no more
than fifteen lines. (4) Review statement: Reviewed by two independent
implementations (set enumeration and integer encoding) with zero mismatch.
A. 2 Four alternative reading tables are divided into buckets according to
the number of three rings:
The number of three rings is 0-11472 profiles; Among them, there are 11472 Condorcet
winners and no 0.
Number of three rings: 1:1632 profiles; Among them, there are 816 Condorcet winners
and no 816 winners.
The number of three rings is 2:720 profiles; Among them, there are 0 Condorcet winners
and no 720.
Total: 13824 profiles; There are winners 12288 and no winners 1536.
A. Three alternative control readings X={1,2,3}, with 6 linear sequences
and 216 profiles; The number of three rings 0 is 204 (transmission), and the
number of three rings 1 is 12; There are Condorcet winners 204 and no
winners 12. Consistent with 12/216 in Part 2, as a regression check for the
four alternative procedures.
A. 4 m=3. There are a total of 120 ordered triplets with different triplet conditions
distributed pairwise. Fixed directed pair (a, b): τ=(1,1,1) counts 6 (all three orders a
15
before b and taken from three such orders, ordered triplet 3 × 2 × 1=6), τ=(0,0,0)
counts 6; The total number of constant vectors is 12, with a probability of 1/10. The
remaining six vectors add up to 108, each with 18, with a probability of 18/120=3/20.
Therefore, the conditional distribution is not uniform, and this reading is consistent
with Proposition 4.1.
Appendix B. Recalculation Code
import itertools
O = list(itertools.permutations(range(4)))
trans = cyc1 = cyc2 = hascw = 0
for p in itertools.product(O, repeat=3):
B = [[int(sum(o.index(a) < o.index(b) for o in p) >= 2) if a != b else 0
for b in range(4)] for a in range(4)]
cyc = sum((B[a][b] and B[b][c] and B[c][a]) or (B[a][c] and B[c][b] and B[b][a])
for a, b, c in itertools.combinations(range(4), 3))
hascw += any(all(B[a][b] for b in range(4) if b != a) for a in range(4))
trans += (cyc == 0); cyc1 += (cyc == 1); cyc2 += (cyc == 2)
assert (trans, cyc1, cyc2, hascw) == (11472, 1632, 720, 12288)
print(trans, cyc1, cyc2, hascw)
Appendix C. New Theorem Registration Form
T1 Any two m-element linear orders have a common ordered sub column with a length
of at least ceil (sqrt m) (LIS · LDS ≥m). Prove the route: label each position with
(a_i, d_i), and prove that the labels are different from each other, m≤A·D. Source
Path: Deepening of Known Results (Erd ő s – Szekeres 1935). | Novelty self-assessment:
Newly proven combination/repeated invention has low reliability risk. Keywords to be
searched: Erd ő s – Szekeres theorem, longest increasing subsequence, common
subsequence, longest increasing subsequence, permutation
When T2 m=k ^ 2, the blocks are arranged in decreasing order to make LIS=LDS=k,
with a tight lower bound. Proof route: decreasing within block, increasing across
blocks, proof LIS=k; The increasing block number ensures that the decreasing block
number does not cross the proof of LDS=k. Source Path: Deepening of Known Results
(ES Tightness Standard Construction). | Novelty self-assessment: Newly proven
combination/low risk. Keywords: Erd ő s – Szekeres sharpness, layered permutation,
compactness construction, block arrangement, LIS LDS
T3 random three order fixed pairs of eight vectors each 1/8, constant vectors totaling 1/
4; The probability of each pair of three orders being different is 1-3/m!+2/(m!) ^ 2.
Prove route: coordinate independent Bernoulli; Count m! (m! -1) (m! -2) in pairs.
Source path: Measurement upgrade and explicit counting. Novelty self-assessment: New
reading/low risk (basic probability). Keywords: random linear order, truth vector, pair
difference probability, random linear order, truth vector
The sum of Kendall distances between two pairs of T4 sequences contributes 0 or 2, so
the minimum distance is ≤floor (2C (m, 2)/3), and m=3. The cyclic sequence is equal.
16
| Proof route: Classification of pairs based on the two drawer principle; Find the
minimum sum; Cycle by cycle calculation. Source Path: Instance Gap Filling (Third
Order Distance and Specific Boundary). | Novelty self-assessment: New statement/risk
(possibly a simple inference of distance geometry). Keywords: Kendall tau, sum of pair
distances, major tour, triple order distance, cyclic order
T5 Four Alternative Three Voters: There are 12288 winners (8/9), 11472 passes (239/
288), and 2352 with three rings (49/288, divided into 1632 and 720). Proof route: Fixed
candidates are calculated as 2/9 according to the k-7 category; Exhaustively verify the
number of passes and loops. Source path: Measurement upgrade (finite enumeration
reading)+explicit probability. Novelty self-assessment: New readings/risks (social choice
enumeration exercises may already exist). Keywords: Condorcet winner four
alternatives, major tourism cycles, 3 voters, four candidate majority relationships, three
ring counting
Appendix D. Cross article Repetitive Self Inspection Form
This article T1/T2 (ES two order common subsequence), as well as the first article T4
(Boolean cube order dimension n) and the third article T4 (S-n order dimension n), all
involve linear order embeddings, but the objects are arranged monotonic subsequences,
and the nearest neighbor is the ES standard theorem, which is not repeated.
This article T3 (random third-order truth distribution) shares the truth vector notation
with the second article T3 (full implementation of truth vectors), but the second article
is deterministic feasibility, and this article is a probability distribution under
independent uniformity; The difference from the inevitability of T4 fork in the second
article is that the object is conditional probability and pairwise different counting.
There is no corresponding entry in the second article of T4 (pairwise distance and
boundary in the third order); It is not directly related to the dimensionality of the third
preface.
This T5 (four candidates and three voters, 12288/11472/2352) and the second T5 (three
candidates, 12/216) are independent readings of different candidate numbers; The 12/
216 of the second article is listed as a three candidate regression check in Appendix A.3
of this article and is not registered as a new theorem duplicate.
Appendix E. P/S/U Three Value Ledger
P class: LIS/LDS label check for T1 (input field: all permutations with m ≤8); T2
block arrangement explicit inspection; T3’s eight vector counting and pairwise different
counting; T4 distance and pairwise inspection; T5’s 13824 profile exhaustive (input
field: 24 ^ 3 triplets, judgment predicates: majority relation, transitivity, tricyclic
number, Condorcet winner; Cost upper bound: 13824 x 6 comparisons; Criterion: Equal
to 12288, 11472, 2352, etc. item by item; Counterexample input: If 720 of the three ring
number 2 is mistakenly merged into 1632, the total number will exceed; If the winner
12288 is mixed with the pass 11472, the difference is 816.
Class S: None.
Class U: Closed form probability of transitive majority relationships with m ≥5; Can
17
the upper bound of the minimum distance for the third order under general m be
reached; The exact extremum of the ES theorem for k when it is not completely
squared; These three items are only registered and are not within the scope of proof in
this article, as they require additional enumeration or extremum construction, which is
not claimed in this article.
Appendix F. Symbol Table
X: Finite element set, m=|X|; L_i: i-th linear order; π: The arrangement of L_2
relative to L_1; LIS, LDS: longest increasing and decreasing subsequence length; D (L,
L ’): Kendall distance; D_12, d_13, d_23: Three pairs of distances; ≻M: majority
relationship; τ (a, b): Three order truth vector; K_i: The number of candidates ranked
after a in the i-th voter; P-um: Three order with different probabilities for each pair; C
(m, 2): Unordered logarithm.
Appendix G. Proofreading Checklist
1, Does the notation (a_i, d_i) of Theorem 1 prove differently for the two cases where
i<j; 2, Does the LDS proof of Theorem 2 rely on increasing values between blocks; 3, Is
the counting of Theorem 3 (2) based on ordered triplets; 4, Proposition 4.1: Is the
conditional probability constant vector 12/120=1/10 consistent with Appendix A.4; 5,
Does each contribution of 0 or 2 in Theorem 4 exclude 3; 6, Are all three pairs of
distances equal to 2 in the m=3 loop sequence; 7, Theorem 5: Is the sum of the seven
classes of fixed candidates 2/9 128/576; 8, Is 11472+1632+720 in Appendix A.2 13824;
9, The code in Appendix B should not exceed fifteen lines (fourteen statement lines,
including import and print).
Appendix H. Checklist for Each Item
This appendix lists the finite checks in the main text and appendices A and B one by
one: all 24 permutations of m=4 and their reverse numbers LIS, LDS; All 120 pairwise
ordered triplets and three pairs of distance, fully isotropic unordered logarithms with
six linear orders on three elements (denoted as A=123, B=132, C=213, D=231, E=312,
F=321); Counting eight truth vectors of 6 directed elements in 216 profiles; Counting 12
undirected pairs of majority directions with m=4, counting 4 candidate Condorcet
winners, and counting fixed directed pairs of eight vectors; And the conditional coverage
probability and contribution to the sum of 1/64 for 64 k triplets in Theorem 5 manual
calculation. Each line can be reviewed according to its definition.
M=4 arrangement (1, 2, 3, 4): reverse order number 0, LIS=4, LDS=1.
M=4 arrangement (1, 2, 4, 3): reverse order number 1, LIS=3, LDS=2.
M=4 arrangement (1, 3, 2, 4): reverse order number 1, LIS=3, LDS=2.
M=4 arrangement (1, 3, 4, 2): reverse order number 2, LIS=3, LDS=2.
M=4 arrangement (1, 4, 2, 3): reverse order number 2, LIS=3, LDS=2.
M=4 arrangement (1, 4, 3, 2): reverse order number 3, LIS=2, LDS=3.
18
M=4 arrangement (2, 1, 3, 4): reverse order number 1, LIS=3, LDS=2.
M=4 arrangement (2, 1, 4, 3): reverse order number 2, LIS=2, LDS=2.
M=4 arrangement (2, 3, 1, 4): reverse order number 2, LIS=3, LDS=2.
M=4 arrangement (2, 3, 4, 1): reverse order number 3, LIS=3, LDS=2.
M=4 arrangement (2, 4, 1, 3): reverse order number 3, LIS=2, LDS=2.
M=4 arrangement (2, 4, 3, 1): reverse order number 4, LIS=2, LDS=3.
M=4 arrangement (3, 1, 2, 4): reverse order number 2, LIS=3, LDS=2.
M=4 arrangement (3, 1, 4, 2): reverse order number 3, LIS=2, LDS=2.
M=4 arrangement (3, 2, 1, 4): reverse order number 3, LIS=2, LDS=3.
M=4 arrangement (3, 2, 4, 1): reverse order number 4, LIS=2, LDS=3.
M=4 arrangement (3, 4, 1, 2): reverse order number 4, LIS=2, LDS=2.
M=4 arrangement (3, 4, 2, 1): reverse order number 5, LIS=2, LDS=3.
M=4 arrangement (4, 1, 2, 3): reverse order number 3, LIS=3, LDS=2.
M=4 arrangement (4, 1, 3, 2): reverse order number 4, LIS=2, LDS=3.
M=4 arrangement (4, 2, 1, 3): reverse order number 4, LIS=2, LDS=3.
M=4 arrangement (4, 2, 3, 1): reverse order number 5, LIS=2, LDS=3.
M=4 arrangement (4, 3, 1, 2): reverse order number 5, LIS=2, LDS=3.
M=4 arrangement (4, 3, 2, 1): reverse order number 6, LIS=1, LDS=4.
Three ordered triplets (A, B, C): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (A, B, D): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (A, B, E): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (A, B, F): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (A, C, B): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (A, C, D): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (A, C, E): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (A, C, F): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (A, D, B): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (A, D, C): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (A, D, E): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (A, D, F): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (A, E, B): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (A, E, C): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (A, E, D): d12=2, d13=2, d23=2; The log in the same direction
is 0.
19
Three ordered triplets (A, E, F): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (A, F, B): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (A, F, C): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (A, F, D): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (A, F, E): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (B, A, C): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (B, A, D): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (B, A, E): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (B, A, F): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (B, C, A): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (B, C, D): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (B, C, E): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (B, C, F): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (B, D, A): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (B, D, C): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (B, D, E): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (B, D, F): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (B, E, A): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (B, E, C): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (B, E, D): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (B, E, F): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (B, F, A): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (B, F, C): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (B, F, D): d12=2, d13=3, d23=1; The log in the same direction
is 0.
20
Three ordered triplets (B, F, E): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (C, A, B): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (C, A, D): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (C, A, E): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (C, A, F): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (C, B, A): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (C, B, D): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (C, B, E): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (C, B, F): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (C, D, A): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (C, D, B): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (C, D, E): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (C, D, F): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (C, E, A): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (C, E, B): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (C, E, D): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (C, E, F): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (C, F, A): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (C, F, B): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (C, F, D): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (C, F, E): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (D, A, B): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (D, A, C): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (D, A, E): d12=2, d13=2, d23=2; The log in the same direction
is 0.
21
Three ordered triplets (D, A, F): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (D, B, A): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (D, B, C): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (D, B, E): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (D, B, F): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (D, C, A): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (D, C, B): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (D, C, E): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (D, C, F): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (D, E, A): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (D, E, B): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (D, E, C): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (D, E, F): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (D, F, A): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (D, F, B): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (D, F, C): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (D, F, E): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (E, A, B): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (E, A, C): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (E, A, D): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (E, A, F): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (E, B, A): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (E, B, C): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (E, B, D): d12=1, d13=2, d23=3; The log in the same direction
is 0.
22
Three ordered triplets (E, B, F): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (E, C, A): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (E, C, B): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (E, C, D): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (E, C, F): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (E, D, A): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (E, D, B): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (E, D, C): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (E, D, F): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (E, F, A): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (E, F, B): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (E, F, C): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (E, F, D): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (F, A, B): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (F, A, C): d12=3, d13=2, d23=1; The log in the same direction
is 0.
Three ordered triplets (F, A, D): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (F, A, E): d12=3, d13=1, d23=2; The log in the same direction
is 0.
Three ordered triplets (F, B, A): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (F, B, C): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (F, B, D): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (F, B, E): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (F, C, A): d12=2, d13=3, d23=1; The log in the same direction
is 0.
Three ordered triplets (F, C, B): d12=2, d13=2, d23=2; The log in the same direction
is 0.
Three ordered triplets (F, C, D): d12=2, d13=1, d23=1; The logarithmic number in the
same direction is 1.
23
Three ordered triplets (F, C, E): d12=2, d13=1, d23=3; The log in the same direction
is 0.
Three ordered triplets (F, D, A): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (F, D, B): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (F, D, C): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (F, D, E): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
Three ordered triplets (F, E, A): d12=1, d13=3, d23=2; The log in the same direction
is 0.
Three ordered triplets (F, E, B): d12=1, d13=2, d23=1; The logarithmic number in the
same direction is 1.
Three ordered triplets (F, E, C): d12=1, d13=2, d23=3; The log in the same direction
is 0.
Three ordered triplets (F, E, D): d12=1, d13=1, d23=2; The logarithmic number in the
same direction is 1.
The directed vector (1,2) in section 000:216 has a count of 27.
Count 27 in the 001:216 profile of the directed pair (1,2) vector.
Count 27 in the 010:216 profile of the directed vector (1,2).
Count 27 in the (1,2) vector 011:216 profile.
Count 27 in the 100:216 profile of the directed pair (1,2) vector.
Count 27 in the 101:216 profile of the directed vector (1,2).
Count 27 in the 110:216 profile of the directed vector (1,2).
Count 27 in the 111:216 profile of the directed pair (1,2) vector.
Count 27 in the (1,3) vector 000:216 profile.
Count 27 in the 001:216 profile of the directed pair (1,3) vector.
Count 27 in the 010:216 profile of the directed vector (1,3).
Count 27 in the 011:216 profile of the directed vector (1,3).
Count 27 in the 100:216 profile of the directed vector (1,3).
Count 27 in the 101:216 profile of the directed (1,3) vector.
Count 27 in the 110:216 profile of the directed (1,3) vector.
Count 27 in the 111:216 profile of the directed (1,3) vector.
Count 27 in the (2,1) vector 000:216 profile.
Count 27 in the 001:216 profile of the directed pair (2,1) vector.
Count 27 in the 010:216 profile of the directed pair (2,1) vector.
Count 27 in the (2,1) vector 011:216 profile.
Count 27 in the 100:216 profile of the directed pair (2,1) vector.
The directed pair (2,1) vector has a count of 27 in the 101:216 profile.
Count 27 in the 110:216 profile of the directed pair (2,1) vector.
Count 27 in the 111:216 profile of the directed pair (2,1) vector.
Count 27 in the (2,3) directed vector 000:216 profile.
Count 27 in the 001:216 profile of the directed vector (2,3).
Count 27 in the 010:216 profile of the directed vector (2,3).
Count 27 in the (2,3) vector 011:216 profile.
Count 27 in the 100:216 profile of the directed (2,3) vector.
Count 27 in the 101:216 profile of the directed (2,3) vector.
24
Count 27 in the 110:216 profile of the directed (2,3) vector.
Count 27 in the 111:216 profile of the directed (2,3) vector.
Count 27 in the (3,1) vector 000:216 profile.
Count 27 in the 001:216 profile of the directed vector (3,1).
Count 27 in the 010:216 profile of the directed vector (3,1).
Count 27 in the (3,1) vector 011:216 profile.
Count 27 in the 100:216 profile of the directed vector (3,1).
Count 27 in the 101:216 profile of the directed vector (3,1).
Count 27 in the 110:216 profile of the directed vector (3,1).
Count 27 in the 111:216 profile of the directed pair (3,1) vector.
The directed vector (3,2) in section 000:216 has a count of 27.
Count 27 in the 001:216 profile of the directed pair (3,2) vector.
Count 27 in the 010:216 profile of the directed vector (3,2).
Count 27 in the (3,2) vector 011:216 profile.
Count 27 in the 100:216 profile of the directed pair (3,2) vector.
The directed vector (3,2) is counted as 27 in the 101:216 profile.
Count 27 in the 110:216 profile of the directed vector (3,2).
Count 27 in the 111:216 profile of the directed pair (3,2) vector.
M=4 undirected pairs {1,2}: Most directions 1 count 6912 before 2, reverse 6912.
M=4 undirected pairs {1,3}: Most directions 1 count 6912 before 3, and reverse
direction 6912.
M=4 undirected pairs {1,4}: Most directions 1 count 6912 before 4, reverse 6912.
M=4 undirected pairs {2,3}: Most direction 2 counts 6912 before 3, and reverse
direction 6912.
M=4 undirected pairs {2,4}: Most directions 2 count 6912 before 4, and reverse
direction 6912.
M=4 undirected pairs {3,4}: Most directions 3 count 6912 before 4, and reverse
direction 6912.
M=4, candidate 1 has a Condorcet winner count of 3072.
M=4, candidate 2 has a Condorcet winner count of 3072.
M=4, candidate 3 has a Condorcet winner count of 3072.
M=4, candidate 4 has a Condorcet winner count of 3072.
M=4 fixed directed vector 000: Count 1728.
M=4 fixed directed vector 001: Count 1728.
M=4 fixed directed vector 010: Count 1728.
M=4 fixed directed vector 011: Count 1728.
M=4 fixed directed vector 100: count 1728.
M=4 fixed directed vector 101: Count 1728.
M=4 fixed directed vector 110: count 1728.
M=4 fixed directed vector 111: Count 1728.
K triplet (0, 0, 0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0,0,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 0, 2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 0, 3): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
25
K triplet (0,1,0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0,1,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 1, 2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 1, 3): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0,2,0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0,2,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0,2,2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 2, 3): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 3, 0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 3, 1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 3, 2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (0, 3, 3): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
K triplet (1,0,0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1,0,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 0, 2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 0, 3): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1,1,0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1,1,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 1, 2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 1, 3): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 2, 0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 2, 1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 2, 2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 2, 3): conditional coverage probability 1/3, contributes 1/192 to the sum of
1/64.
26
K triplet (1, 3, 0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 3, 1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (1, 3, 2): conditional coverage probability 1/3, contribution 1/192 to the sum
of 1/64.
K triplet (1, 3, 3): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
K triplet (2,0,0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2,0,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2,0,2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2, 0, 3): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2,1,0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2,1,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2,1,2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2,1,3): conditional coverage probability 1/3, contributes 1/192 to the sum of
1/64.
K triplet (2,2,0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2,2,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2,2,2): conditional coverage probability 2/9, contribution 2/576 to the sum of
1/64.
K triplet (2, 2, 3): conditional coverage probability 2/3, contribution 2/192 to the sum
of 1/64.
K triplet (2, 3, 0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (2, 3, 1): conditional coverage probability 1/3, contribution 1/192 to the sum
of 1/64.
K triplet (2, 3, 2): conditional coverage probability 2/3, contribution 2/192 to the sum
of 1/64.
K triplet (2, 3, 3): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
K triplet (3, 0, 0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (3, 0, 1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (3, 0, 2): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (3, 0, 3): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
27
K triplet (3,1,0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (3,1,1): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (3, 1, 2): The conditional coverage probability is 1/3, and it contributes 1/192
to the sum of 1/64.
K triplet (3,1,3): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
K triplet (3, 2, 0): conditional coverage probability 0/1, contribution 0/64 to the sum of
1/64.
K triplet (3, 2, 1): conditional coverage probability 1/3, contributes 1/192 to the sum of
1/64.
K triplet (3, 2, 2): conditional coverage probability 2/3, contribution 2/192 to the sum
of 1/64.
K triplet (3, 2, 3): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
K triplet (3, 3, 0): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
K triplet (3,3,1): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
K triplet (3, 3, 2): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
K triplet (3, 3, 3): conditional coverage probability 1/1, contributes 1/64 to the sum of
1/64.
Appendix I. Duplicate Parts, Readings, and Hashes
The three recalcitrable materials in this article are submitted along with the
manuscript: the recalculation script recheck-QQZ.Py, the reading ledger
readings-QQZ.csv, and the reading theorem correspondence in Table I.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
number, and readings without a corresponding theorem will not be recorded.
Table 3: Table I.1 Correspondence between Readings and Theorems
reading
value retrieval
pronunciation
Correspondence
theorem
Four candidates and three voter
profiles
13824
24 ^ 3 ordered three order groups
Theorem 5
Four candidate passes/exactly one
ring/exactly two ring section number
11472/1632/720
Divide the bucket by the number of
three rings in most championships
Theorem 5
Number of profiles with winners/no
winners among the four candidates
12288/1536
Scoring 3 points to determine the
winner of Condorcet
Theorem 5
Four fixed candidate winners/
probability
3072; 2/9
Four candidate symmetries, 12288/4
Theorem 5
Three candidate cycles/transfer
profiles
12/204
Out of 216 profiles, there are 12 third
rings
Theorem 5
The probability of pairwise differences
in the three orders is m=3,4
5/9; 253/288
120/216 and 12144/13824
Proposition 4.1
ES minimum max m=1.5
1,2,2,2,3
Complete exhaustive min max (LIS,
LDS)
Theorem 1
M=3 cyclic sequence with three pairs
of distances
2,2,2; And 6
Triple cycle sequence for Kendall
distance
Theorem 4
28
Table 4: Table I.2 Summary of Verification by Line
Proof block
Logical line count
Review conclusion
Theorem 1
10
Checked line by line and passed
Theorem 2
9
Checked line by line and passed
Inference 3.1
4
Checked line by line and passed
Theorem 3
12
Checked line by line and passed
Proposition 4.1
7
Checked line by line and passed
Theorem 4
17
Checked line by line and passed
Inference 5.1
5
Checked line by line and passed
Theorem 5
29
Checked line by line and passed
Note 6.2
5
Checked line by line and passed
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table I.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
Appendix J. Proof Completion and Gradual Verification
This appendix breaks down the main theorem of the three order bifurcation into steps
that can be checked line by line. Let X={1,..., m}, linear order corresponds to
permutation π: Write L_2 relative to L_1 as permutation π, where LIS (π) is the
longest increasing subsequence and LDS (π) is the longest decreasing subsequence;
Kendall distance d (L, L ’) is an unordered logarithm with opposite order directions; Is
the i-th record of the three order truth vector τ (a, b) a before b in L_i? The majority
relationship ≻_S is defined by three votes and more than half.
J. Theorem 1: Erd ő s – Szekeres labeling proof
Fixed arrangement of p1,..., psum. For each position i, define a_i as the longest
increasing subsequence length ending at position i, and d_i as the longest decreasing
subsequence length ending at position i. Both are positive integers and do not exceed i.
Key assertion: When i<j, (a_i, d_i)̸ = (a_j, d_j). If pui<puj, then any longest
increasing subsequence ending at position i is followed by puj, resulting in an increasing
subsequence ending at position j and length a_i+1; Therefore, a_j ≥a_i+1, and thus
a_i̸ = a_j. If p_i>p_j, then concatenate the longest decreasing subsequence ending at
position i with p_j to obtain a decreasing subsequence ending at position j and length
d_i+1; Therefore, d_j ≥d_i+1, and thus d_i̸ = d_j. Both scenarios ensure that at
least one coordinate of the label pair is different, so m label pairs are mutually different.
Let A=max_i a_i=LIS (π), D=max_i d_i=LDS (π). All m distinct labels (a_i, d_i)
fall within the A · D grid points of {1,..., A} × {1,..., D}, therefore m ≤A · D. Since A
and D are positive integers, max(A,D)≥√m, Therefore, max (LIS, LDS) ≥⌈√m ⌉. If a
common ordered subsequence is required instead of a reverse subsequence, the
decreasing subsequence becomes an increasing subsequence after reading L_2 in
reverse; But the ’common subsequence in the same direction’ corresponds to the
increasing subsequence of L_2 (if L_1 is fixed to natural order), so at least one
direction of the common subsequence length is max (LIS, LDS), and the size of LIS or
LDS depends on the arrangement.
It is necessary to clarify the correspondence between "two linearly ordered common
ordered sub columns" and LIS. Fixed L_1 as natural order 1<2<...<m; if L_2 sorts
the elements in π order, then a subset S is in the same direction in both orders if and
29
only if the order in which S increases in L_1 also increases in L_2, i.e. its position
sequence in π increases. Write the ranking of L_2 as the sequence q_1,..., q_m (q_i is
the ranking of element i in L_2), and the common ordered subsequence is the
increasing subsequence of q. The p-ui in the proof is taken as the ranking of the i-th
smallest element in L_2, and is rearranged with only a marker difference from q; The
conclusion of LIS is the same.
The quantitative form of Theorem 1 also has a general version: any permutation of
length (r −1) (s −1)+1 must contain an increasing subsequence of length r or a
decreasing subsequence of length s. Prove that simply placing the label pairs into {1,...,
r −1} × {1,..., s −1}: if there is no increase in length r or decrease in length s, then m
≤(r −1) (s −1) contradicts m=(r −1) (s −1)+1. Take r=s=⌈√m ⌉to obtain the
form of the main text.
J. Theorem 2: Tightness of Block Arrangement
Let m=k ^ 2, and arrange π by sequentially connecting k decreasing blocks of length k:
block r is (rk, rk −1,..., (r −1) k+1). For example, when k=3, it is (3,2,1,6,5,4,9,8,7).
Longest increasing subsequence: Strictly decreasing within a block, so the increasing
subsequence takes at most one element in each block; Otherwise, within the same block,
there will be a larger front and smaller back, with increasing damage. When crossing
blocks, the block number increases from left to right, and all elements in the subsequent
block are greater than those in the previous block. Therefore, any element in each block
(in block order) is taken to form an increasing subsequence. Each of the k blocks takes
a length k, and the upper bound is also k, so LIS=k.
Longest decreasing subsequence: If the decreasing subsequence spans to a later block,
all the elements in the previous block are smaller than those in the next block, and the
arrangement is from left to right in the block. As a result, the elements that appear
later are actually larger and cannot maintain decreasing. Therefore, the decreasing
subsequence can only be completely located within a certain block, with a length of at
most block length k; each block itself decreases, taking the entire block yields a length
k, so LDS=k. So LIS · LDS=k · k=m, the product inequality of Theorem 1 is equal,
and max (LIS, LDS)=k=√m. The lower bound ⌈√m ⌉cannot be reduced at perfect
squares.
Boundary case k=1: m=1, with only one element arranged, LIS=LDS=1, The length of
the common sub column is 1, and the formula holds true. K=2: Arrangement (2,1,4,3),
LIS=2 (taking 2,4 or 1,3), LDS=2 (taking 2,1 or 4,3), m=4, max=2=⌈√4⌉. This
indicates that compactness does not depend on the large k.
J. Theorem 3 and Proposition 4.1: Random Distribution and Conditional
Distribution
Theorem 3 (1): Fixed a̸ = b. In a uniform random linear order, the events before a and
b are bijective by swapping the labels of a and b, so they each account for 1/2. The
three linear orders are independent, so the three indicators are independent and
identically distributed Bernoulli (1/2), and the eight vectors each appear as (1/2) ^ 3=
1/8; Two constant vectors add up to 1/4. This calculation does not depend on | X |=m,
as long as m ≥2.
Theorem 3 (2): The total number of triples (m!) ^ 3. Choose different counts in order:
L_1 has m! Species; L_2 avoids L_1, there are m! -1 types; L_3 avoids the first two,
30
there are m! -2 types. Therefore, counting m! (m! -1) (m! -2), dividing the probability
by (m!) ^ 3 yields (1-1/m!) (1-2/m!)=1-3/m! +2/(m!) ^ 2. When m=3, 6 × 5 × 4=
120, probability 120/216=5/9; When m=2, 2 × 1 × 0=0, because there are only two
arrangements, it is impossible to pick out three that are different from each other;
When m=1, it is also 0.
Proposition 4.1: The conditional distribution of directed pairs (a, b) is fixed in 120
ordered triplets with m=3 and different orders. To have τ (a, b)=(1,1,1), all three
orders belong to the three permutations of "a before b"; Due to the differences in the
order of the triplets, they can only be selected sequentially from these three
arrangements without repetition, so the number of ordered triplets is 3 × 2 × 1=6.
Similarly, there are 6 instances of τ=(0,0,0). There are a total of 12 constant vectors,
with a conditional probability of 12/120=1/10; The remaining six extraordinary vectors
total 108, with 18 each due to symmetry, and a probability of 18/120=3/20. The
unconditional time vector probability is 1/4, which is reduced to 1/10 after
conditioning; This is because "pairwise difference" excludes six triplets with three
orders in the same arrangement, while constant vectors require three orders in the same
direction in that pair of directions, still allowing different arrangements but all in the
same direction, thus reducing more.
J. Theorem 4: The sum of three order distances and the minimum value
bound
Fixed unordered pair {a, b}, select a reference direction (e.g. a is denoted as 1 before b)
. The three orders give the pair three digits of ϵ=(ϵ _1, ϵ _2, ϵ _3) ∈{0,1} ^ 3. The
contribution of Kendall distance d_ {ij} on this pair is 1 if and only if ϵ _i̸ = ϵ _j,
otherwise 0.
List three digit patterns: if ϵ _1=ϵ _2=ϵ _3, all three pairs are in the same direction
and contribute 0; If one of them is different from the other two (such as (1,1,0)), then
the different one forms a pair of opposite pairs with the other two, contributing 1+1=2,
while the two identical ones contribute 0. Therefore, the total contribution of the three
pairs of distances on this pair can only be 0 or 2, and cannot be 1 or 3 (the three digits
only have two values and cannot be different from each other).
Add up all C (m, 2) unordered pairs: d_12+d_13+d_23=2N, where N is the
unordered logarithm of three different bits, 0 ≤N ≤C (m, 2). So the total is even and
does not exceed 2C (m, 2). The minimum of three non negative integers does not
exceed their mean, therefore min (d_12, d_13, d_23) ≤(2/3) C (m, 2); Since the
distance is an integer, take the whole floor (2C (m, 2)/3).
Tightness m=3: C (3,2)=3, floor (2 · 3/3)=2. Take three loop orders L_1=(1,2,3),
L_2=(2,3,1), and L_3=(3,1,2). Check three pairs of sequences one by one: L_1 and
L_2 are opposite on {1,2} (1 before 2 in L_1, 2 before 1 in L_2), opposite on {1,3} (1
before 3 in L_1, 3 before 1 in L_2), in the same direction on {2,3}, with a distance of
2; L_1 and L_3 are opposite on {1,3} and {2,3}, with a distance of 2; L_2 and L_3
are opposite on {1,2} and {2,3}, with a distance of 2. All three are 2, reaching the
upper bound. The compactness of m generally depends on its modular triple structure.
The main text only provides an equal sign example for m=3 and does not claim to be
tight for all m.
31
J. Theorem 5: Four alternative three voter enumeration and manual
calculation verification
X={1,2,3,4}, Linear sequence 4! =24, Three Voters Ordered Profile 24 ^ 3=13824. The
majority relationship a ≻_ b is only if at least two voters rank a before b; It is a
tournament (with each pair having exactly one direction). Condorcet winner refers to
the candidate who defeats the other three individuals; The three loops refer to three
candidate cycles a ≻b ≻c ≻a.
Calculate the probability of candidate a becoming the winner by hand. Use k_i to
represent the number of candidates ranked after a for each voter’s arrangement, where
k_i ∈{0,1,2,3} is independent and uniform because a has a uniform ranking in the
random arrangement. Given k_i, a subset of k_i candidates after a is uniformly selected
from the other three candidates. To become a Condorcet winner, each opponent b must
be ranked after a in at least two rankings (i.e. b appears in at least two subsets after a).
Divided into seven categories based on the multiple combinations of (k_1, k_2, k_3):
(3,3,3): Three subsets are all full, conditional probability 1, permutation type number 1;
(3,3,2), (3,3,1), (3,3,0): at least two are full, any third one does not affect coverage, each
probability is 1, and the number of types is 3; (3,2,2): One is full, and the other two
binary sets need to cover three opponents; Two binary sets each have one missing
element. If the missing element is different, the coverage is successful with a probability
of 2/3 and 3 types; (3,2,1): The ternary set is full, the binary set is missing one
element, and the unary set must be filled with that element, with a probability of 1/3
and 6 types; (2, 2, 2): Three binary sets each have one missing element, and the missing
elements of the three sets are different in order to cover all three opponents. Probability
3! /3 ^ 3=6/27=2/9, type number 1.
The probability of each k triplet is 1/4 ^ 3=1/64. Total probability=(1/64) [1+3+3+3 ·
(2/3)+6 · (1/3)+1 · (2/9)]=(1/64) [10+2+2+2/9]=(1/64) [14+2/9]=(1/64) (128/9)=
128/576=2/9. The four candidate winner events are mutually exclusive (strict majority
cannot defeat the same opponent at the same time), so there is a Condorcet winner
probability of 4 · (2/9)=8/9, with a count of 13824 · 8/9=12288.
Enumeration section: Construct a 4x4 majority matrix directly for 13824 profiles, and
check six pairs of majority directions and four triplets. Count the three rings in triplets
to find the pointing ring (choose one of the two directions), and obtain the zero ring
11472, the first and third rings 1632, and the second and third rings 720, totaling
11472+1632+720=13824. The number of no winners is 1536, ranging from 13824 to
12288; Cross classification shows that among the no winners, there are 816 in the first
three rings and 720 in the second three rings, while among the winners, there are 816 in
the first three rings and 11472 in the zero three rings. The total number of three rings is
1632+720=2352, which is more than 1536 without a winner, because 816 profiles have
both winners and rings between the other three candidates.
Appendix K. Boundary Examples, Counterexamples, and Item
by Item Verification
K. Degradation of 1 m=1 and m=2. When m=1, the arrangement is unique, LIS=
LDS=1, Theorem 1 gives ⌈√1 ⌉=1; The probability of pairwise differences in Theorem
3 is 0, as there is only one linear order; The upper bound of Theorem 4 is floor (0)=0,
32
and all three pairs of distances are 0. When m=2, there are only two arrangements: if
the two orders are the same, LIS=2, LDS=1; if they are opposite, LIS=1, LDS=2; Both
cases have max (LIS, LDS)=2=⌈√2 ⌉, where there is no common ordered sub column
of length 2 in the opposite order, but there is a common ordered sub column of length 2
in the opposite order. Theorem 3 states that the probability of pairwise differences is 0;
The upper bound of Theorem 4 is floor (2.1/3)=0, but two of the three orders can be
the same and one can be opposite. In this case, the sum of distances is 2 and the
minimum distance is 0, still satisfying the upper bound.
K. 2 completely reverse order. When L_2 is the reverse permutation of
L_1, π=(m, m −1,..., 1), LIS=1, LDS=m, product m. At this time, there
are only single elements in the common ordered sub column in the same
direction, but after reverse reading L_2, there is a common sub column of
length m; The product bound of Theorem 1 remains equal. This indicates
that LIS · LDS ≥m counts two monotonicities simultaneously and cannot
read only LIS.
K. Arrange the specific readings of k=2 in 3 blocks. π=(2,1,4,3): The
increasing sub column can take (2,4) or (1,3), with a length of 2 and cannot
take 3 (decreasing within blocks, increasing between blocks, with at most
one per block); The decreasing sub column can take (2,1) or (4,3), cannot
span blocks, and has a length of 2. Therefore, LIS=LDS=2, product 4=m;
common ordered sub column length 2=⌈√4 ⌉.
K. A constant vector of 4 random orders. The fixed pair {a, b}, constant vectors (1,1,1)
and (0,0,0) are in the same direction with a probability of 1/4; Among the 120 profiles
with m=3 and different three orders, there are only 12 constant vectors, with a
probability of 1/10. The reason for the difference is that each pair is different, which
eliminates six identical triplets with the same arrangement and reduces the number of
constant vectors; Six very vector symmetries, 18 each, totaling 108.
K. 5 m=3 for pairwise different counts. m!=6, The total number of ordered
triples is 216; 6 × 5 × 4=120, with a probability of 5/9. There are exactly
two orders that are the same: choose which pair is the same first, there are
3 types, there are 6 common orders, and the other order must be different
from it and have 5 types, totaling 3 × 6 × 5=90; There are six types of
identical three sequences. The total of the two categories is 96, which is
consistent with 216-120=96.
K. The 0 and 2 modes of the 6-order distance. The three orders are all in
the same direction on a pair {a, b}, with a contribution of 0; Two people in
the same direction and one person in the opposite direction contribute 2.
There is no contribution 1 or 3: there are only three binary bits, at least two
of which are the same; It is impossible to have at least three values if the
three digits are completely different. Therefore, the sum of the three order
distances must be even and equal to twice the "non identical logarithm".
K. Most of the tricyclic cycles with 7 m=3 are related to third-order cycles. Take L_1=
(1,2,3), L_2=(2,3,1), L_3=(3,1,2). Compare candidate pairs: 1-2, L1 and L3 place 1 in
front of 2, with the majority winning 1; 2-3, L_1 and L_2 place 2 in front of 3, with a
33
majority of 2 wins; 3 vs 1, L_2 and L_3 place 3 in front of 1, with a majority of 3 wins.
So 1 ≻2 ≻3 ≻1, forming most of the three rings. At the same time, the Kendall
distance between each pair of the three sequences is 2, reaching the upper bound of
Theorem 4, and also belonging to the 12 cyclic profiles in the 216 profile.
K. The absence of a winner in the 8-4 options is not equivalent to the 3-ring
option. There are 816 profiles among the four candidates that have both
Condorcet winners and a third ring between the other three candidates;
Therefore, ’no winner’ 1536 is 816 less than ’containing three rings’ 2352.
When there is no winner in the three options, it is equivalent to having 12
in the three rings; Directly extrapolating the equivalence relationship of
three candidates to four candidates will result in an incorrect number of no
winners of 2352.
K. Nine out of nine contestants are counted as two out of nine in the seven categories
table. Classified by multiple sets, each specific (k_1, k_2, k_3) has a probability of 1/
64. The seven types of contributions are: (3, 3, 3) having one triplet, probability 1,
contribution 1; (3,3,2), (3,3,1), and (3,3,0) each have 3 triplets, with a probability of 1
and a contribution of 9; (3,2,2) has 3 triplets, each with a conditional probability of 2/3
and a contribution of 2; (3,2,1) has 6 triplets, each with a probability of 1/3 and a
contribution of 2; (2,2,2) has one triplet, probability 2/9, contribution 2/9. The total
contribution of 10+2+2+2/9=128/9, multiplied by the probability of each triplet 1/64,
gives 128/576=2/9.
Appendix L. Review Q&A and Reading Guide
Question 1: Why does Theorem 1 give a product instead of directly ceil sqrt m?
Answer: The numbering certificate is given to LIS · LDS ≥m; From this, max (LIS,
LDS) ≥√m, rounded to ⌈√m ⌉. The product form is stronger and compact: the
block arrangement reaches LIS=LDS=k, and the product is exactly m.
Question 2: Does the correspondence between public ordered subsequences and
increasing subsequences depend on the natural order of L_1? Answer: After fixing
L_1, sort the elements according to L_1, and the relative order of L_2 is a
permutation; The public ordered subsequence under this label is an increasing
subsequence. Changing to a different L_1 is just renumbering, LIS remains unchanged.
Question 3: Why can’t LDS cross blocks in the block arrangement of Theorem 2?
Answer: The values between blocks increase overall: the maximum value of the r-th
block is rk, and the minimum value of the s-th block (s>r) is (s-1) k+1>rk. If the
decreasing sub column takes an element from block r and then takes an element from
block s, which is larger rather than smaller, it violates the decreasing rule. Therefore,
decreasing columns can only remain within a single block, with a length ≤k.
Question 4: Are the eight vectors of Theorem 3 independent and identically
distributed? Answer: For fixed ordered pairs (a, b), the three orders are independent, so
the three positions are independent; Each bit is a uniform Bernoulli (1/2), so the eight
vectors have an equal probability of 1/8. The vectors between different element pairs
are not independent because they share the same linear order transfer constraint; The
theorem only states the marginal distribution of fixed pairs.
34
Question 5: What is m! In the formula for the probability of two different three orders?
Answer: m! Is the total number of X linear sequences; Total ordered triplet (m!) ^ 3.
Counting pairwise is achieved by selecting three different orders from m!, resulting in m!
(m! -1) (m! -2), with a ratio of (1-1/m!) (1-2/m!).
Question 6: Why can’t each pair’s contribution be 1 in Theorem 4? Answer: Three
pairs of distances correspond to the similarity and difference counts of three pairs of bits
(12), (13), and (23). The number of edges with XOR 1 in binary three bits is equal to
the "number of pairs of different bits", which can only be 0 (identical) or 2 (one
different, two identical), and cannot be 1 or 3.
Question 7: Is the upper bound of Theorem 4 reachable for the general m? Answer:
This article only proves that the equal sign can be reached when m=3, and provides
examples of cyclic order. For general m, does the upper bound floor (2C (m, 2)/3)
always have three orders reached, involving the global consistency of the three orders on
each pair? The main text lists it as an unresolved boundary and does not make any
claims.
Question 8: How did the 12288 of four candidates and three voters get from 2/9?
Answer: The four candidate "becoming Condorcet winners" events are mutually
exclusive because strictly speaking, it is impossible for two people to defeat each other
at the same time; Each candidate has a probability of 2/9, so the total probability is 8/
9, multiplied by 13824 to obtain 12288.
Question 9: Why is the transmission profile 11472 less than the winner 12288? Answer:
To pass a majority relationship, there must be a Condorcet winner (if there is no ring in
a limited tournament, there is a source point), but a majority relationship with a
winner does not necessarily pass: the three candidates outside the winner can form a
three ring. There are 816 such profiles, so 12288-11472=816.
Question 10: What are the three candidate regression readings? Answer: When m=3,
there are 6 linear sequences and 216 profiles; There are 12 rings, 204 passes, and 204
winners. Consistent with 12/216 in Part 2; This article uses it as a regression check for
the four candidate programs and does not register it as a duplicate of a new theorem.
Question 11: Which is used for independent random third-order, conditional probability
1/10 or unconditional 1/4? Answer: Use 1/4 for independent random three order; If the
additional condition ’three orders are different from each other’, use a conditional
probability of 1/10. The two are not contradictory, the former has a sample space of all
216 ordered triplets, while the latter is limited to 120 pairwise different triplets.
Question 12: Which ones are proven and which ones are measured? Answer: The ES
lower bound and compactness of Theorems 1 and 2, the distribution formula of
Theorem 3, the distance and bound of Theorem 4, and the 2/9 manual calculation of
Theorem 5 (1) are all proven; The finite enumeration measurements of the transitive
number 11472, tricyclic number 2352, no winner 1536, and decomposition 1632/720 into
13824 profiles for Theorem 5 (2) and (3) are reviewed by two sets of programs; The
majority of passes with m ≥5 do not run and are not extrapolated.
35
Appendix M. Algorithm, Distance Geometry, and Most
Championships
This appendix restates the four types of objects in the three order bifurcation from a
computational perspective: arranged monotonic sub columns, truth distribution of
random three orders, Kendall distance of three orders, and four alternative majority
tournaments. Each section provides steps that can be manually calculated or
programmatically implemented, and explains the correspondence between the steps and
the theorems in the main text.
M. The labeling algorithm for the longest increasing subsequence
Given the arrangement p1,..., psum. Calculate a_i for each position i: the length of the
longest increasing subsequence ending in i. Recursive as a_i=1+max {a_j: j<i and
p_j<p_i}, if the set is empty, take 1. Similarly, d_i=1+max {d_j: j<i and pjj>psui},
the empty set is set to 1. Final LIS=max_i a_i, LDS=max_i d_i.
The number pairs (a_i, d_i) in Theorem 1 are different from each other, so if all points
are drawn as i, each grid point can have at most one point; All m points fall within the
rectangle of LIS × LDS, therefore m ≤LIS · LDS. The time complexity of calculating
two arrays using dynamic programming is O (m ^ 2); Maintaining the minimum final
term of each length using binary can reduce it to O (m log m), but it has been proven
that this acceleration is not necessary.
Use an example to verify the recursion: π=(3,1,4,2). i=1: a_1=1,d_1=1; I=2 p=1:
a_2=1 (no smaller before), d_2=2 (after 3); I=3 p=4: a3=2 (after 1 or 3), d_3=1; I=4
p=2: a_4=2 (after 1), d_4=2 (after 3). LIS=2, LDS=2, m=4=LIS·LDS, The labels (1,
1), (1,2), (2,1), and (2,2) exactly fill 2 x 2 squares.
When the arrangement is not a block tight structure, there will be empty spaces in the
numbered grid. For example, π=(1, 2, 3, 4): four labels are (1,1), (2,1), (3,1), (4,1),
LIS=4, LDS=1, product 4=m, still compact but with a shape of 4 × 1; π=(2,1,4,3) is
labeled as (1,1), (1,2), (2,1), (2,2), with a shape of 2 × 2. Regardless of the shape, the
rectangular area LIS · LDS is always not less than m.
M. Counting and Conditionalization of 2 Random Tripods
Fixed order pairs (a, b). In a uniform random linear order of m elements, the number of
permutations of a before b is m!/2 (m ≥2), so the probability is 1/2. The three orders
are independent, so the three independent and identically distributed Bernoulli (1/2) of
τ (a, b); Each of the 8 vectors is 1/8, and the total of the two constant vectors is 1/4.
Supplement the direction vector for unordered pairs {a, b}, with the same distribution.
Count pairwise differently: total triplet (m!) ^ 3. Select in order: m! · (m! −1) · (m!
−2). Probability psum=(m! −1) (m! −2)/(m!) ^ 2=1 −3/m! +2/(m!) ^ 2. When
m=2, p2=0; When m=3, 5/9; When m=4, m!=24, p_4=23 · 22/24 ^ 2=506/576=253/
288 ≈0.878; When m=5, 119 · 118/120 ^ 2=14042/14400 ≈0.975. It can be seen that
as m increases, the probabilities of pairwise differences quickly approach 1.
The condition is that the three orders are different from each other, and when m=3, the
vector probability becomes 1/10. The difference between unconditional and conditional
distributions comes from the sample space: among the 216 unconditional triplets, it is
allowed to have the same third order and the same second order; The conditional
sample space of 120 triplets only retains pairwise differences. The constant vector (1,1,
36
1) requires all three orders to be selected from the three permutations before a and b,
and the three orders are different, so there are only 3! =6; Similarly (0,0,0) 6; Total 12/
120=1/10.
When calculating the conditional distribution, it is not possible to directly multiply
"each independent 1/2" because the condition "three orders are different from each
other" introduces correlation between the three orders; It must be counted as an
ordered triplet. Six extraordinary vectors, 18 each, totaling 108108+12=120, have been
fully verified.
M. Pair wise calculation of Kendall distance
The Kendall distance d (L, L ’) between two linear orders L, L’ is equal to the inverse
logarithm of L ’relative to L after permutation. When calculating pairwise, check
whether the two order directions are opposite for each unordered pair {a, b}. If they are
opposite, count them as 1, and if they are in the same direction, count them as 0. Sum
them up to obtain the distance. For each pair of {a, b}, the three directions ϵ _1, ϵ _2,
and ϵ _3 are recorded in the three order time. The contributions of the three distances
to the pair are [ϵ _1̸ = ϵ _2]+[ϵ _1̸ = ϵ _3]+[ϵ _2̸ = ϵ _3].
List 8 three bit patterns: Same (000111) contribution 0; The other six are exactly
different, with each contributing 1 and the other two, totaling 2. Therefore, d_12+
d_13+d_23=2N, where N is an unordered logarithm with three different bits, and N ≤
C (m, 2). This formula converts the sum of three order distances into a single pair of
pattern counts, avoiding the possibility of duplicate checks caused by separately
calculating three distances and then adding them up.
For all 6 permutations of m=3, the distance between any three pairs of orders can be
calculated. If the three sequences are loops L_1=123, L_2=231, and L_3=312, then
pairwise, d_12=2, d_13=2, d_23=2, and 6=2 · C (3,2). If the order of the three is
123132213, each pair yields d_12=1 (swapping 2,3), d_13=1 (swapping 1,2), d_23=2:
Comparing 132 with 213, on {1,2}, in 132, 1 is before 2, and in 213, 2 is before 1, with
opposite directions; On {1,3}, both are 1 before 3 and have the same direction; On {2,
3}, in 132, 3 is in front of 2, while in 213, 2 is in front of 3, with opposite directions.
There are two pairs of opposite directions, with a distance of 2. The total sum is 4=2.2,
N=2, The minimum distance is 1 ≤floor (2 · 3/3)=2.
M. 4 Most Championships and Condorcet Winners
The majority relationship between three voters and four candidates is a tournament:
four vertices with a directed edge between each pair. The transitivity of a tournament is
equivalent to the absence of a directed third ring; In a four vertex tournament, there are
no three loops if and only if one vertex defeats all the other vertices (Condorcet winner)
and the other three vertices also pass. In a four vertex tournament, there may be one
triple circle and one winner (the other three vertices form a circle, and the winner
defeats three people), in which case there is a winner but no passing; It is also possible
that two tricycles share one edge and there is no winner.
Among 13824 profiles, there are 11472 zero loops, all of which are transmitted and have
a winner; There are exactly 1632 in a circle, of which 816 have winners and 816 have no
winners. When there is exactly one ring, the third ring occupies three vertices; If the
fourth top click loses all three vertices in the loop, it becomes the Condorcet winner;
Otherwise, the fourth vertex can win at most two games, and each vertex within the
37
ring can win at most two games (one win within the ring plus one win against the
fourth vertex). No one wins completely, so there is no winner. There are 720 on the
second ring road, but none of them have a winner.
The seven types of tables for manually calculating fixed candidate winning rates can be
understood as "coverage": each opponent needs to rank after "a" in at least two voters.
Record the candidate set after a for each voter as S2i, | S2i |=k_i. Require all three
opponents to be covered by S1 ∪S2, S1 ∪S3, and S2 ∪S3, equivalent to each opponent
belonging to at least two S2i. Calculate by category to give 128/576=2/9. The four
candidate winner events are mutually exclusive and symmetrical, so there are winners
8/9 with a count of 12288.
Appendix N. Ten Supplementary Examples and Boundary
Verification
Example 1: Tightness arrangement k=4. π=(4, 3, 2, 1, 8, 7, 6, 5, 12, 11, 10, 9, 16, 15,
14, 13), m=16, four blocks of length 4. If the value decreases within a block, LIS will
not exceed 1 per block, and if the value increases across blocks, LIS will be 4; The
decreasing sequence cannot cross blocks (since the values of the later blocks are
generally larger), so LDS ≤4, and each block gives 4, so LDS=4. LIS·LDS=16=m,
max=4=√16.
Example 2: Lower bound of LIS/LDS for m=5. ⌈√5 ⌉=3. Any arrangement of 5 items
must contain increasing or decreasing columns of length 3, because if both are ≤2, then
m ≤2 · 2=4, which is contradictory. The lower bound cannot be reduced: length 5 is
not a perfect square, and there is no arrangement of LIS=LDS=2, because 5>4; The
minimum max is 3, for example, the LIS of (3,2,1,5,4) is 2 (take 3,5 or 2,5 or 1,4), and
the LDS is 3 (take 3,2,1), so max=3.
Example 3: Block arrangement (2,1,4,3) with m=4 and alternating arrangement (1,4,2,
3). The former has LIS=2, LDS=2, and a product of 4; The latter is recursively
calculated bit by bit: i=1 gives (1,1); P=4 for i=2, with 1<4 before it, therefore a=2,
and d=1 without a larger antecedent, labeled as (2,1); P=2 for i=3, with 1<2 leading to
a=2, and 4>2 leading to d=2, labeled as (2,2); The p=3 for i=4, followed by 1, 2<3,
therefore a=3; followed by 4>3, therefore d=2, labeled as (3,2). The four labels (1,1),
(2,1), (2,2), and (3,2) are different from each other; LIS=3, LDS=2, The product 6 is
greater than 4, and the label falls on 4 out of the 6 grid points of 3 × 2.
Example 4: Expectation of a three order random distribution. Fixed to constant vector
probability 1/4; Each non vector has a probability of 1/8. The sum of the three order
distances is 2N, where N is a non identical logarithm; For each pair, the probability of
three identical digits is 1/4, and the probability of three different digits is 3/4.
Therefore, E [N]=(3/4) C (m, 2), and E [sum of three pairs of distances]=(3/2) C (m,
2). The expected distance for a single pair is C (m, 2)/2 (the probability of two random
linear orders being reversed in that pair is 1/2). The total of three pairs is 3C (m, 2)/2,
which is consistent.
Example 5: m=distance of 3 cyclic sequences. L_1=123,L_2=231,L_3=312. Item by
item verification: There are exactly two elements with opposite directions between any
two cyclic sequences, so the distance between all three pairs is 2; The sum of distances
is 6=2 · 3, and the minimum distance is 2=floor (2). The majority relationship of the
38
three orders is: 1 wins 2 (L_1, L_3), 2 wins 3 (L_1, L_2), 3 wins 1 (L_2, L_3),
forming a three ring structure. This configuration simultaneously reaches the upper
bound of Theorem 4 and is also one of the cyclic profiles of Theorem 5.
Example 6: m=3 with two different conditional distributions. Among 120 ordered
triplets, there are fixed directed pairs (a, b): 12 constant vectors (6 in each direction)
and 108 non constant vectors (18 in each direction). The conditional probabilities are
1/10 and 3/20, respectively. Unconditionally, there are 54 constant vectors (216 × 1/4)
and 27 non constant vectors (216 × 1/8) in 216 triplets; After conditioning, the sample
space is reduced to 120, with 18 non regular vectors and a total of 12 regular vectors.
Example 7: Four candidates have a winner but contain rings. Sort the three voters so
that candidate 1 defeats 2, 3, and 4, forming a loop of 2 ≻3 ≻4 ≻2 between 2, 3, and
4. There are 816 such profiles. Most relationships have a unique source point 1, but the
other three points form a triple loop, so most relationships do not propagate; This
indicates that ’having Condorcet winners’ cannot lead to’ majority relation passing ’, as
four candidates have an additional layer of structure than three candidates.
Example 8: Four candidates with no winner and two rings. 720 profiles contain exactly
two three rings and there is no Condorcet winner. Two three rings on four vertices must
share an edge, forming a "diamond" structure; Every two three rings prevent any vertex
from winning completely. These 720, along with 816 winless rings, make a total of 1536
winless rings, consistent with 13824-12288.
Example 9: Three candidate regression. When the four candidate program is limited to
candidates 1, 2, and 3 (ignoring 4), each voter has 6 different rankings for the three
candidates, with 216 profiles for the three voters; Most loops have 12 and pass 204. The
predicate of the four candidate programs is the same as that of the three candidate
programs, so the four candidate readings return to 12/216 after restriction as a cross
scale regression check.
Example 10: Distance sum and logarithm of divergence. The third order is L_1=123,
L_2=132, and L_3=213. Three pairs of distances d_12=1, d_13=1, d_23=2, and 4=
2 · 2, therefore the non isotropic logarithm N=2. Pair by pair inspection: On {1,2},
both L_1 and L_2 take 1 before 2, and L_3 takes 2 before 1, not in the same direction;
On {2,3}, both L_1 and L_3 take 2 before 3, and L_2 takes 3 before 2, not in the
same direction; On {1,3}, all three orders take 1 before 3 and are in the same direction.
There are exactly N=2 non identical pairs. Minimum distance 1 ≤floor (2 · 3/3)=2;
The upper bound of this example is not tight, but the inequality holds.
Appendix O. Unified Accounting for Four Types of Composite
Objects
This appendix calculates the four types of objects including permutation, random order,
Kendall distance, and most tournaments within the same finite counting framework,
with a focus on supplementing proof details, boundary conditions, and numerical cross
checks. All calculations only use elements within 4 and 3 sequences, and the readings
are consistent with the appendix in the main text.
39
O. 1. Arrangement and single tone columns
Write L_2 relative to L_1 as permutation π, where the common ordered subsequence is
the increasing subsequence of π. Let π length m, LIS=A, LDS=D. The label proves
that m ≤A · D, therefore max (A, D) ≥⌈√m ⌉. This conclusion holds for any two
linear orders, as after fixing L_1, L_2 is only an arrangement and does not depend on
the specific element names of L_1.
The block arrangement of compactness construction (k, k-1,..., 1, 2k,..., k+1,...)
simultaneously achieves LIS=LDS=k: decreasing within blocks blocks blocks increasing
within blocks, increasing overall between blocks blocks blocks blocks blocking
decreasing across blocks. When m=k 2, ⌈√m ⌉=k, therefore the lower bound of max
(LIS, LDS) cannot be improved at this point. For non square m, denoted as k=⌊√m ⌋,
then ⌈√m ⌉=k+1: By removing (k+1) 2 - m elements from the block wise decreasing
arrangement of (k+1) 2, the resulting arrangement of m terms has LIS and LDS that do
not exceed k+1. Therefore, max (LIS, LDS) ≤⌈√m ⌉, indicating that the unified
guarantee value is exactly ⌈√m ⌉.
Algorithmically, the labels (a_i, d_i) can be calculated using two rounds of dynamic
programming at O (m ^ 2); If only the length of LIS is needed, using binary method to
maintain the minimum final term of each length can reach O (m log m). LDS can
calculate LIS or symmetric recursion for - π. Two algorithms are given the same length,
and the proof of the main text does not rely on specific algorithms, only on label
anisotropy.
O. 2 Random Third Order and Conditional Distribution
The fixed ordered pairs (a, b) have a probability of 1/2 for each linear order to rank a
before b. The three orders are independent, so the eight vectors are uniform, with 1/8
for each. The total number of constant vectors is 1/4. This marginal distribution is
independent of m (m ≥2), as it only involves two elements; The correlation between
different elements does not affect the single pair margin.
The probability of each pair being different is p=1-3/m! +2/(m!) ^ 2. M=3 gives 5/9,
m=4 gives 253/288 ≈0.8785, m=5 gives 0.9751; M=2 gives 0. When m is large, p>1,
the three independent random linear orders are almost inevitably different from each
other. The condition is different from each other, and the probability of the constant
vector decreases from 1/4 to 1/10 when m=3, because the condition excludes 96 triplets
with identical three orders and two orders, and constant vectors account for a relatively
high proportion of these 96.
Vector wise counting of conditional distributions: fixed (a, b), among 120 pairwise
different triplets, there are 6 constant vectors (1,1,1) (all three are in the 3
permutations of "a before b" and are different from each other), and 6 (0,0,0); The
remaining six vectors consist of 18 complementary symmetries each, totaling 108. 108+
12=120, the sum of probability 3/20 and 1/10 is 1.
O. Three order distance and majority relationship
The sum of three Kendall distances is 2N, where N is an unordered logarithm with
three different bits. The maximum value of N is C (m, 2), so the distance sum is ≤2C
(m, 2), and the minimum distance is ≤⌊2C (m, 2)/3 ⌋. When m=3, the upper bound
2 is reached by the cyclic order; When m=4, the upper bound ⌊2 · 6/3 ⌋=4 depends on
the global construction of the three orders, and this article does not make any claims.
40
The cyclic order L_1=(1,2,3), L_2=(2,3,1), and L_3=(3,1,2) with m=3 are given
simultaneously: all three pairs of Kendall distances are 2; Most relationships 1 ≻2 ≻3
≻1 are tricyclic; The three directional patterns of the three candidate pairs are not all
in the same direction - on {1,2}, L_1 and L_3 take 1<2 while L_2 takes 2<1, on {1,
3}, L_1 takes 1<3 while L_2 and L_3 take 3<1, on {2,3}, L_1 and L_2 take 2<3
while L_3 takes 3<2, so N=3, distance sum 6=2.3.
The majority tournament count for the four candidates and three voters: 11472 (pass),
1632 (pass), and 720 (pass); Condorcet has a winner of 12288 and no winner of 1536.
There is a winner 816 (outside the ring) and no winner 816 in exactly one ring; There is
no winner on the second ring road, 720. The manually calculated fixed candidate win
rate of 2/9 is consistent with the enumeration 12288/13824=8/9.
Three candidate regressions: cycle 12 and pass 204 out of 216 profiles; Return to 12/204
when the four candidate program is limited to three candidates. When there is no
winner among the three candidates, it is equivalent to a loop; The four candidates are
not equivalent, with a difference of 816 "winners with one ring" profiles.
O. 4. Cross checking of numerical values
Verification 1: Six arranged three sequence profiles with m=3, 216, cycle 12, probability
1/18. Verification 2: m=4 linear sequence 24, profile 13824, transmission ratio 11472/
13824=0.8299, ring ratio 2352/13824=0.1701, winner ratio 8/9 ≈0.8889. Verification 3:
The probability of m=4 being different from each other is 253/288 ≈0.8785.
Verification 4: The three order distance and upper bound m=2 are 0, m=3 is 2, m=4 is
4, and m=5 is ⌊20/3 ⌋=6. Verification 5: The lower bound of ES m=1.9 is 1, 2, 2, 3, 3,
3, 3, 3 respectively; Square 1, 4, and 9 are arranged in blocks and taken as equal.
Verification 6: The fixed winning rate of the four candidates is 2/9, multiplied by 4 to
obtain 8/9, and the count is 13824 × 8/9=12288. When there are three candidates, the
fixed candidate winning rate is: there are 12 cycles of three candidates, and there are
204 winners. Each candidate is symmetrical, so the fixed candidate winning rate is 204/
(216 × 3)=204/648=17/54 ≈0.3148. The probability of a winner is 204/216=17/18,
and the probability of no winner is 1/18.
These values are consistent with Theorems 1 to 5 in the main text and the table in
Appendix A; The upper bound of the optimal distance between the non running m ≥5
four candidate distributions and the general m is not used as a reading.
Appendix P. Terminology Index and Final Verification
This appendix summarizes the terms and final verification values of permutation,
random order, Kendall distance, and most championships. Each line is followed by an
expanded section number.
Public ordered subsequence (Section 2): the largest subset in the same direction in two
linear orders; Write the sequence π as an increasing subsequence LIS; LDS is a
decreasing subsequence; Label (a_i, d_i) to LIS · LDS ≥m; Arrange the blocks in m=
k ^ 2 to obtain equality.
Random Third Order (Section 4, Theorem 3): Fixed pairs of eight vectors each 1/8,
constant vectors totaling 1/4; The probability of each pair being different is p=1-3/m!
+2/(m!) ^ 2, m=3 equals 5/9; Given that each pair is different, the probability of m=3
41
constant vector is 1/10.
Kendall distance (Section 5, Theorem 4): Disorderly counting in opposite directions;
The contribution of each pair in the third order is 0 or 2, and the sum of distances is
even and ≤2C (m, 2). The minimum distance is ≤⌊2C (m, 2)/3 ⌋; M=3, the cyclic
order reaches upper bound 2.
Majority relationship and Condorcet winner (Section 6, Theorem 5): Three votes over
half directional; Among the four candidates in the 13824 profile, the winner is 12288 (8/
9), with a pass of 11472, including ring 2352 (1632 single ring+720 double ring), and no
winner is 1536; The fixed candidate win rate of 2/9 is calculated manually by seven
categories.
Verification: The lower bounds of ES for m=1.6 are 1, 2, 2, 2, 3, and 3; Two different
m=2,3,4,5 probabilities, 0.5/9253/28814042/14400; Four candidates have a winner but
contain ring 816; Three candidate regression on 12/216. Reading order: Section 2
Definition →Section 3 ES →Section 4 Randomness →Section 5 Distance →Section 6
Enumeration.
42
