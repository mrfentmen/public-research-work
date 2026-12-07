---
title: 'Del''s Theory of the AI Revolution — supporting file: diagrams-ai-revolution.pdf'
authors: El Sayad, Abdelrahman
date: '2026-12-02'
zenodo_version: '3'
doi: 10.5281/zenodo.24764051
zenodo: https://doi.org/10.5281/zenodo.24764051
license: cc-by-4.0
pdf: papers/24764051__diagrams-ai-revolution.pdf
markdown: papers/24764051__diagrams-ai-revolution.md
record_id: '24764051'
note: Supporting file from the same Zenodo record; the main paper has its own Markdown copy.
---
4


3


2


1


**Loop** **gain:** **largest** _|λ|_ **against** _G_ = _βδ_


0

|Negat|ive G: u|nstable,|oscillatin|g|Col6|Col7|Col8|Col9|Col10|Col11|Col12|Col13|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
||||||||||||||
|||||_G_ =|0: eigen|values ex|actly 1,|no deca|no deca|y|||
|||||||||||||_λ|_<br>_|_ = 1|
|||||||||||Und<br>Stabilit|amped _|_<br>y line _|λ_|_λ|_<br>_|_ = 1|
||||||||||||||


_−_ 4 _−_ 3 _−_ 2 _−_ 1 0 1 2 3 4 5 6 7 8


Loop gain _G_


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 7: The loop math, kept, with corrections. Any nonzero _G_ is unstable undamped. Mutual escalation
needs _β_ _>_ 0 and _δ_ _>_ 0, not just a positive product. At _G_ = 0 the eigenvalues are exactly 1 and there is
no decay, but zero loop gain does not necessarily mean zero interaction: _G_ = 0 only means _β_ = 0 or _δ_ = 0
(or both). If only one coupling is zero, for example _β_ = 2, _δ_ = 0, one-way interaction remains and _J_ [3] has
6 in its top-right entry, so one front still grows the other, linearly. The fronts completely disconnect only
when both couplings are zero, _β_ = 0 and _δ_ = 0, when _J_ is the identity.


21


120


100


80


60


40


20


**Damped** **steady-state** **multiplier** _M_ **against** **loop** **gain** _G_


0

|Col1|Blow|s up at G = µ µ<br>R D|= 0.09|Col5|Col6|
|---|---|---|---|---|---|
|||_G_ = 0_._08: _M_ = 1|00|||
|||||||
|||||||
|||_G_ = 0_._04: _M_ = 2|0|||
||||||_G_)|
|||||_M_ = 1_/_(0_._09_ −_|_G_)|
|||||||

0 0.02 0.04 0.06 0.08

Loop gain _G_


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 8: The damped steady-state multiplier _M_ against loop gain _G_ . _M_ = 1 _/_ ( _µRµD_ _−_ _βδ_ ) is the
shared denominator factor in the matrix solution, not the entire steady state. The full steady state is


_u_ : with _µR_ = _µD_ = 0 _._ 3, _β_ = _δ_ = 0 _._ 2, _u_ = (0 _._ 1 _,_ 0 _._ 15), _M_ = 20 and _x_ _[∗]_ = (1 _._ 2 _,_ 1 _._ 3)


_x_ _[∗]_ = _M_


- _µD_ _β_
_δ_ _µR_


before clipping. As loop gain approaches damping, _M_ blows up: at _G_ = 0 _._ 08, _M_ = 100.


22


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 9: The per-country branching tree, drawn as a tree. Root _v_ 0 is the present in one country; internal
nodes are public, datable branch events; leaves are outcomes for that country: downfall, renaissance, or a
mixed or unfinished state. Each edge carries a probability _pe_ in [0 _,_ 1], edges out of one node are mutually
exclusive and sum to 1, and no edge probability is estimated in the paper. Branch A, the ladder, is
graded about one chance in a hundred for the full ladder in any given country, a qualitative grade, not
a measured probability; no number is given for B or C. Branches are not sealed off: a country can live
down B, fall into C, and still climb the first rungs of A. The world is a collection of per-country trees, not
one world tree. The country calculation is in the step text: if each of 10 countries independently had a 1
percent chance of climbing the ladder, the chance at least one climbs is 1 _−_ (0 _._ 99) [10] = 0 _._ 0956, about 9.6
percent; for 20 countries, 0 _._ 1821, about 18.2 percent, an illustration under independence, not a forecast.


**The** **formulas,** **step** **by** **step**


**Step** **1:** **The** **state** **variables** **are** **continuous** **intensities.**


_Rt, Dt_ _∈_ [0 _,_ 1]


What it means: resistance intensity _Rt_ and defence intensity _Dt_ at step _t_ are continuous numbers between
0 and 1, not counts of people and not rung numbers. _Rt_ = 0 means no organized resistance, _Rt_ = 1 means
the highest intensity the model tracks, and the same for _Dt_ . Time moves in discrete steps, _t_ = 0 _,_ 1 _,_ 2,
and so on. The clip function clip[0 _,_ 1]( _x_ ) = min(1 _,_ max(0 _, x_ )) keeps every next value inside [0 _,_ 1].

**Step** **2:** **The** **rungs** **are** **observable** **indicators,** **not** **numbers** **to** **add.**


rung _k_ observed when _Rt_ _≥_ _τk_


What it means: the thresholds _τ_ 1 _, τ_ 2 _, τ_ 3 _, τ_ 4 are draft numbers in (0 _,_ 1), unmeasured, to be set in advance
before any test. A resistance rung is observed when _Rt_ crosses its threshold. The resistance rungs are
argument, obstruction, property damage, sabotage, and violence against people. The defence kinds are
corporate, state, grassroots, and mass mobilisation, and they can all exist at the same time, so they are
not successive levels. The old model added numbers to rung labels, which has no meaning, and this fixes
that.

**Step** **3:** **The** **resistance** **recruitment** **equation.**


_Rt_ +1 = clip[0 _,_ 1]


�(1 _−_ _µR_ ) _Rt_ + _αFt_ + _βDt −_ _γLtRt_

23



