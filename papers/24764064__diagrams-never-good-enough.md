---
title: 'Del''s Theory of Why It Will Never Be Good Enough — supporting file: diagrams-never-good-enough.pdf'
authors: El Sayad, Abdelrahman
date: '2026-12-02'
zenodo_version: '3'
doi: 10.5281/zenodo.24764064
zenodo: https://doi.org/10.5281/zenodo.24764064
license: cc-by-4.0
pdf: papers/24764064__diagrams-never-good-enough.pdf
markdown: papers/24764064__diagrams-never-good-enough.md
record_id: '24764064'
note: Supporting file from the same Zenodo record; the main paper has its own Markdown copy.
---
1 _._ 6


1 _._ 4


1 _._ 2


1


0 _._ 8


0 _._ 6


0 _._ 4


0 _._ 2


**Defect** **spectrum** _e_ ( _s_ ) = 1 **on** [0 _,_ 10] **:** **what** **each** **reviewer** **sees**


0

|e(s) = 1|Col2|Col3|
|---|---|---|
|_G_3 = 3 seen|_D_(3_,_ 7) = 4|_B_7 = 3 hidden|
||||
||||
||||
||||
||<br>||
|~~_g_~~1|~~= 3~~<br>~~_g_~~2|~~= 7~~|

0 3 7 10

Defect depth _s_


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 10: The defect spectrum. A reviewer of capability _g_ sees only the defects at depths up to _g_ . The
teal band is the ratchet: new genuine findings in work that passed the weaker reviewer. The grey part
past _g_ = 7 is the hidden burden _B_ 7 = 3. The hidden burden past _g_ = 3 is _B_ 3 = 7, real, never counted in
_G_ or _F_ .


30


12


10


8


6


4


2


**Fabrication** **floor:** _F_ = _G_ + _φ_


0

|Col1|Col2|Col3|Col4|Col5|1|Col7|Col8|Col9|Col10|φ = 4|Col12|Col13|Col14|Col15|Col16|Col17|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||_φ_ <br>_φ_ =<br>|= 0: _F_ <br> 1: _F_ =<br>|=_ G_<br>_ G_ +<br>|1<br>|1<br>|1<br>|1<br>|1<br>|1<br>|1<br>|1<br>|1<br>|1<br>|1<br>|1<br>|
|||_φ_ =|4: _F_ =|_ G_ +|4||||||||||||
||||||||||||||||||
|||||||||||_φ_ = 1|||||||
|||||||||||_φ_ = 0|||||||
||||||||||||||||||
|_G_|_G_|= 0,|_φ_ = 1:|_F_ =|1, nev|er pass|es||||||||||

0 0 _._ 5 1 1 _._ 5 2 2 _._ 5 3 3 _._ 5 4 4 _._ 5 5 5 _._ 5 6 6 _._ 5 7 7 _._ 5 8

Genuine findings _G_


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 11: The fabrication floor (Theorem 1). If the format guarantees at least one fabricated finding,
_φ ≥_ 1, then _F_ = _G_ + _φ ≥_ 1 for every artifact, however good. No artifact ever passes. This needs nothing
about the artifact: it is a property of the format alone.


31


12


10


8


6


4


2


**Quota** **model** **(draft** **alternative)** **against** **constant** _φ_ **model** **(** _K_ = 8 **,** _φ_ = 1 **)**


0

|Col1|Col2|Col3|Col4|Col5|Col6|Col7|Col8|Col9|Col10|Col11|Col12|
|---|---|---|---|---|---|---|---|---|---|---|---|
|||Quot<br>Cons|a _F_ = m<br>tant _φ F_|ax(_G,_ 8)<br>=_ G_ + 1|ax(_G,_ 8)<br>=_ G_ + 1|ax(_G,_ 8)<br>=_ G_ + 1|ax(_G,_ 8)<br>=_ G_ + 1|ax(_G,_ 8)<br>=_ G_ + 1|ax(_G,_ 8)<br>=_ G_ + 1|ax(_G,_ 8)<br>=_ G_ + 1|ax(_G,_ 8)<br>=_ G_ + 1|
|||_G_ = 0|: _F_ = 8,|fabricated|8||||_G_ = 7: _F_|= 8, fabr|icated 1|
|||||||_G_ = 4|: _F_ = 8,|fabricated|4|||
|||||||||||||
|||||||||||||
|||||||||||||

0 1 2 3 4 5 6 7 8 9 10

Genuine findings _G_


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 12: DRAFT ALTERNATIVE MODEL, not an established result. The quota model, a draft
alternative. A review returns at least _K_ = 8 items, so a defect-free artifact still gets 8 fabricated findings.
The constant- _φ_ model and the quota model differ on the floor and on what the apple pilot can estimate.
_K_ = 8 is the middle of the apple pilot range.


**The** **formulas,** **step** **by** **step**


**Step** **1:** **Genuine** **findings.**


_Gg_ ( _a_ ) =


- _g_

_ea_ ( _s_ ) _ds_
0


What it means: a reviewer of capability _g_ detects exactly the defects with depth at most _g_ . Here _a_ is
one artifact, a paper, a piece of code, or a picture, _s_ is defect depth, the capability a reviewer needs to
detect that defect, and _ea_ ( _s_ ) is the defect density, the defect mass at depth _s_ per unit of depth. Genuine
findings _Gg_ ( _a_ ) are the area under the defect spectrum from depth 0 up to the reviewer’s level. This
assumes reviewers are perfectly nested, so a stronger reviewer sees everything a weaker reviewer sees,
plus more. That assumption is false for real reviewers, and Step 18 says so.


**Step** **2:** **The** **hidden** **burden.**


_Bg_ =


- _∞_


_g_


_ea_ ( _s_ ) _ds_


What it means: the hidden burden _Bg_ is the defect mass deeper than _g_ . These defects are real and are in
the artifact, but this reviewer cannot see them. The hidden burden is not a finding. It is never counted
in _Gg_ or in _Fg_ . Worked example with the spectrum _e_ ( _s_ ) = 1 on depths 0 to 10 and 0 above 10: _B_ 3 = 7
and _B_ 7 = 3. A density like 1 _/_ (1 + _s_ ) [2] has total mass 1 over all depths from 0 to infinity, and still has
positive mass in every interval, which is why the numbers below can be fractions of a defect mass, read
as defect mass or as an expected count, not as a whole number count of listed findings.

**Step** **3:** **Total** **findings,** **and** **three** **kinds** **of** **pass.**


_Fg_ ( _a_ ) = _Gg_ ( _a_ ) + _φ_


32



