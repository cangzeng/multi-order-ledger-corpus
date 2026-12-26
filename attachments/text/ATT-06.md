Multi-Order Ledger F: One-Sided Minimal Contexts,
Three-Order Distance Domains, and
High-Dimensional Positive-Weight Covering
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 26, 2026
Abstract
This paper unifies the study of minimal representations in formal contexts,
three-order distance fields, three-voter majority probabilities, high-dimensional
positive-weight coverings, and conceptual number extremes within a single finite
combinatorial framework. When the object side is minimal, object labels are
forced to correspond to join-irreducible elements of the lattice, and the attribute
column is given by lattice elements xm; based on this, an exact count for one-sided
minimal representations is derived. For the ternary Kendall distance among three
linear orders, we provide a necessary and sufficient criterion involving the
triangular inequality, the even-sum condition, and a cone with integer parameters,
and point out that the triangular and even-sum conditions are not sufficient on
their own. For the three-voter scenario, we provide exact closed-form expressions
for the probability of a fixed candidate and the existence of a Condorcet winner.
In the high-dimensional section, we construct clustered spherical point sets and
prove that the number of positive-weight Pareto coverings can reach the sharp
bound of ceil(s/d). Finally, we provide a closed-form expression for the total
number of concepts in an n×m Boolean background, a characterization of the
equality for the maximum number of concepts 2^n, and a count of the family of
rectangular equalities.
Keywords: formal background; concept lattice; one-sided minimal representation;
Kendall distance; Condorcet winner; positive-weight scalar coverage; concept counting
1
Introduction
The correspondence between finite lattices and formal backgrounds is jointly established
by Birkhoff’s representation theorem and Ganter–Wille’s formal concept analysis: every
finite lattice can be represented as a concept lattice with a binary relation, and
conversely, every concept lattice of a formal background is an algebraic lattice. The
questions that truly contain structural information arise on the side of “how small the
representation can be made.” Given a finite lattice L, what are the minimum number of
objects and attributes required to represent it? When the number of objects is
1
minimized and the number of attributes is arbitrary, does every background have a
unified standard form? Given fixed object labels, how many such backgrounds exist?
When both the number of objects and the number of attributes are minimized, is the
background unique? These problems do not pertain to the representation theorem
itself, but rather to the rigidity and enumeration of representations; they require both
the join-irreducible and meet-irreducible element structures from lattice theory, as well
as the complete elimination of “redundant columns” from the representations.
The second set of problems arises from triple-order accounting. The Kendall distances
between any two of the three linear orders are not three independent integers: the
relative positions of each pair of elements across the three orders form a three-element
symbolic vector, and there are only four possible contributions to the distance
triplet—either all three distances are zero, or exactly two distances are each increased
by one. This yields three necessary conditions: the sum of the three distances is even;
the triangle inequality holds; and the total does not exceed twice the number of inverse
pairs. Whether these three conditions are sufficient determines whether a “triple-order
distance ledger” can be realized as three actual orders simply by satisfying the
triangular and parity constraints on paper. This problem can be solved by direct
enumeration when m is small, but providing a constructive proof for all values of m
requires addressing the gap between small-scale bases and inductive insertion.
The third set of problems concerns majority decision counting. For three voters and any
number of candidates n, can the probability that a fixed candidate becomes a
Condorcet winner be expressed as an exact closed-form formula depending only on n?
Can the 8/9 probability for four candidates be incorporated into a unified framework of
integrals and finite sums? Do the winners of all candidates form a mutually exclusive
structure such that the probability of “at least one winner” is exactly n times the
probability of the fixed candidate winning? Let the set of alternatives ranked above a
candidate by each voter be denoted as a random subset. The condition “the candidate
wins” is equivalent to three random subsets being pairwise disjoint; this combinatorial
event can be expressed as a Beta integral over the unit interval, which can then be
transformed into a polynomial integral and a finite sum over the unit cube.
The fourth set of problems concerns positive-weight scalar coverage in multi-objective
optimization. Given a finite set of points in Euclidean space, the number of
positive-weight scalar coverages is the number of positive-weight vectors such that each
point attains the maximum value of a positive-weight linear functional. In the
two-dimensional case, a clear result exists: s points on a strictly convex chain require
ceil(s/2) positive-weight vectors, because each positive-weight direction corresponds to a
supporting line, and a supporting line intersects at most two points in general position;
furthermore, a construction involving alternating odd and even points can achieve this
lower bound. In three dimensions and higher, a positive-weight direction corresponds to
a supporting plane, and a supporting plane intersects at most three points in general
position; if we count only this local case, the lower bound on the coverage number
should be ceil(s/3). However, whether “all points lie on a supporting plane
simultaneously” and “each supporting plane intersects exactly three points” can be
achieved simultaneously requires combining the structure of spherical circles with that
of polyhedral vertices. The construction presented in this paper places each cluster of
three points on the same-height paraboloid within the same horizontal circle.
Maximizing the positive-weight scalar is equivalent to minimizing the Euclidean
distance to a specific center. By then using the centers in general positions to rule out
2
cases where four points lie on a common circle or three points are collinear, the exact
coverage number is obtained.
The fifth set of problems concerns the counting of concepts in formal contexts. For all
Boolean matrices of a fixed size n×m, is there a closed-form expression for the total
number of concept associations? What is the maximum number of concepts that can be
achieved in an n×n context, which contexts reach this maximum, and how many
labeled contexts achieve the maximum? The first problem can be solved by counting in
blocks based on the dimensions of the concepts (A, B): A × B must consist entirely of
1s; in each row outside A, the entries on B cannot all be 1s; in each column outside B,
the entries on A cannot all be 1s; the remaining submatrices are unrestricted. Summing
over a and b yields the closed-form expression. The latter problem requires recognizing
that the set of closed objects is generated by the intersection of column-supported sets;
thus, the number of concepts is governed by the closure operation on the set of
column-supported sets. To achieve 2^n closed sets, every residual atom G ⊕{g} must
be a closed set, ensuring that each column contains exactly one zero and that these
zeros lie in distinct rows. One of these theorems provides the total count, while the
other specifies the extreme case and the count under the equality condition.
This paper is organized as follows. Section 2 establishes the notation and scope. Section
3 proves the structural theorem and counting theorem for one-sided minimal
backgrounds. Section 4 proves the exact feasible region for triples of Kendall distances
under triple order, and presents isometric configurations as a corollary. Section 5 proves
the integral formula and finite sum for the probability of a Condorcet winner in a
three-voter system. Section 6 constructs a family of sharp boundaries for
high-dimensional positive-weight Pareto coverages. Section 7 proves the closed-form
expression for the total number of conceptual associations and the characterization via
the maximum number of concepts, provides a count of rectangular equality families,
and reports census readings for the distribution of background concepts in a 4×4 grid.
Section 8 presents the dependencies on existing theorems, the positioning relative to the
existing literature, and the remaining open questions. Section 9 concludes the paper.
Appendix A documents the dual-path recount architecture, readings, and file hashes;
Appendix B provides a step-by-step proof checklist; Appendix C summarizes notation
and terminology; Appendix D provides a line-by-line distance table for the three-order
witness; Appendix E documents the grouping and integration algorithm steps for
Condorcet finite sums; Appendix F provides a cumulative verification table for the 4×4
distribution; and Appendix G lists the functions and failure logs of the recount script.
The proofs and results in this paper adhere to two principles. First, all quantitative
statements included in the main text are either fully proven or explicitly labeled as
results from finite enumeration, with the script location provided; items marked
“proved” in theorem statements rely solely on definitions and previously stated lemmas.
Second, all finite enumerations are cross-checked against a second set of independently
implemented scripts; the main script and the independent script do not share
generating functions or traversal orders; both sets of scripts use only the Python
standard library, and all counts use exact integers or rational numbers—floating-point
comparisons are not used to determine equality.
3
One-sided minimal contexts and distance domains
One-sided context
Minimal incidence
Distance domain
Concept profile
One-sided minimal contexts determine three-
order distance domains and their concept profiles.
• context
• incidence
• distance
• profile
Figure 1: One-sided minimal contexts determine three-order distance domains and their concept
profiles.
2
Definitions and Notation
All the following lattices are finite lattices containing the least element 0 and the
greatest element 1. For a partially ordered set P and an element x, x is said to be
covered by y and denoted by x≺y if x<y and there is no z such that x<z<y. x is called
a join-irreducible element if x̸=0 and x covers exactly one element; x is called a
meet-irreducible element if x̸=1 and x is covered by exactly one element. Let J(L)
denote the set of join-irreducible elements of L, and M(L) denote the set of
meet-irreducible elements of L. Note that we adopt the convention here that
join-irreducible elements do not include the bottom element, and meet-irreducible
elements do not include the top element: for a binary chain C2, J(C2) = {1}, M(C2) =
{0}; for a ternary chain C3 with elements 0 < a < 1, J(C3) = {a, 1} and M(C3) = {0,
a}. This convention ensures that the object side and the attribute side are completely
dual in the standard context.
A formal context is a triplet K = (G, M, I), where G is the set of objects, M is the set
of attributes, and I ⊆G × M. For A ⊆G and B ⊆M, define A’ = {m ∈M: for every g
∈A, g ∈M} and B’ = {g ∈G: for every m ∈B, g ∈M}. The fixed points of the
closure operators A 7→A’‘ and B 7→B” are called closed object sets and closed property
sets, respectively. A concept is a pair (A, B) such that A’ = B and B’ = A; partial
order is defined by A ⊆A1. The set of all concepts forms the concept lattice B(K),
which is a finite algebraic lattice. The object concept of an object g is γ(g) = ({g}‘’,
{g}‘), and the attribute concept of an attribute m is µ(m) = ({m}’, {m}‘’) . In this
paper, we identify a concept with its extension A; thus, the union of B(K) is the closure
of the union of extensions, and the intersection is the set intersection of extensions. In
particular, the object concepts join-generate the entire B(K), and the attribute concepts
meet-generate the entire B(K).
If L is a finite lattice and there exists a background K such that B(K) is isomorphic to
L, then K is said to represent L. K is called object-side minimal if B(K) ∼= L and |G| =
4
|J(L)|; K is called attribute-side minimal if B(K) ∼= L and |M| = |M(L)|. Object-side
minimal and attribute-side minimal are dual concepts; this paper focuses primarily on
the object-side, with the attribute-side derived by transposition.
The following notation is used in the section on three-orders. For a set [m] = {1, 2, . . . ,
m} with m elements, a linear order is denoted by a permutation π, where the elements
that come earlier in π are smaller. For two permutations π and σ, the Kendall distance
d(π,σ) is equal to the cardinality of the set of inverse pairs A(π,σ) = {(x,y): x < y and
π and σ differ in the order of x and y}. Equivalently, fixing the reference order as the
identity order and denoting the inverse set of π relative to the identity order as I(π), we
have d(π,σ) = |I(π)∆I(σ)|. Note that the Kendall distance is the cardinality of the
symmetric difference of inverse sets; this is the source of all the necessary conditions in
Section 4.
Condorcet Partially Fixed Candidate Set [n] = {1, . . . , n}: The preferences of three
voters form an independent, uniformly distributed linear order. A candidate a is called
a Condorcet winner if, for every b̸ = a, at least two of the three voters rank a ahead of
b. Let P_n denote the probability that a Condorcet winner exists, and p_n denote the
probability that a fixed candidate becomes the winner; by symmetry, P_n = n p_n.
The multi-objective section uses the following notation. Given a finite set of points
P⊂R^d, if there exists a w∈R^d such that w·x≥w·y holds for all y∈P, then x is said to
be maximized under the weight w; if all coordinates of w are strictly positive, w is
called a positive scalar weight. x is said to be Pareto optimal if there does not exist a y
∈P such that all coordinates of y are non-less than those of x and at least one is
strictly greater; x is said to be a positive-weight support point if there exists a
positive-weight scalar under which x is maximized. Let Par(P) denote the set of Pareto
optimal points, and Supp(P) denote the set of positive-weight support points. The
positive-weight scalar coverage number cov_sup(P) is defined as the minimum
cardinality of a set of positive-weight scalars such that every x ∈P is maximized under
some positive-weight scalar; equivalently, it is the minimum number of positive-weight
directions required to ensure that their supporting faces cover all points. Here,
maximums may coexist within the same set of points, and coverage allows a single
positive-weight direction to cover multiple points.
The following conventions are adopted for the formal background counting section. 0^0
= 1, and C(n,k) denotes the binomial coefficient. An n×m background refers to a
Boolean matrix with an object set of size n and an attribute set of size m. The total
number of concept associations is the number of concepts obtained by summing over all
2^(nm) backgrounds. The distribution table in Section 7 is grouped by the number of
concepts, and the numbers within each group represent the number of labeled
backgrounds.
Notation and Definitions
The following is a point-by-point correspondence between “Notation, Definition, and
Location.”
J(L); the set of irreducible join elements excluding the bottom element; Section 3
M(L); the set of irreducible meet elements excluding the top element; Section 3
γ(g), µ(m); object concepts and attribute concepts; Sections 2 and 3
α, β, γ; intersection, difference, and magnitude of the difference of three-ordered sets;
Section 4
p_n, P_n; fixed candidate win rate and probability of a winner; Section 5
Par(P), Supp(P); Pareto optimal sets and positively weighted support sets; Section 6
5
cov_sup(P); positively weighted scalar coverage; Section 6
T_(n,m); total number of conceptual associations for all n×m contexts; Section 7
The argumentative structure of this paper can be summarized along a single main
thread: first, determine the minimal unit of representation; next, determine the feasible
boundary of the distance ledger; then, transform the random majority event into an
integral; further, transform the support coverage into a general positional construction;
and finally, conclude with a characterization using counting formulas and extremum
properties. The structural theorem in Section 3 provides the standard form of the
concept of “one-sided minimality,” while the counting theorem in Section 3 transforms
this standard form into an enumerable assignment; Sections 4 and 5 deal with the
distance between orders and the probability of majority decisions, respectively; Section
6 deals with positive-weight scalars in continuous geometry; and Section 7 deals with
the total volume and extremum of discrete matrices. Only three tools are shared across
the sections: counting the intersection and union of finite sets, the symmetric difference
of inverse sets, and the constraint on “all-one submatrices” in Boolean matrices. The
limited number of shared tools allows the proof of each theorem to be verified
independently.
3
Standard Forms and Counting in One-Sided Minimal Formal
Backgrounds
This section addresses the structure and counting of formal backgrounds when the
number of objects is minimized. First, we present a structural theorem: the concept of
an object must be in one-to-one correspondence with join-irreducible elements, and the
attribute list is labeled by lattice elements; next, we provide a criterion for standard
forms: the labeled elements must contain all meet-irreducible elements; finally, we use
the inclusion-exclusion principle to obtain exact counts under labeled attributes.
Theorem 3.1 (Standard Form of a Unilateral Minimal Formal Background; L4; Proven,
F-i) Let L be a finite lattice of at least two elements, K = (G, M, I) be a formal
background such that B(K) ∼= L, and ϕ: B(K) →L be an isomorphism. Let j = |J(L)|.
Then |G| ≥j. If |G| = j, then the map α(g) = ϕ(γ(g)) is a bijection from G to J(L),
and there exist lattice elements x_m ∈L (m ∈M) such that
gIm if and only if α(g) ≤x_m. (3.1)
Furthermore, the following three statements are equivalent:
( ’i’ )B(K)∼=L;
(ii) The set {x_m: m ∈M} contains M(L);
(iii) The meet-closure of the image set {x_m} of the property concept under ϕ is equal
to L.
Furthermore, if m ∈M such that x_m /∈M(L), then the background obtained after
deleting that column still represents L; deleting all such columns yields the standard
background (J(L), M(L), ≤), whose relations are given by j ≤x. Thus, the object-side
minimal background is uniquely realized by the standard background in the sense of
isomorphism, and the minimum number of attributes is |M(L)|.
[Proved]
Meaning of preservation: When the number of objects reaches |J(L)|, the bijection from
objects to join-irreducible elements is enforced; all attribute columns are represented by
6
lattice elements x_m; and deleting columns where x_m /∈M(L) still preserves the same
lattice. / This is easily misinterpreted as: treating a one-sided minimal background as a
two-sided minimal background, or assuming that redundant columns can arbitrarily
alter the object concept.
Proof. Since ϕ is a lattice isomorphism, the image α(g) of γ(g) under ϕ belongs to L;
furthermore, since the object concept join-generates B(K), α(G) join-generates L. Let j
∈J(L) be arbitrary. Since L is finite, j can be written as the union of a finite number of
elements in α(G). If j is not one of these elements, then j is the union of at least two
elements strictly less than j, which contradicts j being a join-irreducible element.
Therefore, j ∈α(G). This proves that J(L) ⊆α(G), and thus |G| ≥|J(L)|. When |G| =
|J(L)|, α is a bijection G →J(L).
For m ∈M, let xm = φ(µ(m)). By the fundamental equivalence of formal concept
analysis, g∈Im if and only if {g}‘’⊆m’. Since {g}‘’ is the extension of γ(g) and m’ is the
extension of µ(m), this inclusion relation is equivalent under ϕ to α(g) ≤x_m, i.e.,
equation (3.1).
We now prove three equivalences. From equation (3.1), the set of all attribute
extensions xm is denoted by X . Every extension of a concept lattice B(K) is the
intersection of several property extensions: if a concept is (A, B), then A = B’ =
∩_{m∈B} m’; when B is empty, A = G is the greatest element. Therefore, B(K) is the
closure of X under the intersection operation. Since ϕ yields L as the meet-closure of X,
(i) and (iii) are equivalent. In a finite lattice, the meet-closure equals L if and only if X
contains M(L): Necessity follows from the fact that every meet-irreducible element x
cannot be written as the intersection of two elements strictly greater than it, and since
x belongs to the meet-closure of X, x must belong to X; sufficiency follows from the fact
that every element in a finite lattice is the intersection of some elements in M(L).
Therefore, (ii) and (iii) are equivalent.
Finally, if xm /∈M(L), the new extension of the property after deleting column m is
X \ {xm} (or X if there exists an m′̸ = m such that xm′ = xm). In both cases, the set
still contains M(L) , and by the equivalence of (ii) and (iii), the remaining background
still represents L . Repeatedly delete all non-meet-irreducible columns: If a non-meet-irr
educible value x appears in multiple columns, retain any one of those columns and delete
the remaining duplicate columns; if x /∈M(L), delete all columns containing x. Since
each value in M(L) appears at least once (by (ii)), the final extension of the property is
precisely M(L) , the object set remains J(L) , and the remaining columns can be labeled
according to meet-irreducible elements, with associations given by j ≤x—that is, the
standard background. The standard background representing L is a direct consequence
of the above sufficiency; the number of attributes |M(L)| is minimal, as shown by the
following lower bound: if |M| = |M(L)|, a dual argument shows that each attribute
concept must be exactly an element of M(L), so there cannot be fewer. Q.E.D.
It is necessary to clarify the role of the isomorphism ϕ. If L has a non-trivial
automorphism, different ϕ may yield different labels α and x_m, but the structural
conclusions remain unchanged: object concepts are in one-to-one correspondence with
J(L), attribute columns correspond to lattice elements, and the set of labeled elements
must cover M(L). When counting, fixing ϕ and the object labels yields an exact count
with labels; if object labels are omitted, the counts are aggregated by isomorphism class.
The counts in Section 3.2 of this paper are all stated under the framework of a fixed ϕ
and a fixed set of objects G = J(L), to avoid ambiguity caused by automorphisms.
Conversely, if the number of properties is minimized, then |M| ≥|M(L)|; when |M| =
7
|M(L)|, there exists a bijection β: M →M(L) such that for each object g, there
corresponds a y_g ∈L, so that g ∈Im if and only if y_g ≤β(m), and {y_g} must
contain J(L). The standard dual background is the transpose of (J(L), M(L), ≤).
A direct interpretation of Theorem 3.1 is that “all degrees of freedom in the background
with the minimal number of objects lie in the columns”: once the number of objects
reaches |J(L)|, the correspondence between objects and join-irreducible elements is fixed
by the lattice structure; the attribute column can only take lattice elements x_m, and
must cover all meet-irreducible elements. This also explains why the standard
background is minimal on both the object side and the attribute side: it fixes the
objects to J(L) and the attributes to M(L).
The following provides a count. Fix a finite lattice L and an isomorphism ϕ; fix the
object set G = J(L); and identify the object j with a join-irreducible element j ∈J(L).
A background K = (J(L), [q], I) with q labeled attributes is called a minimal labeled
object-side representation of L if B(K) ∼= L and, under this isomorphism, the object
concept of each object j is precisely j. By Theorem 3.1, such a background is in
one-to-one correspondence with q-tuples (x1, . . . , x_q) ∈L^q satisfying “the set {x_m}
contains M(L)”; the correspondence is such that j ∈m if and only if j ≤x_m.
Theorem 3.2 (Counting of one-sided minimal backgrounds; L3; Proven, F-i) Let L be a
finite lattice of at least two elements, n = |L|, j = |J(L)|, and m = |M(L)|. Let N_L(q)
denote the number of one-sided minimal representations of L with q labeled attributes.
Then
N_L(q)=Σ_{i=0}^{m} (−1)^i C(m,i)(n−i)^q. ( ’3.2’ )
In particular, when q = m, NL(m) = m!; these m! backgrounds are precisely the
standard backgrounds given by all bijections that assign elements of M(L) to m labeled
attributes. If we further ignore the attribute labels, only one standard background
remains. Dual to this, the number of object-side minimal representations with p labeled
objects is
N_L^op(p)=Σ_{i=0}^{j} (−1)^i C(j,i)(n−i)^p. ( ’3.3’ )
[Proved]
Meaning of “preserved”: The number of representations that are object-side minimal
and have q labeled attributes has an explicit closed-form expression, equal to the
number of functions mapping from |M(L)| attribute concepts to q labels, multiplied by
the label factor. / This is often misinterpreted: repeating attributes is mistakenly taken
as introducing new structures, or the factor arising from object label permutations is
omitted.
Proof. By the labeled version of Theorem 3.1, a representation is in one-to-one
correspondence with a q-tuple (x1, . . . , xm) ∈L^q, provided that the image set contains
M(L). Using the inclusion-exclusion principle: For each x ∈M(L), let event Ex be “no
coordinate equals x .” If i elements are selected from M(L) to be absent simultaneously,
then each coordinate can only take one of the remaining n −i elements in L , resulting
in a total of (n −i)q q -tuples. Applying the inclusion-exclusion principle yields
Equation (3.2).
When q = m, the image set is the set M(L) containing m elements, and since there are
only m coordinates, each meet-irreducible element appears exactly once. A q -tuple is a
permutation of M(L) , of which there are m! . Each permutation yields a standard
background with labeled attributes; if we ignore the attribute labels, all permutations
correspond to the same relation j ≤x, so only one standard background remains. The
dual statement follows from the transpose, and the derivation of the counting formula
8
(3.3) is identical. Q.E.D.
Note that the expression for NL(q) depends only on n and m , and not on the size of
J(L) ; this is because the number of objects is fixed at j , the object labels are
determined by the lattice structure, and the values of the attribute columns are
constrained only by the number of meet-irreducible elements. On the other hand, the
attribute-side count depends only on n and j. This asymmetry is precisely what
“one-sided” means: the object-side minimum is not equal to the attribute-side
minimum; when j̸ = m, the two counts differ.
Let’s verify Equation (3.2) using a few small grids. The binary chain C2 has n=2 and
m=1; the ternary chain C3 has n=3 and m=2; the quaternary Boolean lattice B2 has n
= 4 and m = 2; the quintuple diamond lattice M3 has n = 5 and m = 3 (it contains
three atoms that are pairwise incomparable, in addition to its base and top elements,
and these three atoms are simultaneously join-irreducible and meet-irreducible). Table
1 lists the formula values and enumeration results for q ranging from 1 to 4. The
enumeration in the main script directly traverses all possible assignments of Lq,
constructs the relation j ≤xm as defined, and then uses the closure operator to
compute the concept count and verify that it equals n ; the independent script, on the
other hand, traverses all j × q Boolean matrices and filters for those where the concept
count equals n and the object concept falls within J(L) . The two sets of counts match
item by item.
Table 1: Formula Values and Enumerated Values for One-Sided Minimal Contexts
Lattice L
n
m
q
Formula NL(q)
Value
C2
2
1
1
1
1
C2
2
1
2
3
3
C2
2
1
3
7
7
C3
3
2
2
2
2
C3
3
2
3
12
12
C3
3
2
4
50
50
B2
4
2
2
2
2
B2
4
2
3
18
18
B2
4
2
4
110
110
M3
5
3
3
6
6
M3
5
3
4
84
84
In Table 1, the count for B2 when q=2 is 2, which exactly equals 2!, corresponding to
the two permutations that assign the two meet-irreducible elements to the two
attributes; for C3, the count when q=2 is also 2!=2. When q>m, the count increases
rapidly: for C3, the count when q=4 is 50, and for B2, the count when q=4 is 110. The
main script also checks whether any assignments in all q-tuples that do not hit M(L)
can produce n concepts: for C2, C3, B2, and M3, for every assignment from q=1 to 4
that does not hit M(L), the number of concepts is strictly less than n, and the value of
the ‘outside_without_M‘ field in the main script is 0. This provides additional
verifiable evidence for the sufficiency and necessity of Theorem 3.1, and also
demonstrates that the complements of the inclusion-exclusion principle are indeed all
assignments with “fewer concepts,” rather than “alternative isomorphisms.”
9
3.1
Closed Forms for Small-Grid Counting and Standard Matrices
Substituting the parameters of the four small lattices into the formula in Theorem 3.2
yields four closed-form expressions expressed solely in terms of q, which facilitates quick
verification of the counts for any q. The binary chain C2 has n=2 and m=1, so
N_C2(q)=2^q−1. ( ’3.4’ )
The ternary chain C3 has n=3 and m=2, so
N_C3(q)=3^q−2·2^q+1. ( ’3.5’ )
The quaternary Boolean lattice B2 has n = 4 and m = 2, so
N_B2(q)=4^q−2·3^q+2^q. ( ’3.6’ )
The quintuple diamond lattice M3 has n = 5 and m = 3, so
N_M3(q)=5^q−3·4^q+3·3^q−2^q. ( ’3.7’ )
These four closed-form expressions are all 0 when q < m: C2 has nonzero values only
when q ≥1; C3 and B2 are 0 when q = 1; M3 is 0 for q = 1 and 2. The reason is
straightforward: q attributes can accommodate at most q distinct meet-irreducible
elements. If q < m, the set of objects cannot contain all m elements, so no object-side
minimal representation exists. When q = m, the four closed forms yield 1, 2, 2, and 6,
respectively—exactly m!. When q > m, the closed forms provide the count of all labeled
attributes. Table 2 lists the values for q = 1 through 4; when q = 5, C2 is 31, C3 is 180,
B2 is 570, and M3 is 750—all of which can be directly calculated from equations (3.4)
through (3.7).
Table 2: One-Sided Counting Closed Forms for Four Small Lattices
Lattice
L
NL(1)
NL(2)
NL(3)
NL(4)
C2
1
3
7
15
C3
0
2
12
50
B2
0
2
18
110
M3
0
0
6
84
The standard matrix can be written explicitly. For C2, J(C2) = {1}, M(C2) = {0}, and
the standard background is a 1×1 zero matrix: object 1 is not greater than attribute 0,
so the relationship is empty; the conceptual frame of this background is a binary chain,
with the two concepts corresponding to empty extension and full extension,
respectively. For C3, J(C3) = {a, 1}, M(C3) = {0, a}, and the standard background is
a 2×2 matrix: the rows are arranged as a, 1, and the columns as 0, a. The relation is j
≤x, so the matrix has the first row (0, 1) and the second row (0, 0); The closure system
consists of ∅, {a}, and {a, 1}, which precisely forms a ternary chain. For B2, J(B2) =
{a, b} and M(B2) = {a, b}; the standard background is a 2×2 identity matrix; the
closure system consists of ∅, {a}, {b}, and {a, b}, which precisely forms a quaternary
Boolean lattice. For M3, J(M3) = M(M3) = {a, b, c}, and the standard background is
the 2×2 identity matrix; the closure system consists of ∅, {a}, {b}, {c}, and {a, b, c},
totaling 5 concepts, which exactly forms a 5-element diamond lattice. Here, the
common property of the two rows of different objects is the empty set; therefore, the
closure of any binary object set is the universal set, not the set itself. The three
singleton sets are each closed, the empty set is closed, and the universal set is
closed—exactly five closed sets. Each row of the standard matrix contains exactly one
1, and each column contains exactly one 1. This explicit notation illustrates that the m!
10
representations of q = m are simply permutations of the columns of the identity matrix;
if we further disregard property labels, all permutations yield the same relation j ≤x,
so the standard background is unique in the sense of isomorphism.
3.2
Verification of the Boundaries and Duality of the Structural Theorem
The proof of Theorem 3.1 relies on only two facts: the object concept join-generates the
concept lattice; the attribute concept meet-generates the concept lattice. The former
ensures that every join-irreducible element must appear in the object concept, so that
|G| ≥|J(L)|; the latter ensures that when |M| = |M(L)|, the attribute concept must
consist exactly of all meet-irreducible elements. These two facts are dual to each other;
therefore, the minimum number of representations on the object side and the attribute
side are |J(L)| and |M(L)|, respectively, and these need not be equal in general finite
lattices. For example, consider a 7-element lattice L containing 0, a, b, c, d, e, and 1,
with the partial order relations 0 < a < b < 1, 0 < c < d < 1, 0 < e < b, and where e
is incomparable with a, c, and d; Direct inspection of the covering relations yields J(L)
= {a, c, d, e}, |J(L)| = 4, while M(L) = {a, b, c, d, e}, |M(L)| = 5. For this lattice, the
object-side minimal background has 4 objects and 5 required meet-irreducible elements,
while the attribute-side minimal background has 5 attributes and 4 required
join-irreducible elements; since the minimum sizes on the two sides differ, counting
formulas (3.2) and (3.3) yield different values. This example illustrates that the dual
formulation of Theorem 3.1 is not merely a verbal repetition, but rather represents two
distinct minimal backgrounds.
It is also necessary to clarify the order-independence of “removing redundant columns.”
Let X = {x_m: m ∈M} contain M(L). After removing an x /∈M(L), the remaining set
still contains M(L) and thus still represents L; similarly, after removing another x’ /∈
M(L), it still represents L. Since only non-meet-irreducible elements are removed at each
step, and elements in M(L) are never removed, the final set is always M(L) , regardless
of the order of removal. If two different attribute columns correspond to the same
lattice element x , then they are both duplicates of the same column relation; removing
all duplicate columns except one does not alter the conceptual lattice. However, if
x ∈M(L), the retained column remains essential and cannot be removed. This shows
that the |M(L)| columns in the standard background are the minimal configuration such
that “exactly one column is retained for each meet-irreducible element,” rather than any
arbitrary selection of |M(L)| columns being able to represent L: the lattice elements
corresponding to the selected columns must be exactly all the elements of M(L) (or at
least contain them; when the number of columns equals |M(L)|, this is exactly the case).
Finally, the notation used in Counting Theorem 3.2 must be distinguished from that
used in counting isomorphism classes. NL(q) specifies the concrete elements of the
lattice L , the concrete labels of the object set J(L) , and the labels of q properties; if
one asks only “how many isomorphism classes there are,” then the automorphism group
of L must act simultaneously on J(L) , M(L) , and the lattice elements, and a Burnside
sum must be computed over the orbits. Since the automorphism groups of different
finite lattices vary greatly, this paper does not provide a unified closed-form expression
for isomorphism classes; however, the results can be directly read from two common
extremes: when q = m, there is only one unlabeled standard background; when q > m,
the labeled count is given by Equation (3.2), while the isomorphism class count must be
further divided by the number of automorphism orbits. All one-sided count values cited
later in this paper are based on the labeled approach, consistent with the enumeration
11
approach used in the script.
High-dimensional positive-weight covering
Rational points
Positive weights
Covering condition
Rigidity bound
A rational point configuration admits positive weights exactly
when the covering inequalities hold, with a sharp rigidity bound.
• points
• weights
• covering
• bound
Figure 2: A rational point configuration admits positive weights exactly when the covering
inequalities hold, with a sharp rigidity bound.
4
Exact Feasible Region for Kendall Distance Triples with
Three Linear Orders
This section provides a complete characterization of Kendall distances between any two
of three linear orders. Let m ≥2. The reference order among the three linear orders is
the identity order, and the other two orders are denoted by permutations π and σ. Let
A = I(π), B = I(σ), a = |A| = d(id, π), b = |B| = d(id, σ), and c = |A∆B| = d(π, σ).
Note that both A and B are subsets of the set of ordered pairs {(x, y): 1 ≤x < y ≤m},
and the size of the set of all ordered pairs is C(m, 2). Let
α=|A∩B|, β=|A\B|, γ=|B\A|. ( ’4.1’ )
Then α, β, and γ are all nonnegative integers, and
a=α+β, b=α+γ, c=β+γ. ( ’4.2’ )
Conversely, given non-negative integers α, β, and γ, if α + β, α + γ, and β + γ can be
written as such cross-decompositions, then a + b + c = 2(α + β + γ) is even, the
triangular inequality holds automatically, and a + b + c = 2(α + β + γ) ≤2C(m, 2).
Theorem 4.1 (Feasible Region for Triadic Kendall Distances; L3; Proven, F-i) Let m ≥
2, and let a, b, and c be nonnegative integers. There exist three linear orders of m
elements such that their pairwise Kendall distances are a, b, and c, if and only if there
exist non-negative integers α, β, and γ satisfying equation (4.2) and
α+β+γ≤C(m,2). ( ’4.3’ )
Equivalently, a, b, and c satisfy the following three conditions:
(a) a + b + c is an even number;
(b) The triangular inequalities a ≤b + c, b ≤a + c, and c ≤a + b hold;
( ’c’ )a+b+c≤2C(m,2).
In this case, α = (a + b −c)/2, β = (a −b + c)/2, and γ = (−a + b + c)/2, and all
three are uniquely determined by a, b, and c.
12
[Proved]
Meaning of preservation: A triplet of Kendall distances is feasible if and only if it
satisfies the triangular inequalities, the even-sum condition, and the explicit cone
condition expressed by the parameters α, β, and γ. / It is easily misinterpreted to treat
the triangular inequalities and the even-sum condition as sufficient conditions; when m
= 3, partial triplets that satisfy these two conditions cannot be realized by a triple
order.
Proof. Necessity has already been established prior to Equations (4.1) and (4.2): for
every pair of elements in the three orders, there are exactly four possible membership
patterns in A and B—intersection, only in A, only in B, or neither—corresponding to
distance increments of (0,0,0), (1,1,0), (1,0,1), and (0,1,1), respectively. Summing these
yields Equation (4.2), and the size α + β + γ of A ∪B does not exceed the total
number of totally ordered pairs C(m,2), as shown in Equation (4.3). Algebraically,
Equation (4.2) combined with Equation (4.3) is equivalent to the three conditions:
solving for α, β, and γ from Equation (4.2) requires that all three have the same parity
and their sum is even; non-negativity is equivalent to the triangle inequality; and the
sum not exceeding C is equivalent to a + b + c ≤2C.
The following proves sufficiency. It suffices to prove that for any m ≥2 and any
nonnegative triplet of integers (α, β, γ) satisfying equation (4.3), there exist
permutations π and σ such that |I(π) ∩I(σ)| = α, |I(π) ∩I(σ)| = β, and
|I(σ) ∩I(π)| = γ. We prove this by induction on m .
The Induction Lemma is as follows. Let one coordinate of a triplet (α, β, γ) be no less
than m−1; for example, γ ≥m−1. If permutations π0 and σ0 of (α, β, γ−(m−1)) have
already been realized on m−1 elements, then, on the m elements, place the new element
m at the end of π and at the beginning of σ, and arrange the remaining elements in
their original order. Since m is the largest element and occupies the last position in the
identity reference order, placing m at the end of π does not produce any inverse order
with respect to m. Placing m at the beginning of σ reverses the relative order of m with
respect to all the original elements. Thus, I(π) contains no ordered pairs involving m,
while I(σ) contains all m−1 ordered pairs involving m; These ordered pairs belong to
B\A, contributing m−1 to the γ coordinate, while the behavior of the remaining
ordered pairs is identical to that of π0 and σ0. Thus, (α,β,γ) is realized. The remaining
coordinates follow the same logic: when α is greater than or equal to m−1, place m at
the beginning of both π and σ; both contain all m−1 pairs involving m, contributing α;
when β is greater than or equal to m−1, place m at the beginning of π and at the end
of σ; only A contains these pairs, contributing β; if none of the three coordinates
require an increment, place m at the end of both π and σ. The increments for the four
configurations of (α, β, γ) are (m−1, 0, 0), (0, m−1, 0), (0, 0, m−1), and (0, 0, 0),
respectively, which are consistent with Table 5.
Thus, if max(α, β, γ) ≥m−1, the problem can be reduced to a smaller instance of size
m−1. Conversely, suppose α, β, and γ are all less than m−1. If α + β + γ ≤C(m−1,
2), then all three coordinates can be retained as is; after constructing the triplet on the
m−1 elements, place the new element m at the end of both π and σ simultaneously; at
this point, the relative order of m with respect to all elements is consistent in both
permutations, no reverse order is produced, and the construction is complete. The
remaining case is when α, β, and γ are all less than m−1, but α + β + γ > C(m−1, 2).
For m = 3, 4, 5, and 6, there are a total of twelve candidate triples that satisfy this
condition, listed in Table 3; each is accompanied by an explicit pair of permutations as
13
a proof. For m ≥7, since α, β, and γ ≤m−2, we have
α+β+γ≤3(m−2)≤C(m−1,2), ( ’4.4’ )
Since C(m−1,2) = (m−1)(m−2)/2 ≥3(m−2) when m ≥7, there are no further
exceptions for m ≥7, thus completing the induction.
Finally, we address the order of the triples in Table 3. The triples listed in the table are
arranged in a non-increasing order, α ≥β ≥γ; if the actual triple is any permutation of
these three numbers, we simply need to renumber the three linear orders accordingly.
Specifically, swapping the first and second orders transforms (α, β, γ) into (α, γ, β)
(keeping the first coordinate unchanged and swapping the last two coordinates);
swapping the first and third orders transforms (α, β, γ) into (γ, β, α); these two swaps
generate all six permutations of the three coordinates. Therefore, the twelve witnesses
in Table 3 cover all ordered triples. Q.E.D.
Table 3: Explicit Witnesses for Small-Scale Exceptions (Triples in Non-Increasing Order)
m
α
β
γ
Permutation p
(second order)
Permutation q (third
order)
3
0
1
1
(0, 2, 1)
(1, 0, 2)
3
1
1
1
(1, 2, 0)
(2, 0, 1)
4
0
2
2
(0, 2, 3, 1)
(1, 0, 3, 2)
4
1
1
2
(0, 2, 3, 1)
(2, 1, 0, 3)
4
1
2
2
(0, 3, 2, 1)
(1, 3, 0, 2)
4
2
2
2
(1, 3, 2, 0)
(2, 3, 0, 1)
5
1
3
3
(0, 2, 4, 3, 1)
(1, 0, 4, 3, 2)
5
2
2
3
(0, 2, 4, 3, 1)
(2, 1, 4, 0, 3)
5
2
3
3
(0, 3, 4, 2, 1)
(1, 3, 4, 0, 2)
5
3
3
3
(0, 4, 3, 2, 1)
(1, 4, 3, 0, 2)
6
3
4
4
(0, 2, 5, 4, 3, 1)
(1, 0, 5, 4, 3, 2)
6
4
4
4
(0, 3, 5, 4, 2, 1)
(1, 3, 5, 4, 0, 2)
The permutations in the table use zero-based notation, i.e., the set of elements is {0,. . . ,
m−1}, which differs from the 1-based notation in the main text by only a single shift;
this is done solely to ensure a character-by-character correspondence between the
permutation witnesses and the script output. Each witness is verified as follows: using
the identity permutation as a reference, calculate I(p), I(q), and I(p)∆I(q) respectively,
and check whether the three cardinals equal α+β, α+γ, and β+γ as listed in the table.
The main script performs this verification for every row in the table and exhaustively
enumerates all feasible triples for m = 3, 4, and 5; the independent script recalculates
using a different permutation generation method, and the results match.
The twelve exceptions in Table 3 are not isolated techniques, but rather critical layers
in the induction process: when m is small, all three coordinates simultaneously
approach m−1 and exceed C(m−1,2), making it impossible to pass them down
unchanged; in this case, permutations must be specified on a case-by-case basis. The
two exceptions for m = 3, (0,1,1) and (1,1,1), correspond to the three distances (1,2,2)
and (2,2,2); the case (2,2,2) for m = 4 corresponds to the three distances (4,4,4), which
is one of the realizable equidistant points.
As a direct consequence of Theorem 4.1, the exact maximum and minimum distances
for a trordinal equidistant configuration can be determined. Let Dm = ⌊2C(m, 2)/3⌋.
14
Let a = b = c = D_m. Then a + b + c = 3D_m ≤2C(m, 2) is an even number (D_m
is always even; this can be verified by checking m modulo 6), and the triangle inequality
holds automatically. Thus, by Theorem 4.1, there exist three linear orders such that
every pair of Kendall distances equals D_m. For any three such orders, the sum of the
pairwise distances does not exceed 2C, so min(a, b, c) ≤D_m. Therefore, the optimal
minimum distance is exactly D_m and can be achieved by an equidistant triplet. This
conclusion simultaneously establishes both the upper bound on equidistance and the
attainability: the upper bound follows from the sum constraint, and the attainability
follows from the sufficiency of Theorem 4.1.
We can also determine the total number of feasible triples. By Equation (4.2), feasible
triples are in one-to-one correspondence with non-negative integer triples satisfying α +
β + γ ≤C(m, 2); therefore, the number of feasible ordered distance triples equals the
number of non-negative integer solutions α + β + γ + δ = C(m, 2), that is, C(C(m, 2)
+ 3, 3). For m = 2, 3, 4, 5, 6, 7, 8, and 9, we obtain C(4,3) = 4, C(6,3) = 20, C(9,3) =
84, C(13,3) = 286, C(18,3) = 816, C(24,3) = 2024, C(31,3) = 4,495, and C(39,3) = 9,
139, which match each and every verification number from the main script’s exhaustive
enumeration or inductive verification, as shown in Table 4. This closed-form expression
demonstrates that the feasible region is not “derived” by process of elimination, but is
isomorphic to a quaternary combination: let δ = C(m,2) −(α + β + γ) denote the
number of unused ordered pairs; then (α, β, γ, δ) is a non-negative integer quaternary
whose sum is C(m,2).
Table 4: Number of Feasible Triples for Three-Order Distances and Verification
m
C(m, 2)
Number of feasible triples
Verification method
Failures
2
1
4
Full enumeration
0
3
3
20
Full enumeration
0
4
6
84
Full enumeration
0
5
10
286
Full enumeration
0
6
15
816
Full enumeration
0
7
21
2024
Inductive construction
0
8
28
4495
Inductive construction
0
9
36
9139
Inductive construction
0
10
45
17296
Inductive construction
0
In Table 4, for m ≤6, full enumeration covers all 6 pairs of permutations (7202 = 518,
400 pairs when m = 6), and the number of distinct distance triples is counted; for m =
7, 8, 9, and 10, permutations are no longer enumerated; instead, the inductive
construction in Theorem 4.1 is used to construct a witness for each quadruple, which is
then verified using inverse sets. In the inductive verification for m = 2 through 10, the
main script verified 4, 20, 84, 286, 816, 2024, 4495, 9139, and 17296 triples, respectively,
with 0 failures; The independent script verified the feasible numbers for m = 3 to 6 and
the constructions for m = 7 and 8, yielding consistent results. The closed-form
expression C(C(m,2)+3,3) yields C(48,3) = 17,296 for m = 10, which matches the main
script’s reading.
15
4.1
Four Configurations and Examples of the Insertion Lemma
The induction steps of Theorem 4.1 can be written as a four-row configuration table.
When inserting a new element m into two permutations π and σ, one need only decide
whether to place it at the beginning or the end; since m is the largest element in the
set, it is located at the end in the identity reference order, so “placing it at the
beginning” means that π or σ reverses the relative order of m with respect to all old
elements, while “placing it at the end” means no reversal occurs. Table 5 lists the
increments for the four configuration pairs α, β, γ, and the distance triplet (a, b, c).
Table 5: Insertion Positions of New Elements and Coordinate Increments
Position in π
Position in σ
α
increment
β
increment
γ
increment
(a, b, c) increment
First
First
m −1
0
0
(m −1, m −1, 0)
First
Last
0
m −1
0
(m −1, 0, m −1)
Last
First
0
0
m −1
(0, m −1, m −1)
Last
Last
0
0
0
(0, 0, 0)
Table 5 means that any one of the three coordinates can be increased by m−1 while the
other two remain unchanged; alternatively, none of the three coordinates may be
increased. Therefore, as long as any coordinate is greater than or equal to m−1, we can
subtract m−1 from that coordinate, reducing the problem to m−1 elements. If all three
coordinates are less than m−1, we must check whether their sum does not exceed
C(m−1,2): if it does not, we proceed directly by recursion and add m to the ends of
both permutations, resulting in an increment of (0,0,0); if it does exceed, we fall into the
small-scale exception, since when m ≥7, 3(m−2) ≤C(m−1,2). This step is the core of
the entire proof: inserting a new element can raise any single coordinate on its own, but
cannot raise two coordinates simultaneously, because for the same new element, there
are only four possible combinations of relative orders π and σ. These four combinations
contribute (1,0,0), (0,1,0), (0,0,1), and (0,0,0), respectively, each multiplied by m−1.
To clarify the scope of the exceptions, we list all non-increasing triples for m = 3, 4, 5,
and 6 where “all three coordinates are less than m−1 and the sum is greater than
C(m−1,2).” m = 3: m −1 = 2, C(2, 2) = 1; the non-increasing triples where all three
coordinates are less than 2 and the sum is greater than 1 are (1, 1, 1) (sum 3 > 1) and
(0, 1, 1) (sum 2 > 1); m = 4: m −1 = 3, C(3,2) = 3; the non-increasing triples where
all three coordinates are less than 3 and the sum is greater than 3 are (2,2,2) (sum 6),
(1,2,2) (sum 5), (1,1,2) (sum 4), and (0,2,2) (sum 4), for a total of 4; m = 5: m−1 = 4,
C(4,2) = 6. The non-increasing triples where all three coordinates are less than 4 and
the sum is greater than 6 are (3,3,3) (sum 9), (2,3,3) (sum 8), (2,2,3) (sum 7), and (1,3,
3) (sum 7), for a total of 4; m = 6: m −1 = 5, C(5,2) = 10; the only non-increasing
triples where all three coordinates are less than 5 and the sum is greater than 10 are (4,
4,4) (sum 12) and (3,4,4) (sum 11), for a total of 2. The total is 2 + 4 + 4 + 2 = 12,
which matches the twelve rows in Table 3. This count also explains why the induction
automatically closes for m ≥7: when m = 7, m −1 = 6, and C(6, 2) = 15, while the
maximum possible sum is 3 × 5 = 15, which is exactly within the limit; for larger
values of m, the growth of C(m −1, 2) is quadratic, whereas 3(m −2) is linear, so the
inequality becomes even more lenient.
Taking isometric triples for m = 4 as an example, let (α, β, γ) = (2, 2, 2),
16
corresponding to distances (a, b, c) = (4, 4, 4). Table 3 gives the witnesses p = (1, 3, 2,
0) and q = (2, 3, 0, 1). Direct calculation: The inverse set of p is {(1,0), (3,2), (3,0), (2,
0)}, totaling 4 elements; the inverse set of q is {(2,0), (2,1), (3,0), (3,1)}, totaling 4
elements; the common inverse pairs are (2,0) and (3,0), totaling 2; those unique to p are
(1,0) and (3,2), and those unique to q are (2,1) and (3,1), with 2 each; therefore, α = β
= γ = 2, d(p,q) = |A∆B| = 4, and all three distances are 4. This example also
illustrates that the witnesses in Table 3 are not formal notations, but rather explicit
permutations that can be verified pair by pair.
Consider another non-isometric example for m = 5: (α, β, γ) = (1, 3, 3), corresponding
to distances a = α + β = 4, b = α + γ = 4, and c = β + γ = 6. The witnesses in
Table 3 are p = (0, 2, 4, 3, 1) and q = (1, 0, 4, 3, 2). Direct calculation: The inverse
pairs for p are (2,1), (4,3), (4,1), and (3,1), for a total of 4; the inverse pairs for q are (1,
0), (4,3), (4,2), and (3,2), for a total of 4; the common inverse pair is (4,3), totaling 1;
those unique to p are (2,1), (4,1), and (3,1), totaling 3; those unique to q are (1,0), (4,2)
, and (3,2), totaling 3; therefore, (α,β,γ)=(1,3,3), and d(p,q)=6. This example, together
with the previous one, illustrates that the correspondence between the three coordinates
and the three distances is fixed as a = α + β, b = α + γ, and c = β + γ. When
verifying, calculate α, β, and γ first, then derive the distances using Equation (4.2); this
avoids mistakenly treating β + γ as b.
4.2
Geometric Shape and Combinatorial Interpretation of the Feasible
Region
The feasible region of Theorem 4.1 can be represented in the (a, b, c) space as the
integer points of a triangular pyramid: a, b, and c are nonnegative; a + b + c is even;
and the triangular inequality holds, i.e., a + b + c ≤2C(m, 2). Consider the linear
transformations α = (a + b −c)/2, β = (a −b + c)/2, and γ = (−a + b + c)/2; these
map the integer points of the trihedron bijectively to the integer points of the simplicial
complex {α, β, γ ≥0, α + β + γ ≤C(m, 2)}. The number of integer points in the
latter is given by the stars-and-bars formula as C(C(m, 2) + 3, 3): by introducing the
slack variable δ = C(m, 2) −α −β −γ ≥0, the set (α, β, γ, δ) consists of non-negative
integer quadruplets whose sum is C(m, 2), and the number of such quadruplets is
C(C(m, 2) + 3, 3). This explains the origin of the numbers in Table 4 and also shows
that the number of feasible triples is polynomial in size rather than growing with m
factorial: there are (m!)2 pairs of permutations, but only O(m) distinct distance triples
(since C(m,2) is a quadratic function of m, and taking the cubic combination yields a
sixth-degree polynomial).
The boundaries of the feasible region are defined by three types of constraints: the
triangular inequalities correspond to the non-negativity of α, β, and γ; a + b + c ≤2C
corresponds to α + β + γ ≤C; and a + b + c being even corresponds to the three
coordinates being integers. All three are indispensable. If we remove the even/odd
constraint, the triple (1, 1, 1) for m = 3 satisfies the triangular inequality and the sum 3
≤6, but since a + b + c is odd, there is no ordering that satisfies all three constraints;
If we remove the triangle inequality, the set (4, 1, 1) for m = 3 has a sum of 6 (an even
number) and satisfies the triangle inequality, but a = 4 > b + c = 2, which corresponds
to α = (4 + 1 −1)/2 = 2, β = (4 −1 + 1)/2 = 2, and γ = (−4 + 1 + 1)/2 = −1—all
of which are negative; If we remove the upper bound on the sum, the set (4, 2, 2) for m
= 3 has a sum of 8, which is even, and the triangular inequality holds; however, 8 > 2C
= 6. The corresponding values are α = 2, β = 2, and γ = 0, and their sum is 4 > C(3,
17
2) = 3. These three counterexamples correspond to the failure of the integer property,
the non-negativity condition, and the upper bound on the sum, respectively,
demonstrating that the three conditions are independent and cannot be derived from
one another.
From the perspective of inverse sets, the sufficiency of Theorem 4.1 does not claim that
any two inverse sets satisfying the size relation come from a permutation. In fact, not
every set of ordered pairs is an inverse set of some permutation: inverse sets must be
“transitive” and satisfy the structural constraints of the weak Bruhat order. The
inductive construction in the proof circumvents this difficulty: rather than specifying
the inverse sets first, it directly constructs the permutations π and σ based on α, β, and
γ; when inserting a new element, it only controls whether the m−1 ordered pairs
generated by the new element fall into A or B, while the inverse relationships of the old
elements remain unchanged. Thus, the π and σ constructed at each step are
automatically valid permutations. This also explains why sufficiency cannot be derived
solely from set identities: necessity relies only on inverse sets as the four types of set
membership, while sufficiency must address the compatibility of “two sets
simultaneously originating from a permutation”; the four insertion configurations in
Table 5 are precisely a local realization of this compatibility.
5
Majority Decision Among Three Voters: An Exact Formula
for the Condorcet Winner for Any Number of Candidates
This section provides an exact expression for the probability of the Condorcet winner in
a three-voter independent and identically distributed model. The key observation is as
follows: Given a fixed candidate a, let T_i denote the set of candidates ranked above a
by each voter; since the three voters are independent, T_1, T_2, and T_3 are
independently and identically distributed, and the number of candidates ranked above a
in each T_i is uniformly distributed between 0 and n−1; once the size is fixed, the
subsets of its elements are uniformly distributed. Candidate a is a Condorcet winner if
and only if no other candidate is ranked above a by two or all three voters
simultaneously—that is, T1, T2, and T3 do not intersect in any pair.
Since the preference orders of the three voters above a determine only T_i, the relative
order above a does not affect the distribution of T_i; and the probability that T_i
corresponds to a given set S is exactly 1/(n·C(n−1,|S|)). This can be expressed using
the beta integral: for N = n−1,
1/(n C(N,t))=
R
_0^1 x^t (1−x)^(N−t) dx, t=0,. . . ,N. ( ’5.1’ )
The verification of Equation (5.1) is a beta function identity:
R
_0^1 x^t(1−x)^(N−t)
dx = t!(N−t)!/(N+1)! = 1/((N+1)C(N,t)), where n = N + 1. Thus, we can introduce
three independent, uniformly distributed variables U, V, and W ∈[0,1]. Given U = x,
let the candidate set for a be a random set where each candidate is selected
independently with probability x; then its marginal distribution of size is exactly the
same as T_i induced by a uniform permutation. Given x, y, z , the probability that a
candidate does not belong to two sets simultaneously is 1 −xy −xz −yz + 2xyz: in the
union of the three sets, the terms for belonging to exactly two sets and to all three sets
are combined by inclusion-exclusion to yield xy + xz + yz −2xyz; thus, the probability
of not being included in any two sets simultaneously is 1 minus this value.
18
Theorem 5.1 (Exact formula for the Condorcet winner in a three-voter system; L3;
Proven, F-i) Let n ≥2 and N = n −1. The preferences of the three voters form an
independent, uniformly distributed linear order. Let p_n denote the probability that a
fixed candidate becomes the Condorcet winner, and P_n denote the probability that a
Condorcet winner exists. Then
p_n=
R
_0^1
R
_0^1
R
_0^1 (1−xy−xz−yz+2xyz)^N dx dy dz, ( ’5.2’ )
and
P_n=n·p_n. ( ’5.3’ )
Furthermore, let N = n −1. Then the finite sum
p_n = (1/n^3) Σ_{t1+t2+t3≤N} [N!/(t1! t2! t3! (N−t1−t2−t3)!)] / [C(N,t1) C(N,
t2) C(N,t3)], ( ’5.4’ )
where the summation runs over all non-negative integers (t1, t2, t3) such that t1 + t2 +
t3 ≤N. Expanding using the binomial theorem, this can also be written as a five-term
sum
p_n=Σ_{m+i+j+k+l=N} [N!/(m! i! j! k! l!)]·(−1)^(i+j+k)·2^l / [(i+j+l+1)(i+k+l+
1)(j+k+l+1)], ( ’5.5’ )
where the summation runs over all non-negative integer quintuples (m, i, j, k, l) such
that their sum is N. Every term in Equations (5.4) and (5.5) is a rational number;
therefore, both p_n and P_n are exact rational numbers.
[Proved]
Significance: For three voters and any number of candidates, there are exact
closed-form expressions for the probability of a fixed candidate and the existence of a
Condorcet winner, and the relationship between p_n and P_n is given by the mutual
exclusivity of the winner events. / This is often misinterpreted as treating comparison
events involving different opponents as unconditionally independent, leading to the
misuse of the product rule.
Proof. Let a be a fixed candidate. Since the three voters are independent, T1, T2, and
T3 are independent. a is a Condorcet winner if and only if, for every b̸ = a, b belongs to
at most one of T1, T2, and T3—that is, T1, T2, and T3 are pairwise disjoint. Given
U = x, let the distribution of T1 be: each candidate is elected with probability x ; by
Equation (5.1), given that |T1| = t, the set is uniform with probability 1/n that t
holds—which is precisely the distribution of T1 under a uniform linear order. Similarly,
introduce V = y and W = z for T2 and T3. Once x, y, and z are fixed, whether the N
candidates fall into each set is independent; the probability that a candidate does not
fall into any two sets is 1 −xy −xz −yz + 2xyz, so the probability that no two sets
intersect is N raised to the power of this value. Integrating over x, y, and z yields
Equation (5.2).
Regarding Equation (5.3), it suffices to note that when n ≥2, two different candidates
cannot both be Condorcet winners: if both a and b are winners, then at least two voters
rank a above b, and at least two voters rank b above a, which contradicts the
assumption that each voter’s preferences form a linear order. Therefore, “there exists a
Condorcet winner” is the union of n mutually exclusive events “candidate a wins,” where
the probability of each event is p_n; thus, P_n = n p_n.
For equation (5.4), count the number of ways in which T_1, T_2, and T_3 do not
intersect in pairs. Let |T_1| = t1, |T_2| = t2, and |T_3| = t3; then t1 + t2 + t3 ≤N.
Given these three sizes, the number of ways to select mutually exclusive sets T1, T2,
and T3 from the N candidates in a specific order is
N!/(t1! t2! t3! (N−t1−t2−t3)!), ( ’5.6’ )
19
that is, the number obtained by first selecting t1 elements for T1, then t2 elements for
T2 from the remainder, and finally t3 elements for T3 from the remainder. On the other
hand, from equation (5.1), P(T_i = S_i) = 1/[n · C(N, t_i)]. Since the three voters
are independent, the probability of each fixed disjoint triplet (S1, S2, S3) is 1/[n3 C(N,
t1) C(N, t2) C(N, t3)] . Multiplying the number of ways in Equation (5.6) by this
probability and summing over t1, t2, and t3 yields Equation (5.4).
For Equation (5.5), expand (1−xy−xz−yz+2xyz)^N using the binomial theorem. Each
selection can be the constant term 1, −xy, −xz, −yz, or 2xyz; taking m occurrences of
the constant term, i occurrences of −xy, j occurrences of −xz, k occurrences of −yz, and
l occurrences of 2xyz, we have m + i + j + k + l = N, and the coefficient is N!/
(m!i!j!k!l!) · (−1)^(i+j+k) · 2^l. The corresponding polynomial is x^(i+j+l) y^(i+k+l)
z^(j+k+l). Integrating over the unit cube and separating the three variables yields 1/
[(i+j+l+1)(i+k+l+1)(j+k+l+1)]. Summing over the quintuple gives equation (5.5).
Note that the degree m of the constant term must be retained: omitting m is equivalent
to forcing each factor to be a non-constant term; when n = 2, this would discard the
integral of the constant term 1, resulting in −1/2 instead of 1/2. Equations (5.4) and
(5.5) are two exact expansions of the same integral; the former facilitates grouping by
set size, while the latter facilitates grouping by monomial degree. Q.E.D.
As a check, when n = 2, N = 1, and the integral in Equation (5.2) is
R
(1−xy−xz−yz+
2xyz)=1−1/4−1/4−1/4+2/8=1/2, so P_2=2·1/2=1; When there are two candidates,
one will always win by a 2-to-0 or 2-to-1 margin, which agrees with reality. When n =
3, equation (5.4) gives p3 = 17/54, so P3 = 3·17/54 = 17/18; With three candidates,
there can be at most one winner; 17/18 represents the cyclic case where only three
voters each prefer a different candidate, resulting in no winner—the probability of
which is 1/18. When n = 4, p4 = 2/9, so P4 = 8/9; when n = 5, p5 = 21/125, so P5 =
21/25; when n = 6, p = 359/2700, so P = 359/450; when n = 7, p_7 = 33,569/308,700,
P_7 = 33,569/44,100; when n = 8, p_8 = 67/735, P_8 = 536/735. the exact-value list
summarizes these exact values and the results of the independent enumeration
verification.
Exact Values and Verification of the Condorcet Winner Probability for a
Three-Candidate Election
n; p_n (fixed candidates); P_n (winner exists); Verification method
2; 1/2; 1; Formula and exhaustive enumeration
3; 17/54; 17/18; 2,160-section exhaustive search
4; 2/9; 8/9; 13,824-section exhaustive search
5; 21/125; 21/25; formula and independent integration
6; 359/2700; 359/450; Formulas and Independent Integral
7; 33569/308700; 33569/44100; Formulas and Independent Integral
8; 67/735; 536/735; Formulas and Independent Integral
The exhaustive enumeration of n=3 and n=4 in the exact-value list is a complete
enumeration of all (n!) ^ 3 preference profiles: n=3 has 216 profiles, among which the
number of profiles with Condorcet winners is 204204/216=17/18; There are 13824
profiles with n=4, and the number of profiles with winners is 1228812288/13824=8/9.
These two readings are consistent with the calculation in equation (5.2) and also
consistent with the result obtained by summing up each item using equation (5.4) in
the main script. The verification of n=5 to 8 is implemented by two independent
integrals: the main script sums rational numbers according to equation (5.4), and the
independent script unfolds nested one-dimensional symbolic integrals according to
20
equation (5.2) (integrating z layer by layer for y and x, still using exact fractions), both
giving the same reduced fraction on each n.
It is necessary to emphasize the model boundary of equation (5.2): it assumes that the
preferences of the three voters are independent and uniform across all linear orders, so
the distribution of each Ti is given by equation (5.1); If the number of voters is not
three, or if there is a correlation between preferences, the triple score in equation (5.2)
is no longer applicable. This article does not write the limit of n approaching infinity as
a proven theorem, as the limit requires a separate proof of control convergence and is
different from the finite exact counting mainline in this article; The finite values in the
exact-value list are already exact rational numbers, sufficient to support queries and
complex calculations for all finite n.
5.1
Grouping of Mode by Mode Accounting and Polynomial Unfolding for
n=3
By substituting n=3 and N=2 into equation (5.4), we can calculate 17/54 mode by
mode. Assuming t1+t2+t3 ≤2, classify according to three non increasing modes of
different sizes. The pattern (0,0,0) has one ordered triplet, one method, and
denominator factors of C (2,0)=1. Therefore, its contribution to n ^ 3 p_3 is 1. The
pattern (1,0,0) has 3 permutations and 2 methods! /(1! 0! 0! 1!)=2, the denominator is
C (2,1) · C (2,0) · C (2,0)=2, each ordered triplet contributes 2/2=1, and the three
contribute a total of 3. The pattern (1,1,0) has 3 permutations and 2 methods! /(1! 1!
0! 0!)=2, the denominator is C (2,1) · C (2,1) · C (2,0)=4, each contributing 1/2, and
the three contribute a total of 3/2. The pattern (2,0,0) has 3 permutations and 2
methods! /(2! 0! 0! 0!)=1, the denominator is C (2,2) · C (2,0) · C (2,0)=1, each
contributing 1, and the three contribute 3 in total. The sum of the five terms gives 1+
3+3/2+3=17/2, which is then divided by n ^ 3=27 to obtain p_3=17/54. So P_3=
3p_3=17/18, which is consistent with the complete enumeration of 216 preference
profiles. Table 6 lists this accounting in four rows.
Table 6: Mode-by-Mode Contributions in Equation (5.4) for n = 3
Size pattern
Ordered triples
Methods per
pattern
Denominator factor
Contribution
(0, 0, 0)
1
1
1
1
(1, 0, 0)
3
2
2
3
(1, 1, 0)
3
2
4
3/2
(2, 0, 0)
3
1
1
3
The sum of the contributions of the four modes in Table 6 is 17/2, divided by 27 to
obtain 17/54. The process only uses integers and fractions, without any floating-point
approximations. As a control, when the five terms of equation (5.5) are expanded and
grouped by l (i.e., the number of times 2xyz is selected), n=2, 3. The grouping of 4 is as
follows: when n=2, l=0 contributes 1/4, l=1 contributes 1/4, and the total is 1/2;
When n=3, l=0 contributes 1/3, l=1 contributes -1/6, l=2 contributes 4/27, totaling
17/54; When n=4, l=0 contributes 13/144, l=1 contributes 5/16, l=2 contributes -11/
36, l=3 contributes 1/8, and the total is 2/9. The presence of negative terms here is
caused by the signs of - xy, - xz, and - yz in polynomial expansions, and does not
necessarily indicate a negative probability; After grouping by l, the sum of each group’s
21
parts can be positive or negative, and the final sum is positive. This phenomenon
indicates that finite sum must be summed as a whole before judgment, and cannot be
truncated by the sign of a single l.
5.2
Consistency with exhaustive search and integration
The exact values of the three voter model have three independent verification paths.
The first step is to sum the set sizes in equation (5.4), and the main script adds them
up item by item using a Fraction; The second point is the polynomial integration of
equation (5.2). The main script expands the polynomial into a coefficient dictionary
and integrates it item by item, while the independent script performs nested
one-dimensional integration in the order of z, y, and x; The third rule is to exhaustively
search for all preference profiles of n=3, 4, and directly check whether there is a
Condorcet winner for each profile. Three paths give 17/54 and 17/18 at n=3, and 2/9
and 8/9 at n=4; The first two paths from n=5 to 8 are consistent. The scale of
exhaustive search has grown rapidly: the number of profiles with n=5 is already (120) ^
3=1728000, and the number of profiles with n=6 is (720) ^ 3=373248000. Therefore,
for n ≥5, exhaustive search will no longer be conducted, but will be carried out by the
integral formula and finite sum formula. This division of labor is written into the script:
the main script runs equation (5.4) simultaneously with polynomial integration and
asserts equality for n=2 to 8; Independent scripts run nested integrals on n=2 to 8;
Exhaustion only runs on n=3,4.
From a combinatorial perspective, equation (5.4) represents "grouping candidates based
on the number of candidates ranked above a for each of the three voters, and then
selecting sets that do not intersect within each group". The denominator C (N, t1) C
(N, t2) C (N, t3) comes uniformly from each set at a given size; Molecular N!/(t1! T2!
T3! (N −t1 −t2 −t3)! ’ )From dividing N candidates into four categories: belonging
only to T1, belonging only to T2, belonging only to T3, and not belonging to any of
them. The absence of pairwise conditions excludes categories that belong to two or
three sets, leaving only these four categories for classification. If the phrase ’at least two
voters ranked above a’ is relaxed to ’at least k’, then N candidates need to be divided
into more categories and threshold conditions need to be applied to categories that
belong to multiple sets; This is precisely why equation (5.4) cannot be directly applied
to situations with four or more voters.
6
Sharp boundary construction covered by 6-dimensional
normal weight Pareto
This section constructs a sharp boundary family covered by positive weighted scalars in
any dimension d ≥3. In the two-dimensional case, the points on a strictly convex chain
can achieve ceil (s/2) by alternating parity, because a support line can hit at most two
points at a general position; A supporting plane in three dimensions can hit at most
three points at a general position, and the lower bound ceil (s/3) is given. The question
is whether each support plane can hit exactly three points and cover all points. This
article uses a three-point cluster on a horizontal circle and a height parabolic surface to
maximize the positive weight and minimize the Euclidean distance to the center of the
circle. Then, the center of the circle at a general position is used to exclude the four
22
point common circle and the three point collinearity, resulting in the implementation of
k=ceil (s/3); For s=3k. Higher dimensions are embedded by fixing additional
coordinates.
First, simplify the positive weight scalar into a geometric problem. In R ^ 3, point p=
(x, y, z) is located on the parabolic surface z=C-x ^ 2-y ^ 2, with a positive weight w=
(u, v, t) and t>0. then
w·p=ux+vy+t(C−x^2−y^2)=tC−(t/4)[(2x−u/t)^2+(2y−v/t)^2]+(u^2+v^2)/(4t). (
’6.1’ )
Therefore, after fixing w, maximizing w · p is equivalent to minimizing the Euclidean
distance from (x, y) to point (u/(2t), v/(2t)). So the positive weight direction in three
dimensions (normalized t=1) corresponds one-to-one with the center of the circle on the
plane; A set of points covered by a positive scalar is exactly the points within a circle
(with a radius equal to the distance from the circle to the nearest cluster point, or on
the circle if they are the smallest in parallel). If the three points of each cluster are
placed on the same circle, the minimum distance between the centers of the clusters is
the radius r, and if all the points of other clusters are outside the circle, the weight
strictly maximizes these three points. If no center can cover four points, then at most
three points can be covered at a time.
Lemma 6.1 (General Position Center Family) For any k ≥1, there are k centers c_1,...,
c_k ∈R ^ 2 and radius r>0, such that there are three points on each circle with c_j as
the center and r as the radius, and the distance from each point to its center is strictly
smaller than the distance to the other centers. Additionally, any three points are not
collinear and any four points are not concentric.
[Proved]
The meaning of saving: Any k equal radius circles can be constructed in a plane, with
three points taken for each circle, and the distance from each point to the center of the
circle is strictly less than the distance to other centers, while maintaining a general
position/easily misunderstood as: assuming that points on multiple circles will
inevitably produce three point collinearity or four point collinearity.
prove. Take r=1 and T>1 to be large enough that the distance between any two centers
c_j=(Tj, Tj ^ 2) (j=1,..., k) is greater than 3. So the entire circle with c_j as the center
and 1 as the radius falls within the normal range and does not intersect with each other.
Select angles cluster by cluster and point by point as follows: Take point p2 {j, s}=
c_j+(cos θ _ {j, s}, sin θ _ {j, s}) on circle C_j. Let the previously selected point set
be X_0; When selecting a new point p_ {j, s}, avoid the following finite number of bad
angles: (a) angles that coincide with existing points in X_0; (b) The angle at which the
new point is collinear with any two different points in X_0; (c) The angle at which the
new point falls on the circle determined by any three non collinear points in X_0.
These conditions each only give a finite number of bad angles: a straight line passing
through two fixed different points intersects with a circle Cj at most at two points; A
circle passing through three non collinear fixed points intersects at most two points with
Cj, unless the circle is already Cj, which is impossible - when selecting points on Cj,
there are at most two selected points from the same cluster on Cj, and the distance
between points from other clusters to cj is at least 3-1>2>1, which is not on Cj.
Therefore, all three fixed points cannot be on Cj. If three fixed points are collinear, then
no circle passes through them, and the corresponding bad angle is empty. Therefore,
each step can exclude at most a finite number of angles, while the circumference has an
infinite number of points. Therefore, all 3k points can be selected sequentially, and the
23
selected points are different from each other, any three points are not collinear, and any
four points are not concentric.
Finally, verify the distance condition. The distance between the centers of clusters is
greater than 3, and the distance from each point to its center is 1. Therefore, the
distance from any point of cluster j to another center c_l is at least | c_jc_1 | −
1>2>1; The distance from this point to any point in the cluster where c_l is located is
at least | c_jc_1 | −2>1. Therefore, the distance from c_j to all three points in this
cluster is 1, strictly less than the distance to any point in other clusters. Certificate
completed.
For concretization, the main script selects the center points (20003950) and (13002850)
with k=2, and then takes (3500900) when k=3. The offset vectors are (5,0), (-3,4), and
(-3, -4), that is, r=5. The inspection result is that in the nine point configuration with
k=2 and k=3, the number of collinear three points is 0, and the number of collinear
four points is 0; For each cluster, the weight w_j=(2X_j, 2Y2j, 1), and the inner
product of the three points in this cluster is strictly greater than the inner product of
any point in the other clusters. Table 7 records this reading.
Table 7: Explicit Verification of the Three-Dimensional Positive-Weight Coverage Structure
k
Points s
Collinear triples
Concyclic
quadruples
Cluster-weight
coverage
Conclusion
2
6
0
0
Yes
covsup = 2
3
9
0
0
Yes
covsup = 3
Theorem 6.1 (Sharp bounds covered by high-dimensional positive weight Pareto; L3;
Proven, F-i) For any d ≥3 and k ≥1, there exists P ⊂R ^ d such that | P |=s=kd, and
Par(P)=Supp(P)=P, ( ’6.2’ )
cov_sup(P)=k=ceil(s/d). ( ’6.3’ )
[Proved]
The meaning of saving: For any d ≥3 and k ≥1, there are kd points that cause the
Pareto set, positive weight support set, and origin set to coincide, and the positive
weight coverage number is exactly k=ceil (s/d)/, which is easily misinterpreted as: only
providing the upper bound of coverage and ignoring the lower bound of each weight at
most d support points.
prove. The following applies uniformly to any d ≥3 and k ≥1; When d=3, it is the
case of the circular family in Lemma 6.1. Take the bottom space R ^ (d-1), let the
radius r=1, and take k centers c_j=10j (1,..., 1) ∈R ^ (d-1) (j=1,..., k). The
coordinates of each center must be at least 10, and the distance between any two
centers must be 10 | j-l | √(d-1)>3. Select d points one by one on each sphere S j={x
∈R ^ (d −1): | x −c_j |=1}: let the previously selected point set be X_0, and when
selecting a new point x ∈S j, avoid the existing points in (i) X_0; (ii) Affine packages
of at most d-1 points in X_0 (with a dimension of at most d-2, and the intersection
with S2j is a true subset); (iii) The sphere determined by any d affine independent
points in X_0 (this sphere is not equal to S2j, as it contains at most d-1 points
previously selected for the same cluster, and the distance between points from other
clusters and c_j is greater than 3-1>1 and not on S2j); The intersection of two different
spheres is still a sphere or an empty set with a dimension of at most d −2. These true
subsets are all zero test subsets of the sphere, which are finite and still zero test sets,
and cannot cover the sphere. Therefore, d points can be selected point by point for each
24
cluster; The set of all kd bottom space points obtained is X. According to the selection
method, any d points in X are affine independent, and any d+1 points are non
spherical; D points in each cluster are located on the same surface as S j; Due to | x-c_j
|=1, each point and coordinate in X should not be less than 10-1=9>0; And for j̸ = l
and x ∈C_l, | x-c_j | ≥| c_j-c_l | −1>3>1. Take C>1+x_ {x ∈X} | x | 2, let p (x)
=(x, C −| x | 2) ∈R ^ d, P={p (x): x ∈X}, then | P |=kd=s.
According to the identity w · p (x)=C+| z | 2 −| x −z | 2 (w=(2z, 1)), taking z=c_j
yields a positive weight w_j=(2c_j, 1), because the coordinates of c_j are all positive.
It takes a constant value C+| c_j | 2 −1 on cluster C_j; For x ∈C_l (l̸ = j), | x-c_j
|>1 exists, therefore w_j · p (x)<C+| c_j | 2 −1. Therefore, the maximum point set of
w_j is exactly C_j, with k positive weights covering P, so cov_Sup (P) ≤k.
Conversely, any strict positive weight w=(u, t), where t>0; If z=u/(2t), then the
maximum point set of w is the set of points in X that reach the minimum distance from
z to z. These points are all on a sphere with z as the center and the minimum distance
as the radius (at most one point when the minimum distance is 0), and there are no d+1
points on the same sphere in X, so each positive weight can maximize at most d points.
Covering s=kd points requires at least ceil (kd/d)=k positive weights, so cov_stup (P)
≥k; Combining the upper bound, cov_Sup (P)=k=ceil (s/d), which is equation (6.3).
Final proof formula (6.2). If p (x) is maximized by a positive weight w, and another p
(y) satisfies that p (y) is not inferior to p (x) on a coordinate by coordinate basis and at
least one coordinate is strictly better, then w · p (y)>w · p (x), which is contradictory;
So Supp (P) ⊆Par (P) ⊆P. On the other hand, for any x ∈X, since the coordinates of
x are all positive, the weight w=(2x, 1) is strictly positive, and w · p (y)=C+| x | 2 −|
y −x | 2, the strict maximum value C+| x | 2 is taken at y=x, so p (x) ∈Supp (P). So
P ⊆Supp (P) ⊆Par (P) ⊆P, that is Par (P)=Supp (P)=P.
Finally, ceil(s/d)=ceil(kd/d)=k; When k=1, the above construction only has one cluster
and d points, and the lower and upper bounds still give cov_stup (P)=1. Therefore, for
any d ≥3 and k ≥1, there exists a P that satisfies equations (6.2) and (6.3).
The construction of Theorem 6.1 only applies to the case where s=kd, where the
number of points is exactly an integer multiple of the dimension. It does not claim to
give an exact value of cov_Sup (P)=ceil (s/d) for any s ≥d; Is the coverage of s
generally equal to ceil (s/d), or at least when it can be reached, still listed as an open
boundary in Section 8. This limitation comes from the construction method itself: each
cluster of three points corresponds to a circle in three dimensions, and s=3k is required
to allocate the entire cluster; If s is not a multiple of three dimensions, the placement of
remainder points needs to be handled separately. High dimensional embedding
multiplies the number of points by k, so the number of achievable points in d dimension
is a multiple of d.
Compared with two-dimensional, the gap caused by dimensionality can be seen. The
s-point on a two-dimensional strictly convex chain corresponds to the supporting line in
the positive weight direction. Generally, each line can hit at most two points at a
certain position, and the lower bound of the coverage is ceil (s/2). Alternating odd and
even points can be achieved. In three-dimensional and above dimensions, the support
surface can hit at most three points, and the lower bound of the coverage number is
reduced to ceil (s/d) (where the support hyperplane in d-dimension can hit at most d
general position points). Theorem 6.1 proves that this lower bound is tight for all s=kd.
The ratio of coverage to point count is about 1/2 in two dimensions, and can be
reduced to 1/d in high dimensions, approaching 0 as d increases; This indicates that
25
’positive weight scalar compression’ is stronger in high dimensions than in two
dimensions. At the same time, the number of hits on the support surface and the size of
the Pareto front remain unchanged (all points are Pareto optimal and supported by
positive weights), thus compressing the high-dimensional capacity from the support
surface rather than sacrificing boundary points.
6.1
Explicit Parameters, Distance Conditions, and Verification Methods
The proof of Lemma 6.1 provides existence, and the cluster-parameter list shows the
explicit parameters actually used by the main script. To avoid confusion with the
parabolic center in the proof, the script uses three sets of integer centers with a fixed
radius r=5, and three offset vectors (5,0), (-3,4), and (-3, -4), all of which are at a
distance of 5 from the center. The squared distances between the centers of the three
groups of circles are 1700000, 11552500, and 8642500, respectively. The distances are all
greater than 15=3R, satisfying the distance condition of the lemma. The corresponding
positive weights are (40007900,1), (26005700,1), and (70001800,1), and all three
coordinates are strictly positive.
Three Clusters of Center Points and Positive Weights Used in the Main
Script
Cluster j; Center (X_j, Yj); Offset vector; Zhengquan w_j
1; (2000,3950); (5,0); (4000,7900,1)
2; (1300,2850); (−3,4); (2600,5700,1)
3; (3500,900); (−3,−4); (7000,1800,1)
The offset vectors of the three clusters in the cluster-parameter list are (5,0), (-3,4), and
(-3, -4) in order, and their distances to their respective centers are all r=5. The
verification content is divided into three items: firstly, if any three points in the nine
points are not collinear, the main script will use an integer determinant to determine,
and the reading collinel_triples=0; Secondly, if any four points are not concentric, the
main script uses the determinant of the four point circle to determine, with the reading
concyclic_quads=0; Thirdly, for each cluster weight w_j, the inner product of the three
points in this cluster is strictly greater than the other six points, and the reading
clusterw_eights_ok=True. The independent script uses point to center distance sorting
and circle equation discrimination recalculation, which also yields 0 collinearity at three
points and 0 collinearity at four points. The judgment of both scripts only uses integer
operations without floating-point tolerance.
The explicit parameters are different from the parabolic center in the lemma proof, but
this does not affect the theorem: the lemma guarantees the existence of a general
position center, and the script selects one set of integer coordinates that satisfy the
distance and general position conditions; The role of verification is to place existence
statements on limited data that can be checked. For embeddings with d>3, the script
does not separately enumerate high-dimensional points, but checks the inner product
formula w · p=w ’· (x, y, z)+P _ {i=4} ^ d_w_i, where the latter term is a point
independent constant, so that the high-dimensional coverage is equal to the
three-dimensional coverage; This verification is a symbolic identity and does not require
enumeration by dimension.
From a geometric perspective, the objective function of a parabolic surface with a
positive weight w=(2x_0, 2y_0,1) is truncated on the isosurface to form a circle
centered on (x_0, y_0): w · p is equal if and only if the horizontal distance from p to
26
(x_0, y_0) is equal. Therefore, a point that maximizes positive power simultaneously
must be located on the same circle centered on (x_0, y_0), and the interior of the circle
(where the radius is strictly smaller) must not contain any other points in the point set.
Construct a circle where each cluster has three points and all other clusters’ points are
outside the circle, so that the weight corresponding to the cluster center strictly
maximizes the three points of the cluster; Any four points across a cluster are not
concentric, so it is impossible for any positive weight to maximize all four points
simultaneously. The general position condition further excludes the collinearity of three
points, so that the degradation of circles and lines does not occur. Therefore, each
positive weight can hit up to three points at most; Covering s=3k points requires k
directions to close the sharp boundary.
7
Closed form and maximum concept count characterization of
the total number of 7 formal background concepts
This section presents three counting results: the closed form for the total number of
concept associations in all n × m backgrounds, the maximum number of concept
associations in n × n backgrounds with equal sign families, and the equal sign family
count for the maximum number of concept associations in rectangular n × m
backgrounds.
First, fix a concept (A, B). It becomes the concept of background K if and only if A ’=
B and B’=A. Equivalently, matrices are all one on A × B; Each row outside of A
cannot be exactly one on B (otherwise the row belongs to B ’, strictly greater than A);
Each column outside of B cannot be all one on A (otherwise the column belongs to A ’,
strictly greater than B); The remaining submatrix (G \ A) × (M \ B) is arbitrary. If
the number of rows in the last block is denoted as n-a and the number of columns is
denoted as m-b, then the free block has (n-a) (m-b) grids, contributing 2 ^ (n-a) (m-b)
types. The constraint on each row outside of A is that the value of the row at position b
of B cannot all be 1, there are 2 ^ b −1 types, and each row is independent,
contributing (2 ^ b −1) ^ (n −a). Make the same contribution (2 ^ a −1) ^ (m −b)
for each column outside of B. Finally, sum the number of choices for A and the number
of choices for B.
Theorem 7.1 (closed form for the total number of associations between formal
background concepts; L3; Proven, F-i) states that T (n, m) is the sum of the number of
concepts in all 2 ^ (nm) n × m Boolean matrix backgrounds. then
T_(n,m)=Σ_{a=0}^{n}Σ_{b=0}^{m} C(n,a)C(m,b)(2^a−1)^(m−b)(2^b−1)^(n−a)
2^((n−a)(m−b)), ( ’7.1’ )
The agreement is that 0 ^ 0=1. Equation (7.1) can also be written in vectorized form:
the extension size a and connotation size b of each concept are counted in blocks, the
intra block constraints are independent of each other, and the inter block constraints
are separated by the all one submatrix and the "not all one" condition.
[Proved]
The meaning of saving: The total number of concepts in the background of all n × m
Boolean matrices, denoted as T {n, m}, has an explicit closed form, which is obtained
by counting the closure pairs corresponding to each subset of objects. It can be easily
misinterpreted as: taking the average as the number of concepts in each background, or
27
confusing the number of concepts with the total number of closed sets.
prove. Fixed A ⊆G, | A |=a, B ⊆M, | B |=b. Consider a matrix that satisfies A ’=B
and B’=A. A ’=B consists of two layers: A × B is all one; For each m B, the presence
of g ∈A in A renders gIm invalid, meaning that A is not all 1 on column m. B ’=A also
contains two layers: A × B is all one; For each g A, the presence of m ∈B in B renders
gIm invalid, meaning that the row is not entirely 1 on B. A × B all require only one type
of filling. The filling of rows n-a outside of A on B is independent of each other, with 2
^ b possibilities for each row. Removing one of the all ones yields (2 ^ b-1) ^ (n-a); The
filling of columns m-b outside of B on A is independent of each other, and each column
has 2 ^ a possibilities. Removing one of all ones yields (2 ^ a-1) ^ (m-b). The
remaining block (G \ A) × (M \ B) is independent of the above conditions, and each
lattice is arbitrary, contributing 2 ^ ((n-a) (m-b)). The multiplication of three parts is a
fixed number of concept matrices (A, B). There are C (n, a) and C (m, b) options for A
and B, respectively. Sum them up to obtain equation (7.1). When a=0 or b=0, 2 ^ a −
1 or 2 ^ b −1 may be 0. Explain the empty product as 0 ^ 0=1. Certificate completed.
Table 8 provides several values of T (n, m) for n and m. The verification method of the
main script is to calculate the number of concepts one by one for all n × m matrices
and sum them up, which is suitable for scales with a total grid size nm ≤16;
Simultaneously, use equation (7.1) to directly sum up, and the two are consistent for
each scale. The independent script is changed to enumerate all closed sets based on
attribute side closures, and the property of "the number of closed sets equals the
number of concepts" is used to sum them up to obtain the same set of numbers.
Table 8: Total Concept Associations in Formal Contexts: Formula and Enumeration Values
n
m
Matrices 2nm
Closed form T(n, m)
Enumerated value
1
1
2
3
3
2
2
16
39
39
2
3
64
187
187
3
3
512
1977
1977
3
4
4096
18943
18943
4
4
65536
386463
386463
The value of 4 × 4 in Table 8, 386463, is the sum of the number of concepts in all 65536
4 × 4 backgrounds, with an average of approximately 5.897 concepts per background.
This number is also the sum of the bucket multiplied by the bucket value in the next 4
× 4 distribution table; The distribution table and the total table are cross checked in
the script, and any error in one bucket will destroy the total sum. The 18943 of 3 × 4
and the 386463 of 4 × 4 were both recalculated matrix by matrix using independent
scripts with attribute side closures, and the results were consistent.
Now turn to the extreme value. For an n × n background, the support for notation m is
denoted as S m={g ∈G: gIm}. A set of objects A ⊆G is a closed set if and only if A
equals the intersection supported by several columns: A=A ”=∩_ {m ∈A ’} S2m.
Therefore, all closed sets are exactly the closure systems generated by the set
intersection of the support families {S1,..., S2n}, and the number of concepts is equal to
the number of sets in the closure system. The cardinality of any set intersection closure
is at most 2 ^ n (the number of all subsets of G), so the number of concepts is at most
2 ^ n. To achieve 2 ^ n, each subset must be a closed set; Specifically, each residual
atom G \ {g} must be a closed set. The following proof proves that each closed set of
28
residual atoms requires a column of support exactly equal to it, and these columns
cannot be repeated, thus fully characterizing the equal sign family.
Theorem 7.2 (Characterization of Maximum Concept Number and Equal Sign Family;
L2/L3; Proved, F-i) The number of concepts of background K in any n × n form | B
(K) | ≤2 ^ n. The equal sign holds if and only if the column support of n columns is
exactly all n residual atoms G \ {g} (g ∈G), that is, each column has exactly one zero,
and the rows where these zeros are located are different from each other; The order of
the columns is arbitrary. Therefore, there are exactly n! Numbered n x n backgrounds
that reach 2 ^ n concepts. The minimum concept number 1 is only achieved by a
matrix of all ones.
[Proved]
The meaning of saving: The maximum number of background concepts for n x n is 2 ^
n, and the equal sign is only when n columns contain all n distinct residual atoms. The
number of labeled backgrounds that reach the equal sign is n!/It is easy to
misunderstand as: treating backgrounds with columns that can be repeated or contain
unit columns as equal signs.
prove. The upper bound 2 ^ n has been proven. If K reaches 2 ^ n, then each subset is
a closed set. Take any g ∈G and consider the remaining atom G \ {g}. It is a closed
set, so there exists a column set J ⊆[n] such that G \ {g}=∩_ {m ∈J} S2m. Because
g is not in the intersection, there exists m ∈J that makes g S m. Also G \ {g} ⊆S2m,
therefore S2m ⊆G \ {g}; Combining g S m, S m=G \ {g}. Therefore, each remaining
atom must appear in a certain column support. There are n residual atoms and n
columns in total, so the column support mapping m 7→S m is a surjective mapping
from n columns to n residual atoms, thus it is a bijective mapping; So each column has
exactly one zero, and the rows where the zero is located are different from each other.
Conversely, if the column support of n columns happens to be all residual atoms, then
any subset A ⊆G can be written as the intersection of column support: A=∩_ {g A}
S {m (g)}, where m (g) is the column supported by G \ {g}; When A=G, take empty
handed. Therefore, each subset is a closed set with a concept count of 2 ^ n. The
configuration of column support as a residue atom is equivalent to selecting a unique
zero row for each column, where each column corresponds to an arrangement of n!
Labeled backgrounds. If the number of concepts is 1, then the closure system only has
G; at this point, any column support is equal to G (otherwise, intersection produces a
smaller closed set), so each column is all 1, and the background is an all one matrix.
Certificate completed.
Theorem 7.3 (Maximum number of concepts and equal sign family count for rectangular
background; L3; Proven, F-i) Let n ≥1, m ≥1, and K be an n × m form background.
If m<n, then | B (K) | ≤2 ^ m<2 ^ n; If m ≥n, then | B (K) | ≤2 ^ n, and the equal
sign holds if and only if the column support sequence of column m contains all n
residual atoms G \ {g} (g ∈G) as elements (allowing other columns to be arbitrary).
When m ≥n, the number of labeled n × m backgrounds that reach 2 ^ n concepts is
M(n,m)=Σ_{i=0}^{n} (−1)^i C(n,i)(2^n−i)^m. ( ’7.2’ )
Specifically, when m=n, M (n, n)=n! Consistent with the equal sign family count in
Theorem 7.2; When m<n, the value of equation (7.2) is 0.
[Proved]
The meaning of saving: When m<n, the number of concepts in the n × m background
is at most 2 ^ m, and when m ≥n, it is at most 2 ^ n; the equal sign is only when the
column support sequence contains all n residual atoms/easily misread as: reading the
29
equal sign condition when m ≥n as the first n columns are exactly the arrangement of
residual atoms, ignoring the arbitrariness of the remaining columns.
prove. The closed set of any background is a series of intersections supported by
columns, so the closure system is generated by m column supports. The maximum
number of closed sets is the number of different intersections that can be generated by
m generators under intersection operation, that is, at most 2 ^ m. When m<n, 2 ^
m<2 ^ n, the upper bound is established. When m ≥n, the proof of Theorem 7.2 is the
same: if the number of closed sets reaches 2 ^ n, then each residue atom G \ {g} must
be a closed set, and therefore must be equal to some strand support S2 j (because
residue atoms are irreducible generators: if G \ {g}=∩_ {j ∈J} S2 j, taking g /∈S2 j
gives S2 j ⊆G \ {g}, combined with G \ {g} ⊆S2 j gives an equal sign). Therefore, all
n remaining atoms appear in the column support sequence.
Conversely, if the column support sequence contains all n residual atoms, then any
subset A ⊆G can be written as A=∩_ {g A} S {j (g)} (taking an empty intersection
when A=G), so each subset is a closed set with 2 ^ n concepts, reaching the upper
bound.
Counting equation (7.2) is used for inclusion exclusion: treating m numbered columns
as a sequence of length m with values from 2 ^ n possible subsets; Require n specific
residual atoms to appear at least once each. If the event Eeg is’ the residual atom G \
{g} does not appear ’, then | Eeg |=(2 ^ n −1) ^ m, and the number of sequences in
which any i specified residual atoms do not appear is (2 ^ n −i) ^ m; Equation (7.2) is
derived from inclusion exclusion. When m=n, a sequence of length n must contain n
different special values, and each position must take exactly one special value without
repetition, so there are a total of n; It can also be directly obtained from the finite
difference identity with equation (7.2) being zero when m<n. Certificate completed.
Theorem 7.3 extends the "square equal sign family" of Theorem 7.2 to any rectangle: as
long as the number of columns is not less than the number of rows, the maximum
number of concepts is still 2 ^ n. The equal sign condition only requires that all n
remaining atomic columns appear, and the remaining columns can be repeated or
supported arbitrarily. This result provides a complete count of the "generator
redundancy" of concept lattices: a background with n necessary redundant atomic
columns, even if additional columns are added, will not increase the number of concepts
and will only cause column redundancy. the equality-family list lists the M (n, m)
values for four small-scale n and m, which are consistent with the direct calculation in
equation (7.2); 2, 6, and 24 of m=n are equal to 2 respectively! , 3!, 4!.
Count of Equality Families with Maximum Rectangular Concept Number
Compare the following items one by one: ’n, m, maximum number of concepts,’ M(n,m)
".
2; 1; 2^1=2; 0
2; 2; 2^2=4; 2
2; 3; 2^2=4; 18
2; 4; 2^2=4; 110
3; 3; 2^3=8; 6
3; 4; 2^3=8; 156
4; 4; 2^4=16; 24
The maximum number of concepts with n=2 and m=1 in the equality-family list is 2
(not 4), because a column can generate at most two different intersections: the empty
set is supported by that column; Equation (7.2) gives 4 −6+2=0, indicating that no 2
30
× 1 background can achieve 2 ^ 2=4 concepts, which is consistent with the statement ’2
^ n cannot be achieved when m<n’. The value of M (2,3)=18 for n=2 and m=3 is the
same as the one-sided count of 18 for q=3 in B2 in Table 1. This is not a coincidence:
the necessary and sufficient condition for the number of concepts to be 4 in a 2 × 3
background is that the two rows of concepts correspond to two residual atoms, and the
minimal background on the standard object side is exactly equivalent to a column
support containing two residual atoms; Two types of counting obtain the same number
from both the object side and the attribute side, forming an internal cross check.
The equal sign family of Theorem 7.2 has an intuitive explanation: if n columns of an n
× n background each have a missing 1 in a unique row, and the positions of the gaps
are different from each other, then the column supports exactly n residual atoms, and
their intersection generates all 2 ^ n subsets. If two columns are missing 1 in the same
row, one remaining atom cannot be used as a column support, and the closure system is
missing one generator; If there are two or more missing 1s in a column, the column
support is not a residual atom and cannot generate the corresponding residual atom. So
the ’maximum number of concepts’ is equivalent to’ each column is exactly missing one
1 and the gap is filled to all rows’.
The distribution of concept numbers in a 4x4 background can be fully surveyed. In all
65536 4x4 matrices, the values of concept numbers range from 1 to 16, but buckets 11,
13, 14, and 15 are empty; The maximum buckets are 6 and 7, with 17640 and 8784
backgrounds respectively; The smallest bucket 1 has only one background (all one
matrix), while the largest bucket 16 has 24 backgrounds, which is exactly 4! =24,
consistent with Theorem 7.2. the distribution list provides the complete distribution;
The main script is enumerated by row closure, and the standalone script is enumerated
by column closure. The two distributions are the same bucket by bucket, with a total of
65536.
Complete Distribution of 4 × 4 Background Concept Numbers
Number of concepts k; Number of backgrounds; Proportion of all 65536
1; 1; 0.000015
2; 225; 0.003433
3; 2500; 0.038147
4; 9650; 0.147247
5; 15864; 0.242065
6; 17640; 0.269165
7; 8784; 0.134033
8; 6936; 0.105835
9; 2304; 0.035156
10; 1320; 0.020142
11; 0; 0
12; 288; 0.004395
13; 0; 0
14; 0; 0
15; 0; 0
16; 24; 0.000366
The proportions in the distribution list are truncated to six decimal places, so the sum
of the proportions in each row is slightly less than 1; Only integer counting is used for
judgment, not floating-point ratios. The distribution table has two readable structural
information: firstly, the concept numbers 11, 13, 14, and 15 are empty, indicating that
31
the size of the closure system is not continuously distributed on a 4 × 4 scale; Secondly,
the bucket size of concept number 16 is 24, which is exactly equal to the n! Prediction
of Theorem 7.2, and all 24 backgrounds are matrices with one 1 missing from each
column and four rows traversed by the gap. The bucket with concept number 12 has
288 backgrounds, which are only four closed sets away from the full concept.
Structurally, these backgrounds correspond to the case of three columns of residual
atoms plus one column missing two 1s, or equivalent generator degeneracy; This is just
observation, not listed as a theorem.
8
Theorems: Dependency, Localization, and Open Boundaries
This section first presents the dependency relationships and proof tools between eight
theorems, then locates them with classical results in external literature, and finally lists
the unresolved boundaries. Table 9 summarizes the core tools, dependencies, and
complex calculation methods for each theorem.
Table 9: Dependence and Verification of the Main Theorems
Theorem
Core tools
Dependency
Verification method
3.1
Join/meet-irreducible decomposition
Object-concept join
generation
Small-lattice enumeration
3.2
Inclusion-exclusion; calibrated
bijection
Theorem 3.1
Enumerate four lattices by q
4.1
Inversion-set symmetric difference;
insertion induction
Three-order contribution
classes
m ≤6 full; m = 7, . . . , 10 induction
5.1
Beta integrals; polynomial expansion
Independence of three voters
n = 3, 4 full; n = 5, . . . , 8 integrals
6.1
Paraboloid reduction; circle geometry
General-position Lemma 6.1
Coordinate check, k = 2, 3
7.1
Block counting of all-one submatrices
Equivalent concept
conditions
Full matrix enumeration, nm ≤16
7.2
Coatoms and intersection-generated
closed sets
Definition of closed sets
Full distribution check, n = 4
7.3
Forced coatom columns;
inclusion-exclusion
Equality case of Theorem 7.2
Formula check, n = 2, m = 1, . . . , 4
Dependency relationships are unidirectional: Theorem 3.2 is the standard form of
Dependency Theorem 3.1; Theorem 4.1 and Theorem 5.1 are independent of each other;
Theorem 6.1 is independent of the other sections; Theorem 7.2 only uses the basic fact
of closed set intersection generation, which is independent of the count closed form in
Theorem 7.1 in terms of proof, but matches each other in terms of the total number of 4
× 4 readings. There is no theorem that relies solely on the conclusion of another, so the
proof of any one theorem can be independently reviewed; This is also the structural
basis for the "dual path complex calculation" to locate problems item by item.
The positioning of classic literature is as follows. The finite lattice representation
theorem and the standard theory of join -/meet irreducible elements can be found in
Birkhoff [1] and Davey Priestley [3]; The basic definition of formal concepts, closure
operators, and standard background can be found in Ganter Wille [2]. Theorems 3.1
and 3.2 in this article deal with the "one-sided minimum" layer in the representation
theorem: when the number of objects is fixed to the number of join irreducible elements,
the object concept is locked, the attribute column is marked by lattice elements, and
must cover meet irreducible elements; The counting equation (3.2) is a direct inclusion
exclusion under this structural constraint, and a closed form of the same type has not
yet been seen in the literature. The Kendall distance used in Theorem 4.1 is defined by
32
Kendall [7]; The triangle inequality and parity of the three order distance are common
necessary conditions in distance geometry. The contribution of this paper is to provide
an explicit construction of sufficiency along with twelve small-scale exceptions, and
obtain a closed form for quadruple counting. The Condorcet probability background of
Theorem 5.1 can be found in Gehrlein [8]; The fixed candidate integral formula and
finite sum formula for any n of the three voters include 8/9 with n=4 in the unified
formula, and the finite sum can be directly calculated using exact rational numbers.
The multi-objective scalar coverage of Theorem 6.1 can be found in Ehrgott [6]; The
supporting surfaces and general positions of convex polyhedra can be found in Gr ü
nbaum [4] and Ziegler [5]; The contribution of this article is to construct a sharp
boundary family with s=kd for any d ≥3, so that the Pareto front, positive weight
support set, and point set coincide. Theorems 7.1 and 7.2 use finite set intersection
closure and binomial counting, as described in Stanley [10]; Erd ő s – Szekeres [9] is a
classic source of monotonic sub column and ordered structures. The three order
distance in Section 4 and the matrix counting in Section 7 of this paper are both precise
counts of finite combination structures, consistent with the extremum spirit in [9].
the reference-anchor list corresponds the eight main theorems with directly related
classical literature anchor points one by one, and lists the verifiable content provided in
this paper’s proof. The "difference types" in the table only distinguish six categories:
structural completion, exact counting, sufficiency construction, closed form expression,
geometric construction, and extreme value characterization, and do not claim that there
are no relevant fragments in the literature; The exact boundaries of each theorem are
based on the statements and proofs in the main text, and should be cited along with
the assumptions.
Correspondence between Main Theorems and Reference Anchors
Theorem; Classic anchor point; The verifiable content provided in this article; Type of
difference
3.1; Birkhoff [1], Ganter–Wille [2]; Object concepts correspond one-to-one with J (L);
Columns are marked by grid elements; Meet - Irreducible coverage criteria and
redundant column deletion; Structural completion
3.2; Ganter–Wille [2], Stanley [10]; Fixed label closed form N_L (q); When q=m, there
are m! Standard backgrounds; Accurate counting
4.1; Kendall [7]; α. The sufficiency of feasible domains for β and γ coordinates; Twelve
exceptional witnesses; Quadruple count C (C+3,3); Sufficiency construction
5.1; Gehrlein [8]; Fixed candidate triple integral and five term finite sum; The exact
rational value of any n; Closed expression
6.1; Ehrgott [6], Grünbaum [4], Ziegler [5]; S=kd construction; Pareto frontier, positive
weight support, and coverage number simultaneously take sharp bounds; Geometric
Construction
7.1; Stanley [10]; The closed form of the total number of concepts partitioned by the
entire submatrix; Accurate counting
7.2; Ganter–Wille [2], Birkhoff [1]; The necessary and sufficient conditions for the equal
sign of the upper bound 2 ^ n; N! Equal sign family backgrounds; Extreme value
characterization
7.3; Birkhoff [1], Stanley [10]; The maximum number of concepts in a rectangle equals
the family count M (n, m); When m<n, the upper bound is 2 ^ m; extreme value count
Open boundaries can be classified according to theorems as follows.
Firstly, the counting of extremely small backgrounds on one side has been solved, but
33
there is still an unfinished task in the classification of extremely small backgrounds on
both sides: Theorem 3.1 states that when | G |=| J (L) |, the attribute column must
cover M (L), but it does not answer how to classify the inclusion relationship between
redundant columns when | M |>| M (L) |; That is to say, the standard background
obtained by deleting all non meet irreducible columns is unique, but when retaining
additional columns, does the "deletable order" between columns form a unique partial
order structure? Currently, there are only local conclusions that can be deleted column
by column, without overall classification. When both the object side and the attribute
side are extremely small (| G |=| J (L) | and | M |=| M (L) |), the background is unique
in the sense of isomorphism, as demonstrated by Theorem 3.1 and its duality; However,
the count of labeled isomorphic classes with "extremely small objects and non
extremely small properties" is only given by equation (3.2) under a fixed lattice label. If
the automorphism of L is also modulo, the count needs to be summed by Burnside
according to the Aut (L) orbital, which is not elaborated in this article.
Secondly, Theorem 4.1 provides the feasible domain for pairwise distance triplets of
three orders, but the feasible domain for pairwise distance tensors of four or more orders
(i.e. edge labels of a complete graph) is not solved. When there are three orders, each
pair of elements only produces four contributions, which can be reduced to three
coordinates α, β, and γ; When there are k orders, each pair of elements generates 2 ^ (k
−1) patterns of "which orders reverse this pair of elements". The distance tensor needs
to satisfy high-order trigonometric and parity constraints, and the reverse order set
between different elements must be implemented by permutation at the same time. It is
unknown whether the local constraints are sufficient. The inductive construction of the
third order relies on the m −1 increment that only affects one coordinate when
inserting elements. In the fourth order, a single insertion will affect multiple coordinates
simultaneously, and the insertion lemma cannot be directly used.
Thirdly, Theorem 5.1 only deals with three voters. When there are four voters, the
strict majority threshold is 3-1 or 4-0. A fixed candidate winning is still equivalent to
four sets not crossing each other, but the integral becomes a quadruple integral: a single
candidate is allowed to have a membership pattern of "not falling into any set" or
"falling into exactly one set", corresponding to the factor Q _ {i=1} ^ 4 (1-x_i)+P _
{i=1} ^ 4 x_i Q _ {j̸ = i} (1-x_j), and the quadruple unit cube integral is then
calculated to the power of n-1. When there are five or more voters, the threshold
becomes "at most r sets containing the same candidate at the same time" (r=floor
((k-1)/2)), and the event becomes the intersection of the threshold. The points need to
be grouped according to the membership pattern of the set, and the finite sum of items
also increases with the number of voters. The other boundary of the three voter formula
is the preference model: independent uniformity is the assumption of this article; If
voters prefer a one-dimensional distribution based on ideology or have correlations, the
marginal distribution of Ti is no longer given by equation (5.1), and the integral
formula needs to be rewritten.
Fourthly, Theorem 6.1 only implements the number of points where s=kd. For general s
≥d, whether the exact value of cov_stup (P) remains constant as ceil (s/d), or whether
s makes the lower bound unreachable, is an unresolved issue. When s=3k+1 or s=3k+2
in 3D, the supporting plane generally hits at most three points. To maintain the
coverage number ceil (s/3)=k+1, at least one supporting surface needs to hit four
points or make one point a separate surface; The former contradicts the general
position, while the latter requires the point to be a vertex and its normal cone to be non
34
empty. This may be achieved by placing the remaining points near a vertex, but how to
simultaneously maintain Pareto optimality and positive weight support for all points
requires new construction. The same problem with the high-dimensional remainder s
mod d is also open. In addition, positive scalar weights require that the weight
coordinates be strictly positive; If non negative weights or arbitrary sign weights are
allowed, the coverage number will change. The parabolic simplification in this article
holds true when t>0, and the direction of t ≤0 corresponds to the support below the
parabolic surface, which is not within the scope of this article.
Fifth, Theorem 7.1 provides the total number of concept associations, while Theorem
7.2 provides the maximum number of concepts. However, the complete closed form of
the distribution of n × n background concept numbers is still unknown for n ≥5. The
distribution of 4 × 4 is obtained by complete enumeration, with buckets 11, 13, 14, and
15 being empty; 5 × 5 has 2 ^ 25 backgrounds and cannot be directly enumerated by
matrix. It needs to be classified by closed systems or by column supported tracks; At
present, we have not seen a closed form path where the distribution is written as n.
Another related issue is whether the counting of the background as a function of n is a
polynomial when the number of concepts k is fixed; The maximum bucket in the 4 × 4
distribution is at k=6 and 7, but the peak position of n is generally unknown.
Sixth, Theorem 7.3 has already solved the equal sign family count for the maximum
number of concepts in a rectangle, but the question of "what is the function of
background count as n given the number of concepts k" remains unresolved. When m=
n, the background number P_n (k) given the number of concepts k is the distribution
shown in the distribution list; The P_4 (6)=17640 and P_4 (7)=8784 for n=4, but the
2 ^ 25 matrices for n=5 cannot be directly enumerated, and the closed form of P_5 (k)
is unknown. Even if limited to the vicinity of the maximum bucket, there is no general
formula for how k moves with n from 6 to 7. Another related issue is whether P_n (k) is
a polynomial of n when k is fixed; The bucket with the maximum number of concepts 2
^ n in the distribution list is n!, while the bucket with the minimum number of concepts
1 is always 1. Both ends are simple functions, and the rule of the middle bucket is still
unknown. This problem is different from the total quantity formula in Theorem 7.1: the
total quantity only gives P _k k P_n (k), and cannot separate the count of a single k.
Among the above open boundaries, the first four are directly related to the proof tool of
the main theorem in this article, while the last two are more biased towards counting
combinations. This article does not write any open boundaries as negative conclusions;
They are just areas that have not yet been covered by the current proof route.
9
Conclusion
This article presents eight main theorems, covering five directions: minimum
representation of formal background, feasible domain of three order distance, Condorcet
probability of three voters, high-dimensional positive weight Pareto coverage, and
concept counting. Theorems 3.1 and 3.2 state that the entire structure of the minimal
background on the object side is locked by join irreducible elements and meet irreducible
elements, and the counting formula N_L (q) is a direct result of inclusion exclusion;
Theorem 4.1 provides the exact feasible domain of the three order Kendall distance
using three non negative integer coordinates, α, β, and γ. Twelve small-scale exceptions
and interpolation induction work together to achieve sufficiency, and the equidistant
35
maximum and minimum distance floor (2C (m, 2)/3) can be derived; Theorem 5.1
expresses the probability of a three voter Condorcet winner as a polynomial integral
and exact finite sum on a unit cube, where n=4 is consistent with the enumeration of
the 8/9 and 13824 profiles; Theorem 6.1: Construct a sharp family of s=kd for any d ≥
3, such that cov_Sup (P)=ceil (s/d) and all points are simultaneously Pareto optimal
and positively weighted supported; Theorem 7.1 provides a closed form for the total
number of concept associations, Theorem 7.2 characterizes the equal sign family with
the maximum number of concepts, and Theorem 7.3 extends the equal sign family and
counting to a rectangular background and provides a closed form for M (n, m).
All quantitative readings are verified by two independent scripts: the main script runs
for 3.68 seconds and the independent script runs for 1.18 seconds. The seventeen cross
readings are consistent, and the failure count of all finite enumerations is 0. Each
number in the main text can be found in the corresponding file and field in the reading
table and hash table in Appendix A; Each key step in the theorem proof is listed in the
checklist in Appendix B. This article does not write finite enumeration readings as the
main theorem, nor does it write open boundaries as negative conclusions; All entries
marked as’ proven ’rely solely on definitions, lemmas, and explicit constructions.
From the perspective of series convergence, the problems solved in this article focus on
five aspects: "the minimum unit of representation", "the feasible boundary of distance
from the ledger", "the exact probability of most events", "the sharp boundary of
support coverage", and "the extreme form of matrix concepts"; These issues are
independent of each other, yet share the same limited set of combination tools. They
collectively indicate that in finite structures, extremum is often locked by local
irreducible elements or general positional conditions, while counting comes from the
inclusion exclusion or closure system after partitioning the local conditions. The
follow-up work can be carried out along the open boundaries in Section 8, especially the
four-dimensional distance tensor, the Condorcet probability of four voters, and the
high-dimensional positive weight coverage of general points.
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
Theorem 3.1. Theorem 3.1 (Standard Form of Unilateral Minimal Background) Let L
be a finite lattice of at least two elements, K=(G, M, I) be a formal background
satisfying B (K) ∼= L, and ϕ: B (K) →L is an isomorphism. Let j=| J (L) |. Then | G |
≥j. If | G |=j, then the mapping α (g)=ϕ (γ (g)) is bijective from G to J (L), and there
exists a lattice element x_m ∈L (m ∈M) that makes gIm if and only if α (g) ≤x_m.
36
(3.1) And the following three are equivalent: (i) B (K) ∼= L; (ii) The set {x_m: m ∈M}
contains M (L); (iii) The meet closure of the attribute concept in the set {x_m} under
ϕ is equal to L. Furthermore, if m ∈M satisfies x_m M (L), the background obtained
after deleting the column still represents L; deleting all such columns yields the
standard background (J (L), M (L), ≤), whose association is given by j ≤x. So the
minimal background on the object side is uniquely implemented by the standard
background in the sense of isomorphism, with a minimum attribute count of | M (L) |.;
[Proved]; Standard form and counting of extremely small background on one side;
Meaning of preservation: When the number of objects reaches |J(L)|, the bijection from
objects to join-irreducible elements is enforced; all attribute columns are represented by
lattice elements x_m; and deleting columns where x_m /∈M(L) still preserves the same
lattice. / This is easily misinterpreted as: treating a one-sided minimal background as a
two-sided minimal background, or assuming that redundant columns can arbitrarily
alter the object concept.
Theorem 3.2. Theorem 3.2 (Counting of Unilateral Extremely Small Background):
Let L be a finite lattice of at least two variables, n=|L|, j=|J(L)|, m=|M(L)|. Record
N_L (q) as the minimum representation of q labeled attributes on the calibration
object side of L. Then N_L (q)=P _ {i=0} ^ {m} (-1) ^ i C (m, i) (n-i) ^ q. (3.2)
Specifically, when q=m, N_L (m)=m! These m! Backgrounds happen to be the
standard backgrounds given by assigning the elements in M (L) to all m bijections with
labeled attributes; If you forget the attribute labels again, there will only be one
standard background left. Dually, the number of attribute side minima with p labeled
objects is N_L ^ op (p)=P _ {i=0} ^ {j} (-1) ^ i C (j, i) (n-i) ^ p. ( ’3.3’ ); [Proved];
Standard form and counting of extremely small background on one side; Meaning of
“preserved”: The number of representations that are object-side minimal and have q
labeled attributes has an explicit closed-form expression, equal to the number of
functions mapping from |M(L)| attribute concepts to q labels, multiplied by the label
factor. / This is often misinterpreted: repeating attributes is mistakenly taken as
introducing new structures, or the factor arising from object label permutations is
omitted.
Theorem 4.1. Theorem 4.1 (Feasible Region of Three Order Kendall Distance) Let m
≥2 and a, b, and c be non negative integers. There are three linear orders of m
elements with Kendall distances of a, b, and c in sequence, if and only if there are non
negative integers α, β, and γ satisfying equation (4.2) and α+β+γ ≤C (m, 2). (4.3)
Equivalently, a, b, and c satisfy the following three conditions: (a) a+b+c is an even
number; (b) Triangle inequality a ≤b+c, b ≤a+c, c ≤a+b; (c) A+b+c ≤2C (m, 2).
In this situation, α=(a+b−c)/2, β=(a−b+c)/2, γ=(−a+b+c)/2, And the three are
uniquely determined by a, b, and c.; [Proved]; The exact feasible region of a triplet of
three ordered Kendall distances; Meaning of preservation: A triplet of Kendall distances
is feasible if and only if it satisfies the triangular inequalities, the even-sum condition,
and the explicit cone condition expressed by the parameters α, β, and γ. / It is easily
misinterpreted to treat the triangular inequalities and the even-sum condition as
sufficient conditions; when m = 3, partial triplets that satisfy these two conditions
cannot be realized by a triple order.
Theorem 5.1. Theorem 5.1 (exact formula for the winner of Condorcet with three
voters): Let n ≥2 and N=n-1. The preferences of the three voters are independent,
uniform, linear order. Let p-n be the probability of a fixed candidate becoming a
Condorcet winner, and P_n be the probability of the existence of a Condorcet winner.
37
Then p-n=
R
0 ^ 1
R
0 ^ 1
R
0 ^ 1
R
0 ^ 1 (1 −xy −xz −yz+2xyz) ^ N dx dy dz,
(5.2) and P_n=n · p-n. (5.3) Furthermore, let N=n-1, where there is a finite sum p_n
= (1/n^3) Σ_{t1+t2+t3≤N} [N!/(t1! t2! t3! (N−t1−t2−t3)!)] / [C(N,t1) C(N,t2)
C(N,t3)], (5.4) The summation traversal of all non negative integers (t1, t2, t3) is such
that t1+t2+t3 ≤N. According to the polynomial theorem, it can also be written as a
sum of five terms p_n=Σ_{m+i+j+k+l=N} [N!/(m! i! j! k! l!)]·(−1)^(i+j+k)·2^l /
[(i+j+l+1)(i+k+l+1)(j+k+l+1)], (5.5) The sum of all non negative integer quintuples
(m, i, j, k, l) is traversed to make their sum N. Each term of equations (5.4) and (5.5) is
a rational number, so both p-n and P_n are exact rational numbers.; [Proved]; Three
voter majority decision: exact formula for the winner of Condorcet with any number of
candidates; Significance: For three voters and any number of candidates, there are exact
closed-form expressions for the probability of a fixed candidate and the existence of a
Condorcet winner, and the relationship between p_n and P_n is given by the mutual
exclusivity of the winner events. / This is often misinterpreted as treating comparison
events involving different opponents as unconditionally independent, leading to the
misuse of the product rule.
Lemma 6.1. Lemma 6.1 (General Position Center Family) For any k ≥1, there are k
centers c_1,..., c_k ∈R ^ 2 and radius r>0, such that there are three points on each
circle with c_j as the center and r as the radius, and the distance from each point to its
center is strictly smaller than the distance to the other centers. Additionally, any three
points are not collinear and any four points are not concentric.; [Proved]; Sharp
boundary construction covered by high-dimensional normal weight Pareto; The meaning
of saving: Any k equal radius circles can be constructed in a plane, with three points
taken for each circle, and the distance from each point to the center of the circle is
strictly less than the distance to other centers, while maintaining a general position/
easily misunderstood as: assuming that points on multiple circles will inevitably
produce three point collinearity or four point collinearity.
Theorem 6.1. Theorem 6.1 (Sharp bounds covered by high-dimensional positive weight
Pareto) For any d ≥3 and k ≥1, there exists P ⊂R ^ d such that | P |=s=kd, and Par
(P)=Supp (P)=P, (6.2) cov_stup (P)=k=ceil (s/d). ( ’6.3’ ); [Proved]; Sharp boundary
construction covered by high-dimensional normal weight Pareto; The meaning of saving:
For any d ≥3 and k ≥1, there are kd points that cause the Pareto set, positive weight
support set, and origin set to coincide, and the positive weight coverage number is
exactly k=ceil (s/d)/, which is easily misinterpreted as: only providing the upper bound
of coverage and ignoring the lower bound of each weight at most d support points.
Theorem 7.1. Theorem 7.1 (Closed form for the total number of formal background
concept associations) states that T (n, m) is the sum of the number of concepts in all 2
^ (nm) n × m Boolean matrix backgrounds. then T_(n,m)=Σ_{a=0}^{n}Σ_{b=
0}^{m} C(n,a)C(m,b)(2^a−1)^(m−b)(2^b−1)^(n−a)2^((n−a)(m−b)), (7.1) It is
agreed that 0 ^ 0=1. Equation (7.1) can also be written in vectorized form: the
extension size a and connotation size b of each concept are counted in blocks, the intra
block constraints are independent of each other, and the inter block constraints are
separated by the all one submatrix and the "not all one" condition.; [Proved]; Closed
form and maximum concept count characterization of the total number of formal
background concepts; The meaning of saving: The total number of concepts in the
background of all n × m Boolean matrices, denoted as T {n, m}, has an explicit closed
form, which is obtained by counting the closure pairs corresponding to each subset of
objects. It can be easily misinterpreted as: taking the average as the number of
38
concepts in each background, or confusing the number of concepts with the total
number of closed sets.
Theorem 7.2. Theorem 7.2 (Characterization of Maximum Concept Number and
Equal Sign Family) The number of concepts | B (K) | ≤2 ^ n for any n × n form of
background K. The equal sign holds if and only if the column support of n columns is
exactly all n residual atoms G \ {g} (g ∈G), that is, each column has exactly one zero,
and the rows where these zeros are located are different from each other; The order of
the columns is arbitrary. Therefore, there are exactly n! Numbered n x n backgrounds
that reach 2 ^ n concepts. The minimum concept number 1 is only achieved by a
matrix of all ones.; [Proved]; Closed form and maximum concept count characterization
of the total number of formal background concepts; The meaning of saving: The
maximum number of background concepts for n x n is 2 ^ n, and the equal sign is only
when n columns contain all n distinct residual atoms. The number of labeled
backgrounds that reach the equal sign is n!/It is easy to misunderstand as: treating
backgrounds with columns that can be repeated or contain unit columns as equal signs.
Theorem 7.3. Theorem 7.3 (Maximum number of concepts in rectangular background
and equal sign family count): Let n ≥1, m ≥1, and K be the background in the form
of n × m. If m<n, then | B (K) | ≤2 ^ m<2 ^ n; If m ≥n, then | B (K) | ≤2 ^ n, and
the equal sign holds if and only if the column support sequence of column m contains all
n residual atoms G \ {g} (g ∈G) as elements (allowing other columns to be arbitrary).
When m ≥n, the number of labeled n × m backgrounds that reach 2 ^ n concepts is M
(n, m)=P _ {i=0} ^ {n} (-1) ^ i C (n, i) (2 ^ n −i) ^ m. Specifically, when m=n, M
(n, n)=n! Consistent with the equal sign family count in Theorem 7.2; When m<n, the
value of equation (7.2) is 0.; [Proved]; Closed form and maximum concept count
characterization of the total number of formal background concepts; The meaning of
saving: When m<n, the number of concepts in the n × m background is at most 2 ^ m,
and when m ≥n, it is at most 2 ^ n; the equal sign is only when the column support
sequence contains all n residual atoms/easily misread as: reading the equal sign
condition when m ≥n as the first n columns are exactly the arrangement of residual
atoms, ignoring the arbitrariness of the remaining columns.
Table 10: Consistency Check
Check item
Verification method
Criterion
Result
Terminology
Full-text search for paper names
Each name receives meaning only at its first
definition or in the appendix symbol list
Pass
Label completeness
Extract label of each statement
Each statement has exactly one label family
Pass
Caliber line
completeness
Compare statement with next line
Every statement has a preserved-meaning /
misreading line
Pass
Ledger coverage
Compare count with ledger rows
The two numbers are equal
Pass
Citation
reachability
Extract numbered citations
Each reference has a matching entry
Pass
Forbidden phrasing
Search unlabeled statements
None
Pass
39
Table 11: Proof Blocks and Logical Rows
Proof block
Logical rows
Review conclusion
Theorem 3.1 (standard form of one-sided minimal
contexts)
25
Pass; consistent with statement and ledger
Theorem 3.2 (count of one-sided minimal contexts)
8
Pass; consistent with statement and ledger
Theorem 4.1 (feasible region of three-order Kendall
distances)
34
Pass; consistent with statement and ledger
Theorem 5.1 (exact formula for the Condorcet winner)
23
Pass; consistent with statement and ledger
Lemma 6.1 (general-position family of circle centers)
15
Pass; consistent with statement and ledger
Theorem 6.1 (sharp positive-weight Pareto covering
bound)
32
Pass; consistent with statement and ledger
Theorem 7.1 (closed form for total concept associations)
13
Pass; consistent with statement and ledger
Theorem 7.2 (maximal concept number and equality
family)
16
Pass; consistent with statement and ledger
Theorem 7.3 (rectangular maximum and equality-family
count)
11
Pass; consistent with statement and ledger
The ledger consists of 9 rows: each row corresponds to a numbered statement in the
main text. The six checks in Table 10 provide criteria, actual readings, and pass rates
for each item; Table 11 shows the number of logical lines and review conclusions for
each proof block in the main text. The complete hash of the accompanying copy can be
found in Appendix H, Table H.2.
Falsification and correction records
Each line of this record is arranged in three categories: original idea, falsification
method, and assetization direction. Only register ideas that have been actually
overturned or narrowed down; The established conclusions are not included in this list.
Assumption: The Kendall distance triplets of three linear orders are precisely
characterized by trigonometric inequalities and even sum conditions; Falsification
method: When m=3, this condition provides 23 sets, and exhaustive search of all three
orders only yields 20 sets. The missing 3 sets cannot be simultaneously implemented by
all three orders; The direction of assetization: Theorem 4.1 only considers trigonometric
inequalities and even sum conditions as necessary conditions, and the feasible region is
still based on the explicit construction and exhaustive counting of the three orders.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] G. Birkhoff. Lattice Theory, 3rd ed. Providence: American Mathematical Society,
Colloquium Publications 25, 1967. DOI: 10.1090/coll/025.
40
[2] B. Ganter, R. Wille. Formal Concept Analysis: Mathematical Foundations. Berlin:
Springer, 1999. DOI: 10.1007/978-3-642-59830-2.
[3] B. A. Davey, H. A. Priestley. Introduction to Lattices and Order, 2nd ed.
Cambridge: Cambridge University Press, 2002. DOI: 10.1017/CBO9780511809088.
[4] B. Grünbaum. Convex Polytopes, 2nd ed. New York: Springer, Graduate Texts in
Mathematics 221, 2003. DOI: 10.1007/978-1-4613-0019-9.
[5] G. M. Ziegler. Lectures on Polytopes. New York: Springer, Graduate Texts in
Mathematics 152, 1995. DOI: 10.1007/978-1-4613-8431-1.
[6] M. Ehrgott. Multicriteria Optimization, 2nd ed. Berlin: Springer, 2005. DOI:
10.1007/3-540-27659-9.
[7] M. G. Kendall. A new measure of rank correlation. Biometrika, 1938, 30(1–2):
81–93. DOI: 10.1093/biomet/30.1-2.81.
[8] W. V. Gehrlein. Condorcet’s paradox. Theory and Decision, 1983, 15(2): 161–197.
DOI: 10.1007/BF00143070.
[9] P. Erdős, G. Szekeres. A combinatorial problem in geometry. Compositio
Mathematica, 1935, 2: 463–470. https://www.numdam.org/item/CM_193
5__2__463_0/
[10] R. P. Stanley. Enumerative Combinatorics, Vol. 1, 2nd ed. Cambridge: Cambridge
University Press, 2011. DOI: 10.1017/CBO9781139058520.
[11] Fishburn P C. The Theory of Social Choice. Princeton: Princeton University Press,
1973.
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
41
Appendix A. Dual path Recalculation Architecture, Readings,
and File Hashing
A. 1. Complex computing architecture
This appendix records the recalculation method for all quantitative readings in the
main text. The working directory is F:/submission/101/physics/555/000 multi order
bookkeeping/terminal machine inspection and construction, which includes two
independent scripts: the main script verify_main.by and the independent script
verify_iependent. py. Both scripts only import Python standard libraries (fractions,
itertools, json, math, time, etc.) and do not rely on third-party value libraries; The
operating environment is Python 3.13.16 (64 bit, Windows 11’ ). The responsibility of
the main script is to implement the algorithm according to the proof route in the main
text: Theorem 3 uses lattice element assignment and closure operator on one side,
Theorem 4 uses inverse set symmetry difference and interpolation induction on the
other side, Theorem 5 uses rational sum of finite sum equation (5.4) on the other side,
Theorem 6 uses explicit center coordinates and inner product comparison on the other
side, and Theorem 7 uses row column closure enumeration and distribution statistics on
the other side. The responsibility of an independent script is to recalculate the same
batch of readings using another algorithm path: Theorem 3 traverses all Boolean
matrices on one side and closes them separately in the direction of objects and
attributes, Theorem 4 generates and constructs the inverse set independently using
permutation, Theorem 5 expands it using nested one-dimensional integrals, Theorem 6
sorts the distance between points and centers using circular equations, and Theorem 7
recalculates the 4 × 4 distribution using attribute side closures. The two scripts do not
share the generation function and traversal order, so the implementation errors of a
single script will not contaminate both readings at the same time.
The command for running the main script is python verify_main.cpy. The standard
output is written as verify_main_stdot. txt, and the standard error is written as
verify_main_stdir. txt; The last line of the standard output is ALL PASS, and the
standard error is empty. The command for running an independent script is python
verify_indiependt.py, and the output file follows the same name rule; The last line of
the standard output is also ALL PASS, and the standard error is empty. The time
consumption fields of the two scripts are elapsed_sec=3.68 and elapsed_sec=1.18,
respectively; The time consumption is only used to record the running scale and does
not participate in any theorem determination.
A. 2 Cross reading table
Table A.1 lists the readings jointly verified by two sets of scripts. The "main script"
column in the table is taken from readings_main.json, and the "independent script"
column is taken from readings_inependion.json; All consistent columns are marked as’
yes’.
42
Table A.1: Dual-Channel Recalculation Cross Readings
Reading item
Main-script reading
Independent-script reading
Agree
4 × 4 concept-number distribution buckets
12 non-zero buckets
12 non-zero buckets
Yes
4 × 4 total concept associations
386463
386463
Yes
B2, q = 3 one-sided count
18
18
Yes
M3, q = 4 one-sided count
84
84
Yes
Three-order feasible count, m = 3
20
20
Yes
Three-order feasible count, m = 4
84
84
Yes
Three-order feasible count, m = 5
286
286
Yes
Three-order feasible count, m = 6
816
816
Yes
Three-order feasible count, m = 7
2024
2024
Yes
Three-order feasible count, m = 8
4495
4495
Yes
Condorcet n = 4 exhaustive winner profiles
12288
12288
Yes
Condorcet n = 4 probability
8/9
8/9
Yes
Condorcet n = 3 fixed-candidate probability
17/54
17/54
Yes
Condorcet n = 3 winner-exists probability
17/18
17/18
Yes
Pareto 9-point collinear triples
0
0
Yes
Pareto 9-point concyclic quadruples
0
0
Yes
2 × 3 total concept associations
187
187
Yes
Table A.1 only lists the readings directly calculated by both scripts. The q values of C2
and C3 in the one-sided counting are enumerated by the main script, and the
independent script recalculates the key q values of B2 and M3; All buckets in a 4x4
distribution are counted by two sets of scripts according to row closure and column
closure, and are the same for each bucket; The feasible numbers of m=7,8 in the third
order are verified by the inductive construction of the main script and the construction
of the independent script, and the values are consistent. All readings are output as
exact integers or fractions, and there are no floating-point decimals in JSON.
A. 3 File List and Hash
the file-hash list shows the SHA-256 hash of the complex related files (the first 16 bits
and the complete value are saved separately in the hash file; the first 16 bits in this
table are for easy verification, and the complete value is calculated from the file by the
build script and written to the corresponding row below when generating Word). The
file corresponding to the hash is frozen during construction, and the script and JSON
reading are no longer rewritten during the body writing process.
Complex Files and SHA-256
Documents; Byte count; SHA-256 (first 16 bits)
verify_main.py; 11835; b5dd18df374999a7
verify_independent.py; 8406; 4261ad2f1f565881
readings_main.json; 4192; 69b2819b4e08596e
readings_independent.json; 900; f18ece2d3cd75073
build_docx.py; 11802; 764700e8712bd815
The complete SHA-256 value is as follows: for each file, the file name is listed first, and
the next line provides a 64 bit hexadecimal value.
SHA-256 for verify_main.exe:
b5dd18df374999a79daad5f63ab1a444b0179c4b83f6958a258edf1c693ef797
SHA-256 for verifiy_independent. py:
4261ad2f1f565881342eb6c8230896d1d233729e841c21a7eb6dbde5e352eb07
SHA-256 for readings_main.json:
69b2819b4e08596ea480e478961297131a861e82a0442152b2fd3ac1bcd3f3e7
SHA-256 for readings_indipendent.json:
43
f18ece2d3cd75073272a802f09442eab4b65da3d0ed8e6ecd1592d5c5ea1f6cd
SHA-256 for build_deocx.py:
764700e8712bd8150cd9be06ee597fccf115197f4351acb7891dce352b287de4
Appendix B. Verification Checklist
Table B.1 lists the key steps, verification methods, and conclusions in the proof
according to the main theorem. The verification methods include "definition
deduction", "construction verification", and "bounded enumeration"; The bounded
enumeration is only used as auxiliary evidence, and the universality of the theorem is
guaranteed by induction or general positional reasoning in the proof.
Table B.1: Checklist for Proving the Main Theorems
Theorem Key step
Verification method
Conclusion
3.1
Every join-irreducible element appears in α(G)
Definition
—
3.1
gIm iff α(g) ≤xm
Definition
Eq. (3.1)
3.1
Meet-closure equals L iff it contains M(L)
Finite lattice decomposition
Three equivalences
3.2
Inclusion-exclusion over missing meet-irreducibles
Combinatorial counting
Eq. (3.2)
3.2
q = m gives exactly m! permutations
Combinatorial counting
NL(m) = m!
4.1
Symmetric difference of inversion sets gives α, β, γ
Set identities
Necessity
4.1
Four insertion increments such as (m −1, 0, 0)
Construction check
Induction step
4.1
Twelve exceptional witnesses cover the S3-orbit
Bounded enumeration
Base m ≤6
4.1
For m ≥7, 3(m −2) ≤C(m −1, 2)
Inequality
Induction closure
5.1
Beta-integral representation of Ti
Beta identity
Eq. (5.1)
5.1
a wins iff T1, T2, T3 are pairwise disjoint
Definition
Eq. (5.2)
5.1
Winning events of different candidates are disjoint
Antisymmetry of linear
orders
Eq. (5.3)
6.1
Paraboloid reduces to distance from the circle center
Completing the square
Eq. (6.1)
6.1
General position excludes four concyclic and three
collinear points
Algebraic genericity
Covers at most three
6.1
P ⊆Supp(P) via w = (2x, 2y, 1)
Unique inner-product
maximum
Eq. (6.2)
7.1
Block counting for fixed (A, B)
Inclusion-exclusion and
independent products
Eq. (7.1)
7.1
Convention 00 = 1 handles empty blocks
Convention
Boundary terms
consistent
7.2
Saturation forces every coatom to be a column support
Intersection-generated closed
sets
Surjection to
bijection
7.2
All coatom columns generate all subsets
Closure intersection
generation
2n attainable
7.3
m < n gives at most 2m closed sets
Intersection count of
generators
Upper bound 2m
7.3
Equality for rectangles forces all coatom columns
Join-irreducibility
Necessity
7.3
Inclusion-exclusion counts sequences containing all
coatoms
Finite set counting
Eq. (7.2)
Each step in Table B.1 can be directly traced back to the corresponding paragraph and
equation number in the main text. There are four boundaries that require special
verification: firstly, in Theorem 3.1, the meet irreducible element adopts a convention
without a vertex. If the vertex is included in M (L), the counting of binary and ternary
chains will appear to be coincidental on the surface but structurally incorrect; Secondly,
the exception table of Theorem 4.1 is listed in non increasing order, and any
permutation is achieved through the transposition of three orders. The transposition
action traverses all six permutations on α, β, and γ; Thirdly, the uniform distribution of
U, V, and W in the integral model of Theorem 5.1 is a mixture of candidate set sizes,
not an independent and identically distributed assumption for a single candidate.
44
Equation (5.1) strictly establishes the equivalence between the two; Fourthly, the
construction of Theorem 6.1 only covers s=kd, and the case of point remainder is not
addressed in the proof, nor is it written as a conclusion in the main text.
Appendix C. Symbols and Caliber Quick Check
the symbol list 1 summarizes the symbols, meanings, and first appearance positions
used in the main text for easy reference when reading independently.
Symbols and Calibers
Compare the following items one by one: "Symbols, meanings, caliber notes".
J(L); Join irreducible meta set; Excluding base element 0
M(L); Meet - irreducible meta set; Excluding the top element 1
N_L(q); Calibrate the minimum representation number on the object side; Fixed grid
number and object number
C(m,2); The number of binary subsets m (m −1)/2; Total number of sequence pairs
α,β,γ; The size of the intersection, difference, and difference in the set of three reverse
orders; Non negative integers with a sum ≤C (m, 2)
p_n; Fixed candidate Condorcet win rate; Three independent and even voters
P_n; There is a probability of Condorcet winning; P_n=n p_n
cov_sup(P); Positive scalar coverage number; The weight coordinates are strictly
positive
T_(n,m); Total number of concept associations; Sum up all n × m matrices
The Chinese punctuation and mathematical symbols used in the main text are as
follows: [0,1] for intervals, ⊆for sets containing, and ∪, ∩for intersections ∆, Use ∅for
empty sets, [n] for integer sets, C (n, k) for binomial coefficients, and ^ for powers. The
term ’proven’ in all theorem statements indicates that the proof is fully provided in this
article; ’L2’, ’L3’, ’L4’ are hardness grading labels, where L2 represents direct counting
or bijective, L3 represents the need for construction or induction, and L4 represents the
need for standard form classification and structural theorems; ’Proven’ indicates that
the proof is complete, while ’F-i’ indicates that the proof of the entry does not rely on
any external unproven lemmas. The limited enumeration readings are indicated as
"readings" or "enumeration" in the main text and are not part of the theorem
statement.
45
Appendix C. provides three reading reminders simultaneously.
Firstly, Theorem 3.2 states that counting is based on fixed lattice
labels and fixed object labels. If readers want to count by
isomorphism class, they need to sum the orbits of L’s
automorphism group separately, and cannot directly treat N_L
(q) as an isomorphism class number. Secondly, in the
equivalence condition of Theorem 4.1, α, β, and γ are uniquely
determined, but the arrangement of the three orders is not
unique; Table 3 only provides witness information and does not
claim uniqueness. Thirdly, the positive scalar t>0 in Theorem
6.1 is a prerequisite for simplification; If t=0, the formula of
equation (6.1) degenerates, and the geometric correspondence of
positive weight coverage no longer holds. Therefore, the
definition of coverage number in this article is strictly limited to
positive weight coordinates.
Appendix D. Table of Line by Line Distance for Three Sequence
Witness
Table D.1 shows the twelve lines of witness in Table 3, with α, β, γ and three distances
(a, b, c) provided line by line. All values are directly calculated from the reverse order
set: a=| I (p) |, b=| I (q) |, c=| I (p) ∆I (q) |, and are checked item by item against a=
α+β, b=α+γ, and c=β+γ in equation (4.2). All twelve lines meet the verification
requirements, and the number of failures is 0.
Table D.1: Row-by-Row Distance Verification for the Twelve Small-Scale Exceptions
m
(α, β, γ) p
q
(a, b, c)
Check
3
(0, 1, 1)
(0, 2, 1)
(1, 0, 2)
(1, 1, 2)
Agree
3
(1, 1, 1)
(1, 2, 0)
(2, 0, 1)
(2, 2, 2)
Agree
4
(0, 2, 2)
(0, 2, 3, 1)
(1, 0, 3, 2)
(2, 2, 4)
Agree
4
(1, 1, 2)
(0, 2, 3, 1)
(2, 1, 0, 3)
(2, 3, 3)
Agree
4
(1, 2, 2)
(0, 3, 2, 1)
(1, 3, 0, 2)
(3, 3, 4)
Agree
4
(2, 2, 2)
(1, 3, 2, 0)
(2, 3, 0, 1)
(4, 4, 4)
Agree
5
(1, 3, 3)
(0, 2, 4, 3, 1)
(1, 0, 4, 3, 2)
(4, 4, 6)
Agree
5
(2, 2, 3)
(0, 2, 4, 3, 1)
(2, 1, 4, 0, 3)
(4, 5, 5)
Agree
5
(2, 3, 3)
(0, 3, 4, 2, 1)
(1, 3, 4, 0, 2)
(5, 5, 6)
Agree
5
(3, 3, 3)
(0, 4, 3, 2, 1)
(1, 4, 3, 0, 2)
(6, 6, 6)
Agree
6
(3, 4, 4)
(0, 2, 5, 4, 3, 1) (1, 0, 5, 4, 3, 2) (7, 7, 8)
Agree
6
(4, 4, 4)
(0, 3, 5, 4, 2, 1) (1, 3, 5, 4, 0, 2) (8, 8, 8)
Agree
In Table D.1, there are four rows of fully equidistant configurations: (2, 2, 2) with m=3,
(4, 4, 4) with m=4, (6, 6, 6) with m=5, and (8, 8, 8) with m=6. The corresponding
equidistant upper bounds for floor (2C (m, 2)/3) are floor (6/3)=2, floor (12/3)=4,
floor (20/3)=6, and floor (30/3)=10, respectively; The first three rows reach the upper
46
bound, and the (8,8,8) of m=6 is 2 smaller than the upper bound of 10, but it belongs
to the exception row in Table 3, indicating that this row is not generated by the
insertion lemma, but directly witnessed by the pedestal. The equidistant upper bound
10 of m=6 is reached by (α, β, γ)=(5,5,5): following the induction steps of Theorem
4.1, it first decreases from the maximum coordinate 5=m −1 to (0,5,5) of m=5, and
then sequentially decreases to (0,5,1), (0,2,1), (0,0,1), (0,0,0), and (0,0,0), each step
satisfying that the maximum coordinate is equal to the current m −1 and the
remaining triplets are in a smaller feasible domain. By inserting them in reverse, three
6-variable orders are obtained, so that the sum of the three distances (10,10,10) is 30=
2C (6,2); Each pair of elements happens to fall into one of the three inversion modes:
intersection, only first difference, and only second difference. There is no "none at all"
order pair, and there are 5 in each of the three modes, so the distances between the
three modes are all 10. This phenomenon indicates that the exception table only lists
critical triples that cannot be reduced by inserting lemmas, and the equidistant upper
bound points sometimes fall on the side that the lemma can handle, and may not
necessarily appear in the exception table.
The verification of Table D.1 also reveals the role of rounding order. Taking (1,1,2) with
m=4 as an example, in the table, witness p=(0,2,3,1) and q=(2,1,0,3) to give the
distance (2,3,3), corresponding to α=1, β=1, and γ=2; Exchanging the second and
third orders will change (α, β, γ) to (1,2,1), corresponding to the coordinate
arrangement of the same distance triplet, and the witness of (1,2,1) can be obtained
from another row in the table through the same transposition. Due to the fact that
Table 3 lists triplets in non increasing order, in practical use, first sort (α, β, γ), then
look up the table, and finally, according to the permutation used for sorting, transpose
the coordinates of the arrangement p and q accordingly to obtain the witness of any
ordered triplet. This operation only changes the labels of three orders, without
changing the set of three pairwise distances.
Appendix E. Grouping and exact integration steps for Condorcet
finite sums
E. Five expansion items grouped by l values
Table E.1 groups the five terms of equation (5.5) and the number of times they are
selected by 2xyz, and lists the contributions of each group for n=2, 3, and 4. The "total
sum" row in the table is equal to the p-n in the exact-value list, which can be used as a
direct check for sub item summation.
Table E.1: Contributions in Equation (5.5), Grouped by l
n
l = 0
l = 1
l = 2
l = 3
Sum
2
1/4
1/4
0
0
1/2
3
1/3
−1/6
4/27
0
17/54
4
13/144
5/16
−11/36
1/8
2/9
The negative term in Table E.1 comes from the signs of - xy, - xz, and - yz, and does
not indicate a negative probability; After grouping by l, the sum of the parts can be
positive or negative, and the final sum is always positive. When n=2, 1/4 of l=0 comes
47
from the expansion of four terms containing constant terms, and 1/4 of l=1 comes from
2xyz; Add the two together by half. When n=3, 1/3 of l=0 is subtracted from -1/6 of
l=1 to obtain 1/6, and then 4/27 of l=2 is added to obtain 1/6+4/27=9/54+8/54=17/
54. When n=4, the common denominator is 144:13+45 −44+18=32, and 32/144=2/9.
E. 2. Algorithm steps for precise integration
Both the main script and the standalone script do not perform numerical
approximations, but instead precisely expand the integrand polynomial and integrate it
item by item. The approach of the main script is divided into four steps.
The first step is to represent (1 −xy −xz −yz+2xyz) ^ N as a dictionary with (a, b, c)
as the key and Fraction as the coefficient. The initial dictionary only has constant terms
{(0,0,0): 1}. The five monomials that are multiplied are 1, - xy, - xz, - yz, and 2xyz,
corresponding to exponential increments of (0,0,0), (1,1,0), (1,0,1), (0,1,1), and (1,1,1).
Step 2, repeat the convolution N times: add the exponent and multiplication coefficient
to each pair of three terms and five monomials in the dictionary, and add them to the
new dictionary. Due to N ≤7 (corresponding to n ≤8), the dictionary size does not
exceed C (N+3, 3) sets of three exponential terms, resulting in a very small
computational cost.
Step three, for each key (a, b, c) and coefficient r in the dictionary, calculate the
integral of the monomial x ^ a y ^ b z ^ c on the unit cube as r/[(a+1) (b+1) (c+1)],
and add them up to obtain I2. Each factor here is a univariate integral with no cross
terms, making it an exact rational number.
Step four, take p-n=I2, P_n=n p-n, compare it with the sum of the set sizes in
equation (5.4), and assert that it is equal.
The independent script’s p_exists_formula adopts another organization: first fix the
outer variables, expand the polynomial to the power of z, and then expand each
coefficient of z to the power of y and x in sequence; Use the one-dimensional integration
formula
R
0 ^ 1 t ^ k dt=1/(k+1) to eliminate the variable for each layer, leaving only
a constant. Due to each layer only performing rational number addition and
multiplication, the result is consistent with the dictionary convolution of the main script
item by item. The commonality between the two implementations is that they do not
use floating-point and do not call symbol algebra libraries; The difference is that one is
to fully expand and then integrate uniformly, while the other is to expand and integrate
variable by variable. The difference of "same polynomial, different integration order"
ensures that the error of coefficient accumulation implemented in one set will be
exposed by another set.
E. Checking each assumption of the 3 models one by one
Equation (5.2) uses three assumptions: the preferences of the three voters are
independent; Each voter is evenly distributed across all n! Linear orders; The victory of
candidate a is defined as having at least two voters rank a before b for each b̸ = a. The
first two guarantees that T1, T2, and T3 are independently and identically distributed,
and P (Ti=S)=1/[n C (N, | S |)]; The third rule is equivalent to three sets that do not
intersect with each other. If ’at least two’ is changed to ’at least one’, the condition
becomes T1 ∪T2 ∪T3=[n] \ {a}, and the integration kernel is changed to (1 −(1 −x)
(1 −y) (1 −z)) ^ N; If changed to ’three names are consistent’, the condition becomes
T1=T2=T3, and the integration kernel is changed to [xyz+(1 −x) (1 −y) (1 −z)] ^
48
N. The formulas for these two variants can also be written, but they do not belong to
the Condorcet definition in this article, so they are not included in the main theorem
and are only used as an explanation of the model boundary. The formula in this article
is only valid for "at least two voters", and should be cited together with three
assumptions: three voters, independent uniformity, and linear order.
Appendix F. Cumulative Checklist for 4 × 4 Distribution
Table F.1 provides k · count, cumulative background count, and cumulative concept
count based on the bucket count in the distribution list. The cumulative background
count in the last row is 65536=2 ^ 16, and the cumulative concept count is 386463,
which is consistent with T4.4 in Table 8. These two sums form a double check between
the distribution table and the total table: if a bucket count is incorrect, at least one of
the two cumulative quantities will deviate.
Table F.1: Cumulative Verification of the 4 × 4 Concept-Number Distribution
k
Contexts
k· contexts
Cumulative
contexts
Cumulative concepts
1
1
1
1
1
2
225
450
226
451
3
2500
7500
2726
7951
4
9650
38600
12376
46551
5
15864
79320
28240
125871
6
17640
105840
45880
231711
7
8784
61488
54664
293199
8
6936
55488
61600
348687
9
2304
20736
63904
369423
10
1320
13200
65224
382623
11
0
0
65224
382623
12
288
3456
65512
386079
13
0
0
65512
386079
14
0
0
65512
386079
15
0
0
65512
386079
16
24
384
65536
386463
The four rows of k=11, 13, 14, and 15 in Table F.1 are all zero, and the cumulative
number remains unchanged in these four rows. There are twelve non-zero buckets in
total: k=1 to 10, 12, 16; Among them, 17640 with k=6 is the largest bucket, followed
by 8784 with k=7. The total of the two buckets is 26424, accounting for about 40.32%
of the total background. The cumulative number of concepts reached 231711 at k=6,
which is already more than half of the final value of 386463; At k=10, it reached 382623,
with a difference of only 3840 from the final value, all of which came from 3456 at k=12
and 384 at k=16. In other words, 312 backgrounds (288+24) with a concept count
higher than 10 contributed 3840 concept associations, with an average contribution of
approximately 12.3 concepts per background; 65224 backgrounds with concept numbers
less than or equal to 10 contributed to the remaining 382623 concept associations.
49
From the perspective of symmetry, transpose a 4 × 4 matrix to make the concept
lattice anti isomorphic, with no change in the number of concepts. Therefore, the
distribution is symmetric about transpose: each bucket is still the same bucket under
transpose. The main script is counted by row closure, while the independent script is
counted by column closure. Both are the same bucket by bucket, which is the
algorithmic manifestation of this symmetry. Transposition invariance does not imply
that each bucket is composed of transpose fixed points inside; For example, a bucket
with k=1 has only one matrix, which is a transpose fixed point; Among the 24 matrices
with k=16, the transpose sends the permutation π to π ^ {-1}, and the fixed point is
the self inverse permutation. There are 10 self inverse permutations on 4 elements (4
identity and swapping, 6 double swapping), and the remaining 14 are paired into 7
pairs; These details do not affect the bucket count, but indicate that the symmetrical
structure inside the bucket is finer than the bucket size.
Appendix G. List of Complex Script Functions and Failure
Records
G. List of Functions for Main Script and Independent Script
Table G.1 lists the main functions, functions, and corresponding reading keys of the two
scripts. Line numbers are recorded according to the final frozen version, and function
names are copied verbatim from the source file; The complete hash of the script is
shown in the file-hash list and the subsequent complete SHA-256 value.
50
Table G.1: Functions of the Main and Independent Scripts with Reading Keys
Script
Function
Role
Reading key
verify_main.py
ccount_obj
Object-side count by row closure
Used by context_
distribution
verify_main.py
context_
distribution
Enumerate small matrices; concept
distribution
ctx_dist_3, ctx_dist_4
verify_main.py
T_formula
Evaluate closed form (7.1)
total_concept_incidences
verify_main.py
lattice_order
Build orders of C2, C3, B2, M3
Used by J_M and
enumeration
verify_main.py
J_M
Return J(L) and M(L)
Used by enumerate_
representing
verify_main.py
hit_count_formula
Evaluate formula (3.2)
one_sided_assignment_
counts
verify_main.py
enumerate_
representing
Enumerate Lq; check concepts
one_sided_assignment_
counts
verify_main.py
inv
Permutation inversion number
Used by triple functions
verify_main.py
feasible_alpha_
triples
Enumerate cone-feasible triples
kendall_base_enum
verify_main.py
triple_from_pair
Distances from two permutations
kendall_base_enum
verify_main.py
build_witness
Construct inductive witness
kendall_induction_checks
verify_main.py
condorcet_finite_
sum
Evaluate pn by (5.4)
condorcet
verify_main.py
condorcet_poly_
integral
Expand polynomial; integrate by (5.2)
condorcet
verify_main.py
condorcet_
bruteforce
Enumerate profiles; count winners
condorcet_bruteforce
verify_main.py
det_int
Integer determinant; collinearity
Used by pareto_cluster_
check
verify_main.py
pareto_cluster_
check
Check nine-point configuration
pareto_3d_checks
verify_
independent.py
concept_count_attr
Attribute-side count by column closure
ctx_dist_4_attr_side
verify_
independent.py
total_direct
Enumerate matrices; sum concepts
total_4x4
verify_
independent.py
count_assignments
Count one-sided lattice assignments
oneside_B2_q3, oneside_
M3_q4
verify_
independent.py
inv_mask
Inversion sets with bit masks
Used by feasible counts
and constructions
verify_
independent.py
feasible_set_
formula
Enumerate feasible sets by cone
kendall_feasible_counts
verify_
independent.py
inv_count
Permutation inversion number
Used by construction
checks
verify_
independent.py
getwit
Construct witnesses for m = 7, 8
kendall_construct_7_8
verify_
independent.py
p_exists_formula
Compute Pn by nested integral
condorcet_values
verify_
independent.py
det_frac
Fraction determinant; concyclicity
pareto_9pts_independent
The function names in Table G.1 correspond word for word with the final script. There
are 17 functions in the main script and 9 functions in the independent script, totaling
26 functions; Among them, the condorcet_finite_sum and condorcet_poly_integral of
verify_mainpy are two different Condorcet calculation paths, with the former grouped
by set size and the latter expanded by polynomial coefficients; The p-uexitst_formula of
verify_iependent-py is the third path (nested integral), and the three paths give the
same fraction on n=2 to 8. There are also two paths for each of the other readings:
single-sided counting is implemented by enumeratie_representation and
count_assignments respectively; The three order feasible numbers are implemented by
featible_alpha_triples and featible_set_formula, respectively; The 4 × 4 distribution
is implemented by enclosing context_istribution and concept_comnt_mattr in rows
and columns, respectively; The Pareto nine point check is implemented by Pareto_clust
er_check and detefrac.
51
G. 2 Failure records and processing results
During the recalculation process, there were three instances of inconsistent readings, all
of which are recorded below as part of reproducing the caliber.
First appeared in Condorcet polynomial expansions. The initial expansion of the five
terms omitted the constant term category m and only retained the quadruple of i+j+
k+l=N, resulting in an integral of -1/2 instead of 1/2 when n=2; The assertion of the
stress test immediately failed. After adding m=N-i-j-k-l and checking m+i+j+k+l=N,
the sum of the five terms n=2 to 4 is given as 1/2, 17/54, and 2/9, respectively, which is
consistent with equation (5.4) and exhaustive search. This failure indicates that the
selection order of constant terms in polynomial expansion cannot be absorbed into the
other four terms and must be treated as a separate category.
The second occurrence occurred in the selection of the center of the circle in the 3D
Pareto construction. At first, the centers of circles (500, 500), (2500, 1000), and (1500,
3000) were taken, and upon nine point inspection, it was found that the total number of
four points in a circle was 1; Change the third center point to (3500900), and the total
number of points in the circle is 0. The coordinates and weights of the nine point
configuration are also recalculated along with the center of the circle, and the
collinearity of the three points remains 0. This failure indicates that the ’general
position’ is not automatic and must be checked group by group for the four point
collinear determinant; The parameters in the cluster-parameter list are the checked
versions.
The third occurrence occurs in the three order feasible domain of independent scripts.
At first, the feasible domain was directly written as a distance triplet (a, b, c) that
satisfies the upper bounds of triangle, parity, and sum, without being converted to α, β,
and γ coordinates. When m=3, the count did not match the main script; After using
α+β+γ ≤C (3,2), 20 is given, which is consistent with the main script. This failure
indicates that the direct enumeration of the three necessary conditions will be repeated
or omitted, and must be linearly transformed onto the simplex of α, β, and γ. All three
failures were captured by the cross assertion of two scripts before submission, and the
main text only reports the readings after passing, while retaining the failure record in
this section for review.
Appendix H. Complex Components, Readings, and Hashes
The three recalcitrable materials in this article are submitted along with the
manuscript: the recalculation script recheck-QRB-py, the reading ledger
readings-QRB.csv, and the reading theorem correspondence in Table H.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
number, and readings without a corresponding theorem will not be recorded.
52
Table H.1: Correspondence between Readings and Theorems
Reading
Values
Theorem
How to read
p(3, n), n = 2, . . . , 5
2 : 1/2; 3 : 17/54; 4 : 2/9; 5 : 21/125
Theorem 5.1
Sums (5.4) and integrals (5.2) agree
Feasible triple counts,
m = 3, 4
m = 3 : 20 (even: 23); m = 4 : 84
(even: 106)
Theorem 4.1
Fix first order; enumerate the other two
Boolean totals, 2 × 2;
3 × 3
2 × 2: total 39, max 4; 3 × 3: total
1977, max 8
Theorems
7.1–7.2
Enumerate matrices; recount by closure
Table H.2: Hashes of the Recalculation Components
File
Content
SHA256 prefix
recheck-QRB.py
Recalculation script for this
article
a5f8b69a7724
readings-QRB.csv
Reading ledger for this article
dd3d0e52b74b
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table H.1 are output by the script during actual execution, not manually filled
in; Any assertions that are not covered by the script will not appear in this table.
53
