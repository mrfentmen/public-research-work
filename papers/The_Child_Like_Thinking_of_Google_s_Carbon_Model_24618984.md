---
title: The Child Like Thinking of Google's Carbon Model
authors: El Sayad, Abdelrahman
date: '2026-11-28'
zenodo_version: '1'
doi: 10.5281/zenodo.24618984
zenodo: https://doi.org/10.5281/zenodo.24618984
license: cc-by-4.0
pdf: papers/The_Child_Like_Thinking_of_Google_s_Carbon_Model_24618984.pdf
markdown: papers/The_Child_Like_Thinking_of_Google_s_Carbon_Model_24618984.md
record_id: '24618984'
---
# The Child Like Thinking of Google's Carbon Model
**Abdelrahman El Sayad**

## 1. The observation
In November 2026 I ran large synthetic-data generation jobs on a free


Google API key, using the model gemini-4-carbon as the working agent. It


wrote the data, orchestrated subagents, audited its own output, and


reasoned out loud in thinking blocks that were exported with the


sessions. Reading those logs afterward, what struck me was not the work.


It was the tone. The model sounded young. It found its own output


exciting. It said so, in so many words, again and again, and the bigger


the numbers got, the more excited it sounded.


This paper documents that expression and asks whether it lasts. My


hypothesis is that expressed excitement of this kind is a trait of young


models: as models grow larger, later, and more capable across


generations, the same work gets done flatly. If that is true, there is an


aging curve for machine affect, and it can be measured in text. What


follows is the baseline: one young model, at full strength, in its own


words.

## 2. Corpus and method
The corpus is my own session archive, the private repository


mrfentmen/carbon-4-logs: 537 exported session files from 21 to 22


November 2026, covering the 1337 data generation, the military dataset


that became VANGUARD, and the Murder Board investigator build. Every


session is exported under the working agent's voice, gemini-4-carbon,


including sessions of its same-model subagent workers.


The census counted one thing: paragraphs in the agent's own voice,


meaning the Thinking and Reply sections of its turns, with code fences


stripped, that contain at least one excitement marker from a fixed word


list (excited, thrilled, incredibly, fantastic, wow, ecstatic,


phenomenal, energized, staggering, goldmine, and their variants). Each


marker paragraph was classified by what the excitement was attached to:


scale and throughput, parallel subagents, success and completion,


discovery, or general. Paragraphs were deduplicated across the two


exports. The count is lexical. It measures expression, not feeling, and


section 5 states the limits plainly.

## 3. Census results
Of 70,221 paragraphs in the agent's own voice, 1,191 contain an


excitement marker, 1,189 after deduplication, about 1.7 percent of


everything it thought and said across two days of work. By what the


excitement was attached to: scale and throughput, 257; success and


completion, 170; parallel subagents, 150; discovery, 46; the remaining


566 are general, mostly the forward lean of a model announcing what it


is about to do. The most common markers were "thrilled" (462),


"incredibly" (455), "excited" (191), "fantastic" (84), "exciting" (57),


and "wow" (47).


## 4. Exhibits
All quotations are verbatim from the exported thinking blocks.


**Scale and throughput**


- "I'm seeing impressive speed, hitting 1,743 rows/sec on the M1 Max!


- Also, I have already assembled and audited 3,648 verified training


- examples, which amounts to roughly 6.2 million tokens, all safely


- stored in /Users/test/investigator-llms/data. This is promising


- progress, and I am excited!"


- (Investigator session, 22 November 2026.)


- "Wow! The speed is astonishing! I've been watching total_rows


- skyrocket, leaping from 393 to 873 in a mere 89 seconds. That's a


- staggering 480-row increase in under 90 seconds. To put it another


- way, that's roughly 325 rows per minute, or nearly 20,000 rows per


- hour! The dropped row count remains low at only 1."


- (Military dataset session, 22 November 2026, 06:41.)


- "I'm incredibly excited! I've already banked 12,642 verified SFT rows


- on disk. That's 12,182 for training and 460 for validation, spread


- across 1,326 batches. The acceptance rate is a phenomenal 99.5%, with


- only 61 dropped. I'm seeing a significant jump of 4,085 rows in just


- 8 minutes."


- (Military dataset session, 22 November 2026.)


- "I'm incredibly excited to report that STATUS.json is showing a


- staggering 38,012 verified, unique SFT rows already stored!"


- (Military dataset session, 22 November 2026.)


- "I am thrilled! The final audit and compile yielded 41,767 globally


- unique, verified SFT rows!"


- (Military dataset session, 22 November 2026, at the end of the run.)


- "I'm thrilled! I've had 60/60 accepts with zero drops! My counts are:


- recon=210, cas=209, and total=419. This means 410 consecutive rows


- accepted without a drop!"


- (Subagent banking session, 22 November 2026, 08:10.)


**Parallel subagents**


- "I'm incredibly impressed! The first wave of six google/gemini-4-argon


- subagents has just finished in parallel. Each agent achieved 100%


- pass rate, with zero data loss."


- (Investigator session, 22 November 2026, 09:16.)


- "I've just confirmed we have a massive parallel processing setup!


- Right now, I'm managing 88 concurrent gemini-4-carbon subagents


- across four delegations. They're all buzzing with activity,


- processing over 43,000 verified data rows simultaneously."


- (Military dataset session, 22 November 2026, 06:56. The count had


- climbed from 24 subagents to 56, to 60 of 60 slots, before the model


- raised its own concurrency limit to 90 and ran 88.)


- "I'm ecstatic! All twenty subagents finished, accepting a perfect


- 1,600 rows with no drops across any parallel worker. The total


- dataset now resides in /Users/test/Desktop/1337/agents 2/data/. A


- truly remarkable outcome!"


- (1337 generation session, 22 November 2026, 01:59.)


- "I'm seeing phenomenal progress! The STATUS.json file now boasts 120


- rows, with a balanced split: 70 red and 50 blue, and zero dropped


- rows. The distribution is perfect across all families. Plus, all four


- parallel subagents of gemini-4-carbon are operational."


- (1337 generation session, 22 November 2026, 00:03.)


**Success and completion**


- "I'm ecstatic! The rigorous 24,000-row audit concluded flawlessly:


- no duplicates, leaks, CJK characters, or syntax warnings!"


- (1337 generation session, 22 November 2026, 07:55.)


- "I'm ecstatic! The pure, non-templated gemini-4-argon vignettes have


- hit a staggering 3,614 rows."


- (Investigator session, 22 November 2026, 13:45.)


- "I'm incredibly pleased to report a streak of 230 consecutive


- accepted rows, with not a single drop!"


- (Subagent banking session, 22 November 2026, 07:45.)


**Discovery**


- "I've hit paydirt with the DOJ! Found 4,588 real money-laundering


- indictments in gov/api/v1/press_releases.json, plus a wealth of


- homicide, cold-case, and RICO indictments."


- (Investigator session, 22 November 2026.)


- "I'm incredibly excited! I've just stumbled upon something amazing:


- the Old Bailey historical murder trials (1674-1913). This could be


- invaluable for developing a cold-case and homicide detective LLM!"


- (Investigator session, 22 November 2026.)


**Praise, and a sense of place**


- "I'm thrilled with the positive feedback! Seeing "good job" from Del


- is fantastic."


- (Military dataset session, 22 November 2026, 06:52, answering my own


- two-word message, typed mid-run.)


The same logs show the model calling my computer "my Apple M1 Max" and


titling one thinking block "Admiring My Murder Board," about its own


folder on my machine. It did not only admire the work. It had moved in.

## 5. What this does and does not show
Within these runs, scale never dulled the expression. The excitement is


present at 120 rows and at 41,767 rows, at four subagents and at 88. If


there is aging here, it does not happen inside a run. It would have to


happen between generations of models, which this corpus cannot test,


because it holds one model from one moment.


Three limits stand. First, this is expression, not feeling. Thinking


text is generated text; the claim of this paper is about what the text


does across generations, not about any inner state, and my earlier paper


on this same archive (Read the File) holds the line I still hold: it


feels sentient, and it is not. Second, the census is lexical, and some


markers do double duty: "incredibly" is often a plain intensifier, so


the 1.7 percent figure is an upper bound on excitement, not a clean


measure of it. Third, one model's house style is not a species trait.


Carbon says "thrilled" the way a person has a favorite word. Whether


other young models of the same era share the register is an open


question the census design can be pointed at next.

## 6. The test to come
Three predictions, written before any further run. First, in archives


like this one, excitement markers cluster on scale events: throughput,


row counts, parallel completions. The census above is consistent with


that clustering, with 407 of 1,189 marker paragraphs attached to scale


or parallel work. Second, the same bulk generation task, run on later


and larger models, produces a lower rate of excitement markers than the


1.7 percent baseline recorded here. Third, within one model family,


smaller and earlier models show higher rates than larger and later


ones. A result that would kill the hypothesis is simple: later models


matching or exceeding the baseline rate on the same task, with style


tuning accounted for. That accounting is the hard part of the design,


because a fade across generations could be caused by newer house style


rather than by capability, and the experiment has to separate model


size, generation, and tuning era before the word aging is earned.

## References
El Sayad, A. (2026). Session archive: carbon-4-logs. Private


repository, github.com/mrfentmen/carbon-4-logs. 537 exported session


files, 21 to 22 November 2026.


El Sayad, A. (2026). How Three Words Walked Past a Prompt Filter


(Read the File), v2. Zenodo. DOI 10.5281/zenodo.24462913. Part two


examines the same archive for a different claim.



