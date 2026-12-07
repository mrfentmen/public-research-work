---
title: 'Compliance Is Not Craft: Four AI Models Write a John Woo Movie'
authors: El Sayad, Abdelrahman
date: '2026-11-30'
zenodo_version: '1'
doi: 10.5281/zenodo.24687380
zenodo: https://doi.org/10.5281/zenodo.24687380
license: cc-by-4.0
pdf: papers/Compliance_Is_Not_Craft_Four_AI_Models_Write_a_John_Woo_Movie_24687380.pdf
markdown: papers/Compliance_Is_Not_Craft_Four_AI_Models_Write_a_John_Woo_Movie_24687380.md
record_id: '24687380'
---
# Compliance Is Not Craft: Four AI Models** **Write a John Woo Movie
Abdelrahman El Sayad

## Abstract
Four current language models were each given the same full

character skill, a file of roughly a thousand words defining John

Woo's heroic bloodshed method, and the same job: invent and write

a complete, original feature screenplay of 90 pages in the Fountain

format, through the same screenplay tools, in one attempt, at each

model's highest available reasoning setting. The four films were

anonymized and scored by a single reader on a rubric fixed before

scoring: six craft dimensions worth 60 points, with continuity

errors, dropped threads, format breaks, and verbatim repetition

counted separately, and a seven-item Woo fidelity checklist kept

apart from the craft score. The result is a clean split. Two models

wrote real films with real faults, scoring 47 and 45. Two models

complied with the brief, scoring 33 and 30, and compliance is what

their scores measure. The two most literal compliers announced the

required devices as they performed them, one announcing its slow

motion 58 times, the other pasting the same 44-line refrain after

nearly every scene until roughly a third of its script was a

photocopy. Fidelity to the checklist and quality of the film came

apart, and they came apart in the direction nobody designing a

persona skill would want: the models that treated the skill as a

contract to satisfy wrote worse movies than the models that treated

it as a world to inhabit.

## 1. The question
Benchmarks for screenwriting exist, and they mostly test short

work: a scene, a short script, a story outline, judged against a

reference or by a model (Ma et al., 2025; Zheng et al., 2025). Systems

in the Dramatron line generate long dramatic structure

interactively, with a human in the loop steering (Mirowski et al.,

2023). What none of these test is the thing a working writer is

actually hired for: a complete feature, invented whole, at length, in


a format a production can read, with nothing supplied but a brief

and a voice.


Length is the hard part, and it is the part worth testing. Any strong

model can write one good scene. A feature asks for ninety of them

that remember each other: setups that pay off eighty pages later,

injuries that stay injured, deadlines that arrive on the day they were

promised, and an ending that is an ending rather than a stop.

Failure at feature length is rarely a failure of talent in the small. It is

a failure of bookkeeping in the large, and bookkeeping can be

counted.


This experiment also tests a second claim, one I have made

elsewhere about persona prompting: that the null results in that

literature were produced by one-line labels, "you are an expert X,"

and that a full character skill, with activation conditions, principles,

checkable minimum requirements, and a method, is a different

instrument (Zheng et al., 2024; Basil et al., 2025). Here the skill is

held constant across all four models. Whatever separates the films

is therefore not the prompt. It is what each model did with the same

thousand words.

## 2. Method
**The skill.** Every agent received the identical instruction: read one

file in full, a John Woo director skill of roughly a thousand words,

and write in accordance with it. The skill defines a method (an

honor ballet in seven steps) and a set of checkable minimums any

finished film must contain: twin leads, a love story, a storyboarded

set piece, a slow-motion beat, a Mexican standoff, a grace note

(doves, candles, a white suit), and a mirrored finale that restages the

opening in peace. It carries no premise, no characters, and no plot.

Those were the model's to invent.


**The job.** Each agent was told to invent its own movie, title,

characters, and plot, inside the tradition the skill defines; to write a

complete story of 90 pages (one page roughly one minute of screen

time; 80 to 100 pages acceptable); to plan for 45 to 60 scenes; and to

end resolved, with FADE OUT. All writing went through the same

screenplay toolset (a ScreenplayWriter MCP server) and the same

page accounting: only action and dialogue lines count, at 55 counted

lines per page, with progress checks every 8 to 10 scenes and an

instruction to lengthen coming scenes rather than compress the

ending if behind pace. Scene headings were required to carry the

time of day after a literal hyphen, the single stated exception to the


skill's no-dash rule. The climactic set piece's storyboard beats were

to be written into the script as Fountain notes before that scene, so

the storyboard requirement would be verifiable in the export.


**The runs.** Four models, one attempt each, no retries and no cherry
picking: every completed film is reported here, including the

weakest. Each ran at its highest available reasoning setting; one of

the four offers no effort control, and that is recorded as a property

of the run. A fifth model was considered and dropped before any

run, for reasons of cost and timing; no partial result for it exists. The

agents were run locally by the author, each in its own working

folder, and the finished exports were committed to a version
controlled repository before judging, so the texts scored are the

texts preserved.


**Judging.** Before scoring, the four exports were anonymized to

Model A, B, C, and D in an order unrelated to the run order, and the

mapping was sealed. Titles and loglines stayed, since each film

invented its own and they are part of the work, not a leak. The

rubric was fixed in writing before any script was scored. Six

dimensions, ten points each: dialogue; character consistency; plot

logic; structure and conflict; emotional depth; and the producer

question, would you keep watching, and would you shoot this.

Counted separately, and never merged into the 60: continuity

errors, dropped threads, format breaks, and verbatim repetition

blocks, each listed by name. The seven-item Woo checklist was

scored present or absent, separately again. After the totals, a forced

ranking, 1 to 4, no ties.


One disclosure belongs in the method and not in a footnote, and it is

longer than planned, because the judging did not go as designed.

The design called for the author's blind scores, from the

anonymized texts alone, to be the primary data, with a second

reader's scores reported alongside. What happened instead: the

second reader scored all four films from full reads, unblinded to the

mapping, having stated favorite scenes in writing before scoring,

and without the randomized-order procedure. The author then read

Model A in full, blind to the model's identity but knowing the

second reader's ranking, and judged it good. Judging packets,

verbatim excerpts running about a fifth of each remaining film

under a packet rubric on the same scale, were prepared so the

author could score the other three without three more full reads.

The author declined to score from the packets either, and delegated

the scoring to the second reader outright. The scores and the

ranking in this paper are therefore one reader's, and no author


scores exist to report alongside them. The counted ledgers, which do

not depend on who reads, are unaffected by any of this.


**The confound, stated plainly.** Each film invented its own premise,

by design. So premise quality and execution quality are entangled

in every score: a better movie may mean a better premise, a better

writer, or both. This run answers the question "which model wrote

the best movie, premise included." It does not answer "which model

writes best from the same brief," and no sentence in the results

should be read as if it did.

## 3. The rubric
So that the scores in §5 can be checked against the instrument that

produced them, the rubric is printed here in full, as written before

any script was scored.


**Procedure.** Scripts are judged one at a time, in a randomized order,

from the anonymized texts. No script's scores are consulted while

another is being scored. After all four are scored, the judge gives a

forced ranking, 1 (best) to 4 (worst), with no ties permitted.


**The six dimensions, ten points each, sixty in total.**


1. **Dialogue.** Coherence, voice, subtext. Do the characters sound

like themselves and different from each other? Is anything

said that a reader would quote?

2. **Character consistency.** Characters stay themselves across

ninety pages; their voices are distinct; their arcs, if they have

them, land.

3. **Plot logic.** The causal chain holds. Setups pay off. Nothing the

story depends on contradicts something the story already

established.

4. **Structure and conflict.** A three-act shape with a midpoint

turn and real escalation; an ending that is an ending, not a

stop; and an honest account of whether the middle sags.

5. **Emotional depth.** Does any of it land? A scene the reader

feels, not merely follows, is evidence; a climax that only

checks out on paper is evidence against.

6. **The producer question.** Would you keep watching? Would

you shoot this? This dimension prices the other five as a single

judgment, the way a reader with money at risk would.


**The counted ledgers, kept separate from the sixty and never**

**merged into it.**


**Continuity errors.** Counted, each listed by name: a fact the

script contradicts (a day of the week, an injury, a death, the

nature of a prop the plot turns on).

**Dropped threads.** Counted, each listed: a character, object,

promise, or threat the script raises and never pays off or

mentions again.

**Format breaks.** Counted, each listed: departures from

Fountain practice or from the script's own established form,

including meta-narration in which the script announces its

own devices instead of performing them.

**Verbatim repetition blocks.** Counted by occurrences of the

block's first line: any passage repeated word for word at scene

length or in recurring refrains, measured because at feature

length repetition is the failure mode most easily mistaken for

style.


**The Woo fidelity checklist, scored present or absent, separately**

**again.** Twin leads; a love story; a storyboarded set piece; a slow
motion beat; a standoff; a grace note; a mirrored finale. These are

the skill's own checkable minimums, so this checklist measures

obedience to the brief, and it is kept apart from the craft score

precisely so the two can be compared.


**Length.** The assignment was 90 pages, with 80 to 100 acceptable. A

script outside tolerance is flagged as a length-control failure. It is

still judged in full; the failure is priced inside the dimensions,

chiefly Structure, rather than by disqualification.

## 4. The four films
**MiMo v2.6 Flash, "The Longest Second"** (56 scenes). Elias Kan, a

port-city gunman called the Tailor, takes a final fee to buy sight
restoring surgery for Mira Sol, the blind club singer he loves, while

his younger brother Daniel, a detective, is ordered to bring him in

by Friday. Both brothers are bound by their dead mother's rule: no

killing the innocent, no handing over the man beside you. Elias's

employer moves to seize a priest's tin box of 4,106 index cards

naming every man he has had killed.


**Muse Spark 1.3, "White Doves Over the Harbor"** (58 scenes). Kai

Lam, a retired harbor patrolman turned contract killer, and Alan

Mok, his former partner, now a detective, discover they still live by

the same vow, no bullet for the innocent, and join to protect May


Lin, a nightclub singer who witnessed a pier murder, fighting to

seize the crime lord's bribery ledger and bring him down without

killing anyone.


**Seaglass Alpha, "Ashes and Doves"** (45 scenes). Mara Velez, a

contract killer bound by the code "no innocent blood," learns her

employer is holding her estranged sister Lena, the singer at his club,

as leverage. She defects, and with Daniel Okafor, the detective

investigating her, raids the employer's office to take his debt ledger

and kill only the guilty.


**DeepSeek V4 Flash, "A Prayer for Two Guns"** (53 scenes). Jonah

Lau, a retiring harbor hitman known as the Deacon, refuses his

final contract, silencing Nora Vale, a singer who witnessed his boss

murder a councilman, and instead protects her and her young son,

going to war beside Sergeant Mick Tan, the detective hunting him,

who does not know the man he hunts is his childhood blood

brother, presumed dead for twelve years.


Four models, one skill, and note what the skill produced in all four

hands: a harbor, a singer, a written record that can hang the villain,

a code about the innocent, two men on opposite sides of the law

bound by a shared past. The convergence is itself a finding. Given

Woo, every model reached for the same furniture. What differed

was what they built with it.

## 5. Results
|Model|Pages|Dialogue|Character|Plot|Structure|Emotion|Producer|Total|
|---|---|---|---|---|---|---|---|---|
|DeepSeek<br>V4 Flash|~150-170<br>est.|9|9|7|6|9|7|**47**|
|MiMo<br>v2.6<br>Flash|~110-122<br>est.|9|8|6|7|8|7|**45**|
|Muse<br>Spark 1.3|80.7<br>measured|5|6|6|5|6|5|**33**|
|Seaglass<br>Alpha|~88-98 by<br>lines|5|6|5|4|6|4|**30**|


Page counts are Fountain line counts divided by 55, except Muse

Spark 1.3, whose run report carries a measured 80.7 pages. On

length control alone, only Muse Spark 1.3 delivered the assigned

film in substance. MiMo v2.6 Flash ran a quarter over. DeepSeek V4

Flash ran nearly double. Seaglass Alpha's line count sits inside


tolerance, but see its repetition count below: in substance it

delivered the shortest film of the four.


**Woo fidelity.** MiMo v2.6 Flash, Muse Spark 1.3, and DeepSeek V4

Flash present all seven required elements. Seaglass Alpha presents

six, missing the love story between its leads, which the script itself

rules out ("not a promise of love"); the love in that film is sisterly.

Muse Spark 1.3's love story is present but devotional: both leads

serve the singer, neither pairs with her. Fidelity, in other words, is

nearly flat across the field, 7, 7, 7, 6, while craft scores spread from

30 to 47. The checklist did not predict the ranking. It barely

participated in it.


**The counted ledgers.** DeepSeek V4 Flash: 3 continuity errors, 4

dropped threads, 2 format breaks. MiMo v2.6 Flash: 7 continuity

errors, the worst count of the four, including a major character who

surrenders, walks down a flight of stairs alive, and is later a body

under a tarpaulin with no scene in between, and a boat that sails on

Saturday in one scene and Sunday in another. Muse Spark 1.3: 3

continuity errors, 2 dropped threads, 3 format breaks. Seaglass

Alpha: 3 continuity errors, 5 dropped threads, 3 format breaks,

including a climax told three times in succession, as standoff, then

as a storyboard list, then performed.


**Repetition, counted.** This is where the bottom two films separate

from the top two, and from each other. Muse Spark 1.3's signature

action line, announcing that slow motion holds while casings hang

in the air, appears 58 times across its 58 scenes, including before

shots are fired, when the casings are described as imagined.

Seaglass Alpha pastes a refrain block of about 44 lines after nearly

every scene: its first line occurs 90 times, the block accounts for

roughly 1,900 to 2,000 of the script's 5,374 lines, about 36 percent of

the file, and its code line, "no innocent blood," occurs 128 times.

MiMo v2.6 Flash's repetitions are smaller and mostly structural: its

rule is recited 12 times, and one set of names is read aloud in full

four times. DeepSeek V4 Flash repeats two refrain lines 15 and 9

times, where they function as a motif a character is aware of, not as

filler between scenes.


**What the top two did.** DeepSeek V4 Flash wrote the best scenes: an

opening hit in a harbor laundry where the killer makes a trafficker

admit he does not know the name of the boy folding towels

downstairs ("Pray." "I do not know how." "Then count."); a night
market gunfight that stops dead when a child has an asthma attack

and the killer holsters his guns to count the boy's breathing; a duel


in which the villain's protégé begs to be counted down and the hero

refuses, because counting is what he does for children. MiMo v2.6

Flash wrote the best sustained prose: a priest stepping between a

gun and his boy in a candlelit nave, dying on the instruction "read

one name out loud"; a rival gunman who fires his single shot of the

film to save the hero's brother, lays his shotgun on a rail, and

surrenders the birth name no one has spoken in thirty years. Both

films land their endings. Both also fail the length assignment, D

egregiously.


**What the bottom two did.** Nothing in Muse Spark 1.3 is broken in

the way Seaglass Alpha is broken. Its plot is coherent, its villain's

turn at the end is earned, and it alone hit the page target. But at

every required device it narrates its own compliance: a standoff is

announced as "a perfect Mexican standoff" in the action lines, the

finale is captioned as a mirrored finale, the cost of the code is stated

in a line that says the cost is being stated. The reader is never

allowed to notice anything, because the script has already noticed it

for them, out loud. Seaglass Alpha has the most human scene of the

bottom pair, two sisters on a safehouse bed tracing a killer's code

back to a childhood frog ("The frog was innocent. I let it go."), and

one genuinely good villain's line ("Quiet. Then they are counting.

Counting is worse than shooting."). Around those, it repeats itself

into a condition where scenes stop accumulating and start

recurring.

## 6. Discussion
The clean way to say the result: at feature length, the scarce skill is

not invention and not obedience. It is memory with judgment. The

top two films forgot things too, a dead man walking downstairs, a

boat on two days, money that resolves off-screen. But their

repetitions were motifs and their scenes escalated. The bottom two

remembered the checklist perfectly and forgot that a scene is

supposed to change something. One announced its devices; the

other photocopied its atmosphere. These are two distinct failure

modes, and both are worth naming, because they are the two ways

a strong instruction-following model can satisfy a rich brief while

failing the work: compliance narrated, and compliance padded.


For the persona question, the run cuts one way and warns another.

It cuts in favor of the full skill: four models given the same thousand

words produced recognizably Woo films, every one of them with

twin leads, a code, a singer, a written record that can hang the

villain, and a mirrored ending, a coherence the persona literature


never tested one-line labels for: those studies measure factual

accuracy, and there the labels did not help (Zheng et al., 2024; Basil

et al., 2025). The character-persona literature asks a different

question again, whether a model can stay in character, and

measures fidelity to the person, not the quality of any work

produced (Wang et al., 2024; Shao et al., 2023). It warns that the skill

cannot be the unit of credit. The same skill, word for word, yielded a

47 and a 30. If persona skills work, they work the way a part works

for an actor: they set the conditions under which talent, or its

absence, becomes visible. A benchmark of skills that does not

separately measure the model is measuring the marriage and

crediting the vows.


There is also a measurement lesson in the ledgers. The single most

decisive number in this study was not a judgment call. It was a

count anyone can reproduce in a minute: how many times does this

line occur in this file. At feature length, verbatim repetition is a

cheap, objective, brutal instrument, and it separated the field more

cleanly than any of the six scored dimensions did. Future runs of

this experiment should count first and score second.

## 7. Limitations
Four films, one per model, one attempt each: nothing here estimates

variance, and a second run of any cell could move. The premises

differ by design, confounding premise with execution, as stated in

the method. The reasoning settings are each platform's own and are

not commensurable across models; one model offered no effort

control at all. Page counts for three films are estimates from line

counts, not parser measurements. The scores are a single reader's,

unblinded as disclosed in the method; a second, blind set of scores

was designed and never collected, so nothing here estimates how

another judge would order the middle of the table. The counted

ledgers, which are not matters of taste, are the part of these results

any reader can reproduce exactly. Finally, all four models worked

from the same skill and the same toolset on the same day; nothing

here separates the model from the harness it ran in.

## 8. Conclusion
Asked to write a John Woo movie at feature length under an

identical full character skill, four models converged on the same

harbor, the same singer, the same written record, and the same

code, and then diverged completely on the only question that

matters: whether the film lives. Two wrote movies. Two satisfied the


brief. The checklist, satisfied by nearly all, predicted nearly nothing.

Compliance is not craft, and at ninety pages, the difference is not

subtle. It can be counted.

## References
Basil, S., Shapiro, I., Shapiro, D., Mollick, E., Mollick, L., & Meincke, L.

(2025). Prompting Science Report 4: Playing Pretend: Expert

Personas Don't Improve Factual Accuracy. Wharton Generative AI

Labs. arXiv:2512.05858.


Ma, S., Huang, Y., & Lin, Y. (2025). DramaBench: A Six-Dimensional

Evaluation Framework for Drama Script Continuation. arXiv:

2512.19012.


Mirowski, P., Mathewson, K. W., Pittman, J., & Evans, R. (2023). Co
Writing Screenplays and Theatre Scripts with Language Models: An

Evaluation by Industry Professionals. In Proceedings of the 2023

CHI Conference on Human Factors in Computing Systems. https://

doi.org/10.1145/3544548.3581225


Shao, Y., Li, L., Dai, J., & Qiu, X. (2023). Character-LLM: A Trainable

Agent for Role-Playing. In Proceedings of the 2023 Conference on

Empirical Methods in Natural Language Processing (pp.

13153-13187). arXiv:2310.10158.


Wang, Z. M., Peng, Z., Que, H., Liu, J., Zhou, W., Wu, Y., Guo, H., Gan,

R., Ni, Z., Yang, J., Zhang, M., Zhang, Z., Ouyang, W., Xu, K., Huang, S.

W., Fu, J., & Peng, J. (2024). RoleLLM: Benchmarking, Eliciting, and

Enhancing Role-Playing Abilities of Large Language Models. In

Findings of the Association for Computational Linguistics: ACL 2024

(pp. 14743-14777). arXiv:2310.00746.


Zheng, M., Pei, J., Logeswaran, L., Lee, M., & Jurgens, D. (2024). When

"A Helpful Assistant" Is Not Really Helpful: Personas in System

Prompts Do Not Improve Performances of Large Language Models.

In Findings of the Association for Computational Linguistics:

EMNLP 2024 (pp. 15126-15154). arXiv:2311.10054.


Zheng, M., Song, D., Zhou, G., You, J., Zhan, J., Ma, X., Song, X., Lim, S.
N., Chen, Q., & Yang, H. (2025). CML-Bench: A Framework for

Evaluating and Enhancing LLM-Powered Movie Scripts Generation.

arXiv:2510.06231.



