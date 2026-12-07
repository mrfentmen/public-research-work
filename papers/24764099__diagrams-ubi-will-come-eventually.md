---
title: 'Del''s Theory: UBI Will Come Eventually — supporting file: diagrams-ubi-will-come-eventually.pdf'
authors: El Sayad, Abdelrahman
date: '2026-12-02'
zenodo_version: '3'
doi: 10.5281/zenodo.24764099
zenodo: https://doi.org/10.5281/zenodo.24764099
license: cc-by-4.0
pdf: papers/24764099__diagrams-ubi-will-come-eventually.pdf
markdown: papers/24764099__diagrams-ubi-will-come-eventually.md
record_id: '24764099'
note: Supporting file from the same Zenodo record; the main paper has its own Markdown copy.
---
**Logistic** **adoption** _a_ ( _t_ ) **,** **years** **after** **midpoint** _t_ 0


1


0 _._ 8


0 _._ 6


0 _._ 4


0 _._ 2


0

|Col1|Col2|Col3|1|Col5|Col6|Col7|Col8|Col9|Col10|Col11|
|---|---|---|---|---|---|---|---|---|---|---|
|||_K_cap =|_K_cap =|_K_cap =|_K_cap =|_K_cap =|_K_cap =|_K_cap =|_K_cap =|_K_cap =|
|||<br>_K_cap =|0_._8|||90%|at 164|.79 year|s||
||||||||||||
|_t_~~0~~: _a_|_t_~~0~~: _a_|= 0_._5|||||Platea|u _K_cap|= 0_._8||
||||||||||||
||||||||||||
|||~~_−_~~|||||||||
|~~10% ~~|~~10% ~~|~~t~~ ~~164~~|~~79 years~~||||||||


_−_ 250 _−_ 200 _−_ 150 _−_ 100 _−_ 50 0 50 100 150 200 250 300 350 400


Years after _t_ 0


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 16: The delay clock. The curve does not start at zero adoption: _a_ ( _t_ 0) = 0 _._ 5 at the midpoint.
If the clock starts near zero adoption, 10 percent is 164.79 years before the midpoint, so 10 percent to
90 percent takes about 329.6 years. Del needs to confirm which clock he means. Erosion is capped at
_K_ cap _· s_ : at _K_ cap = 0 _._ 8, _s_ = 0 _._ 8, the residual floor is 0.36.


49


**Residual** **demand** **share** 1 _−_ _a s_ **against** **adoption** _a_ **(** _s_ = 0 _._ 8 **)**


1


0 _._ 8


0 _._ 6


0 _._ 4


0 _._ 2


0

|1 −|Col2|0.8a|Col4|Col5|Col6|Col7|Col8|Col9|Col10|Col11|Col12|
|---|---|---|---|---|---|---|---|---|---|---|---|
|1_ −_|1_ −_|0_._8_a_|0_._8_a_|0_._8_a_|0_._8_a_|0_._8_a_|0_._8_a_|0_._8_a_|0_._8_a_|0_._8_a_|0_._8_a_|
|_a_ =|_a_ =|0: all dem|and rema|ins||||||||
|||||||||Firm|exits at _a_|_ >_ 0_._625||
|||||||||||||
|||||||||||||
|||||||_a_ =|0_._|9: _Dr_ =|0_._28_ D_(_p_|)||

0 0 _._ 1 0 _._ 2 0 _._ 3 0 _._ 4 0 _._ 5 0 _._ 6 0 _._ 7 0 _._ 8 0 _._ 9 1

Adoption _a_


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 17: The bleed. At _a_ = 0 _._ 9, _s_ = 0 _._ 8, residual demand is 0 _._ 28 _D_ ( _p_ ): 28 of 100 units. A firm exits
when _Dr_ _< F/_ ( _p −_ _c_ ); if fixed cost is half the full-demand margin, exit is at _a · s >_ 0 _._ 5, so _a >_ 0 _._ 625 for
_s_ = 0 _._ 8. “Price collapse” is renamed “demand erosion at fixed price”.


50


300


200


100


**Budget:** **spending** **against** **revenue,** **before** **and** **after** **the** **layer** **goes**


0

|Col1|Col2|Col3|Col4|Col5|Col6|Col7|Col8|
|---|---|---|---|---|---|---|---|
|||24|24|0|0|200|200|
|||24||||||
|100|100|||||||
|||||||||
|||||||||

Spending _G_ + _U_ _·_ Pop Revenue before Revenue after


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 18: The budget, the right way round. UBI is spending, on the left. Worked counterexample,
with invented round numbers, an illustration, not observed government finances: _G_ = 100, layer 40,
other revenue 200, so revenue before is 240. After the layer is gone revenue is 200, which still covers
spending, so no adjustment is required. “Something must adjust” holds only if the budget was binding
and the lost layer is a meaningful share. At 2 percent, the adjustment is 2 percent. UBI is not entailed:
five instruments satisfy the budget, and the paper’s own funding clause points at the still-taxable AI,
compute, and energy layer.


**The** **formulas,** **step** **by** **step**


**Step** **1:** **The** **engine** **condition,** **corrected.** Let _K_ be the total upfront cost of building a clone,
including labour time. Let _C_ switch be a customer’s cost of switching to the clone. Let _p_ be the price the
incumbent charges per period, and let _H_ be the comparison horizon, the number of periods. Let upkeep
be the ongoing maintenance cost of the clone. The engine fires for a given customer when the total cost
of switching, counted over the same horizon as the price it replaces, is less than the price of staying, and
the clone is good enough for that customer’s use case. For constant monthly price _p_,


_K_ + _C_ switch + upkeep _< Hp_


What it means: building a clone is a one off cost, while the subscription is paid every period. Comparing
the two directly is a category error. A 500 dollar clone against a 30 dollar monthly price looks like a bad
deal at 500 _<_ 30, but the original costs 360 dollars every year, so the clone pays for itself in about 17
months. Worked example: _K_ = 500, _C_ switch = 0, upkeep = 0, _p_ = 30 per month. Then _H_ must satisfy
500 _<_ 30 _H_, so _H_ _>_ 16 _._ 67 months. At _H_ = 24 months the saving is 720 _−_ 500 = 220. The paper’s scenario
has _K_ about 0, one subscription already owned, but that does not make the clone free: the person’s time,
additional usage costs, maintenance, and future compatibility still count, and they sit in _K_ and upkeep
here. Upkeep is a draft addition, not in the paper. The horizon cannot be dropped, because without it
the inequality compares unlike quantities.


51



