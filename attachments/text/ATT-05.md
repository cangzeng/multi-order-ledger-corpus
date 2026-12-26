Multi-Order Ledger E: Minimal Formal Contexts,
Rectangular Standard Examples, and Isometric
Three-Order Constructions
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 26, 2026
Abstract
Multiple orders on the same finite set can be recorded in four languages:
partial order, linear extension, formal background, and pairwise distance. This
article deals with four unresolved issues in the multi order bookkeeping series,
providing six structural theorems, two exact counting theorems, and a set of dual
channel machine detection readings. Firstly, the minimum number of formal
background objects for any finite lattice L is equal to the join irreducible element |
J (L) |, and the minimum number of attributes is equal to the meet irreducible
element | M (L) |, both of which are achieved on the standard background (J (L),
M (L), ≤); The background that reaches the double lower bound is unique in the
sense of isomorphism. Secondly, the linear extension of the rectangular standard
example P_ {r, s} is r! S! (1+1/max(r,s)), When r=s=n, e (S)=n! (n+1)(n-1)!
And provide the probability of each diagonal pair being reversed as 1/[n (n+1)].
Thirdly, the ordered ideal rank polynomial of P_ {r, s} is I2 {r, s} (t)=(1+t) ^ r+
t ^ r ((1+t) ^ s+p-1), where p=min (r, s); Its order dimension is p (r, s ≥2).
Fourthly, the positive weighted linear scalar of the finite point set in R 2 can only
cover the Pareto supported points on the right positive boundary surface of the
convex hull; The minimum coverage of support points is equal to the number of
forced edges on the positive boundary path plus half of the length of each
remaining continuous segment, rounded to the nearest integer; Once there are non
supported Pareto points, no number of strict positive weight scalars can cover all
Pareto points, and the number of non supported points can be arbitrarily large
while the number of supported coverage remains at 1. Fifth, the general upper
bound floor (2C (m, 2)/3) for the Kendall distance of three orders can be reached
simultaneously for every m ≥2: there are three linear orders that make all three
pairs of Kendall distances equal to this value. The above conclusions provide
complete proof; Linear extension, ideal polynomial, explicit order dimension
implementation, all 65535 non empty subsets of 4 × 4 lattice points, and all 63
non empty subsets of a strictly convex six point chain are computed independently
by two algorithms. This article only deals with finite combination structures and
exact counting, without introducing assumptions of computational difficulty or
treating enumeration readings as theorems.
Keywords: formal background; Conceptual lattice; Standard example; Linear extension;
Order dimension; Pareto frontier; Kendall distance; Equidistant three sequence
1
1
Introduction
There are several ways to translate multiple orders on the same finite set. Partial order
records which comparisons are forced, linear extension records all the ways to fill these
comparisons into complete order, formal background uses object attribute correlation
matrix to record closure systems, and Kendall distance records how many unordered
pairs two linear orders are in opposite directions. The multi order bookkeeping series
examines these writing methods on the same batch of finite objects: which counts have
closed forms, which upper bounds can be reached, and which "seemingly compressible"
descriptions are actually constrained by structure. This article summarizes this series
and directly answers four unsettled accounts.
1.1
Four accounts owed to readers in this article
The first stroke is the minimum form background of a finite lattice. Any concept lattice
with any form of background is a finite lattice; Conversely, does any finite lattice have a
formal background with the minimum number of objects and attributes at the same
time? Can the number of objects be determined solely by the join irreducible elements
of the lattice itself, and can the number of attributes be determined solely by the meet
irreducible elements? If two lower bounds can be reached simultaneously, is the
background for reaching double lower bounds unique? This is not simply a question of
existence, as the lower bounds of objects and attributes come from two different sets of
generative arguments, and whether they are compatible requires construction.
The second stroke is the linear extension count of the standard example. The standard
example S n is the fundamental object of order dimension theory, but there is no closed
form record of its total number of linear extensions and the probability of "diagonal
pairs being reversed" in random linear extensions. More generally, the rectangular
standard case P {r, s} is not a simple repetition of S n when r̸ = s: the extra elements
are only related to one side, and the count should have an additional term controlled by
max (r, s). Related to this are rank polynomials of ordered ideals graded by size, and
whether the order dimension of P_ {r, s} is always equal to min (r, s).
The third stroke is the positive weight scalar coverage of non convex Pareto frontiers. In
a two-dimensional finite point set, positive weighted linear scalars can only take points
on the right boundary of the convex hull; The Pareto point located below the convex
hull cannot be maximized by any strictly positive weighted linear function. So ’how
many positive weighted linear scalars can cover all Pareto points’ literally has a no go
boundary: as long as there are non support points, the answer is that there is no finite
coverage, and even no coverage of arbitrary potentials. What is the true minimum
coverage after limiting the problem to the support point? Is there a unified relationship
between it and the number of convex hull layers and unsupported points?
The fourth stroke is the simultaneous reachability of the upper bound of the third-order
distance. The sum of Kendall distances between any three linear orders is at most twice
the sum of all unordered logarithms, so the minimum value of the three distances does
not exceed floor (2C (m, 2)/3). Can this upper bound be reached for every m? If
possible, are there three linear orders that make all three pairs of distances equal to the
same value, rather than just the minimum value reaching the upper bound? This
requires a unified explicit construction for all remaining classes.
2
1.2
Main Results and Contribution Markers
This article provides the following answers for the four accounts, with numbers
consistent with the theorem in the main text.
Firstly, Theorem 1 proves that any formal background representing a finite lattice L
satisfies | G | ≥| J (L) | and | M | ≥| M (L) |, and the concept lattice of the standard
background (J (L), M (L), ≤) is isomorphic to L, thus both lower bounds can be
reached simultaneously. Theorem 2 proves that the formal background for achieving
double lower bounds is unique in the sense of isomorphism. Both are confirmed.
Secondly, Theorem 3 provides the linear extension exact count e (P_ {r, s})=r for the
rectangular standard example P_ {r, s}! s!(1+1/max(r,s)), And divide the linear
extension into two types; The counting of n-order standard examples and the probability
of diagonal reversal are given as inferences. Theorem 4 gives the ordered ideal rank
polynomial I2 {r, s} (t)=(1+t) ^ r+t ^ r ((1+t) ^ s+p-1). Theorem 5 proves that r, s
≥2 and the temporal dimension dim (P_ {r, s})=min (r, s). All three are verified.
Thirdly, Theorem 6 characterizes the support Pareto points and minimum positive
weight coverage of a finite set of points in R 2: the support points are precisely on the
positive boundary path, and the coverage is determined by the number of forced edges
and the remaining length of the continuous segment. Theorem 7 proves that non
supported Pareto points cannot be covered by any strictly positive weighted scalar, and
constructs a family where the number of non supported points is arbitrarily large while
the number of supported covers remains constant at 1. Both are confirmed.
Fourthly, Theorem 8 proves that for every m ≥2, there are three linear orders that
make the Kendall distances of three pairs equal to floor (2C (m, 2)/3) at the same time.
This conclusion is confirmed.
Section 7 reports the readings of the dual channel machine inspection, with all values
marked as’ measured ’; Section 8 lists the unresolved boundaries and labels them as’
Guidelines’. This article does not write measurement readings as theorems, nor does it
extrapolate finite enumeration as general assertions.
1.3
Methods, Scope, and Arrangements
Prove all from the definition without citing unproven specific theorems; Any existing
standard facts in the literature are only used at the definition level and provide
traceable entries. Provide an explicit formula and at least one independent combination
explanation for the counting results; The structural results provide positive construction
and lower bounds on both sides. Machine inspection only undertakes three
responsibilities: verifying the consistency of formulas for small-scale objects, verifying
that explicit constructions indeed meet the declaration, and verifying that count
readings are consistent on both algorithm paths; It does not replace proof.
The full text is arranged as follows. Section 2: Fixed Symbols and Definitions. Section
3: Prove two theorems on the minimum form background of finite lattices. Section 4
deals with the linear extension, ordered ideal rank polynomial, and ordered dimension
of rectangular standard examples. Section 5 deals with the structure and no go
boundary of Pareto positive weight coverage. Section 6 provides a three order
equidistant construction. Section 7: Report the machine inspection plan and readings.
Section 8 summarizes the closed and still open boundaries and provides a contribution
label table. Appendix A provides an explicit construction list, while Appendix B
provides explanations for machine inspection fields.
3
Minimal formal contexts and rectangular examples
Formal context
Minimal context
Rectangular
example
Concept count
Minimal contexts isolate the essential incidences, while rect-
angular standard examples force exact concept counts.
• context
• minimal
• rectangle
• concepts
Figure 1: Minimal contexts isolate the essential incidences, while rectangular standard examples
force exact concept counts.
2
Definitions and Symbols
This section specifies the objects and symbols used throughout the entire text. All sets
are finite sets; Lattice, partial order, and formal background are all treated as finite
cases and do not involve infinite cardinality.
2.1
Partial order, linear extension, and order dimension
Definition 2.1 (Partial Order and Linear Extension): The partial order ≤on set X is a
reflexive, antisymmetric, transitive binary relationship; If for any x, y ∈X there must
be x ≤y or y ≤x, then it is called a linear order. The linear extension of partial order
P is the linear order L on X, such that x ≤P_ y implies x ≤_L y. Let e (P) be the
total number of linear extensions of P.
Definition 2.2 (Order Dimension) The order dimension dim (P) of the partial order P is
the smallest positive integer k that satisfies the following condition: there are k linear
orders L_1,..., L_k, such that for any x, y ∈X, x ≤P_y, if and only if x ≤_ {L_i} y
holds for all i. Equivalently, P is equal to the intersection of these k linear orders as
binary relationships. K linear orders are called an implementation of P.
When P is a reverse chain, any two different elements are not forced in either direction;
The implementation must ensure that each pair of elements takes one direction in a
certain linear order and the opposite direction in another linear order. The irreducible
structure of standard examples comes from this constraint.
2.2
Formal background, conceptual lattice, and two types of irreducible
elements
Definition 2.3 (Formal Background and Concepts) Formal Background K=(G, M, I)
consists of an object set G, an attribute set M, and an association relationship I ⊆G ×
M. For A ⊆G and B ⊆M, let
4
A ’={m ∈M: for all g ∈A there is (g, m) ∈I}, B’={g ∈G: for all m ∈B there is (g,
m) ∈I}.
If A ’=B and B’=A, then (A, B) is a formal concept of K, where A is the extension and
B is the connotation. The entirety of formal concepts is arranged in partial order
according to their extensional inclusion relationship, forming a lattice called the K
concept lattice, denoted as B (K). For g ∈G, the object concept γ (g)=({g} ′, {g} ′);
For m ∈M, the attribute concept µ (m)=(m ′, m ′).
Definition 2.4 (join irreducible and meet irreducible) in finite lattice L, where 0 is the
smallest element and 1 is the largest element. The element j ∈L is called a join
irreducible element. If j̸ = 0 and j=x ∨y, it must imply j=x or j=y; Equivalently, j
covers exactly one lower element. J (L) is a set of join irreducible elements. The
element m ∈L is called a meet irreducible element. If m̸ = 1 and m=x ∧y, it must
imply m=x or m=y; Equivalently, m is precisely covered by an upper element. Let M
(L) be the set of meet irreducible elements.
In finite lattices, if x̸ = 0 and x J (L), then there exists y, z<x such that x=y ∨z;
Dually, if x̸ = 1 and x M (L), then there exists y, z>x such that x=y ∧z. This
decomposition property will be repeatedly used in the inductive proof of Theorem 1.
The standard background is denoted as KL=(J (L), M (L), ≤), where the correlation
relationship is the lattice order relationship j ≤m. Readers can find the standard
definitions of lattice theory and formal concept analysis in references [1-4].
2.3
Rectangular Standard Examples and Sequential Ideals
Definition 2.5 (Rectangular Standard Example P_ {r, s}): Let r, s ≥1, A={a_1,...,
a_r}, B={x_1,..., x_s}, p=min (r, s). Define a partial order with a height of 2 on A ∪
B: both inside A and inside B are anti chains; For a_i ∈A and c_j ∈B, it is stipulated
that a_i<c_j if and only if it is not "i=j ≤p". In other words, the first p pairs (a_i,
c_i) are the only A-B pairs that are not forcibly compared, and all other A-B pairs
satisfy a_i<c_j. When r=s=n, P_ {n, n} is the standard case of Sn. References [5-6]
discuss the fundamental position of this object in the theory of order dimension.
Definition 2.6 (Order Ideal and Rank Polynomial) The order ideal of partial order P is
the subset I ⊆P, which satisfies that if y ∈I and x ≤P_ y, then x ∈I. Let I2 {r, s} (t)
=P _i t ^ {| I |}, where summation traverses all ordered ideals of P_ {r, s}. The
coefficient of t ^ k in I2 {r, s} (t) is equal to the number of ordered ideals of size k; The
value at t=1 is the ideal total number of orders. The ideal order corresponds one-to-one
with the inverse chain through "taking the maximum element", so the same polynomial
is also graded according to the size of the maximum element set of the inverse chain.
2.4
Pareto Support Points and Positive Weight Coverage
Definition 2.7 (Pareto point and positive weight support) Let P ⊂R 2 be a finite set. P
∈P is called a Pareto point. If q ∈P and q̸ = p do not exist, q_1 ≥p1 and q_2 ≥p2
(at least one inequality is strict). Let Par (P) be the Pareto point set. P is called a
positive weight support point. If w=(w_1, w_2) satisfies w_1>0 and w_2>0, such
that w · p ≥w · q holds for all q ∈P; Note Supp (P) as the support point set. For w ∈
R_ {>0} 2, let F_P (w)={p ∈P: w · p=x_ {q ∈P} w · q} be the surface of w
exposed on P.
Define 2.8 (positive weight coverage) for P ⊂R 2, where cov (P) is the smallest positive
integer k that satisfies the following conditions: w ^ (1),..., w ^ (k) ∈R {>0} 2, where
5
Par (P) ⊆∪_ {i=1} ^ k F ^ P (w ^ (i)). If there is no finite k, let cov (P)=∞. This
article also uses the term ’support coverage number’ cov_Sup (P), which is defined to
only cover Supp (P). Obviously, if Par (P)̸ = Supp (P), then cov (P)=∞; Section 5 will
provide precise criteria and a closed form for cov_stup.
2.5
Kendall distance
Definition 2.9 (Kendall distance): The Kendall distance d (L, L ’) between two linear
orders L, L’ on X is the number of unordered pairs {x, y} (x̸ = y) with opposite
directions. If L is fixed as the reference and L ’is written as an arrangement, then d (L,
L’) is equal to the reverse order of the arrangement. For the three linear orders L_1,
L_2, and L_3, denote d_12=d (L_1, L_2), d_13=d (L_1, L_3), and d_23=d (L_2,
L_3). References [7-8] provide the basic background of Kendall distance and Erd ő s –
Szekeres type combination boundary; The classic sources of most relationships can be
found in [9].
Table 1: Main Symbols of the Whole Text
Symbol
Meaning
First
appearance
J(L), M(L)
Join-irreducible and meet-irreducible element sets
Definition 2.4
KL
Standard context (J(L), M(L), ≤)
Definition 2.4
Pr,s, Sn
Rectangular standard example and n-order standard example
Definition 2.5
Ir,s(t)
Order-ideal rank polynomial
Definition 2.6
Supp(P),
cov(P)
Positive-weight support set and total Pareto coverage number
Definitions
2.7–2.8
d12, d13, d23
Three pairwise Kendall distances
Definition 2.9
3
The minimal form background of 3 finite lattices
This section answers the first account: It indicates how many objects and attributes are
required for a finite lattice L, and whether two minimum values can be reached
simultaneously. The conclusion is that the number of objects and attributes are
determined by the join irreducible element and meet irreducible element of L,
respectively, and the standard background reaches both lower bounds simultaneously;
The background of reaching the double lower bound has no other choice in the sense of
isomorphism.
3.1
Two Generative Lemma
Lemma 3.1 (Irreducible Element Generative Lattice) Let L be a finite lattice. For any x
∈L,
x=∨{j∈J(L): j≤x}, x=∧{m∈M(L): x≤m},
The empty join is set to 0, and the empty meet is set to 1.
[ Verified ]
The meaning of saving: Each finite element can be represented by the sum of all join
irreducible elements under it, and the empty union corresponds to the base element/
which is easily misunderstood as: treating this representation as any linear combination
independent of the lattice structure.
6
Prove the first equation first. Summarize x downwards. If x=0, the right end is an
empty join, equal to 0. If x ∈J (L), then x is in the right end set, and all elements in
the set are ≤x, so join equals x. If x̸ = 0 and x J (L), y exists by definition, and z<x
makes x=y ∨z. According to the inductive assumption, y is the join of the join
irreducible element below it, and z is no exception; The union of the two is still a subset
of {j ∈J (L): j ≤x}, and each j ≤y ∨z=x, so the join of this union still exists in x. On
the other hand, it contains all the irreducible elements below y and z, and its join is at
least y ∨z=x. The equation is sandwiched on both sides. Dually, if x=1, the right end
is an empty meet; If x ∈M (L) holds directly; If x̸ = 1 and x M (L), there exists y, z>x
such that x=y ∧z, and the second equation is obtained by upward induction.
Lemma 3.2 (Generative nature of object and attribute concepts) Let K=(G, M, I) be
the formal background and B (K) be its concept lattice.
( ’1’ ) Any concept (A, B) is equal to the join of {γ (g): g ∈A}; When the empty set
A=∅(∅, M) is the smallest element of B (K).
( ’2’ ) A meeting where any concept (A, B) is equal to {µ (m): m ∈B}; When the
empty set B=∅(G, ∅) is the largest element.
[ Verified ]
The meaning of preservation: The object concept is the fixed point of the object side
closure operator γ, and the attribute concept is duality given by the attribute closure/
easily misinterpreted as: treating any subset of objects as object concepts.
Prove that (1) let γ (g)=({g} ′, {g} ′). The closure of the extensions of these object
concepts in pairs is (∪_ {g ∈A} {g} ”) ”. Because A ⊆∪_ {g ∈A} {g} ′ ’⊆A ′’, and
A=A ′ ’is a closed extension, taking the closure yields A ′’=A. The join of a concept
lattice is calculated based on the extension closure, so the extension of the join is A and
the connotation is A ’, which is the concept. When A=∅, the extension of the concept
(∅, M) is empty and is the smallest element of the lattice. ( ’2’ ) Dually, the connotation
of attribute concepts is expressed as (∩_ {m ∈B} {m} ”) ”=B, because B ⊆... ⊆B ”=
B; The meeting of the conceptual lattice is calculated based on the intersection of
connotations, so the meeting is (A, B). When B=∅, it is the maximum element.
This leads to a simple fact that can be repeatedly used: if j ∈J (L) and j=x_1 ∨... ∨
x_t, then j=x_i holds for a certain i. Prove the induction of t: t=1 is obvious; When t
≥2, y=x_1 ∨... ∨x_ {t-1}, determined by the join irreducibility j=y or j=x_t; The
former belongs to the case of t-1. Dually, if m ∈M (L) and m=x_1 ∧... ∧x_t, then
m=x_i holds for a certain i.
3.2
Minimum number of objects and minimum number of attributes
Theorem 1 (exact size of minimum form background for finite lattices) Let L be a finite
lattice, K=(G, M, I) be any form background, and B (K) ∼= L. then
|G|≥|J(L)|, |M|≥|M(L)|.
And the concept lattice with standard background K1=(J (L), M (L), ≤) is isomorphic
to L. Therefore, the minimum number of objects required to represent L is exactly | J
(L) |, the minimum number of attributes is exactly | M (L) |, and the two minimum
values can be achieved simultaneously in the same formal background.
[ Verified ]
The meaning of saving: It indicates that the formal background of finite lattice L
requires at least | J (L) | objects and | M (L) | attributes, and both lower bounds can be
reached simultaneously/easily misread as: mixing the lower bounds of the number of
objects and attributes into the same condition, or thinking that writing multiple
7
repeated rows and columns can break through the lower bounds.
Prove the lower bound of the proof object. According to Lemma 3.2, B (K) is generated
by finite joining of the object concept {γ (g): g ∈G}. Let j ∈J (L). In L, j=∨_ {g ∈
G_j} γ (g) holds for a subset G_j ⊆G (which can be the concept of all objects). If
G_j is empty, then j=0, which contradicts j̸ = 0; Therefore, G_j is not empty. Based on
the simple fact above, there exists a condition where d_j ∈G_j such that j=γ (d_j).
Therefore, mapping j 7→d_j gives a injective representation of J (L) to G: if j̸ = j ′ and
g2j=g2 {j ′}, then γ (g2j)=j=j ′, which is contradictory. Therefore, | G | ≥| J (L) |.
Attribute lower bound duality. According to Lemma 3.2, B (K) is generated from the
attribute concept {µ (m): m ∈M} through finite meetings. For m ∈M (L), write m=∧
_ {m ′ ∈M m} µ (m ′), where M is not empty because m̸ = 1. From meet
irreducibility, m=µ (m ’) holds for a certain m’ ∈M m. Different meeting irreducible
elements correspond to different attributes, therefore | M | ≥| M (L) |.
Re prove that the standard background reaches the lower bound and achieves L. Define
x ∈L
A_x={j∈J(L): j≤x}, B_x={m∈M(L): x≤m}.
According to Lemma 3.1, x=∨A_x and x=∧B_x. Calculate A_x ’and B_x’ (in a
standard background, (j, m) ∈I if and only if j ≤m).
On the one hand, m ∈A_x ’only exists if j ≤m exists for all j ∈A_x. If m ∈B_x, i.e.
x ≤m, then j ≤x ≤m automatically holds; On the contrary, if all j ≤x satisfy j ≤m,
then their joint x is also ≤m, so m ∈B_x. So A_x ’=B_x. On the other hand, j ∈B
∈x ’only if j ≤m exists for all m ∈B ∈x. If j ∈A_x, i.e. j ≤x, from x=∧B_x, j ≤
m holds for all m ≥x; On the contrary, if j is less than or equal to all m ∈B_x, then j
is less than or equal to their meeting, that is, j ≤x. So, B_x ’=A_x.
Therefore, (A_x, B_x) is a concept of KL. Mapping ϕ: L →B (K_L), x 7→(A_x,
B_x) Preserving order: x ≤y implies A_x ⊆A_y, therefore ϕ (x) ≤ϕ (y); Conversely,
if A_x ⊆A_y, then taking join yields x=∨A_x ≤∨A_y=y. So ϕ is a sequential
embedding. To prove surjection, take a concept (A, B) of KL and let x=∨A. By
definition, for any m ∈M (L),
M ∈A ′ ⇔(for all a ∈A, a ≤m) ⇔x ≤m ⇔m ∈B_x.
The first equivalence comes from x being the minimum upper bound of A; Therefore, A
’=B_x. Since (A, B) are concepts, B=A′; The equation A=B ’=Bx’=A_x is derived
from the equation of Bx ’=A_x. So (A, B)=(A_x, B_x)=ϕ (x). So ϕ is bijective and
order preserving, therefore it is lattice isomorphism. The number of objects in KL is | J
(L) |, the number of attributes is | M (L) |, and together with the two proven lower
bounds, the entire conclusion is obtained. The J and M of an element lattice are both
empty sets, and there is a concept of empty background. The conclusion also holds true.
3.3
Achieving background uniqueness with double lower bounds
Theorem 2 (Isomorphism and uniqueness of minimal backgrounds) Let L be a finite
lattice, K=(G, M, I) is the formal background representing L, and | G |=| J (L) |, | M
|=| M (L) |. Then K is isomorphic to the standard background K1: there exists an
object set bijective α: G →J (L) and an attribute set bijective β: M →M (L), such
that for all g ∈G and m ∈M,
(g,m)∈I ⇔α(g)≤β(m).
Therefore, the minimal form background that reaches the double lower bound is unique
in the sense of isomorphism.
[ Verified ]
8
The meaning of saving: When the number of objects and attributes is equal to | J (L) |
and | M (L) |, respectively, the background is uniquely determined by the lattice
element x_m=∨{j ∈J (L): j ≤m} in the bijective sense/easily misread as: reading the
isomorphic and unique background as a fixed matrix row by row and column by
column, or ignoring label permutation.
Prove from Theorem 1 that every j ∈J (L) must be equal to some object concept γ (g).
Because | G |=| J (L) |, the mapping g 7→γ (g) must be a bijection from G to J (L): if
an object concept is not a join irreducible element, then at most | G | -1 object concept
remains to cover | J (L) | two different join irreducible elements, which is impossible; If
two objects give the same object concept, it is equally impossible. Remember this
bijection as α, that is, γ (g)=α (g). Dually, the attribute concept mapping m 7→µ (m)
on the attribute side is a bijection from M to M (L), denoted as β (m)=µ (m).
Finally, determine the association relationship. For g ∈G and m ∈M, there are
(g,m)∈I ⇔g∈m′ ⇔{g}′′⊆m′ ⇔γ(g)≤µ(m) ⇔α(g)≤β(m).
The second equivalence is that {g} ′ ’is the smallest closed extension containing g, while
m ′ is the extension of the attribute concept µ (m) containing m (specifically: if (g, m)
∈I, then m ∈{g} ′, so that every object in {g} ′’ is associated with m, hence {g} ′ ’⊆
m ′; On the other hand, if {g} ” ⊆m ’, we can obtain g ∈m’ from g ∈{g} ”, which is
(g, m) ∈I). Therefore, each association of K is uniquely determined by α, β, and lattice
order, and K is isomorphic to K1.
3.4
Examples and Boundaries
Table 2 lists the double lower bounds of several common finite lattices. Chain C_n has
n elements, and each element except for the minimum element covers exactly one lower
element, so | J (C_n) |=n-1; Except for the maximum element, every element is exactly
covered by an upper element, so | M (C_n) |=n-1. The Boolean lattice Bd has 2 ^ d
elements, the join irreducible element has d atoms, and the meet irreducible element has
d residual atoms, so the double lower bounds are d and d. The non distributive
structure of the diamond lattice M3 and the pentagonal lattice N5 makes their
irreducible elements not equal to the case of the chain, but the standard background
still works precisely.
Table 2: Minimum Background Size of Common Finite Lattice Forms
Finite lattice L
|L|
|J(L)|
|M(L)|
Minimum
size
Chain C4
4
3
3
3 × 3
Boolean lattice B3
8
3
3
3 × 3
Diamond lattice M3
5
3
3
3 × 3
Pentagonal lattice N5
5
3
3
3 × 3
Two issues need to be distinguished. Firstly, when pursuing the minimum number of
objects alone, must the number of attributes be equal to | M (L) |? Theorem 1 only
asserts the existence of standard backgrounds that simultaneously reach two bounds,
and does not assert that every background with an object count of | J (L) | has an
attribute count of | M (L) |; Theorem 2 provides the uniqueness of taking equal
moments on both sides simultaneously. Secondly, if we understand "minimum
background" as the minimum sum of the number of objects and attributes, then
9
reaching both lower bounds clearly also minimizes the sum | J (L) |+| M (L) |. These
two statements do not conflict, but readers should not confuse the optimal on one side
with the optimal on both sides simultaneously. This article only uses the caliber of
bilateral equality and explicitly states two equations in the theorem statement.
From a computational perspective, Theorem 1 transforms "finding the minimum set of
objects and properties for a finite lattice" into two pure lattice theoretic counts:
counting the join irreducible elements and the meet irreducible elements, and then
writing down the correlation matrix given by ≤. The correlation matrix of the standard
background may still be large (up to | J (L) | · | M (L) | bits), but its size is determined
by the lattice itself and does not depend on additional selection. This conclusion also
explains why the standard background plays both the roles of "minimum generation"
and "normative representation" in formal concept analysis, as seen in [2].
In terms of machine inspection, Section 7 will report: constructing standard
backgrounds for all 2550 closure systems (equivalent to labeled finite lattices) with no
more than 4 elements and verifying that the number of concepts is equal to | L | and
the number of failures is 0; For all 682 formal backgrounds where the number of objects
and attributes does not exceed 3, check one by one that the number of objects is not
less than join irreducible elements and the number of attributes is not less than meet
irreducible elements. The number of failures is 0. These readings only cover small scales
and are used to verify the construction and lower bound direction, and cannot replace
the general proof mentioned above.
3.5
Construction algorithm and complexity of standard background
The first two sections provide the concepts of existence and uniqueness. By converting
the proof into an executable process, a construction algorithm that does not rely on
enumerating all backgrounds can be obtained. The input is a finite lattice L order
relation table, or equivalently, a lower and upper covering table for each element; The
output is a formal background (J (L), M (L), ≤).
The first step is to traverse each element x, compare all elements that satisfy y<x,
retain those y that do not have z such that y<z<x, and obtain the lower cover set C_x.
The union of all C_x is J (L). Dually, retaining the components of the upper cover set
yields M (L). Step two, for each a ∈J (L) and x ∈L, read a ≤x in the order table.
Step three, fill in row a and column x as true if and only if a ≤x, and fill in the rest as
false. Step four, delete columns that did not appear in step two; By definition, the
column that appears is exactly M (L).
The correctness of the algorithm directly comes from the definitions of bottom coverage
and top coverage. Because the relationship ≤is the minimum transitive closure
generated from the lower covering relationship, the determination of a ≤x can also be
based on a depth first search along the upper covering table without reading the full
order table. If | L | represents the size of the lattice and e represents the number of
coverage relationships, then preprocessing and generation of the coverage table require
O (| L | ^ 2) comparisons; Constructing a row by row correlation matrix requires O (| J
(L) | · | M (L) |) writes. Since both J (L) and M (L) are subsets of L, the time upper
bound is O (| L | ^ 2+| J (L) | | M (L) |) and the spatial upper bound is O (| J (L) | | M
(L) |). When | L | is large and | J (L) | and | M (L) | are small, the storage capacity of
the standard background can be significantly lower than that of the full order table.
This algorithm also provides an invariant that is easy to check: the number of truth
values in each row of the correlation matrix is denoted as d_a, which is equal to the
10
extension number of all concepts containing the irreducible element a; The number of
truth values in each column is denoted as u-x, which is equal to the number of
irreducible elements in the inner extension of concept x. The two lower bounds | G | ≥|
J (L) | and | M | ≥| M (L) | can be explained as follows: for any background to be
isomorphic to L, its object count must accommodate at least all join irreducible
elements, and its attribute count must accommodate at least all meet irreducible
elements. The standard background assigns these two types of roles to the lower
irreducible element and the upper irreducible element, thus achieving both lower
bounds simultaneously.
It should be emphasized that the algorithm constructs a unique standard background,
not all minimum backgrounds. The premise states that in the sense of isomorphism, the
only background that reaches the double lower bound is the standard background. This
uniqueness allows the machine detection in Chapter 3 to only compare whether the
standard background is isomorphic to L, without having to enumerate all double lower
bound backgrounds one by one.
3.6
Transposition Background, Dual Lattice, and a Check Example
The standard background also has a natural transpose object. Let KL ^ T=(M (L), J
(L), I ^ T), where the object set takes M (L) and the attribute set takes J (L), and the
association relationship is defined as m I ^ T j if and only if j ≤m. The number of
objects and attributes in this transposed background are | M (L) | and | J (L) |,
respectively, swapped with the two sides of K1. A natural question is: What is the
concept lattice of KL ^ T?
Proposition 3.3 (Dual lattice of transposed background). Let L be a finite lattice, KL be
the standard background, and KL ^ T be its transpose. Then B (KL ^ T) is isomorphic
to the dual lattice L ^ op of L. Specifically, KL ^ T generally does not represent the
minimum background of L, but rather the standard background of L ^ op.
[ Verified ]
The meaning of saving: transpose the standard background to represent the dual lattice
L ^ op, rather than the minimal representation of the original lattice L/easily
misinterpreted as: treating the transposed background as the standard background
representing L.
prove. For x ∈L, let Bx={m ∈M (L): x ≤m}, and A_x={j ∈J (L): j ≤x}. In KL ^
T, the derived set of the transpose relationship I ^ T for Bx is
B ∈x ’={j ∈J (L): For all m ∈B ∈x, j ≤m}.
According to Lemma 3.1, the dual equation x=∧Bx, j ≤x only holds for all m ∈Bx
when j ≤m. Therefore, Bx ’=A_x. Dually, the derived set of A_x is A_x ’={m ∈M
(L): for all j ∈A_x, j ≤m}, and from x=∨A_x, A_x’=B_x. Therefore, (B_x, A_x)
is a concept of KL ^ T. Mapping ψ: L ^ op →B (KL ^ T), x 7→(Bx, A_x) Order
preservation: In L ^ op, x ≤y happens to be y ≤x in L, at which point Bx ⊆By, i.e.,
ψ (x) ≤ψ (y), contains order in the extension of the concept lattice. On the other
hand, the relationship between B, x, and y implies that for all m ≥x, there is m ≥y. If
we take a meeting, we get x ≥y, which means y ≤x. Therefore, ψ is an ordered
embedding. Fullness Theorem 1: If we take the concept of KL ^ T (B, A), let x=∧B,
then B ’=A, A’=B {x}, and thus (B, A)=(B, A), A_x). So ψ is lattice isomorphism.
Certificate completed.
This proposition provides two direct inferences. Firstly, when L is self dual, L ∼= L ^ op,
KL ^ T, and KL all represent the same lattice; If | J (L) |=| M (L) |, Theorem 2 forces
11
KL ^ T to be isomorphic with KL. Secondly, when L is not self dual, KL ^ T represents
another lattice and cannot be used as the minimum representation of L. Both
statements indicate that Theorem 2 has an exact boundary for "uniqueness in the sense
of isomorphism": uniqueness only holds when the target lattice L is fixed and the
number of objects and attributes are equal, without mixing the dual lattice into the
same comparative class.
The following small example can be directly verified. Take the diamond lattice M3={0,
a, b, c, 1}, where a, b, and c are the union of three atoms that cannot be compared
pairwise, with 0 being the smallest element and 1 being the largest element. The join
irreducible elements of M3 are a, b, c, and meet. The irreducible elements are also a, b,
and c; The meeting of any two different atoms is 0, so a, b, and c cannot be written as
meetings of larger elements. The 3 rows and 3 columns correlation matrix of the
standard background is
Row A: 1 0 0; Row b: 0 1 0; Line c: 0 0 1.
That is, diagonal matrix. Its concepts are exactly five: (∅, {a, b, c}), ({a}, {a}), ({b},
{b}), ({c}, {c}), ({a, b, c}, ∅), which are arranged in a diamond shape with 0<a, b, c<1
according to their extension, and are exactly M3. After transposition, the matrix
remains unchanged and the concept lattice remains unchanged; This is consistent with
the self duality of M3.
This example also illustrates that the lower bound of Theorem 1 can be taken as equal:
the number of objects 3=| J (M3) |, and the number of attributes 3=| M (M3) |. If a
diagonal position in the standard background is changed to 0, such as making a no
longer associated with a, the extension closure of the object concept will merge, the
number of concepts will decrease from 5 to 4, and it will no longer be isomorphic to M3;
If another row and column are added, the number of objects or attributes will exceed
the lower bound. Although it may still represent M3, it is no longer the minimum
background. The statement in Theorem 2 that ’item by item correlation is determined
by lattice order’ is manifested in this three row three column matrix as diagonal
positions must be 1, non diagonal positions must be 0, and there are no free positions.
Isometric three-order construction
Three orders
Block design
Isometric map
Local type
Blocks of the construction realize local order types iso-
metrically inside a global three-order configuration.
• order A
• order B
• order C
• isometry
Figure 2: Blocks of the construction realize local order types isometrically inside a global three-
order configuration.
12
4
Linear extension, order ideal, and order dimension of 4
rectangular standard examples
This section deals with the second account. The rectangular standard example P_ {r,
s} is a partial order with a height of 2: A and B are each anti chain, and only the first
p=min (r, s) is not forced to compare the A-B elements. We will see two types of
counting for linear extension: "all A first" and "only one pair of diagonal jumps"; Rank
polynomials with ideal order are classified according to the selected elements on the
B-side; The order dimension is exactly equal to p, as long as r and s are ≥2.
4.1
Two type decomposition of linear extension
Theorem 3 (Linear Extended Count of Rectangular Standard Example): Let r, s ≥1,
p=min (r, s), M=max (r, s). The total number of linear extensions of P_ {r, s} is
e(P_{r,s})=r!s!(1+1/M)=r!s!+p(r−1)!(s−1)!.
More precisely, all linear extensions are divided into two types that do not intersect
with each other:
(I) All A elements are ranked before all B elements, counting r! S!;
(II) There exists a unique j ∈{1,..., p} that gives linear extension a mandatory form
(Any arrangement of A \ {a_j}), c_j, a_j, (any arrangement of B \ {c_j}),
Count p (r −1)! (s−1)!.
[ Verified ]
The meaning of saving: The linear extension of the rectangular standard example P_
{r, s} is r! S! (1+1/M), Among them, M=max (r, s), and given by the two type
decomposition/easily misread as: read the linear extension of the inverse chain P_ {r,
s} as r! S! Missing mixed contributions.
Prove a linear extension L of any P_ {r, s}. Observe it according to the positions of A
and B.
Scenario 1: All A’s are before all B. At this point, there are no constraints within A and
no constraints within B. Any arrangement of A (r! Types) followed by any arrangement
of B (s! Types) will automatically satisfy all A-B mandatory relationships. Therefore,
this type has r! S! One.
Scenario 2: There exists a B element that appears before an A element. Let c_j be the
earliest B element to appear in linear extension. Because before c_j, only element A
can appear (according to the earliest nature), and the mandatory relationship requires
a_i<c_j for all i̸ = j (if j ≤p); If j>p, then all a_i<c_j, and therefore all A must have
existed before c_j, which cannot be earlier than a_i). Therefore, j ≤p, and before c_j
happens to be a certain arrangement of A \ {a_j}. Next, does a_j have to be after
c_j? By knowing that c_j<a_j before a_j (otherwise c_j would not have appeared
before a certain A); For any k̸ = j, whether k ≤p or k>p, there is a mandatory
relationship a_j<c_k, so a_j must be earlier than all other B elements. So the first
four segments of linear extension are completely forced to
A\{a_j}, b_j, a_j, B\{b_j}.
Within the paragraph, A \ {a_j} and B \ {c_j} are each unconstrained and have (r −
1)! With (s-1)! Arrange the species. J can be chosen from {1,..., p}; The linear
extensions given by different j are different at the "earliest B element", so the two types
and different j do not intersect with each other. The total sum is p (r −1)! (s−1)!.
Substitute p=min (r, s), M=max (r, s): p (r −1)! (s−1)! = r!s! ·p/(rs)=r! s!/M, So
the sum of the two types is r! S! (1+1/M).
13
Inference 3.1 (Count and diagonal reversal probability of standard examples) takes r=
s=n. then
e(S_n)=n!n!(1+1/n)=n!(n+1)(n−1)!.
In the uniform random linear extension of S n:
( ’1’ ) The probability of type I is n/(n+1), and the probability of type II is 1/(n+1);
( ’2’ ) For a fixed k ∈{1,..., n}, the event "c_k ranks before a_k" corresponds precisely
to the parameter j=k in type II, with a probability of 1/[n (n+1)];
( ’3’ ) These n diagonal reversal events are mutually exclusive, and their union is type
II; Under Type II conditions, the inverted diagonal pairs of indicators are uniformly
distributed on {1,..., n}.
[ Verified ]
The meaning of saving: The linear extension of the square standard example P_ {n, n}
is n! (n+1) (n-1)! And the probability of type I is n/(n+1), the probability of type II is
1/(n+1), and the fixed diagonal reversal probability is 1/[n (n+1)]. It is easy to
misunderstand that diagonal reversal is regarded as a symmetry shared by all
extensions, or that the two types of probabilities are complementary to each other and
then separated into a third type.
Prove that the count of Type II is n ((n-1)! )2, Type I count is (n!) 2; The total number
is n! 2 (n+1)/n, so the proportion of type I is n/(n+1), and the proportion of type II is
1/(n+1). ( ’2’ ) The fixed count of type II with j=k is (n-1)! )2, Divide by the total
number n! 2 (n+1)/n=n! (n+1)(n−1)! Get (n-1)! /[n! (n+1)]=1/[n (n+1)]. ( ’3’ ) The
definition of Type II is that there happens to be a B element c_j before its paired A
element a_j; The same linear extension cannot have two such diagonal pairs, because if
both x_i<a_i and x_j<a_j hold, then the mandatory relationship a_j<x_i and
a_i<x_j results in a cycle of a_j<x_i<a_i<c_j<a_j. The story pieces are mutually
exclusive, with a probability of n · 1/[n (n+1)]=1/(n+1) consistent with the proportion
of Type II; The fixed count of j is independent of j, so the conditional distribution is
uniform.
Inference 3.2 (Probability of Random Arrangement in Extended Set): The probability
of uniformly randomly arranging the (r+s) elements of A ∪B into a linear extension of
P_ {r, s} is
e(P_{r,s})/(r+s)!=(1+1/M)/C(r+s,r),
Among them, C (r+s, r) is the binomial coefficient. When r=s=n, the probability is
(n+1)/[n · C (2n, n)]. Prove by simply placing r! S! /(r+s)! =Substitute 1/C (r+s, r)
into Theorem 3.
Two small examples can be directly verified with the formula. P_ {1,1} is a binary anti
chain, linearly extended to 2! =2. Formula gives 1! ·1! ·(1+1)=2. The constraints of
P_ {2,2}=S2 are a1<b2 and a2<b1. There are a total of 24 arrangements of the four
elements, and 6 of them satisfy both constraints. The formula gives 2! ·2! ·(1+1/2)=6;
Among them, there are 4 types I and 2 types II. P_ {3,3}=S3 gives 6 · 6 · (4/3)=48, of
which 36 are Type I and 12 are Type II.
[ Verified ]
The meaning of saving: The probability of a random permutation being a linear
extension of P_ {r, s} is equal to e (P_ {r, s})/(r+s)! That is, (1+1/M)/C (r+s, r)/is
easily misinterpreted as: treating this probability as 1/C (r+s, r) and ignoring the
additional terms of type II.
prove. According to the two type decomposition of Theorem 3, e(P_{r,s})=r! s!(1+1/
M); Divide it by (r+s)! And use r! S! /(r+s)! =1/C(r+s,r), We obtain e (P_ {r, s})/
14
(r+s)! =(1+1/M)/C (r+s, r). Taking r=s=n yields (1+1/n)/C (2n, n)=(n+1)/[n · C
(2n, n)]. Certificate completed.
4.2
Ordered Ideal Rank Polynomials
Theorem 4 (Order Ideal Rank Polynomials of Rectangular Standard Example): Let r, s
≥1, p=min (r, s). The generation function of the order ideal of P_ {r, s}, graded by
size, is as follows:
I2 {r, s} (t)=P _ {I is an ordered ideal t ^ {| I |}=(1+t) ^ r+t ^ r ((1+t) ^ s+p −1).
Obtain the ideal total number of sequences at t=1 (also equal to the total number of
reverse chains)
I_{r,s}(1)=2^r+2^s+p−1.
[ Verified ]
The meaning of saving: The order ideal rank polynomial of the rectangular standard
example is (1+t) ^ r+t ^ r ((1+t) ^ s+p −1), which gives the total number of reverse
chains at t=1/easily misread as: treating the order ideal count as a simple product of
the two endpoints of the chain, omitting the mixing term.
Prove that the intersection between ordered ideal I and B is B ′=I ∩B, and the
intersection with A is A ′=I ∩A. Lower closure requirement: If c_j ∈B ′, then all a_i
satisfying a_i<c_j must be in A ′. Divide into three categories based on the size of B ’.
Type 1: B ’=∅. At this point, A ’can take any subset of A, and the generating function
is P _ {A’ ⊆A} t ^ {| A ’|}=(1+t) ^ r.
The second type: B ’={c_j} is a set of single elements and j ≤p. At this point, the
only precursor that is not required by c_j is a_j; All other A \ {a_j} must be in A ’. So
there are only two possibilities: A ’=A \ {a_j} (size r −1) or A’=A (size r). For each
j, the weight is t · (t ^ {r −1}+t ^ r); There are p such j, totaling p (t ^ r+t ^ {r+1}).
Category 3: Other non empty B ’. There are two scenarios: B ’contains an element with
j>p (if s>p), or B’ contains at least two elements. For any such B ’, at least one
unpaired a_j is exempted, or two single element exemptions cannot hold
simultaneously, so all A must be in A’: check as follows. If both c_j and c_k are in B ′
and j̸ = k, then c_j requires a_k ∈A ′, and c_k requires a_j ∈A ′, while the other
elements in A are also covered by their respective precursor requirements, so A ′=A; If
c_j (j>p) is in B ’, it requires all A precursors, and likewise A’=A. Therefore, this type
of A ’can only be A, and the generating function is t ^ r multiplied by the generating
function "B’ is the total subset of B except for the empty set and p single elements":
t^r[(1+t)^s−1−p t].
Add up the three categories:
(1+t)^r+t^r((1+t)^s−1)+p(t^r+t^{r+1})=(1+t)^r+t^r((1+t)^s+p−1).
This is the required formula. Let t=1 obtain 2 ^ r+2 ^ s+p −1. The maximum meta
sets of ordered ideals and anti chains correspond one-to-one, so the same number is also
the total number of anti chains.
When r=s=n, I_{n,n}(t)=(1+t)^n+t^n((1+t)^n−1+n), The total number is 2 ^ {n+
1}+n −1. When n=1, there are 4 order ideals for binary reverse chains, and the
formula gives 4; N=2 gives 9; N=3 gives 18.
4.3
Order dimension of rectangular standard examples
Theorem 5 (Order Dimension of Rectangular Standard Example): Let r and s be
greater than or equal to 2. then
15
dim(P_{r,s})=min(r,s).
[ Verified ]
The meaning of saving: When r and s are greater than or equal to 2, the order
dimension of the rectangular standard case is given by the explicit formulas of min (r, s)
and max (r, s), and the corresponding lower bound of the dimension is taken/easily
misunderstood as: equating the order dimension with the maximum anti chain width,
or assuming that the two-dimensional standard case is always a two-dimensional partial
order.
Prove that symmetry can be set to 2 ≤r ≤s, where p=min (r, s)=r. Prove that the
lower bound dim (P_ {r, s}) is ≥r. Consider r for diagonal elements (a_i, c_i), i=1,...,
r; They are incomparable in P_ {r, s}. Let L_1,..., L_k be an implementation of P_
{r, s}. For each i, if all linear orders satisfy a_i<x_i, then the intersection set contains
a_i<x_i, which contradicts incomparability; Therefore, there exists a certain L that
makes c_i<a_i. The following explains that the same linear order cannot
simultaneously bear two different i. Assuming that a certain L has both x_i<a_i and
x_j<a_j, where i̸ = j. Because P_ {r, s} requires a_j<c_i (j̸ = i) and a_i<c_j (i̸ = j),
these two relationships must also hold in L. so
a_j<b_i<a_i<b_j<a_j
Forming a strict cycle and contradiction. Therefore, r indicators require r different
linear orders, k≥r, The lower realm is established.
Further prove that the upper bound dim (P_ {r, s}) ≤r. When r ≤s, construct r linear
orders L_1,..., L_r as follows. Fixed an index k ∈{1,..., r}, where A {̸= k} represents
all A i (i̸ = k); Arrange them in any fixed order at the top, followed by b_k and a_k in
that order; The last block first contains the additional elements x_ {r+1},..., x_s (in
ascending order if k=1, descending order if k=2, and ascending order for the rest of k),
and then any fixed order of B_ {̸= k}={c_j: j ≤r, j̸ = k}. Using abbreviations:
L_k = A_{̸=k}, b_k, a_k, E_k, B_{̸=k},
Among them, E2 is the arrangement of additional B elements, and E1 and E2 are
opposite to each other (when s>r; If s=r, then E_k is empty, although there is no such
term. Check the intersection below.
All mandatory relationships hold in every L_k: if a_i<c_j and j ≤r. When j=k, i̸ = k,
a_i is located in the first block and c_k is located in the second block, so a_i is before
c_k, that is, a_i<c_k. When j̸ = k, c_j is located in the B {̸= k} segment of the last
block, while all A elements (A {̸= k} of the first block and a_k of the third block) are
before the last block, so a_i<c_j. If j>r, then c_j belongs to E_k, located at the
beginning of the last block, but after all A and before B {̸= k}, so for all i, a_i<c_j.
Therefore, all mandatory relationships of P_ {r, s} belong to intersections.
Recheck that each pair of incomparable elements has their direction reversed in a
certain L_k. Take the diagonal pair (a_k, c_k) with c_k<a_k in L_k. A-A pair (a_i,
a_j) (i<j): In L_j, a_i belongs to the first block and a_j is located in the third block,
taking a_i<a_j; In L_i, a_j belongs to the first block and a_i is located in the third
block. Taking a_j<a_i, both directions appear. B-B pair (c_i, c_j) (i<j ≤r): In L_j,
c_j is located in the second block and c_i is located in the last block, taking c_j<c_i;
In L_i, c_i is located in the second block and c_j is located in the last block, taking
c_i<c_j, both directions appear. Extra B element c_e (e>r) and standard B element
c_j (j ≤r): In L_j, c_j is located in the second block, and c_e is located in the last
block, so c_j<c_e; Taking k̸ = j (r ≥2 ensures existence), in L_k, c_e is located at
the beginning of the last block in E_k, while c_j is located in the B {̸= k} segment, so
16
c_e<c_j; Both directions appear. Two additional B elements, c_e and x_f (e, f>r), are
arranged in opposite directions in the E segment of L_1 and L_2, hence they appear in
both directions. Extra B element and any A element: all A elements are before E, so in
all L, k, A<b, e, which is the mandatory direction in partial order. Finally, if s=r, there
are no additional B elements, and the part involving additional elements in the above
check is empty, the conclusion still holds.
Therefore, the intersection of r linear orders is exactly P_ {r, s}, dim (P_ {r, s}) ≤r.
Combining the lower bound, dim (P_ {r, s})=r=min (r, s).
If r>s, consider duality. Dual P_ {r, s} ^ d corresponds to a_i ↔b_i, A ↔B is
isomorphic to P_ {s, r}: the original relationship a_i<c_j becomes the inverse
relationship between element B and element A after duality is taken, and the exemption
condition for pairing i=j ≤p remains unchanged. The order dimension remains
unchanged under duality, because by reversing each linear order in the implementation,
the intersection becomes the duality of the original partial order. Therefore, dim (P_
{r, s})=dim (P_ {s, r})=s=min (r, s). The theorem is proven.
Table 3: Exact Counts for Several Rectangular Standard Examples
(r, s)
p =
min(r, s)
e(Pr,s)
Ir,s(1)
dim(Pr,s)
(1, 1)
1
2
4
Degenerate (Theorem 5 not
applicable)
(2, 2)
2
6
9
2
(3, 3)
3
48
18
3
(4, 4)
4
720
35
4
(2, 4)
2
60
22 + 24 + 1 = 21
2
(3, 4)
3
180
23 + 24 + 2 = 26
3
In Table 3, (1,1) is a binary anti chain with an order dimension of 2 instead of min (1,1)
=1; This is precisely why Theorem 5 limits r and s to ≥2. For r=1, s ≥2, P_ {1, s}
with a binary anti chain and an additional fully ordered directional constraint, the order
dimension remains 2; This article does not require this degenerate branch, so it will not
be expanded.
In terms of machine inspection, Section 7 report: For all 16 sets of parameters with 1 ≤
r and s ≤4, state compression dynamic programming and exhaustive permutation were
used to verify the formula of Theorem 3 using two different paths, with a difference of 0;
Check all coefficients of Theorem 4 for the same 16 sets of parameters using two paths:
subset closure judgment and generation function stratified by B ’, with a difference of 0;
Check whether the intersection constructed explicitly by Theorem 5 for all 16 sets of
parameters with 2 ≤r and s ≤5 is exactly equal to the target partial order and ordinal
min (r, s), with a failure rate of 0.
4.4
The coefficient expansion and special values of 4.4 rank polynomials
Theorem 4 states that I {r, s} (t) can be fully expanded. If C (n, j)=0 and j<0 or j>n,
then for each k belonging to {0,..., r+s}, the coefficient of t ^ k is
[t^k] I_{r,s}(t) = C(r,k) + C(s,k−r) + (p−1)·1_{k=r}.
The first term on the right side of the equation comes from the ideal selection of A:
choose k elements from r; The second item comes from selecting k-r from B after A is
17
fully selected as a whole; The third term comes from p-1 "small" ideals containing only
A, all of which fall on the term t ^ r. The sources of the three items do not overlap with
each other, so the sum of the coefficients can be directly verified.
Let t=1 to obtain I2 {r, s} (1)=2 ^ r+2 ^ s+(p −1), which is the total formula of
Theorem 3. Let t=0 to obtain I2 {r, s} (0)=1, corresponding to an empty ideal. The
highest secondary coefficient is 1, corresponding to the unique maximum ideal A ∪B.
These two endpoint values, together with the total count, form the three basic check
points of the rank polynomial.
Taking r=1, s=3, p=1 as an example, I2 {1,3} (t)=(1+t)+t (1+t) ^ 3=1+2t+3t 2+3t
3+t 4. The coefficients represent in sequence: 1 empty ideal, 2 ideals of size 1 (either
selecting A alone or selecting a single element of B), 3 ideals of size 2, 3 ideals of size 3,
and 1 ideal of size 4. Taking r=2, s=2, p=2 as an example, I2 {2,2} (t)=(1+t) ^ 2+t ^
2 ((1+t) ^ 2+1)=1+2t+3t 2+2t 3+t 4. At this point, the total number is 9, which is
consistent with the ideal count of S2 in Table 2 of Chapter 2.
Two structural facts can also be read from the coefficient formula. Firstly, for k<r, the
coefficient is exactly C (r, k), because at this time there are no B elements that can
enter the ideal, and all ideals can only be selected from A. Secondly, for k ≥r, the
contribution of part B is given by C (s, k −r), and the choices of A and B are
independent of each other under the condition that "A is fully selected". The diagonal
condition a_i<b_i only excludes the influence of p −1 small ideals containing only A
on the low-end coefficients; Once A is fully selected, all subsets of B are allowed, so the
high-end coefficients are the same as those of ordinary binary backlinks. The
segmentation phenomenon of "low-end constrained, high-end fully free" is the core
feature of rectangular standard case rank polynomials.
4.5
Random Order Ideal Size Mean and Variance
The rank polynomial not only gives the number of each size, but also the first two
moments of the size of the ideal uniform random order. By considering I2 {r, s} (t) as
the derivative of the probability generating function at t=1, a closed form can be
directly obtained.
Proposition 4.1 (The first two moments of a random order ideal). Let I be uniformly
selected among all ordered ideals of P_ {r, s}, denoted as N=I2 {r, s} (1)=2 ^ r+2 ^
s+p −1, p=min (r, s). then
E|I| = [r2^{r−1} + r(2^s+p−1) + s2^{s−1}] / N,
E[|I|(|I|−1)] = [r(r−1)2^{r−2} + r(r−1)(2^s+p−1) + 2rs2^{s−1} + s(s−1)2^{s−2}] /
N.
[ Verified ]
The meaning of preservation: The mean and variance of a uniform random order ideal
are explicitly given by N=2 ^ r+2 ^ s+p −1 and the symmetric decomposition of the
standard case, which can be easily misunderstood as treating the order ideal as an
independently selected subset and calculating the variance according to a binomial
distribution.
prove. For any random variable K with a non negative integer value, the probability
generation function G (t)=P _k Pr (K=k) t ^ k satisfies E K=G ′ (1) and E [K (K-1)
]=G ′′ (1). In this question, G (t)=I2 {r, s} (t)/N. Take the derivative of I2 {r, s} (t)=
(1+t) ^ r+t ^ r Q (t), where Q (t)=(1+t) ^ s+p −1
I′_{r,s}(t)=r(1+t)^{r−1}+r t^{r−1}Q(t)+t^r Q′(t).
Substitute t=1 and use Q (1)=2 ^ s+p −1, Q ’(1)=s2 ^ {s −1}, to obtain the first
18
equation. Further differentiation:
I′′_{r,s}(t)=r(r−1)(1+t)^{r−2}+r(r−1)t^{r−2}Q(t)+2r t^{r−1}Q′(t)+t^r Q′′(t).
At t=1, Q ′′ (1)=s (s −1) 2 ^ {s −2}, and the second equation can be obtained by
organizing it. Dividing the two equations by N is the proof. Certificate completed.
Two small parameters can be directly verified. Take r=s=2, p=2, and coefficients of 1,
2, 3, 2, 1, N=9; Directly calculate P k c_k=2+6+6+4=18, therefore the mean is 2;
Pk(k−1)c_k=6+12+12=30, Therefore, the second-order descent moment is 10/3, and
the variance is 10/3+2-4=4/3. The formula gives N=4+4+1=9, with a first-order
molecule of 2 · 2+2 · 5+2 · 2=18 and a second-order molecule of 2 · 1 · 1 · 1 · 5+2 · 2 ·
2 · 2 · 2+2 · 1 · 1=2+10+16+2=30, which is completely consistent.
Take r=1, s=3, p=1, and coefficients of 1, 2, 3, 3, and 1, N=10, The first-order molecule
is 2+6+9+4=21, with an average of 2.1. The formula gives 1 · 1+1 · 8+3 · 4=1+8+12=
21, which is also consistent. When s is much greater than r, N is dominated by 2 ^ s,
and the mean is approximately s/2 plus the low order term brought by side A; This
indicates that the typical size of the random order ideal in P_ {r, s} is determined by
the number of elements on the longer side B and the independent selection probability
of 1/2, while the forcing relationship on the A side only changes the low-end additional
term. The 2rs2 ^ {s-1} term in the variance formula is the independent cross term
chosen by A and B after A is fully selected as a whole, and it increases linearly with the
simultaneous increase of r and s.
Comparing these two moments with the values in Table 8, it is also possible to manually
check if there are any missing terms in the expansion of the generating function: Table
8 shows N=I2 {r, s} (1), and the numerator of the first-order moment can be obtained
by multiplying the coefficients of the row parameters by k and summing them up. If
readers find that a certain N is incompatible with the corresponding mean formula, it
indicates that there is at least one error in the coefficient table or formula; This double
check of "total sum plus first-order moment" does not rely on machine inspection and
can also be directly used for paper and pen verification of small parameters.
5
Positive weight coverage structure of Pareto frontier
This section deals with the third account. The positive weighted linear scalar on a
two-dimensional finite point set can only take points on the right positive boundary
surface of the convex hull; Once the Pareto front contains non support points located
below the convex hull, it is impossible to cover all Pareto points with strict positive
weight scalars. After limiting the target to covering support points, the problem has an
exact path that covers the answer.
5.1
Convex hull characterization of support points
Lemma 5.1 (Positive Weight Support and Positive Normal Plane) Let P ⊂R 2 be a
finite set, p∈P. If and only if there exists a surface F of the convex hull conv (P), p ∈
Supp (P) is such that p ∈F and the outer normal cone of F contains a strictly positive
vector w ∈R_ {>0} 2. Equivalently, p is located on an edge (or endpoint of that edge)
whose outer normal is strictly positive.
[ Verified ]
The meaning of saving: Positive weight support points are precisely those points on the
19
convex hull that contain strict positive normal vectors in the outer normal cone. It is
easy to misunderstand that Pareto points are directly equivalent to positive weight
support points, ignoring that non convex front points can only be supported by non
negative weights.
Prove that if w ∈R_ {>0} 2 makes w · p=x_ {q ∈P} w · q, then the maximum value
of the linear function x 7→w · x on the compact convex set conv (P) is equal to w · p.
Therefore, face-w (conv (P))={x ∈conv (P): w · x=w · p} is a surface containing p, and
its normal direction is w>0. Conversely, if p is on a surface with an outer normal w>0,
then w · p takes the maximum value on conv (P), and therefore also takes the maximum
value on P, p∈Supp(P). The faces of a two-dimensional polyhedron only have vertices
and edges (as well as the entire polyhedron, and when w̸ = 0 and conv (P) is bounded,
the entire polyhedron cannot be the maximum face), so the latter statement holds true.
The face normal cone correspondence of convex polyhedra can be found in [10-11].
Fix P below and only examine the Pareto point. Arrange Par (P) in ascending order
according to the first coordinate; Due to the incomparability of any two Pareto points,
their second coordinates must strictly decrease. Let the upper right boundary of conv
(P) pass through s vertices in sequence
v_1,v_2,. . . ,v_s,
These vertices happen to be the endpoints of edges whose outer normal is strictly
positive (s ≥2 when | Par (P) | ≥2). The line segment between adjacent vertices v_i
and x_ {i+1} is denoted as e_i and is referred to as the positive edge of P; The slope
of e2 must be negative, so there exists a strictly positive normal w_i perpendicular to
e2 in a unique direction (with a positive multiple difference). All P points falling on e2
(including endpoints and points that may be located relatively internally) satisfy w_i ·
p=constant and are simultaneously taken as the maximum value by w_i. Pareto points
located below the normal edge or on non normal edges are not on any normal plane and
therefore are not support points.
For each positive edge e_i, let m_i=| P ∩e_i | (including two endpoints). If m_i ≥3,
then the relative interior of e_i contains at least one P point, which is called a forced
edge: any positive weight w that wants to cover this interior point must make the point
in facew_w (conv (P)), and the face containing the relative interior point of the edge
can only be the entire edge, so w must be in the same direction as w_i, and this weight
covers the entire P ∩e_i. If m_i=2, then e_i only has two endpoints and there are no
internal points that must be covered by the normal direction of the edge, which is called
an unconstrained edge.
5.2
Minimum coverage of support points
Theorem 6 (Path formula for two-dimensional positive weight support coverage): Let P
⊂R 2 be a finite set and Par (P) be a Pareto point set.
( ’1’ ) If | Par (P) |=1, then Supp (P)=Par (P), cov_stup (P)=1.
( ’2’ ) If | Par (P) | ≥2, let the positive edges be e1,..., e2 {s −1}, and the vertices be
v1,..., vvs, m1=| P ∩e2 |, forcing the edge set F={i: m ≥3}, f=| F |. Remove all the
endpoints of the forced edges from the path v1- v2-... - vws, and the remaining vertices
form several continuous segments with lengths of r1,..., r_t (ignoring empty segments).
then
Supp(P)=∪_{i=1}^{s−1}(P∩e_i), cov_sup(P)=f+P_{j=1}^t ceil(r_j/2).
( ’3’ ) Specifically, if all Pareto points are in strictly convex positions and are supported
(i.e., s vertices, each positive edge containing only two endpoints), then cov_stup (P)=
20
ceil (s/2); If all positive edges contain internal P points (all mandatory), then cov_stup
(P)=s −1.
[ Verified ]
The meaning of saving: The positive weight support coverage of a two-dimensional
finite point set is equal to the minimum number of segments that support points on its
Pareto chain grouped by continuous paths, and an explicit path formula is given/easily
misunderstood as: reading the coverage number as the number of support points itself,
ignoring the same positive weight can maximize multiple collinear points simultaneously.
Prove that (1) a single point set is obviously obtained by any positive weight, and only
one weight is needed.
( ’2’ ) Prove the expression of Supp (P) first. According to Lemma 5.1, support points
can only be on the positive edge or the positive edge endpoint; On the contrary, every
point on the positive edge is taken as the maximum value by the positive normal w_i of
that edge, so it belongs to Supp (P). So Supp (P)=∪_i (P ∩e_i).
Further prove the lower bound. Each forced edge e_i contains a relative internal point
pui, and any weight covering pui must be in the w_i direction. However, one weight
can only correspond to one normal direction, so f forced edges require f different weights
from each other; These weights each precisely expose a surface on e2, without covering
points on other positive edges. After removing the forced edge endpoints, consider any
remaining continuous segment containing r vertices that have not yet been covered by
the forced edge weights. Any strictly positive weighted face w exposed on a
two-dimensional convex polygon can have at most one edge and therefore contain at
most two vertices; If there are two vertices, they must be the endpoints of the same
edge, that is, two adjacent vertices on the path. If w exposes vertices, then it only
contains one vertex. Due to the absence of mandatory edge endpoints within the
continuous segment, two vertices within the segment that may be covered by the same
weight can only be paired adjacent to each other; It is also impossible for a weight to
cover two vertices in different consecutive segments, because at least the vertices
covered by the forced edge are separated between the two consecutive segments, and a
face does not contain two non adjacent vertices across the middle vertex. Therefore, a
continuous segment of length r requires at least ceil (r/2) weights. Each segment does
not intersect with each other, and the lower bound cov_Sup (P) obtained by adding the
required weights is ≥f+P ceil (r_j/2).
The upper bound is constructed as follows. Take weight w_i for each forced edge,
covering all P points and vertices at both ends of the edge, sharing f weights. For each
remaining continuous segment, pair the vertices pairwise starting from one end: if r is
even, take the normal direction of the positive edge connecting each pair of adjacent
vertices, and one weight covers both vertices simultaneously; If r is odd, the first r −1
vertices are covered by adjacent pairs, and the last vertex is given a strict positive
weight that is uniquely maximized at that vertex. The extreme support for the existence
of unique positive weights for vertices is explained as follows: v is a convex hull vertex
located on a positive boundary, and its normal cone has a non empty relative interior;
The strict normal direction of adjacent positive edges is located at the boundary of the
normal cone, and a sufficiently small disturbance is made from the boundary to the
interior of the normal cone to maintain two components as positive and make v the
unique maximization point. This way, each segment covers all vertices with ceil (r/2)
weights. All internal points on the positive edge have been covered by mandatory edge
weights, and there are no internal P points on non mandatory edges. Therefore, all
21
support points are covered, and the total number reaches the lower bound.
( ’3’ ) When the position is strictly convex, each positive edge has only two endpoints,
all m1=2, and there are no mandatory edges, f=0, The remaining segment only has the
entire path, r=s, Therefore, cov_Sup=ceil (s/2). If every positive edge is forced, then
f=s −1, all vertices are covered by the forced edge endpoints, and the remaining
segments are empty, cov_sup=s−1.
Theorem 6 immediately provides an algorithm for covering numbers that does not
depend on the number of convex hull layers: first, remove the dominated point, find the
right chain on the convex hull of the Pareto front, mark the number of P points on each
edge, mark the forced edge, remove its endpoints, and add the remaining continuous
segments by length and rounding up. The entire calculation only involves integer cross
product and sorting, and does not require floating-point weights.
5.3
No go boundary of unsupported points and any large unsupported
family
Theorem 7 (Incompleteness of Non Pareto Points and Arbitrary Families) states that P
⊂R 2 is a finite set.
( ’1’ ) If p ∈Par (P) \ Supp (P), then for any w ∈R_ {>0} 2, w · p<x_ {q ∈P} w ·
q. Therefore, there is no (finite or infinite) strict positive weight scalar family that
covers all Pareto points; According to the definition, cov (P)=∞.
( ’2’ ) Limited positive weight coverage exists only when Par (P)=Supp (P). If they are
equal, then cov (P)=cov_stup (P), whose value is given by Theorem 6.
( ’3’ ) For every integer k ≥1, there exists a finite set P_k ⊂R 2 such that Par (P_k)
=Supp (P_k) ∪N_k, where N_k contains exactly k unsupported Pareto points, and
Supp (P_k) contains only two endpoints cov_sup(P_k)=1. Therefore, the number of
non Pareto points can be arbitrarily large, regardless of the number of supported
coverage points.
[ Verified ]
The meaning of preservation: Non Pareto points are not maximized by any strict
positive weight, so any non empty positive weight family cannot override them;
Simultaneously characterizing the set of covered points of any positive weight family/
easily misinterpreted as thinking that as long as enough positive weights are allowed, all
Pareto points can be covered.
Prove (1) that if w>0 makes w · p ≥w · q true for all q ∈P, then p belongs to Supp
(P) by definition, which contradicts the hypothesis. Due to the fact that x_ {q ∈P} w
· q ≥w · p, it can only be strictly unequal. So p does not belong to any F_P (w), and
no positive weight family can cover p; finite and infinite families are the same.
( ’2’ ) If Par (P)=Supp (P), then according to the definition of Supp (P), each support
point p has a weight w_p that makes it the maximum value point; Taking these weights
results in limited coverage. On the contrary, if there is limited coverage, then each
Pareto point p belongs to a certain F_P (w), that is, p is taken as the maximum value
by some positive weight, so p ∈Supp (P); So Par (P) ⊆Supp (P) ⊆Par (P) is equal.
The minimum coverage number is determined by the fact that the coverage number of
Supp (P) is the same as that of all Pareto, therefore it is equal to cov_Sup (P).
( ’3’ ) Definition
P_k={(0,3k+1),(3k+1,0)}∪{(i,3k−2i): 1≤i≤k}.
Pre nuclear Pareto property. The two endpoints do not dominate each other; The first
coordinate of the internal point i=1,..., k strictly increases while the second coordinate
22
3k-2i strictly decreases and is at least k>0, so the internal points cannot be compared
pairwise; Comparison between the inner point and the left endpoint (0,3k+1): The first
coordinate of the inner point is larger while the second coordinate is smaller; Compared
to the right endpoint (3k+1,0), the first coordinate of the inner point is smaller while
the second coordinate is larger. Therefore, all k+2 points of P_k are Pareto points.
Re nuclear non supportive. Remember u=(0,3k+1), v=(3k+1,0). For the internal point
pui=(i, 3k −2i), let λ=i/(3k+1) ∈(0,1). Compare the second coordinate:
(1−λ)(3k+1)+λ·0=3k+1−i > 3k−2i,
Because the difference between the two is 1+i>0. That is to say, psui is located directly
below the line segment connecting u and v. For any w=(w_1, w_2) ∈R_ {>0} 2,
w·p_i = (1−λ)w·u+λ w·v −w_2(1+i) < max{w·u,w·v}.
Therefore, it is impossible for p ui to be taken as the maximum value by w, and i=1,...,
k are all non Pareto points. The two endpoints u and v are simultaneously taken as
their maximum values by w=(1,1) (because u and v are both on the line x+y=3k+1,
and all internal points satisfy x+y=3k −i<3k+1), therefore Supp (P_k)={u, v},
cov_stup (P_k)=1. This also provides the construction of any k.
The literal answer to Theorem 7 regarding the minimum number of positive weighted
linear scalars required is: if all Pareto frontiers are supported, the minimum number is
given by the path formula in Theorem 6; If there are non support points, it is not a
matter of "at least how many", but rather the absence of any positive weight coverage.
Removing non support points before discussing coverage brings us back to the issue of
support points, and the number of non support points removed does not affect the
number of supported coverage points.
5.4
Examples and Machine Readings
Example 1 (Three point unsupported) takes P={(0,4), (1,1), (4,0)}. All three points are
Pareto points, but (1,1) is strictly located below the line segment (0,4) - (4,0): the line
segment has y=3 at x=1, while (1,1) has y=1. For any w>0, w · (1,1) is strictly less
than the larger of the two endpoints, therefore (1,1) is not supported. Supp (P) is two
endpoints, cov_sup(P)=1, cov(P)=∞.
Example 2 (four point strictly convex chain) takes P={(0,4), (1,2), (2,1), (4,0)}. All
four points are on the positive boundary, with three positive edges (0,4) - (1,2) - (2,1) -
(4,0), each containing only two endpoints and no mandatory edges, s=4. Theorem 6
states that cov_Sup (P)=ceil (4/2)=2: The weights can cover four vertices by taking
the normal direction of the previous edge (0,4) - (1,2) and the normal direction of the
next edge (2,1) - (4,0). If you press’ one weight per edge ’, you will get 3, which is not
the minimum.
Example 3 (mandatory edge with internal points) takes P={(0,8), (1,7), (2,6), (3,4), (4,
1)}. The adjacent slopes are -1, -2, -3, strictly decreasing, so all five points are on the
upper right convex boundary. The first three points (0,8), (1,7), and (2,6) are collinear
at x+y=8, where (1,7) is the relative inner point of the edge (0,8) - (2,6), so this edge is
forced; The positive edges are (0,8) - (2,6), (2,6) - (3,4), (3,4) - (4,1), and the convex
hull has four vertices ((1,7) is not a vertex). f=1, After removing the two endpoints of
the forced edge, the remaining continuous segment is {(3,4), (4,1)}, with a length of 2,
so cov_stup=1+ceil (2/2)=2. One weight takes the mandatory edge normal (1,1) to
cover the first three points, while the other weight takes the positive normal (3,1) of
edges (3,4) - (4,1) to cover the last two points.
In terms of machine inspection, Section 7 report: Among all 65535 non empty subsets
23
of 4 × 4 integer grid points, the total number of Pareto points is 96929, the total
number of supported points is 96353, and exactly 576 subsets contain non supported
Pareto points (each such subset contains exactly one non supported point, with a
difference of 576); The two-way algorithm matches the set of support points and the
number of support coverage for each subset item by item, and the sum of the total
coverage is 66879. Due to the fact that the maximum inverse chain of 4 × 4 grid points
only has 4 collinear points on the inverse diagonal, it is impossible to generate a strictly
convex chain with four non collinear support vertices. Therefore, a strictly convex six
point chain C6={(0,15), (1,14), (2,12), (3,9), (4,5), (5,0)} is taken separately, and all 63
non empty subsets are enumerated. The two algorithms are consistent, and the
coverage of the six points in the entire chain is 3=ceil (6/2). For the family P_k with
k=1,..., 8, check the Pareto point count, support point count, and support coverage
count one by one, and the failure count is 0.
5.5
No go is not supported in high-dimensional situations
The two-dimensional covering formula depends on the edge structure of the plane
convex hull, but the negative conclusion that "Pareto points cannot be strictly covered
by positive weights" does not depend on dimensionality. By writing this conclusion
separately, it is clear which part is dimension independent and which part only holds
true in two dimensions.
Proposition 5.2 (high-dimensional does not support no go). Let d ≥2, P be a finite
subset of R ^ d, and p ∈P be a Pareto point. If there is no w ∈R_ {>0} ^ d that
maximizes w · x to P, then for any non empty scalar family W ⊂R_ {>0} ^ d, p does
not belong to any support set of w ∈W. Specifically, take
P_{k,d} = {(0,3k+1,0,. . . ,0), (3k+1,0,0,. . . ,0)} ∪{(i,3k−2i,0,. . . ,0): 1≤i≤k},
Then there are exactly k unsupported Pareto points in P_ {k, d}, and their support
coverage is still 1.
[ Verified ]
The meaning of preservation: Pareto points in high dimensions that are not strictly
maximized by any positive weight cannot be covered by any non empty positive weight
scalar family/easily misinterpreted as: treating the two-dimensional path formula as a
covering theorem that can be directly moved to high dimensions.
prove. The first assertion is a direct rewriting of the support set definition: if p belongs
to a support set of w ∈W, there exists w ∈W such that w · p=x_ {x ∈P} w · x,
which contradicts the hypothesis. Construct the certificate. The last d-2 coordinates of
all points are 0, so when any w ∈R_ {>0} ^ d is inner product with these points, the
last d-2 components only contribute a constant of 0, which is completely determined by
the first two components (w_1, w_2).
The endpoints are A=(0,3k+1,0,..., 0), B=(3k+1,0,0,..., 0), and the inliers are Q_i=(i,
3k −2i, 0,..., 0). If w_1>2w_2, then for each 1 ≤i ≤k, the difference between the
inner product of B and Q_i is
w·B −w·Q_i = (3k+1)w_1 −i w_1 −(3k−2i)w_2 = (3k+1−i)w_1 −(3k−2i)w_2.
From w_1>2w_2, (3k+1 −i) w_1>2 (3k+1 −i) w_2, therefore the above equation is
greater than [2 (3k+1 −i) −(3k −2i)] w_2=(3k+2) w_2>0. So B is strictly superior
to every interior point. If w_1<2w_2, calculate the difference between the inner
product of A and Q_i using the same formula:
w·A −w·Q_i = (3k+1)w_2 −i w_1 −(3k−2i)w_2 = (2i+1)w_2 −i w_1 = w_2 +
i(2w_2−w_1) >0.
24
So A is strictly superior to every interior point. If w_1=2w_2, then w · A=w · B=
(3k+1) w_2, and w · Q_i=i · 2w_2+(3k −2i) w_2=3k w_2<(3k+1) w_2, so the two
endpoints are maximized in parallel and all inliers are strictly smaller. Combining the
three scenarios, any w ∈R_ {>0} ^ d cannot support any Q_i.
Further prove that all k interior points are Pareto points. Their first two coordinates
strictly increase and decrease with the increase of i, so for any i<j with Q_i, the first
coordinate is less than Q_j and the second coordinate is greater than Q_j, and the two
cannot be compared; Endpoint A and B cannot dominate the interior point either,
because the first coordinate 0 of A is less than i, and the second coordinate 0 of B is less
than 3k-2i. So all k Q_i are Pareto points and not supported. Finally, take w=(1,1, ϵ,
..., ϵ), where ϵ>0 is arbitrary, then the inner product of A and B is 3k+1, and the inner
product of each inner point Q_i is 3k −i<3k+1. Therefore, this single weight supports
both endpoints simultaneously, with a coverage of 1. Certificate completed.
5.6
Algorithm for Determining the Number of Two Dimensional Coverage
The proof of Theorem 6 can be organized into a decision algorithm that only uses
sorting, integer cross product, and interval counting. The input is a finite set of points
P ⊂R 2, and the output is cov_Sup (P) or "no finite coverage". Each step of the
algorithm corresponds to an assertion of Theorem 6 or Theorem 7.
The first step is to remove the dominated point. Sort P in ascending order of the first
coordinate and descending order of the second coordinate, scan from right to left, and
only retain points where the second coordinate is strictly greater than the maximum
value already seen on the right; Only retain the point with the largest second
coordinate for the same first coordinate. The result obtained in this way is Par (P).
This step requires O (n log n) comparisons and O (n) integer comparisons, where n=| P
|. If Par (P) is empty, the input is an empty set; If | Par (P) |=1, directly return the
coverage number 1.
Step two, find the positive boundary path. Arrange Par (P) in ascending order from the
first coordinate as p1,..., p0N, and its second coordinate strictly decreases accordingly.
Perform a monotonic chain scan on the sequence: add pui sequentially, and if the last
three points do not form a strict right turn (the cross product sign does not satisfy
convexity), pop up the middle point; The remaining points are the upper right
boundary vertices v1,..., vws of the convex hull. Since Par (P) is already ordered
according to the first coordinate, this step is linear and only determined by integer cross
product, without the need for trigonometric functions or floating-point division.
Step three, count the P points on each edge and mark the forced edge. For adjacent
vertices v_i and vv {i+1}, the edge vectors are (dx, dy), where dx>0 and dy<0. All P
points that satisfy dx · (y −y_i) −dy · (x −x_i)=0 and x falls between the two
endpoints are on the positive edge. Scan Par (P) in ascending order of x-coordinate,
and only look at the point where each edge intersects its x-interval; The intervals do not
overlap with each other, totaling O (N) integer operations. Let m_i be the number of
points (including both endpoints) that fall on edge e_i; If m_i ≥3, label e_i as a
mandatory edge, otherwise label it as a non mandatory edge.
Step four, calculate the path formula. Mark the endpoints of all forced edges on the
path vv_1-... - vws as covered; After removing these vertices, the path is broken into
several continuous segments with lengths of r1,..., r_t (ignoring empty segments of
length 0). Return
f + Σ_{j=1}^t ceil(r_j/2),
25
Where f is the mandatory number of edges. After obtaining the positive boundary path,
if it is found that Par (P)̸ = Supp (P), that is, there are non supported Pareto points,
then according to Theorem 7, return "no finite coverage" and do not proceed to the
fourth step; If only the support coverage number is asked, skip this judgment and
directly perform the fourth step on the support points.
The correctness of the algorithm is guaranteed by Theorem 6 and Theorem 7: the
second step yields a positive boundary path; The value of m1 ≥3 in the third step is
exactly equivalent to the presence of a relatively internal P point on the edge e2; The
fourth step of deleting endpoints, segmenting, and pairing is exactly the counting unit
in the lower bound proof. The total time is O (n log n) (dominated by sorting), and the
additional space is O (n). All weights can be written as integer pairs in the normal
direction of the edges. The single weight required for the vertices at the end of odd
segments can be obtained by the positive combination of rational coefficients in the
normal direction of adjacent edges, so numerical optimization is not required.
Taking the five point set {(0,8), (1,7), (2,6), (3,4), (4,1)} in Example 3 as an example:
the first step is to preserve all five points; The convex hull vertices of the second step
are (0,8), (2,6), (3,4), (4,1), and (1,7) located on the first edge; Step three: The first
edge contains 3 points and is marked as a mandatory edge, while the other two edges
each contain 2 points; The fourth step is to remove (0,8) and (2,6), and the remaining
segments are (3,4) - (4,1), length 2, returning 1+ceil (2/2)=2, consistent with the
formula in Theorem 6 and the explicit weights in Example 3. For the strict convex six
point chain C_6, in the second step, all six points are retained. In the third step, each
edge only contains two endpoints. In the fourth step, there are no mandatory edges.
The entire path length is 6, and ceil (6/2)=3 is returned, which is consistent with the
machine check reading chain_full_comver=3.
6
Simultaneous reachability of the upper bound of Kendall
distance in the 6th order
This section deals with the fourth account. The Kendall distance of any three linear
orders satisfies an upper bound using only unordered logarithms; This section proves
that the upper bound can be simultaneously obtained by three linear orders for every m
≥2, and all three pairs of distances are equal.
6.1
Upper bound and exact objective
Lemma 6.1 (Upper bound on sum of three order distances) Let X have m elements, and
L_1, L_2, and L_3 are the three linear orders on X. then
d_12+d_13+d_23≤2C(m,2),
Thus, min {d_12, d_13, d_23} ≤floor (2C (m, 2)/3).
[ Verified ]
The meaning of saving: The sum of Kendall distances between two pairs of three linear
orders should not exceed 2 · C (m, 2), and the contribution of each pair of elements is
non negative/easily misread as: treating the distances of the three orders as independent
of each other and ignoring the constraints of shared identical unordered pairs.
Prove a fixed unordered pair {x, y}. Three linear orders each take one direction in x<y
and y<x, resulting in a direction string of length 3. If all three directions are the same,
26
then the pair contributes 0 in the three distances; If they are not all the same, then it
must be 2:1, which means that two of the three distances are counted as 1 each, and the
total contribution is 2. In any case, the contribution of an unordered pair to d_12+
d_13+d_23 is at most 2. There are a total of C (m, 2) disordered pairs, so the sum
does not exceed 2C (m, 2). The smallest of the three distances does not exceed the
average, and since it is an integer, it does not exceed floor (2C (m, 2)/3).
The following proves that this upper bound is not loose: for every m ≥2, there are
three linear orders that make all three distances equal to L_m=floor (2C (m, 2)/3).
Since the three distances are equal, this is equivalent to arranging the three directional
strings of each unordered pair into a "non-homogeneous" 2:1 type (leaving exactly one
homogeneous pair when 2C (m, 2) is not divided by 3), and making the three minority
directions appear the same or as close as possible.
6.2
Three block construction according to Model 3
Theorem 8 (Three Order Isometric Construction) For every integer m ≥2, there exist
three linear orders L_1, L_2, and L_3 on X
d_12=d_13=d_23=floor(2C(m,2)/3).
[ Verified ]
The meaning of saving: For every m ≥2, there are three linear orders that make the
Kendall distances between two pairs equal and reach the equidistant value of floor (2C
(m, 2)/3). This can be easily misinterpreted as thinking that the equidistant values of
three orders are only possible when m is a multiple of 3, or considering rounding loss as
a construction failure.
Prove dividing X into three ordered blocks X, Y, Z, with block sizes selected based on
the remaining classes of m. The block order of the three global linear orders is fixed in a
cyclic form:
L_1: X<Y<Z, L_2: Y<Z<X, L_3: Z<X<Y.
That is to say, in inter block comparison, taking any pair of elements between two
different blocks, the three global directions are always 2:1: first look at the order of the
two blocks in L_1, and L_2 and L_3 will move one of the blocks to the other side.
Specifically, for the X-Y pair, L_1 and L_3 are in the same direction, while L_2 is in
the opposite direction; For the Y-Z pair, L_1 and L_2 are in the same direction, while
L_3 is in the opposite direction; For Z-X pairs, L_2 and L_3 are in the same direction,
while L_1 is in the opposite direction. Therefore, each pair of elements between blocks
does not have the same third order. Within the block, independently specify a local
arrangement of three orders.
Let C (n, 2)=n (n-1)/2 be the unordered logarithm of n elements within a block. Use
three local permutations: id for increasing block number, rev for decreasing number.
Table 4 below presents the local types of each block under three residual classes; The
triplets in parentheses represent the arrangement of the block within (L_1, L_2, L_3)
in sequence.
Table 4: Block Sizes and Local Types in the Three-Order Isometric Construction
Form of m
(|X|, |Y |, |Z|)
Local type of X
Local type of Y
Local type of Z
3n
(n, n, n)
(id, rev, id)
(id, id, rev)
(rev, id, id)
3n + 1
(n + 1, n, n)
(id, id, rev)
(id, rev, id)
(rev, id, id)
3n + 2 (n ≥2)
(n + 1, n + 1, n)
(id, id, rev)
(rev, id, id)
(id, pn, id)
27
In Table 4, pun is an arrangement of n blocks: starting from completely reverse order
(n-1, n-2,..., 0), swap the first two entries. There are C (n, 2) complete inversions;
Exchanging two adjacent entries exactly reduces one reverse order, so p-n has C (n, 2)
-1 reverse order and is in the same direction as the increasing permutation id on an
adjacent pair. When n=2, p2=(0,1).
Calculate the inter block contribution first. If two blocks are of sizes a and b
respectively, then ab unordered cross block pairs will be generated between the two
blocks, falling on two pairs of distances corresponding to a specific minority direction.
Record the three pairs of distances as (d_12, d_13, d_23).
( ’1’ ) M=3n. All three blocks have a size of n. Based on the 2:1 distribution mentioned
above, 2n 2 is obtained for each distance between blocks: d_12 obtains n 2+n 2 from
X-Y and Z-X, d_13 obtains n 2+n 2 from Y-Z and Z-X, and d_23 obtains n 2+n 2 from
X-Y and Y-Z. Intra block contribution: The type of X (id, rev, id) contributes C (n, 2)
on d_12 and d_23 respectively, and contributes 0 on d_13; The Y type (id, id, rev)
contributes C (n, 2) on d_13 and d_23 respectively; The type of Z (rev, id, id)
contributes C (n, 2) on d_12 and d_13 respectively. So the intra block contribution for
each distance is 2C (n, 2). The total distance is
2n2+2C(n,2)=2n2+n(n−1)=3n2−n.
And C (3n, 2)=3n (3n-1)/2, so 2C (3n, 2)/3=n (3n-1)=3n 2 - n. All three pairs of
distances are equal to this value without rounding loss.
( ’2’ ) M=3n+1. The size of the three blocks is | X |=n+1, | Y |=| Z |=n. The
contribution between blocks is calculated according to the formula: d_12. From X-Y
and Z-X, (n+1) n+n (n+1)=2n 2+2n; D_13 obtains n 2+n (n+1)=2n 2+n from Y-Z
and Z-X; D_23 obtains (n+1) n+n 2=2n 2+n from X-Y and Y-Z. Intra block
contribution: The type of X (id, id, rev) contributes C (n+1,2) on d_13 and d_23
respectively; The Y type (id, rev, id) contributes C (n, 2) on d_12 and d_23
respectively; The types of Z (rev, id, id) contribute C (n, 2) on d_12 and d_13
respectively. Therefore, the total distance of the three pairs is
d_12=2n2+2n+C(n,2)+C(n,2)=2n2+2n+n(n−1)=3n2+n,
d_13=d_23=2n2+n+C(n+1,2)+C(n,2)=2n2+n+n2=3n2+n.
And C (3n+1,2)=(3n+1) (3n)/2, 2C (3n+1,2)/3=n (3n+1)=3n 2+n, still without
rounding loss. When n=1, m=4, and the size of the three blocks is (2,1,1), the above
calculation gives distances of all 4, which is consistent with the exhaustive reading.
( ’3’ ) M=3n+2, n ≥2. The three sizes are | X |=| Y |=n+1, | Z |=n. Inter block
contribution: d_12 obtains (n+1) 2+n (n+1)=(n+1) (2n+1)=2n 2+3n+1 from X-Y
and Z-X; D_13 obtains n (n+1)+n (n+1)=2n 2+2n from Y-Z and Z-X; D_23 obtains
(n+1) 2+n (n+1)=2n 2+3n+1 from X-Y and Y-Z. Contribution within the block: The
type of X (id, id, rev) is given to d_13, d_23, and each C (n+1,2); The type of Y (rev,
id, id) is given to c (n+1,2) for d_12 and d_13 respectively; Z type (id, p-n, id): L_1
and L_3 have the same direction within the block, and d_13 contributes 0; There is a
C (n, 2) -1 inverse order between p-n and id, so d_12 and d_23 each contribute C (n,
2) -1. Therefore
d_12=d_23=2n2+3n+1+C(n+1,2)+C(n,2)−1=2n2+3n+n(n+1)−1=3n2+3n,
d_13=2n2+2n+2C(n+1,2)=2n2+2n+n(n+1)=3n2+3n.
And C (3n+2,2)=(3n+2) (3n+1)/2, directly expanded to 2C (3n+2,2)/3=(9n 2+9n+2)
/3=3n 2+3n+2/3, so floor (2C (3n+2,2)/3)=3n 2+3n, all three pairs of distances reach
the integer value below.
Finally, handle two small situations. When m=2, C (2,2)=1 and L_2=0; If three
28
identical linear orders (0,1) are taken and all three distances are 0, the conclusion holds.
When m=5 (i.e. n=1 in m=3n+2), an explicit triplet is given:
L_1=(0,1,2,3,4), L_2=(0,4,3,2,1), L_3=(1,4,3,0,2).
Direct calculation: The distance between L_1 and L_2 is the inverse number 6 of the
arrangement (0,4,3,2,1); The distance between L_1 and L_3 is the inverse number 6 of
the arrangement (1,4,3,0,2); Replace each element of L_3 with its position in L_2 to
obtain (4,1,2,0,3), whose inverse ordinal is also 6. C(5,2)=10, floor(20/3)=6, So all
three distances are equal to 6. In summary, every m ≥2 has three linear orders that
make all three pairs of distances equal to floor (2C (m, 2)/3) at the same time. The
theorem is proven.
From the perspective of composite structure, the cross block comparison in construction
automatically contributes to the inter block part with "three pairs of equal distances";
All remaining differences are concentrated within the block, and the contributions
within the block are aligned using the three local types in Table 4. The reason why m=
5 with n=1 needs to be listed separately is that in the 3n+2 mode, the p-n of the Z
block requires at least two elements to be ’reversed by one’; Explicit triplets can be
directly checked.
Table 5: First Readings of the Three-Order Isometric Construction
m
C(m, 2)
⌊2C(m, 2)/3⌋
Constructed
(d12, d13, d23)
3
3
2
(2, 2, 2)
4
6
4
(4, 4, 4)
5
10
6
(6, 6, 6)
6
15
10
(10, 10, 10)
7
21
14
(14, 14, 14)
8
28
18
(18, 18, 18)
9
36
24
(24, 24, 24)
10
45
30
(30, 30, 30)
11
55
36
(36, 36, 36)
12
66
44
(44, 44, 44)
In terms of machine inspection, Section 7 report: Construct three sequences for each of
the 28 cases with m=3,..., 30 according to Table 4. Use reverse order counting and
counting two different paths in each direction to verify. The number of failures for the
three pairs with equal distances is 0, and the number of failures exceeding the upper
bound is 0. The summaries of all 28 triplets for both pairs are consistent; Exhausting
all (m!) 3 ordered triplets for m=3,4, the number of triplets that satisfy the minimum
distance to reach the lower bound are 12 and 240, respectively. The maximum
minimum distance obtained from the exhaustive search is 2 and 4, respectively. The
explicit triplet with m=5 has been directly validated as part of the construction.
6.3
Explicit test examples for height m
The construction of Theorem 8 divides the remainder of m by 3 into blocks. For the
convenience of item by item verification, the explicit triplets of m=6, 7, 8, and 9 are
listed below, with elements numbered from 1 to m. Each triplet (X, Y, Z) satisfies d (X,
Y)=d (X, Z)=d (Y, Z)=floor (2C (m, 2)/3).
29
When m=6, take X=(1,2,3,4,6,5), Y=(3,4,5,6,2,1), and Z=(5,6,1,2,4,3). The three
Kendall distances are all 10, and floor (2C (6,2)/3)=floor (30/3)=10.
When m=7, take X=(1,2,3,4,5,7,6), Y=(5,4,6,7,1,2,3), Z=(6,7,3,2,1,4,5). Three pairs of
distances are all 14, and floor (2C (7,2)/3)=floor (42/3)=14.
When m=8, take X=(1,2,3,6,5,4,7,8), Y=(4,5,6,7,8,1,2,3), Z=(7,8,3,2,1,4,5,6). Three
pairs of distances are all 18, and floor (2C (8,2)/3)=floor (56/3)=18.
When m=9, take X=(1,2,3,4,5,6,9,8,7), Y=(4,5,6,7,8,9,3,2,1), Z=(7,8,9,1,2,3,6,5,4).
Three pairs of distances are all 24, and floor (2C (9,2)/3)=floor (72/3)=24.
These four examples cover four scenarios of m ≡0, 1, 2, 0, where m=6,9 corresponds to
three blocks, m=7 corresponds to three blocks plus a single point, and m=8 corresponds
to three blocks plus one two blocks. The reverse order of the number of items shows
that the cyclic order between blocks contributes to the main term of distance, while the
intra block arrangement is only responsible for leveling the distance of the three items
to the same integer. The case of m=8 particularly illustrates that when 2C (m, 2)
cannot be divided by 3, the three distances can only take the lower integer at the same
time, and cannot take the upper integer at the same time; This is an integer constraint
that must be satisfied for the pairwise distance of three linear orders.
6.4
Three distance counting cones and sources of rounding loss
The upper bound of Lemma 6.1 only applies to ’each unordered pair contributes 0 or 2’.
Counting the three minority directions separately can obtain finer constraints and
explain why there must be an identical pair left when the remainder of m divided by 3
is 2.
Proposition 6.2 (Three Distance Counting Cone). Let L_1, L_2, and L_3 be three
linear orders on the m-element set, denoted as d_12, d_13, and d_23 are three pairs of
Kendall distances. Then there exist non negative integers a, b, c, such that
d_12=a+b, d_13=a+c, d_23=b+c, a+b+c≤C(m,2),
Among them, a is the number of binary pairs in the minority direction L1, b is the
number of binary pairs in the minority direction L2, and c is the number of binary pairs
in the minority direction L3. Equivalently,
a=(d_12+d_13−d_23)/2, b=(d_12+d_23−d_13)/2, c=(d_13+d_23−d_12)/2.
[ Verified ]
The meaning of saving: The three Kendall distances of three linear orders can be
written as a linear combination of non negative integers a, b, and c, which characterizes
the counting cone where the distance triplet is located. This can be easily
misinterpreted as: treating all integer points of the counting cone as triples that can be
implemented by the order.
prove. Fix an unordered pair {x, y}, with three linear orders giving each direction on it.
If all three directions are the same, it does not contribute any distance; If they are not
identical, then the three binary directions must be two identical and one different, and
there is exactly one linear order in the minority direction. Counting in the minority
directions of L_1, L_2, and L_3, we obtain a, b, and c. When the minority direction is
L1, the pair has opposite directions on L1 and L2, L1 and L3, but the same direction on
L2 and L3. Therefore, the contribution to (d_12, d_13, d_23) is (1,1,0); The other two
scenarios contribute respectively to (1,0,1) and (0,1,1). Adding all unordered pairs
yields d_12=a+b, d_13=a+c, and d_23=b+c. The number of identical pairs is C (m,
2) - (a+b+c) ≥0, therefore a+b+c ≤C (m, 2). The equivalent three equations can be
obtained by subtracting the first three equations simultaneously. Certificate completed.
30
Corollary 6.1 (the exact logarithmic number obtained from equidistant to the nearest
integer). If three linear orders satisfy d_12=d_13=d_23=q, then 3q must be even, and
the number of identical unordered pairs is equal to C (m, 2) -3q/2. When q=floor (2C
(m, 2)/3):
( ’1’ ) When m=3n or m=3n+1, C(m,2)−3q/2=0, Each disordered pair splits in a 2:1
ratio, and there are no identical pairs;
( ’2’ ) When m=3n+2, C(m,2)−3q/2=1, There is an unordered pair with the same
direction in all three orders, while the rest split in a 2:1 ratio.
[ Verified ]
The meaning of saving: When the three orders are equidistant from each other as q, 3q
must be even, and the number of identical unordered pairs is C (m, 2) -3q/2. It is easy
to misunderstand as ignoring the parity constraint of q or mistakenly calculating
identical logarithms as C (m, 2) -3q.
prove. According to Proposition 6.2, d_12+d_13+d_23=3q=2 (a+b+c) is an even
number; The exact logarithm is C −(a+b+c)=C −3q/2. Substituting q=floor (2C/3),
calculate three residual classes directly: when m=3n, C=3n (3n-1)/2, q=3n 2 - n, 3q/2
is equal to C; When m=3n+1, C=3n (3n+1)/2 and q=3n 2+n remain equal; When m=
3n+2, C=(3n+2) (3n+1)/2, q=3n 2+3n, and C −3q/2=1. Certificate completed.
This inference provides an independent check for the construction of Theorem 8: in the
constructions of m=3n and m=3n+1, the three pairs of distances at each step are equal
and the sum is 2C (m, 2), so there cannot be any identical pairs; When m=3n+2, the
total distance is 2 less than 2C (m, 2), which corresponds to an identical pair. Taking
the explicit triplet with m=5 as an example, C(5,2)=10, q=6, The identical logarithm is
10 −9=1; Readers can find the only pair of elements in the three orders that have
exactly the same direction, while the remaining nine pairs are all two directions to one
direction. When m=8, C=28, q=18, and the same logarithm is also 1; When m=7, C=
21, q=14, and the identical logarithm is 0. In the machine inspection, three pairs of
readings with equal distances and equal to the lower integer were obtained, thus
simultaneously verifying these three identical counting branches.
7
Dual channel machine inspection and reading
This section reports on the machine inspection scheme, inputs, outputs, logs, and
judgments used in sections 3 to 6. According to the principle of machine inspection
before the main text, all values are generated by scripts that do not share key code
between the two algorithms, and are locked before being written into the main text;
Each reading in the main text can be referred to item by item in the corresponding log.
It should be emphasized that all of the following readings are [measurements], evidence
on a finite input field, not general theorems; The general conclusion has been supported
by the aforementioned proof.
7.1
Machine inspection arrangement and judgment caliber
Both scripts are written using the Python standard library and do not rely on
third-party numerical libraries. The main path verify_main-py uses: closure system
enumeration and standard background subset join closure, state compression dynamic
programming, closed decision under ordered ideal subset, explicit linear order
31
construction of rectangular standard examples, convex hull and path coverage formula,
and inverse ordinal calculation according to the block construction in Table 4. The
independent path verifiy_independent. py is used to determine whether the joint of all
elements in the join irreducible element of the same closure system is equal to itself, and
to perform attribute closed set enumeration, exhaustive permutation, hierarchical
generation function according to B ’, another set of explicit implementation
construction, dynamic programming of subsets covered by R 2 linear feasibility intervals
and candidate surface sets, and counting direction by direction. The two paths are only
consistent in the input domain definition and do not use the same core judgment code.
The judgment caliber is divided into three layers. The first layer is the item by item
comparison of formulas and enumerations: the 16 sets of parameters for linear extension
are calculated separately by dynamic programming and exhaustive permutation, and
then compared with the formula of Theorem 3; The 16 sets of parameters for the ideal
sequence are calculated separately by subset enumeration and hierarchical generation
functions, and then compared with all coefficients in Theorem 4. The second layer is
construction verification: the 16 sets of parameters of the order dimension are checked
to see if the explicit linear order intersection is exactly equal to the target partial order
and the quantity is equal to min (r, s); Check whether all three orders are arranged,
whether the three pairs of distances are equal, and whether they do not exceed the
upper bound for the 28 parameters of the three order distance. The third layer is to
compare the support point set and minimum coverage number item by item between
65535 non empty subsets of 4 × 4 grid points and 63 non empty subsets of a strictly
convex six point chain, and compare the SHA-256 digests output from both channels.
7.2
Input Fields and Main Readings
Table 6 summarizes the locked readings. Only when the "failure number" in the table is
0, it is recorded as passed; ’Two way consistency’ is obtained by comparing the JSON
values of each item with the summary in the merge script.
32
Table 6: Main Readings of the Dual-Channel Machine Inspection (All Measured)
Item
Input domain or scale
Main-path / independent-path reading
Verdict
Closure systems and
standard contexts
2550 elements, sizes 1–4
Concept-count mismatches: 0 / 0
Pass; digest
consistent
Closure-system
distribution
n = 1, 2, 3, 4
2, 7, 61, 2480 / same
Agree
Lower bound for small
contexts
682 contexts, 1–3 objects
and attributes
Lower-bound violations: 0 / 0
Pass
Linear extensions
1 ≤r, s ≤4 (16 pairs)
Formula mismatches: 0 / enumeration:
0
Pass
Order-ideal polynomials
1 ≤r, s ≤4 (16 pairs)
Coefficient mismatches: 0 / 0
Pass
Order-dimension
realization
2 ≤r, s ≤5 (16 pairs)
Intersection failures: 0 / 0
Pass
4 × 4 grid-point subsets
65 535 nonempty subsets
Support-point mismatches: 0 / 0
Digest consistent
Total Pareto points
Same domain
96 929 / 96 929
Agree
Total support points
Same domain
96 353 / 96 353
Agree
Subsets with non-support
points
Same domain
576 / 576
Agree
Sum of support-coverage
numbers
Same domain
66 879 / 66 879
Agree
Strictly convex six-point
chain subsets
63 nonempty subsets
Full-chain coverage: 3 / 3
Digest consistent
Non-support family Pk
k = 1, . . . , 8, 8 cases
Failures: 0 / 0
Pass
Three-order isometric
construction
m = 3, . . . , 30, 28 cases
Distance inequalities: 0; crossings: 0 /
same
Digest consistent
Small-scale brute force
m = 3, 4
Counts 12, 240 / same
Pass
Final comparison
All comparison keys
Differing keys: 0 / —
All keys agree
Several readings that need to be explained are as follows. Firstly, closure systems
correspond one-to-one with finite lattices: a Moore family (including the complete set
and closed to any intersection) on an n-ary set gives a closure operator, and the closure
gives a finite lattice; Conversely, the closure system of finite lattices can be encoded in
this way. The number of labeled Moore families with no more than 4 elements is 2, 7,
61, and 2480, totaling 2550. The main and independent paths use different irreducible
element judgments (the former covers the number, while the latter compares the join of
all elements) to obtain the same standard background concept number.
Secondly, the lower bound of the small background enumeration takes all nine
combinations of 1, 2, and 3 for the number of objects and attributes, with a relationship
number of 2 ^ {gm}, totaling 682 backgrounds. Calculate the concept lattice for each
background, count the join irreducible elements and meet irreducible elements, and
check that | J | ≤| G | and | M | ≤| M |. This step can only verify the direction of the
lower bound and cannot replace general proof.
Thirdly, in the 65535 non empty subsets of 4 × 4 grid points, there are a total of 96929
Pareto points and 96353 support points, with a difference of 576. By checking each
subset, it was found that there were exactly 576 subsets containing non supported
Pareto points, each containing exactly one non supported Pareto point; All Pareto
points in the remaining subsets are supported. The sets of support points and coverage
numbers for each subset are exactly the same, and the output summaries are 77e4c826...
13a3 (see Appendix B for the complete 64 bit hexadecimal values). The anti diagonal of
the 4 × 4 grid points is the largest anti chain and the four points are collinear, so this
grid cannot generate strict convex chains of four non collinear support vertices; To test
the ceil (s/2) branch of Theorem 6, we take a strictly convex six point chain C6, where
all 63 non empty subsets have two identical paths. The minimum coverage of the six
vertices in the chain is 3, which is exactly equal to ceil (6/2).
Fourthly, the reading table 7 for non supporting family P_k shows that k ranges from 1
33
to 8, Pareto points range from 3 to 10, support points remain constant at 2, and
support coverage remains constant at 1. This directly corresponds to Theorem 7 (3).
Table 7: Readings of the Family Pk (k = 1, . . . , 8)
k
Pareto points
Support points
Support coverage
1
3
2
1
2
4
2
1
3
5
2
1
4
6
2
1
5
7
2
1
6
8
2
1
7
9
2
1
8
10
2
1
7.3
Linear Expansion and Sequential Ideal Reading Table
Table 8 lists the linear extensions of Theorem 3 and the total number of ordered ideals
of Theorem 4, I2 {r, s} (1), when 1 ≤r and s ≤4. The complete values (including
coefficient wise polynomials) of these 16 sets of parameters from both sources are
consistent, with a difference of 0. The values in Table 8 can also be manually calculated
and verified using formulas, for example, e (P_ {2,3})=2! ·3! ·(1+1/3)=16, I2 {2,3} (1)
=4+8+2 −1=13.
Table 8: Values of e(Pr,s) and Ir,s(1) for 1 ≤r, s ≤4
(r, s)
e(Pr,s)
Ir,s(1)
(1, 1)
2
4
(1, 2)
3
6
(1, 3)
8
10
(1, 4)
30
18
(2, 1)
3
6
(2, 2)
6
9
(2, 3)
16
13
(2, 4)
60
21
(3, 1)
8
10
(3, 2)
16
13
(3, 3)
48
18
(3, 4)
180
26
(4, 1)
30
18
(4, 2)
60
21
(4, 3)
180
26
(4, 4)
720
35
7.4
Reproduce Commands, Files, and Abstracts
The running environment is Python 3.13.16, the platform is Windows 11-11.0.2630
0-SP0, and the lock time is 2026-12-24 10:06:07. The files and abstracts in the working
directory are as follows:
34
(1) Verify main. py, SHA-256 is 3036df687b03f4cb0df5fa424b88fb1bf3ae4a33e457895d
dfb040db90fc14df;
(2) Verifiy_independent. py, SHA-256 is 75e06ae245e0fcc241916859c615d03d0331ae21f9
28976ee066289235b910a0;
(3) Readings/main.json and readings/indiependion.json are the two original outputs,
readings/merged. json is the merged result, readings/readings. csv is the reading table,
and run-log.txt is the lock log;
(4) The merge script combine_settings. py only reads two copies of JSON, compares all
the keys listed in COMPARE_KEYS, and writes all_compare_ok. The final output is:
all_compare_ok=true, mismatches=[], ext_values_ok=true, family_details_ok=true.
The command to reproduce the experiment is to run three commands in sequence in the
working directory: python verify_comain. py; python verify_independent.py; python
combine_readings.py. The script has no random seeds or external file dependencies,
and repeated runs should yield the same reading; If the Python version of the operating
environment changes, it only affects the platform fields and does not affect the integer
operation results.
7.5
Applicable boundary of 7.5 readings
The input field of machine detection is limited: lattice enumeration only reaches 4
elements, linear extension and order ideals only reach r+s ≤8, order dimension only
reaches r, s ≤5, Pareto grid only reaches 4 × 4 lattice points and a 6-point convex
chain, third-order construction only reaches m ≤30, and exhaustive search only reaches
m=4. They support the consistency of formulas on a small scale, the correctness of
explicit construction, and the indistinguishability between two implementations, and
cannot be extrapolated as’ all parameters have been validated ’. Especially for the full
subset inspection of 4 × 4 grid points, although the quantity is large (65535), its
geometric shape is limited and cannot test strict convex chains with s ≥4; The latter is
supplemented by the 63 subsets of C6. The validity of all general conclusions comes
from the proofs in sections 3 to 6, not from these readings.
8
Conclusion 8: Debt Status and Remaining Boundary
8.1
Closed Four Accounts
This article summarizes the four unresolved issues in the multi order bookkeeping series
as follows.
Firstly, the minimum form background problem of finite lattices has an exact answer:
the minimum number of objects is | J (L) |, the minimum number of attributes is | M
(L) |, both lower bounds can be reached simultaneously, and the background that
reaches the double lower bounds is unique in the sense of isomorphism (Theorem 1,
Theorem 2). This transforms the "minimum background" from an existence question
into two invariants that can be directly read from the lattice itself, and eliminates the
doubt that "object optimality and attribute optimality are mutually constrained".
Secondly, the counting problem of rectangular standard examples has a closed form
answer: the linear extension is r! S! (1+1/max(r,s)), Two type decomposition provides
the complete structure; The ideal rank polynomial is (1+t) ^ r+t ^ r ((1+t) ^ s+p −
1); The order dimension is min (r, s) (r, s ≥2) (Theorem 3-5). As a special case of r=
35
s=n, the standard example S n yields e (S n)=n! (n+1)(n−1)! And provide the pairwise
mutually exclusive structure and exact probability 1/[n (n+1)] for diagonal reversal
events.
Thirdly, the positive weight coverage problem of non convex Pareto frontiers is divided
into two parts: when covering all Pareto points literally, as long as there are non
support points, there is no solution, even for infinite positive weight families; When
limited to the support point, the minimum coverage number is precisely given by the
number of forced edges on the positive boundary path of the convex hull and the
remaining continuous segment length, and the number of non support points can be
arbitrarily large without changing the support coverage number (Theorem 6, Theorem
7). This also clarifies the speculation that "the number of convex hull layers/
unsupported points determines the number of covers": the true ones that enter the
formula are the collinear interior points (forced edges) and vertex paths on the positive
boundary, and unsupported points only determine whether there is a solution or not.
Fourthly, there is an explicit construction answer to the simultaneous reachability
problem of the Kendall distance upper bound for three orders: for every m ≥2, the
three pairs of distances for three linear orders can all be equal to floor (2C (m, 2)/3)
(Theorem 8). Construct blocks according to the m-mode 3, automatically balance the
three minority directions in the cyclic order between blocks, and align the deviations
within the local shapes of the blocks; M=5 gives a separate explicit triplet. This result
strengthens the "minimum distance upper bound reachable" to "three pairs of distances
simultaneously equidistant reachable".
8.2
Contribution tags and evidence location
Table 9 lists the contributions and labels of this article by number. Proved corresponds
to theorems with complete proofs; Measured corresponds to the limited input readings
in Section 7; Proposed corresponds to the unresolved boundaries listed in Section 8.3.
All Proven entries have textual evidence and do not rely on measurement readings; All
measured entries do not enter the theorem statement.
Table 9: Contribution List and Labels
Number
Content
Tag
Position
Theorem 1
Exact lower bounds on the numbers of objects and attributes of a minimal
formal context for a finite lattice, and their simultaneous attainability
Proved
Section 3.2
Theorem 2
Isomorphism and uniqueness of the minimal context attaining both lower
bounds
Proved
Section 3.3
Theorem 3
Two-type decomposition and exact count of linear extensions of Pr,s
Proved
Section 4.1
Corollary 3.1
Linear-extension count and diagonal-reversal probability for Sn
Proved
Section 4.1
Theorem 4
Order-ideal rank polynomial of Pr,s
Proved
Section 4.2
Theorem 5
Order dimension min(r, s) of Pr,s for r, s ≥2
Proved
Section 4.3
Theorem 6
Path formula for positive-weight support coverage in R2
Proved
Section 5.2
Theorem 7
Non-coverability of non-support Pareto points and arbitrarily large families
Proved
Section 5.3
Theorem 8
Simultaneous attainment of the Kendall-distance upper bound for three
orders
Proved
Section 6.2
Dual-channel
machine
inspection
2550 finite lattices, 682 small contexts, 16 counting cases, 16 order-dimension
cases, 65 535+63 point-set subsets, 8 non-support families, 28 three-order
constructions
Measured
Section 7
Remaining
boundary
High-dimensional Pareto coverage, one-sided minimal contexts,
combinatorial counting in other series
Proposed
Section 8.3
Table 9 only lists eight main theorems and main corollaries; Proposition 3.3 in Section
3.6, Proposition 4.1 in Section 4.5, Proposition 5.2 in Section 5.5, Proposition 6.2 in
36
Section 6.4, and Corollary 6.1 are auxiliary conclusions surrounding the main theorem,
which have been proven in the main text and will not be repeated in the main
contribution line.
8.3
Unresolved Boundaries
This article closes four specific accounts, but does not claim to solve all the problems of
the multi order bookkeeping series. The following boundaries remain open and will not
be counted as proven contributions in this article.
( ’1’ ) Pareto coverage beyond R 2. The path formula of Theorem 6 depends on the fact
that the faces of a planar convex polygon have only vertices and edges. At R 3 and
above, the positive weight surface can be a high-dimensional surface, and the structure
of a set of points covered by a weight and the minimum set covered is more complex;
The non supported no go of Proposition 5.2 still holds (non supported points are not
the maximum points under any strict positive weight), but the minimum coverage of
supported points does not have the path closure shown in this paper. This is the
program.
( ’2’ ) Balancing the minimum form background on one side. Theorems 1 and 2 provide
the unique object that minimizes both sides simultaneously; If we only compress the
number of objects to | J (L) | and allow a larger number of attributes, or vice versa, is
there a family of parameterizable minimal backgrounds? Can they be characterized by
local relationships (such as adding redundant attributes without changing object
concepts) with the standard background? This article does not address all minimal
families under unilateral constraints. This is the program.
( ’3’ ) Other combinations count boundaries. The general proportion of the majority of
loops with three or more alternatives, the exact relationship between the minimum
number of edge deletions and the minimum number of deletion points required for a
graph without loops, and the Dedekind MacNeille completeness cardinality upper
bound for infinite partial order belong to other open directions in the same series; They
are not included in the four accounts in this article, and the machine inspection
readings in this article do not cover them. Including them in the proven list of this
article would exceed the evidence, so we will maintain the ’Guidelines’.
( ’4’ ) Higher order standard examples and closure system counts. This article only
deals with two rectangular standard examples P_ {r, s} with a height of 2; Multilayer
standard examples, weighted form backgrounds, and counts of linear extensions on
general finite lattices have not entered the theorem. The 2550 closure system
enumerations in this article only reach 4 elements and cannot be extrapolated to
general classifications. These directions are suitable for subsequent advancement in
units of single theorems, all of which are labeled as [guidelines].
8.4
Relationship with available literature
The definitions of lattice theory and formal concept analysis used in this article can be
found in Birkhoff [1], Ganter Wille [2], Davey Priestley [3], Gr ä tzer [4]; The generation
of standard background and irreducible elements is the fundamental content of formal
concept analysis. In this paper, two lower bounds are added on top of it, including the
isomorphic uniqueness of the dual lower bound background. The basic theories of
standard examples and order dimensions can be found in Dushnik Miller [5] and Trotter
[6]; This article supplements the linear extension exact counting of P_ {r, s}, the order
37
dimension of ordered ideal rank polynomials and rectangles. The relationship between
Pareto support points and convex hull surfaces is a standard fact of multi-objective
optimization and polyhedral theory, as described in Ehrgott [10] and Ziegler [11]; This
article provides the path formula for the minimum coverage of two-dimensional support
points and the explicit construction of any large family of non support points. Kendall
distance and combination boundary are shown in [7-9]; This article presents an explicit
block construction with three equidistant sequences. The above comparison is only
made between the available entries and the theorem in this article, and assertions that
have not been consulted in the literature are not written as facts.
8.5
Conclusion
The closure of the four accounts follows a common pattern: first, the objects are
divided into several classes based on a finite invariant, and then the generation
functions or coverage contributions of each class are aligned. The irreducible elements
of finite lattices separate the object side from the attribute side; The B ’classification of
rectangular standard examples simultaneously calculates linear extensions and ordinal
ideals; The Pareto positive edge path covers the support points into interval pairs;
Three sequence partitioning automatically balances three minority directions between
blocks. This pattern does not rely on assumptions of computational difficulty or
unproven specialized theorems, so each conclusion can be reviewed line by line.
At the same time, the boundary must be clarified: this article does not prove any mean
case or high-dimensional extension, does not solve all open problems of the series, and
does not treat finite enumeration as a general theorem. The four closed accounts are
recorded as Proven in Table 9; The direction that has not been closed is kept as
Proposed in section 8.3. For readers, the most reusable part is not a specific numerical
value, but four independently verifiable structural arguments: the double lower bound
uniqueness of the standard background, the mandatory order of the two type
decomposition, the mandatory edge counting of the positive edge path, and the
equidistant arrangement of the modular blocks.
The complex calculation, reading ledger, and hash of this article are concentrated in
Appendix E: Table E.1, where each row corresponds to a numbered statement above.
Table E.2 provides the first twelve digits of SHA256 for the two files. Any assertion that
has not been included in the table is not within the scope of recalculation and is not
based on the recalculation result.
Ledger and consistency verification
The ledger is arranged in the order of appearance: first the chapters in the main text,
and then the numbered statements in the appendix; Labels only take three values:
certified, measured, and guideline. The number of rows in Table 13 is equal to the
number of numbered theorems, propositions, lemmas, inferences, systems, observations,
rules, and readings in the main text and appendix; Any situation where the ledger is
present but the main text is missing, or where the main text is present but the ledger is
missing, is considered a defect.
Ledger of Numbered Statements
Number. Statement; tag; The section where it is located; caliber
Lemma 3.1. Lemma 3.1 (Irreducible Element Generative Lattice) Let L be a finite
lattice. For any x ∈L, x=∨{j ∈J (L): j ≤x}, x=∧{m ∈M (L): x ≤m}, where the
empty join is defined as 0 and the empty meet is defined as 1.; [ Verified ]; Two
38
generating lemmas; The meaning of saving: Each finite element can be represented by
the sum of all join irreducible elements under it, and the empty union corresponds to
the base element/which is easily misunderstood as: treating this representation as any
linear combination independent of the lattice structure.
Lemma 3.2. Lemma 3.2 (Generative nature of object and attribute concepts) Let K=
(G, M, I) be the formal background and B (K) be its concept lattice. ( ’1’ ) Any
concept (A, B) is equal to the join of {γ (g): g ∈A}; When the empty set A=∅(∅, M)
is the smallest element of B (K). ( ’2’ ) A meeting where any concept (A, B) is equal to
{µ (m): m ∈B}; When the empty set B=∅(G, ∅) is the largest element.; [ Verified ];
Two generating lemmas; The meaning of preservation: The object concept is the fixed
point of the object side closure operator γ, and the attribute concept is duality given by
the attribute closure/easily misinterpreted as: treating any subset of objects as object
concepts.
Theorem 1. Theorem 1 (exact size of minimum form background for finite lattices)
Let L be a finite lattice, K=(G, M, I) be any form background, and B (K) ∼= L. Then |
G | ≥| J (L) |, | M | ≥| M (L) |. And the concept lattice with standard background
K1=(J (L), M (L), ≤) is isomorphic to L. Therefore, the minimum number of objects
required to represent L is exactly | J (L) |, the minimum number of attributes is exactly
| M (L) |, and the two minimum values can be achieved simultaneously in the same
formal background.; [ Verified ]; Minimum number of objects and minimum number of
attributes; The meaning of saving: It indicates that the formal background of finite
lattice L requires at least | J (L) | objects and | M (L) | attributes, and both lower
bounds can be reached simultaneously/easily misread as: mixing the lower bounds of
the number of objects and attributes into the same condition, or thinking that writing
multiple repeated rows and columns can break through the lower bounds.
Theorem 2. Theorem 2 (Isomorphism and uniqueness of minimal backgrounds) Let L
be a finite lattice, K=(G, M, I) is the formal background representing L, and | G |=| J
(L) |, | M |=| M (L) |. Then K is isomorphic to the standard background KL: there
exists an object set bijective α: G →J (L) and an attribute set bijective β: M →M (L)
, such that for all g ∈G, m ∈M, (g, m) ∈I ⇔α (g) ≤β (m). Therefore, the minimal
form background that reaches the double lower bound is unique in the sense of
isomorphism.; [ Verified ]; Achieving background uniqueness with double lower bounds;
The meaning of saving: When the number of objects and attributes is equal to | J (L) |
and | M (L) |, respectively, the background is uniquely determined by the lattice
element x_m=∨{j ∈J (L): j ≤m} in the bijective sense/easily misread as: reading the
isomorphic and unique background as a fixed matrix row by row and column by
column, or ignoring label permutation.
Proposition 3.3. Proposition 3.3 (Dual lattice of transposed background). Let L be a
finite lattice, KL be the standard background, and KL ^ T be its transpose. Then B
(KL ^ T) is isomorphic to the dual lattice L ^ op of L. Specifically, KL ^ T generally
does not represent the minimum background of L, but rather the standard background
of L ^ op.; [ Verified ]; Transposition background, dual lattice, and a check example;
The meaning of saving: transpose the standard background to represent the dual lattice
L ^ op, rather than the minimal representation of the original lattice L/easily
misinterpreted as: treating the transposed background as the standard background
representing L.
Theorem 3. Theorem 3 (Linear Extended Count of Rectangular Standard Example):
Let r, s ≥1, p=min (r, s), M=max (r, s). The total number of linear extensions of P_
39
{r, s} is e (P_ {r, s})=r! s!(1+1/M)=r! s!+p(r−1)! (s−1)!. More precisely, all linear
extensions are divided into two types that do not intersect with each other: (I) all A
elements are ranked before all B elements, counting r! S!; (II) There exists a unique j ∈
{1,..., p}, which gives the linear extension a forced form (any arrangement of A \ {a_j})
, bej, a_j, (any arrangement of B \ {c_j}), counting p (r −1)! (s−1)!. ; [ Verified ];
Two type decomposition of linear extension; The meaning of saving: The linear
extension of the rectangular standard example P_ {r, s} is r! S! (1+1/M), Among
them, M=max (r, s), and given by the two type decomposition/easily misread as: read
the linear extension of the inverse chain P_ {r, s} as r! S! Missing mixed contributions.
Inference 3.1. Inference 3.1 (Count and diagonal reversal probability of standard
examples) takes r=s=n. Then e (S2n)=n! n!(1+1/n)=n! (n+1)(n−1)!. In the uniform
random linear extension of S n: (1) the probability of type I is n/(n+1), and the
probability of type II is 1/(n+1); ( ’2’ ) For a fixed k ∈{1,..., n}, the event "c_k ranks
before a_k" corresponds precisely to the parameter j=k in type II, with a probability of
1/[n (n+1)]; ( ’3’ ) These n diagonal reversal events are mutually exclusive, and their
union is type II; Under Type II conditions, the inverted diagonal pairs of indicators are
uniformly distributed on {1,..., n}.; [ Verified ]; Two type decomposition of linear
extension; The meaning of saving: The linear extension of the square standard example
P_ {n, n} is n! (n+1) (n-1)! And the probability of type I is n/(n+1), the probability
of type II is 1/(n+1), and the fixed diagonal reversal probability is 1/[n (n+1)]. It is
easy to misunderstand that diagonal reversal is regarded as a symmetry shared by all
extensions, or that the two types of probabilities are complementary to each other and
then separated into a third type.
Inference 3.2. Inference 3.2 (Probability of Random Arrangement in Extended Set):
If the (r+s) elements of A ∪B are uniformly randomly arranged, the probability of the
linear extension of this arrangement to P_ {r, s} is e (P_ {r, s})/(r+s)! =(1+1/M)/C
(r+s, r), where C (r+s, r) is the binomial coefficient. When r=s=n, the probability is
(n+1)/[n · C (2n, n)]. Prove by simply placing r! S! /(r+s)! =Substitute 1/C (r+s, r)
into Theorem 3. Two small examples can be directly verified with the formula. P_ {1,
1} is a binary anti chain, linearly extended to 2! =2. Formula gives 1! ·1! ·(1+1)=2.
The constraints of P_ {2,2}=S2 are a1<b2 and a2<b1. There are a total of 24
arrangements of the four elements, and 6 of them satisfy both constraints. The formula
gives 2! ·2! ·(1+1/2)=6; Among them, there are 4 types I and 2 types II. P_ {3,3}=S3
gives 6 · 6 · (4/3)=48, of which 36 are Type I and 12 are Type II.; [ Verified ]; Two type
decomposition of linear extension; The meaning of saving: The probability of a random
permutation being a linear extension of P_ {r, s} is equal to e (P_ {r, s})/(r+s)! That
is, (1+1/M)/C (r+s, r)/is easily misinterpreted as: treating this probability as 1/C (r+
s, r) and ignoring the additional terms of type II.
Theorem 4. Theorem 4 (Order Ideal Rank Polynomials of Rectangular Standard
Example): Let r, s ≥1, p=min (r, s). The generation function of the ordered ideal of
P_ {r, s}, graded by size, is I2 {r, s} (t)=P _ {I is the ordered ideal} t ^ {| I |}=(1+t)
^ r+t ^ r ((1+t) ^ s+p −1). At t=1, obtain the total number of ordered ideals (also
equal to the total number of reverse chains) I2 {r, s} (1)=2 ^ r+2 ^ s+p −1.; [ Verified
]; Ordered ideal rank polynomial; The meaning of saving: The order ideal rank
polynomial of the rectangular standard example is (1+t) ^ r+t ^ r ((1+t) ^ s+p −1),
which gives the total number of reverse chains at t=1/easily misread as: treating the
order ideal count as a simple product of the two endpoints of the chain, omitting the
mixing term.
40
Theorem 5. Theorem 5 (Order Dimension of Rectangular Standard Example): Let r
and s be greater than or equal to 2. Then dim (P_ {r, s})=min (r, s).; [ Verified ]; The
order dimension of rectangular standard examples; The meaning of saving: When r and
s are greater than or equal to 2, the order dimension of the rectangular standard case is
given by the explicit formulas of min (r, s) and max (r, s), and the corresponding lower
bound of the dimension is taken/easily misunderstood as: equating the order dimension
with the maximum anti chain width, or assuming that the two-dimensional standard
case is always a two-dimensional partial order.
Proposition 4.1. Proposition 4.1 (The first two moments of a random order ideal).
Let I be uniformly selected among all ordered ideals of P_ {r, s}, denoted as N=I2 {r,
s} (1)=2 ^ r+2 ^ s+p −1, p=min (r, s). then E|I| = [r2^{r−1} + r(2^s+p−1) +
s2^{s−1}] / N, E[|I|(|I|−1)] = [r(r−1)2^{r−2} + r(r−1)(2^s+p−1) + 2rs2^{s−1} +
s(s−1)2^{s−2}] / N. ; [ Verified ]; The size mean and variance of random order ideal;
The meaning of preservation: The mean and variance of a uniform random order ideal
are explicitly given by N=2 ^ r+2 ^ s+p −1 and the symmetric decomposition of the
standard case, which can be easily misunderstood as treating the order ideal as an
independently selected subset and calculating the variance according to a binomial
distribution.
Lemma 5.1. Lemma 5.1 (Positive Weight Support and Positive Normal Plane) Let P
⊂R 2 be a finite set, p∈P. If and only if there exists a surface F of the convex hull conv
(P), p ∈Supp (P) is such that p ∈F and the outer normal cone of F contains a strictly
positive vector w ∈R_ {>0} 2. Equivalently, p is located on an edge (or endpoint of
that edge) whose outer normal is strictly positive.; [ Verified ]; Convex hull
characterization of support points; The meaning of saving: Positive weight support
points are precisely those points on the convex hull that contain strict positive normal
vectors in the outer normal cone. It is easy to misunderstand that Pareto points are
directly equivalent to positive weight support points, ignoring that non convex front
points can only be supported by non negative weights.
Theorem 6. Theorem 6 (Path formula for two-dimensional positive weight support
coverage): Let P ⊂R 2 be a finite set and Par (P) be a Pareto point set. ( ’1’ ) If | Par
(P) |=1, then Supp (P)=Par (P), cov_stup (P)=1. ( ’2’ ) If | Par (P) | ≥2, let the
positive edges be e1,..., e2 {s −1}, and the vertices be v1,..., vvs, m1=| P ∩e2 |,
forcing the edge set F={i: m ≥3}, f=| F |. Remove all the endpoints of the forced
edges from the path v1- v2-... - vws, and the remaining vertices form several continuous
segments with lengths of r1,..., r_t (ignoring empty segments). Then Supp (P)=∪_
{i=1} ^ {s −1} (P ∩e_i), cov_stup (P)=f+P _ {j=1} ^ t ceil (r_j/2). ( ’3’ )
Specifically, if all Pareto points are in strictly convex positions and are supported (i.e., s
vertices, each positive edge containing only two endpoints), then cov_stup (P)=ceil (s/
2); If all positive edges contain internal P points (all mandatory), then cov_stup (P)=s
−1.; [ Verified ]; Minimum coverage of support points; The meaning of saving: The
positive weight support coverage of a two-dimensional finite point set is equal to the
minimum number of segments that support points on its Pareto chain grouped by
continuous paths, and an explicit path formula is given/easily misunderstood as:
reading the coverage number as the number of support points itself, ignoring the same
positive weight can maximize multiple collinear points simultaneously.
Theorem 7. Theorem 7 (Incompleteness of Non Pareto Points and Arbitrary Families)
states that P ⊂R 2 is a finite set. ( ’1’ ) If p ∈Par (P) \ Supp (P), then for any w ∈
R_ {>0} 2, w · p<x_ {q ∈P} w · q. Therefore, there is no (finite or infinite) strict
41
positive weight scalar family that covers all Pareto points; According to the definition,
cov (P)=∞. ( ’2’ ) Limited positive weight coverage exists only when Par (P)=Supp
(P). If they are equal, then cov (P)=cov_stup (P), whose value is given by Theorem 6.
( ’3’ ) For every integer k ≥1, there exists a finite set P_k ⊂R 2 such that Par (P_k)
=Supp (P_k) ∪N_k, where N_k contains exactly k unsupported Pareto points, and
Supp (P_k) contains only two endpoints cov_sup(P_k)=1. Therefore, the number of
non Pareto points can be arbitrarily large, regardless of the number of supported
coverage points.; [ Verified ]; No go boundary of unsupported points and any large
unsupported family; The meaning of preservation: Non Pareto points are not
maximized by any strict positive weight, so any non empty positive weight family
cannot override them; Simultaneously characterizing the set of covered points of any
positive weight family/easily misinterpreted as thinking that as long as enough positive
weights are allowed, all Pareto points can be covered.
Proposition 5.2. Proposition 5.2 (high-dimensional does not support no go). Let d ≥
2, P be a finite subset of R ^ d, and p ∈P be a Pareto point. If there is no w ∈R_
{>0} ^ d that maximizes w · x to P, then for any non empty scalar family W ⊂R_
{>0} ^ d, p does not belong to any support set of w ∈W. Specifically, take P_{k,d} =
{(0,3k+1,0,. . . ,0), (3k+1,0,0,. . . ,0)} ∪{(i,3k−2i,0,. . . ,0): 1≤i≤k}, Then there are
exactly k unsupported Pareto points in P_ {k, d}, and their support coverage is still 1.;
[ Verified ]; No go is not supported in high-dimensional situations; The meaning of
preservation: Pareto points in high dimensions that are not strictly maximized by any
positive weight cannot be covered by any non empty positive weight scalar family/easily
misinterpreted as: treating the two-dimensional path formula as a covering theorem
that can be directly moved to high dimensions.
Lemma 6.1. Lemma 6.1 (Upper bound on sum of three order distances) Let X have m
elements, and L_1, L_2, and L_3 are the three linear orders on X. Then d_12+
d_13+d_23 ≤2C (m, 2), thus min {d_12, d_13, d_23} ≤floor (2C (m, 2)/3).; [
Verified ]; Upper bound and precise objective; The meaning of saving: The sum of
Kendall distances between two pairs of three linear orders should not exceed 2 · C (m,
2), and the contribution of each pair of elements is non negative/easily misread as:
treating the distances of the three orders as independent of each other and ignoring the
constraints of shared identical unordered pairs.
Theorem 8. Theorem 8 (Three Order Isometric Construction) For every integer m ≥
2, there exist three linear orders L_1, L_2, and L_3 on X, such that d_12=d_13=
d_23=floor (2C (m, 2)/3).; [ Verified ]; Construct according to the three blocks of
Model 3; The meaning of saving: For every m ≥2, there are three linear orders that
make the Kendall distances between two pairs equal and reach the equidistant value of
floor (2C (m, 2)/3). This can be easily misinterpreted as thinking that the equidistant
values of three orders are only possible when m is a multiple of 3, or considering
rounding loss as a construction failure.
Proposition 6.2. Proposition 6.2 (Three Distance Counting Cone). Let L_1, L_2,
and L_3 be three linear orders on the m-element set, denoted as d_12, d_13, and
d_23 are three pairs of Kendall distances. Then there exist non negative integers a, b,
c, such that d_12=a+b, d_13=a+c, d_23=b+c, a+b+c ≤C (m, 2), where a is the
number of binary pairs in the minority direction L1, b is the number of binary pairs in
the minority direction L2, and c is the number of binary pairs in the minority direction
L3. Equivalently, a=(d_12+d_13 −d_23)/2, b=(d_12+d_23 −d_13)/2, c=(d_13+
d_23 −d_12)/2.; [ Verified ]; The Three Distance Counting Cone and the Source of
42
Rounding Loss; The meaning of saving: The three Kendall distances of three linear
orders can be written as a linear combination of non negative integers a, b, and c, which
characterizes the counting cone where the distance triplet is located. This can be easily
misinterpreted as: treating all integer points of the counting cone as triples that can be
implemented by the order.
Inference 6.1. Corollary 6.1 (the exact logarithmic number obtained from equidistant
to the nearest integer). If three linear orders satisfy d_12=d_13=d_23=q, then 3q
must be even, and the number of identical unordered pairs is equal to C (m, 2) -3q/2.
When q=floor (2C (m, 2)/3): (1) when m=3n or m=3n+1, C(m,2)−3q/2=0, Each
disordered pair splits in a 2:1 ratio, and there are no identical pairs; ( ’2’ ) When m=
3n+2, C(m,2)−3q/2=1, There is an unordered pair with the same direction in all three
orders, while the rest split in a 2:1 ratio.; [ Verified ]; The Three Distance Counting
Cone and the Source of Rounding Loss; The meaning of saving: When the three orders
are equidistant from each other as q, 3q must be even, and the number of identical
unordered pairs is C (m, 2) -3q/2. It is easy to misunderstand as ignoring the parity
constraint of q or mistakenly calculating identical logarithms as C (m, 2) -3q.
Table 10: Consistency Check
Check item
Verification method
Pass criterion
Result
Unified
terminology
Full-text search for proper names
of this article
Each proper name is assigned a meaning only at its
first definition or in the symbol index of the appendix
Pass
Complete labels
Extract the trailing label of every
numbered statement
Each statement carries exactly one family label
Pass
Complete
qualification line
Compare each statement with
the qualification line following it
Every statement is followed by a line giving what is
preserved and what is easily misread
Pass
Ledger coverage
Compare the number of
main-text statements with the
number of rows in the ledger
The two numbers are equal
Pass
Citation
reachability
Extract references to numbered
items from the main text
Every reference has a corresponding item
Pass
Forbidden
expressions
Search for theorem-like
statements without labels
Zero hits
Pass
Table 11: Proof Blocks and Logical Rows
Proof block
Logical rows
Review conclusion
Lemma 3.1 (irreducible elements generate the lattice)
12
Pass; consistent with statement and ledger
Lemma 3.2 (generativity of concepts)
13
Pass; consistent with statement and ledger
Theorem 1 (exact size of a minimal formal context)
40
Pass; consistent with statement and ledger
Theorem 2 (isomorphism and uniqueness)
10
Pass; consistent with statement and ledger
Proposition 3.3 (dual lattice of a transposed context)
10
Pass; consistent with statement and ledger
Theorem 3 (linear-extension count)
17
Pass; consistent with statement and ledger
Corollary 3.1 (count and reversal probability)
7
Pass; consistent with statement and ledger
Corollary 3.2 (probability for a random permutation)
3
Pass; consistent with statement and ledger
Theorem 4 (order-ideal rank polynomials)
25
Pass; consistent with statement and ledger
Theorem 5 (order dimension of rectangular examples)
51
Pass; consistent with statement and ledger
Proposition 4.1 (two moments of random order ideal)
7
Pass; consistent with statement and ledger
Lemma 5.1 (positive support and positive normal faces)
15
Pass; consistent with statement and ledger
Theorem 6 (path formula for positive-weight coverage)
28
Pass; consistent with statement and ledger
Theorem 7 (non-coverability and large families)
28
Pass; consistent with statement and ledger
Proposition 5.2 (high-dimensional non-support no-go)
16
Pass; consistent with statement and ledger
Lemma 6.1 (upper bound for the sum of three distances)
9
Pass; consistent with statement and ledger
Theorem 8 (three-order isometric construction)
67
Pass; consistent with statement and ledger
Proposition 6.2 (counting cone of the three distances)
9
Pass; consistent with statement and ledger
Corollary 6.1 (identical pairs at the floor value)
5
Pass; consistent with statement and ledger
The ledger consists of 19 rows: each row corresponds to a numbered statement in the
43
main text. The six checks in Table 10 provide criteria, actual readings, and pass rates
for each item; Table 11 shows the number of logical lines and review conclusions for
each proof block in the main text. The complete hash of the accompanying copy can be
found in Appendix E, Table E.2.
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
[1] Birkhoff G. Lattice Theory[M]. 3rd ed. Providence: American Mathematical
Society, 1967.
[2] Ganter B, Wille R. Formal Concept Analysis: Mathematical Foundations[M].
Berlin: Springer, 1999. DOI: 10.1007/978-3-642-59830-2.
[3] Davey B A, Priestley H A. Introduction to Lattices and Order[M]. 2nd ed.
Cambridge: Cambridge University Press, 2002. DOI: 10.1017/CBO9780511809088.
[4] Grätzer G. General Lattice Theory[M]. 2nd ed. Basel: Birkhäuser, 1998. DOI:
10.1007/978-3-0348-7633-9.
[5] Dushnik B, Miller E W. Partially ordered sets[J]. American Journal of
Mathematics, 1941, 63(3): 600–610. DOI: 10.2307/2371374.
[6] Trotter W T. Combinatorics and Partially Ordered Sets: Dimension Theory[M].
Baltimore: Johns Hopkins University Press, 1992.
[7] Kendall M G. A new measure of rank correlation[J]. Biometrika, 1938, 30(1/2):
81–93. DOI: 10.1093/biomet/30.1-2.81.
[8] Erdős P, Szekeres G. A combinatorial problem in geometry[J]. Compositio
Mathematica, 1935, 2: 463–470.
[9] Condorcet M J A N de. Essai sur l’application de l’analyse à la probabilité des
décisions rendues à la pluralité des voix[M]. Paris: Imprimerie Royale, 1785.
44
[10] Ehrgott M. Multicriteria Optimization[M]. 2nd ed. Berlin: Springer, 2005. DOI:
10.1007/3-540-27659-9.
[11] Ziegler G M. Lectures on Polytopes[M]. New York: Springer, 1995. DOI: 10.1007/
978-1-4613-8431-1.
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
Appendix A. Explicit Construction List
A. Linear order implementation of 1 P_ {r, s} (r ≤s)
For k=1,..., r, let
L_k = A_{̸=k}, b_k, a_k, E_k, B_{̸=k},
Where A_ {̸= k} is any fixed arrangement of all a_i (i̸ = k); B {̸= k} is any fixed
arrangement of all b _ j (j ≤r, j̸ = k); E2 is the arrangement of additional elements x_
{r+1},..., x_s, with E1 in ascending order, E2 in descending order (if r ≥2), and E2 (k
≥3) in ascending order. If s=r, then E_k is empty. Section 4.3 has proven that the
intersection of these r linear orders is exactly P_ {r, s}. When r>s, first construct the
above s linear orders for P_ {s, r}, and then reverse each linear order to obtain the
implementation of P_ {r, s}.
A. Block pattern of equidistant construction with three sequences
Given m, take the block size (| X |, | Y |, | Z |) and local type according to Table 4; The
local type ID represents increasing numbers within the block, rev represents decreasing
numbers, and p-n represents swapping the first two entries in completely reverse order.
The global block order is L_1: X<Y<Z, L_2: Y<Z<X, L_3: Z<X<Y. M=5 uses
explicit triplets L_1=(0,1,2,3,4), L_2=(0,4,3,2,1), and L_3=(1,4,3,0,2). Use three
identical (0,1) values for m=2. Section 6.2 has provided distance calculations for all
remaining classes.
45
A. 3. Strictly convex six point chain with coordinates of C6
The strict convex six point chain used in Section 7 is C6={(0,15), (1,14), (2,12), (3,9),
(4,5), (5,0)}. The adjacent slopes are -1, -2, -3, -4, -5, strictly decreasing, so all six
points are on the upper right convex boundary; The Pareto transformation and convex
hull coverage of any subset are calculated by two scripts based on convex hull paths and
linear feasibility, respectively.
Appendix B. Machine Inspection Fields and Summary
The following list gives the key fields and final values for merging readings. The
complete JSON is located in the working directory of readings/combined.json, and the
original two outputs are located in readings/main.json and readings/indiependion.json.
Summary of Machine-Check Lock Fields
field. value
lattice_cases. 2550
lattice_families_by_n. n=1:2; n=2:7; n=3:61; n=4:2480
standard_context_fail. 0
context_cases. 682
context_lower_bound_fail. 0
ext_cases. 16
ext_formula_mismatch. 0
ideal_cases. 16
ideal_poly_mismatch. 0
dim_cases. 16
dim_intersection_fail. 0
pareto_cases. 65535
pareto_nonsupported_cases. 576
pareto_total_pareto_points. 96929
pareto_total_supported_points. 96353
pareto_cover_sum. 66879
pareto_digest. 77e4c826ed744d979c2b492111ef68088862743ebf91ffdf9ae4f0a9de7413a3
chain_cases. 63
chain_full_cover. 3
chain_digest. b980d34196b1484e0255a515421084fb6b42ab02b035e734c8450573865b
dfb6
family_cases. 8
family_fail. 0
distance_cases. 28
distance_equal_fail. 0
distance_bound_fail. 0
distance_digest. c39276939f5b7698dea7a6ea0eadf8a0bfb55333d706733aeb4bfb348fdf
462b
brute_m3_count. 12
brute_m4_count. 240
verify_main.py_sha256. 3036df687b03f4cb0df5fa424b88fb1bf3ae4a33e457895d
dfb040db90fc14df
46
verify_independent.py_sha256. 75e06ae245e0fcc241916859c615d03d31ae21f928
976eee0662892352b910a0
all_compare_ok. true
Operating environment: Python 3.13.16, Windows 11-11.0.26300-SP0; Lock time:
2026-12-24 10:06:07. The merge log is saved in run-log.txt, which includes three
commands, the pass status of all comparison keys, and a script summary. All values in
the above fields are [measurements] and cannot replace the proof in the text.
Appendix. Comparison of Theorem and Machine Inspection
Fields in Appendix C
The proof of the eight main theorems in the main text does not rely on machine checks,
but each theorem corresponds to a set of verifiable fields. Table 12 shows the
corresponding relationships: the structural theorem corresponds to the failure count of
"counterexample count is zero", the counting theorem corresponds to the mismatch
count of "formula mismatch is zero", and the three order construction corresponds to
the failure counts of "distance inequality is zero" and "upper bound out of bounds is
zero". By reading this table together with the locked fields in Appendix B, one can
directly determine which machine check covers which theorem, and which theorems do
not have dedicated machine check fields.
Table 12: Comparison between Theorems and Machine-Inspection Fields
Theorem
Machine-checked object
Main fields
Criterion
Theorem 1
All finite lattices, n ≤4
lattice_cases,
standard_context_fail
Standard context is isomorphic; failures 0
Theorem 2
Proof; standard context
checked
standard_context_fail
Uniqueness proved in Section 3.3
Theorem 3
16 pairs, r, s ≤4
ext_cases,
ext_formula_mismatch
Closed form, decomposition and enumeration
agree
Corollary 3.1
Standard examples,
r = s ≤4
ext_formula_mismatch
Count checked by the same parameters
Theorem 4
16 pairs, r, s ≤4
ideal_cases,
ideal_poly_mismatch
Subset enumeration matches the polynomial
Theorem 5
16 pairs, 2 ≤r, s ≤4
dim_cases,
dim_intersection_fail
Explicit intersection equals the order
Theorem 6
65 535 subsets of the
4 × 4 grid
pareto_cases,
pareto_cover_sum
Path formula matches set coverage
Theorem 7
8 families and 63
six-point chains
family_cases,
family_fail,
chain_full_cover
Counts match; chain coverage 3
Theorem 8
28 cases, m = 3, . . . , 30
distance_cases,
distance_equal_fail,
distance_bound_fail
Three distances equal the floor value
All counts
Summary of two paths
all_compare_ok, three
digests
Digests agree; all comparisons pass
This comparison table also marks the boundaries of machine inspection. The lattice
enumeration of Theorem 1 is limited to only 4 elements, the parameters of Theorems
3-5 are limited to only 4, the point sets of Theorems 6 and 7 are restricted to integer
lattice points and small families, and the construction of Theorem 8 is only kernel up to
m=29. Through these limited examples, the machine inspection only demonstrates that
the formula and algorithm have no bite errors on a small scale; The establishment of the
general situation is still borne by the proof in sections 3-6. On the other hand, each key
47
equation in the proof can find at least one small-scale instance in the table, which
makes it easier for errors such as "proving a wrong coefficient" to be exposed on two
independent paths.
Appendix D. Terminology and Symbol Index
This appendix summarizes the main terms and symbols of the entire text according to
the first chapter, making it easy to search for definitions and theorems one by one. The
"position" in the table refers to the chapter that provides the definition or main
statement; The temporary markings in the proof shall not be duplicated.
Table 13: Terminology and Symbol Index
Term or symbol
Meaning
Location
Finite lattice L
A finite partially ordered set in which any two elements have a
least upper bound and a greatest lower bound
Chapter 2
J(L), M(L)
Join-irreducible and meet-irreducible element sets
Definition 2.4
Standard context KL
Object set J(L), attribute set M(L), incidence relation j ≤m
Definition 2.4
Formal concept (A, B)
Object-attribute pair satisfying A′ = B and B′ = A
Definition 2.3
Transposed context KT
L
Object set M(L), attribute set J(L), relation m IT j iff j ≤m
Proposition 3.3
Rectangular standard example
Pr,s
Two-level partial order with A and B antichains; only the first p
pairs are exempt from ai < ci
Definition 2.5
Standard example Sn
Pn,n
Definition 2.5
Linear extensions e(P)
Total number of ways to extend P to a linear order
Definition 2.1
Order ideal and rank polynomial
Ir,s(t)
Downward-closed subset and its size-graded generating function
Definition 2.6
Order dimension dim(P)
Minimum number of linear orders whose intersection is P
Definition 2.2
Pareto point Par(P)
A point not dominated by another point in both coordinates
simultaneously
Definition 2.7
Positive-weight support Supp(P)
A point maximizing some strictly positive linear weight
Definition 2.7
Coverage numbers cov(P),
covsup(P)
Minimum number of weights covering all Pareto points or only
support points
Definition 2.8
Positive edge and forced edge
Edge of the right convex-hull boundary with strictly positive outer
normal; positive edge containing a relative-interior point of P
Section 5.1
Path formula
f + P
j⌈rj/2⌉, where f is the number of forced edges and rj the
length of a segment after deleting endpoints
Theorem 6
Non-support family Pk
Family with k non-support Pareto points and constant support
coverage 1
Theorem 7
Three-order Kendall distances
d12, d13, d23
Numbers of unordered pairs ordered in opposite directions by each
pair of linear orders
Definition 2.9
Counting cone (a, b, c)
Representation of three distances by counts of minority directions
Proposition 6.2
Identical pairs
Number of unordered pairs on which all three orders have the
same direction
Corollary 6.1
Dual-channel machine inspection
Item-by-item comparison of verify_main.py and
verify_independent.py
Chapter 7
Locked reading
Final measured value with digest keys in readings/combined.json
Appendix B
The "position" in the index can be found by chapter number in the main text. When
checking a certain value, first find the field according to Table 12, and then find the
theorem served by that field according to this table; When checking a definition, find
the first definition according to this table to avoid using different meanings for the same
symbol in different chapters. The notation throughout the text follows this convention:
subscripts r and s only represent the size of the two sides of the rectangular standard
case, subscripts i, j, and k represent the element index, and superscript d only
represents the dual lattice or dimension, not mixed as derivative superscripts; All
derivatives are written with an apostrophe in the upper right corner of the function
name, for example, I’_ {r, s} (1) and I ′′ _ {r, s} (1).
48
Appendix E. Complex Components, Readings, and Hashes
The three recalcitrable materials for this article are submitted along with the
manuscript: the recalculation script recheck-QRA-py, the reading ledger
readings-QRA.csv, and the reading theorem correspondence in Table E.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
number, and readings without a corresponding theorem will not be recorded.
Table E.1: Correspondence between Readings and Theorems
Reading
Values
Theorem
How to read
Linear-extension counts,
(r, s) = (1, 1), (1, 2),
(2, 2), (2, 3), (3, 3)
2, 3, 6, 16, 48
Theorem 3
Permutation count matches
r!s!(1 + 1/ max(r, s))
Order-ideal coefficients,
(2, 2), (2, 3), (3, 3)
(2, 2) : 1/2/3/2/1;
(2, 3) : 1/2/3/3/3/1;
(3, 3) : 1/3/3/4/3/3/1
Theorem 4
Subset count by size matches the formula
Three distances,
m = 3, . . . , 10
3 : 2/2/2; 4 : 4/4/4;
5 : 6/6/6; 6 : 10/10/10;
7 : 14/14/14; 8 : 18/18/18;
9 : 24/24/24; 10 : 30/30/30
Theorem 8
Mod-3 blocks: inversions give ⌊2C(m, 2)/3⌋
Table E.2: Hash of Complex Components
File
Content
SHA256 prefix
recheck-QRA.py
Recalculation script of this
article
e8f9c2d2328d
readings-QRA.csv
Reading ledger of this article
5c602a6040dd
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table E.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
49
