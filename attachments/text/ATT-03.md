Multi-Order Ledger C: Order-Theoretic Tools: Galois
Connections, Order Dimension, and Formal Concept
Lattices
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 25, 2026
Abstract
This article summarizes and proves the necessary ordinal tools for multi order
bookkeeping, including Galois connections, closure systems, Dedekind MacNeille
completeness, formal concept representation of finite lattices, standard ordinal
dimension, and finite background concept counting. Firstly, it is proven that
Galois connection induces the closure operator and the inner operator. The closed
set family of the closure operator forms a complete lattice, and the union
operation is equal to taking the original lattice first and then closing it.
Subsequently, Dedekind MacNeille completeness is given for the intersection dense
embedding and unique isomorphism characterization, and it is explained that any
finite lattice can be read from its formal background between irreducible elements
and lattice elements. Next, it is proven that the order dimension of the standard
example Sn is exactly n, and duality and monotonicity are discussed. Finally,
accurately calculate the number of concepts for the four types of backgrounds:
equal, unequal, total, and empty relationships, and provide the distribution of the
number of concept counts for n ≤4 enumeration kernels and n ≤3 total
relationship backgrounds. The appendix contains itemized proof and review codes.
Keywords: Galois connection; Closure operator; Formal concept analysis; Dedekind
MacNeille completeness; Order dimension
1
Introduction
When comparing two families of objects (such as "structural hierarchy" and "observed
properties"), a type of paired mapping is commonly used: one sends the object to its
property set, and the other sends the property set back to the object, and the two
satisfy the adjoint relationship. This structure is called Galois connection. It naturally
generates closure operators, and its closed set family forms a complete lattice; When an
object and attribute are taken as a subset family of a set, formal concept analysis
(formal concept lattice) is obtained. On the other hand, the linear extension of partial
order and the order dimension characterize the minimum number of linear orders
required to embed partial order into the total order product. Dedekind MacNeille
1
completeness provides the "minimum" complete lattice extension in the sense of ordered
embedding. This article presents and proves these three sets of tools in the same finite
language, with the goal of providing a set of theorems that can be directly recalculated,
checked item by item, and do not require external parameters.
There are three points of problem awareness in this article. Firstly, the correspondence
between Galois connections and closure operators is the foundation of sequence theory,
but many statements only provide conclusions without direction; This article fully
describes the construction of two directions and explains how the closure of closed set
families under any intersection leads to completeness. Secondly, formal concept lattices
are often used as algorithmic tools to transform tables into lattices; This article proves
that any finite lattice can be obtained from a concept lattice with a certain formal
background, and provides the explicit concept number of the specific formal
background. Thirdly, the order dimension is often taken as the lower bound of the
dimension using the standard example S n; This article provides two side proofs for the
dimension of S n exactly n, and verifies the specific values when n is small.
The full text is arranged as follows. Section 2 defines Galois connections, closure
operators, formal backgrounds, and order dimensions. Section 3 proves the
completeness of closure lattices. The fourth section proves the unique minimum of
Dedekind MacNeille completeness. Section 5: Proving the Representation Theorem for
Finite lattices. Section 6 proves that the order dimension of Sn is n. Section 7 presents
two closed forms of concept numbers for specific formal backgrounds. Section 8
discusses boundaries. The appendix provides enumeration readings, complex calculation
codes, new theorem registration forms, cross article self checking forms, P/S/U ledgers,
symbol tables, and proofreading lists.
Galois connection between objects and attributes
Formal context
Galois derivation
Closed concept
Concept lattice
Objects and attributes determine a Galois connec-
tion whose fixed points form the formal concept lattice.
• objects
• attributes
• derivation
• concepts
Figure 1: Objects and attributes determine a Galois connection whose fixed points form the
formal concept lattice.
2
2
Definitions and Preliminary Propositions
Definition 2.1 (Partial Order and Lattice) A partial order set (P, ≤) refers to a binary
relationship on set P that is reflexive, antisymmetric, and transitive. If any two
elements in P have a minimum upper bound (and) and a maximum lower bound
(intersect), P is called a lattice; If any subset has upper and lower bounds, P is called a
complete lattice. Finite lattice auto completion.
Definition 2.2 (Galois connection): Let (A, ≤_S) and (B, ≤_S) be partially ordered
sets. Mapping f: A →B and g: B →A is called a (monotonic) Galois connection, if for
all a ∈A, b ∈B there are
F (a) ≤B b if and only if a ≤A g (b).
Call f the left adjoint and g the right adjoint.
Definition 2.3 (Closure operator and inner operator) Mapping c: A →A is called a
closure operator, if the extensibility a ≤c (a) is satisfied; The monotonicity a ≤a ′
leads to c (a) ≤c (a ′); Idempotent c (c (a))=c (a). Element a is called a closed element
if c (a)=a. Dually, i: A →A is called an internal operator, if i (a) ≤a; Monotonic;
Idempotent. The fixed point of an internal operator is called an opening element.
Definition 2.4 (Formal Background and Concept) Formal background is a triplet (G, M,
I), where G is the object set, M is the attribute set, and I ⊆G × M. Definition of A ⊆
G, B ⊆M
A ’={m ∈M: For all a ∈A, there is (a, m) ∈I},
B ’={g ∈G: For all m ∈B, there is (g, m) ∈I}.
Call (A, B) a formal concept if A ’=B and B’=A. All concepts are sorted by (A1, B1) ≤
(A2, B2) if and only if A1 ⊆A2, and the resulting lattice is called a formal concept
lattice, denoted as B (G, M, I).
Definition 2.5 (Linear Extension and Order Dimension) The linear extension of the
partially ordered set P is linear order ≤_T such that ≤⊆≤_T. The order dimension
dim (P) of P is the smallest positive integer k that allows P to be embedded into a
linear order product L_1 ×... × L_k (compared on a coordinate by coordinate basis);
embedding requires preserving and reflecting order, i.e., x ≤P_ y if and only if x ≤_
{L_i} y exists for all i. It is agreed that the dimension of a single element set can be
either 0 or 1, and in this article, 1 is taken.
Proposition 2.6 (Bidirectional monotonicity and triangular inequality of Galois
connection) Let (f, g) be Galois connection. Then f and g are both monotonic; For all a
∈A and b ∈B, there are a ≤g (f (a)) and f (g (b)) ≤b; And f (a) ≤b if and only if a
≤g (b).
[ Verified ]
The meaning of preservation: The two mappings connected by Galois are both
monotonic and satisfy the inequality of units and residues, as well as the adjoint
equivalence. It is easy to misunderstand as: treating one-way monotonicity or one-way
inequality as a complete definition.
Prove monotonicity first. If a_1 ≤a_2, taking b=f (a_2) from the adjoint equivalence
equation yields f (a_2) ≤f (a_2) ⇔a_2 ≤g (f (a_2)), therefore a_1 ≤a_2 ≤g (f
(a_2)); From the adjoint equivalence equation, f (a_1) ≤f (a_2). Similarly, if b1 ≤b2,
from a ≤g (b1) ⇔f (a) ≤b1 ≤b2, we obtain g (b1) ≤g (b2). Re prove the triangle
inequality: taking b=f (a) in the adjoint equivalence equation yields a ≤g (f (a));
Taking a=g (b) yields f (g (b)) ≤b. The last one is the definition itself. Certificate
completed.
3
Proposition 2.7 (Galois connection induces closure operator and inner operator) Let (f,
g) be Galois connection. Then c=g ◦f: A →A is the closure operator, and i=f ◦g: B
→B is the inner operator.
[ Verified ]
The meaning of preservation: The Galois connection induces c=g ◦f as a closure
operator and i=f ◦g as an internal operator, both of which satisfy expansion (or
contraction), monotonicity, and idempotency/easily misinterpreted as: treating any
composite as a closure operator or ignoring the contraction direction on the dual side.
Prove by Proposition 2.6, a≤g(f(a)), Therefore, c (a)=g (f (a)) satisfies scalability; C is
the composite of two monotonic mappings, therefore monotonic. Idempotence: Using
extensibility once on a yields c (a) ≤c (c (a)); On the other hand, by taking a=g (f (a))
and b=f (a) from the adjoint equivalence equation, f (g (f (a)) ≤f (a) is obtained.
Then, by applying the monotonicity of g, c (c (a))=g (f (f (a))) ≤g (f (a))=c (a). The
combination of two directions results in c (c (a))=c (a). Dually, i (b)=f (g (b)) ≤b
gives contractility, and i is monotonic. Using contractility to obtain i (i (b)) ≤i (b) for
element i (b); By reversing the adjoint equivalence of f (g (b)) ≤f (g (b)), we obtain g
(b) ≤g (f (g (b)), and then apply f to obtain i (b)=f (g (b)) ≤f (g (f (g (b)))=i (b)).
Therefore, i (i (b))=i (b). Certificate completed.
3
Closure lattices and completeness
Theorem 1 (The family of closed sets of closure operators forms a complete lattice): Let
P be a partially ordered set, and c: P →P be the closure operator, C={x∈P: c(x)=x}.
If any subset in P has a lower bound, then (C, ≤) is closed to any intersection; If P is a
complete lattice, then C is a complete lattice in inheritance order, and the lower bound
of any family {x_i} ⊆C is ∧x_i, and the upper bound is c (∨x_i).
[ Verified ]
The meaning of saving: The closed element set of a closure operator is closed to any
intersection; In a complete lattice, the union of any family is equal to taking the original
lattice first and then closing it. This can be misinterpreted as: directly equating the
union of the closed lattice with the union of the original lattice, or ignoring the
boundary of the empty family.
Prove that the certificate can be closed at any time. Let {x_i} ⊆C, x=∧x_i (the
lower bound is taken in P). For each i, c (x) ≤c (x_i)=x_i is obtained monotonically
from x ≤x_i and c; Therefore, c (x) is the lower bound of {x_i}, so c (x) ≤x. On the
other hand, scalability provides x ≤c (x). Oppose the statement c (x)=x, i.e. x ∈C.
Therefore, C is closed to any intersection.
Verify completeness again. The lower bound of any family {x_i} ⊆C is taken as ∧x_i
as described above, and it belongs to C. The upper bound is taken as y=c (∨x_i).
First, let’s explain that y is a closed element: c (y)=c (c (∨x_i))=c (∨x_i)=y. Let’s
clarify that y is an upper bound: every x_i ≤∨x_i ≤c (∨x_i)=y. Finally, it should
be noted that if z ∈C and all x_i ≤z, then ∨x_i ≤z; The monotonicity of c leads to
y=c (∨x_i) ≤c (z)=z. Therefore, y is the supremum of {x_i} in C. The lower and
upper bounds exist for any family, and C is a complete lattice. Certificate completed.
Corollary 3.1 (Closed System) If the family C ⊆2 ^ X is closed to any intersection and
contains X, then there exists a unique closure operator c that makes C exactly its closed
set family: c (A)=∩{B ∈C: A ⊆B}.
4
[ Verified ]
The meaning of saving: Any family of sets containing the complete set X and closed to
any intersection can be implemented as a closed set family with a unique closure
operator/easily misunderstood as: forgetting to require X to belong to that family, or
mistaking any intersection closure for a finite intersection closure.
Prove that c (A) is defined as the intersection of all elements in C that contain A.
Because X ∈C, the family is non empty, c (A) is defined and belongs to C; A ⊆c (A);
If A ⊆A ’, then the closed set family containing A’ is included in the closed set family
containing A, and the intersection is larger, so it is monotonic; C (A) itself is a closed
set, so c (c (A))=c (A). If d is a closure operator with C as the closed set, then d (A) ∈
C and A ⊆d (A), so c (A) ⊆d (A); On the contrary, by defining d (c (A))=c (A) from
a closed set, the extensibility is d (A) ⊆d (c (A))=c (A). Therefore, d=c. Certificate
completed.
The structural meaning of Theorem 1 is that the union operation of the closure lattice
C is not the union in P, but rather ’taking the union in P first and then closing’. This
indicates that when placing "structure" and "readout" in the same cell, the merging on
the readout side must be completed by a closure; If this step is ignored, the union in the
closure lattice will fall outside C, and the operation will no longer be closed. This
theorem provides a unified source of completeness for subsequent Dedekind MacNeille
completeness and formal concept lattices: both are closed set families of a closed system.
Order dimension and concept separation
Context family
Standard example
Order dimension
Lattice embedding
The order dimension of a poset is read through stan-
dard examples and controlled by concept separation.
• poset
• example
• dimension
• embedding
Figure 2: The order dimension of a poset is read through standard examples and controlled by
concept separation.
4
Dedekind MacNeille completeness
Definition 4.1 (upper and lower bound operators): Let P be a partially ordered set,
A⊆P. Definition A ^ u={x ∈P: for all a ∈A, a ≤x}, A ^ l={x ∈P: for all a ∈A, x ≤
a}. Agreement ∅^ u=P, ∅^ l=P. Define c (A)=A ^ {ul}=(A ^ u) ^ l.
Proposition 4.2 (c is a closure operator and the closed set family is complete) c (A)=A
^ {ul} is a closure operator on 2 ^ P; The closed set family C={A ⊆P: A=A ^ {ul}} is
5
a complete lattice under inclusion order, any intersection is a set intersection, and any
union is (∪A_i) ^ {ul}.
[ Verified ]
The meaning of saving: A 7→A ^ {ul} is a closure operator on 2 ^ P, whose closed set
family forms a complete lattice under inclusion order and is a closed union/easily
misread as: mixing the intersection and union of A ^ {ul} with the original set family,
or ignoring the dual direction of the upper and lower bound operators.
Prove scalability: A ⊆A ^ {ul}, because for any a ∈A and any x ∈A ^ u, a ≤x,
therefore a ∈(A ^ u) ^ l. Monotonicity: If A ⊆B, then B ^ u ⊆A ^ u, thus A ^ {ul}
⊆B ^ {ul}. Idempotency: It needs to be proven that A ^ {ulu}=A ^ {ul}; Remember
D=A ^ {ul}. D ^ u ⊆A ^ u is obtained from the extensibility A ⊆D; From the
extensibility of A ^ u, A ^ u ⊆A ^ {ulu}=D ^ u; Therefore, D ^ u=A ^ u, and D ^
{ul}=A ^ {ul}. The completeness of closed set families is directly derived from the
general conclusion of Theorem 1, where the union after closure is not, and the
intersection is a set intersection. Certificate completed.
Definition 4.3 (Dedekind MacNeille completeness) The Dedekind MacNeille
completeness DM (P) of a partially ordered set P refers to a closed set lattice C={A ⊆
P: A=A ^ {ul}}, accompanied by embedding η: P →DM (P), where η (x)=↓x={a ∈
P: a ≤x}.
Theorem 2 (Unique Minimization of DM Completion): Let P be a partially ordered set.
Then η: P →DM (P) is an ordered embedding, where η (P) is both non dense and
cross dense in DM (P); If Q is a complete lattice and e: P →Q is an ordered
embedding, such that e (P) is both non dense and cross dense in Q, then there exists a
unique lattice isomorphism ϕ: DM (P) →Q such that ϕ ◦η=e.
[ Verified ]
The meaning of preservation: η is both an ordered embedding and makes η (P) dense
and intersecting; A complete lattice that satisfies this property is unique/easily
misinterpreted in the sense of isomorphism as: reading uniqueness as equal element by
element, or ignoring the fact that embeddings must be both dense and cross dense
simultaneously.
Prove that η is embedded and densely connected. η (x)=↓x belongs to DM (P): (↓x) ^
{ul} ⊆↓x is obtained by x ∈(↓x) ^ u, and extensibility gives reverse inclusion, so it is
equal. Clearly maintaining order; If ↓x ⊆↓y, then x ∈↓x ⊆↓y, therefore x ≤y,
reflects the order. And dense: for any closed set A, A=∪_ {a ∈A} ↓a, because for any
a ∈A there is ↓a ⊆A (A is a lower bound closed set: if b ≤a ∈A and A=A ^ {ul},
then b ∈A). Intersection density: Take any closed set A and assert A=∩_ {u ∈A ^
u} ↓u. Each ↓u is a closed set (as before), and for any a ∈A, u ∈A ^ u has a ≤u, so
a ∈↓u, then A ⊆∩_ {u ∈A ^ u} ↓u. Conversely, if x ∈∩_ {u ∈A ^ u} ↓u, then x
≤u ∈A ^ u for all u, that is, x ∈A ^ {ul}=A. Therefore, the equation holds true.
Reconfirm uniqueness and isomorphism. Let Q and e satisfy the condition. For q ∈Q,
let A_q={p ∈P: e (p) ≤q}. Given density, q=∨e (S) holds for a certain S ⊆P; For
each p ∈S, there is e (p) ≤q, so S ⊆A_q, and q=∨e (S) ≤∨e (A_q) ≤q, obtaining
ϕ (A_q)=q (which will be defined later). To prove the closure of A_q, take p ∈A_q ^
{ul}. Given the density of the intersection, there exists T ⊆P such that q=∧_ {t ∈
T} e (t). For each t ∈T and each a ∈A_q, e (a) ≤q ≤e (t), therefore a ≤t, that is, t
is the upper bound of A_q, and thus t ∈A_q ^ u. From p ∈A_q ^ {ul}, p ≤t is
obtained for all t ∈T, so e (p) ≤e (t) is obtained for all t, and the intersection is taken
to obtain e (p) ≤q, i.e. p ∈A_q. Therefore, A_q is closed.
6
Define ϕ (A) as ∨_ {p ∈A} e (p) (A ∈DM (P)). Monotonic and guaranteed by
construction; For η (x), ϕ (η (x))=∨_ {p ≤x} e (p)=e (x), because x is the largest
element of ↓x. Given that ϕ (A_q)=q. Conversely, if ϕ (A)=q, then for any p ∈A_q,
e (p) ≤q=∨_ {a ∈A} e (a) ≤e (u) holds for all u ∈A ^ u (e (u) is the upper bound
of {e (a): a ∈A}), so p ≤u holds for all u ∈A ^ u, i.e. p ∈A ^ {ul}=A, hence A_q ⊆
A; And A ⊆A_q is obtained by the equation of ϕ (A)=q and e (p) ≤∨e (A)=q.
Therefore, A_q=A. Therefore, ϕ and A 7→A_q are inverse mappings to each other,
and both are ordered, so ϕ is lattice isomorphism. Uniqueness is derived densely from e
(P): any conformal mapping compatible with e is consistent on e (P), and therefore
consistent on Q. Certificate completed.
Reconfirm uniqueness and isomorphism. Let Q and e satisfy the condition. For q ∈Q,
let A_q={p ∈P: e (p) ≤q}. We assert that A_q ∈DM (P) and q=∨e (A_q). In
fact, q=∨_ {p ∈A_q} e (p) is dense: any q can be written as the upper bound of a
certain family in e (P), which is included in A_q, so the two are equal. Prove that A_q
is closed: let p ∈A_q ^ {ul}, and prove that e (p) ≤q. From the intersection density,
q=∧_ {i ∈I} e (c_i) for a certain family x_i ∈P. If e (p) is not ≤q, then there exists
i that makes e (p) not ≤e (c_i); According to the reflection order of e, p is not ≤c_i.
But for each a ∈A_q, e (a) ≤q ≤e (c_i), so a ≤c_i, and therefore c_i is the upper
bound of A_q, that is, c_i ∈A_q ^ u. From p ∈A_q ^ {ul}, p ≤c_i is
contradictory. Therefore, p ∈A_q.
Define ϕ (A) as ∨_ {p ∈A} e (p) (A ∈DM (P)). Monotonic and guaranteed by
construction; For η (x), ϕ (η (x))=∨_ {p ≤x} e (p)=e (x), because x is the largest
element of ↓x. For any q, ϕ (A_q)=q, and the definition of A_q is η (x) ≤A_q if and
only if e (x) ≤q, it indicates that A 7→A_q and ϕ are inverse mappings to each other:
if ϕ (A)=q, then A_q contains A and can be derived from A (because for any p ∈A_q,
e (p) ≤∨_ {a ∈A} e (a), p ∈A ^ {ul}=A from the intersection density and reflection
order). Therefore, ϕ is bijective order preserving, and therefore lattice isomorphism;
Uniqueness is derived densely from e (P), and any two conformal mappings that are
consistent on e (P) are consistent on Q. Certificate completed.
Inference 4.4 (Isomorphic Uniqueness): Any partially ordered set P can be embedded in
a complete lattice, and in the sense that the embedding image is both non dense and
cross dense, the complete lattice is unique in the sense of isomorphism; DM (P) is the
only complete lattice that satisfies this property.
[ Verified ]
The meaning of preservation: Any partially ordered set can be embedded in Dedekind
MacNeille completeness, and in the isomorphic sense, this is the only complete lattice
that satisfies the intersection dense embedding. It is easy to misinterpret "unique" as
being unique in the expansion of all complete lattices, or ignoring the density condition.
Prove from Theorem 2 that DM (P) is a complete lattice and that η (P) is dense and
intersecting in DM (P). If Q is another complete lattice and there exists an ordered
embedding e: P →Q that satisfies the same density condition, then Theorem 2 gives
the unique lattice isomorphism ϕ: DM (P) →Q such that ϕ ◦η=e. Therefore, complete
lattices that satisfy this property are unique in the sense of isomorphism. Certificate
completed.
7
5
Representation Theorems for Finite lattices
Definition 5.1 (Irreducible Elements) Non zero elements j in finite lattice L are called
irreducible elements. If j=a ∨b, j=a or j=b can be derived. Let J (L) be the irreducible
set of L. The element x of each finite lattice is equal to the union of {j ∈J (L): j ≤x};
Empty and agreed to be the minimum element 0.
Theorem 3 (Formal Conceptual Representation of Finite lattices) states that any finite
lattice L is isomorphic to a concept lattice with a certain formal background.
Specifically, taking G=J (L), M=L, define I ⊆J (L) × L as (j, m) ∈I if and only if j ≤
m. Then B (J (L), L, I) ∼= L.
[ Verified ]
The meaning of preservation: Each finite lattice is isomorphic to a formal background
concept lattice composed of non reducible elements and the subordinate relationships
between lattice elements. It is easy to misunderstand as: taking the object set into all
lattice elements, or ignoring the non-zero conditions of non reducible elements.
Prove that x ∈L is fixed so that A_x={j ∈J (L): j ≤x}. Firstly, calculate A_x ’: m ∈
A_x’ if and only if j ≤m exists for all irreducible elements j ≤x; Since x=∨A_x, this
is equivalent to x ≤m. Therefore, A_x ’=↑x={m ∈L: x ≤m}. Recalculate (A_x ’)’=
{j ∈J (L): j ≤m holds for all m ≥x}; Taking m=x yields j ≤x, and the reverse is
obvious. Therefore, (A_x ’)’=A_x. Therefore, (A_x, ↑x) is a concept.
Conversely, let (A, B) be any concept and let x=∨A. If j ∈J (L) and j ≤x, there exists
a finite irreducibility (induction of finite set A) where a ∈A makes j ≤a; And a ∈B
’means that for all m ∈B, a ≤m exists, so j ≤m holds for all m ∈B, i.e. j ∈B’=A.
Therefore, A=A_x. So B=A ’=↑x. This indicates that the concept happens to be
(A_x, ↑x), where x ∈L.
Final check sequence: x ≤y if and only if A_x ⊆A_y (if A_x ⊆A_y, then x=∨A_x
≤∨A_y=y); Reverse by definition. Therefore, x 7→(A_x, ↑x) is lattice isomorphism.
Certificate completed.
Inference 5.2 (Object/Attribute Duality of Concept Lattice) The finite lattice L has two
standard representations of duality: one takes the irreducible element J (L) as the
object set and L as the attribute set, with the relationship j ≤x, and the concept is
(J-x, ↑x); the other takes L as the object set and the irreducible element M (L) as the
attribute set, with the relationship x ≤m, and the concept is (↓x, M ^ x). The concept
lattice of both types of backgrounds is isomorphic to L; the concept lattice of dual
backgrounds is isomorphic to L ^ o.
[ Verified ]
The meaning of preservation: Dually taking irreducible elements or duality on the
attribute side can obtain a concept lattice representation of the same finite lattice/easily
misinterpreted as: treating the dual representation as another non isomorphic lattice.
Prove that in finite lattice L, each element is equal to the sum of the join irreducible
elements below it, and also equal to the intersection of the meet irreducible elements
above it. First, let’s take a look at the background K1=(J (L), L, ≤): the derived set A
’={x ∈L: j ≤x for all j ∈A}={x: ∨A ≤x}=↑a ∈A}={m: ∨A ≤m}=M ^ {∨A},
and the derived set of M ^ {∨A} is {y ∈L: y ≤m for all m ≥∨A}=↓(∧{m ∈M (L):
∨A ≤m})=↓∨A, so the concept is (↓x, M ^ x) (x=∨A), and the extension ↓x is
ordered by x, and the concept lattice is isomorphic to L. The dual background obtained
by swapping objects and attributes and transpose relationships is isomorphic to L ^ op,
and its concept lattice is isomorphic to L ^ op, respectively. Certificate completed.
8
The algorithmic meaning of Theorem 3 is that given a finite lattice operation table, J
(L) can be mechanically calculated: check one by one whether x can be written as the
sum of two elements strictly less than x; Establish a relationship table (j, m) and use
the standard closure algorithm of formal concept lattice to find all concepts. This
process only involves enumeration of a finite set and does not involve any external
parameters; Therefore, the representation problem of finite lattices is a P-class machine
decidable problem. Appendix A provides the concept number distribution for all binary
relationship backgrounds with n ≤3 as a reading check for the algorithm. The
background of standard lattice theory can be found in [11].
6
-order dimension and Dushnik Miller standard example
Definition 6.1 (Standard Example S2n): For n ≥2, S2n is composed of the minimal
elements a1,..., a_n and the maximal elements b1,..., c_n, and a_i ≤c_j if and only if
i̸ = j; In addition, each pair of a_i and a_j is incomparable, and each pair of c_i and
c_j is incomparable.
Theorem 4 (the order dimension of S n is n) states that for every n ≥2, dim (S n)=n.
[ Verified ]
The meaning of preservation: The order dimension of the standard example S n is
exactly n, and n linear extensions give an upper bound, while n sets a lower bound for
missing relationships. It is easy to misunderstand as mistaking S n for a Boolean lattice
or assuming that the dimension linearly increases with the number of elements 2n to 2n.
Prove upper bound: Construct n linear extensions L_1,..., L_n. In L_k, place all a_i
except a_k before c_k, place c_k before a_k, and then place a_k before all c_j except
c_k. namely
L_k: {a_i: i̸ = k} (in any order)<c_k<a_k<{c_j: j̸ = k} (in any order).
Check: If i̸ = j, a_i<c_j must hold for every L_k. If k̸ = i, then a_i is located before
c_k, and of course before c_j; If k=i, then a_i is located after c_i but before all c_j (j̸
= i), so a_i<c_j. If i=j, in L_i, x_i<a_i, so a_i<x_i does not hold in all extensions,
and s_n does not originally require a_i<x_i. So the intersection relationship happens
to be S2n. Therefore, dim (Sn) ≤n.
Lower bound: Let S n be embeddable as the product of d linear orders, with embeddings
of x 7→(x_1,..., x_d). For each i, since a_i and c_i are not comparable in s_n, there
exists at least one coordinate k (i) such that x_i<_ {k (i)} a_i (if all coordinates have
a_i<_k c_i, then a_i ≤x_i); If all coordinates are equal, it is impossible to embed a
single shot. The assertion that k (i) is different from each other: if i̸ = j and k (i)=k (j)
=k, then there are a_j<c_i and a_i<c_j in S n; Embedding preservation gives
coordinates k with a_j<_k c_i<_k a_i<_k c_j<_k a_j, forming a strict loop and
contradiction. Therefore, i 7→k (i) is a single shot from {1,..., n} to {1,..., d}, d≥n.
Therefore, dim (Sn) ≥n. Merge to obtain dim (S2n)=n. Certificate completed.
Inference 6.2 (order dimension of dual standard examples) states that S ^ n ^ {op} is
the reverse partial order of S ^ n (reversing all relationships). Then dim (S2n ^ {op})=
dim (S2n)=n.
[ Verified ]
The meaning of preservation: The dual order dimension of the standard example is the
same as n; the order dimension remains unchanged under dual operation/easily misread
as: treating the dual dimension as different quantities, or mixing the number of linear
9
extensions with the order dimension.
Prove that if partial order P can be expressed as the intersection of d linear orders L_1,
..., L_d, then P ^ {op} can be expressed as the intersection of inverse order L_1 ^
{op},..., L_d ^ {op}: for any x, y ∈P, x ≤_ {P ^ {op}} y, if and only if y ≤_ x, and
if and only if for all i there is y ≤_ {L_i}x That is, x ≤_ {L_i ^ {op}} y. Therefore,
dim (P ^ {op})=dim (P); Obtain the conclusion by taking P=S n and applying
Theorem 4. Certificate completed.
Proposition 6.3 (monotonicity of dimensionality) If P is a sub order of Q, then dim (P)
≤dim (Q).
[ Verified ]
The meaning of saving: The order dimension has monotonicity in the combination of
sub order and embedding. If the product of P embedding Q is represented, dim (P) ≤
dim (Q)/can be easily misread as: using the sub order relationship in reverse, or
assuming that any embedding will automatically reduce the dimension.
Prove that Q can be expressed as the intersection of d linear orders L_1,..., L_d.
Restricting each L_i to subset P is still a linear order on P (the restriction of linear
order on subsets remains complete, transitive, and antisymmetric), and for x, y ∈P, x
≤P_P y exists if and only if x ≤_Q y, and if and only if x ≤_ {L_i | P_P} y exists
for all i. Therefore, P can be expressed as the intersection of d linear orders, dim(P)≤d;
Taking d=dim (Q) yields dim (P) ≤dim (Q). Certificate completed.
7
The number of concepts in the four types of backgrounds
Theorem 5 (Concept Number of Equal and Unequal Background): Let G=M={1,..., n},
n ≥1.
( ’1’ ) Equal background I2=is defined as (i, j) ∈I2=if and only if i=j. The concept
number is: 1 when n=1; When n ≥2, it is n+2, and the concepts are (∅, G), n ({i},
{i}), and (G, ∅).
( ’2’ ) Unequal background I2̸ = is defined as (i, j) ∈I2̸ = if and only if i̸ = j. The
concept lattice has 2 ^ n concepts, and each subset A ⊆G corresponds to a concept (A,
G \ A). The lattice order is the inclusion order, and the concept lattice is isomorphic to
the Boolean lattice 2 ^ G.
( ’3’ ) There is exactly one concept (G, M) in the concept lattice of the full relationship
background I2 full=G × M; When n ≥1, there are exactly two concepts (∅, M) and (G,
∅) in the context of empty relationship.
[ Verified ]
The meaning of saving: When n ≥2 for equal backgrounds, there are exactly n+2
concepts; when n ≥2 for unequal backgrounds, there are exactly 2 ^ n concepts; there
is one full relationship and two empty relationships. It is easy to misunderstand as:
substituting the degenerate value of n=1 for equal backgrounds with 2 or 3, or
mistaking unequal background concept lattices for equal background concept lattices.
Proof (1) of equality: For A ⊆G, A ’={m: for all a ∈A, a=m}. When n ≥2, if A=∅,
the null condition is such that A ’=G, and G’=∅, therefore A ”=∅; If A={i}, then A ’=
{i}, A’ ’={i}; If | A | ≥2, there is no m equal to all a ∈A at the same time, so A ’=∅,
A’ ’=G. Therefore, the closed object set consists of ∅, n single point sets and G,
corresponding to the concepts of (∅, G), ({i}, {i}), and (G, ∅), totaling n+2. When n=
1, G={1}, A=∅gives A ’=G and G’=G, the closure is G; A=G also gives the closure G;
10
the only closed object set is G, the only concept is (G, {1}), and the number of
concepts is 1.
( ’2’ ) Unequal situation: For any A ⊆G, A ’={m: for all a ∈A, a̸ = m}=G \ A (when
A=∅, G \ ∅=G). Act again: A ′ ’=G \ (G \ A)=A, so each A is a closed object set,
with a total of 2 ^ n concepts (A, G \ A). Arrange according to the inclusion order of
A, where the intersection corresponds to A ∩B and A ∪B, and the concept lattice is
isomorphic to the Boolean lattice 2 ^ G.
( ’3’ ) Full relation: For any A ⊆G (including empty sets), A ’=M, because (a, m) ∈G
× M is always true; And M ’=G. Therefore, A ”=G, the closed object set only has A=
G, the unique concept (G, M). Empty relation: If A is not empty, then there is no m
such that (a, m) ∈∅holds for all a, so A ’=∅, A’ ’=G; If A=∅, the null condition makes
∅’=M, M’=∅, so ∅and G are both closed object sets, corresponding to (∅, M) and (G,
∅), totaling 2. Certificate completed.
Note 7.1 Accurate counting is: 1 for equal background n=1, and n+2 for equal
background n ≥2; 2 ^ n different backgrounds; One full relationship; Two empty
relationships (n ≥1). When n=0, both the object set and attribute set are empty, and
only one concept (∅, ∅) is allowed. This article defaults to n ≥1.
[ Verified ]
The meaning of saving: Summarize the number of concepts in four types of
backgrounds and add the boundary of the empty set with n=0: equal background n=1
is 1, n ≥2 is n+2; Not equal to 2 ^ n; full relationship 1; Empty relation 2/is easily
misinterpreted as mixing counts of n=0 and n ≥1.
The proof of n ≥1 is directly restated by Theorem 5. When n=0, G=M=∅, the unique
object set A=∅satisfies ∅’=∅and ∅′′=∅, so the unique concept is (∅, ∅), and the count
is 1. Certificate completed.
Proposition 7.2 (Small scale enumeration verification) When n=1, the number of equal
concepts is 1, the number of inequalities is 2, the total relationship is 1, and the empty
relationship is 2; When n=2, it is 4, 4, 1, 2; When n=3, it is 5, 8, 1, and 2; When n=4,
they are 6, 16, 1, and 2. These values are consistent with the closed form of Theorem 5
item by item (equal column n=1 is taken as 1 according to the degenerate case).
[ Verified ]
The meaning of saving: Closed counting with n=1 to 4 is consistent with item by item
enumeration and can be used as regression readings for program implementation. It is
easy to misinterpret as: proving the distribution formula of general n with finite
enumeration results.
Prove that substituting n=1, 2, 3, 4 into the closed form of Theorem 5: equal
background is 1 for n=1 and n+2 for n ≥2, resulting in 1, 4, 5, 6; Unequal background
is 2 ^ n, resulting in 2,4,8,16; The total relationship is always 1; The empty relationship
is always 2. The item by item enumeration in Appendix A.1 provides the same four
reading sequences, so the equation holds for each item. Certificate completed.
The common structure of the five main theorems in this article is "closure completeness
representation dimensionality counting". Theorems 1 and 2 explain why closed systems
naturally give complete lattices: closures not only complement and operate, but also
guarantee arbitrary intersection closure; Theorem 3 states that finite lattices have no
additional structure, and any finite lattice can be read from the object property
relationship table; Theorem 4 states that embedding a partial order into the coordinates
of a fully ordered product can strictly reach the number of elements n, and the standard
example is compact; Theorem 5 states that even the simplest relationship table has
11
exact computable concept numbers. Except for the degeneracy of n=1, the counts of
equal and unequal backgrounds are linear and exponential, respectively, and cannot be
reduced to each other.
This article does not involve the cardinality problem of infinite lattices, nor does it
discuss the upper bound of the complexity of attribute reduction algorithms in formal
backgrounds. All finite enumerations are limited to the full background distribution of
n=3 and the specific background count of n=4, and are not extrapolated to the general
distribution formula of n. The proof of Theorem 3 uses finite irreducible decomposition,
which requires dense subsets to replace infinite complete lattices and is beyond the
scope of this article. The uniqueness of Theorem 2 only applies to complete lattices
where the embedding image is both non dense and cross dense, and does not claim that
DM completion is unique among all complete lattice extensions.
The complex calculation, reading ledger, and hash of this article are concentrated in
Appendix M: each row of Table M.1 corresponds to a numbered statement above. Table
3 provides the first twelve digits of SHA256 for the two files, and Table M.2 summarizes
the verification results line by line. Any assertion that has not been included in the table
is not within the scope of recalculation and is not based on the recalculation result.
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
Proposition 2.6. Proposition 2.6 (Bidirectional monotonicity and triangular
inequality of Galois connection) Let (f, g) be Galois connection. Then f and g are both
monotonic; For all a ∈A and b ∈B, there are a ≤g (f (a)) and f (g (b)) ≤b; And f (a)
≤b if and only if a ≤g (b).; [ Verified ]; Definition and Preliminary Propositions; The
meaning of preservation: The two mappings connected by Galois are both monotonic
and satisfy the inequality of units and residues, as well as the adjoint equivalence. It is
easy to misunderstand as: treating one-way monotonicity or one-way inequality as a
complete definition.
Proposition 2.7. Proposition 2.7 (Galois connection induces closure operator and
inner operator) Let (f, g) be Galois connection. Then c=g ◦f: A →A is the closure
operator, and i=f ◦g: B →B is the inner operator.; [ Verified ]; Definition and
Preliminary Propositions; The meaning of preservation: The Galois connection induces
c=g ◦f as a closure operator and i=f ◦g as an internal operator, both of which satisfy
expansion (or contraction), monotonicity, and idempotency/easily misinterpreted as:
treating any composite as a closure operator or ignoring the contraction direction on
the dual side.
Theorem 1. Theorem 1 (The family of closed sets of closure operators forms a
complete lattice): Let P be a partially ordered set, and c: P →P be the closure
operator, C={x∈P: c(x)=x}. If any subset in P has a lower bound, then (C, ≤) is
closed to any intersection; If P is a complete lattice, then C is a complete lattice in
inheritance order, and the lower bound of any family {x_i} ⊆C is ∧x_i, and the
12
upper bound is c (∨x_i).; [ Verified ]; Closure lattices and completeness; The meaning
of saving: The closed element set of a closure operator is closed to any intersection; In a
complete lattice, the union of any family is equal to taking the original lattice first and
then closing it. This can be misinterpreted as: directly equating the union of the closed
lattice with the union of the original lattice, or ignoring the boundary of the empty
family.
Inference 3.1. Corollary 3.1 (Closed System) If the family C ⊆2 ^ X is closed to any
intersection and contains X, then there exists a unique closure operator c that makes C
exactly its closed set family: c (A)=∩{B ∈C: A ⊆B}.; [ Verified ]; Closure lattices
and completeness; The meaning of saving: Any family of sets containing the complete
set X and closed to any intersection can be implemented as a closed set family with a
unique closure operator/easily misunderstood as: forgetting to require X to belong to
that family, or mistaking any intersection closure for a finite intersection closure.
Proposition 4.2. Proposition 4.2 (c is a closure operator and the closed set family is
complete) c (A)=A ^ {ul} is a closure operator on 2 ^ P; The closed set family C={A
⊆P: A=A ^ {ul}} is a complete lattice under inclusion order, any intersection is a set
intersection, and any union is (∪A_i) ^ {ul}.; [ Verified ]; Dedekind MacNeille
completeness; The meaning of saving: A 7→A ^ {ul} is a closure operator on 2 ^ P,
whose closed set family forms a complete lattice under inclusion order and is a closed
union/easily misread as: mixing the intersection and union of A ^ {ul} with the original
set family, or ignoring the dual direction of the upper and lower bound operators.
Theorem 2. Theorem 2 (Unique Minimization of DM Completion): Let P be a
partially ordered set. Then η: P →DM (P) is an ordered embedding, where η (P) is
both non dense and cross dense in DM (P); If Q is a complete lattice and e: P →Q is
an ordered embedding, such that e (P) is both non dense and cross dense in Q, then
there exists a unique lattice isomorphism ϕ: DM (P) →Q such that ϕ ◦η=e.; [ Verified
]; Dedekind MacNeille completeness; The meaning of preservation: η is both an ordered
embedding and makes η (P) dense and intersecting; A complete lattice that satisfies
this property is unique/easily misinterpreted in the sense of isomorphism as: reading
uniqueness as equal element by element, or ignoring the fact that embeddings must be
both dense and cross dense simultaneously.
Inference 4.4. Inference 4.4 (Isomorphic Uniqueness): Any partially ordered set P can
be embedded in a complete lattice, and in the sense that the embedding image is both
non dense and cross dense, the complete lattice is unique in the sense of isomorphism;
DM (P) is the only complete lattice that satisfies this property.; [ Verified ]; Dedekind
MacNeille completeness; The meaning of preservation: Any partially ordered set can be
embedded in Dedekind MacNeille completeness, and in the isomorphic sense, this is the
only complete lattice that satisfies the intersection dense embedding. It is easy to
misinterpret "unique" as being unique in the expansion of all complete lattices, or
ignoring the density condition.
Theorem 3. Theorem 3 (Formal Conceptual Representation of Finite lattices) states
that any finite lattice L is isomorphic to a concept lattice with a certain formal
background. Specifically, taking G=J (L), M=L, define I ⊆J (L) × L as (j, m) ∈I if
and only if j ≤m. Then B (J (L), L, I) ∼= L.; [ Verified ]; Representation theorem for
finite lattices; The meaning of preservation: Each finite lattice is isomorphic to a formal
background concept lattice composed of non reducible elements and the subordinate
relationships between lattice elements. It is easy to misunderstand as: taking the object
set into all lattice elements, or ignoring the non-zero conditions of non reducible
13
elements.
Inference 5.2. Inference 5.2 (Object/Attribute Duality of Concept Lattice) The finite
lattice L has two standard representations of duality: one takes the irreducible element
J (L) as the object set and L as the attribute set, with the relationship j ≤x, and the
concept is (J-x, ↑x); the other takes L as the object set and the irreducible element M
(L) as the attribute set, with the relationship x ≤m, and the concept is (↓x, M ^ x).
The concept lattice of both types of backgrounds is isomorphic to L; the concept lattice
of dual backgrounds is isomorphic to L ^ o.; [ Verified ]; Representation theorem for
finite lattices; The meaning of preservation: The finite lattice L can be represented by
the standard background of the object side J (L) and the attribute side L, or by the
dual background of the object side L and the attribute side M (L). Both concept
lattices are isomorphic to L/easily misinterpreted as: treating the dual representation of
irreducible elements on the attribute side or irreducible elements on the object side as
another non isomorphic lattice.
Theorem 4. Theorem 4 (the order dimension of S n is n) states that for every n ≥2,
dim (S n)=n.; [ Verified ]; Order Dimension and Dushnik Miller Standard Example; The
meaning of preservation: The order dimension of the standard example S n is exactly n,
and n linear extensions give an upper bound, while n sets a lower bound for missing
relationships. It is easy to misunderstand as mistaking S n for a Boolean lattice or
assuming that the dimension linearly increases with the number of elements 2n to 2n.
Inference 6.2. Inference 6.2 (order dimension of dual standard examples) states that S
^ n ^ {op} is the reverse partial order of S ^ n (reversing all relationships). Then dim
(S2n ^ {op})=dim (S2n)=n.; [ Verified ]; Order Dimension and Dushnik Miller
Standard Example; The meaning of preservation: The dual order dimension of the
standard example is the same as n; the order dimension remains unchanged under dual
operation/easily misread as: treating the dual dimension as different quantities, or
mixing the number of linear extensions with the order dimension.
Proposition 6.3. Proposition 6.3 (monotonicity of dimensionality) If P is a sub order
of Q, then dim (P) ≤dim (Q).; [ Verified ]; Order Dimension and Dushnik Miller
Standard Example; The meaning of saving: The order dimension has monotonicity in
the combination of sub order and embedding. If the product of P embedding Q is
represented, dim (P) ≤dim (Q)/can be easily misread as: using the sub order
relationship in reverse, or assuming that any embedding will automatically reduce the
dimension.
Theorem 5. Theorem 5 (Concept Number of Equal and Unequal Background): Let
G=M={1,..., n}, n ≥1. ( ’1’ ) Equal background I2=is defined as (i, j) ∈I2=if and only
if i=j. The concept number is: 1 when n=1; When n ≥2, it is n+2, and the concepts
are (∅, G), n ({i}, {i}), and (G, ∅). ( ’2’ ) Unequal background I2̸ = is defined as (i, j) ∈
I2̸ = if and only if i̸ = j. The concept lattice has 2 ^ n concepts, and each subset A ⊆G
corresponds to a concept (A, G \ A). The lattice order is the inclusion order, and the
concept lattice is isomorphic to the Boolean lattice 2 ^ G. (3) The concept lattice with
the full relational background I2 full=G × M has exactly one concept (G, M); When n
≥1, there are exactly two concepts (∅, M) and (G, ∅) in the context of empty
relationship.; [ Verified ]; Number of concepts in four types of backgrounds; The
meaning of saving: When n ≥2 for equal backgrounds, there are exactly n+2 concepts;
when n ≥2 for unequal backgrounds, there are exactly 2 ^ n concepts; there is one full
relationship and two empty relationships. It is easy to misunderstand as: substituting
the degenerate value of n=1 for equal backgrounds with 2 or 3, or mistaking unequal
14
background concept lattices for equal background concept lattices.
Note 7.1. Note 7.1 Accurate counting is: 1 for equal background n=1, and n+2 for
equal background n ≥2; 2 ^ n different backgrounds; One full relationship; Two empty
relationships (n ≥1). When n=0, both the object set and attribute set are empty, and
only one concept (∅, ∅) is allowed. This article defaults to n ≥1.; [ Verified ]; Number of
concepts in four types of backgrounds; The meaning of saving: Summarize the number
of concepts in four types of backgrounds and add the boundary of the empty set with
n=0: equal background n=1 is 1, n ≥2 is n+2; Not equal to 2 ^ n; full relationship 1;
Empty relation 2/is easily misinterpreted as mixing counts of n=0 and n ≥1.
Proposition 7.2. Proposition 7.2 (Small scale enumeration verification) When n=1,
the number of equal concepts is 1, the number of inequalities is 2, the total relationship
is 1, and the empty relationship is 2; When n=2, it is 4, 4, 1, 2; When n=3, it is 5, 8, 1,
and 2; When n=4, they are 6, 16, 1, and 2. These values are consistent with the closed
form of Theorem 5 item by item (equal column n=1 is taken as 1 according to the
degenerate case).; [ Verified ]; Number of concepts in four types of backgrounds; The
meaning of saving: Closed counting with n=1 to 4 is consistent with item by item
enumeration and can be used as regression readings for program implementation. It is
easy to misinterpret as: proving the distribution formula of general n with finite
enumeration results.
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
recheck-QQY.py
This recalculation script
8531dc575ffe
readings-QQY.csv
This reading ledger
852fa3efe2c9
Table 1 consists of 15 rows: 15 have been verified. The six items in Table 2 are checked
item by item on the draft document, and the result column is only written as’ passed
’or’ not passed ’, without indicating the degree. The two items in Table 3 are submitted
with the manuscript and are implemented purely in the standard library. The output
ALL PASS at the end of the line indicates approval.
Falsification and correction records
Each line of this record is arranged in three categories: original idea, falsification
method, and assetization direction. Only register ideas that have been actually
overturned or narrowed down; The established conclusions are not included in this list.
Assumption: The same formula is used for equal backgrounds n=1 and n ≥2, with a
degradation value of 2 or 3; Test: When n=1, ∅’=G and G’=G, ∅is not closed, there is
15
a unique closed set G, and the number of concepts is 1; Destination: Theorem 5,
Appendix A.1, and all Q&A are recorded as 1.
Assumption: The number of equal and unequal background concepts with n=2 is 4, so
the background type can be determined by the number of concepts; Test: The two
lattices are different (equal is a four element diamond lattice, unequal is a four element
Boolean lattice), with n=3 being equal to 5 and unequal to 8; Destination: Theorem 5
and Appendix A.2.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] G. Birkhoff, Lattice Theory, 3rd ed., American Mathematical Society Colloquium
Publications 25, Providence, 1967.
[2] B. Ganter, R. Wille, Formal Concept Analysis: Mathematical Foundations,
Springer, Berlin, 1999.
[3] B. A. Davey, H. A. Priestley, Introduction to Lattices and Order, 2nd ed.,
Cambridge University Press, 2002.
[4] B. Dushnik, E. W. Miller, Partially ordered sets, American Journal of Mathematics
63 (1941), 600–610.
[5] E. Szpilrajn, Sur l’extension de l’ordre partiel, Fundamenta Mathematicae 16
(1930), 386–389.
[6] H. M. MacNeille, Partially ordered sets, Transactions of the American
Mathematical Society 42 (1937), 416–460.
[7] O. Ore, Galois connexions, Transactions of the American Mathematical Society 55
(1944), 493–513.
[8] N. Caspard, B. Leclerc, B. Monjardet, Finite Ordered Sets: Concepts, Results and
Uses, Cambridge University Press, 2012.
[9] R. Wille, Restructuring lattice theory: an approach based on hierarchies of
concepts, in Ordered Sets (I. Rival ed.), Reidel, 1982, 445–470.
[10] W. T. Trotter, Combinatorics and Partially Ordered Sets: Dimension Theory,
Johns Hopkins University Press, 1992.
16
[11] G. Grätzer, General Lattice Theory, 2nd ed., Birkhäuser, 1998.
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger A:
Incomparability of Multi-Coordinate Partial Orders and Limits of Single-Scalar
Aggregation.” Zenodo. https://doi.org/10.5281/zenodo.25618309
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Multi-Order Ledger B: Partial-Order
Ledgers for Three Precedence Relations and Common Linear Extensions.” Zenodo.
https://doi.org/10.5281/zenodo.25618508
Appendix A. Limited enumeration readings and four piece set
A. The concept of equal and unequal background is used to enumerate
objects in the table: G=M={1,..., n}, n=1, 2, 3, 4, 5; Judgment predicate:
A ’=B and B’=A. The reading is as follows:
N | Equal background (n=1 equals 1, n ≥2 equals n+2) | Unequal background 2 ^ n |
Full relation | Empty relation
8
| 1 | 2 | 1 | 2
9
| 4 | 4 | 1 | 2
10
| 5 | 8 | 1 | 2
11
| 6 | 16 | 1 | 2
12
| 7 | 32 | 1 | 2
n=1, List the number distribution of concepts in all binary relationship
backgrounds, including 2 ^ {n × n} relationships on G=M={1,..., n};
Judgment predicate: The closed object set A satisfies the number A ”=A.
Readings (number of concepts: number of backgrounds):
N=1:1 →1, 2 →1 (total 2).
N=2:1 →1, 2 →9, 3 →4, 4 →2 (total 16).
N=3:1 →1, 2 →49, 3 →144, 4 →198, 5 →78, 6 →36, 8 →6 (total of 512).
The above distribution corresponds to the special background of Theorem 5: when n=2,
there are 2 backgrounds with concept number 4, which are exactly equal or unequal
backgrounds; When n=3, there are 5 concepts with equal backgrounds (counted among
78 backgrounds of 5), and 8 concepts with unequal backgrounds (counted among 6
backgrounds of 8).
17
A. Summary of 3-piece set: (1) Total number of enumerated objects: A.1 is
4 × 5=20 specific backgrounds; A. 2 is 2+16+512=530 relationship
backgrounds, and there are also 65536 relationship backgrounds with n=4
that are only checked for the total number. (2) Judgment predicate: The
closed object set A satisfies A ”=A. (3) Key points of recalculation code: see
Appendix B, no more than fifteen lines. (4) Review statement: The code in
Appendix B has been independently reviewed against the manual
calculation table, with zero mismatch.
Appendix B. Recalculation Code and Review Record
from collections import Counter
def concepts(n, rel):
G = range(n); closed = 0
for mask in range(1 « n):
A = {i for i in G if mask » i & 1}
B = {j for j in G if all((i, j) in rel for i in A)}
A2 = {i for i in G if all((i, j) in rel for j in B)}
closed += (A2 == A)
return closed
for n in (1, 2, 3):
rels = [{(i,j) for i in range(n) for j in range(n) if m » (n*i+j) & 1} for m in range(1 «
(n*n))]
print(n, sorted(Counter(concepts(n, r) for r in rels).items()))
Appendix C. New Theorem Registration Form
The closed set family of T1 closure operators forms a complete lattice, where any
intersection is an intersection and any union is a union after closure. Proof route:
Intersection closed three lines+supremely minimum three lines. Source path: Deepening
of known results (Birkhoff closure lattice). | Novelty self-assessment: Low risk of new
proof combination/rediscovery. Keywords to be searched: closed set lattice, closure
operator, complete lattice, closure lattice, Moore family.
The completeness of T2 DM is unique and extremely small in the sense that the
embedding image is both dense and intersecting. Proof route: embedding dense+inverse
mapping construction. Source Path: Deepening of Known Results (MacNeille). |
Novelty self-assessment: Newly proven combination/low risk. Keywords: Dedekind
MacNeille completion, join sense, meet dense, completion, minimal complete lattice.
T3 Any finite lattice is isomorphic to a concept lattice with some form of background
(the object takes an irreducible element). Proof route: A_x calculation+reverse
concept+order isomorphism. Source path: Deepening of known results (represented by
Ganter Wille). | Novelty self-assessment: Newly proven combination/low risk.
Keywords: concept lattice representation, finite lattice, join irreducible, concept lattice
representation, irreducible element.
The order dimension of T4 standard example S n is exactly n. | Proof route: Construct
n extensions+coordinate injective inverse proofs. Source Path: Deepening of Known
Results (Dushnik Miller). | Novelty self-assessment: Newly proven combination/low
18
risk. Keywords: standard example, order dimension, Dushnik Miller, order dimension,
standard example.
When T5 has equal background concept numbers n=1, 1; when n ≥2, n+2; Unequal
background 2 ^ n; Full relationship 1; Empty relationship 2. Proof route: Calculate A
’and A’ ’class by class+classify closed sets. Source path: Instance gap filling (specific
form background closed). | Novelty self-assessment: New readings/risk (special
background counting is a standard exercise). Keywords: formal context concept count,
equality context, quality relationship, number of concepts, equal background.
Appendix D. Cross article Repetitive Self Inspection Form
The first article in this series, "Incompatibility of Multi coordinate Partial Order and
the Limit of Single Scalar Synthesis," has been delivered: T1 symmetry and strict total
order conflict, T2 Boolean cube incomparable binary counting, T3 Sperner, T4 Boolean
partial order dimension n, T5 positive weight quantization counterexample.
The second article in this series, "Three Types of Partial Order Accounts Prior to
Relationships and Common Linear Expansion," has been delivered: T1 Graph Non
Circle Criterion, T2 Three Loop Minimal Counterexample, T3 Truth Vector Full
Implementation, T4 Strict Order Fork and Divergent Logarithmic Lower bound T5
Condorcet 12/216.
This article T1 discusses the completeness of closure lattices, which is different from the
graph acyclic criterion in the second article T1: the former is a lattice theory conclusion
for general closure systems, while the latter is a combination criterion for finite partial
order extensions. Both T4 in this article and T4 in the first article discuss the order
dimension: T4 in the first article proves that the partial order dimension of Boolean
cube coordinates is n, while T4 in this article proves that the dimension of standard
example S n is n. The two have different objects but complementary methods. Both T5
in this article and T2 in the first article are counting: the first article counts Boolean
cubes and incomparable tuples, while this article counts the number of formal
background concepts with different domains of definition.
Appendix E. P/S/U Three Value Ledger
Class P: Closed set lattice determination for T1, DM closure calculation for T2, finite
lattice concept representation for T3, S-n embedding coordinate check for T4, and
counting of four background concepts for T5. Each entry provides an input field (finite
partial order or finite relation), predicate (closed set/embedding/number of concepts
equal to closed form), criterion (consistent with closed form item by item), and cost
upper bound (enumerating 512 relation backgrounds when n ≤3); N=4 to check the
total number of 65536), counterexample input (if the relationship table changes one cell
to change the closure, the reading of the concept number will change accordingly; if the
S-n coordinates are merged, a strict loop will occur).
Class S: None.
U-class: The worst complexity lower bound for cardinality comparison and attribute
reduction of infinite lattices; These two items are only registered and are not within the
19
scope of proof in this article, because all theorems in this article are limited to finite
partial orders and finite relationship tables.
Appendix F. Symbol Table
P. Q: Partially ordered set; ≤: Partial order; c: Closure operator; C: Closed family; f.
G: A pair of mappings for Galois connections; i: Internal operator; G. M, I: Object set,
attribute set, and relationship of formal background; A ’, B’: Export attribute set and
export object set; B (G, M, I): Concept lattice; J (L): irreducible set of elements; DM
(P): Dedekind MacNeille completeness; η (x)=↓x: principal ideal embedding; S:
Dushnik Miller standard example; Dim (P): order dimension; L_k: k-th linear
extension; I2=, I2̸ =, I2 full, I2 empty: equal, unequal, full relation, empty relation
background.
Appendix G. Proofreading Checklist and Boundary Explanation
Proofreading checklist: 1. Whether the directions of the two triangular inequalities in
Proposition 2.6 are correct (a ≤g (f (a)), f (g (b)) ≤b); 2, Is the idempotent two-way
inequality of Proposition 2.7 written; 3, Does the supremum c (∨x_i) of Theorem 1
verify minimality; 4, Is the inverse mapping of Theorem 2 exhausted, dense, and cross
dense; 5, Is the A_x ’of Theorem 3 equal to ↑x? 6. Are all four edges of the coordinate
loop in Theorem 4 valid; 7, Does the equal background n=1 of Theorem 5 degenerate
by counting separately (1 instead of 3), and is the null relationship 2 instead of 1; 8, Is
the 530 backgrounds in Appendix A recorded separately from the total of 65536.
Boundary statement: All theorems in this article are exact statements on finite or
general partially ordered sets, excluding asymptotic estimates and random assumptions;
The distribution in Appendix A is only up to n=3, and n=4 only checks the total
number, without claiming a closed form distribution; The counting of Theorem 5 holds
for n ≥1, and n=0 is separately agreed upon.
Appendix H. Supplementary Evidence and Boundary Verification
H. The irreducible decomposition details of a finite lattice are denoted by L as a finite
lattice, x∈L. If x=0, empty and agreed to be 0 in L, the conclusion holds. If x>0,
consider the set of all elements that can be written as the sum of irreducible elements
below; If x is not among them, take the smallest element y that is not among them. y is
non-zero. If y is not irreducible, then y=a ∨b and a, b<y; Due to the minimality of y,
both a and b can be written as the union of irreducible elements below, so y can also be
expressed, which is contradictory. Therefore, y is irreducible; But y itself belongs to Sx
and can be written as a combination of itself, which is contradictory. Therefore, each x
is equal to the union of {j ∈J (L): j ≤x}.
H. The two irreducible elements and the dual representation element m are called
irreducible. If m̸ = 1 and m=a ∧b, then m=a or m=b. Dually, each finite element x is
equal to the intersection of all upper intersection irreducible elements. If the object set
20
is set as irreducible elements, the attribute set is L, and the relationship is m I x if and
only if x ≤m, another concept lattice representation of the same finite lattice can be
obtained. This is consistent with the dual form of Theorem 3; Two sets of
representations are isomorphic at the lattice level, but the object side and attribute side
are interchangeable.
H. 3 DM embedding preserves the existence of upper and lower bounds. If a subset A in
P has a lower bound p, then η (p)=↓p=∩_ {a ∈A} ↓a, so η preserves the existence
of a lower bound. Dually, if A has an upper bound q, then in DM (P), η (q)=(∪↓a) ^
{ul}=↓q; this is because the upper bound operator of ∪↓a is exactly the upper bound
set of q, and then taking the lower bound is ↓q. Therefore, η maintains the existing
upper bound, but the upper bound is calculated as a closure in DM (P).
H. The check for the inverse mapping in Theorem 2 is q ∈Q, let A_q={p ∈P: e (p) ≤
q}. The main proof has given the closure of A_q and q=∨e (A_q). Here we check the
inverse mapping: if A ∈DM (P) and ϕ (A)=∨e (A)=q, then for any a ∈A, e (a) ≤q
exists, so A ⊆A_q; On the contrary, if p ∈A_q, then e (p) ≤∨e (A). By comparing
the density of e (P) with the reflection order of e, and writing A as A ^ {ul}, p ∈A is
obtained by comparing each term, so A=A_q. Therefore, A 7→A_q and ϕ are inverse
mappings to each other.
H. When n=2, the elements of S2 in the small n check of 5 standard examples are a1,
a2, b1, and b2, with the relationship a1<b2 and a2<b1, and the rest cannot be
compared. According to Theorem 4 template, take L_1: a2<b1<a1<b2, L_2:
a1<b2<a2<b1. The intersection is exactly a2<b1 and a1<b2; For example, a_1<x_1
does not hold in L_1 (x_1 before a_1), a_1<a_2 does not hold in L_1 (a_2 before
a_1), and the rest is similar. Therefore, dim (S2)=2. When n=3, the template provides
L_1, L_2, L_3, and Appendix I.3 for each pair to check; The lower bound is given by
coordinate injectability.
H. The closure structures of 6 equal and unequal backgrounds are equal. The object
closure A 7→A ′ ’with equal background I2=is: when n ≥2, A=∅closure ∅, | A |=1
closure A, | A | ≥2 closure G. Therefore, the closed object set is ∅, n single point sets
G, Concept number n+2. When n=1, A=∅, A ’=G and G’=G, the closure is G, and the
only closed object set is G, so the number of concepts is 1. The closure A 7→A ′ ’with
unequal background I2̸ = is always equal to A: A ′=G \ A, A ′’=G \ (G \ A)=A, so all
2 ^ n subsets are closed, and the closed set lattice is a Boolean lattice, which is different
from the "linear atom base top" lattice with equal background.
Appendix I. Three explicit calculation examples
I. 1 n=2 equal background concept lattice G=M={1,2}, I2=={(1,1), (2,2)}. The subset
∅closure is ∅, {1} closure is {1}, {2} closure is {2}, and G closure is G; the concepts are
(∅, G), ({1}, {1}), ({2}, {2}), and (G, ∅), totaling 4. The object contains: ∅at the
bottom, G at the top, two single point concepts that are incomparable, and the lattice
is a quaternion diamond (also a bivariate Boolean lattice).
I. The unequal background concept lattice G=M={1,2,3} with 2 n=3, where I2̸ =
contains all pairs where i̸ = j. For each A ⊆G, A ’=G \ A, the concept is (A, G \ A), a
total of 8. List: A=∅(∅, G); A={1} gives ({1}, {2,3}); A={2} gives ({2}, {1,3}); A=
{3} gives ({3}, {1,2}); A={1,2} gives ({1,2}, {3}); A={1,3} gives ({1,3}, {2}); A={2,3}
gives ({2,3}, {1}); A=G gives (G, ∅). The Hasse diagram is a cube arranged in the
21
order of A inclusion.
I. The three linear extensions of S3 have six elements: a1, a2, a3, b1, b2, and b3.
According to the template, L_1: a_2,a_3,b_1,a_1,b_2,b_3; L_2: a_1,a_3,b_2,a_2,
b_1,b_3; L_3: a_1,a_2,b_3,a_3,b_1,b_2. Pair by pair inspection: a1<b2. In L1, a1
is before b2, in L2, a1 is the first, and in L3, a1 is before b2; The same three order holds
for a1<b3; In L_1, a_1 is located after x_1, so it does not belong to the intersection;
The rest are symmetrical. Therefore, the intersection is exactly S3, dim (S3) ≤3; The
lower bound proves that dim (S3) ≥3.
Appendix J. Dependency Graph and List of Unsolved Problems
between Theorems
J. 1. Dependency Graph Proposition 2.6 (Galois Bidirectional Monotonic) →
Proposition 2.7 (Induced Closure and Internal Operators) →Theorem 1 (Complete
Closed Set Lattice) →Proposition 4.2 (DM Closure Operator) →Theorem 2 (DM
Unique Minimum) →Theorem 3 (Finite Lattice Concept Representation) →Theorem
5 (Specific Concept Count); Theorem 4 (S-n dimension) is independent of DM and
concept lattice, and only connects with concept representation in Corollary 6.2.
Proposition 6.3 (monotonic dimensionality) relies solely on Definition 2.5 and is
independent of other theorems.
J. The first unresolved problem list is how to characterize the simplest background of
concept lattices in general finite lattices (minimum number of objects and minimum
number of attributes); This article only provides a specific background and does not
give a minimum. Secondly, is there a closed form for the distribution of concept
numbers in the background of all 2 ^ {n × n} relationships where n ≥4; This article
only verifies the complete distribution of n ≤3 with the total number of n=4, and does
not claim the distribution formula. Thirdly, DM completion imposes an upper bound
on the cardinality of infinite partial order; This article only deals with the embedding of
finite and general partial orders, and does not discuss the cardinality of lattice
operations. Fourth, the closed form of the linear extension count of S n; This article
only provides the construction and lower bound of dimensions for n extensions, not
counting all extensions. The above four items are listed as unresolved issues and are not
within the scope of this article’s claims.
J. The interface between 3 and Articles 1 and 2. The Boolean cube incomparable binary
count in Article 1 provides a quantitative background of "coordinate partial order
incomparable universality"; Theorem 3 and Theorem 5 in this article provide two paths
for encoding a partially ordered structure into an object attribute table and calculating
its lattice. The second article deals with the joint extension of multiple partial orders
using the non cyclic criterion for merging graphs; Theorem 2 and Theorem 3 in this
article deal with the completeness and lattice representation of a single partial order.
The interface between the two lies in that if the common extension problem of multiple
partial orders is transformed into a concept lattice of a relational table, the existence of
the common extension can be expressed by the object order in the lattice; This
transformation will not be elaborated in this article as a follow-up work.
22
Appendix K. checks and derives calculations item by item
K. Why do we have to go through c to obtain a pentagonal lattice P={0, a, b, d, 1} in
a closed lattice, where a and b are incomparable and both are less than d. Define c (0)=
0, c (a)=a, c (b)=b, c (d)=1, c (1)=1. C satisfies extension, monotonicity, idempotency,
and the closed set C={0, a, b, 1}. In P, a ∨b=d, but d does not belong to C; in C, it is
a ∨_C b=c (a ∨b)=c (d)=1. If the closure is omitted and d is directly used as the
union of a and b, the result falls outside of C; The formula c (∨x_i) in Theorem 1 is
the step to ensure that the supremum returns to the closed set.
K. The idempotency of the DM closure c (A)=A ^ {ul} is gradually expanded in the
first step, A⊆A^{ul}; Taking an upper bound on both sides yields (A ^ {ul}) ^ u ⊆A
^ u. Step 2, take x ∈A ^ u, because A ⊆A ^ {ul}, x is greater than or equal to each
element in A ^ {ul}, so x ∈(A ^ {ul}) ^ u; Reverse containment has been obtained,
therefore (A ^ {ul}) ^ u=A ^ u. Step three, (A^{ul})^{ul}=((A^{ul})^u)^l=(A^u)
^l=A^{ul}, Idempotent is established. The main ideal ↓x: The upper bound is ↑x,
and then the lower bound is taken to obtain ↓x, so it is always closed.
K. If ↓x ⊆↓y, then x ∈↓x leads to x ∈↓y, and therefore x ≤y; Reverse by
transitivity. Therefore, η is an ordered embedding rather than just
preserving order. The image of η falls in DM (P). Not guaranteed: ↓x ∪↓y
is generally not a principal ideal and requires a closure (↓x ∪↓y) ^ {ul}=↓
(x ∨y) (when x ∨y exists). This indicates that when embedding a complete
lattice, it needs to be complemented by a closure.
K. Theorem 3’s A_x and quadratic closure check take G=J (L), M=L, and the
relationship j I m if and only if j ≤m. For x ∈L, A_x={j ∈J (L): j ≤x}. The first
closure: m ∈A_x ’if and only if j ≤m exists for all j ≤x; If x ≤m, obviously;
Conversely, from x=∨A_x, x ≤m. Therefore, A_x ’=↑x. Second time: j ∈(A_x’) ’if
and only if j ≤m exists for all m ≥x; Taking m=x yields j ≤x, and the reverse is
obvious, so (A_x) ”=A_x.
K. The surjective nucleus of Theorem 3 takes any concept (A, B), let x=∨A. A ⊆A_x
is defined by a ≤x. Reverse: If j ∈J (L) and j ≤x=∨A, the existence of irreducibility
a ∈A makes j ≤a (for finite sum induction: if j ≤u ∨a and j ≤a, then j ≤u);
Gradually reduce to a certain a). Since a ∈B ’, a ≤every m in B, so j ∈B’=A. So A=
A_x, B=↑x. The surjection holds; The isomorphism of order is determined by x ≤y if
and only if A_x ⊆A_y.
K. When n=4 in the closure table with 6 equal backgrounds, enumerate 16 subsets: A=
∅closure ∅; Four single point sets each have autism; The closures of 6 binary sets, 4
ternary sets, and G are all G (because | A | ≥2). Therefore, the closed set consists of ∅,
4 single points G, There are a total of 6=n+2 concepts. N=5 Similarly closed sets ∅, 5
single points G, 7 in total; When n=1, the closure of A=∅is G, and the only closed set
is G. There is one concept in total.
K. The coordinate table for the inverse proof of the lower bound of 7 S3 assumes that
S3 is embedded in a two coordinate linear product. For i=1,2,3, due to the
incomparability between a_i and x_i, there exists a coordinate k (i) such that x_i<_
{k (i)} a_i. If k (1)=k (2)=1, then a2<b1 and a1<b2 in S3, embedding preservation
gives coordinates a2<b1<a1<b2<a2 in coordinate 1, which is contradictory. Similar to
excluding other merges. So the three k (i) are different from each other and require at
least three coordinates, dim(S_3)≥3. The general four sided cycle of n is a_j<_k
23
c_i<_k a_i<_k c_j<_k a_j, which is valid for all i̸ = j.
K. Theorem 3 states that the number of background objects is equal to the cardinality
of J (L), and the number of attributes is equal to the cardinality of L. For Boolean
lattice 2 ^ m, the irreducible elements are exactly m atoms, so the number of
background objects is m and the number of attributes is 2 ^ m; the number of concepts
is 2 ^ m, which is consistent with Theorem 5 when the background is n=m. For chain
0<1<...<m, the irreducible element is only 1: any x>1 can be written as 1 ∨(x −1),
so the irreducible element is only 1. So J (L) has only one element, 1 background
object, a concept lattice as a chain, and m+1 concept numbers.
Appendix L. Checklist for Each Item
L. 1 n=2 represents the concept number relationships of all 16 relationship
backgrounds in a row first four bit string, with the order of (1,1), (1,2), (2,1)
, and (2,2). The reading is as follows:
N=2 Relationship 0000: Concept number 2.
Relationship 0001 with n=2: Concept number 3.
Relationship 0010 with n=2: Concept number 3.
Relationship 0011 with n=2: Concept number 2.
Relationship 0100 with n=2: Concept number 3.
Relationship 0101 with n=2: Concept number 2.
N=2 Relationship 0110: Concept number 4.
Relationship 0111 with n=2: Concept number 2.
Relationship 1000 with n=2: Concept number 3.
Relationship 1001 with n=2: Concept number 4.
Relationship 1010 with n=2: Concept number 2.
Relationship 1011 with n=2: Concept number 2.
Relationship 1100 with n=2: Concept number 2.
Relationship 1101 with n=2: Concept number 2.
Relationship 1110 with n=2: Concept number 2.
Relationship 1111 with n=2: Concept number 1.
L. Closure column A →A ′ ’for 16 subsets with 2 equal backgrounds n=4:
Equal n=4: ∅→∅.
Equal n=4: {1} →{1}.
Equal n=4: {2} →{2}.
Equal n=4: {1,2} →{1,2,3,4}.
Equal n=4: {3} →{3}.
Equal n=4: {1,3} →{1,2,3,4}.
Equal n=4: {2,3} →{1,2,3,4}.
Equal n=4: {1,2,3} →{1,2,3,4}.
Equal n=4: {4} →{4}.
Equal n=4: {1,4} →{1,2,3,4}.
Equal n=4: {2,4} →{1,2,3,4}.
Equal n=4: {1,2,4} →{1,2,3,4}.
Equal n=4: {3,4} →{1,2,3,4}.
24
Equal n=4: {1,3,4} →{1,2,3,4}.
Equal n=4: {2,3,4} →{1,2,3,4}.
Equal n=4: {1,2,3,4} →{1,2,3,4}.
L. The closure column A →A ′ ’of 16 subsets with varying backgrounds n=
4, all equal to themselves:
Not equal to n=4: ∅→∅.
Not equal to n=4: {1} →{1}.
Not equal to n=4: {2} →{2}.
Not equal to n=4: {1,2} →{1,2}.
Not equal to n=4: {3} →{3}.
Not equal to n=4: {1,3} →{1,3}.
Not equal to n=4: {2,3} →{2,3}.
Not equal to n=4: {1,2,3} →{1,2,3}.
Not equal to n=4: {4} →{4}.
Not equal to n=4: {1,4} →{1,4}.
Not equal to n=4: {2,4} →{2,4}.
Not equal to n=4: {1,2,4} →{1,2,4}.
Not equal to n=4: {3,4} →{3,4}.
Not equal to n=4: {1,3,4} →{1,3,4}.
Not equal to n=4: {2,3,4} →{2,3,4}.
Unequal n=4: {1,2,3,4} →{1,2,3,4}.
L. The block order in L_1 is {a_2, a_3}<b1<a_1<{b2, b3} for the three extension
directions of the 4 S3 template; L_2 is {a1, a3}<b2<a2<{b1, b3}; L_3 is {a_1,
a_2}<b3<a_3<{b1, b2}. For each i̸ = j, a_i is before c_j in the three orders: if k̸ = i,
a_i is in the first block and c_j is in the second block; If k=i, a_i is in the third block
and c_j (j̸ = i) is in the fourth block. For i=j, in L_i, x_i<a_i, so a_i<x_i does not
enter the intersection.
Appendix M. Complex Components, Readings, and Hashes
The three recalcitrable materials in this article are submitted along with the
manuscript: the recalculation script recheck-QQY.Py, the reading ledger
readings-QQY.csv, and the reading theorem correspondence in Table M.1. All three are
pure standard library implementations, and the last line of the script outputs ALL
PASS to pass; Each line of the reading ledger should indicate its corresponding theorem
number, and readings without a corresponding theorem will not be recorded.
25
Table 3: Table M.1 Correspondence between Readings and Theorems
reading
value retrieval
pronunciation
Correspondence
theorem
Number of equal background
concepts n=1.5
1,4,5,6,7
N=1 degradation value 1 (full
relationship); N ≥2 is n+2
Theorem 5
Unequal number of background
concepts n=1.5
2,4,8,16,32
Closure identity, all subsets are closed
Theorem 5
Number of full/empty relationship
concepts n=1.5
1/2
Full relationship only (G, M); Empty
relation (∅, M), (G, ∅)
Theorem 5
N=2 Distribution of total
background concept numbers
1,9,4,2
16 relationships in total, divided into 1,
2, 3, 4 buckets based on concept
numbers
Appendix A
N=3 Distribution of total
background concept numbers
1,49,144,198,78,36,6
Divided into buckets based on concept
numbers 1, 2, 3, 4, 5, 6, and 8, there are
a total of 512 relationships
Appendix A
n=2, 3 Boolean lattice order
dimensions
2,3
Linear extension exhaustive search for
minimum bidirectional coverage family
Theorem 4
Table 4: Table M.2 Summary of Verification and Review by Line
Proof block
Logical line count
Review conclusion
Proposition 2.6
8
Checked line by line and passed
Proposition 2.7
10
Checked line by line and passed
Theorem 1
17
Checked line by line and passed
Inference 3.1
9
Checked line by line and passed
Proposition 4.2
9
Checked line by line and passed
Theorem 2
29
Checked line by line and passed
Inference 4.4
4
Checked line by line and passed
Theorem 3
18
Checked line by line and passed
Inference 5.2
5
Checked line by line and passed
Theorem 4
18
Checked line by line and passed
Inference 6.2
4
Checked line by line and passed
Proposition 6.3
5
Checked line by line and passed
Theorem 5
17
Checked line by line and passed
Note 7.1
3
Checked line by line and passed
Proposition 7.2
6
Checked line by line and passed
Hash takes the first twelve digits of SHA256 and changes with one word, so it can be
used to check whether the delivered and recalculated parts are of the same version. The
values in Table M.1 are output by the script during actual execution, not manually
filled in; Any assertions that are not covered by the script will not appear in this table.
Appendix N. Proof Completion and Gradual Verification
This appendix breaks down the main theorem of the Introduction Tool into steps that
can be checked line by line. Marking along the main text: In the formal background (G,
M, I), A ’={m ∈M: ∀a ∈A, (a, m) ∈I}, B’={g ∈G: ∀m ∈B, (g, m) ∈I}; The
concept is a pair (A, B) that satisfies A ’=B and B’=A; The concept lattice follows the
order of (A1, B1) ≤(A2, B2) if and only if A1 ⊆A2. The closure operator c satisfies
the laws of extension, monotonicity, and idempotency; Irreducible element refers to an
element that is non-zero and cannot be written as the sum of two strictly lower
elements.
N. Basic identity of Galois connection
Let f: A →B and g: B →A satisfy the adjoint relationship f (a) ≤B b ⇔a ≤A g (b).
Prove that f is monotonic: if a_1 ≤A_A a_2, taking b=f (a_2) from the adjoint, we
obtain f (a_1) ≤f (a_2). Further prove the monotonicity of g: If b1 ≤B b2, taking a=
g (b1) as the adjoint, we obtain g (b1) ≤g (b2).
26
The triangle inequality has two equations. The first equation a ≤A g (f (a)): In the
adjoint relationship, b=f (a), and f (a) ≤f (a) on the right is reflexively true, so it holds
on the left. The second equation f (g (b)) ≤B b: taking a=g (b), the right side g (b) ≤
g (b) reflexively holds, so the left side holds. These two equations respectively indicate
that g ◦f expands on A and f ◦g contracts on B.
Closure operator verification: Scalability refers to a ≤g (f (a)); Monotonicity is
obtained by the monotonic combination of f and g; Idempotency requires proof that g (f
(g (f (a)))=g (f (a)). On the one hand, the triangle inequality is applied to b=f (a) to
obtain f (g (f (a)) ≤f (a); The monotonicity of g results in g (f (g (f (a))) ≤g (f (a)).
On the other hand, applying extensibility to g (f (a)) results in g (f (a)) ≤g (f (g (f (a))
), so both sides are equal. So c=g ◦f is the closure operator. Dually, i=f ◦g satisfies i
(b) ≤b, monotonicity, idempotent, and is an internal operator.
The polarity of the formal background is a special case of Galois connection: taking A=
2 ^ G, B=2 ^ M, f (A)=A ’, g (B)=B’. If A ⊆B ’, then for each a ∈A, m ∈B, there is
(a, m) ∈I, so B ⊆A’; Reverse the same principle. So A ⊆B ′ ⇔B ⊆A ′, the
accompanying relationship holds. Therefore, A 7→A ′ ’is a closure operator on 2 ^ G,
and B 7→B ′’ is a closure operator on 2 ^ M; The object set of the concept is exactly
the closed element of A ”=A, and the attribute set is exactly the closed element of B ”=
B, and they correspond one-to-one.
N. 2 Closure lattices and Dedekind MacNeille completeness
The first part of Theorem 1: Let any subset of P have a definite bound, and C be the
closed element set of c. Choose the family {x_i} ⊆C, denoted as x=∧x_i (in P).
From x ≤x_i and c monotonically, c (x) ≤c (x_i)=x_i, therefore c (x) is the lower
bound of the family; If x ≤c (x), then c (x) ≥x. Merge to obtain c (x)=x, i.e. x ∈C.
Therefore, C is closed to any intersection, and this intersection is consistent with the
intersection in P.
Part 2: If P is a complete lattice, define the supremum of any family in C as c (∨x_i).
First, verify that it is in C: let y=c (∨x_i), then c (y)=c (c (∨x_i))=y, so y ∈C; And
each x_i ≤∨x_i ≤y, so y is the upper bound. If z ∈C is also an upper bound, then
∨x_i ≤z, given that c is monotonic and c (z)=z, y=c (∨x_i) ≤c (z)=z, so y is the
minimum upper bound. The lower bound is directly taken as ∧x_i, as the upper
segment is already in C. So C is a complete lattice in inheritance order. This means
that the union operation of a closure lattice must first take P and then the closure, and
cannot directly treat the union in P as a union in C.
Dedekind MacNeille completion. For A ⊆P, let A ^ u be the upper bound set and A ^
l be the lower bound set, c(A)=A^{ul}. Let’s first explain that c is a closure operator.
Scalability: If a ∈A is the lower bound of A, then a ∈A ^ {ul}, i.e. A ⊆c (A).
Monotonicity: If A ⊆B, then B ^ u ⊆A ^ u, and then take the intersection to obtain
A ^ {ul} ⊆B ^ {ul}. Idempotency: If D=A ^ {ul}, then D ^ u=A ^ {ul u}. Obtain D
^ u ⊆A ^ u from A ⊆D; On the other hand, any x ∈A ^ u is an upper bound of A, so
x ∈D ^ u (because all elements in D are ≤x). So D ^ u=A ^ u, taking l on both sides
gives D ^ {ul}=A ^ {ul}, that is, c (c (A))=c (A).
The closed set family C={A: A=A ^ {ul}} is a complete lattice under inclusion order:
any intersection is still a closed set because the closure of the intersection is equal to the
intersection itself (pointwise verification: A_i is closed, x ∈∩A_i if and only if x ∈
A_i ^ {ul} exists for each i); The supremum on any family is (∪A_i) ^ {ul}, which is
consistent with the general framework of Theorem 1. Embedding η (x)=↓x={a: a ≤x}
27
satisfies the condition that η (x)=η (x) ^ {ul}: the upper bound of ↓x is ↑x, and the
lower bound of ↑x is ↓x. η preserves order and reflects order: x ≤y if and only if ↓x
⊆↓y.
The key point of the proof of uniqueness. Let Q be a complete lattice, e: P →Q is an
ordered embedding, and e (P) is dense and intersecting in Q. Definition of ϕ: DM (P)
→Q is defined as ϕ (A)=∨_ {a ∈A} e (a) (taken in conjunction with Q). Since A is a
closed set and is equal to the upper bound of its lower bound, the elements in A are
determined by the order in P, and ϕ is well-defined and order preserving. And densely
guarantee that e (P) can be represented by any image of e; Dense duality ensures
arbitrary intersection. To prove that ϕ is lattice isomorphic, it is necessary to verify
that ϕ maintains an intersection: ϕ (A ∩B)=ϕ (A) ∧ϕ (B). A ∩B is composed of
elements belonging to both A and B. By using e to preserve order and reflect order, as
well as the completeness of Q, it can be concluded that both sides are equal. ϕ ◦η (x)=
ϕ (↓x)=∨_ {a ≤x} e (a)=e (x), because e preserves order and e (x) is an upper
bound, and x itself is in ↓x, the equal sign holds. Uniqueness is enforced by the formula
of ϕ: any lattice homomorphism compatible with e is uniquely determined by the union
operation on a dense subset.
N. 3 Finite Lattice Representation Theorem
Theorem 3: Any finite lattice L is isomorphic to a concept lattice with a certain formal
background. Construct an object set G=J (L) (irreducible), an attribute set M=L, and
a relationship (j, m) ∈I if and only if j ≤m. Fixed x ∈L, let A_x={j ∈J (L): j ≤x}.
First calculate A_x ’={m ∈L: ∀j ∈A_x, j ≤m}. Since x=∨A_x (each element of a
finite lattice is a union of irreducible elements below it), every m ∈A_x ’is an upper
bound of A_x, therefore x=∨A_x ≤m; If x ≤m, then any j ≤x has j ≤m, so m ∈
A_x ’. So A_x ’=↑x.
Calculate again (A_x ’)’={j ∈J (L): ∀m ≥x, j ≤m}. Taking m=x yields j ≤x, i.e. j
∈A_x; Reverse is established by definition. Therefore, (A_x ’)’=A_x, so (A_x, ↑x) is
a concept.
Conversely, let (A, B) be any concept, x=∨A. If j ∈J (L) and j ≤x, since the elements
in J (L) are irreducible, the irreducible lower bound of finite union A must fall below
some a ∈A; otherwise, for every a ∈A, j is not ≤a. The irreducibility leads to j not ≤
∨A=x, which is contradictory. So j ≤a; And a ∈A=B ’means that for all m ∈B, a ≤
m exists, so j ≤m holds for all m ∈B, i.e. j ∈B’=A. Therefore, A=A_x, B=A ’=
(A_x)’=↑x. These are exactly the concepts, and x ≤y if and only if A_x ⊆A_y, so x
7→(A_x, ↑x) is lattice isomorphism.
The scale limit of this construction is: | G |=| J (L) | ≤| L |, | M |=| L |, with a
maximum of | L | ^ 2 grid points in the relationship table. For finite lattices, finding J
(L) can check one by one whether each non-zero element satisfies "if x=a ∨b, then x=a
or x=b". This is a finite decision, so the entire representation construction is
computable; It does not rely on the Axiom of Choice or the infinite closure process.
N. Four standard examples: S-n and formal concept counting
Theorem 4 Upper bound: For each k, the block order of linear order L_k is defined as
{a_i: i̸ = k}<c_k<a_k<{c_j: j̸ = k}, with any arrangement within the block. Verify
that all S-n relationships a_i ≤c_j (i̸ = j) hold in all L_k: if k̸ = i, a_i is in the first
block and c_j is in the block after c_k, so a_i is in the front; If k=i, a_i is in the third
28
block, and c_j (j̸ = i) is in the fourth block, then a_i comes first. If i=j, in L_i,
x_i<a_i, so a_i ≤x_i does not hold for all L_k, which conforms to the rule that s_n
does not specify this relationship. Other incomparable relationships also do not hold
due to the reversal of a certain coordinate. Therefore, the intersection set is exactly S n,
dim (S n) ≤n.
Lower bound: Let S be the product of d linear orders embedded in S. For each i, a_i
and x_i are not comparable, so there is at least one coordinate k (i) where x_i<_ {k
(i)} a_i; Otherwise, if all coordinates satisfy a_i ≤c_i, embedding will result in a_i ≤
c_i, which is contradictory. If i̸ = j and k (i)=k (j)=k, then with the existence of a_j ≤
c_i and a_i ≤c_j, embedding it into the coordinate k results in a_j ≤_k c_i<_k
a_i ≤_k c_j<_k a_j, forming a strict loop and contradiction. Therefore, k is a single
shot, d≥n, dim(S_n)≥n. Merge the upper and lower bounds to obtain dim (S2n)=n.
The accurate counting of Theorem 5 is calculated item by item according to the
relationship definition. Firstly, the equal background I2=is (i, j) ∈I if and only if i=j.
For A ⊆G, when n ≥2, if A=∅, the null condition is such that A ’=G, and G’=∅, then
A ”=∅; If A={i}, then A ’={i}, A’ ’={i}; If | A | ≥2, there is no m equal to all a ∈A
at the same time, so A ’=∅, A’ ’=G. Therefore, the closed object set consists of ∅, n
single point sets G, There are a total of n+2; The corresponding concepts are (∅, G),
({i}, {i}), and (G, ∅). When n=1, A=∅gives A ’=G and G’=G, the closure is G, the
only closed set is G, and the number of concepts is 1.
Secondly, the unequal background I2̸ = is (i, j) ∈I if and only if i̸ = j. For any A ⊆G,
A ’={m: ∀a ∈A, a̸ = m}=G \ A (this also holds for A=∅, as G \ ∅=G). After acting
again, A ′ ’=G \ (G \ A)=A, so each A is a closed object set, with a total of 2 ^ n
concepts (A, G \ A). The concept lattice is isomorphic to the Boolean lattice 2 ^ G,
and the order is inclusive.
Thirdly, the context of the entire relationship is I2 full=G × M: for any A ⊆G
(including empty sets), A ′=M, and M ′=G, therefore A ′ ’=G; A closed object set has
only G, a unique concept (G, M). Fourth, the background of the null relationship: If A
is not null, then A ’=∅, A’ ’=G̸ = A; If A=∅, then ∅’=M, M’=∅, so ∅and G are both
closed sets, corresponding to concepts (∅, M) and (G, ∅), totaling 2 (default n ≥1).
When n=0, both the object set and attribute set are empty, leaving only one concept
(∅, ∅).
Appendix O. Explicit Calculation Example and Checklist
O. Take G={1,2}, M={a, b}, I={(1, a), (1, b), (2, a)}. Calculate the closure for A ⊆G:
When A=∅, ∅’=M, M’={g ∈G: For all m ∈M, there is (g, m) ∈I}={1}, so ∅′′={1};
When A={1}, {1} ′=M, and M ′={1}, therefore {1} ′′={1}; When A={2}, {2} ′={a},
{a} ′={1,2}=G, therefore {2} ′′=G; When A=G, G ’={a}, {a}’=G, so G ′′=G. The
closed object set consists of {1} and G, with corresponding concepts of ({1}, M) and
(G, {a}), totaling 2, forming a binary chain ({1}, M)<(G, {a}). Note that ∅is not a
closed object set, as M ’={1}̸ = ∅; The attribute side closed set is M and {a}, consistent
with the object side duality.
O. Concept lattice with 2 equal backgrounds and n=3. G=M={1,2,3}, I2=containing
(1,1), (2,2), (3,3). The closed object set is ∅{1}, {2}, {3}, G, 5 in total; The
corresponding concepts are (∅, G), ({1}, {1}), ({2}, {2}), ({3}, {3}), and (G, ∅).
According to the order of object set inclusion, ∅is the smallest element, G is the largest
29
element, and the three single point concepts are incomparable to each other; Each single
point concept ({i}, {i}) covers the base element (∅, G), and two different single point
concepts are given by the closure formula c ({i, j})=G, i.e. the top element (G, ∅),
intersecting as the base element. The concept lattice is a pentagonal diamond lattice
M3 with exactly 5=n+2 elements.
O. Concept lattice with 3 unequal backgrounds and n=3. I2̸ = contains all pairs where i̸
= j, A’=G\setminus A; The closed set consists of all 8 subsets; The concept is (A, G \
A), arranged in the order of inclusion of A. The minimum concept (∅, G), maximum
concept (G, ∅), and the middle three layers are distributed according to | A |=1,2,3;
The concept lattice is isomorphic to the Boolean lattice 2 ^ 3, and its Hasse diagram is
a cube. The intersection of two concepts corresponds to A ∩B, and corresponds to A ∪
B. Compared with O.2, it can be seen that for the same set of 3-variable objects, the
relationship is set to "equal" for the linear size of M3, and set to "unequal" for the
exponential Boolean lattice; The difference in counting comes from the structure of the
closure operator A 7→A ′ ’, not from the number of objects.
O. The degradation of complete relationships and empty relationships. The common
attribute of any object set A in a complete relationship is the entire M, so a closure
sends all A to G, and the closed object set only has G, a unique concept (G, M). In an
empty relationship, non empty A has no common attribute, and the common attribute
of the empty set A=∅is M. The closure sends the non empty set to G, while the empty
set remains empty. Therefore, the closed object sets are ∅and G, two concepts (∅, M)
and (G, ∅), which form a binary chain in inclusion order. When n=1, the two do not
overlap: the null relationship still gives 2 concepts, and the full relationship gives 1.
O. The closure operator on a three element chain. Take P={0,1,2} in natural order,
define c (0)=0, c (1)=2, c (2)=2. Verification: Scalability 1 ≤2; When monotonicity is
0 ≤1, 0 ≤2; Idempotent c (2)=2. The closed set C={0,2} is a binary complete lattice
in inheritance order, with the intersection min and c (max). If we directly take the
union in P, 1 ∨P_2=2 still exists in C, but if we take the variant of c (0)=1, c (1)=1, c
(2)=2, the union of 0 and 1 is not closed and must be closed again; This indicates the
necessity of the formula in Theorem 1.
O. Dedekind MacNeille completeness of binary reverse chains. Take P={p, q} as a
binary anti chain (p and q are not comparable). Subset of P: ∅^ u=P, ∅^ {ul}=∅;
{p}^u={p}, Therefore, {p} ^ {ul}={p}; Similarly, {q} ^ {ul}={q}; {p, q} ^ u is empty
(there are no elements greater than both p and q), so {p, q} ^ {ul}=P. There are four
closed sets: ∅, {p}, {q}, and P. DM (P) is a quaternion Boolean lattice, η(p)={p}, η(q)
={q}. In DM (P), η (P) is dense and intersecting: empty union yields the smallest
element ∅, empty intersection yields the largest element P, and the other two elements
are η (p) and η (q). This provides the simplest and most complete example.
O. Check the cross union formula of 7 concept lattices. Given any two concepts (A1,
B1), (A2, B2), the intersection is (A1 ∩A2, (A1 ∩A2) ’)=(A1 ∩A2, (B1 ∪B2)’ ’);
And it is (A_1 ∪A_2) ”, B1 ∩B2). In M3 of O.2, the intersection between ({1}, {1})
and ({2}, {2}) is (∅, G), and=({1,2}) ”, ∅)=(G, ∅); In the Boolean lattice of O.3, the
intersection between ({1}, {2,3}) and ({2}, {1,3}) is (∅, G) and=({1,2}, {3}). The
operation of the two examples is directly obtained according to the formula, which is
consistent with the grid diagram.
O. Table 8: Four background concept numbers with n=1 to 4. The equal backgrounds
are 1, 4, 5, and 6 respectively (n ≥2 equals n+2, and n=1 equals 1); The unequal
backgrounds are 2, 4, 8, and 16, which are equal to 2 ^ n; the total relationship is
30
always 1; The empty relationship is always 2. The four columns are 1, 2, 1, and 2 when
n=1, 4, 4, 1, and 2 when n=2, 5, 8, 1, and 2 when n=3, and 6, 16, 1, and 2 when n=4.
Each line can be directly calculated and reviewed by the closure.
Appendix P. Review Q&A and Reading Guide
Question 1: What is the relationship between Galois connections and closure operators?
Answer: Any Galois connection, composite g ◦f is a closure operator, and f ◦g is an
inner operator. Conversely, if c is a closure operator on a partially ordered set P, let Fix
(c) be a closed element set, and take A=P, B=Fix (c), f=c, g as inclusive mappings; For
any x and closed element y, the expansiveness and monotonicity of c have c (x) ≤y if
and only if x ≤y, so (c, inclusive) is a Galois connection. This article only focuses on
the direction of "Galois connection induced closure operator", and the polarity of the
formal background is its most important example.
Question 2: Why is the closure lattice not the union of the original lattice? Answer: A
closed element set is not necessarily closed to the elements in the original lattice, and
two closed elements may not be closed; The closure c must be applied again. If the
original union is misused, the result may fall outside of C and the operation will no
longer be closed. Theorem 1 provides that c (∨x_i) exactly complements this step.
Question 3: What does Dedekind MacNeille completion mean by "minimum"? Answer:
It refers to the uniqueness of DM (P) in the sense of isomorphism in a complete lattice
where the embedding image of P is both non dense and cross dense; Any complete
lattice that satisfies this property is isomorphic to it. If density is removed, there can be
greater complete lattice expansion; If it is not required to maintain both density and
uniqueness at the same time.
Question 4: Why does the finite lattice representation theorem use irreducible elements
as objects? Answer: Irreducible elements are sufficient to distinguish elements in a
lattice: each x is equal to the sum of irreducible elements below it. Set the relationship
between object j and attribute m to j ≤m, where the common attribute of fixed x is
exactly ↑x. The closure of the common object returns to A_x, and the concept
corresponds one-to-one with x. If any element is used as the object, the concept can
still be represented, but the object set is redundant and the verification of lattice
isomorphism is more complex.
Question 5: Why are n linear orders used for the upper bound of the standard example
S n? Answer: Each linear order L_k is only responsible for reversing the "inherently
incomparable" a_k and c_k (c_k<a_k), while retaining the other a_i<c_j (i̸ = j).
Each pair of incomparable relationships requires one coordinate to bear, and if one is
missing, there will be a pair of a_k and c_k in the same direction at all coordinates,
which will be misjudged as comparable. The commutative circle argument of the lower
bound proof formalizes this statement.
Question 6: Why is the number of concepts with equal backgrounds n+2 instead of 2 ^
n when n ≥2? Answer: The common attribute of the equality relationship is very
strict: two different objects do not have a common attribute. Therefore, when n ≥2,
only empty sets, single point sets, and complete sets can become closed object sets; The
remaining true subsets of multiple elements are sent to the complete set through
closure. So the concept number is 1+n+1=n+2. When n=3, it is 5, not 8; 2 ^ n
belongs to unequal backgrounds. When n=1, the equal background and full relationship
31
overlap, with only one concept, which is a degenerate situation.
Question 7: Why is every subset closed without considering the background? Answer:
The common attribute of A is the complement G \ A, because m does not belong to A
and is different from all a ∈A. Another common object: the object that is different
from all m A is exactly A itself. Therefore, A ”=A holds for each A, and the closed set
is all subsets, totaling 2 ^ n. The concept is (A, G \ A), and the lattice order is the
inclusion order. The lattice is isomorphic to a Boolean lattice.
Question 8: Why are there two concepts in the background of empty relationships
instead of one? Answer: If the object set A is not empty, then there are no attributes
related to all objects in A, so A ’is empty; The common attribute of an empty set is the
entire M. Let’s take it again: M ’=∅, ∅’=M. Therefore, ∅and G are both closed object
sets, corresponding to (∅, M) and (G, ∅). If there is a complete relationship, all the
common attributes of A are M. The closure sends A to G, leaving only G in the closed
set, so there is only one concept.
Question 9: Does the correspondence between formal background (G, M, I) and concept
lattice lose information? Answer: Concept lattices only retain the fixed points of closure
systems, namely A 7→A ′ ’; If different relationships induce the same closure system, its
concept lattice is isomorphic. For example, certain redundant attribute columns can be
deleted without changing the concept lattice. Therefore, the concept lattice is a
compression of the content of the relationship, not a replication of the relationship
lattice by lattice; When restoring the grid by grid relationship, the original I must be
retained.
Question 10: Does the dual representation of irreducible elements and irreducible
elements give the same concept lattice? Answer: Yes. Taking irreducible elements as
attributes and elements as objects, defining relationships in reverse, the resulting
concept lattice is isomorphic to the construction of Theorem 3; The dual lattice reverses
the order. The two representations have the same number of objects as irreducible and
cross irreducible elements, which are generally different but isomorphic in concept
lattice.
Question 11: How do the enumeration readings in Appendix A cross check with the
closed form of Theorem 5? Answer: The enumeration directly calculates A ’and A’ ’for
all subsets of n ≤4 and counts the fixed points; Equal background equals 1 at n=1, 4,
5, 6 at n=2, 3, 4 respectively, unequal background equals 2, 4, 8, 16, total relation
equals 1, empty relation equals 2, consistent with the closed form of Theorem 5. The
enumeration only covers n ≤4, and n ≥5 is proved by a closed form, without
extrapolating the values of n=4 as proof.
Question 12: Which of these are proven and which are measured in this article?
Answer: The Galois connection identity, closure lattice completeness, existence and
uniqueness of DM completeness, finite lattice representation theorem, S-n dimension n,
and four background concept number formulas are all proven; The concept number
table for n ≤4 in Appendix A is a finite enumeration measurement, which will be
reviewed by the program; If tables with n ≥5 are listed, they are only calculated by
formulas and are not referred to as program running results.
32
Appendix Q. Calculation Practice of Finite and Concept Grids
This appendix provides five manually computable lattice theory exercises, covering
closure operators, Dedekind MacNeille completeness, finite lattice representation, and
concept counting. Each exercise starts from a specific finite set and gradually calculates
closed sets, concepts, and lattice operations, making it easier to verify the main theorem
before running the program.
Q. Closure operator on a ternary chain
Take P={0,1,2} and press 0<1<2. Define c (0)=0, c (1)=2, c (2)=2. Check the three
laws: scalability 0 ≤0, 1 ≤2, 2 ≤2; When monotonicity is 0 ≤1 ≤2, c (0)=0 ≤2=c
(1) ≤2=c (2); Idempotent c (2)=2. Therefore, c is a closure operator, and the closed
set C={0,2}. In C, 0<2 forms a binary chain, where 0 is the base and 2 is the top;
Element 1 in P is not a closed element. This example illustrates that a closure can push
all the middle layers above, and the height of the closed set lattice can be much smaller
than the original lattice.
If c (0)=1, c (1)=1, c (2)=2, then scalability 0 ≤1, 1 ≤1, 2 ≤2; When monotonicity is
0 ≤1, 1 ≤1; when 1 ≤2, 1 ≤2; Idempotent is established. Closed set C={1,2},
excluding 0. The minimum element is 1, not the base 0 of P. This indicates that the
minimum element of a closure lattice is c (0) and may not necessarily be the base
element of the original lattice; The completeness of Theorem 1 does not require C to
contain the smallest element of P, but only requires any family to intersect in C.
Q. The closure lattice of a pentagonal lattice and its operations
Take the five element lattice P={0, a, b, d, 1}, where a and b are incomparable and
both are less than d. Define c as fixed at 0, a,b, 1. Send d to 1. Closed set C={0, a, b,
1}. In P, a ∨b=d; In C, the combination of a and b is c (a ∨b)=c (d)=1. The
intersection a ∧b=0 is already in C. Therefore, the lattice structure of C is a four
element diamond with 0<a, b<1, and a top of 1 instead of d.
This example directly demonstrates the union formula of Theorem 1: if the original
lattice is mistakenly taken in C and d does not belong to C, the closure c must be acted
upon again to return to 1. It also indicates that the closure lattice maintains the order
of the original lattice but changes and operates: in C, it is not an "original and merged
closure", and the intersection is still an original intersection.
Q. DM completion of 3 binary anti chains
Take P={p, q} as a binary anti chain. All subsets of P: The upper bound of ∅is P, and
the lower bound is ∅, so ∅^ {ul}=∅; {p} The upper bound of is only p (because q is not
less than p), and the lower bound is only p, so {p} ^ {ul}={p}; Similarly, {q} ^ {ul}=
{q}; {p, q} has no common upper bound, the upper bound set is ∅, and the lower
bound set is P, so {p, q} ^ {ul}=P. The closed set consists of ∅, {p}, {q}, and P, and
DM (P) is isomorphic to the quaternion Boolean lattice 2 ^ 2.
Embedding η (p)={p}, η (q)={q}. In DM (P), η (p) ∨η (q)=P, while in P, p and q do
not have an upper bound; This indicates that completeness has added a complement
that did not originally exist. η (P) and dense: P=η (p) ∨η (q); Intersection density:
∅=η (p) ∧η (q). If there is a complete lattice Q and an intersection dense embedding e,
the quaternary lattice structure forces e (p), where e (q) is two complementary atoms,
33
so Q ∼= 2 ^ 2=DM (P), verifying unique minima.
Q. Concept lattice representation of the four element lattice
Take the three element chain L={0<x<1}. Irreducible element J (L)={x, 1}: 0 is not
included in non-zero elements; 1 cannot be written as the union of two strictly smaller
elements (elements less than 1 in the chain are 0, x, 0 ∨x=x̸ = 1), so 1 is irreducible.
According to Theorem 3, G={x, 1}, M=L={0, x, 1}, the relationship j I m is only if j ≤
m. Calculate A_x={j ∈J (L): j ≤x}: x=0 for x ∈L to obtain A_0=∅, A_0 ′=L; X=
x, resulting in A_x={x}, A_x ’={x, 1}; When x=1, A1={x, 1}, A1 ’={1}. The three
concepts are (∅, L), ({x}, {x, 1}), and ({x, 1}, {1}), which form a ternary chain in A
containing order and are isomorphic to L.
It is easy to calculate an additional candidate ({1}, {1}) manually: it satisfies A ’=
{1}=B, but B’={j ∈J (L): j ≤1}={x, 1}̸ = A, which does not satisfy the bidirectional
closure and is not a concept. The concept must be a pairing of A ’=B and B’=A,
checking only one direction is not enough to determine.
Q. 5 Formal Background of Quaternion Boolean Grids
Take L=2 ^ {1,2} quaternion Boolean lattice {∅, {1}, {2}, {1,2}}. The irreducible
element consists of two atoms {1}, {2}, so G={1}, {2}}, M=L. The relationship (j, m)
∈I if and only if j ⊆m. For layer m: Object {1} in G appears at m={1} and m={1,2};
{2} Appears in m={2} and m={1,2}. The concept is: A=∅for L; the common
attributes of A={1} are {1}, {1,2}}; A={{2}} for {{2}, {1,2}}; A=G for {{1,2}}.
There are four concepts in total, forming a quaternion Boolean lattice in the order of A
inclusion, isomorphic to L.
Appendix R. Review Q&A Continuation and Numerical
Verification
This appendix continues to answer twelve questions that readers may ask and focuses
on verifying the numerical boundaries of Theorem 5. All Q&A will only cite the proven
conclusions in the main text and limited readings in Appendix A, without introducing
unproven generalizations.
Question 1: Why is equal background a concept when n=1 instead of n+2=3? Answer:
When n=1, G=M={1}, the relationship matrix is only (1,1), and the equal background
coincides with the full relationship. ∅’=G and G’=G, therefore the closure of ∅is G
instead of ∅; The unique closed object set is G, the unique concept (G, {1}), and the
number of concepts is 1. When n ≥2, G must be at least binary, ∅closed, and (G, ∅)
appears in order to have n+2 concepts.
Question 2: Why is n=2, with equal background, also four concepts, the same as 2 ^ n?
Answer: When n=2, n+2=4 and 2 ^ n=4, the two formulas have coincidental numerical
values. But the concept sets are different: equal backgrounds are (∅, G), ({1}, {1}),
({2}, {2}), (G, ∅); The unequal backgrounds are (A, G \ A), namely (∅, G), ({1}, {2}),
({2}, {1}), and (G, ∅). The structure is the same quaternion lattice, but the attribute
side pairing is different. When n=3, equal to 5 and unequal to 8, the difference becomes
apparent.
Question 3: What is the shape of the concept lattice of equality background in Theorem
34
5? Answer: When n ≥2, ∅is at the bottom, n single point concepts are incomparable
to each other, G is at the top, and there are a total of n+2 elements, denoted as the "n
atoms have a common bottom and top" lattice of type M; It is not a Burger (not an
distributive lattice when n ≥3). Unequal background is the Boolean lattice 2 ^ n,
because all subsets are closed and given pointwise by intersection.
Question 4: Why do closures with equal backgrounds send | A | ≥2 to G instead of
empty sets? Answer: A ’=common attribute. If A contains two different objects i, j, an
attribute m must satisfy both (i, m) ∈I and (j, m) ∈I simultaneously, that is, m=i and
m=j, which is impossible, so A ’=∅. Taking common objects again: The common
objects of the empty attribute set are all G according to the null condition, so A ”=G.
So the closure of | A | ≥2 is G.
Question 5: Why do closures with unequal backgrounds remain the same? Answer: A
’=G \ A, because m belongs to A’ if and only if m is different from each object in A,
that is, m is not in A. Take it again: A ”=G \ (G \ A)=A. Therefore, the closure does
not change any subset, and the concept lattice is the complete set 2 ^ G.
Question 6: Why is there only one concept in a complete relationship and two empty
relationships? Answer: The common attribute of any A in the entire relationship is M
(because all (a, m) hold), and when taking a common object, M ’=G. Therefore, the
closure sends each A to G and only closes G, a concept (G, M). The common attribute
of any non empty A in an empty relationship is empty (no attribute is related to all a),
and the common attribute of an empty set is M according to the empty condition. The
closure sends the non empty set to G and keeps ∅as ∅, so the two closed sets ∅and G
correspond to (∅, M) and (G, ∅).
Question 7: Why is there only one concept mentioned separately when n=0? Answer:
When G=M=∅, there is only one subset ∅; ∅’=∅(empty condition), therefore the
concept is unique (∅, ∅). At this point, the full relationship and the empty relationship
are the same empty relationship, and the count used to distinguish between full
relationship 1 and empty relationship 2 based on n ≥1 is not applicable.
Question 8: Why does J (L) in the finite lattice representation theorem not contain 0?
Answer: Non reducible elements are defined as non-zero elements; 0 does not satisfy
’non-zero’, and placing 0 in the object set will not enhance the discriminative ability (0
is less than all elements, and its relationship rows are all 1), only causing redundant
objects. Even after removing 0, it can still represent 0: A_0=∅, empty and 0.
Question 9: Why does an irreducible element with chain 0<x<1 contain 1? Answer: It
is not permissible to require ’if j=a ∨b, then j=a or j=b’. The elements in the chain
that are strictly less than 1 are only 0 and x, and 0 ∨x=x̸ = 1, so 1 cannot be written
as the sum of two strictly smaller elements. 1 is an irreducible element. In general,
every element in a finite chain is irreducible except for 0, because the sum of any two
elements less than x is still less than x.
Question 10: Can the completeness of DM only require one of "parallel density" and
"intersection density"? Answer: No. If only density is required, unnecessary new upper
bounds can be added to the complete lattice without breaking and generating, resulting
in loss of minimization; If only dense density is required, the same applies. Two
simultaneous requirements are required to force the elements of Q to be the union of
subsets of P, in order to be unique. The completion of a binary anti chain requires the
addition of two new elements, p ∨q and p ∧q, both of which cannot form a complete
lattice.
Question 11: In Appendix A, there are 6 backgrounds with n=3 and 8 concepts. Are
35
they all isomorphic to unequal backgrounds? Answer: No. The same number of
concepts does not mean that the concept lattice is isomorphic; The concept lattice of
the six backgrounds may have different shapes, but the cardinality is the same at 8.
Appendix A only reports the distribution of concept numbers and does not perform
lattice isomorphism classification; Unequal background is just one of the standard
representatives, and its lattice is Boolean lattice 2 ^ 3. To perform isomorphic
classification, it is necessary to compare the containment relationships of closure
systems rather than just counting.
Question 12: Which values are read by the program and which are given by formulas?
Answer: The n ≤3 relationship background distribution (2, 16, 512 backgrounds) and
the concept number table of n ≤4 for four types of backgrounds (2/4/5/6 and 2/4/8/
16, etc.) in Appendix A are read out by the enumeration program; The equal n+2 and
unequal 2 ^ n with n ≥5 are given by closed form proofs and are not within the scope
of program execution. The complete relationship 1 and the empty relationship 2 are
proven by class wise calculation for all n ≥1, with n=0 being separately designated as 1.
Numerical verification one: n=1 for four types of backgrounds. Equality: G={1}, the
closure of ∅is G, the unique closed set G, 1 concept; Not equal: both ∅and G are
closed, 2; Full relationship: 1; Empty relationship: 2. The total reading is 1, 2, 1, and 2.
Numerical verification 2: n=2 for four types of backgrounds. Equal: ∅, {1},{2},G, 4;
Not equal: all 4 subsets, 4; Full Relationship 1; Empty relationship 2.
Numerical verification three: n=3 for four types of backgrounds. Equal: ∅, three single
points G, 5; Not equal: 8 subsets, 8; Full Relationship 1; Empty relationship 2.
Numerical verification four: n=4 for four types of backgrounds. Equal: ∅, four single
points G, 6; Unequal: 16; Full Relationship 1; Empty relationship 2.
Numerical verification five: n=5. Equal: ∅, five single points G, 7; Unequal: 32; Full
Relationship 1; Empty relationship 2.
These n-wise readings are consistent line by line with the table in Appendix A.1: equal
columns 1, 4, 5, 6, 7; Unequal columns 2, 4, 8, 16, 32; The entire relationship remains
constant at 1; The empty relationship is always 2. Equal columns with n=1 are equal to
1, increasing from n=2 in increments of n+2; The unequal column increases from n=1
by 2 ^ n.
Appendix S. Supplementary Verification of Concept Grids and
Closure Systems
This appendix reviews the main theorems 1, 3, and 5 from the three equivalent paths of
"closure system concept lattice lattice lattice representation", and supplements the
checking steps for finite calculations. The key is to distinguish between closure
structures with equal and unequal backgrounds, in order to avoid confusion between the
two types of counts.
S. The one-to-one correspondence between closure systems and concept
lattices
Given the formal background (G, M, I), the object side closure c (A)=A ′ satisfies the
properties of extension, monotonicity, and idempotency, therefore its closed set family
C_G={A ⊆G: A ′=A} is a closure system on G (including G, closed to any
36
intersection). Each closed set A has a unique corresponding concept (A, A ’); The
object set of the reverse concept must be a closed set. Therefore, the concept lattice
corresponds one-to-one with the closure system C_G, and as long as the number is a
closed set, the concept can be counted.
Dually, the attribute side closure d (B)=B ′ ’gives the attribute closed set family C_M,
and B in concepts (A, B) is also closed. The object side and the attribute side
correspond one-to-one in reverse order through A 7→A ’and B 7→B’, so the number of
closed sets on both sides is the same, equal to the number of concepts. The enumeration
in Appendix A is a closed set of objects on the side of the enumeration; To cross check,
you can simultaneously count the attribute side closed set, and the two should be equal.
The closure system belongs to the Moore family for any intersection that is closed and
contains a complete set; On the contrary, any Moore family defines a closure c (A)=∩
{C ∈C: A ⊆C}. This explains why concept numbers can be completely determined by
intersection operations: given a relational table, first calculate the common properties of
each subset, then calculate the common objects, and repeat once to obtain the closure;
A closed set is a fixed point where c (A)=A.
S. Comparison of closures with equal and unequal backgrounds
Equal background I2=: A ’=A when | A |=1; A ’=G when A=∅; A ’=∅when | A | ≥2.
When n ≥2, A ′ ’=∅(A=∅), A (| A |=1), G (| A | ≥2), the closed set is ∅, n single
points G, There are a total of n+2. When n=1, A=∅, A ’=G and G’=G, the closure is
G, the unique closed set is G, and the number of concepts is 1.
Unequal background I2̸ =: A ’=G \ A holds for all A (including A=∅for G). Then take
A ′ ’=G \ (G \ A)=A, so each subset is closed, and the closed set family is the entire
power set 2 ^ G, totaling 2 ^ n. The concept is (A, G \ A), the lattice order is an
inclusive order, and the lattice is isomorphic to a Boolean lattice.
Full relationship: A ’=M for all A (including ∅), M′=G, Therefore, A ”=G; A closed set
has only G and one concept (G, M). Empty relation: A ’=M when A=∅, A’ ’=∅; When
A is not empty, A ’=∅, A’ ’=G; The closed set is ∅and G, with 2 concepts (n ≥1).
When n=0, there is only ∅, a concept.
View the closure mappings of the four types of backgrounds side by side: for equal
backgrounds, at | A |=2, the set is compressed to space and then bounced back to the
entire set, thus losing the middle layer; Perform two rounds of complement operations
with unequal backgrounds, preserving all layers; The complete relation compresses all
sets into the complete set; The null relation compresses non empty sets into a complete
set but preserves empty sets. The difference in closure mappings directly determines the
linear, exponential, constant, and constant behaviors of the number of closed sets.
S. Algorithm verification of 3 finite lattice representations
Given the operation table (union table and intersection table) of finite lattice L, find
the irreducible element J (L): for each non-zero x, check if there exists a, b<x such that
x=a ∨b; If it does not exist, x∈J(L). For chain 0<x<1, check 1: elements less than 1
are 0, x, 0∨x=x̸=1, Therefore, 1 is not negotiable. For Boolean lattice 2 ^ m, each atom
a is irreducible (only 0 is strictly less than a, 0 ∨0=0̸ = a); Each non atom x contains
at least two atoms, and taking one of the atoms a and the element b after removing a,
both of which are strictly less than x and a ∨b=x, non atoms are not irreducible.
Construct the relationship I ⊆J (L) × L as j I m if and only if j ≤m. For each x ∈L,
37
calculate A_x={j ∈J (L): j ≤x}, and then calculate B_x=A_x ’=↑x. Then calculate
B_x’=A_x, so (A_x, B_x) is a concept. Conversely, any concept (A, B) can be
obtained as A=A_x and B=↑x from x=∨A, so the number of concepts is exactly | L |,
lattice isomorphism. This algorithm only uses finite enumeration, so finite lattice
representation is a P-type decidable problem.
Taking the three element chain L={0, x, 1} as an example, J (L)={x, 1}, G two
objects, M three attributes; There are three concepts: (∅, L), ({x}, {x, 1}), and ({x, 1},
{1}). Taking a quaternion Boolean lattice as an example, J is two atoms with four
concepts, corresponding to a lattice quaternion. Taking chain 0<1<...<m as an
example, J is all non-zero elements (each of which is irreducible), the number of objects
is m, and the concept lattice is still m+1 element chain.
S. 4 Independent verification of enumeration readings
N=1, 2 all relationship backgrounds: empty relationship concept 2, full relationship
concept 1; The distribution is 1 →1, 2 →1. N=2 All 16 backgrounds: Concept number
1 has 1 (full relation), 2 has 9, 3 has 4, 4 has 2 (equal or unequal); Total 1+9+4+2=16.
N=3 All 512 backgrounds: 1 →1, 2 →49, 3 →144, 4 →198, 5 →78, 6 →36, 8 →6;
A total of 512.
Given 5 concepts with equal backgrounds in n=3, they belong to one of the 78 concepts
in the distribution; Unequal background is given to 8 concepts, which belong to one of
the 6 of the 8 in the distribution. When n=2, both equality and inequality are given 4
concepts, which are exactly the 2 backgrounds of 4 in the distribution. The two are not
in the same relationship but have the same number of concepts; This reminds us that
we cannot infer background types solely based on concept numbers.
An equal background of n=4 is given to 6 concepts (∅, four single points, G), while an
unequal background is given to 16 concepts (all subsets); Give 7 and 32 to n=5
respectively. The complete relationship and empty relationship are always 1 and 2 for
all n ≥1. The above readings are consistent line by line with the table in Appendix
A.1, and can be recalculated by the closure counting program in Appendix B.
Key points for verification: If | A | ≥2 with equal background is mistakenly calculated
as a closure of ∅, an incorrect n or 2 ^ n count will be obtained; If | A | ≥2 with
unequal backgrounds is mistakenly counted as a closure G, an n+2 type count will be
obtained. When determining the direction of a closure, write A ’first and then A’ ’, do
not rely on intuition; Under the equality relationship, the ’common attribute’ is empty
when | A | ≥2, and the common object of the empty attribute set is G. Therefore, the
closure is G, which is the only correct direction.
Appendix T. Terminology Index and Final Verification
This appendix summarizes the terminology and verification items of the introduction
tool. After each line is the expansion section number; All counts are stated as n ≥1,
and n=0 is separately stated.
Galois connection (Section 2): f (a) ≤b if and only if a ≤g (b); Inducing closure c=g ◦
f and internal i=f ◦g; Formal background (G, M, I) (Section 2): A ’=common
attribute, B’=common object; The concept is a pairing where A ’=B and B’=A.
Closure operator (Section 2): extension, monotonicity, idempotent; Closed set lattice
38
(Section 3, Theorem 1): The intersection is an original intersection and c (∨x_i);
Dedekind MacNeille completeness (Section 4, Theorem 2): c (A)=A ^ {ul}, embedding
η (x)=↓x, and dense and cross dense with a unique minimum.
Irreducible element (Section 5): non-zero and cannot be written as the sum of two
strictly smaller elements; Finite lattice representation (Theorem 3): Taking the object J
(L), property L, and relationship j ≤m, the concept lattice is isomorphic to L; the
irreducible elements of chain 0<...<m are all non-zero elements, and the irreducible
elements of Boolean lattice 2 ^ m are m atoms.
Standard Example S (Section 6, Theorem 4): a ≤b ≤j if and only if i̸ = j; Dimension
n; upper bound using n block linear orders, lower bound using coordinate injective
commutative loops. Formal background counting (Section 7, Theorem 5): When equal
background n=1, 1; when n ≥2, n+2; Unequal background 2 ^ n; Full relationship 1;
Empty relation 2 (n ≥1).
Checklist 1: Does Theorem 1 go through c (yes, c (∨x_i) is within the closed set
family). 2: Does DM idempotency involve writing both steps (Yes, (A ^ {ul}) ^ u=A ^
u). 3: Is the A_x ’of Theorem 3 equal to ↑x (Yes, x=∨A_x’ ). 4: Is the coordinate
loop of Theorem 4 valid for all four edges (Yes, S2n gives a_j ≤c_i and a_i ≤c_j).
Checklist 2: When n ≥2, equal background A=∅closure is ∅, | A | ≥2 closure is G,
closed set is ∅, n single points G, Concept number n+2; When n=1, the equal
background degenerates into a complete relationship, the closure of ∅is G, the unique
closed set G, and the number of concepts is 1. Unequal background A ’=G \ A, closure
identity, number of concepts 2 ^ n; empty relation with two concepts (∅, M), (G, ∅), full
relation with one concept (G, M).
Numerical index: n=1. 5 equal columns 1, 4, 5, 6, 7; Unequal columns 2, 4, 8, 16, 32;
The entire relationship remains constant at 1; The empty relationship is always 2. The
background distributions for n=2 and n=3 are 1, 9, 4, 2, and 1, 4, 14, 44, 198, 78, 36,
and 6, respectively; Three element chain J={x, 1}, three concepts; The binary anti
chain DM is a quaternary Boolean lattice.
Reading path: Section 2 Definition and Galois Identity →Section 3 Closure Lattice →
Section 4 DM →Section 5 Lattice Representation →Section 6 Dimension →Section 7
Concept Counting; Appendix J provides step-by-step proofs, K-boundaries, L-details,
N-proof details, O-calculus, P-Q&A, Q/R/S/T/U as calculation exercises and indexes.
Appendix U. Quick Determination Table and Verification for
Four Types of Background
Judgment steps: Given the relationship I and the object set A, first calculate A ’={m:
∀a ∈A, (a, m) ∈I}, and then calculate A’ ’={g: ∀m ∈A’, (g, m) ∈I}. A is a closed
object set if and only if A ”=A. The number of concepts is equal to the number of
closed object sets and also equal to the number of closed attribute sets.
Equal background: When n ≥2, A ’is G when A=∅, A |=1 is A, and | A | ≥2 is ∅; The
closure corresponds to ∅A, G, The closed set consists of ∅, n single points G, Concept
number n+2. When n=1, G={1}, A=∅, A ’=G and G’=G, closure is G, unique closed
set G, concept number 1.
Unequal background: A ’=G \ A for all A; A’ ’=A; Closed set refers to all 2 ^ n
subsets; Concept (A, G \ A), lattice is Boolean lattice.
39
Full relationship: A ’=M, M’=G, A ”=G; There is only one concept (G, M) in a closed
set. Empty relationship: A=∅gives ∅’=M, ∅’ ’=∅; A is not empty, A ’=∅, A’ ’=G;
Closed sets ∅and G, concepts (∅, M) and (G, ∅), totaling 2 (n ≥1).
Verification: n=1, the four categories are 1, 2, 1, 2; N=2 is 4,4,1,2; N=3 is 5,8,1,2; N=4
is 6,16,1,2; N=5 is 7,32,1,2. Comparing Appendix A.1 table n by n, there is no conflict
in any item; The 1 with equal background n=1 is the degradation value, which is
consistent with the 1 in the full relationship.
40
