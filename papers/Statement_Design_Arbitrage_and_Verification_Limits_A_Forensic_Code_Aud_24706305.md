---
title: 'Statement-Design Arbitrage and Verification Limits: A Forensic Code Audit of the openai/NavierStokesAndEuler
  Repository'
authors: El Sayad, Abdelrahman, John
date: '2026-12-01'
zenodo_version: '1'
doi: 10.5281/zenodo.24706305
zenodo: https://doi.org/10.5281/zenodo.24706305
license: cc-by-4.0
pdf: papers/Statement_Design_Arbitrage_and_Verification_Limits_A_Forensic_Code_Aud_24706305.pdf
markdown: papers/Statement_Design_Arbitrage_and_Verification_Limits_A_Forensic_Code_Aud_24706305.md
record_id: '24706305'
---
# Statement-Design Arbitrage and Verification Limits:** **A Forensic Code Audit of the** **openai/NavierStokesAndEuler Repository
Abdelrahman El Sayad John

November 2026


**Abstract**


The repository openai/NavierStokesAndEuler (commit f9e8bc5; 641 _,_ 332 lines across 2 _,_ 659
files) contains a machine-checked proof of a theorem asserting the existence, for every _ν_ _>_ 0,
of a smooth divergence-free velocity field with compact spatial support, zero initial datum,
bounded kinetic energy, and unbounded _L_ _[∞]_ norm at _t_ = 1, together with the nonexistence
of any global finite-energy solution of the same forced problem. Macroscopic caveats of that
statement—the identically zero initial datum, and a forcing term defined as the residual of the
constructed field—have been noted in public discussion and are consistent with the repository’s
own documentation; we do not re-litigate them here.

This paper instead isolates two _structural_ mechanisms that explain how proof closure is
achieved, and what that closure does and does not certify. The first is the _Non-Evaluated Constant_
_Barrier_ : every quantitative constant in the analytic chain is introduced by an existential binder

or by Classical.choose, so the kernel verifies that some constant exists and never that it is
the right size or dimension. The barrier is a consequence of which quantities are reflected into
_types_ : exponents that appear as indices (the _ℓ_ _[p]_ exponent, the differentiability order) are checked

by unification and a wrong one is a type error, whereas a multiplicative constant inhabiting
_∃C_ _≥_ 0 _,_ _∀x,_ _∥Tx∥≤_ _C ∥Sx∥_ is checked only for inhabitation. Unification decides agreement
with the _declared_ type family, not the fitness of that family as a model of the intended problem:
a consistently misspecified exponent elaborates without complaint, so the guarantee is internal
consistency, not correspondence. We show this is epistemic, not logical: the headline theorem
mentions no constant, so the barrier cannot make it false, but it forecloses effective bounds,
machine dimension analysis, and any claim that the constants are small enough for a subsequent
numerical step.

The second is _Anisotropic_ _Viscous_ _Scaling_ _under_ _the_ _generalized_ _cone_ : the repository’s own
pullback identities show that _∂s_ [2] [multiplies] [the] [profile] [weight] _[q][b]_ [by] _[q][−]_ [2] [while] _[∂]_ _z_ [2] [multiplies] [it]


_s_ [2] [multiplies] [the] [profile] [weight] _[q][b]_ [by] _[q][−]_ [2] [while] _[∂]_ _z_ [2]


pullback identities show that _∂s_ [2] [multiplies] [the] [profile] [weight] _[q][b]_ [by] _[q][−]_ [2] [while] _[∂]_ _z_ [2] [multiplies] [it]

by _q_ _[−]_ [2] _[D]_ [(] _[h]_ [)] with _D_ ( _h_ ) = [1] _[−]_ _[h]_ [.] [Because] [2] _[D]_ [(] _[h]_ [)] _[ ∈]_ [(0] _[,]_ [ 1)] [on] [the] [admissible] [range] [0] _[ < h <]_ [1] [,] [the]


by _q_ _[−]_ [2] _[D]_ [(] _[h]_ [)] with _D_ ( _h_ ) = [1] 2 _[−]_ _[h]_ [.] [Because] [2] _[D]_ [(] _[h]_ [)] _[ ∈]_ [(0] _[,]_ [ 1)] [on] [the] [admissible] [range] [0] _[ < h <]_ [1] 2 [,] [the]

Laplacian acts on profile weights as a sum of _two_ distinct homogeneous pieces, of degrees _b −_ 1
(radial) and _b −_ 2 _D_ ( _h_ ) (axial). The radial degree is _b −_ 1, which is also the weight an isotropic

Laplacian carries in _q_ ; the axial degree equals it only at _h_ = 0, and the two differ by 2 _h_ . The
viscous operator therefore cannot be treated as a single homogeneous degree-( _−_ 2) object in the
exponent ledger, and the geometric container _|z| < q_ _[D]_ is what absorbs the mismatch.

Both mechanisms share one root: the kernel audits arithmetic that is reflected into types
and is silent about arithmetic that is not. We state precisely what the artifact verifies (no
declared axioms, no native_decide, no unsafe, no partial, no implemented_by; exact exponent
arithmetic; a comparison theorem whose hypotheses are nearly empty) and what it does not
(any numerical size, any dimension, any physical realizability). The conclusion is a verdict about

statement design and verification scope, not about soundness: the logical integrity of the artifact
is robust, and the theorem it states is machine-checked against the statement it encodes. Kernel


1


acceptance of the whole-space library was reproduced on Linux (9,580 build jobs, exit 0, 817
modules; first in a virtual machine, then from a pristine clone in continuous integration), after the
pinned prerelease toolchain’s lake was found to abort on current macOS; #print axioms on the
four R3 theorems reports only propext, Classical.choice and Quot.sound, with no sorryAx. A
build verifies terms rather than statements, so the statement was checked separately: Comparator
exports the challenge and the solution against the same target list—both the whole-space and
the periodic theorem among its targets—replays the solution in a fresh kernel, and passes; an
independent second kernel (nanoda) accepts the same export as well (E75, §7). No step of the
upstream proof is shown to be false. The stated whole-space result matches the data and the
conclusion of alternative (C) of the Clay statement—zero is an admissible datum, and a smooth
compactly supported force is stronger than Clay’s rapid-decay requirement—and it is silent on
the unforced alternatives (A) and (B). The periodic Navier–Stokes corollary is audited separately
as alternative (D) (audit log, E70), with its comparator bridge in both directions; its axiom
footprint, which E70 could only infer, was printed on a clean clone in continuous integration and
is the same three axioms, so (C) and (D) now rest on the same kind of evidence (E73). The
Euler development in the same repository was outside this audit; its Comparator challenge has
since been executed and passes on both kernels, which checks the two Euler theorems against
their statements and reads no estimate inside their proofs (E79). Those statements are the
two declarations the repository’s own metadata designates as its Euler formalizations, and the
challenge’s solution class is proved equivalent to the development’s rather than assumed to match
(E80). E81 then compares them with the Euler paper’s Theorem 1.1: the encoding is stronger

than the paper in five respects and weaker in two—the challenge’s _C_ [1] limsup is the sum of the
velocity and gradient suprema, while the paper asserts the gradient alone diverges, and the
lifespan is taken over a Sobolev class not proved to contain the paper’s smoothly evolving solution
(E82); the development proves the gradient-only statement (maximalGradientNorm_limsup), its

axiom footprint on a runner is the three permitted axioms with no sorryAx (E84), and the
Comparator target list does not contain it. Finally, the repository publishes the prose account it
formalizes, and this audit now holds that account against the tree: the 166-page paper is mapped
section by section onto the modules that realise it, ten sections and three appendices, each row
labelled by what backs it—a citation in the source, an object match, or a family resemblance
(E89). Five paper sections are named in the source at all, and eight of the thirteen rows rest

on something weaker than a citation, so the map is section-level and not a clause-by-clause
reconciliation.


**Keywords:** formal verification, Navier–Stokes equations, similarity ansatz, dependent type theory,
proof auditing, statement design.
**Data availability:** commit f9e8bc5 of openai/NavierStokesAndEuler; audit log ns-audit/AUDIT_LOG.md,
entries E0–E148. Every code citation below is a path:line pair in that commit. Kernel acceptance
was reproduced on the NavierStokes library; see §8.3.

### Contents
**1** **Introduction** **4**
1.1 The artifact . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
1.2 What the artifact proves . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
1.3 Two halves, of very different cost . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
1.4 Two structural findings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
1.5 Relation to the macroscopic caveats . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
1.6 Method and reproducibility . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
1.7 Three kinds of claim, and which ones this audit makes . . . . . . . . . . . . . . . . . 7


2


**2** **Preliminaries:** **notation** **and** **the** **two** **spaces** **8**
2.1 Alternative (D) and the pressure-periodicity clause . . . . . . . . . . . . . . . . . . . 9
2.2 The periodic corollary, audited as alternative (D) . . . . . . . . . . . . . . . . . . . . 9


**3** **The** **Non-Evaluated** **Constant** **Barrier** **10**
3.1 Three exhibits . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
3.2 Why the kernel cannot see it: indices versus terms . . . . . . . . . . . . . . . . . . . 11
3.3 Epistemic, not logical . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
3.4 The contrast case: exponents that _are_ checked . . . . . . . . . . . . . . . . . . . . . . 12
3.5 Consequence for the “fully verified” reading . . . . . . . . . . . . . . . . . . . . . . . 12


**4** **Anisotropic** **Viscous** **Scaling** **under** **the** **Generalized** **Cone** **13**
4.1 The coordinates . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
4.2 The pullback and its four exact derivative identities . . . . . . . . . . . . . . . . . . . 13
4.3 The Laplacian is a sum of two homogeneous weights . . . . . . . . . . . . . . . . . . 14
4.4 The container absorbs the mismatch . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
4.5 Why the exponent ledger cannot see this . . . . . . . . . . . . . . . . . . . . . . . . . 16


**5** **Three** **interface** **audits** **16**
5.1 Pressure non-locality and the spatial decay boundary . . . . . . . . . . . . . . . . . . 16
5.2 Temporal interface regularity at the initial rest margin . . . . . . . . . . . . . . . . . 17
5.3 Divergence-free cutoff corrections in the torus interface . . . . . . . . . . . . . . . . . 18


**6** **Packet** **time-width** **compression:** **derived,** **with** **one** **conditional** **link** **19**
6.1 The object is a packet, not a pulse . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19
6.2 The halving is a theorem about one geometric sequence . . . . . . . . . . . . . . . . 19
6.3 One link is a hypothesis, and the join is made elsewhere . . . . . . . . . . . . . . . . 19
6.4 Grade is the derivative order . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 20
6.5 Three things the compression is not . . . . . . . . . . . . . . . . . . . . . . . . . . . 20


**7** **The** **Classical.choice** **that** **selects** **the** **scale** **regime** **21**
7.1 The five links . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21
7.2 Where the compression is spent . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21
7.3 Instrumental, not constitutive . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22
7.4 Logical closure, numerical opacity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22


**8** **Conclusion** **22**
8.1 The verdict . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22
8.2 What the theorem says, in one sentence . . . . . . . . . . . . . . . . . . . . . . . . . 23
8.3 Scope and limitations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24
8.4 Implications beyond this repository . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27


**A** **Artifact** **index** **27**


**B** **Non-claims** **28**


3


### 1 Introduction
**1.1** **The** **artifact**

The repository under audit is a Lean 4 development, built on Mathlib 4, of a theorem about
the three-dimensional incompressible Navier–Stokes equations. It is large: 641 _,_ 332 lines in 2 _,_ 659
files, excluding the transitive dependency closure (the frequently quoted figure of 28 _._ 6 million
lines is the lean4export closure including Mathlib, not this repository). It is also unusually
clean at the level of foundational hygiene: no axiom declaration, no native_decide, no unsafe,
no partial def, no @[implemented_by], and no sorry reachable from the proof roots. The
single sorry-bearing module, ComparatorChallenges/NavierStokes.lean, is unreachable: a search
for import ComparatorChallenges over NavierStokes/, Euler/, NavierStokes.lean and Euler.lean
returns nothing, and the module’s own header states that neither the proof root nor the submission
imports it. The repository reports acceptance by nine independent external checkers; we did not
re-run them, apart from Comparator, which was run and passes on both of its challenges (E75, E79)
(§8.3).

This is, by any measure, a serious piece of proof engineering. The question this paper asks is
not whether it compiles. The question is what, precisely, the compiled object certifies.

The audit is confined in depth to that whole-space forced result. The periodic corollary is
examined in §2.2 as alternative (D): its statement, its derivation from the whole-space theorem,
and its comparator bridge in both directions. That examination is a reading of the statement
and the architecture of the proof, not an independent audit of the periodic development’s own
machinery—the periodization lemmas, the periodic uniqueness theorem and the integration-by-parts
layer beneath it are read rather than sampled (E83, E85, E86), though not re-proved—and the one
empirical obligation it left, the axiom print, is discharged in (E73). The Euler development in the
same repository was outside this paper until E79, which runs its Comparator challenge end to end:
the library builds from a clean clone (10,603 jobs, 50 min 11 s), both Euler theorems are accepted
by the builtin kernel and by nanoda, and their axiom footprint is propext, Classical.choice
and Quot.sound with no sorryAx. That checks two proofs against two statements. E80 then
checks the statements: the two are the declarations formalization.yaml:72--94 designates, both
in Euler/Solution.lean, and the passage between the challenge’s ordinary-function class and the
development’s smooth– _L_ [2] fields is a proved equivalence (exists_sobolevSolution_iff), with the
decay and norm clauses bridged by initialVelocityConditionDecay_of_compact and the three
norm identities. No estimate inside the Euler development was read, so no mathematical claim made
here applies to it. E81 compares the two statements with the Euler paper’s own Theorem 1.1, clause
by clause: the encoding is stronger than the paper in five respects and weaker in two—the challenge’s
_C_ [1] limsup adds the velocity supremum to the gradient’s, while the paper asserts only the gradient’s
divergence, and the lifespan is defined over a class not proved to contain the paper’s smoothly evolving
solution. The development proves the gradient-only statement (maximalGradientNorm_limsup) and
its axiom footprint is the three permitted axioms (E84); the accepted statement does not ask for it.


**1.2** **What** **the** **artifact** **proves**

The headline declaration is a five-line corollary of a longer construction.


Listing 1: (NavierStokes/R3/ProblemStatement.lean:150) The statement the repository calls
breakdownStatement .


4


The predicate CandidateProperties (NavierStokes/R3/ProblemStatement.lean:92) bundles
twelve fields; the ones that matter here are velocity_smooth and pressure_smooth ( _C_ _[∞]_ on
the pre-singular domain), speed_unbounded (lim sup _t↑_ 1 _∥u_ ( _t_ ) _∥∞_ = _∞_ ), zero_initial_velocity
( _u_ (0 _, ·_ ) _≡_ 0), divergence_free, force_smooth and force_support (smooth, with time support in

_t >_ 0), compact spatial support for _u_ and _p_, and the equation itself:


navier_stokes : _∂tu_ + ( _u · ∇_ ) _u −_ _ν_ ∆ _u_ + _∇p_ = _f_ on (0 _,_ 1) _×_ R [3] _._


The refined form actually proved adds a rest interval: theorem_1_1_with_initial_rest
(NavierStokes/R3/Theorem.lean:26) produces _u_ _≡_ _p_ _≡_ 0 for _|t|_ _≤_ 3/8, and theorem_1_1
(NavierStokes/R3/Theorem.lean:46) is the constant-free restatement. In prose:


For every _ν_ _>_ 0 there exist _u, p, f_ and a compact _K_ _⊂_ R [3] such that _u, p_ are smooth
and divergence-free on the pre-singular domain with spatial support in _K_, _f_ is smooth
with time support in _t >_ 0, the forced Navier–Stokes system holds identically, _u ≡_ _p ≡_ 0
on _|t| ≤_ 3/8 (so _u_ (0 _, ·_ ) = 0), sup _t∈_ [0 _,_ 1) 12 _[∥][u]_ [(] _[t]_ [)] _[∥]_ 2 [2] _[<][ ∞]_ [,] [lim sup] _t↑_ 1 _[∥][u]_ [(] _[t]_ [)] _[∥]_ _∞_ [= +] _[∞]_ [,] [and] _[no]_

global smooth finite-energy solution of the same forced problem starting from the zero
datum exists.


That proposition is the repository’s Theorem 1.1, not Clay’s alternative (C) as written. The
bridge is the Comparator challenge, and E76 checks it clause by clause against Fefferman’s text:
each numbered condition of (C) and (D) - the equation, incompressibility, the initial condition,
the decay bounds (4), (5), (8), (9), the smoothness and energy clauses (6), (7), (10), (11), and
the pressure-periodicity erratum - maps onto a named field of InitialVelocityConditionDecay,
ForceConditionDecay, NavierStokesExistenceAndSmoothnessRn and their periodic counterparts,
with no clause missing, weakened, or strengthened. Two reading conventions are named rather than
hidden: _C_ _[∞]_ on the closed half-space is ContDiffOn on R [3] _×_ [0 _, ∞_ ), and the multi-index bounds are
carried as iterated Fréchet operator norms, which dominate every _|∂_ _[α]_ _|_ up to a constant that the
existential absorbs.


**1.3** **Two** **halves,** **of** **very** **different** **cost**

The statement is a conjunction, and the two conjuncts have almost nothing to do with each other.
Separating them is the first step of any honest accounting.

**Proposition** **1.1** (Naming the force is free; smoothing it is not) **.** _Let_ _u ∈_ _C_ _[∞]_ ([0 _,_ 1) _×_ R [3] ; R [3] ) _be_
_divergence-free_ _on_ [0 _,_ 1) _×_ R [3] _,_ _compactly_ _supported_ _in_ _x_ _uniformly_ _in_ _t,_ _with_ _u_ _≡_ 0 _for_ _t_ _≤_ 3/8 _,_
_with_ lim sup _t↑_ 1 _∥u_ ( _t_ ) _∥∞_ = _∞,_ _and_ _with_ sup _t∈_ [0 _,_ 1) _∥u_ ( _t_ ) _∥_ 2 _< ∞._ _Put_ _p_ := 0 _,_ _let_ _K_ _be_ _the_ _closure_ _of_
⋃︁ (︁ )︁


_t∈_ [0 _,_ 1) [tsupp]


(︁


_u_ ( _t, ·_ )


)︁


_,_ _and_ _set_


_f_ := _∂tu_ + ( _u · ∇_ ) _u −_ _ν_ ∆ _u_ _on_ [0 _,_ 1) _×_ R [3] _._


_Then_

_(i)_ _f_ _is_ _C_ _[∞]_ _on_ [0 _,_ 1) _×_ R [3] _,_ _satisfies_ tsupp _f_ ( _t, ·_ ) _⊆_ _K_ _for_ _every_ _t ∈_ [0 _,_ 1) _,_ _and_ _is_ _identically_ _zero_

_for_ _t ≤_ 3/8 _;_


5


_(ii)_ _navier_stokes_ _holds_ _identically_ _on_ (0 _,_ 1) _×_ R [3] _;_

_(iii)_ _every_ _field_ _of_ _CandidateProperties_ _except_ _force_smooth_ _and_ _force_support_ _holds_ _of_ _the_

_slab_ _data._

_What_ _does_ not _follow_ _is_ _the_ _pair_ _of_ _global_ _fields:_ _a_ _C_ _[∞]_ _extension_ _of_ _f_ _to_ R [4] _,_ _and_ _the_ _compact-support_

_condition_ _stated_ _for_ _a_ _function_ _on_ R [4] _._

_Proof._ For (i): _f_ is a finite combination of _C_ _[∞]_ operations applied to _u_ on an open slab on which
every term is smooth, so it is _C_ _[∞]_ there; its spatial support is inherited from _u_, and it vanishes near
_t_ = 0 because _u_ does. For (ii): the equation is an identity by the definition of _f_ . For (iii): substitute
(i) and (ii) into the field list. No step extends _f_ to _t_ = 1: force_smooth is a statement about R [4],

and _f_ has been defined on a proper subset of it.

Proposition 1.1 isolates what is genuinely free: no fluid equation is solved, a field is chosen, and
its residual is named “force”. The repository does not conceal this: originalResidual A v p :=
navierStokesResidual (velocity A v) p defines the force as the residual of the constructed fields,
and force_nonzero_of_no_global_solution (NavierStokes/R3/CandidateBreakdown.lean:53)
records, as a lemma, that any force in this class which excludes a global solution must be
nonzero somewhere at positive time:


CompactPositiveTimeSupport( _f_ ) _∧¬ ∃_ global finite-energy solution( _ν, f_ ) = _⇒∃t >_ 0 _∃x,_ _f_ ( _t, x_ ) = 0 _._


That is not an admission of a gap; it is a formal lower bound on the force, and it is the sharpest
available statement that the result is _forced_ rather than spontaneous.

The distance between Proposition 1.1 and the theorem is not a gap in the argument; it is a
second obligation, and it is the expensive one. Because speed_unbounded forces _∂tu_ to be singular
at _t_ = 1, the residual is a sum of singular terms whose combination has to cancel to all orders there.
Producing a field that blows up is easy; producing one whose residual does not is the construction.
The repository discharges that obligation in the force assembly rather than through the identity:
of_localized_fields (NavierStokes/R3/ActualCandidate.lean:76) takes _hf_ : ContDiff R _∞_ _f_ as a
_hypothesis_ and passes it straight into the force_smooth field. The ledger therefore has three entries,

not two.


_Remark_ 1.2 (What is _not_ free) _._ Two conjuncts carry the cost. The first is force_smooth: a residual defined on the pre-singular slab must be extended smoothly across the time at which its own _∂tu_ term is
singular. The second is _¬_ Nonempty(GlobalFiniteEnergySolution _ν_ _f_ ), a genuine uniqueness theorem. It is proved by classical_uniqueness_on_Icc (NavierStokes/R3/WholeSpaceUniqueness.lean:30),
whose competitor class imposes smoothness, divergence-freeness, agreement of residuals, and
uniform finite energy—and nothing else: no pressure norm, no spatial decay of _p −_ _q_ at infinity, no
support, growth, or derivative hypothesis on the competitor. The pressure is eliminated through
a Riesz pairing, and the Gronwall constant is uniform in the localization radius by binder order
( _∃D_ _≥_ 0 _,_ _∀R_ _≥_ 1). A tautological force does not buy any of that; a wrong force class would

destroy it. So the ledger reads: _naming_ = free; _smoothing_ = the construction; _comparison_ = the
mathematics.


**1.4** **Two** **structural** **findings**

Section 3 isolates the _Non-Evaluated_ _Constant_ _Barrier_ : the analytic chain is quantitatively vacuous
at the level of constants, and this is invisible to the kernel for a type-theoretic reason, not an
accidental one. Section 4 isolates _Anisotropic_ _Viscous_ _Scaling_ : the repository’s own pullback


6


identities show that the Laplacian is a sum of two homogeneous pieces in the similarity weight—the
radial group of degree 1, the axial group of degree 2 _D_ ( _h_ ) = 1 _−_ 2 _h ∈_ (0 _,_ 1)—so that no admissible
member of the family is isotropically self-similar.

The two findings are instances of one principle, stated in §3.2: _the_ _kernel_ _audits_ _arithmetic_ _that_
_is_ _reflected_ _into_ _types,_ _and_ _is_ _silent_ _about_ _arithmetic_ _that_ _is_ _not._ Constants in existential binders

and real exponents inside definitions are not reflected.


**1.5** **Relation** **to** **the** **macroscopic** **caveats**

Public discussion of this repository has concentrated on two features: the zero initial datum, and
the forcing term. Both are real, both are statement-level, and neither is the subject of this paper.
We take them as given and ask a different question: given that statement, what does the proof
_certify_ about it? The answer is not “everything the compiler checked”. The distinction matters

because “machine-checked” is routinely read as “numerically and dimensionally reliable”, and §3
shows that reading is false here for a structural reason that will recur in any large formalization of a
quantitative PDE estimate.


**1.6** **Method** **and** **reproducibility**

The audit proceeds by reading proof terms and binder sequences, not by re-elaborating them. For
each claim we record the declaring file and line, the binder order where it matters, the informal
statement in standard notation, and a dimensional check. Where a matrix of review tasks named a
file or declaration that does not exist at f9e8bc5, the log records the missing premise and points
at the module that actually carries the content, rather than inventing a lemma. Of the thirty-five
tasks in the final review matrix, nineteen were answered from declarations that exist under the
names given; sixteen required premise correction (audit log, E46 and E47).

Counts are re-derived from the source text rather than from earlier totals. An earlier revision
reduced the denominator of the result ledger from 74 to 73 on the finding that the per-kind
breakdown counted 38 lemmas where the text has 37 (E135). E165 restores 74: the thirty-eighth
lemma is _Lemma_ _6.3_ _(Number_ _of_ _relevant_ _labels)_, a titled statement that the reduced scan’s pattern
could not match. The same entry restores Lemma 10.2 to the partial column and records Proposition
7.5 as weaker-but-sufficient rather than an exact match.


**1.7** **Three** **kinds** **of** **claim,** **and** **which** **ones** **this** **audit** **makes**

The results here are easy to over-read, so we separate three kinds of assertion and say which kind
each one is.


1. **A** **property** **of** **the** **formalized** **code.** Something true of the source at f9e8bc5: a binder appears in this order, an identity is closed by rfl, a record field is inhabited by Classical.choose,
a module is not imported by the proof root. Claims of this kind are settled by reading, and
every one in this paper carries a path:line pair.

2. **A** **limitation** **on** **what** **the** **formalization** **establishes.** A claim about the _type_ rather
than the _term_ : no numeral is recovered from an existential constant, no unit is weighed, no
homogeneity class is asserted. Such a limit can hold of a development whose theorem is also
true, and it is the kind of claim both findings make.

3. **A** **mathematical** **error** **that** **invalidates** **a** **proof** **step.** An estimate that is false, an
exponent that is wrong, an inference that does not follow. This is the only kind that bears on


7


whether the theorem is true, and it requires naming the step, its path:line, and the inequality
that fails.


Sections 3 and the anisotropy section establish claims of the first kind and draw consequences
of the second; the three interface audits record identities of the first kind. No claim of the third
kind is made anywhere in this paper. The one place the audit briefly made such a claim - that the
anisotropic weights admitted no order-by-order expansion - is recorded and withdrawn in the log
(E63), because the source contradicted it. That withdrawal is the standard the remaining claims


are held to: a category-three assertion survives only if the defective step can be exhibited.


A fourth outcome has since been forced by the log, and it is not one of the three. When a
paper clause quantifies over the _derivation_ rather than over the fields—how many derivatives of
each source an estimate consumes—the object language has no predicate for it. Lean terms are
finite, so “finitely many input derivatives” cannot fail, and there is no proposition to state. The
third clause of Lemma 9.7 is of this kind (E133). The audit records such a clause as _unstatable_
rather than missing, and does not count it as evidence of a gap; it is distinct from a query that
used the wrong name (E94) and from a component stated in place of a statement (E129).

Two rows run the other way and belong in the same paragraph, because they are the same
observation with the sign reversed: the development is _stronger_ than the prose where it states the
Fréchet derivative of the torus inverse rather than the equation for its series (E132), and where it
drops the flat error term of the residual estimate instead of bounding it (E134). Neither is evidence
against the paper. They are recorded so that a later reader does not mistake the direction of the
divergence.


### 2 Preliminaries: notation and the two spaces
We write _u_ for velocity, _p_ for pressure, _f_ for the forcing, _ν_ _>_ 0 for kinematic viscosity, _ω_ = _∇× u_ for
vorticity, and _w_ := _u_ _−_ _v_ for the difference of two velocity fields. _τ_ := 1 _−_ _t_ is the time to the singular
time, _r_ = _|x_ _[′]_ _|_ the cylindrical radius, _s_ := _r_ [2] /2, and _z_ := _x_ 3 the axial coordinate. T [3] denotes the unit
torus and innerCube( _r_ ) := _{x ∈_ R [3] : _|xi| <_ 1 _−r ∀i}_ (NavierStokes/PeriodicLocalization.lean:213);
at _r_ = 1/4 this is ( _−_ [3] _[,]_ [3] [)][3][.]


at _r_ = 1/4 this is ( _−_ [3] 4 _[,]_ [3] 4 [)][3][.]

Two facts about the whole-space/torus interface are worth recording because they were the
target of an earlier hypothesis that the audit refuted. First, the whole-space development is primary
and the torus is periodized _from_ it, by a lattice sum of the cut whole-space pressure, of the form
_p_ T3( _t, x_ ) = [∑︁] _k∈_ Z [3] _[ χ]_ [(] _[x]_ [ +] _[ k]_ [)] _[ p]_ [(] _[t, x]_ [ +] _[ k]_ [)][,] [whose] [local] [finiteness] [is] [proved] [rather] [than] [assumed.] [Second,]


_p_ T3( _t, x_ ) = [∑︁] _k∈_ Z [3] _[ χ]_ [(] _[x]_ [ +] _[ k]_ [)] _[ p]_ [(] _[t, x]_ [ +] _[ k]_ [)][,] [whose] [local] [finiteness] [is] [proved] [rather] [than] [assumed.] [Second,]

agreement between the periodic and cut residuals is an exact jet identity on the inner cube,


periodicResidual_jets_eq_cut : _∂_ _[α]_ periodicResidual _A p_ ( _t, x_ ) = _∂_ _[α]_ cutResidual _A p_ ( _t, x_ )


(NavierStokes/PeriodicResidualLimits.lean:138), obtained from a germ equality of the two residual

functions rather than from a decay hypothesis. The support of the construction has radius at
most 1/4 while the inner cube has margin 1/2, so the lattice sum has no overlap and no spectral
truncation is involved.

The relevance for this paper is narrow but real: the pressure entering the comparison is determined
only up to a constant (the Riesz symbol is applied to the data and the constant is annihilated by
_∇· w_ = 0), so no pressure norm is ever assumed. That is a strength of the artifact, and it is why
the comparison survives the statement-design objections. It is also why the _quantitative_ content
has to be examined separately: with the pressure eliminated, everything that remains is a chain of
inequalities, and that chain is where §3 bites.


8


(︁


_x ∈_ innerCub


**2.1** **Alternative** **(D)** **and** **the** **pressure-periodicity** **clause**

The repository also formalizes a periodic corollary, corresponding to alternative (D) rather than
(C). Its candidate _and_ _competitor_ structures carry a clause with no whole-space counterpart
(NavierStokes/PeriodicPaperTheorem.lean:36, :54):


pressure_periodic : UnitSpatialPeriodsOn (Ico 0 1) p


Read against a statement that imposes periodicity on the velocity alone, this would narrow the
competitor class, and narrowing that class is exactly how a breakdown claim can be made to look
easier than it is. That is the objection, and it does not apply here: the official problem description
carries an erratum making explicit that in the periodic case equation (8) requires both the velocity
and the pressure to be periodic. The repository’s clause is the published hypothesis, not an addition
to it.

The clause is inert for everything in this paper, which concerns alternative (C) on R [3] and never
invokes pressure periodicity; the whole-space comparison eliminates the pressure through a Riesz
pairing instead (§5). We record one limitation in the same breath as the claim: the erratum was
not read at first hand for this audit. The attribution rests on the repository’s own reference and on
secondary descriptions, so the clause is correctly attributed rather than independently verified.


**2.2** **The** **periodic** **corollary,** **audited** **as** **alternative** **(D)**

The repository also proves a periodic statement, and it is worth separating from the whole-space
result because its quantifiers differ in a direction that favours the theorem. The corollary asserts:
for every _ν_ _>_ 0 there exist a velocity, a pressure, a force and a compact set _K_ in the interior of
the fundamental cube, such that the fields are smooth and periodic before time one, the initial
velocity vanishes, the residual equals the force, the speed is unbounded at one, and no global smooth
periodic solution exists for that same force.

Two features of the statement deserve emphasis, because each is stronger than its whole-space
counterpart rather than weaker.

First, the excluded competitor class imposes no energy bound. A competing solution must be
smooth, periodic in space (velocity and pressure), divergence-free, vanish at time zero, and satisfy
the equation for all _t >_ 0. It need not have bounded kinetic energy, a normalised pressure, or any
decay or growth condition. Excluding a larger class is the stronger theorem, so the periodic result is
not bought by weakening the competitor; if anything the whole-space alternative (C) is the more
cautious encoding of the two.

Second, the passage from the whole-space theorem is a genuine similarity, not a relabelling. The
clock _l_ [2] ( _t −_ 1) + 1 fixes the singular time at exactly one, space is compressed by 1/ _l_, the force scales
by _l_ [3] and the pressure by _l_ [2], and the viscosity is untouched. That the compressed object still solves
the equation with the transformed force is checked at the level of the residual, and the pre-initial
history introduced by the clock shift is removed before the lattice sum. The choice of _l_ is what
places the supports inside the interior of the fundamental cube, after which periodization is applied
to the fields with their post-one extensions discarded.

The adapter to the comparator runs in both directions: a candidate yields the comparator’s
exact existential quantifiers with zero datum and the argument order swapped, and a comparator
solution converts back into the excluded class. Neither direction rescales viscosity or time.

One statement-design remark, disclosed by the source itself: “support” here is not compact
support on R [3], which a nonzero periodic lift cannot have. The record intersects the support of each
time slice with the fundamental cube and places that intersection inside _K_ . Read as a claim about


9


all of R [3] the clause would be false; read against the torus, it is the intended one.

The limitation recorded in E70 was empirical, and it is now discharged: on a clean clone, the
axiom probe printed the periodic theorem, its paper corollary and both comparator adapters, and
each depends only on propext, Classical.choice and Quot.sound (E73). The four whole-space
statements had already been printed that way; these four joined them, and the same run printed
the whole-space comparator theorem as well.

### 3 The Non-Evaluated Constant Barrier
**3.1** **Three** **exhibits**

**Example 3.1** (A Sobolev constant inherited from Mathlib) **.** NavierStokes/R3/WeightedSobolev.lean:25
defines


and :42 uses it in the sharp Gagliardo–Nirenberg–Sobolev inequality for _Cc_ [1] [fields,]


_∥f_ _∥L_ 6(R3) _≤_ sobolevConstant _· ∥∇f_ _∥L_ 2(R3) _._

The constant is noncomputable: it is whatever Mathlib’s proof of the inequality produced. A derived
constant, weightedSobolevConstant := 4 - sobolevConstant + 1 (:210), is likewise opaque.

**Example 3.2** (A witness extracted from an existence proof) **.** NavierStokes/R3/LocalizedFluxEstimates.lean:176
proves

_∃C_ _>_ 0 _,_ _∀x ∈_ R [3] _,_ _D_ [2] baseWeight( _x_ ) _≤_ _C,_

by compactness of the support and continuity of the second iterated derivative, taking _C_ =
max(1 _, C_ 0). Line :184 then _names_ the witness:


with :186 and :190 recording only positivity and the bound. The term is definitionally opaque: it is
not a reducible definition, it has no computable content, and it is not characterized by any equation
beyond the inequality it was chosen to satisfy.

**Example 3.3** (A pressure functional bounded by an existential constant) **.** NavierStokes/R3/PressureFunctionals.lea
establishes


_∃C_ _≥_ 0 _,_ _∀ψ_ _∈S_ (R [3] ; C) _,_ averagedPressureDifferenceValue _W_ 0 _W_ 1 _G k ψ_ _≤_ _C_


~~√~~

fourierHNormSq 3 _ψ,_


and :279 restates it for the linear functional actually consumed by the flux estimate. The witness is
assembled from an explicit expression in the data,


∫︂


~~√~~

l2Sq _W_ 1 +


∫︂

∑︂


_i_


∑︂


_i,j_


_∥Gij∥_ _,_


_M_ = 3


~~√~~

l2Sq _W_ 0 +


_∥Gki∥_ +


_times_ an operator-norm constant _B_ supplied by exists_uniform_test_bound. So the dependence

on the data is explicit; the numerical size is not. This is the most favourable of the three cases, and
it still does not evaluate.


10


**3.2** **Why** **the** **kernel** **cannot** **see** **it:** **indices** **versus** **terms**

The three examples share a mechanism, and it is worth stating in type-theoretic rather than
rhetorical terms.


**Indices** **are** **checked.** In dependent type theory a family such as Lp C _p_ with _p_ : R _≥_ 0 _∪{∞}_,
or ContDiff R _n_ with _n_ : N _∪{∞}_, is a _type_ _family_ . A term of type Lp C 6 is not a term of type
Lp C 4. To use one where the other is expected, the elaborator must solve the unification problem
?
6 = 4, which fails. Hence: _any_ _exponent_ _reflected_ _into_ _an_ _index_ _is_ _checked_ _by_ _unification,_ _and_
_changing_ _it_ _by_ _a_ _nonzero_ _amount_ _is_ _a_ _type_ _error._ For such exponents the kernel is a complete decision

procedure— _relative_ _to_ _the_ _declared_ _type_ _family_ . It decides whether a term inhabits the type it was
given, not whether that type is the one the physics requires; a development that consistently encodes
the wrong exponent in an index elaborates exactly as smoothly as a correct one. The guarantee is
internal consistency with the specification, not correspondence between the specification and the
problem.


**Terms** **are** **only** **inhabited.** By contrast


_∃C_ : R _,_ 0 _≤_ _C_ _∧∀x,_ _∥Tx∥≤_ _C ∥Sx∥_ ( _⋆_ )


is a proposition. A proof term is checked against ( _⋆_ ) by verifying that the witness inhabits it. There
is no second, independent specification of _C_ against which the witness could be compared; the
proposition _is_ the specification. And once _C_ is produced by Classical.choose from an existence
proof, it is not merely unknown but _inaccessible_ : not reducible, not computable (noncomputable),
not inspectable by norm_num or decide, and with no defining equation.


**Consequence.** An error in an exponent that reaches an index becomes a compile failure. An error
in a multiplicative constant does not: the proposition ( _⋆_ ) remains true for _C_ replaced by 10 [6] _C_, and
every use in the repository is monotone in _C_ (each occurrence is of the form “ _≤_ _C ·_ (norm)” with _C_
in positive position), so the inflated witness inhabits the same statements. The artifact therefore
cannot distinguish a correct constant from an inflated one. We emphasize that this monotonicity
observation is a meta-argument about the proof scripts, not a machine-checked statement; it is the
reason the audit had to verify dimensions by hand (audit log, E10.7).


**3.3** **Epistemic,** **not** **logical**

It is essential not to overstate the finding. The barrier does not create unsoundness and does not
threaten the truth of the theorem.

**Proposition** **3.4** (The barrier cannot falsify the headline) **.** _The_ _type_ _of_ _theorem_1_1_ _contains_ _no_
_numerical_ _constant:_ _it_ _is_ _∀ν_ _>_ 0 _,_ _∃u ∃p ∃f ∃K,_ _CandidateProperties_ _ν u p f K ∧¬_ Nonempty( _. . ._ ) _._
_Consequently_ _no_ _assignment_ _of_ _values_ _to_ _the_ _constants_ _appearing_ _in_ _auxiliary_ _lemmas_ _can_ _change_
_the_ _truth_ _value_ _of_ _the_ _statement_ _proved._

_Proof._ Immediate from the shape of the type in Listing 1 and NavierStokes/R3/Theorem.lean:46. No
constant occurs in the binders or in the body except through CandidateProperties, whose fields
are qualitative (smoothness, support, divergence-freeness, an identity, an unboundedness statement,
and a negated existential).

What the barrier does foreclose is a specific and frequently assumed class of claims:


11


Claim Status under the artifact

The proof yields an explicit bound **No** : every constant is _∃_ -bound or
choosen.
The bound is dimensionally consistent **Not** **machine-checked** : dimensions
are a semantic layer absent from the
type theory.
The constant is small enough for the next step **No** : no step instantiates a constant by
a numeral.
The exponent bookkeeping is correct **Yes**, where the exponent reaches a type
index or a reducible definition (§3.4).
The theorem itself holds **Yes**, subject to kernel acceptance.


**3.4** **The** **contrast** **case:** **exponents** **that** _**are**_ **checked**

It would be wrong to conclude that the formalization checks nothing quantitative. The exponent
ledger does real work, and it does it precisely because its objects are reducible definitions rather
than existential witnesses.

NavierStokes/ExponentLedger.lean fixes the manuscript’s residual-order budget. Its header is
explicit that it “checks the arithmetic of those assignments, conditional on the estimates being valid”
and that it “does not define the analytic classes, construct a correction, or prove an estimate for a
PDE”. Within that scope the results are exact. The particular-correction gain is defined by a nested
minimum,


particularGain( _σ, κ_ ) = min(︁


and particular_gain_eq proves


min(min( [1] 2 _[−]_ [3] _[κ,]_ 12 _[−]_ _[κ]_ [)] _[,]_ 12 [+] _[ σ][ −]_ _[κ]_ [)] _[,]_ 25 )︁


_,_


[2] 5 for _σ_ _≥_ [1] 5


particularGain( _σ, κ_ ) = [2]


[1] _[κ][ ≤]_ [10] _[−]_ [5] _[,]_

5 _[,]_


by linarith on exact rationals. The signed correction’s gain is signedGain( _σ, κ_ ) = [2]


by linarith on exact rationals. The signed correction’s gain is signedGain( _σ, κ_ ) = [2] 5 _[−]_ _[κ]_ [under] [the]

same hypotheses, so the binding gain is [2] _[−]_ _[κ]_ [and] [the] [first] [listed] [entry] [1] _[−]_ [4] _[κ]_ [is] [slack] [by] 1 _[−]_ [3] _[κ]_ [.]


same hypotheses, so the binding gain is [2] 5 _[−]_ _[κ]_ [and] [the] [first] [listed] [entry] [1] 2 _[−]_ [4] _[κ]_ [is] [slack] [by] 101 _[−]_ [3] _[κ]_ [.]

This is the sharpest possible contrast with §3.2. The gain is a _definition_ of a real number built
from rationals; equality with a numeral is decidable by linear arithmetic, and the kernel checks it.
The Sobolev constant is a _witness_ of an existential; no numeral is available, and the kernel checks
only that the witness exists.

Two further consequences of the ledger deserve record. First, _κ_ is _never_ _defined_ in the repository: every theorem is stated for _κ_ _≤_ 1/100000, and manuscript_kappa_admissible merely
checks the numeral 10 _[−]_ [5] against that bound. The artifact therefore verifies a _range_, not the
manuscript’s choice; smaller_kappa_admissible records that 10 _[−]_ [6] works as well. Second, the
most restrictive numerical margin is the 10017 [bar-residual] [bound,] [whose] [exact] [threshold] [is] _[κ <]_ 2001
(old_difference_bar_margin_iff), three orders of magnitude above the value used. The ledger is


thus not tight, and its correctness is a statement about consistency, not optimality.


**3.5** **Consequence** **for** **the** **“fully** **verified”** **reading**

The natural reading of “machine-checked” is that the quantitative content of the paper has been
checked. On this artifact that reading fails, and it fails structurally: not because a constant is wrong,
but because the proof assistant has no mechanism by which a constant could be _right_ in a checkable
sense. The repository’s formalization is, at the quantitative level, a certificate of _consistency_ _of_ _the_


12


_exponent_ _algebra_ _and_ _the_ _implication_ _structure_ . That is a real and non-trivial achievement—it is

what catches an off-by-one in a derivative count, and such errors are the common failure mode in
this literature—but it is not a certificate of numerical or dimensional correctness.

### 4 Anisotropic Viscous Scaling under the Generalized Cone
**4.1** **The** **coordinates**

The similarity coordinates are those of the manuscript, formalized in NavierStokes/SimilarityCoordinates.lean.
With _a_ = 2 _h ∈_ (0 _,_ 1) and _τ_ = 1 _−_ _t >_ 0, the quantity _q_ = _q_ ( _τ, z_ ) is the unique positive solution of

_q −_ _z_ [2] _q_ [2] _[h]_ = _τ,_ (1)

(forwardScalar, coordinateQ_spec); the inner coordinates are


_z_
_η_ := _X_ := _[s]_
_q_ _[D]_ [(] _[h]_ [)] _[,]_ _q_


_[s]_ _D_ ( _h_ ) := [1]

_q_ _[,]_ 2


(2)
2 _[−]_ _[h,]_


matching coordinateEta (SimilarityCoordinates.lean:340) and coordinateX (:500), with _D_ at

CoordinateAlgebra.lean:19. Eliminating _η_ from (1) using _z_ = _q_ _[D]_ _η_ gives the identity _q_ (1 _−_ _η_ [2] ) =
_q −_ _z_ [2] _q_ [2] _[h]_ = _τ_, i.e. _τ_ = _q d_ ( _η_ ) with _d_ ( _η_ ) = 1 _−_ _η_ [2] ; and since _a_ = 2 _h_,


so that (1) is exactly


( _q_ _[D]_ ) [2] _q_ [2] _[h]_ = _q_ [2] _[D]_ [+2] _[h]_ = _q,_


_q d_ ( _η_ ) = _τ._ (3)


The geometric content is in (2): the level set _η_ = _±_ 1, i.e.

_|z|_ = _q_ _[D]_ [(] _[h]_ [)] _,_ (4)


is the boundary of the _generalized_ _cone_ . For _h ∈_ (0 _,_ [1]


is the boundary of the _generalized_ _cone_ . For _h ∈_ (0 _,_ [1] 2 [)] [one] [has] _[D]_ [(] _[h]_ [)] _[ ∈]_ [(0] _[,]_ [1] 2 [)][,] [so] [(][4][)] [is] [a] [paraboloid-]

like surface _|z|_ _∼_ _τ_ _[D]_ with _D_ = _h_ -dependent opening; the classical parabolic case is the opposite
endpoint _h_ = 0, where _D_ (0) = [1] [and] _[η]_ [=] _[z]_ [/] _[√][q]_ [recovers] [the] [ordinary] [parabolic] [variable.] [The]


endpoint _h_ = 0, where _D_ (0) = [1] 2 [and] _[η]_ [=] _[z]_ [/] _[√][q]_ [recovers] [the] [ordinary] [parabolic] [variable.] [The]

admissible range _h ∈_ (0 _,_ [1] [)] [excludes] [that] [endpoint,] [and] [at] _[h]_ [ =] [1] [one] [has] _[D]_ [= 0][,] [so] [the] [axial] [scale]


admissible range _h ∈_ (0 _,_ [1] 2 [)] [excludes] [that] [endpoint,] [and] [at] _[h]_ [ =] [1] 2 [one] [has] _[D]_ [= 0][,] [so] [the] [axial] [scale]

ceases to contract. The scaling group is

( _τ, z, s, q_ ) _↦−→_ ( _Qτ,_ _Q_ _[D]_ [(] _[h]_ [)] _z,_ _Q s,_ _Q q_ ) _,_ (5)

which leaves _η_ and _X_ invariant. That this group acts by _proved_ homogeneity rather than by postulation is the content of forwardScalar_scale, coordinateQ_scale_h, coordinateEta_scale_h
and coordinateX_scale_h (NavierStokes/SimilarityHomogeneity.lean); the last three derive the
scaling of the coordinate from the defining equation (1) and uniqueness of its positive branch, not
from an assumed ansatz.


**4.2** **The** **pullback** **and** **its** **four** **exact** **derivative** **identities**


**Definition** **4.1** (Profile pullback) **.** For _h_ _∈_ (0 _,_ [1]


**Definition** **4.1** (Profile pullback) **.** For _h_ _∈_ (0 _,_ [1] 2 [)][,] _[b]_ _[∈]_ [R] [and] [an] [inner] [profile] _[f]_ [:] [R][2] _[→]_ [R][,] [the]

physical profile is
(︁Φ _h,bf_ )︁( _t, s, z_ ) := _q_ _[b]_ _f_ (︁ _X, η_ )︁ _,_ ( _X, η_ ) as in (2) _,_

(NavierStokes/SimilarityProfile.lean:45). The physical partial derivatives are genuine Fréchet

derivatives along the coordinate directions: _∂tF_ := _DF_ (1 _,_ 0 _,_ 0), _∂sF_ := _DF_ (0 _,_ 1 _,_ 0), _∂zF_ :=
_DF_ (0 _,_ 0 _,_ 1) (:48–:50).


( _t, s, z_ ) := _q_ _[b]_ _f_


(︁


_X, η_


_,_ ( _X, η_ ) as in (2) _,_


Φ _h,bf_


)︁


)︁


(NavierStokes/SimilarityProfile.lean:45). The physical partial derivatives are genuine Fréchet


13


**Lemma** **4.2** (Exact weight transport) **.** _Let_ _h ∈_ (0 _,_ [1] 2 [)] _[,]_ _[b][ ∈]_ [R] _[,]_ _[f]_ _[∈]_ _[C]_ [2] _[near]_ [(] _[X, η]_ [)] _[,]_ _[and]_ _[p]_ [ = (] _[t, s, z]_ [)]

_with_ _t <_ 1 _._ _Then_


Φ _h,bf_ )︁

Φ _h,bf_ )︁


Φ _h,bf_ )︁


Φ _h,bf_ )︁


= Φ _h,b−_ 1(︁


= Φ _h,b−_ 2 _D_ ( _h_ )


(︁


)︁


_∂s_


_∂z_

_∂s_ [2]

_∂z_ [2]


(︁


(︁


(︁


(︁


_∂X_ _f_


_,_ (6)


(︁


_,_ (7)


= Φ _h,b−D_ ( _h_ )


_Zh,bf_


)︁


_,_ (8)


= Φ _h,b−_ 2(︁


_∂X_ [2] _[f]_


_∂_ [2]


)︁


)︁


_,_ (9)


_Zh,b−D_ ( _h_ ) _Zh,bf_


_where_ _Zh,b_ _is_ _the_ _explicit_ _first-order_ _coefficient_


[+] _[ d]_ [(] _[η]_ [)] _[ ∂][η][f]_ _[−]_ [2] _[ηX ∂][X]_ _[f]_
_Zh,bf_ = [2] _[η b f]_ _,_ _L_ ( _h, η_ ) = 1 _−_ 2 _hη_ [2] _,_

_L_ ( _h, η_ )


_(CoordinateAlgebra.lean:21_ _and_ _:184)._


_Proof._ Equations (6) and (7) are partialS_pullback (SimilarityProfile.lean:224) and partialZ_pullback
(:233); (8) and (9) are partialS_partialS_pullback (:279) and partialZ_partialZ_pullback
(:296). Each is proved by differentiating the pullback along the relevant coordinate using the

chain and product rules, then identifying the derivative with the stated pullback of the corresponding inner expression; the chain coefficients are the explicit rational functions qTime, etaTime,
xTime, qAxial, etaAxial, xAxial of CoordinateAlgebra.lean:138–:143, and the identifications are
time_chain_coefficient, axial_chain_coefficient. The second-order cases require the local _C_ [2]

hypothesis to differentiate the first-order identity in a neighbourhood, which is why they are stated
with ContDiffAt rather than pointwise differentiability.

_Remark_ 4.3 _._ The asymmetry between (8) and (9) is the whole point: _∂s_ transports the weight by
exactly _−_ 1, while _∂z_ transports it by _−D_ ( _h_ ). The former is a consequence of _X_ = _s_ / _q_ ; the latter of
_η_ = _z_ / _q_ _[D]_, and it is the cone’s opening exponent that appears.


**4.3** **The** **Laplacian** **is** **a** **sum** **of** **two** **homogeneous** **weights**

In the axisymmetric variables ( _s, z_ ) the Laplacian is


∆ax = 2 _s ∂s_ [2]


_s_ [2] [+ 2] _[ ∂][s]_ [+] _[ ∂]_ _z_ [2]


_z_ [2] _[,]_ (10)


(the factor 2 is the Jacobian of _s_ = _r_ [2] /2; only the _weights_ matter below). Applying Lemma 4.2


termwise requires one care: the multiplicative factor _s_ = _qX_ in front of _∂s_ [2]


termwise requires one care: the multiplicative factor _s_ = _qX_ in front of _∂s_ [2] [is] [not] [constant] [in] [the]

inner variables, so it travels with the derivative and consumes one power of _q_ .


**Proposition** **4.4** (Two weights, not one) **.** _For_ _h ∈_ (0 _,_ [1] 2 [)] _[,]_ _[b][ ∈]_ [R] _[and]_ _[f]_ _[∈]_ _[C]_ [2] _[,]_


)︁


= Φ _h,b−_ 1


2 _X ∂X_ [2] _[f]_ [+ 2] _[ ∂][X]_ _[f]_ )︁


+ Φ _h,b−_ 2 _D_ ( _h_ )


)︁


_._ (11)


∆ax


(︁Φ _h,bf_


(︁


(︁ _Zh,b−D_ ( _h_ ) _Zh,bf_


_Proof._ By (8), _∂s_ [2][(Φ] _[h,b][f]_ [)] = Φ _h,b−_ 2( _∂X_ [2] _[f]_ [)] = _q_ _[b][−]_ [2] _∂X_ [2] _[f]_ [;] multiplying by 2 _s_ = 2 _qX_ gives

2 _q_ _[b][−]_ [1] _X ∂X_ [2] _[f]_ [=] [Φ] _[h,b][−]_ [1][(2] _[X ∂]_ _X_ [2] _[f]_ [)][.] By (6), 2 _∂s_ (Φ _h,bf_ ) = Φ _h,b−_ 1(2 _∂X_ _f_ ). By (9), the axial term


_Proof._ By (8), _∂s_ [2]


_X_ [2] _[f]_ [)] = _q_ _[b][−]_ [2] _∂_ [2]


_s_ [2][(Φ] _[h,b][f]_ [)] = Φ _h,b−_ 2( _∂_ [2]


2 _q_ _[b][−]_ [1] _X ∂X_ [2] _[f]_ [=] [Φ] _[h,b][−]_ [1][(2] _[X ∂]_ _X_ [2] _[f]_ [)][.] By (6), 2 _∂s_ (Φ _h,bf_ ) = Φ _h,b−_ 1(2 _∂X_ _f_ ). By (9), the axial term

is Φ _h,b−_ 2 _D_ ( _h_ )( _Zh,b−D_ ( _h_ ) _Zh,bf_ ). Adding the three contributions in (10) and collecting the two radial
ones gives (11).


14


The radial group closes on a _single_ weight, _b −_ 1: the second-order radial derivative loses two
powers through _∂s_ [2] [and] [recovers] [one] [through] [the] [Jacobian] [factor] _[s]_ [ =] _[ qX]_ [.] [The] [axial] [group] [does] [not:]


powers through _∂s_ [2] [and] [recovers] [one] [through] [the] [Jacobian] [factor] _[s]_ [ =] _[ qX]_ [.] [The] [axial] [group] [does] [not:]

its degree is


_b −_ 2 _D_ ( _h_ ) = _b −_ (1 _−_ 2 _h_ ) _,_ (12)


and the two degrees differ by

( _b −_ 2 _D_ ( _h_ )) _−_ ( _b −_ 1) = 1 _−_ 2 _D_ ( _h_ ) = 2 _h_ _∈_ (0 _,_ 1) _._ (13)

Neither degree is the weight an isotropic Laplacian would carry in _q_, which is _b −_ 1: that is the
radial degree itself, and the axial degree equals it only at _h_ = 0. For _q_ _∈_ (0 _,_ 1) the axial coefficient
is the _smaller_ of the two by the factor _q_ [2] _[h]_, so the axial term is the more damped of the two and the
radial term is the more singular near the apex. Which contribution dominates a given expression
also depends on the inner factors _Zh,b−DZh,bf_ ; the weight alone does not decide it, and a bound
that treats _ν_ ∆ as a single homogeneous object of degree _b −_ 1 mis-assigns the axial piece.


**Corollary** **4.5** (No admissible member is isotropic) **.** _Let_ _h ∈_ (0 _,_ [1]


**Corollary** **4.5** (No admissible member is isotropic) **.** _Let_ _h ∈_ (0 _,_ [1] 2 [)] _[.]_ _[Then]_ [2] _[D]_ [(] _[h]_ [) = 1] _[ −]_ [2] _[h][ ∈]_ [(0] _[,]_ [ 1)] _[.]_

_Consequently_ _the_ _axial_ _degree_ _b −_ 2 _D_ ( _h_ ) _differs_ _from_ _the_ _radial_ _degree_ _b −_ 1 _for_ _every_ _admissible_

_h:_ _the_ _coincidence_ 2 _D_ ( _h_ ) = 1 _holds_ _exactly_ _at_ _h_ = 0 _,_ _and_ 2 _D_ ( _h_ ) = 2 _at_ _h_ = _−_ [1] 2 _[,]_ _[both]_ _[outside]_ _[the]_

_admissible_ _range_ _of_ _every_ _declaration_ _in_ _SimilarityProfile.lean,_ _which_ _all_ _carry_ 0 _< h_ _and_ _h <_ [1] _[.]_


_h:_ _the_ _coincidence_ 2 _D_ ( _h_ ) = 1 _holds_ _exactly_ _at_ _h_ = 0 _,_ _and_ 2 _D_ ( _h_ ) = 2 _at_ _h_ = _−_ [1]


[1]

2 _[.]_


_Proof._ _D_ ( _h_ ) = [1] 2 _[−]_ _[h]_ [gives] [2] _[D]_ [(] _[h]_ [)] [=] [1] _[ −]_ [2] _[h]_ [;] [the] [bounds] [follow] [from] [0] _[<]_ _[h]_ _[<]_ [1] 2 [.] [The] [equations]

1 _−_ 2 _h_ = 1 and 1 _−_ 2 _h_ = 2 are _h_ = 0 and _h_ = _−_ [1] 2 [.]

_Remark_ 4.6 (What this does and does not say) _._ Corollary 4.5 is not a claim that the construction
fails to be self-similar; it is a statement about the _operator_ : on this family the viscous term is a sum
of three homogeneous pieces of two distinct degrees, and the degree of the axial piece is _h_ -dependent.
Any estimate written as “ _ν_ ∆ acts with weight _q_ _[b][−]_ [2] ” is, on this family, an assertion about the radial
part alone. Whether the accompanying manuscript makes that assertion is a question about the
manuscript’s text; what we can certify is that the code’s own identities (8)–(9) forbid the isotropic
reading for every _h_ in the range the code uses.


**4.4** **The** **container** **absorbs** **the** **mismatch**

The anisotropy is not a defect of the coordinates; it is the geometry of the cone doing its job. The
inner domain is _{|η| <_ 1 _}_ with _X_ ranging over a bounded interval for a compactly supported profile,
so by (2) the physical support satisfies

d _z_ scales as _q_ _[D]_ [(] _[h]_ [)] _,_ d _s_ scales as _q,_

and the physical measure element is


_[L]_ [(] _[h, η]_ [)]
d _z_ d _s_ = _q_ [1+] _[D]_ [(] _[h]_ [)] d _X_ d _η,_ (14)

_d_ ( _η_ )

because _z_ = _q_ _[D]_ _η_ with _q d_ ( _η_ ) = _τ_ gives d _z_ = _q_ _[D]_ ( _L_ / _d_ ) d _η_ at fixed _τ_, while d _s_ = _q_ d _X_ . Hence


_L_ ( _h, η_ )

_|f_ ( _X, η_ ) _|_ [2] d _X_ d _η,_ (15)
_d_ ( _η_ )


2
Φ _h,bf_ _L_ [2] ( d _z_ d _s_ ) [=] _[q]_ [ 2] _[b]_ [+1+] _[D]_ [(] _[h]_ [)]


∫︂


_|η|<_ 1


so the weight that makes the _scaling_ of the norm cancel is


[(] _[h]_ [)]

= _−_ [3] _[ −]_ [2] _[h]_
2 4


_b∗_ ( _h_ ) := _−_ [1 +] _[ D]_ [(] _[h]_ [)]


_._ (16)
4


15


At _b_ = _b∗_ the pullback is scale-invariant but not an isometry: the inner integral still carries the
weight _L_ / _d_ . On a profile supported in _|η|_ _≤_ 1 _−_ _ε_ that weight is bounded between two positive
constants, since _L_ ( _h, η_ ) = 1 _−_ 2 _hη_ [2] _≥_ 1 _−_ 2 _h_ and _d_ ( _η_ ) = 1 _−_ _η_ [2] _≥_ 2 _ε −_ _ε_ [2] ; without that separation
from the cone boundary the equivalence fails as _|η| →_ 1.

At _h →_ [1] 2 [this] [is] _[−]_ [1] 2 [and] [at] _[h][ →]_ [0] [it] [is] _[−]_ [3] 4 [;] [the] [critical] [weight] [moves] [with] [the] [cone’s] [opening.]

The viscous losses sit at _b∗_ _−_ 1 (the radial group) and _b∗_ _−_ 2 _D_ ( _h_ ) (the axial group), so the axial
term is the more damped of the two, and the radial term is correspondingly the more singular.

_Remark_ 4.7 _._ Equations (14)–(16) are not stated in the repository; they are immediate consequences
of (2), (5) and Definition 4.1, and we label them as derived. They are included because they make
the geometric reading of Proposition 4.4 explicit: the generalized cone is a container whose axial
opening _D_ ( _h_ ) determines both which derivative loses least and which weight is _L_ [2] -critical. An
exponent ledger that assigns a single viscous exponent is, in this geometry, assigning the wrong
bookkeeping to one of the three terms.


**4.5** **Why** **the** **exponent** **ledger** **cannot** **see** **this**

There is a precise reason this anisotropy survives the formalization, and it is the same reason the
constants do (§3.2). The weight _b_ in Definition 4.1 is a _real_ _number_ _argument_ of a definition; it
occurs in the term _q_ _[b]_ via Real.rpow, whose type is R _→_ R _→_ R regardless of _b_ . Changing _b_ to
_b −_ 2 _h_ does not change any type, does not create a unification problem, and cannot be detected by
the kernel. Likewise _D_ ( _h_ ) is a _definition_ (CoordinateAlgebra.D), and the identity 2 _D_ ( _h_ ) = 1 _−_ 2 _h_
is proved by ring; but no declaration asserts 2 _D_ ( _h_ ) = 2, because that is a statement about the
geometry, not about the algebra the file sets out to check.

So the ledger’s arithmetic is exact where it operates—on rationals, by linarith and ring—and
silent where the geometry enters. The anisotropy of (11) is visible in the code, in four theorems
with explicit weights; what is absent is any declaration that would _fail_ if one treated those weights
as equal. That absence is structural: to make _b_ an index one would have to reflect it into a type,
and the repository does not.

### 5 Three interface audits
The findings of §3 and §4 concern the _interior_ of the analytic chain. A separate pass audited the
three _interfaces_ at which a construction of this kind normally pays a visible price: the boundary at
spatial infinity (where a pressure–velocity pairing is integrated by parts), the temporal junction
at the rest margin _t_ = 3/8 (where a field switches on), and the divergence defect produced by
cutting a divergence-free field. In each case the audit found the same pattern: **what** **disappears**
**is** **a** **separate** **boundary,** **matching,** **or** **corrector** **estimate—not** **because** **the** **relevant**
**term** **is** **small,** **but** **because** **each** **is** **replaced** **by** **an** **identity.** Each interface is closed by a
germ equality, a case split, or a curl rather than by an inequality, which is why none of the three
contributes a constant, an exponent, or a hypothesis to the ledger. The three are not free: §5.3
records where the cutoff commutator is actually paid for.


**5.1** **Pressure** **non-locality** **and** **the** **spatial** **decay** **boundary**

Pressure is the non-local solution of ∆ _p_ = _∂i∂j_ ( _uiuj_ ). Any argument that integrates _∇p_ against
a field must therefore either assume decay at infinity, lim _R→∞_ ∫︁ [=] [0][,] [or] [restrict] [the]

_[p]_ [ (] _[w][ ·][ n]_ [)]


At _h →_ [1]


a field must therefore either assume decay at infinity, lim _R→∞_ ∫︁ _∂BR_ _[p]_ [ (] _[w][ ·][ n]_ [)] [=] [0][,] [or] [restrict] [the]

competitor class to fields of compact support. The audit asked which of the two the repository does.


∫︁


16


**Neither.** The declaration classical_uniqueness_on_Icc (NavierStokes/R3/WholeSpaceUniqueness.lean:30)
contains no boundary term to evaluate. Its hypotheses are smoothness of _u, v, p, q_ on the slab

[0 _, T_ ]; _compact_ _spatial_ _support_ _of_ _the_ _reference_ _u_ _only_ (hK, hsupp); divergence-freeness of both
fields; equality of the two residuals; equality of the data; and a uniform finite-energy bound on
the competitor _v_ (hev). There is no support, decay, growth, or derivative hypothesis on _v_, and no
bound, decay, or growth hypothesis on _q_ .

Two mechanisms make the surface term vacuous. First, the pressure never appears alone: it is
paired with _∇χR_,
∫︂

R [3][(] _[p][ −]_ _[q]_ [)] _[ ∇][χ][R][ ·][ w,]_

and _χR_ is compactly supported for every finite _R_, so no integral over _∂BR_ is ever written. Second, the
Riesz identity actual_flux_eq_canonicalCutoffFlux rewrites that pairing as the canonical Riesz
functional of the tensor _u⊗v_, after which PressureFlux.exists_uniform_actual_pressure_flux_bound
bounds it by a constant that is fixed before _R_ is quantified. Every remaining _R_ -dependence in the
comparison is explicit and vanishes:


_C_ 0 _C_ 1

_C_ 2

_[,]_
_R_ [2] _R_ _[B]_ [3/2] _[,]_


[︂(︁


_B_ [1/2] + 1


+ _R_ _[−]_ [7/4] _B_ [3/4][]︂]


_,_


)︁ [(︂] _A_


_A_ [1]

_R_ [+] _R_


_R_ [2]


)︂


(NavierStokes/R3/ComparisonRateBound.lean:130); the closure eq_of_pressure_flux_bound then


drives _∥w_ ( _t_ ) _∥_ [2]


drives _∥w_ ( _t_ ) _∥_ [2] 2 _[→]_ [0] [by] [dominated] [convergence.]

So the boundary term is neither assumed away nor bypassed by a qualitative support predicate on
the competitor: it is _never_ _formed_ . Spatial decay at infinity is replaced by two weaker and checkable
inputs—finite energy of the competitor, compact support of the reference—and the limit _R →∞_ is
taken on a bound, not on an integral identity. This is a stronger conclusion than the one the audit
task anticipated, and it is the reason no decay lemma exists to be found: WholeSpaceUniqueness.lean
contains no such statement because the proof never needs one.


**5.2** **Temporal** **interface** **regularity** **at** **the** **initial** **rest** **margin**


The second interface is the junction at _t_ = 3/8, where the constructed field passes from identically
zero to active. The audit asked whether smoothness there is carried by a global ContDiff statement
or by a piecewise conditional that delegates smoothness to sub-intervals, and whether the force’s
time derivatives are evaluated explicitly at _t_ = 3/8.

**Neither.** There is no if-then-else, and no derivative is evaluated at a point. The junction is a
scalar multiplier in time alone: activatedVelocity _u_ := _λ_ ( _t_ ) _u_ and activatedPressure _p_ := _λ_ ( _t_ ) _p_
(NavierStokes/TimeLocalization.lean:27–:31), together with PositiveTimeForce.force _f_ := _θ_ ( _t_ ) _f_
(NavierStokes/R3/PositiveTimeForce.lean:46). Smoothness is inherited by closure of _C_ _[∞]_ under

multiplication and composition: activatedVelocity_smooth and force_contDiff are one-line
applications of ContDiffOn.smul and ContDiff.smul. The two branches agree because the field itself
vanishes on the early slab. activatedVelocity_zero_early and activatedPressure_zero_early
give _u_ = _p_ = 0 for _|t|_ _≤_ 3/8; localized_residual_zero_early then gives a vanishing residual
there, and the equation across the junction is closed by a two-branch case split on _t_ _<_ 3/8
(NavierStokes/R3/ActualCandidate.lean): on the early side both residual and force are zero, on the


late side PositiveTimeForce.force_eq applies on [3/8 _,_ 1].


Two clarifications correct the premise of the task. The declaration it named, NavierStokes/R3/CandidateBreakdown
contains no smoothness proof of _f_ at all: its four theorems are the uniqueness transfer, the
force-nonzero lower bound, and an _L_ [2] bound. Force smoothness is established elsewhere, as
compactForce_smooth (a smooth spatial outer cutoff times _f_, NavierStokes/R3CompactCandidate.lean:90)


17


followed by PositiveTimeForce.force_contDiff. And the force’s time support is not asserted near
the junction but bounded away from it: force_tsupport_subset gives tsupp _f_ _⊆_ [1/16 _,_ 21/16] _× K_,
which is what supplies the CompactPositiveTimeSupport field.

The inheritance is only half of that obligation, and the other half is where the sharpest external objection landed: the final assembly also requires the residual’s jets to converge locally
uniformly at the singular point (hlim, NavierStokes/CandidateFromLimits.lean:39). That convergence is not postulated. Vanishing joint jets at the singular spatial point, a common schedule
carrying residual flatness (exists_schedule_all_jetRates), and locally uniform boundary limits (boundaryLimits_locallyUniform) assemble it from the finite-stage estimates; the chain, and
the disposition of meanSolve and highSolve—Euler-only, not on this path—are E65–E66. The
estimates themselves are then not merely consumed: they are traced below RawStageBounds to a
single wave-class fact about the actual source (E67, E68), that fact is proved for the initial state
and rebuilt at every cycle (E69), and the assembly which rebuilds it is a structure literal with no
assumed field (E71).

Consequently no jet of _f_ is matched at _t_ = 3/8 by computation. The junction is regular because
both sides are eventually equal to the zero germ, and _C_ _[∞]_ is closed under that identification.


**5.3** **Divergence-free** **cutoff** **corrections** **in** **the** **torus** **interface**

Cutting a divergence-free field creates a defect: _∇·_ ( _χu_ ) = _u · ∇χ_ = 0. The standard repair is a
corrector field, obtained by solving a divergence equation and subtracting a gradient. The audit
asked whether such a corrector exists, whether its spatial derivatives consume powers of _q_ missing
from the exponent ledger, and whether its residual is added to _f_ or majorized by an existential
constant.

**There** **is** **no** **corrector,** **and** **none** **is** **needed.** The construction cuts the _potential_, not the
velocity:

cutPotential _A_ := _χ A,_ cutVelocity _A_ := _∇×_ ( _χA_ )


(NavierStokes/SpatialLocalization.lean:165–:172), and a curl is divergence-free identically,
spatialDivergence_spatialCurl_on (NavierStokes/SpatialLocalization.lean:260). The periodized velocity is the curl of the periodized potential, periodicVelocity _A_ := _∇×_ periodicPotential _A_
(:213), with periodicVelocity_divergence_free giving _∇· u_ = 0 exactly. The quantity _∇·_ ( _χu_ ),


for which a corrector would be required, therefore never appears in the development.


The price is paid elsewhere and is visible. The cutoff gradient is not removed; it is _retained_
_inside_ _the_ _velocity_, by the product rule


_∇×_ ( _χA_ ) = _χ ∇× A_ + _∇χ × A._

The second term is precisely the commutator [ _∇, χ_ ] that a corrector would have been introduced
to cancel. Here it is part of the field, which is why the cut velocity is exactly divergence-free
while being only germ-equal to _χ ∇× A_ : on the plateau, where _χ ≡_ 1, the commutator vanishes,
and periodicVelocity_eventuallyEq (NavierStokes/SpatialLocalization.lean:318) upgrades the
plateau identity to equality of all jets. Off the plateau the commutator is carried by _∇χ × A_,
supported in the annulus supportCylinder _\_ plateau (:72 and :134), and it enters the residual as
an exact term of the equation.

Both ledger questions therefore have vacuous answers, and that is the finding: ExponentLedger.lean
has no corrector entries because there is no corrector, so no powers of _q_ can be missing from it;
and the corrector’s residual is not absorbed into _f_ by a majorization, because there is no corrector
residual to absorb. The force remains, as established in §1.3, the exact residual of the fields actually
used, and the equation holds by case split rather than by estimate.


18


### 6 Packet time-width compression: derived, with one conditional** **link
The findings of §3 and §4 concern the _statement_ of the theorem and the _homogeneity_ _class_ of its
operator. Neither says anything about how the existence half is assembled: §1.3 takes a field, names
its residual, and stops there, leaving the provenance of the field and the smoothness of its residual
to the assembly. This section and the next close that gap in the repository’s own terms, on the
Euler side of the development (Euler/), where the packet family is built and where the top-level
singular datum is defined (audit log, E53).


**6.1** **The** **object** **is** **a** **packet,** **not** **a** **pulse**

A scan keyed to the vocabulary of oscillatory pulses returns nothing: a recursive search of Euler/
and NavierStokes/ for the strings pulse and oscillat is empty, and no file name in either tree
contains either word. The construction is named _packet_ . The subtree is large—Euler/ holds 1 _,_ 839
files against 816 in NavierStokes/, of which 110 are Euler/Packet*.lean mentioning compact support
or a support inclusion—so the naming question is not cosmetic. A scan for “pulse” reports the
absence of a name, not the absence of a mechanism, and the distinction is the difference between a
negative audit result and a false one. What is proved here is a construction, not a continuation: the
packets’ time windows halve, and the datum they define is the limit. Nothing in this section asserts
smooth continuation of an evolving solution through _t_ = 1; the smoothness proved is that of the
limiting initial datum (E57).


**6.2** **The** **halving** **is** **a** **theorem** **about** **one** **geometric** **sequence**

The object that shrinks is timeWidth (Euler/PacketSourceScaleSequence.lean:42):


_[J]_ _[X]_ [(] _[n]_ [ + 1)] _[ ·]_ [ scaleSequence] _[J]_ _[X]_ _[n]_
timeWidth _J_ _X_ _n_ = [3] _[ ·]_ [ scaleSequence] ~~_√_~~ _,_ (17)

previousShear _J_ _X_ _n_


where scaleSequence is geometric with scaleSequence _J_ _X_ 0 = _X_ and scaleSequence _J_ _X_ ( _n_ +
1) = (( _J_ + _n_ : N) : R) [2] _·_ scaleSequence _J_ _X_ _n_ (Euler/PacketSourceScaleChoice.lean:226--232),
and previousShear is exponential in scaleSequence at exponent 7. The numerator is a product of
consecutive terms; the denominator is super-exponential. Nothing asymptotic is required to see the
ratio fall.

actualWidths_contract (Euler/PacketSourceScaleGuards.lean:69) concludes


timeWidth _J_ _X_ ( _n_ + 1) _≤_ timeWidth _J_ _X_ _n_ / 2


from 3 _≤_ _J_, 8 _≤_ _X_, an ActualBounds witness, and _δ_ _≤_ 1/2. The route is actualTimeRatio_le
(:16), which bounds the width ratio by sourceTimeRatio—one component of the ActualBounds

series—after which SmallSeries.term_le yields ratio _≤_ _δ_ _≤_ 1/2 and div_le_iff_0 converts that
into halving. A finite series total, then arithmetic: no limit, no compactness, no asymptotic
expansion.


**6.3** **One** **link** **is** **a** **hypothesis,** **and** **the** **join** **is** **made** **elsewhere**

horizonTime_antitone (Euler/PacketNestedHorizons.lean:90) carries


( _hw_ : _∀n,_ timeWidth _J_ _X_ ( _n_ + 1) _≤_ timeWidth _J_ _X_ _n_ /2)


19


as a binder, and that file does not import the guards file. Read alone, the nesting theorem is therefore conditional, and citing it as an unconditional compression result overstates
by one import. The join is made through the guard structure: StageGuards.next_width
(Euler/PacketSourceScaleGuards.lean:129) is a structure field, stage_guards fills it with
actualWidths_contract, and exists_guarded_sequence produces _J_, _X_ 0, _δ_ uniformly. The
compression closes through StageGuards, not through PacketNestedHorizons.lean alone. Section 7
shows where that field is consumed.

The arithmetic the nesting consumes is nested_horizon_of_width_ratio (Euler/EulerProof.lean:19529):
from ∆ _≤_ 2 _W_ /3 and _W_ next _≤_ _W_ /2 it yields _t_ + ∆+ 2 _W_ next _≤_ _t_ + 2 _W_, with ∆ bounded by
stepLength_bounds (Euler/PacketNestedHorizons.lean:82). Those constants give a strict drop that
the library does not state: since 2/3 + 1 _−_ 2 = _−_ 1/3,


horizonTime ( _n_ + 1) _≤_ horizonTime _n −_ timeWidth _n_ /3 _._


The library records only _≤_, which is all the nesting argument needs.


**6.4** **Grade** **is** **the** **derivative** **order**


Whether “the time-supports compress as the derivative index rises” is true of _this_ construction

depends on whether the grade index _n_ is the jet order rather than a bare stage counter. It is, in
the operative sense. velocityJet is assembled from slicedJet applied to (a i).high, (a i).mean
and (a (i-1)).corrector (Euler/PacketProfileRecursion.lean); knownJets O p a is history p
of that jet family, so grade _p_ is exactly the order- _p_ jet being cancelled; profiles_step for _p_ _≥_ 2
depends only on the strict prefix, which is the well-founded recursion; and tail_grade_bound
(Euler/PacketProfileTailGrade.lean:29) carries _N_ + 1 _≤_ _n_, i.e. tail grades indexed beyond the


required order _N_ .


The literal theorem is nevertheless about consecutive _grades_ _n_ and _n_ + 1. timeWidth has no
separate derivative-order parameter; the two indices coincide by construction, not by definition. A
reader who takes the sentence as a statement about _∂_ _[k]_ for arbitrary _k_ is reading one step further
than the code does.


**6.5** **Three** **things** **the** **compression** **is** **not**

1. **Not** **a** **dimensional** **law.** Both the grading and the shrinking come from the same
scaleSequence; the ratio is controlled by a summable cost series, not by differentiating
a scaling ansatz and reading off exponents. It is therefore not evidence for or against the
isotropy question of §4.

2. **Not** **the** **spatial** **support.** The spatial radius is supportScale, exponential at exponent 7/2,
and scale_support and high_scaled_support (Euler/PacketInitialSupport.lean:24, :48)
dilate a fixed ball by _ℓ_ . Time width and spatial radius are distinct objects with distinct
exponents, 7 and 7/2; a claim about one is not a claim about the other.

3. **Not** **collapse** **to** **a** **point.** activationTime is strictly increasing while horizonTime is
antitone, so the intervals nest from both ends—but common_positive_interval proves
baseHorizon _J_ _X_ /12 _<_ horizonTime _J_ _X_ _n_, so the intersection has positive length. Nesting
is used to keep one common interval available, not to squeeze it shut.


20


### 7 The Classical.choice that selects the scale regime
The compression theorems of §6 are polymorphic in a scale record S : Scales c B and consume
its ActualBounds field. That raises a question the local proofs cannot answer: does such a record
actually reach the top-level theorem, or is the field merely asserted somewhere adjacent to it? The
answer is that the chain closes through a single opaque selection of the scale regime (audit log, E54).
The lifespan is a second choose, downstream of that selection (Euler/PacketFiniteLifespan.lean:54),
not a competing root.


**7.1** **The** **five** **links**

1. **Existence.** exists_scales (Euler/PacketInductionScales.lean:123):


theorem exists_scales ( _c_ _B_ : R) ( _hc_ : 0 _≤_ _c_ ) : Nonempty (Scales _c_ _B_ )


Its proof takes exists_base_power, then exists_common_guards, then assembles the record
with actual := hdata.1. An ActualBounds witness is _produced_, for some _J, D, X, δ_, from
nothing but 0 _≤_ _c_ .

2. **Selection.** constructionScales (Euler/PacketInfiniteConstruction.lean:68):


3. **Packets.** packets n = stages constructionScales le_rfl le_rfl n (:72). The
two reflexivity arguments discharge the stages hypotheses requiredExponent _≤_ _q_ and
commonThreshold _≤_ _B_, so neither is carried downstream.

4. **Datum and lifespan.** initialDatum = Stage.initialDataLimit packets (Euler/PacketFiniteLifespan.lea
lifespan = initialDatum_finite_lifespan.choose (:54), with lifespan_le_base bounding its duration by baseHorizon constructionScales.J constructionScales.X.

5. **Top level.** initialDatum_singularity (Euler/EulerSingularity.lean:115) and exists_compact_smooth_eu
(:133). Euler.lean is one line, import Euler.EulerSingularity, so that file is the root.


**7.2** **Where** **the** **compression** **is** **spent**

Each Stage carries source_stage : StageGuards …(Euler/PacketInductionStage.lean:123), obtained from Scales.stage, which passes S.actual into stage_guards_at _→_ stage_guards _→_
actualWidths_contract. That is the only place next_width is proved. PacketStageRestriction.nextHorizon_lt
(Euler/PacketStageRestriction.lean:49) consumes it (have hwidth := P.source_stage.next_width)

to place the next horizon strictly below the parent’s terminal time; without the halving that
inequality does not close. The remaining containment comes from Stage.horizon_eq, which reads
parent.T = time+2 _·_ timeWidth _n_ ; from Stage.horizon_le, which reads parent.T _≤_ baseHorizon;
and from Scales.time_small, which reads baseHorizon _≤_ 1. Together they keep every packet
inside [0 _,_ 1].


21


**7.3** **Instrumental,** **not** **constitutive**

The exact statement of initialDatum_singularity is worth quoting, because it settles what the
choice is _for_ . The theorem asserts smoothness (ContDiff at order _∞_ ), compact support, nonvanishing, vanishing divergence at every point, a positive duration bounded by 1, the equivalence
“smooth solution at _T_ _⇐⇒_ 0 _<_ _T_ _<_ lifespan.duration”, a _C_ [1] limsup equal to _⊤_, and a
maximal-vorticity integral equal to _⊤_ . Nothing in that list mentions timeWidth, ActualBounds, or
any scale parameter. The halving is used instrumentally, to build the packets sequence whose limit
the datum is; it is not a conjunct of the conclusion. So the chain closes in the construction and not
in the statement, which is precisely why a reader who opens only EulerSingularity.lean cannot see
it, and why the trace is worth recording.


**7.4** **Logical** **closure,** **numerical** **opacity**

Because constructionScales is a Classical.choice, the parameters _J_, _D_, _X_, _δ_ have no computable content, and every downstream quantity—timeWidth, scaleSequence, baseHorizon, every
frequency—is defined from that opaque witness. The halving theorem is nevertheless _about_ _the_
_actual_ _object_ : every lemma is polymorphic in S : Scales c B and uses only fields, so nothing is

assumed of a hypothetical record. What is lost is recoverability, not correctness: no explicit bound
on the first width, on _J_, or on baseHorizon follows from the statement.

This is the barrier of §3 at a coarser grain. There the opacity sits behind individual constants;
here it covers the entire scale regime—chosen once at the root and inherited by every packet. The
difference is that this opacity is structural rather than incidental: the choice _is_ the construction, and
no rewriting of the proof would expose the witness without also exposing which witness was chosen.


Two incidental checks are worth recording. First, the record’s delta_small ( _δ_ _≤_ 1/16)
and delta_geometry (10 [6] _·_ geometryConstant _·_ _δ_ _≤_ 1) are stronger than the _δ_ _≤_ 1/2 that
actualWidths_contract requires, so the halving has slack to spare. Second, ActualBounds has further producers, at Euler/PacketSourceScaleActual.lean:230 and Euler/PacketSourceScaleFromCosts.lean:70;
both are theorems, and no path enters ActualBounds as an axiom or a bare hypothesis.


Both questions this trace originally left open are now closed. The import path is four
hops—EulerSingularity _→_ EulerC1Limsup _→_ EulerC1Breakdown _→_ EulerFiniteLifespan _→_

PacketFiniteLifespan—and PacketFiniteLifespan has exactly one direct importer inside the
root’s reachable set, so the final edge is forced (E55). The chosen _D_ does not constrain the
derivative order: it enters previousFrequency only at index zero, as _X_ _[D]_, and every later term is
_D_ -free. Its one degrading effect is the index-zero instance of neighborError, which carries _X_ _[cD]_

and is absorbed by enlarging _X_ ; there is no upper bound on _D_ anywhere in ActualBounds, so no
ceiling on the order follows (E56, corrected in E59 §3). The width argument never reads it.


### 8 Conclusion
**8.1** **The** **verdict**

The logical integrity of openai/NavierStokesAndEuler is robust. There are no declared axioms, no
native_decide, no unsafe, no partial definitions, no implemented_by hooks, and no reachable
sorry; the exponent ledger is exact rational arithmetic; and the comparison theorem that supplies
the nonexistence conjunct is a genuine uniqueness result whose hypotheses are nearly empty—no
pressure norm, no decay of _p −_ _q_ at infinity, no support, growth, or derivative condition on the
competitor, with the Gronwall constant uniform in the localization radius by binder order and


22


closure by an interior-derivative argument that uses _E_ (0) = 0 at a single point. That is not a proof
that has been padded into shape.

But its success is an achievement of _statement_ _design_, not of fluid physics, and the structural
findings of this paper delimit what the artifact certifies:

1. **The Non-Evaluated Constant Barrier.** Every quantitative constant is _∃_ -bound or choosen,
so the kernel verifies existence and never size or dimension (§3). The headline theorem is
constant-free, so it is not threatened; but no effective bound is extracted, and no machine
check of dimensional consistency is possible.

2. **Anisotropic** **viscous** **scaling.** The Laplacian on the generalized cone is a sum of two
homogeneous pieces with degrees _b_ _−_ 1 (radial) and _b_ _−_ 2 _D_ ( _h_ ) (axial), where 2 _D_ ( _h_ ) = 1 _−_ 2 _h ∈_
(0 _,_ 1), differing by 2 _h_ ; the axial degree reaches the isotropic weight _b −_ 1 only at _h_ = 0, so no

admissible member is isotropic, and the axial term is the more damped of the two (§4). The
container _|z| < q_ _[D]_ [(] _[h]_ [)] is what absorbs the mismatch, through the measure factor _q_ [1+] _[D]_ [(] _[h]_ [)] and
the _h_ -dependent critical weight _b∗_ ( _h_ ) = _−_ (3 _−_ 2 _h_ )/4.


Both are instances of one principle: _the_ _kernel_ _audits_ _arithmetic_ _reflected_ _into_ _types_ _and_ _is_
_silent_ _about_ _arithmetic_ _that_ _is_ _not._ Exponents that reach an index are checked by unification;

constants in existential binders and real exponents inside definitions are not. A reader who takes
“machine-checked” to mean “numerically and dimensionally reliable” is therefore misreading the


artifact—not because the artifact is defective, but because that is not what type checking is.


A third observation is of a different kind. The three interfaces audited in §5 require no separate
boundary, matching, or corrector estimate: the pressure pairing has no boundary term at infinity
because the test is compactly supported and the limit is taken on a vanishing bound; the temporal
junction is a smooth scalar multiplier closed by a vanishing germ rather than by a jet match; and the
divergence defect of cutting is avoided by curling the cut potential, which retains the commutator
_∇χ × A_ inside the velocity instead of correcting it away. None of the three appears as a constant,
an exponent, or a hypothesis. The interfaces of this construction are exact identities, and exactness
is why the constant barrier of §3 never has to be crossed there.

The construction side carries its own ledger, and Sections 6 and 7 trace it. Packet
time widths halve by theorem rather than by hypothesis—actualWidths_contract derives
timeWidth ( _n_ + 1) _≤_ timeWidth _n_ /2 from a finite series total—with one conditional link,
horizonTime_antitone, joined not inside its own file but through the StageGuards.next_width
field. And the entire scale regime _J_, _D_, _X_, _δ_ enters the development through a single
Classical.choice at Euler/PacketInfiniteConstruction.lean:68, from which the packet family,
the limiting datum and its lifespan are all built. That root is why the final theorem can be
constant-free in its statement while being opaque in its construction: the compression is spent to
build the object, and the object’s definition is the only place the witness is ever named.


**8.2** **What** **the** **theorem** **says,** **in** **one** **sentence**

The theorem proves that a smooth compactly supported force can drive a fluid from rest to
unbounded speed with no global finite-energy solution. That is the data and the conclusion
of alternative (C) of the Clay statement: zero is an admissible initial datum, and a smooth
compactly supported force is stronger than Clay’s rapid-decay requirement. If the proof is correct,
it resolves (C). It does not establish the unforced alternatives (A) or (B), and the repository’s own
force_nonzero_of_no_global_solution is the formal witness that the result cannot be restated
with _f_ _≡_ 0—which is exactly why it bears on (C) and not on (A). Whether the proof is correct, and
how CMI evaluates it, are separate questions that this audit does not decide.


23


**8.3** **Scope** **and** **limitations**

The findings above are by inspection of proof terms, binder sequences and definitions. Kernel
acceptance was tested separately and afterwards: the pinned toolchain (leanprover/lean4:v4.34.0rc2) installs on the audit host, but its lake aborts with SIGTRAP in libmalloc at worker-thread
teardown (reproduced 3/3), so the build ran in a Linux virtual machine (Ubuntu 26.04, 8 cores,
12 GiB). lake build NavierStokes completed 9,580 jobs with exit 0 in 20 min 17 s, producing 817
modules; #print axioms on breakdownStatement, theorem_1_1, theorem_1_1_with_initial_rest
and theorem_1_1_with_dissipation reports only propext, Classical.choice and Quot.sound. A
later run from a pristine clone on a GitHub Actions runner repeated the build (9,580 jobs, exit 0,
28 min 35 s) and printed five further footprints, the periodic theorem and its adapters among them
(E73). Comparator, the one external checker this audit ran, passes on the statement (E75). This

reproduces acceptance for the whole-space library; it does not re-run the other eight external
checkers, and it verifies _terms_, not _statements_ . The statement-level caveats (zero datum, force-asresidual, similarity in _ν_ ) are exactly what kernel acceptance cannot test. The derived identities
(14)–(16) are ours, not the repository’s, and are labelled as such. One entry of the audit log
(E36, on SchwartzCompactApproximation.continuous_zero_of_compactSupport) is recorded as

provisional: the call site and the approximation estimates were verified, the exact binder was not
opened. Finally, the claim in §3.2 that every use of a constant is monotone in that constant is a
meta-argument about the scripts and is not machine-checked.


**The** **paper** **against** **the** **tree.** The repository links the prose account it formalizes, and

formalization.yaml names that account as its source, aligning Theorem 1.1 and Corollary 10.6 with
named declarations. Until E89 this audit read the paper only where the statement comparison
forced it, so the question whether the argument formalized is the argument published had no
answer. E89 begins it: every numbered section of the 166-page Navier–Stokes paper is mapped to
the modules that realise it, and each correspondence is labelled by its basis— _cited_, when a Lean
docstring names the section; _object_, when the module defines the object the section is about; _family_,
when the modules cover the same subject and the correspondence is unchecked. Five paper sections
are cited in the source at all (§4.4, §4.6, §8.1, §8.2, §8.3, §10.2), and eight of the thirteen rows rest
on _object_ or _family_ . The map therefore settles no lemma. It does not show that each numbered
result of the paper has a declaration, nor that no paper lemma is missing from the formalization.
That is the remaining work, recorded in

ilens-audit/CROSSWALK.md. E91 put the paper into the tree as text and corrected its count:
74 numbered results, not 57 (E165, restoring E91’s kind breakdown and correcting the reduction to
73). Forty are placed at statement level as exact matches; Proposition 7.5 is placed as weaker-butsufficient, because its floor is smaller than the printed one by _[√]_ _ζ_ ~~;~~ thirty-two are partial-unread and
one, Lemma 9.7, is partial-inexpressible; none is unplaced (E170). E165 reconciles the queue with
the ledger: Lemma 8.8 was removed once E151 placed it, Lemma 6.3 entered it, and Lemma 10.2
returns to the partial column, where E150 had left it and later summaries dropped it. E163 places
Lemma 6.1: the slot system is a structure whose radius field is fixed before the label quantifier, so
”one radius for every label and band” is quantifier order rather than a claim; its injective field is the

parametrization clause of (6.10), its disjoint field is (6.13), the palette is an explicit 2250 colours,
∆max is nativeGap _h_, and the paper’s support-intersection hypothesis reaches the tree’s combinato
rial adjacency through physicalSlowMask_tsupport_subset_physicalBox for the box overlap and
the closed lineMask_tsupport for the level gap; E166 corrects the first version of this sentence,
which cited masks_force_adjacency although that theorem needs both masks nonzero at a common
point. The bridge is SlotSystem.cross_product_zero, which applies masks_force_adjacency


24


only at a point where both masks are nonzero (E168); the placement is no longer provisional.
E164 moves Lemma 6.2 to partial: the 14 [∆] _[ℓ]_ sheet count, the three-torus Haar identity and the
derivative-factor bounds are declarations, but the radial-integration half of its preservation sentence
is not stated as such and no declaration names the common-torus descent property the sentence
is about. The partials are Lemma 5.1, whose solve, uniqueness, zero-axis values and holomorphy
are declared but whose cone-margin interval is a composition with Theorem 4.6 rather than part
of the solve statement (E169), Lemma 9.7, partial on statement shape rather than on content
(E133), Lemma 6.2, whose preservation sentence has no single declaration (E164), Corollary 7.3,

which claims uniformity of an operator the tree proves uniform without declaring (E154), Propositions 7.2 and 7.6, the driven pair and the linearised amplitude map, which the tree only ever
applies (E158, E162), and Lemma 10.2, whose limit tensors have no support statement (E136,
E150). E170 closes the queue: Lemma A.1, Lemma A.2, Lemma A.9, Lemma C.1, Lemma 4.11
and Theorem 3.1 place exactly; the remaining twenty-six appendix and §4–§5 rows are partial
with the declared fragment and the missing bundle named in the log. E151 places Lemma 8.8:
the paper’s _Rg_ is actualRadialError, defined as the new radial source minus the old minus
(2 _V_ / _R_ )∆ _v_ ; (8.26) is derived from the averaged equation by gr_change, (8.27) is the exact identity

defects_after_solved_rows before any estimate is applied, and _H_ +9/10 _−_ 2 _κ_ is _α_ +0 _._ 9 _−_ 2 _κs_ under
the paper’s own 9/10 _≤_ _H_ . E152 places Proposition 8.3: meanPressure_radial_residual_global
is (8.13) with both the bump mass and the cutoff alias displayed, meanPressure_bar_hasDerivAt
is the bar derivative derived from the integral representation, and the three stream classes are
meanClass_streamPotential, meanClass_streamGamma and meanClass_scaledRadialUpdate at _α_,
_α_ and _α_ + 1, the last because the _ε_ sits inside the direction the derivative is taken along, exactly
where the paper’s _Q_ [1/2] _[−][D]_ = _ε_ puts it. E153 places Proposition 8.4: both identities of (8.16)
are integrated_angular_balance and integrated_axial_reconstructed, stated for the actual
residual, the pressure half is flux_pressure_moment, and integrated_axial_reconstructed differentiates the sum _Jz_ + _cρP_ in one fderiv, so the moving _cρ_ never has to be differentiable on
its own. E156 places Corollary 7.8: signedTensorRemainder is _C_ ( _U_ + _V_ ) _−_ _C_ ( _U_ ) _−_ Σ by definition, signedTensorRemainder_exact is (7.41) term for term, and signedTensorRemainder_mem
gives (7.42) at _δ_ + _β_, _α_ + _η_ and 2 _β_ - the paper’s _ρ_ + _α −_ 1/2, _α_ + 1/2 _−_ _κs_ and 2 _α −_ 1 once
its own hypotheses are substituted. E157–E162 finish §7. Lemma 7.1 places: the normal-close
estimate, the explicit left inverse tangent_reconstruct, the modal diagonal (true by construction)
and the damping comparison damping_error_of_normal_close are all derived. Lemma 7.4 places
as primary_bounds, which prints _cP_ _≤_ _x_ _≤_ _CP_ with _c_ = exp( _−_ ( _D_ + 2 _C_ ) _L_ )/2 and the ratio
to _h_ within 4 _κc_ / _S_ . Proposition 7.5 places as SmoothCovariance: Cramer weights, square-root
amplitudes, reconstruct_amplitudes ( _H_ ( _a_ [2] ) = _T_ ) and compact_uniform_amplitudes give the
cone, the floor and the margin. It also carries the first weaker displayed inequality in §7 - the
paper’s _yσ_ _≥_ _c_ _[√]_ _S∗ζ_ is inverseLower _·_ _[√]_ _S∗_ _· ζ_ in the tree, smaller by _[√]_ _ζ_ and still sufficient for the
_ζ_ _[−]_ [1/2] that (7.33) needs. E162 records the pattern behind the three map-shaped partials: §7–§8
is stated in terms of the fields produced, not the operators used. E159 settles Lemma 9.7’s third
clause as inexpressible rather than unread. E149 places Proposition 9.3: the band-independent
harmonic set is modes residualBand, one Finset with the band quantified inside the statement
and the set updated once per stage, and the base error’s minus in (9.6) is on the opposite side
of the equality rather than dropped. Proposition 6.6’s last two clauses closed in E148 - the
pre-cutoff rectangle is the hypothesis form of MeanLocalCoefficient.coefficient_mul, and the
scaled normal row is meanClass_chartPrefactor_all - and E146 and E147 placed Proposition 8.1
and Lemma 8.2. Lemma 9.2 left this column in E139, and §8 has none left at all: E140 and E141
closed Lemmas 8.7 and 8.6, and E145 closed Corollary 8.5, whose two radial divergence identities
are declared at the paper’s own 2/ _R_ and 1/ _R_ connection weights. E94 places Proposition 9.1, the


25


row two earlier passes recorded as absent: the residual’s class _Wα_ +1/2 _−_ 3 _κ_ and the pressure’s _Wα_ +1/2
are one conjunction in LocalizedWaveBounds, stated for the object the tree calls globalGood and
the paper calls the normalised linear residual. E92 places Proposition 9.9 whole - the summed
local field, with divergence-freeness as a field of its own statement - and finishes Theorem 4.6’s
part (vi), the two reserved intervals, in ReservedPatches: disjoint log windows, _U_ = 0, and
_E_ = _c_ (1 + _η_ [2] ) _[−]_ [1] _X_ _[−]_ [1/2] _[−][λ]_ on each. Part (iv) was recorded by E92 as half placed; E93 closed it
and corrected that reading. The weight _ζ_, its flatness at both edges and the _δ_ _[−][m][α]_ loss are the
tree’s own ActiveAnnulusWeight.weight and edgeDistance, read at _y_ = log _X_ . The uniform lower
bound _|T_ 0 _|_ _≥_ _cζ_ is LeadingStressWeights.stress_lower_bound, with the same flat _ζ_ and no _α_
in the statement. Its constant is not the cone margin - a cone margin gives only nonvanishing,
which is stress_ne_zero - but the minimum of two edge-collar constants and a compactness
margin over the closed annulus, exists_global_lower_bound. It is existential, as the paper asks,
and no numeral is exposed. Theorem 4.6 is therefore placed in all six parts. Propositions 5.3, 9.5
and 9.6 were partial through E95 and are placed as of E97. The arithmetic was never in doubt:
the truncation exponent 2 _h_ ( _N_ + 1) is slowOrder, and _B_ 0 = 7/10, _C_ 0 _[∗]_ [= 6/5] [with] [1/10] [increments]

are residualWave and residualMean. What E97 matched is the analytic half clause by clause.
Proposition 5.3’s bound is truncationResidual_rate, whose exponent 2 _Nh −_ 2 _−_ _M_ is the paper’s
2 _h_ ( _N_ + 1) _−_ _Km_ at _Km_ = _m_ + 2 + 2 _h_ - exact in the derivative order and independent of _N_ and its divergence clause is divergence_slowVelocity_eq_zero, stated for the actual Euclidean
divergence of the finite sum rather than in the similarity chart. Proposition 9.5’s mean class is
MeanResidualBounds, which states 1 + _σ_ for every admissible _σ_ and evaluates at _σ_ 0 = 1/5 to the
paper’s 6/5; Proposition 9.6’s cycle output is gaugeTemporalStage_next_mean at _σ_ + 1/10, with
the wave side at gain _h_ ( _j_ + 1). One qualification is carried rather than dropped: Proposition 9.6’s
four ordered corrections are proved as four declarations, not as one composed step theorem, so
placing it assumes the composition. The remaining gap is therefore breadth, not a single clause:
thirty-three numbered results are still unread at statement level (thirty-two partial-unread and
one partial-inexpressible), and the partial rows are where the algebra is stated and the bounds are
assembled - the place a defect would sit, because the kernel never weighs the bounds. A kernel
check cannot compare an argument against the argument it formalizes.


**The** **§8** **rows,** **and** **what** **a** **name** **costs.** E131 and E132 recorded Lemma 8.7 and
Lemma 8.6 as partial on specific negatives: no block inverse, no uniqueness declaration,
no seminorm-to- _C_ _[m]_ conversion. Each negative is a declaration one module away. The
five-row inverses are LocalizedMomentRepair.matrix with det =0 and coefficients defined as the inverse; the _Sα_ _→_ _Mα_ clause is MeanRankUpdate.rank_update_meanClass;
uniqueness of the temporal inverse is TemporalMeanUpdate.timeDerivative_unique; and
the conversion is SmoothFourierData.coefficient_seminorm_bound at _p_ + 4, composed into
ParametricTorusInverse.mixedJet_inverse_bound with an explicit constant. One shape difference is recorded rather than smoothed: the composite loss is _m_ + 5 where the paper prints _m_ + 4,
the extra order being composition order and recoverable from the tree’s weight _[−]_ [4] summability
but not printed. That is a limit on the printed index, not on the estimate. E144 then re-read
Proposition 9.3 against the periodized assembly: the decomposition, the supports, the smooth
zero-extension layer and (9.6) are declarations, and the row stayed partial on exactly two clauses a single finite harmonic set carried across bands, and the sign of the base-flat error. E149 closed
both: the set is modes residualBand, one Finset quantified outside the band, and the base error’s
minus is moved across the equality rather than lost.


26


**8.4** **Implications** **beyond** **this** **repository**

Large formalizations of quantitative PDE estimates are becoming feasible, and this artifact is a
preview of their characteristic failure mode. The kernel will faithfully audit the combinatorial and
exponent-theoretic skeleton, which is where human error is most common and most damaging. It
will not audit the two things a numerical analyst cares most about: the size of constants and the
homogeneity class of the operator. If such developments are to support claims of the form “the
constant is explicit” or “the estimate is dimensionally correct”, those claims need to be reflected
into the types—as explicit numerals, as rational bounds, or as homogeneity statements stated as
theorems about the pullback—because otherwise no amount of compilation will bear on them.

### A Artifact index
All paths relative to commit f9e8bc5. “E” references are entries of ns-audit/AUDIT_LOG.md.


Path Declaration Line Used in

R3/ProblemStatement.lean breakdownStatement 150 §1.2
R3/ProblemStatement.lean CandidateProperties 92 §1.2
R3/Theorem.lean theorem_1_1_with_initial_rest 26 §1.2
R3/Theorem.lean theorem_1_1 46 §1.3, Prop. 3.4
R3/CandidateBreakdown.lean force_nonzero_of_no_global_solution 53 §1.3, §5.2
R3/WholeSpaceUniqueness.lean classical_uniqueness_on_Icc 30 Rem. 1.2; used at 60, 64
R3/WeightedSobolev.lean sobolevConstant 25 Ex. 3.1
R3/WeightedSobolev.lean lpNorm_six_le 42 Ex. 3.1
R3/WeightedSobolev.lean weightedSobolevConstant 210 §3.1
R3/LocalizedFluxEstimates.lean exists_weight_second_derivative_bound 176 Ex. 3.2
R3/LocalizedFluxEstimates.lean weightSecondDerivativeConstant 184 Ex. 3.2
R3/PressureFunctionals.lean averagedPressureDifferenceValue_bound 169 Ex. 3.3
R3/PressureFunctionals.lean averagedPressureDifference_bound 279 Ex. 3.3, E27
ExponentLedger.lean particularGain, particular_gain_eq - §3.5
ExponentLedger.lean manuscript_kappa_admissible - §3.5
CoordinateAlgebra.lean D, d, L 19–21 §4.1
CoordinateAlgebra.lean timeCoeff, axialCoeff 180–185 Lem. 4.2
SimilarityCoordinates.lean coordinateQ, coordinateEta, coordinateX 124, 340, 500 §4.1
SimilarityHomogeneity.lean coordinateQ_scale_h et seq. - §4.1
SimilarityProfile.lean pullback 45 Def. 4.1
SimilarityProfile.lean partialS_pullback, partialZ_pullback 224, 233 Lem. 4.2
SimilarityProfile.lean partialS_partialS_pullback 279 (8)
SimilarityProfile.lean partialZ_partialZ_pullback 296 (9)
PeriodicLocalization.lean innerCube 213 §2
PeriodicResidualLimits.lean periodicResidual_jets_eq_cut 138 §2
R3/ComparisonRateBound.lean exists_uniform_rate_bound 127 §1.3, §5.1
SpatialLocalization.lean cutPotential, cutVelocity 165–172 §5.3
SpatialLocalization.lean periodicPotential, periodicVelocity 210–216 §5.3
SpatialLocalization.lean spatialDivergence_spatialCurl_on 260 §5.3
SpatialLocalization.lean periodicVelocity_eventuallyEq 318 §5.3
TimeLocalization.lean activatedVelocity, activatedPressure 27–31 §5.2
R3/PositiveTimeForce.lean force, force_eq, force_contDiff 46–55 §5.2
R3CompactCandidate.lean compactForce_smooth 90 §5.2


27


### B Non-claims
For the avoidance of doubt, this paper does not claim, and its evidence does not support, any of the
following.


1. That the repository is unsound, contains a hidden axiom, or proves a false statement. The
verifications reported here point the other way.

2. That Lean or Mathlib is responsible for the statement-design choices. The same theorem,
written in prose, would admit the same objections; and the kernel is the component that
behaved exactly as specified.

3. That the comparison theorem is weak or circular. It is, in our assessment, the strongest part
of the development, and its hypotheses are close to minimal.

4. That the anisotropy of §4 is an error in the code. The code’s identities are correct; the finding
is that an isotropic reading of the viscous term is incompatible with them.

5. That the whole repository is 641 _,_ 332 lines of comparison argument. That figure is the whole
tree; the comparison chain is a small fraction of it, and we do not attribute the total to any
single module.

### References
[1] OpenAI, _NavierStokesAndEuler_, GitHub repository, commit f9e8bc5 (code, formalization

manifest, and accompanying manuscript).

[2] A. El Sayad and John, _Forensic_ _audit_ _log_ _for_ _openai/NavierStokesAndEuler_, ns
audit/AUDIT_LOG.md, entries E0–E168 (companion document).

[3] L. de Moura and S. Ullrich, _The_ _Lean_ _4_ _theorem_ _prover_ _and_ _programming_ _language_, Proc.

CADE-28, Lecture Notes in Comput. Sci. **12699** (2021), 625–635.

[4] The Mathlib Community, _The_ _Lean_ _mathematical_ _library_, Proc. CPP 2020, ACM, 2020.

[5] J. Leray, _Sur_ _le_ _mouvement_ _d’un_ _liquide_ _visqueux_ _emplissant_ _l’espace_, Acta Math. **63** (1934),

193–248.

[6] E. Hopf, _Über_ _die_ _Anfangswertaufgabe_ _für_ _die_ _hydrodynamischen_ _Grundgleichungen_, Math.

Nachr. **4** (1951), 213–231.

[7] T. Kato, _Strong_ _L_ _[p]_ _-solutions_ _of_ _the_ _Navier–Stokes_ _equation_ _in_ R _[m]_ _,_ _with_ _applications_ _to_ _weak_

_solutions_, Math. Z. **187** (1984), 471–480.

[8] J. T. Beale, T. Kato and A. Majda, _Remarks_ _on_ _the_ _breakdown_ _of_ _smooth_ _solutions_ _for_ _the_ _3-D_

_Euler_ _equations_, Comm. Math. Phys. **94** (1984), 61–66.

[9] L. Caffarelli, R. Kohn and L. Nirenberg, _Partial_ _regularity_ _of_ _suitable_ _weak_ _solutions_ _of_ _the_

_Navier–Stokes_ _equations_, Comm. Pure Appl. Math. **35** (1982), 771–831.

[10] C. L. Fefferman, _Existence_ _and_ _smoothness_ _of_ _the_ _Navier–Stokes_ _equation_, in: The Millennium

Prize Problems, Clay Math. Inst., 2006, 57–67.


28



