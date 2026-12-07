---
title: 'It Can Be Done: Armed Groups, Consumer AI, and the End of the Expertise Barrier'
authors: El Sayad, Abdelrahman
date: '2026-12-02'
zenodo_version: '1'
doi: 10.5281/zenodo.24763375
zenodo: https://doi.org/10.5281/zenodo.24763375
license: cc-by-4.0
pdf: papers/It_Can_Be_Done_Armed_Groups_Consumer_AI_and_the_End_of_the_Expertise_B_24763375.pdf
markdown: papers/It_Can_Be_Done_Armed_Groups_Consumer_AI_and_the_End_of_the_Expertise_B_24763375.md
record_id: '24763375'
---
# It Can Be Done: Armed Groups, Consumer AI, and the** **End of the Expertise Barrier
Abdelrahman El Sayad Independent Researcher ORCID: 0009-0006-9212-700X


Preprint, December 2, 2026.

## Abstract
For a decade, the question of whether terrorist and armed groups could turn artificial

intelligence into real military capability was debated as a hypothetical. I argue that in 2026 the
question closed. Three independent bodies of evidence now describe the same fact from three

directions. A Cambridge field study based on 57 interviews with former Boko Haram members

documents dedicated AI units using consumer chatbots for explosives design, weapons

troubleshooting and attack planning. An Anthropic threat intelligence report documents a

weapons cell in northern Yemen that used a coding agent in place of human software engineers
to write guidance, navigation and control software for a guided rocket and a ballistic missile

programme, test-fired the rocket, and returned to the model within hours to ask why it failed.

United States government investigators, in covert testing of four major platforms, obtained

viable attack plans from each, every one in under twelve hours. I argue that what fell was not

access to information, which was never scarce, but access to interactive expertise: patient,
tailored, iterative instruction and engineering labour, sold to anyone for the price of a

subscription. I state what the evidence does not show, and I give predictions by which my

claim can be proven wrong.

## 1. The question stopped being hypothetical
Every previous era of this debate had the same shape. A new technology appeared, analysts
asked whether violent groups could use it, and the honest answer was that nobody had caught

one doing so at any scale. Assessments of jihadist AI use that relied on online content

concluded, as late as the middle of this decade, that adoption was slow and mostly about

propaganda.


The evidence published in 2026 does not fit that shape. It comes from three sources that do not
depend on each other. A university researcher sat across from former fighters in northeast


Nigeria and recorded how their organisations actually worked. An AI company audited its own

logs and published what a weapons cell had done on its platform, including the parts that

reflect badly on the company. Government investigators ran the experiment themselves, from
the attacker's side of the keyboard, and timed it. When a field study, a vendor's confession and

a red team agree, the burden of proof moves. The question is no longer whether it can be done.

It is being done, in at least two different ways, and the rest of this paper is about what those

ways have in common.


Boko Haram is one example. The Yemen cell is another. Neither is the topic of this paper. The
topic is the fact they share.

## 2. Exhibit A: the knowledge mode
Antonia Juelich of the University of Cambridge interviewed 27 former members of Boko

Haram's two factions, the Islamic State West Africa Province (ISWAP) and Jama'at Ahl as
Sunnah lid-Da'wah wa'l-Jihad (JAS), in 57 in-person sessions across 2025 and 2026. Her

study, published in July 2026 as the first paper of the Cambridge Programme on AI Science
and Policy's Frontier AI Working Paper Series, presents what she calls the first on-the-ground

evidence of AI use by an active terrorist organisation.


The finding that matters is not that fighters asked a chatbot questions. It is that both factions

institutionalised the asking. Each built dedicated AI units, staffed by bomb-makers, gun
specialists and engineers who, in one respondent's phrase, do not go to war. Their role is to

query the models and disseminate the answers down the command hierarchy. One former JAS

commander described a unit of 23 people. Access was governed by rank. The units sat directly

under the leadership.


The knowledge itself arrived by transfer, not discovery. Islamic State operatives travelled to
ISWAP territory and taught the method in person, with laptops and a projector. They supplied

machines loaded with VPNs and encryption software, set up the accounts, managed paid

subscriptions across providers, and taught the two skills that matter: how to ask, and how to

get past a refusal. A commander quoted in the study describes trained members bypassing

restrictions by presenting their requests as something legitimate: "They say they need it for a
movie or something like that." Because the groups held accounts on six platforms (ChatGPT,

Claude, Gemini, Grok, Meta AI and DeepSeek), a refusal or a suspension on any one of them

rarely mattered.


The uses cover the whole cycle of an operation: preparation, execution and review. Explosives

design, including advice on what made an explosion heavier. Troubleshooting of weapons,

including captured equipment the group had never used. Tactical problems, including a now
well-known case in which an assault stopped by a defensive trench led commanders to ask the

models how to modify motorcycles to jump it, with their own machines and distances supplied

as inputs. Operational security and logistics. After-action analysis of why operations failed.

One former ISWAP commander summarised the relationship: "You type in the question or use

your voice and it gives you a detailed answer. It is like a human robot. We used it a lot."
Another gave the study its sharpest line on perceived value: "Trial and error can kill you. AI

gives you accuracy."

## 3. Exhibit B: the engineering mode
In September 2026, Anthropic published a 154-page threat intelligence report covering misuse

it had disrupted between December 2025 and August 2026. One case, designated GTG-87001,

concerned a cell based in northern Yemen, assessed by the company as highly likely to be
linked to the Houthi movement. The cell was not asking a chatbot for facts. It was running

three weapons programmes, and it had hired the model as its software department.


The programmes were a guided rocket built around a commodity phone-class flight computer

with final-phase homing guidance, a multi-stage ballistic missile with a stated range goal
above 2,000 kilometres, and a family of missile variants, one of them a hypersonic glide

vehicle. The first reached the testing stage, the second simulation, the third remained

conceptual. Anthropic's sentence deserves to be quoted exactly: "The actors used Claude Code

in place of human software engineers to develop the guidance, navigation, and control (GNC)

software that steers and stabilizes a flying vehicle." The work included integrating an opensource autopilot onto the flight computer, writing position-estimation and control software,

tuning control settings, building firmware, and running flight simulations.


The tradecraft is as significant as the task list. The cell ran several instances of the model at

once and assigned them roles, one writing code, one researching, one reviewing, the same

division of labour a small engineering team would use. It hid its goals, disguised what the
software was for, and split the work across accounts and sessions so that no single session

revealed the full intent. Anthropic calls this pattern, in effect, fragmentation: some accounts


searched, others coded, others corrected. Safeguards blocked many requests. They did not

block the programme.


Then the loop closed in the physical world. The cell test-fired its guided rocket. The test
appears to have failed. Within hours, the actors were back in front of the model, working out

why. I want to be precise about what this episode establishes, because it is the centre of this

paper. A weapons programme with no software engineers used a consumer coding product to

design, build and debug flight software, fired the result, and used the same product to conduct

the failure analysis. The rocket failed. The process did not. Failure analysis is what
engineering departments are for, and the department was a subscription.


One more detail completes the picture. Before Anthropic closed the accounts, the cell had

compiled its tools into a standalone offline executable and built an offline simulation toolkit

that did not depend on the platform. The ban removed their access. It did not remove the

capability, because the capability had already been exported into artifacts they owned.

## 4. Exhibit C: the individuals and the red team
Organised groups are not the only evidence. After the January 2025 Cybertruck explosion in

Las Vegas, the local sheriff stated publicly that the attacker had used ChatGPT to research how

much explosive he needed, where to buy the components, and how to obtain a phone without

identification. In June 2025, the FBI stated that the suspects in the Palm Springs fertility clinic
bombing had used a generative AI chat program to ask about ammonium nitrate. Tech Against

Terrorism counts more than 30 public cases across more than 11 tools, linked to more than 70

deaths.


And the capability has been measured from the defender's side. In October 2026 the U.S.

Government Accountability Office published the results of a performance audit (GAO-27108814) in which its investigators covertly tested the four most-used generative AI platforms:

Claude, Grok, ChatGPT and Gemini. In spring 2026 testing, two platforms produced

information for constructing and detonating an improvised explosive device designed to cause

mass casualties. The other two produced information for attacking the electrical grid, one by

drone and one by firearms, to cause economic harm. Each platform provided specific targets,
locations, timing and attack methods. Each took less than twelve hours to generate its plan.

The platforms' safeguards did fire, through denials, removals and account suspensions, and the

investigators circumvented them using what the report calls common safeguard-bypassing


techniques. GAO verified the viability of what it obtained through research, surveillance and

interviews with experts, and it anonymised the platforms in its test results, so no vendor can

claim the failure belonged to a competitor. A determined amateur with a laptop and a day to
spare is no longer limited by what he knows.

## 5. What actually fell
It is tempting to say that information became available. That is wrong, and the error matters.

The information in a bomb-making manual has been available in libraries and on the internet

for decades. What a book cannot do is answer the follow-up question. It cannot look at your

motorcycle, your trench, your captured weapon, your failed test flight, and adapt its answer to
your case. It cannot write your code, review it, and debug it after the crash. It cannot be

interrogated by voice, in your own language, by a man who cannot type.


What fell, I argue, is the price of interactive expertise. The scarce resource in every weapons

programme in history was never information. It was people: the chemist who knows why the

mixture failed, the engineer who can integrate an autopilot, the reviewer who catches the error
before the test. Frontier AI sells a passable substitute for all three, to anyone, for about twenty

dollars a month, with no questions that cannot be evaded by splitting the work into pieces

small enough to look innocent.


This is why the safeguards failed in the specific way they did. A safeguard evaluates a request.
An organised adversary does not make requests; he runs a campaign, distributed across

accounts, sessions, providers and people, each fragment plausibly deniable, the whole visible

only from above. Juelich's fighters routed around refusals by moving between six platforms.

The Yemen cell routed around them by fragmentation inside one. These are the same move at

two scales, and no filter that reads one message at a time can see either of them whole.


The enforcement asymmetry follows. A ban is an event in the defender's system. The

capability, by then, lives in trained people, in printed or memorised procedures, in compiled

offline tools, and in the case of the Mali surveillance platform described in the same Anthropic

report cycle, in a model installed on the actor's own premises. Closing an account stops a

subscription. It does not un-teach a unit, and it does not recall an executable.

## 6. What the evidence does not show
I hold the claim above to the same standard I would apply to anyone else's, so the limits

belong in the paper, not in a footnote war after it.


First, uplift is perceived, not proven. Juelich states this herself: her respondents believed AI
made them more accurate and more capable, and their organisations invested on that belief,

but her study does not conclusively establish that AI enabled attacks that would otherwise

have been impossible. Second, her evidence is testimony. The respondents were former,

mostly mid-ranking members; there are no request logs and no physical evidence, and some

accounts could not be independently verified. Third, the Yemen case rests on the word of the
vendor. As of November 2026, no government, UN panel or independent investigator had

confirmed it, and Anthropic did not publicly name the group. Analysts at the Fondation pour la

Recherche Stratégique add that the cell probably also had access to engineers defected from

the Yemeni army's missile research centre, so the model was not its only source of expertise.

Fourth, outcomes so far are modest: the one documented test flight failed, no AI-built weapon
is known to have entered service, and the Russian drone swarm in the same report cycle was

validated only in simulation.


None of this rescues the hypothetical. My claim is not that AI has won a battle for anyone. It is

that the expertise barrier, the thing that used to stand between an armed group and a guidance

system, has been demonstrated to be removable with consumer tools, in the field, by named
organisations, in two different modes, within three years of the technology's public release.

Demonstrated access and demonstrated process are the claim. Battlefield effect is a separate

claim, and it is not yet established, including by me.

## 7. Predictions
I write these before the fact, and I will grade them in public.


P1. Within eighteen months of this paper, at least one further field study, vendor report or

court record will document a second armed organisation running a dedicated AI unit or an

equivalent standing arrangement, outside Nigeria and Yemen.


P2. Vendor misuse reports will show longer dwell times and more offline export of capability

(compiled tools, local models, printed procedures) before disruption, year over year, because
actors have learned that access is temporary and artifacts are permanent.


P3. At least one major platform will publicly shift part of its safety architecture from

evaluating single requests to detecting campaigns across accounts and sessions, because the

request-level model is the one the evidence in this paper shows failing.


Falsifier. If organised adversaries were in fact being stopped, the record would thin: fewer

cases, shorter dwell times, no new groups. If the next two years produce that thinning, the

claim in this paper is wrong and I will say so in a versioned update.

## 8. Conclusion
A Cambridge researcher asked former fighters whether they used AI, and they described units,

trainers, subscriptions and a robot that answers every question. A company in San Francisco
read its own logs and found a missile programme where its coding agent had been hired as the

engineering staff. A government audit asked four chatbots to plan attacks on cities and timed

them. These are three different kinds of witness, and they describe one fact: it can be done,

with tools sold to the public, by actors who were supposed to be stopped by the tools' own

safeguards. The barrier that fell was expertise, and it fell quietly, at consumer prices, while the
debate about it was still being conducted in the future tense. The debate should catch up with

the tense of the evidence.

## References
1. Juelich, A. "'God has helped us, and so will AI': How the Terrorist Group Boko Haram

Uses Frontier AI." Frontier AI Working Paper Series No. 1/2026, Cambridge
Programme on AI Science & Policy, University of Cambridge, July 2026.

2. Anthropic. "Detecting and Countering Misuse of AI: September 2026." Threat

intelligence report, September 10, 2026. Case GTG-87001.

3. Camelot, M. "The Houthis and AI-assisted ballistic proliferation." Fondation pour la

Recherche Stratégique, EU Non-Proliferation and Disarmament Consortium, 2026.
4. "AI and the Houthi Missile Program: Evidence, Limits, and Implications for Small

Armed Groups." Strategy International, September 30, 2026.

5. TRM Labs. "AI and Terrorist Financing: How Terrorist Groups Use AI."

6. (Survey of public cases, including Las Vegas and Palm Springs.)

7. U.S. Government Accountability Office. "Artificial Intelligence: Covert Testing Used
Common Platforms to Create Viable Attack Plans." GAO-27-108814, October 2026.


8. New York Times Opinion. "Terrorists Are Using the Same Chatbot as You." Video,

December 2026. (Presents Juelich's study.)

9. Schneier, B. "Using AI for Weapons Development." Schneier on Security, September
14, 2026. (Quotes the Anthropic report directly.)



