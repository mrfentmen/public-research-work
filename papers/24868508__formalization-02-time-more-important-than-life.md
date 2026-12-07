# Formalization 02: Del's Theory: Time Is More Important Than Life

Companion to the draft paper of the same name. Supersedes Formalization 01. House labels: **Definitional** (true by the definitions stated), **Empirical** (resting on the measured record), **Bet** (a premise the theory openly takes a side on), **Argued** (a reasoned claim, not a measurement). No em dashes.

Changes from 01, in one place so a reader can see them: the scope problem found by the outside audit is fixed by splitting the theorem in two (section 1); the hard floor is restated for known biochemistry only (section 3); premise P3 is re-aimed at its true opponent (section 2); the dependence structure is anchored to its established name (section 1); Meillassoux is added beside P3 (section 2). Nothing else in 01 is changed. The 01 file is kept on file, untouched.

---

## 1. Two readings of "more important", kept apart

The audit of 01 found one real defect: its definitions spoke of dependence across possible worlds, while its Lemma 2 proved dependence across the timeline of our universe. Those are different claims, and 01 let them share one symbol. This version gives each its own name.

**D1 (Temporal dependence).** For two things A and B, write B ⇒ₜ A when: at every time at which B exists, A exists, and there is at least one time at which A exists and B does not.

**D2 (Temporal ranking).** A is more important than B in the temporal sense, written A ≻ₜ B, exactly when B ⇒ₜ A and not (A ⇒ₜ B). One side needs the other at every moment of its existence; the other has moments of its own.

**D3 (Modal dependence).** Write B ⇒ₘ A when: in every possible world in which B exists, A exists, and there is at least one possible world in which A exists and B does not.

**D4 (Modal ranking).** A ≻ₘ B exactly when B ⇒ₘ A and not (A ⇒ₘ B).

**Anchoring note.** D3 and D4 are the structure the *Stanford Encyclopedia of Philosophy* entry "Ontological Dependence" (substantively revised May 2025) calls **asymmetrical rigid existential dependence**: x depends on y when necessarily x exists only if y exists, and it is not the case that y necessarily exists only if x exists. This formalization does not invent that relation; it applies it. The same entry warns that the simple modal definition has difficulties in certain philosophical examples, notably Fine's counterexamples (Socrates and the set {Socrates}: the set rigidly depends on the man by the modal test, yet the man is not ontologically dependent on his singleton in the intended sense). That difficulty does not touch this application: life and time are not a member and its set, and the dependence claimed here is carried by a measured temporal asymmetry, not by the modal test alone. The entry is cited so a reader can check that claim.

**The two rankings relate as follows.** The temporal ranking is the claim the cosmological record proves. The modal ranking is the stronger claim, and it needs one extra premise, stated in section 2 as P4. The paper's headline theorem is the temporal one. The modal one is a corollary, labelled with its extra cost.

## 2. The premises

**P1 (Life is a process in time).** *Definitional, on the working definition of life.* A living system is a state that changes: it has a state x(t) defined on a time interval, and its living consists in the change, metabolism, growth, response, repair. Formally, a living system occupies an interval [t0, t1] with

> t1 − t0 > 0, and x(t) not constant on [t0, t1].

(NASA's working definition, a self-sustaining chemical system capable of Darwinian evolution, is a process definition in exactly this sense: sustaining, evolving, and reproducing are all verbs that take time.)

**P2 (The record).** *Empirical.* The universe's age is T ≈ 13.8 billion years. The earliest evidence of life is ≈ 3.8 billion years old. The first stars formed ≈ 0.1 to 0.2 billion years after the beginning; before them the universe contained no elements heavier than lithium, so the elemental ingredients required for known terrestrial biochemistry were absent.

**P3 (Observer-independent temporal existence).** *Bet, declared.* Time's existence does not require life or living observers: "time exists at t" is a meaningful claim about the world, not about who is watching it. This is the only commitment the theorem needs, and it is deliberately narrower than the position 01 named. The theory does **not** assume that time would exist with no change of any kind; that stronger question is left open, and the author's Connected Universes takes its own side of it separately.

*The true opponent, stated exactly.* The opponent of P3 is the position that biological life or living observers are necessary for time to exist. Aristotle, Leibniz, Barbour, and Rovelli are **not** that opponent: on their relational views time depends on events or change, and a universe of stars, particles, and physical interactions with no biological life in it would still have time. The draft paper's section 4 argued against them as if they were; this version corrects that. Meillassoux's *After Finitude* supports P3 from the other side: his "ancestrality" is the argument that we can meaningfully speak of a reality that existed before humans, consciousness, and recognizable life, against philosophies that make reality inseparable from thought or experience. Meillassoux does not establish the ranking; he establishes that the sentence "time ran before life" is meaningful, which is what P3 needs.

**P4 (A lifeless possible world).** *Argued, not observed.* There is a possible world in which time exists and life never exists anywhere. The argument: take the first ten billion years of our own universe as the exhibit. Its physics ran, stars formed and died, and nothing in that physics required life to appear. A world running the same laws with slightly different expansion, one that cools before structure can form or recollapses before chemistry, is a world of time with no life in it, and nothing in the laws forbids it. P4 is the extra premise the modal corollary costs, and it is labelled Argued because no one has observed another universe.

## 3. Lemma 1: Life ⇒ₜ Time

*Claim.* Wherever life exists, time exists and elapses.

*Proof.* Take any living system. By P1 it is a state x(t) on an interval [t0, t1] with t1 − t0 > 0. An interval of positive length is time existing and elapsing. So the existence of the living system implies the existence of time. In the limit case, set t1 − t0 = 0: the trajectory x(t) collapses to a single point x(t0), one frozen state. A single state performs no metabolism, sustains nothing, and evolves nothing; by P1 it is not a living system. So there is no time at which life exists and time does not. ∎

*Formal restatement.* Let L be the set of times at which life exists, and T the set of all times. Lemma 1 says L ⊆ T, and more: every element of L sits inside an interval of positive length. Life at an instant would be a set of measure zero, and P1 excludes it.

## 4. Lemma 2: not (Time ⇒ₜ Life)

*Claim.* There are times at which time exists and life does not.

*Proof by exhibit, in two strengths.*

*Hard floor.* By P2, for the first ≈ 0.15 billion years there were no stars and no elements beyond lithium. The elemental ingredients required for known terrestrial biochemistry were absent, and no scientifically established alternative chemistry capable of supporting life in that environment has been demonstrated. Yet that era is part of the universe's 13.8 billion years: time existed through it. So the set T \ L (times with no life) is non-empty, with measure at least ≈ 0.15 billion years, on grounds that do not depend on how hard anyone has searched. This is stated for known biochemistry, not for every conceivable chemistry: NASA's working definition does not formally establish that every conceivable form of life must use carbon and oxygen, and this version does not claim it.

*Evidenced span.* By P2, life is evidenced only from ≈ 3.8 billion years ago, so on the present record:

> measure(T \ L) ≥ 13.8 − 3.8 = 10.0 billion years,
> measure(T \ L) / measure(T) ≥ 10.0 / 13.8 ≈ 72.5%.

At least 72.5 percent of all time, on the evidence, has been lifeless, and at most 27.5 percent has contained any life at all. Two distinctions are kept: this is **no life found**, not a demonstrated absence of life anywhere (the earliest evidence comes from Earth, and Earth has not been established as the first home of life in the universe); and a future discovery of older life would shrink the 10.0 figure. It cannot shrink it below the hard floor of ≈ 0.15 billion years, and it cannot touch the conclusion, which needs only T \ L non-empty. ∎

*Formal restatement.* L ⊊ T: life's times form a **proper subset** of all times. The inclusion is strict, and the complement is measured, not merely asserted.

## 5. Theorem: Time ≻ₜ Life

*Proof.* By Lemma 1, Life ⇒ₜ Time. By Lemma 2, not (Time ⇒ₜ Life). By D2, with A = Time and B = Life, this is exactly the definition of Time ≻ₜ Life. ∎

This is the theorem the cosmological record proves, and the only theorem the paper's headline states.

## 6. Corollary: Time ≻ₘ Life, on P4

*Claim.* Time is more important than life in the modal sense as well.

*Proof.* Lemma 1 already gives the first half in modal form: by P1, in every possible world containing life, time exists, since a living system is a process on an interval of positive length in any world where it exists at all. The second half is P4: there is a possible world with time and no life anywhere. By D4, that is exactly Time ≻ₘ Life. ∎

*Label.* The corollary is conditional on P4 in addition to P1, P2, and P3. The 01 version asserted the modal line as if the temporal exhibit proved it; this version does not. The temporal theorem stands without P4; the modal corollary stands on it.

## 7. Corollary: no collision with Connected Universes

Connected Universes asserts a dependence of time on **change in general**: when the last change ends, time ends. In this notation that is a claim about a third term:

> Connected Universes: Time ⇒ Change. Time cannot exist without change.
> This theory: Life ⇒ₜ Time, and not (Time ⇒ₜ Life). Life cannot exist without time, and time can exist without life.

The premise P3 used here is independence from **life**, not from change, so the two claims do not touch. Both are satisfied simultaneously by the record of P2: ten billion years in which time existed, change existed, and life did not. No contradiction. ∎

## 8. What would break the proof

The proof is a chain of links, and each link names its own attack:

- **Break P1:** exhibit a living system that is not a process in time, life at an instant or outside duration. Lemma 1 falls, and with it both the theorem and the corollary.
- **Break P2's floor:** show that known terrestrial biochemistry was possible with no elements heavier than lithium, or that the pre-stellar era did not occur. Lemma 2's hard floor falls (its evidenced span could survive).
- **Break P3:** show that time is produced by life, that it arises from living observers and did not run before them. Lemma 2's reading of the record falls: the ten billion years would become an artefact of the looking.
- **Break P4:** show that every possible world with time must contain life, that the laws permit no lifeless history. The modal corollary falls. The temporal theorem stands untouched, since it never used P4.

Attacks on the strong form of temporal realism (time with no change at all) do **not** break this proof, because the proof never uses the strong form. That is the formal content of the draft paper's section 4.

## 9. Status of the whole

- D1, D2, D3, D4: Definitional. D3 and D4 are the established structure of asymmetrical rigid existential dependence, applied, not invented.
- Lemma 1: Proved, from P1.
- Lemma 2: Proved, from P2 (hard floor for known biochemistry, Empirical/Argued; evidenced span Empirical).
- Theorem (temporal): Proved, conditional on P1, P2, P3.
- Corollary (modal): Proved, conditional on P1, P2, P3, P4.
- P3: Bet, declared in the open, the restricted form only, aimed at its true opponent.
- P4: Argued, declared in the open, the one extra premise the stronger claim costs.

The theorem is exactly as strong as its premises, and the premises are labelled so a reader can refuse any one of them and see precisely what falls with it.
