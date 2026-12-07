---
title: 'Del''s Theory: Time Is the Bottleneck: Why AI''s Binding Constraint Is Not Memory or Energy, but
  Time to Solution — supporting file: diagrams-time-is-the-bottleneck.pdf'
authors: El Sayad, Abdelrahman
date: '2026-12-02'
zenodo_version: '5'
doi: 10.5281/zenodo.24764043
zenodo: https://doi.org/10.5281/zenodo.24764043
license: cc-by-4.0
pdf: papers/24764043__diagrams-time-is-the-bottleneck.pdf
markdown: papers/24764043__diagrams-time-is-the-bottleneck.md
record_id: '24764043'
note: Supporting file from the same Zenodo record; the main paper has its own Markdown copy.
---
1 _,_ 400


1 _,_ 200


1 _,_ 000


800


600


400


200


**Serial** **floor:** _T_ = 20 _d_ **seconds,** _λ_ min = 20 **s**


0

|S|Col2|Col3|or|Col5|Col6|Col7|Col8|Col9|Col10|Col11|Col12|Col13|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|S|S|erial fo|or|or|or|or|or|or|or|or|or|or|
|S|S||||||||||||
||||||||_d_ = 50:|_T_ = 10|00 s = 1|6_._7 min|||
||||||||||||||
||||||||||||||
||||||||||||||
||||||||||||||
||||||||||||||

0 5 10 15 20 25 30 35 40 45 50 55 60


Critical path depth _d_ (steps)


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 4: The serial floor. No amount of parallelism moves a point below this line: the critical path must
be walked one step at a time. _Q_ and _V_ only add to it.


12


12


10


8


6


4


2


**Amdahl** **ceiling:** **speedup** **against** **workers** _W_


0

|α =<br>α =|Col2|0.1<br>S<br>0.5 ∞|= 10 for α|= 0.1|Col6|Col7|Col8|Col9|Col10|
|---|---|---|---|---|---|---|---|---|---|
|_α_ =<br>_α_ =|_α_ =<br>_α_ =|0_._1<br> 0_._5|0_._1<br> 0_._5|0_._1<br> 0_._5|0_._1<br> 0_._5|0_._1<br> 0_._5|0_._1<br> 0_._5|0_._1<br> 0_._5|0_._1<br> 0_._5|
|||||||||||
|||||||||||
|||||||||||
|||_S∞_|= 2 for _α_ =|0_._5||||||
|||||||||||

10 [0] 10 [0] _[.]_ [2] 10 [0] _[.]_ [4] 10 [0] _[.]_ [6] 10 [0] _[.]_ [8] 10 [1] 10 [1] _[.]_ [2] 10 [1] _[.]_ [4] 10 [1] _[.]_ [6] 10 [1] _[.]_ [8]

Workers _W_


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 5: Amdahl’s law, by work, not by step count. Speedup saturates at 1 _/α_ no matter how many
workers you add. The ceiling is the serial fraction, not the hardware.


13


**P1** **fitted** **curve:** **hard** **task** **time,** **2020–2030** **(ILLUSTRATIVE)**


|Col1|2020: 360 min|Fitted exponential|Col4|
|---|---|---|---|
|||2025: 240 min|2025: 240 min|
|||Fitted 2030: 160 min|Fitted 2030: 160 min|
||Paper example band: 0–5 min|||


2020 2025 2030

Year


**Key** **(same** **on** **every** **diagram):** blue line = model curve green dot = live-checked calculation
red dashed = threshold orange = counterexample or warning only teal = reported data purple = draft alternative


Figure 6: ILLUSTRATIVE, NOT A FORECAST. The P1 rate mismatch. One fixed rate cannot fit the
paper example: the 2020 to 2025 rate predicts 160 minutes in 2030, not 0 to 5. The purple band is the
paper example, the blue curve is the fit. Labelled ILLUSTRATIVE, not a forecast.


**The** **formulas,** **step** **by** **step**


**Step 1:** **Time to solution.** Let _λi_ be the latency of step _i_, a model forward pass, tool call or environment
response, and let _νi_ be the verification time for step _i_ .


_T_ = _Q_ +


_d_


_i_ =1


( _λi_ + _νi_ ) + _V_


What it means: total time is queueing and retrieval, plus every dependent step’s latency and verification,
plus final verification. The steps are serial by definition: step _i_ + 1 cannot begin until step _i_ produces its
output. Time accumulates linearly across sequential steps, as the sum shows. Each step adds its latency.
Nothing multiplies.

**Step** **2:** **Two** **different** **minima,** **not** **one.** Let _λ_ obs _,_ min be the smallest latency actually observed
in a run. Let _λ_ floor( _H_ ) be the physical floor for hardware _H_ : the fastest a step of this kind can run on
_H_, set by signal propagation, memory latency and network round trips. Let _H_ be the hardware.


_λ_ obs _,_ min = min _λi_

_i_


What it means: an observed minimum is not necessarily the physical floor. A run may never have hit the
floor, and the floor moves when _H_ changes. The earlier formalization used one symbol for both. That
was wrong, and is corrected here. The v3 key sheet symbol _λ_ min is that old single symbol, now split into
these two.

**Step** **3:** **The** **serial** **floor.** For any hardware _H_ and any parallel width _W_, using the physical floor
from Step 2:

_T_ _≥_ _Q_ + _V_ + _d λ_ floor( _H_ )


14



