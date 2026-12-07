---
title: 'Del''s Theory of Connected Universes: The End of Everything — supporting file: diagrams-connected-universes.pdf'
authors: El Sayad, Abdelrahman
date: '2026-12-07'
zenodo_version: '4'
doi: 10.5281/zenodo.24918609
zenodo: https://doi.org/10.5281/zenodo.24918609
license: cc-by-4.0
pdf: papers/24918609__diagrams-connected-universes.pdf
markdown: papers/24918609__diagrams-connected-universes.md
record_id: '24918609'
note: Supporting file from the same Zenodo record; the main paper has its own Markdown copy.
---
20


15


10


5


**Worked** **example:** **support** **of** **each** **universe** **across** **the** **cascade**


0

|Col1|Col2|Col3|Col4|Universe 1|
|---|---|---|---|---|
|||||Universe 1|
|||||Universe 2<br>Universe 3<br>Line _θ_ = 14|
||||||
||||||
||||||
||||||
||||||


Step


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 19: The worked example, run by hand. Three universes in a ring, activities 12, 4, 10, line 14.
Start: 19, 15, 18, all stand. Disaster in Universe 1: activity 12 to 8, support 15, it survives. Universe 2,
untouched, falls at 13. Universe 1 falls at 13. Universe 3 stands at exactly 14, on the line, then falls alone
at 10. Total activity ends at 0. A fallen universe is plotted at 0 after its fall: Universe 1 falls at step 3,
when its support is 13, so its line drops to 0 at step 4, exactly as Universe 2’s line drops to 0 after its fall
at step 2. Step sizes, the activity removed by each fall, are 4, then 8, then 10, growing in this example,
not a theorem.


60


14


~~10~~


5


**Why** **“each** **alone** **below** **the** **line”** **is** **not** **enough**


0

|Col1|Col2|Col3|Col4|Col5|Col6|Col7|
|---|---|---|---|---|---|---|
|12|12|Line _θ_ = 10<br>_._6<br>10|Line _θ_ = 10<br>_._6<br>10|Line _θ_ = 10<br>_._6<br>10|_._8|_._8|
|12|||||||
|12|||||||
||||||||
||||||||

All three together Pair after one fall


Group


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 20: The stall example. Three universes, each _Ai_ = 9, line _θ_ = 10, _f_ = _w_ = 0 _._ 1. All three together
stand at _S_ = 9 + 1 _._ 8 + 1 _._ 8 = 12 _._ 6. One falls; each survivor now has 9 + 0 _._ 9 + 0 _._ 9 = 10 _._ 8, still above the
line, and the pair sustains itself. The cascade stalls with two standing. Connectedness alone does not
imply total collapse; support levels do. _GCD_ is the exact condition, not _AL_ .


61


**Expected** **completed** **steps** _E_ [ _K_ ] **against** _Q_ **(** _N_ = 100 **),** **shared-condition** **model**


100


80


60


40


20


0

|Col1|Col2|Col3|Col4|Col5|Col6|Col7|Col8|Col9|Col10|Col11|
|---|---|---|---|---|---|---|---|---|---|---|
|||Shared|condition|: _E_[_K_] =|99_Q_|99_Q_|99_Q_|99_Q_|99_Q_|99_Q_|
|~~_Q_~~ =<br>Pe|~~_Q_~~ =<br>Pe|0_._99: _E_[<br>r-step stal|_K_] = 99_ ×_ <br>l: _E_[_K_] =|0_._99 = 98<br> _ q_(1_ −q_99|_._01<br>)_/_(1_ −q_)||||||
|~~_Q_~~ =<br>Pe|~~_Q_~~ =<br>Pe||||||||||
||||||||||||
||||||||||||
|Gre|Gre|y dashed:|per-step s|tall mode|l, a difere|nt model|||||
||||||||||||

0 _._ 9 0 _._ 91 0 _._ 92 0 _._ 93 0 _._ 94 0 _._ 95 0 _._ 96 0 _._ 97 0 _._ 98 0 _._ 99 1

Chance the group condition holds, _Q_


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 21: The _q_ model, resolved to one model. This figure uses the shared-condition model, the model
of this theory, plus one additional assumption, stated plainly and not proved by the group theorem: all
or nothing, that the steps succeed or fail together. The cascade is deterministic given its structure, and
the steps are perfectly correlated through _GCD_ under that assumption, so they succeed or fail together.
Without the assumption, a structure could fail _GCD_ and still collapse several universes before stalling, so
_E_ [ _K_ ] = 99 _Q_ is the expectation under the additional assumption, not a consequence of the group theorem
alone. Let _Q_ be the chance _GCD_ holds. Then _K_ = 99 steps with chance _Q_ and _K_ = 0 otherwise, so
_E_ [ _K_ ] = 99 _Q_ and Pr(all collapse) = _Q_ . At _Q_ = 0 _._ 99, _N_ = 100: _E_ [ _K_ ] = 98 _._ 01, Pr(all collapse) = 0 _._ 99, not
0 _._ 99 [99] = 0 _._ 3697. The grey dashed curve is the per-step stall model from v2 Math results 8 and 9, where
each step succeeds with the same conditional chance _q_ : there _E_ [ _K_ ] = 62 _._ 4 and Pr(all) = _q_ [99] = 0 _._ 3697.
Those numbers are valid arithmetic under that different model, _q_ [99] is valid under a model with the same
conditional success probability at every step, and it is not an independence error. They are not this
theory’s model, and they are not plotted as if they were. Falsifier 7, the _q_ -stall falsifier, is retired. _q_ is
kept only as an idealised model, or it can be dropped in favour of _GCD_ as the only chance-like quantity.


**The** **formulas,** **step** **by** **step**


**Step** **1:** **The** **world** **of** **universes,** **and** **the** **fall** **operator.** Take a finite collection of _N_ universes.
There are two kinds of links between them. A solid line is a support link. A dashed line is a damage link.
After a disaster, each universe has an activity level, a non negative number. The fall operator _FD_ is the
closure of a universe set under the fall rule.


_FD_ ( _C_ ) = the smallest set that contains _C_ and is closed under the fall rule


What it means: start with _C_, the set of universes that have already fallen. Add every universe that the
fall rule makes fall because of _C_, then repeat, adding every universe that falls because of the ones added,
until no more can be added. That closure is the whole cascade, frozen at the end. This is Definition 3,
corrected: it now includes damage, and it is a closure, not a sequence of steps. The sequence is Step 4.


62



