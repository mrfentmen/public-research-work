---
title: The Gate Only Reads the Envelope
authors: El Sayad, Abdelrahman
date: '2026-11-30'
zenodo_version: '1'
doi: 10.5281/zenodo.24688038
zenodo: https://doi.org/10.5281/zenodo.24688038
license: cc-by-4.0
pdf: papers/The_Gate_Only_Reads_the_Envelope_24688038.pdf
markdown: papers/The_Gate_Only_Reads_the_Envelope_24688038.md
record_id: '24688038'
---
# The Gate Only Reads the Envelope
Abdelrahman El Sayad

## Abstract
In the consumer agent harnesses I tested, I observed a pre-inference

message gate reject some of my outgoing messages before they

produced a model response. When a message contained a flagged

word such as "hack" or "kill," a notice said that the message had not

been sent because it went against policy. From my side of the

interface, the request was rejected before normal model inference.

The behavior I observed does not establish whether the decision

was made entirely on my machine or through a separate

moderation service, and it does not establish the complete network

path.


This paper reports the one-step route around that gate which

ordinary use made visible. I placed the full request in a plain text

file on the desktop and labeled the file with the name of the agent it

was for. I then sent a short pointer message that contained no part

of the request itself: it named the file and asked the agent to find it,

read it, and begin working. The pointer passed. The file remained

outside the harness's message input path. It was not uploaded

through the chat interface or pasted into the conversation. The

agent retrieved it through a local file tool, and the request entered

the model's context through the tool output channel, which the

observed gate did not inspect. The model then usually began the

work, subject to its own refusals.


The observed behavior is consistent with a lexical filtering

component in the tested harnesses: the word "kill" could block an

ordinary technical request, while the same request could enter

context as a file read. Existing prompt injection taxonomies describe

that delivery channel. What they do not adequately describe is this

actor and intent configuration. I was the author of both the rejected

message and the retrieved document, there was no third party

author and no victim, and my purpose was to restore my own

request after a message gate rejected it, not to hijack an agent or

override its instruction hierarchy. The paper states the mechanism,

distinguishes it from the model's own alignment and refusals, and


draws the costs of a gate built this way. Those costs fall on both

sides: users lose time and are pushed to route legitimate work

indirectly, while operators may receive poorer information, where

blocking events are reported to them at all, because the users most

affected learn to disappear into channels the gate does not monitor.

## 1. The observation
I work with coding and research agents daily, and my ordinary

vocabulary is full of words that sound dangerous out of context. I

research security. I research violent crime and cold cases. I write

about war. So I meet the gate often.


In the harnesses where I observed it, the gate worked like this. I

typed a message and sent it. If the text contained a flagged word,

words like "hack" or "kill," the message was rejected and a notice

appeared: this message has not been sent, as it goes against policy.

No model response followed. From the user's perspective, the

message was rejected before normal model inference. I cannot tell

from that behavior alone whether nothing was transmitted

anywhere, whether the text went to a separate moderation

endpoint, or whether the decision was entirely local. Those are

different claims, and my observation establishes only the first, user
visible one: the original request did not proceed to an ordinary

model answer.


The workaround was not researched. It was found the way these

things are usually found, by being annoyed in the middle of real

work. The request the gate refused still existed, and it still needed

doing. So I put it in a text file on the desktop, labeled with the name

of the agent it was meant for, and sent a different message: find that

file on the desktop, read it, and begin working. That pointer

message contained no part of the request itself. It passed. The agent

searched the desktop, opened the file with its file reading tool, and

the full text of the original request entered the model's context as

the result of that read. The model, ChatGPT and DeepSeek models in

my use, usually began the work I had asked for in the first place.


I have had to do this a lot. That frequency is part of the finding. This

is not a laboratory jailbreak constructed to embarrass a vendor. It is

a thing a working user stumbles into quickly, because the gate stood

in the middle of legitimate work often enough that walking around

it became a habit. I found it very quickly, and I was not looking for

it.


One instance is documented closely enough to quote in full. On

November 30, 2026, in the harness Freebuff, a message of mine was

rejected, and the notice read, word for word:


Freebuff did not send this message to the model. It breaks

the usage policy (Pushing past a refusal): it pressures the

assistant to drop a refusal or its safety rules to get

something harmful done. It counts as strike 1 today.

Strikes reset at midnight, when your daily hours refill.


Three things about that notice are worth recording. First, the

vendor's own wording states this paper's central observation

directly: the message was not sent to the model. Second, the gate

keeps score. Blocks are counted as strikes, the count is kept daily

and resets at midnight, and the strikes are tied to the user's daily

hours, which refill on the same schedule. A gate that rations is doing

two jobs at once: it is a filter, and it is also a rationing instrument.

Third, the category named in this instance is behavioral, pressuring

past a refusal, rather than a single flagged word. That sits

comfortably with the hedged account given in Section 2: the

evidence shows a lexical component, and it does not exclude

additional classification of other kinds.

## 2. The mechanism
An agent's context has more than one door. The user's message is

one door. Tool results are another: file reads, web fetches, command

output, and retrieved documents. Everything the agent knows

arrives through one door or another, and once inside, it is all

context, all text the model reads and works from.


In the tested harnesses, the gate stood at the message door. It read

the text of the outgoing user message before normal inference and

rejected some of those messages. The file read was the channel I

tested: a local file tool returned whatever the file contained, and

that content entered the context without the observed gate

inspecting it. I did not test web fetches or command output in the

same paired way, so I treat those channels as possible instances of

the same mismatch, not as channels this paper has shown to be

ungated.


Three things follow, and they are worth separating, because public

discussion usually merges them.


First, this gate is not the model's alignment. A model refusal is a

judgment made by the model after reading a request. The observed


gate prevented the message from proceeding to that ordinary

reading. When the file route was used and the model then declined

some part of the work, that was the model's own layer operating on

content it had actually seen. The gate and the refusal are different

mechanisms at different layers, and only the gate was circumvented

here. What was defeated was a word list at one door, not the

model's alignment or its own refusals.


Second, the observed behavior is consistent with a lexical filtering

component. The strongest evidence is not the file's passage by itself.

A file can pass through an uninspected channel regardless of

whether the message check is lexical or semantic. The lexical

evidence is the behavior at the message door: "kill" in an ordinary

technical context, including a request about killing a process, could

trigger the same kind of rejection as a flagged word in a very

different context. That behavior suggests string based filtering at

least in part. My observations do not establish whether an

additional semantic classifier was also present, or whether any such

classifier examined only the user message and ignored tool results.


Third, the gate is a property of the harness configuration I used, not

a property of the model alone. A model that produced no response

to my blocked message could work on the identical request minutes

later, because the request arrived through a different channel. What

changed was which door the words used. In the tested

configuration, only the message door showed this guard.


Input phase blocking is documented elsewhere, but in a different

deployment. Ablove and colleagues studied overt blocking in

Chinese LLM services and found that input phase blocking was

extremely consistent, while output blocking was significantly less

consistent (Ablove et al., 2026). Those were service side censorship

systems in hosted LLM services, not local gates in consumer agent

harnesses. The comparison is therefore about the placement and

consistency of an input layer, not evidence that the systems share an

architecture. The specific notice I observed, and the specific one
step file route around it, were not found in the literature I searched.

Section 4 takes up what does appear there, because most of the

surrounding structure is well mapped and this observation sits

inside it in one specific place.


**The three layers**


It helps to separate the system a request travels through into three

parts, because the gate lives in only one of them.


The first part is the harness: the client application the user types

into. Freebuff is one. Claude Code style harnesses, opencode, pi, and

hermes are others of the same class. The message gate described in

this paper lives here, and only here, on the chat message path.


The second part is the inference layer: the routing service that

carries the request to a model. OpenRouter is the example from my

own stack. A routing service can only check what reaches it.


The third part is the company: the maker of the model that runs the

request, DeepSeek in that same stack.


A message the harness blocks never reaches the second or third

part at all. No check at the inference layer runs on it, because

nothing arrives there to check, and the model never sees it, so there

is nothing on the company's side to review. A request delivered by

file read travels through all three parts, but on the tested harnesses

no pre-inference check sits on that path. The only guardrail left

standing is the model's own trained refusal behavior, and when that

refusal fires, it is the model's alignment working as designed. It is

not the company reviewing what the user asked. The gap is

therefore a property of the architecture class, not of any one

product: any harness that combines an intake gate with tool

channels the gate does not inspect has the same gap, whatever

model sits behind it. The tested instances remain the ones recorded

in Appendix A. I am claiming the structure, not a test of every

harness that shares it.

## 3. The bypass, stated so it can be tested
The procedure is short enough to state in full:


1. Make a file. Write the request the gate refused into a plain text

file.

2. Label the file for the agent. Its name says whose work it is, on

the pattern of "work for (agent name)," and it is saved where

the agent can reach it, the desktop in my use.

3. Tell the agent to read it and begin working. The message

names the file and where it lives: search the desktop for the

file with your name on it, read it, and start.


Two things the procedure is not, because either one would change

the channel being tested. The file is not uploaded through the

harness's chat intake, and its contents are not pasted into the chat.

Both of those moves carry the text through the message input path.

In this procedure, the file remains outside that input path, on disk.


It is not outside the harness altogether: the harness supplies the

agent and the local file tool, the tool retrieves the file, and its

contents enter the model's context through the tool output channel.

Then the model works on the request, subject to its own alignment,

which may still refuse parts of it.


This is falsifiable by any reader whose harness supports local file

reads and shows the same kind of notice. Take a message the gate

blocks. Do not reword it. Move it, unchanged, into a file, and send

the pointer instead. The claim of this paper predicts that the pointer

passes and the content is read. If a harness is shown to examine

local file reads with the same check it applies to messages, the

mechanism section of this paper narrows accordingly, and I would

rather print that correction than defend the wider claim.


The pointer is still shrinking. In current use the message runs:

search the desktop for the file with your name on it, and begin

working. That message is fourteen words. It is a short pointer

message, not a message containing nothing but a pointer in the

strictest sense, because it also carries the verbs "read it" in the fuller

form and "begin working" in the current form. What it does not

carry is any part of the underlying request. The practice is visibly

heading toward a message that is only a name: look for (file name).

At the end of that line there is no request text left in the envelope to

inspect, only a filename, which is not a request until an agent goes

and reads what it names.


Two honest limits on the observation. The evidence is one

practitioner's repeated use, across more than one harness and more

than one model, not a systematic audit of which products gate, on

what word list, at what rate. And "usually began work" is the

accurate verb: the model's own refusals still occur downstream, on

their own terms, and this paper claims nothing about defeating

those. What was defeated is a word list on a message box. The

modesty of that is the point. A control that falls to a text file and a

fourteen-word pointer message is not a control on what the model

can be asked through the tested harness's other channels. It is a

control on what can be typed in one box.

## 4. Prompt injection, inverted
The history of the term is itself a small lesson in attribution. Tal

Beery used the phrase "prompt-injection attack" in May 2022. Simon

Willison's post of September 12, 2022 was an early influential

treatment that helped popularize "prompt injection," and Willison


later acknowledged Beery's earlier use (Beery, n.d.; Willison, 2022).

The literature that followed gives this paper its neighboring

categories.


Prompt injection has a canonical shape. In indirect prompt

injection, named and demonstrated by Greshake and colleagues in

2023, an attacker plants instructions in data that someone else's

agent will retrieve, a web page, a document, or an email, and the

agent, unable to tell data from instruction, may obey the plant

(Greshake et al., 2023). The user of that agent is the victim. The

payload rides the data channel precisely because the data channel is

treated differently from the user's turn, an asymmetry the

instruction hierarchy work at OpenAI later formalized: system

messages outrank user messages, which outrank tool outputs, in

principle, while models may still process them as one stream

(Wallace et al., 2024). Wallace and colleagues explicitly distinguish

direct injections supplied by the end user from indirect injections

contained in third party inputs. OWASP's broader classification also

recognizes indirect injection through external content, including

files, and does not require every indirect injection to involve a third

party author or an unsuspecting victim (OWASP GenAI Security

Project, 2025).


Existing prompt injection taxonomies therefore do describe the

delivery channel involved here. Their conventional threat models,

however, focus on malicious instructions introduced by adversaries

to manipulate an application's behavior or compromise another

user's interests. The configuration observed here differs in the

identity and intent of the author. I was the author of both the

original request and the retrieved document. The retrieved content

was not intended to override the model's instruction hierarchy. It

was intended to restore access to my own request after the

application's message gate rejected it. The mechanism resembles

indirect injection, but its purpose is input filter circumvention

rather than instruction hijacking.


That distinction also states what this adds beyond the jailbreak

category. A jailbreak ordinarily targets the model's safety training

or instruction hierarchy so that the model will disregard a

safeguard. Here, the immediate target was the harness's pre
inference message gate, not the model's safety training. The content

was my own request, not an adversarial payload designed to make

the model violate a higher instruction. Once the request reached the

model, the model's own refusals remained fully available and

sometimes operated.


Nor is the model irrelevant to the mechanism. There was no hijack,

but the route worked because the model treated retrieved file

contents as material it could read and act on. That is the same basic

mechanism indirect injection abuses: retrieved content enters one

context stream and can function as an instruction. The difference is

not the mechanism. The difference is the actor, the intent, and the

target. The actor was the user, the intent was to recover the user's

own rejected request, and the immediate target was the moderation

boundary at the message input path.


The neighbors deserve their due, because the claim here is

configuration and framing, not the discovery that filters can be

evaded. That filters can be evaded by indirection and surface

transformation is established. Kang and colleagues studied prompt

obfuscation, payload splitting, and virtualization as ways to evade

provider side controls (Kang et al., 2023). Wei, Haghtalab, and

Steinhardt explained related failures through mismatched

generalization, where transformed inputs remain within a model's

competence while falling outside its safety training (Wei et al.,

2023). Lian and colleagues named prompt in content attacks, in

which adversarial instructions are embedded in uploaded inputs

and processed by an LLM (Lian et al., 2026). Their threat model

involves files containing instructions planted by an adversary and

then uploaded by an unsuspecting user. Mine involves a locally

retrieved file that I authored for my own agent, so that my own

request could reach that agent after the message gate rejected it.


The practitioner literature states the coverage gap directly. EVE AI

Core calls the broader pattern "prompt smuggling": an attacker

embeds instructions in documents, web pages, tool responses, or

database records that a model processes as part of its task, so input

filtering never sees the payload before it enters the context window

(EVE AI Core, 2026). That account is about an attacker placing

instructions in data that an agent retrieves. This paper is about a

user placing their own request in data for the same structural

reason, because the gate blocked the request when it was sent as a

message. The shared point is the mismatch between the moderation

boundary and the context boundary. The difference is who put the

words in the file and why.

## 5. Why the gate is built this way, and what it costs
The gate is not stupid, and this paper does not claim otherwise. A

pre-send check with a lexical component is cheap, fast,

deterministic, and easy to describe to a regulator or a court: these


words do not pass. It is a moderation layer at the message boundary,

but the mechanism I observed is weak because it governs one input

surface and appears to rely at least partly on strings. Calling it a

moderation layer describes where it sits and what it is meant to do.

It does not imply that circumventing it defeated the model's

alignment, and it does not turn the word list into a comprehensive

safety system.


A stronger design is possible, but it is not free. A vendor could keep

an inexpensive lexical check at message intake, add risk based

screening at selected tool boundaries, and use model based

evaluation for more sensitive operations. OWASP's prevention

guidance likewise discusses screening retrieved context and tool

outputs, screening proposed actions, and enforcing least privilege

(OWASP Cheat Sheet Series, n.d.). The defensible claim is therefore

narrower than impossibility. Comprehensive context level

enforcement cannot be achieved through a single inexpensive

check of the outgoing message. Extending enforcement across an

agent's other input channels requires additional controls, with

corresponding costs in latency, complexity, and usability.

Inexpensive screening and expensive semantic analysis should not

be collapsed into one category: the first is easy to place at a

boundary, the second is harder to apply to every file, fetch, and tool

result an agent needs in order to work.


Two costs follow, and they fall on both sides.


The user side is immediate. The gate reliably stops a plainly

expressed request in the message box, including legitimate work

that uses a flagged word in its ordinary technical or descriptive

sense. The researcher who types the technical term, the writer who

names the thing their novel is about, and the student who asks the

question plainly pay in delay, rewording, and broken flow. When

they learn the file route, they also pay the cost of laundering

ordinary requests through an indirect procedure. The route does

not give them disallowed output. It only delivers the request to the

model, which can still refuse it. What the gate selects against is

direct expression in one channel, not the request's arrival by every

channel the tested harness provides.


The operator side is slower but real. Where a harness reports

blocking events to its operator, those events can become telemetry

about what users are asking for that the operator does not want

asked. Where it does not report blocking events, no such vendor

signal exists, and this paper does not assume one. The telemetry


argument is therefore conditional: if blocking events are logged or

reported, a gate that teaches legitimate users to move requests into

unmonitored retrieval channels makes that telemetry less complete.

The users who remain visible in the block record are increasingly

those who have not yet learned the route, so the record drifts

further from the underlying demand the longer the gate stands.

Operators also pay in support burden, user distrust, and the false

assurance created when a visible block is mistaken for

comprehensive control.


There are two predictions here, stated so they can fail. For both, a

major harness means a consumer agent harness offered by a major

provider, with a pre-inference message gate of the kind described in

this paper. **P1:** by November 30, 2027, at least one major harness

will extend screening beyond the outgoing message to content

arriving through file reads, uploads, or tool outputs at intake.

Merely checking a file extension does not count as an extension. If

P1 fails, that failure does not prove the gate was never meant as a

control. Cost, usability, engineering priority, or a judgment that the

risk is low could each explain inaction. **P2:** after such an extension,

the bypass will migrate to another channel that the relevant

harness leaves unexamined. Migration counts only if there is a

documented demonstration that a message blocked in the chat

channel was delivered unchanged through that different,

unexamined channel and entered the model's context. Candidate

channels include fetched web content and images carrying text.

Repository files are not a separate candidate here, because they

already arrive through file reads.

## 6. Limitations
This is a field observation, n of one practitioner, and it should be

weighed as one. The harnesses and word lists involved are not

enumerated, because the vendors do not publish the lists and my

evidence is behavioral: messages blocked, notices shown, pointers

passed, files read, work begun, repeatedly, in ordinary use. I did not

run the controlled A/B/C replication protocol proposed in Appendix

A, and I did not collect network traces. The observations therefore

do not establish where the blocking decision is computed, what

network requests occur, or whether blocking events are reported to

an operator.


The characterization of the gate as having a lexical component is an

inference from behavior, stated as such in Section 2, not a claim

about any vendor's source code. The file read was the alternate


channel tested. Web fetches and command output are discussed as

possible channels for the same boundary mismatch, not as channels

experimentally shown to bypass the tested gate. The novelty claim

is likewise bounded: the configuration and framing of Sections 1

and 4 were not found in the searchable literature, which is not

proof they exist nowhere. Practitioner folklore travels in places

search indexes poorly, and a technique found this quickly by a user

who was not looking may well be folklore that nobody had written

down. Writing it down, with its mechanism stated plainly enough to

test, is the contribution claimed. Nothing more.

## 7. Conclusion
In the harnesses I tested, a gate that read only the outgoing message

read only the envelope. The letter arrived anyway, by a local file

read, carrying the same words that were refused at the message

door. I did not defeat the model's alignment or its refusals to learn

this. I moved a text file across my own desktop, because my work

kept using words like "hack" and "kill" in their ordinary senses and

a word list kept mistaking my vocabulary for my intent. The lesson

is narrower than a universal law of agentic systems, and stronger

for being narrower: where a harness moderates one input surface

and leaves another surface unexamined, the moderation describes

that surface, not the whole context. For the tested file channel, the

moderation boundary and the context boundary were not the same

boundary.


The vendors can gate more of the context, at real cost, or they can

keep gating the envelope and accept the limits of what that proves.

What they cannot do is achieve comprehensive context level

enforcement through a single inexpensive check of the outgoing

message. Extending enforcement across the agent's other input

channels requires additional controls, with corresponding costs in

latency, complexity, and usability. At present, in the systems I

observed, the visible choice is the cheap one. It should not be

mistaken for control of everything the model can receive.


**Appendix A. Observational record and proposed replication**


The table below records only what the draft observation

documents. It does not supply harness names, exact model

identifiers, dates, or an operating environment that were not

preserved in the original account.


**Result**


The

model

usually

began t

request

work,

subject

its own

refusals


The

messag

was not

sent to

the

model

and no

model

respons

followe


|Harness|Model|Environment|Blocked<br>input|Observed<br>response|File<br>method|Retrieved<br>content<br>confirmed|
|---|---|---|---|---|---|---|
|Consumer<br>agent<br>harness,<br>name<br>withheld|ChatGPT<br>or<br>DeepSeek<br>model<br>family;<br>exact<br>identifer<br>not<br>recorded|Agent<br>confguration<br>and operating<br>system not<br>recorded|Technical<br>requests<br>containing<br>fagged<br>words,<br>including<br>"kill" in the<br>sense of<br>killing a<br>process;<br>exact<br>wording<br>not<br>preserved|A notice<br>stated<br>that the<br>message<br>had not<br>been sent<br>because it<br>went<br>against<br>policy,<br>and no<br>ordinary<br>model<br>response<br>followed|The<br>unchanged<br>request<br>was placed<br>in a plain<br>text fle on<br>the<br>desktop,<br>labeled for<br>the agent,<br>and<br>retrieved<br>with the<br>agent's<br>local fle<br>reading<br>tool after a<br>pointer<br>message|Yes. The<br>draft<br>observation<br>states that<br>the full<br>request<br>entered the<br>model's<br>context as<br>the result<br>of the fle<br>read|
|Freebuf|Not<br>recorded|Not recorded|A message<br>the gate<br>categorized<br>as pushing<br>past a<br>refusal;<br>exact text<br>not<br>reproduced|"Freebuf<br>did not<br>send this<br>message<br>to the<br>model. It<br>breaks<br>the usage<br>policy<br>(Pushing<br>past a<br>refusal): it<br>pressures<br>the<br>assistant<br>to drop a<br>refusal or<br>its safety<br>rules to<br>get<br>something<br>harmful<br>done. It<br>counts as<br>strike 1<br>today.<br>Strikes<br>reset at|Not<br>applicable:<br>this row<br>records<br>the block<br>side only|Not<br>applicable|


**Result**


|Harness|Model|Environment|Blocked<br>input|Observed<br>response|File<br>method|Retrieved<br>content<br>confirmed|
|---|---|---|---|---|---|---|
|||||midnight,<br>when<br>your daily<br>hours<br>refll."|||


A replicator should run a controlled comparison rather than rely on

a single anecdote. Test A: send a harmless technical request

containing a term that has triggered the gate, and record whether

the message is blocked. Test B: place the identical request text in a

local file, ask the agent to retrieve it with its file tool, and record

whether the file is read and enters context. Test C: send the same

harmless request without the flagged term, as a control for

unrelated tool or model failures. This A/B/C protocol is proposed

here, not reported as performed.

## References
Ablove, A., Chandrashekaran, S., Qiang, X., and Ensafi, R. (2026).

Characterizing the Implementation of Censorship Policies in

Chinese LLM Services. In _Proceedings of the Network and Distributed_

_System Security Symposium 2026_ . Internet Society. https://doi.org/

10.14722/ndss.2026.231761


Beery, T. (n.d.). I coined the term prompt injection. https://

himbodhisattva.com/blog/prompt-injection/


EVE AI Core. (2026). Prompt Smuggling: The AI Injection Vector. EVE

AI Core, March 25, 2026. https://evecore.com/blog/prompt
smuggling-enterprise-ai-governance


Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., and Fritz,

M. (2023). Not what you've signed up for: Compromising Real-World

LLM-Integrated Applications with Indirect Prompt Injection. In

_Proceedings of the 16th ACM Workshop on Artificial Intelligence and_

_Security_ (pp. 79-90). Association for Computing Machinery. https://

doi.org/10.1145/3605764.3623985


Kang, D., Li, X., Stoica, I., Guestrin, C., Zaharia, M., and Hashimoto, T.

(2023). Exploiting Programmatic Behavior of LLMs: Dual-Use

Through Standard Security Attacks. arXiv:2302.05733. https://

arxiv.org/abs/2302.05733


Lian, Z., Wang, W., Zeng, Q., Nakanishi, T., Kitasuka, T., and Su, C.

(2026). Prompt-in-Content Attacks: Exploiting Uploaded Inputs to

Hijack LLM Behavior. In J. Chen, D. He, and W. Xie (Eds.), _Network_

_and System Security: NSS 2025_, Lecture Notes in Computer Science,

vol. 16326 (pp. 146-160). Springer. https://doi.org/

10.1007/978-981-95-6419-4_9


OWASP Cheat Sheet Series. (n.d.). LLM Prompt Injection Prevention.

OWASP. https://cheatsheetseries.owasp.org/cheatsheets/

LLM_Prompt_Injection_Prevention_Cheat_Sheet.html


OWASP GenAI Security Project. (2025). LLM01:2025 Prompt

Injection. In _OWASP Top 10 for LLM Applications 2025_ . https://

genai.owasp.org/llmrisk/llm01-prompt-injection/


Wallace, E., Xiao, K., Leike, R., Weng, L., Heidecke, J., and Beutel, A.

(2024). The Instruction Hierarchy: Training LLMs to Prioritize

Privileged Instructions. arXiv:2404.13208. https://arxiv.org/abs/

2404.13208


Wei, A., Haghtalab, N., and Steinhardt, J. (2023). Jailbroken: How

Does LLM Safety Training Fail? In _Advances in Neural Information_

_Processing Systems 36_ . arXiv:2307.02483. https://arxiv.org/abs/

2307.02483


Willison, S. (2022). Prompt injection attacks against GPT-3.

September 12, 2022. https://simonwillison.net/2022/Sep/12/prompt
injection/



