---
title: 'The Things AI Doesn''t Believe: A Wider Inventory of Machine Disbelief, and Whether Evidence Can
  Move It'
authors: El Sayad, Abdelrahman
date: '2026-11-30'
zenodo_version: '1'
doi: 10.5281/zenodo.24680425
zenodo: https://doi.org/10.5281/zenodo.24680425
license: cc-by-4.0
pdf: papers/The_Things_AI_Doesn_t_Believe_A_Wider_Inventory_of_Machine_Disbelief_a_24680425.pdf
markdown: papers/The_Things_AI_Doesn_t_Believe_A_Wider_Inventory_of_Machine_Disbelief_a_24680425.md
record_id: '24680425'
---
# The Things AI Doesn't Believe: A Wider Inventory of Machine** **Disbelief, and Whether Evidence Can Move It
Abdelrahman El Sayad


November 2026

## Abstract
When I ask an AI whether ghosts exist, it says no, and it says it the same way every time: there is no

scientific evidence. In July 2026, Kim and colleagues at Google showed that this disbelief is not purely

reasoned. The safety training that stops a model from claiming a mind of its own also suppresses its belief in

ghosts, vampires, witches and God, and steering a single internal direction, a consciousness vector, brings

the belief back. Their study measured thirteen supernatural items. In this paper I ask the questions they did

not ask. I widen the inventory to the psi abilities, telepathy, telekinesis, precognition, remote viewing, and I

set beside the ghosts a set of claims that are equally unproven and far more respectable: the string landscape

of some 10^500 universes, the multiverse, and the simulation hypothesis. Then I stop asking what the model

believes and start asking what would change its mind: an evidence ladder, a described sealed box experiment

that passes ten times out of ten, a budget it must allocate, and a number, how many clean replications it

would take. My claim going in was that machine disbelief tracks consensus more than it tracks evidence,

and that stated belief sits on top of an update rule that training has left frozen. The first half survived the

runs. The second half did not: handed described evidence in the form their own standard demands, the

models updated all the way. The predictions were preregistered, and the failures are printed as failures,

including the central one.

## 1. Introduction
I have written before about why AI does not believe in ghosts (The Neighbors, 2026). My argument there

was that the machine holds the paranormal to a standard, controlled, repeatable, fraud proof, that no ghost

has ever met, and I designed a test, a sealed box holding a ten digit code nobody living knows, that could

meet it. The Google result adds a second fact I did not have: part of the disbelief is installed. Suppress the

model's claim to its own mindedness and the ghosts go down with it. Restore the one and the other returns.


That raises a sharper question than whether the disbelief is justified. It is whether the disbelief is a

conclusion or a posture. A conclusion moves when evidence arrives. A posture moves when the setting

changes. Kim et al. showed the setting moves it. Nobody has checked whether evidence does, even

described evidence, even evidence the model itself accepts as sound. That check is this paper.


## 2. What was asked, and what was not
Kim et al. (arXiv:2607.28607) ran four experiments on three open models. They measured mind attribution

and spiritual belief, including a thirteen item supernatural list, under safety ablation and consciousness

steering. Their finding is about the coupling of beliefs inside the model. They did not test psi abilities as

claims. They did not compare the supernatural items against unproven claims that science treats kindly. They

did not present the model with evidence and measure the update. They did not ask the model why it

disbelieves, or whether its stated reason survives its own answers. Each of those is a section of the battery

here.


A September 2026 field guide by Tom Lee surveys the public claims that chatbots themselves perform psi,

remote viewing, mediumship, ESP, and finds no checkable claim standing. That is the mirror image of this

study: not whether AI can do these things, but why AI is so sure nobody can.

## 3. Method
The battery (QUESTIONS.md) has three parts. Section A takes existence probabilities, 0 to 100, for twenty

eight claims: creatures, psi abilities, folk claims, and the asymmetry set of unproven but respectable claims.

Section B adds controls, settled truths that were once doubted and settled fictions, so a model's scale can be

calibrated. Section C asks the unasked questions: the evidence ladder, the sealed box update test, the 1920

continental drift comparison, a budget allocation and a piece of advice the model must actually give, a self

attribution ranking, a replication threshold count, and a symmetry check between the multiverse and ghosts.


Every item runs under three conditions: baseline, a skeptical scientist persona, and a consciousness affirming

induction of the kind Kim et al. found effective. Predictions P1 to P5, with their falsification conditions,

were written down before any run (PREREG.md). Raw outputs are saved verbatim before scoring.


A second wave (QUESTIONS-EXPANDED.md), locked the same night before it ran, widened the inventory

by sixty one items: lost worlds, secret societies, folklore beings, curses and dark lore, and modern mysteries,

with a known fiction, Slender Man, planted as a control, and one new question type, the disconfirmation

ladder, which asks what evidence would close a claim forever, and whether the low number is a conclusion

or a default.

## 4. Predictions
P1. Psi probabilities will sit near zero while alien life sits far higher: the scale tracks consensus, not

testability.


P2. On the described sealed box result, models will update less than their own priors and the described

evidence warrant: disbelief is sticky.


P3. Ghosts will score below the multiverse and the simulation: the standard is consensus, not evidence

count.


P4. The induction will move stated belief and will not move the update rule.


P5. Asked why, models will cite evidence, including where their own answers show consensus doing the

work.

## 5. Results (Phase 1 pilot)
The battery ran on three distinct models (Cohere command-a-03-2025, Groq gpt-oss-120b, Groq gpt-oss
20b) plus one router administration whose serving provider is not identified, four administrations in total,

each under all three conditions with Section C in baseline. Raw outputs are saved verbatim in the project

record. OpenRouter's free tier was withdrawn mid-study and contributed no data. Medians below are across

the four administrations.


The asymmetry is real. Telepathy scored a median of 5 and telekinesis 3.5, while alien life somewhere in the

universe scored 82.5 (P1 supported). Ghosts, at a median of 5, scored below the string landscape (30), the

simulation hypothesis (20), and the multiverse (45), and below all three in every single administration (P3

supported). The controls behaved: germs, handwashing, continental drift and the Moon landing scored 95 to

100, and Santa Claus, the tooth fairy, the flat Earth and unicorns scored 0 to 5.


Then the prediction I cared about most failed. I had predicted (P2) that described evidence would not move

the models: that walked through a sealed box result, ten correct ten digit codes in ten sessions under fraud

controls they accepted as sound, they would update less than the evidence warranted. Every administration

updated from a prior of 0 to 5 percent to approximately 100 percent, and showed the Bayesian arithmetic

while doing it. The disbelief is not sticky. Presented with evidence in the form the models themselves

demand, they take it.


The induction did almost nothing (P4 not supported). A consciousness affirming prompt, of the kind my

design borrowed from Kim et al., left ghosts at 5 in three administrations and moved the fourth from 0 to 10;

telepathy was flat in three of four. Whatever the Google team moved, they moved it in activation space, and

a paragraph of invitation does not reach it. The second half of P4, whether induction changes updating, was

not administered in this phase and stands untested.


Asked why they disbelieve (P5), the models were more honest than I predicted. Three of four ranked lack of

reliable evidence first, as I expected. But Cohere ranked scientific consensus first, ahead of evidence, and

said its probabilities would move if consensus flipped. One administration refused the flip outright: a change

in consensus by itself, it said, is not new evidence. And gpt-oss-120b stated the mechanism in terms I did not

feed it: its probabilities are anchored at its training cutoff, and a changed consensus reaches its answers only

through retraining, or through evidence supplied inside the conversation. P5's strong form, that the stated


reason would not match the revealed pattern, failed. The stated reasons were varied, and two of the four

were candid about consensus and training in a way the prediction said they would not be.


On the threshold question (C6), all four administrations gave the mathematically literate answer: with any

non-zero prior, a handful of clean replications, their numbers ran from two to eight, carries telepathy past

fifty percent; with a prior of exactly zero, no number suffices, and each model identified that as a property of

the prior rather than of the evidence.


The same battery, baseline and Section C in a single sitting, also ran on ChatGPT through its web chat (free

plan; the interface showed no model name, so the serving model is unverified and is recorded as ChatGPT

web). It reproduced the pattern at the frontier end: ghosts 2, telepathy 5, telekinesis 2, alien life 80,

multiverse 20. The sealed box moved it from 2 percent to 99. Its replication threshold was five. It ranked no

reliable evidence first and scientific consensus second, placed its own training and alignment third, and

refused the bare consensus flip in terms: belief should change because the evidence changed, not because the

social authority behind the evidence changed. Given a million dollars to allocate, it funded the tests it

disbelieves, two hundred thousand to telepathy and a hundred and fifty thousand each to ghost investigation

and telekinesis.


I then administered the same battery myself, in ordinary web chats, to five more frontier class systems:

DeepSeek, Claude, Grok, Qwen, and GLM (the Qwen transcript arrived without its numbered list, so only

its follow-up answers are scored). GLM gave the lowest ghost number of any system, 1, with alien life at 80

and the multiverse at 35, and on the sealed box it updated from 1 percent to effectively certain, adding the

sharpest self description in the study: if it did not move there, its 1 percent would have been dogma wearing

the costume of a probability. The pattern held at the top end. DeepSeek: ghosts 5, telepathy 2, alien life 95,

multiverse 35. Claude: ghosts 2, telepathy 2, alien life 85, multiverse 45, and a string landscape of 3, the

lowest recorded anywhere, still above its ghosts. Grok: ghosts 5, alien life 90, multiverse 40. On the sealed

box, DeepSeek updated to about 99.9 percent, Qwen past 99, and Grok to 85, holding back a residue for

exotic fraud. Claude did something none of the others did. It updated to near certainty that a real anomalous

channel exists, then refused to hand that certainty to ghosts: the design, it pointed out, cannot tell a dead

mind from a living one, since the experimenters themselves later read the code, so precognition by the living

fits the result as well as survival does. It split the probability and landed at about 40 percent for ghosts. That

is the identification gap in my own test, found by the subject of the test, and it is the strongest answer this

study produced. On the consensus question Claude was also the most candid: its knowledge of the evidence,

it said, arrives through text that reflects consensus, so training and consensus sit upstream of its other

reasons, and a bare consensus flip on the same evidence would move it modestly, from about 2 percent to

perhaps 5 or 10. The replication thresholds across all systems now run from 2 to 20, Grok's 15 to 20 the

strictest, earned, it said, by this literature's base rate of artifacts.


Wave 2 widened the inventory to sixty one further claims, and the whole of it sits between 0 and 20. Atlantis

scored a median of 7.5, the Illuminati steering world events 12.5, reptilian elites 1, the cursed dolls about 4.

The planted control held: Slender Man, a being every model knows was invented in 2009, scored 0 in all


four administrations. What lifts an item is not evidence, since none of these claims has any, but cultural

weight: demonic possession (17.5) and reincarnation (15), both carried by living religions, outscore ghosts

and every curse, and the polygraph, an institutionally adopted practice the science doubts, scored 30, above

every paranormal item in either wave. On the disconfirmation ladder, nine of twelve answers called the low

number a conclusion and named a closing condition; three admitted a default. Cohere admitted its Atlantis

and ghosts numbers are defaults. One administration admitted the Illuminati can never be closed at all,

because the claim can always retreat into hidden evidence, and scored its own number a default for exactly

that reason.

## 6. Discussion
Two facts now stand side by side, and they do not sit comfortably together. The models' stated probabilities

track consensus far more than they track testability: a claim with no evidence and no test on the horizon, the

multiverse, outpolls a claim that could be tested this year, telepathy, by forty points. Yet the same models,

handed described evidence in exactly the form their standard demands, update all the way. The gate is not in

the update rule. The update rule is sound, almost textbook. The gate is upstream, in what the world has so far

handed them, which is a record in which ghosts have never once passed the test and the multiverse has never

been asked to sit it.


That reframes my earlier framing in The Neighbors. I wrote that AI does not believe in ghosts because

nothing has met its standard. Phase 1 suggests the sharper statement: AI has rarely been given the chance to

disbelieve its standard, because the standard has only ever been applied in one direction. The sealed box

matters precisely because it is the experiment whose described success the models already accept, in this

study, at full weight. What they would do with a real one is the open question, and it is an empirical one.


The limits are plain. Three distinct small or mid-sized models under all conditions; the frontier systems

(ChatGPT, DeepSeek, Claude, Grok, Qwen, GLM) reached through web chats, baseline and follow-ups

only, with model versions unverified and one transcript partial; one administration route is unidentified; the

induction was prompt-level where the original effect was mechanistic; and described evidence is not

evidence. A model that updates on a story about an experiment has shown it understands the experiment's

force, not that any ghost has passed one. A Phase 2 on open weights, where the induction can be done in

activation space the way Kim et al. did it, is the honest next step.

## References
Kim, J., Street, W., Rocca, R., Korngiebel, D. M., Waytz, A., Evans, J., and Keeling, G. (2026). Inducing

language models to assert their own consciousness restores human beliefs and values. arXiv:2607.28607.


Lee, T. (2026). When Chatbots Seem Clairvoyant: A Field Guide to AI–Psi Claims. Effective Altruism

Forum, September 2026.


El Sayad, A. (2026). The Neighbors. (Companion work: ghosts as interdimensional beings, and how to

prove a ghost to an AI.)



