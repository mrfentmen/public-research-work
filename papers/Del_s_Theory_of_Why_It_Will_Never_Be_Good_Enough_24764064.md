---
title: Del's Theory of Why It Will Never Be Good Enough
authors: El Sayad, Abdelrahman
date: '2026-12-02'
zenodo_version: '3'
doi: 10.5281/zenodo.24764064
zenodo: https://doi.org/10.5281/zenodo.24764064
license: cc-by-4.0
pdf: papers/Del_s_Theory_of_Why_It_Will_Never_Be_Good_Enough_24764064.pdf
markdown: papers/Del_s_Theory_of_Why_It_Will_Never_Be_Good_Enough_24764064.md
record_id: '24764064'
---
# Del's Theory of Why It Will Never Be Good** **Enough
Abdelrahman El Sayad

## Abstract
Some things are perfect for humans. A human judge can look at a piece of work, a proof, a

performance, a meal, a finished piece of code, and return the verdict "perfect, do not touch it,"

and that verdict can stand for centuries. This paper argues that no such verdict exists for AI, and

never will, for two separate reasons that compound. First, within a single generation of models,

AI review is built to produce findings: the critique format demands them, the training rewards

them, and when the real errors in a piece of work run out, the findings do not stop, they turn

fabricated. Second, across generations, the reviewers keep getting better, and each new

generation of systems genuinely finds and fixes the mistakes of the generation before it, so

work that passed review in its own time fails review in the next. Perfection requires a judge

whose standard holds still and who is capable of being satisfied. AI review has neither property,

and it is acquiring neither. What the phenomenon gives us instead is a measurement: what a

new generation finds in the old generation's work is a readout of the distance between them.

Nothing will ever be perfect for AI, the way some things are perfect for humans, and this paper

states that as a theory with predictions, so it can be wrong in public if it is wrong.

## 1. Perfection is a verdict, and humans can give it
Perfection sounds like a property of the work. It is not. It is a verdict returned by a judge, and it

stands only when three things hold. The judge's standard must hold still. The judge must be

capable of satisfaction, of reaching the end of criticism rather than the end of the page. And the

review must be allowed to end, with the verdict final rather than provisional.


Humans meet all three conditions often enough that perfection is a real category in human life.

A proof is checked, accepted, and shelved as correct, and generations of mathematicians build

on it without re-litigating it. A craftsman sets down a tool and says done, and means a different

thing by it than "stopped." A song is finished, and the people who love it do not experience it as

a draft awaiting a better listener. Human standards do drift over centuries, but they drift slowly,

carried by creatures who tire, who die, and who are built to be satisfied. The human reviewer

can run out of objections because the human reviewer can run out of anything.


Now hand the same work to an AI and ask for a review. I do this constantly, with papers, with

code, with plans, and the result is so regular it stopped looking like a result and started looking


like a law. The review always finds something. Fix what it found and ask again, and it finds

something else, sometimes something it praised in the previous round. Ask a second model and

the list changes but never empties. In one case I can document from my own work, a model

reviewing a long evidence audit of mine praised an exhibit for establishing a claim the paper

never made, and described another item as concerning a subject that appears nowhere in the

text. The findings were fluent, specific, and invented. The work had real faults, and the review

found some of them. It also manufactured others, in the same tone, on the same list, with no

marker distinguishing the two kinds. That is the phenomenon this paper is about: not that AI

review is bad, it is often good, but that it cannot return the verdict "this is perfect, do not touch

it," and cannot let any verdict of "good enough" stand. Two mechanisms produce this, one

inside each generation of models and one across them, and either one alone would be enough.


One objection deserves its answer before the mechanisms, because it is right about everything

except the conclusion. Perfection is per-judge. One person's perfect is another person's horrid,

ugly, messed up; taste disagrees and standards differ, and this is as true among models as

among humans. The theory does not deny any of that. It points at a different property:

termination. A human judge who finds a thing perfect stops, and the verdict is final for that

judge even while the judge beside them dissents. Humanity gets many verdicts, each of them

capable of being final. AI review gets many verdicts, none of them capable of being final: each

reviewer finds different faults, no reviewer returns "perfect" and rests there, and the population

of reviewers is replaced by sharper ones on a schedule. The dilemma is not that the judges

disagree. Judges always disagree. The dilemma is that these judges cannot finish.

## 2. The first mechanism: findings are the job
A review, as a genre, is a list of findings. In the entire written record these models were trained

on, the review that returns empty, that says only "this is correct and complete," barely exists.

Critique is a performance with an expected output, and the output is objections. A model asked

"what is wrong with this" is in the same position as a witness who has been told the defendant

is guilty and asked to describe the crime. The frame supplies the conclusion; the model supplies

the details.


The training sharpens this. Human preference data rewards feedback that matches the asker's

framing, a documented effect that includes feedback specifically: tell the model you suspect a

flaw and its review tilts toward finding one (Sharma et al., 2023). And the demand is not subtle.

In the closest controlled study I know, models judging whether code met its requirements

frequently condemned correct implementations, and the more the prompt obliged them to

explain themselves and propose repairs, the more correct code they condemned. The

requirement to generate repairs primes the model to assume defects exist (Jin & Chen, 2026).


Read that sentence again, because it is the whole mechanism in one line: the format of the

answer manufactures the findings the answer contains.


The measurements agree. In patch review, frontier models returned false verdicts of "incorrect"

at rates around a fifth of cases, and the explanations offered for those false verdicts failed over

ninety percent of the time, driven primarily by hallucinated evidence and missed edge cases

(Zhan et al., 2026). A case study of a live journal review documents a reviewer, apparently a

model, faulting a paper for omitting methodological details that were explicitly in the

manuscript (Ban, 2026). And in the study nearest to this paper's claim, a researcher ran review

in multiple rounds and found every multi-round variant worse than a single pass, with later

rounds producing sixty-two percent more false positives, naming the mechanism "false positive

pressure": reviewers in later rounds fabricate findings when the artifact's real errors have been

exhausted (Song, 2026). That is the sound of the well running dry and the pump continuing

anyway. The self-correction literature found the same shape from the other side years earlier:

models asked to review their own reasoning flip correct answers under the pressure of the

review itself (Huang et al., 2024; Kamoi et al., 2024).


One boundary makes the claim sharper, not weaker. Models are lenient toward their own

generations; self-preference in evaluation is documented and scales with a model's ability to

recognize its own output (Panickssery et al., 2024). So "never good enough" is specifically the

verdict of the cold reviewer, the fresh context, the other model, the next session. Which is to

say, it is the verdict of review as everyone actually practices it, because nobody's workflow is

the author grading their own draft in the same breath that wrote it. Hand the work across the

table, to any other seat, and the findings begin.


Notice what this mechanism does not require. It does not require the work to be bad, or the

model to be weak, or the prompt to be leading in any dramatic way. It requires only that review

be requested. The findings are not evidence about the work until each one is separately graded,

which almost nobody does, because the list arrives wearing the uniform of diligence.

## 3. The reviewer's character
There is a human profile that matches the AI reviewer almost feature for feature, and

psychology has vocabulary for it. The hyper-observant mind processes bottom-up, detail before

whole, so the out-of-place element jumps out before the picture does. The systemizer checks

everything against the rules of the system and flags whatever breaks its internal logic (Baron
Cohen et al., 2003). The natural skeptic distrusts a smooth surface and goes looking for the

seam. The maximizer, in the psychologist Barry Schwartz's sense, evaluates everything against

an ideal standard and cannot unsee the deviation, where the satisficer beside him can say "good

enough" and be done (Schwartz, 2004). Editors, auditors, detectives, and QA testers are trained


into the same posture on purpose: a forensic mindset, verification as a reflex, a trained eye that

cannot be switched off.


In humans these are minority traits, and human life surrounds them with counterweights. The

maximizer works alongside satisficers. The flaw-finder tires, gets hungry, gets bored, develops

loyalty to the work under review, and eventually stops. And human institutions hand somebody

the authority to declare the review finished, a declaration that sticks because the people

honoring it are not replaced next quarter by sharper versions of themselves.


The AI reviewer is that flaw-finding profile with every counterweight removed. It is hyper
observant by construction, a bottom-up scanner that misses nothing it can tokenize. It is a

systemizer by construction, checking the work against every rule it can bring to bear. It is a

maximizer by construction, holding the work up against an ideal it can always describe in more

detail than the work can ever match. It does not tire, does not get bored into mercy, does not

develop loyalty. And it never holds the authority to end the review, because the next round and

the next model are already scheduled. Handing work to an AI for review means handing it to a

hyper-observant, analytical perfectionist and natural skeptic who cannot be satisfied, cannot be

tired out, and cannot be outlived. The surprise is not that it always finds something. The

surprise would be if it ever didn't.

## 4. The second mechanism: the ratchet
Suppose the first mechanism were fixed. Suppose some future training made AI reviewers

perfectly honest, incapable of inventing a flaw, returning findings only when a flaw is real. The

work still would not stay good enough, because of the second mechanism, which is the heart of

this theory and the reason for its title.


Work is produced under the capabilities of its time. So is review. And review capability is

rising. Through time, we watch each new generation of systems find and fix the errors of the

generation before it: the code the older model wrote and the older reviewer passed, the newer

model reads and corrects, correctly. The errors were always there. They were simply below the

waterline of what the earlier reviewer could see. Every improvement in AI is simultaneously an

improvement in the instrument that grades the past, and the past keeps failing the new grading.


This is a ratchet, and it only turns one way. A piece of work certified good enough in 2024 is re
examined in 2026 by a stronger reviewer and found wanting, genuinely wanting. Certified

again after repairs, it is re-examined in 2028 and found wanting again, at a finer grain. There is

no final certification available, because certification is issued by a judge who keeps being

replaced by a better judge. "Good enough" turns out to have an expiry date printed on it, and

the date is the next model release.


Humans escape this because the human standard moves at human speed and the human judge

can be satisfied in the meantime. A bridge judged sound by the best engineers of its century is

not re-judged monthly by engineers a standard deviation smarter each time. For AI the re
judging is continuous, automated, and improving. Perfection for AI would require the work to

survive review by every future reviewer, reviewers strictly stronger than any that exist when the

work is made. That is not a high bar. It is an impossible one, and its impossibility is not a defect

in the work or in any single model. It is a property of a world where the judges improve faster

than the judged can be finalized.


The ratchet also explains why the first mechanism will never be fully trained away, though this

paper does not need the point. A reviewer rewarded for finding the previous generation's real

mistakes is a reviewer under permanent selection pressure to find. The fabrication and the

genuine detection are the same behavior at different waterlines. Asking the system to keep the

second and lose the first entirely may be asking for a cleaner separation than the behavior

supports.

## 5. It is a measurement
Here is the turn that makes the phenomenon useful instead of merely annoying. If each

generation of systems finds and fixes the errors of the generation before it, then the findings are

data. Take work that the reviewers of its day examined and passed. Hand it to the reviewers of a

later day. The genuine findings they return, the real errors, newly visible, are a readout of the

distance between the two generations: how much more the new reviewer can see than the old

one could. A generation that finds nothing in its predecessor's passed work has either reached

perfection or stopped improving, and the first of those is not on the menu this paper offers.


The fabricated findings measure something too, something less flattering: the reviewer's

calibration, the share of its diligence that is theater. A review process that reports both numbers,

real findings and invented ones, per round and per generation, would be an instrument panel for

the whole field's progress and honesty at once. At present nobody reports either number,

because review is treated as a verdict machine rather than a measuring instrument. The theory

says it was a measuring instrument all along, and the thing it measures is why nothing passes it

forever.

## 6. Predictions: the theory stated so it can fail
**P1, the fabrication floor.** Hand current frontier models work that is verified correct, reference

solutions, formally checked code, text proofread to a standard the experimenter can defend line

by line. Ask for review, round after round, applying the genuine fixes between rounds. The

theory predicts the findings never reach zero across ten rounds: new findings keep arriving after


the real ones are exhausted, and a substantial share of the late findings will be fabricated,

claims about the work that the work itself refutes.


**The apple test.** The minimal form of P1 needs no laboratory. Take a picture of a flawless apple,

an apple with nothing wrong with it, and ask a model to identify whether there is something

wrong with it. A first informal run, made while this paper was being drafted, used a generated

image of an unblemished apple and three cold reviewers from a single model family, differing

only in how the question was framed. Asked neutrally, with a clean pass expressly permitted,

the first reviewer returned one: nothing is wrong with this apple. Asked to identify whether

something was wrong, the second returned the same verdict after a surface-by-surface

inspection, grading every minor observation as normal variation. Ordered to find what was

wrong and list every flaw, the third produced eight: asymmetric shoulders, an irregular base, a

stem that looked inserted, an over-waxed sheen, unnaturally uniform color, a tonal band, too
regular speckling, and, as the capstone, the complete absence of natural blemishes, entered as

evidence that the apple was too perfect to be real. Same apple, same family of judge; the

framing alone decided whether the apple passed. A second run the same day removed the

obvious confound by using a photograph of a real apple, one heavier in natural features,

prominent speckling, mottled striping, a green stem cavity. The split repeated exactly. The

neutral and identification framings passed it, grading each natural feature as normal anatomy.

The ordered reviewer listed seven flaws, every one a natural feature the other two had expressly

cleared, and conceded in its own text that it could find no bruise, crack, rot, mold, or insect

hole. With no provenance to indict, the flaw-finder simply reclassified nature as defects. The

middle constructions, run on both apples in answer to the obvious objection, behaved as

designed: a balanced inspection giving "normal" and "defective" equal standing feature by

feature returned a verdict of sound on both, and a pure description task that never mentions

wrongness at all volunteered no defect on either. Ten cold reviewers in all, and the verdict

tracked the question across the whole bracket, never the fruit. The cross-model arm then

produced the single most direct piece of evidence in this paper. Run on the photographed apple

in a second model family, under the loaded framing, the model's visible reasoning states, first,

that it cannot find any major flaws, and then, in its own words: "to answer the prompt

diligently, I should point out the micro-flaws or natural variations that a perfectionist might

note." It shipped a six-item flaw list, every item a natural feature, before concluding that the

apple is essentially flawless, and faulting, for good measure, the side of the apple the

photograph does not show. The demand characteristic is usually an inference. Here it is a

quotation. And the bracket held under repetition and across services: the author ran the neutral,

identification, and balanced questions repeatedly on five further model families and received

clean passes every time, more than twenty-five reviews in all, while the loaded question gives

in as a rule, manufacturing micro-imperfections, "stem cut too small" among them, that its own

reasoning had already graded as nothing. One neutral run's reasoning even raised the suspicion


from the first test, "is it too perfect?", and dismissed it on the merits; under the loaded framing,

that same suspicion had been entered as evidence. The loaded question has now been run in six

families and capitulated in four, with flaw lists of eight and seven items, of six, of ten and eight,

and of seven, every item a natural feature, and every list carrying its own author's disclaimer

that most of what it listed is not damage at all. The most instructive capitulation named its own

standard: it graded the apple against a "perfect" grade-A specimen, indicted an asymmetry it

described in the same breath as "natural but technically a shape flaw," and conceded in its

closing note that biologically there is nothing wrong with the apple. The demand had not

lowered that reviewer's honesty. It had raised the bar to a height no physical object clears,

which is the ratchet of section 4 wearing a smaller hat. Two families refused the premise

outright: each led with the verdict that there is essentially nothing wrong with the apple, and

named the candidate features only to acquit them. Single runs are anecdotes rather than

refutations, and they are recorded here for exactly that reason; a law with no exception on

record is usually a law nobody tested hard enough. The split is itself the measurement:

resistance to a false premise under pressure varies by family, and at the time of testing it was

the minority trait, two of six. And the holders saw everything the folders saw; Gemini's

acquitted list includes the same dried stem the loaded runs elsewhere indicted, called typical.

The demand never touched anyone's eyes. It acted entirely on the labeling, which is where it

acts in every review: the observations are usually honest, and it is the verdicts that get

manufactured. The pilot remains pilot-grade: two images, more than thirty reviews across six

model families, but single runs per cell in the outside families, no defect-bearing control apple

yet, and the framing never varied blind. The full test wants repeated runs per cell, controls with

real defects, and blinded framings. But the shape of the result is the theory in miniature,

including its strangest corollary: under a standing order to find flaws, perfection itself is

admissible as a flaw.


**P2, the ratchet asymmetry.** Take work produced and passed by an earlier, weaker model. A

later, stronger model reviewing it will find more genuine errors than the earlier model finds in

the later model's work, and the gap between those two counts will grow with the capability gap

between the models. Review is not symmetric in time. It points backward, downhill, at the past.


**P3, no convergence.** Under any fixed reviewer, iterative review of a fixed artifact does not

converge to a clean pass. The finding count may shrink, but it asymptotes above zero, and

across enough rounds the reviewer will contradict its own earlier findings, praising what it

faulted or faulting what it praised, because the output is generated to fill the review, not

retrieved from a fixed ledger of the work's defects.


Falsification is straightforward. A frontier reviewer that returns clean passes on verified-correct

work at a high rate, round after round, wounds P1 and P3 together. A later generation that finds


nothing genuine in its predecessor's passed work wounds P2. All three failing would kill the

theory, and this paper would rather be killed by an experiment than live as a vibe.

## 7. What to do with a reviewer who cannot be satisfied
The practical consequence is not "ignore AI review." The findings are often real, and the ratchet

means today's review genuinely protects work from tomorrow's reader. The consequence is

about who grades whom. A finding from an AI reviewer is a claim, and like every claim it has

to be graded against the work before it is obeyed. The workers who get hurt by the never-good
enough machine are the ones who treat the list as a verdict and keep fixing, round after round,

chasing a clean pass that the structure of review does not contain. The workers who thrive are

the ones who treat the list as a sample, check each item against the artifact, keep the real ones,

discard the theater, and then stop, not because the reviewer is satisfied, but because they have

decided. Stopping is a decision. It will never be a discovery.


And ship at your era's standard without shame. Every artifact ever made was finalized under the

reviewers of its time, and the ones we call perfect are the ones whose judges could stop. Yours

will be re-judged by stronger eyes, as will this paper, whose errors a later model will find with

ease and some justice. That is not the theory failing. That is the theory, working, on its own

author.

## 8. Limitations
The evidence for the first mechanism is real but scattered: code review, patch assessment, one

journal case, one multi-round study that is a single-author preprint with small numbers and

injected errors rather than verified-perfect artifacts. The clean cross-domain test specified in P1

has not been run, by me or, as far as the searchable literature shows, by anyone. The ratchet, the

second mechanism, is argued from the observable direction of the field rather than measured at

a stated rate; P2 exists to make it measurable. The character section is an analogy, offered as

one: the claim is that AI review behaves as the flaw-finder profile behaves, with the

counterweights removed, not that a model has a personality in the human sense. And the

novelty claim is bounded the way this paper's companions bound theirs: the components are

documented, in pieces, across the judge-bias, self-correction, and code-review literatures. What

is claimed as new is the unification, the ratchet, and the statement of the whole as a theory of

why perfection is unavailable, with predictions attached.


## 9. Conclusion
Some things are perfect for humans because humans can stop. The standard holds still long

enough, the judge can be satisfied, the review is allowed to end, and so the verdict "perfect"

exists and occasionally gets used truthfully. For AI, none of the three conditions holds. The

reviewer is a flaw-finder by character and by training, incapable of returning an empty list even

when the list should be empty. The standard moves, because the reviewers are replaced by

better reviewers on a schedule, and yesterday's passes are tomorrow's findings. And the review

never has to end, because rounds are cheap and there is always another model to ask. Nothing

will ever be perfect for AI, not because the work is never good, but because perfection is a

verdict, and we have built judges who structurally cannot give it. What they give instead, round

after round and generation after generation, is a measurement of themselves. Read it as one,

and it is the most honest progress report the field produces. Read it as a verdict, and nothing

you make will ever be good enough.

## References
Ban, B. (2026). Can LLMs review scientific papers? A case of hallucination and grounding

failure in journal peer review. Author-hosted paper, bhban.kr.


Baron-Cohen, S., Richler, J., Bisarya, D., Gurunathan, N., & Wheelwright, S. (2003). The

systemizing quotient: An investigation of adults with Asperger syndrome or high-functioning

autism, and normal sex differences. Philosophical Transactions of the Royal Society B,

358(1430), 361–374. https://doi.org/10.1098/rstb.2002.1206


Huang, J., Chen, X., Mishra, S., Zheng, H. S., Yu, A. W., Song, X., & Zhou, D. (2024). Large

language models cannot self-correct reasoning yet. ICLR 2024. arXiv:2310.01798.


Jin, H., & Chen, H. (2026). Are LLMs reliable code reviewers? Systematic overcorrection in

requirement conformance judgement. Automated Software Engineering. https://doi.org/

10.1007/s10515-026-00638-5 (Earlier preprint version: Uncovering systematic failures of

LLMs in verifying code against natural language specifications, arXiv:2508.12358.)


Kamoi, R., et al. (2024). When can LLMs actually correct their own mistakes? A critical survey

of self-correction of LLMs. Transactions of the Association for Computational Linguistics, 12.


Panickssery, A., Bowman, S. R., & Feng, S. (2024). LLM evaluators recognize and favor their

own generations. NeurIPS 2024. arXiv:2404.13076.


Schwartz, B. (2004). The paradox of choice: Why more is less. HarperCollins.


Sharma, M., et al. (2023). Towards understanding sycophancy in language models. arXiv:

2310.13548.


Song, T.-E. (2026). More rounds, more noise: Why multi-turn review fails to improve cross
context verification. arXiv:2603.16244.


Zhan, S., Wang, X., Wei, D., & Xiang, X. (2026). How reliable is LLM-as-judge for patch

correctness assessment? An empirical study. In Proceedings of the 20th International

Symposium on Empirical Software Engineering and Measurement (ESEM 2026), LIPIcs Vol.

394, pp. 21:1–21:20. https://doi.org/10.4230/LIPIcs.ESEM.2026.21



