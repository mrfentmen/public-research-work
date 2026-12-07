---
title: 'Real-Life Wall Hacks: Anduril''s Future in Warfare'
authors: El Sayad, Abdelrahman
date: '2026-11-27'
zenodo_version: '1'
doi: 10.5281/zenodo.24618086
zenodo: https://doi.org/10.5281/zenodo.24618086
license: cc-by-4.0
pdf: papers/Real_Life_Wall_Hacks_Anduril_s_Future_in_Warfare_24618086.pdf
markdown: papers/Real_Life_Wall_Hacks_Anduril_s_Future_in_Warfare_24618086.md
record_id: '24618086'
---
# Real-Life Wall Hacks: Anduril's Future in Warfare
**Abdelrahman El Sayad**

## Abstract
A wallhack is the oldest cheat in the first-person shooter: software that reads the game's hidden

state and draws enemy players through walls, at their true positions, for a player who has no line of

sight to them. I argue that Palmer Luckey's Anduril has built the legal, industrial version of that

cheat, and that this is not a metaphor but an architecture. The cheat needs two things: a world state

that knows where everyone is, and a renderer that draws occluded people into your view. A game

has the state for free and forbids the renderer. Anduril's Lattice manufactures the state, fusing what

drones, cameras, vehicles, and other soldiers' helmets can see into one shared picture of the

battlefield, and its EagleEye helmet is the renderer: a contact one of your teammates can see, and

you cannot, is drawn in your visor at its real position, on the other side of the wall. Luckey has

described the mechanism himself, in almost these words. The claim that he "invented" the wallhack

does not survive grading, because through-wall radar, shared friendly-force tracking, and military

augmented reality all predate him. What survives is narrower and more interesting: he is the first to

assemble the cheat's complete information architecture as a product, designed in the open, in the

vocabulary of games and superheroes, and sold to the world's largest army as its future way of

seeing. I grade the system's claims one by one, separate what is demonstrated from what is

rendered in promotional CGI, mark where the cheat analogy breaks, and stake the argument on

predictions about fielding and countermeasures.

## 1. The cheat
Start with the thing itself, because the paper's claim is technical and should be stated technically. In

a networked shooter, every player's machine must know where the other players are; the game

cannot run a match it cannot locate. The server sends each client the positions of nearby players,

including players behind walls, and the ordinary renderer hides the ones your character could not

see. A wallhack, in the family of cheats called ESP (extrasensory perception), removes the hiding.

As one technical explainer puts it, "an ESP/wallhack is pure information: read the enemy's position

and draw it, or make the game itself render it through walls." The data sits in the game process's

own memory, in an entity list holding "the current state of the world: player positions, health, view

angles, weapon state," and the cheat's whole pipeline is to read that list, project the coordinates

onto the screen, and draw the box, the skeleton, the name (Naderi, 2022; Elocarry, 2026).


Two properties define the cheat, and both matter for what follows. First, **the information is**

**perfect.** The game state is not an estimate; the enemy is exactly where the outline says, because the

outline is drawn from the same numbers the game itself uses. Second, **the information is free.** The

cheater pays nothing in exposure, equipment, or risk for knowledge honest players must earn by

looking, and looking can get them killed. That asymmetry, perfect knowledge at no cost, is why the

wallhack is the most hated object in gaming: it does not make you faster or more accurate. It makes

the world's opacity optional, for you alone.


Games also contain the wallhack's legitimate cousin, and the cousin matters because it is the actual

design ancestor of what Anduril built. In strategy games and MOBAs, vision is a team resource:

fog of war lifts where any teammate stands, a scout's sight reveals enemies to the whole side's

minimap, and everyone plays from a shared, partial, hard-won picture. Nobody calls that cheating,

because both teams labor under the same rule. Hold the distinction: the cheat is one player

privately reading a state that already exists; team vision is a side collectively building a state that

does not exist until they build it. Anduril's system is the second thing, wearing the first thing's

display.

## 2. The system
The mechanism, as the users themselves describe it: if a teammate sees an enemy behind a wall

and you do not, the enemy lights up behind the wall for you. Luckey described the same

transaction on the Shawn Ryan Show in February 2025, and his version deserves quoting at length,

because it is the paper's thesis in the inventor's own words: "I can't see a guy behind that building

but you can. If you're seeing him, it's taking that track, it's taking that enemy mark, and it's now

putting it into my vision. I can now see through the building, through the wall, and I can see the

guy coming around the corner before he's there" (Luckey, 2025, Shawn Ryan Show). Three

components make that sentence work.


**The sensors are other people.** An EagleEye helmet carries cameras and sensors; so do the drones

overhead, the ground systems, and every other helmet on the network. Anything any of them

detects can become a tracked contact, shared. The same interview has the corollary details gamers

will recognize instantly: friendly names rendered above heads, and a person entering a room

"outlined in blue" with a probable identity attached (Luckey, 2025).


**Lattice is the state.** Anduril's founding product is not a weapon but a software platform that

ingests feeds from many sensors, Anduril's and third parties', and fuses them into a single operating

picture. A contact spotted by one node is a contact in the shared picture, positioned, available to all.

Lattice is, functionally, the game state, except that instead of being handed down by a server that

already knows everything, it must be continuously manufactured from fallible sensors. The

integration that proved the transaction came first: in September 2024 Anduril put Lattice into


Microsoft's IVAS headsets, and its release states that soldiers wearing them were "rapidly warned

of incoming autonomously-detected airborne threats," with the detections made by other systems

and delivered to soldiers who took no part in detecting them (Anduril, 2024; National Defense

Magazine, 2024).


**EagleEye is the renderer.** The program lineage is documented and fast. In February 2025

Microsoft asked the Army to transfer its IVAS production contract to Anduril; the Army approved

the novation on 10 April 2025, cancelled IVAS's future variants, and designated the successor

program Soldier Borne Mission Command (SBMC). In May 2025 Anduril and Meta announced

their XR partnership, funded, in their words, "through private capital, without taxpayer support,"

with Luckey stating his mission "to turn warfighters into technomancers." In September 2025 the

Army awarded Anduril a 159 million dollar SBMC prototyping contract (a competitor, Rivet

Industries, received 195 million). In October 2025, at the AUSA annual meeting, Anduril unveiled

EagleEye itself: a modular family in helmet, visor, and glasses configurations (Anduril, 2025a;

Anduril, 2025b; Anduril, 2025c; CRS, 2025; DefenseScoop, 2025).


And the unveiling release states the wallhack claim in Anduril's own words, without any gamer

needing to translate: "With Anduril's Lattice network of distributed sensors, the system fuses real
time feeds from across the battlespace, allowing operators to detect and track threats even when

terrain or structures block direct line of sight." The same release sharpens friendly tracking past

anything the Army has fielded: teammates' "exact position within a building or on a specific floor,

rather than simply appearing as a dot on a 2D map" (Anduril, 2025c). Luckey's launch line: "We

don't want to give service members a new tool. We're giving them a new teammate. The idea of an

AI partner embedded in your display has been imagined for decades. EagleEye is the first time it's

real."


The design language is not subtext; it is the text. Luckey announced the IVAS takeover in a blog

post titled "Turning Soldiers into Superheroes," promising troops would "surpass the limits of

human form and cognition." The SBMC award release promises "superhuman perception" and

"superhero-like abilities." The Jake Paul tour video that prompted this paper titles its segment

"Turning Soldiers into Superheroes," quoting the founder's own headline back at him. A man who

came up modding games and built the modern VR industry is building soldier perception, and he

describes the product the way his first culture taught him to: as powers.

## 3. The claims, graded
**Shared contacts rendered for soldiers who cannot see them: demonstrated in precursor**

**form.** The 2024 Lattice-on-IVAS integration put network-detected threat warnings into

soldiers' headsets in Army hands. That is the wallhack's core transaction, one node's


detection becoming another soldier's displayed knowledge, running on the predecessor

hardware (Anduril, 2024).

**EagleEye as a fielded standard helmet: not yet, and the schedule has already slipped**

**once.** The documented status as of late 2026: phase-one systems, still Anduril-owned, were

used in feedback testing with the 75th Ranger Regiment at Anduril's own Seattle test site in

early August 2026 (the company's initial word "delivered" was later clarified to

DefenseScoop: the phase-one systems "were not formal contractual deliveries"). One

hundred seventy phase-two prototypes are to follow, with testing slated for late January or

early February 2027, and a downselect and production award possibly in fiscal 2028.

Luckey's October 2025 expectation of roughly 100 units delivered to Army personnel in the

second quarter of 2026 was not publicly confirmed as met, and as of July 2026 no

independent evaluation of EagleEye's performance or ergonomics had been published

(DefenseScoop, 2026; GAO, 2026, as reported).

**The wreckage it must outrun is real.** In June 2026 the GAO reported that nearly 10,000

IVAS 1.0 and 1.1 units "do not meet soldiers' needs and will go into storage," with about 1.8

billion dollars spent, and the Army assessed IVAS 1.2 as unaffordable to produce at scale.

EagleEye is not entering an empty category; it is entering a graveyard with a famous name

on the gate (GAO, 2026).

**The glowing enemy behind the wall, as seen in viral videos: mostly rendered, not**

**recorded.** The circulating footage is dominated by CGI explainers presenting the end-state

vision with a confidence the hardware has not yet earned in public. The display concept is

real, the integration is demonstrated in simpler form, and the cinematic version is a target

render.

**The viral spec sheet: unverified.** The claims that EagleEye offers 200-degree vision, an

eight-microphone array, Starlink-linked compute, biometric monitoring, and drone-dropped

sensor pins trace to a single social-media CGI explainer and its copies, not to Anduril or the

defense press. Anduril's own published figure for EagleEye's digital night vision is an 84
degree field of view, with stereo thermal fusion and a 4K display (Anduril, via Road to VR,

2026). Grade the gap between 84 documented degrees and 200 viral ones as the current

honesty distance of the discourse.

**"Seeing through walls": false as physics, true as architecture.** The helmet has no X-ray.

If no sensor on the network can see the enemy, the visor shows nothing: no sensor, no

contact. The wall is not transparent; the team's eyes are simply on both sides of it. This is

also exactly how the game version works, since a wallhack shows you only what the state

contains.

**"Luckey invented it": false as stated, and the paper does not need it.** Through-wall

sensing is decades old. DARPA's Radar Scope, a handheld detector that sensed breathing

through 12 inches of concrete, was headed for Iraq in 2006 at about a thousand dollars a

unit. By 2015, at least 50 US law-enforcement agencies, the FBI and the US Marshals


among them, were quietly using the Range-R radar to detect movement through walls (USA

Today, 2015). The same year, MIT researchers reconstructed human silhouettes through

walls from Wi-Fi-class radio reflections, distinguishing 15 people at nearly 90 percent

accuracy (Adib et al., 2015). And American soldiers have fought from a shared digital

picture since 2003, when Blue Force Tracker broadcast vehicle positions every few minutes

and drew friendlies and enemies as icons on every screen in the formation; a captain in

Karbala credited it with basically eliminating fratricide (IEEE Spectrum, 2003). Its

descendants put the picture on a chest-mounted phone (Nett Warrior, more than 23,000

systems fielded since 2012). Military AR scholarship, including a 2022 _Military Review_

analysis, predates EagleEye entirely (Kallberg et al., 2022). The invention claim fails. The

integration claim, in §5, is the one that holds.

## 4. Where the analogy breaks
A paper that only celebrates the analogy would be an advertisement. The cheat and the system

differ in four load-bearing ways.


**Information quality.** The cheat reads truth. Lattice estimates: a track is a sensor's claim about the

world, carrying error, latency, and staleness, produced by machines that can be fooled, blinded, or

fed decoys. A wallhack outline is never a hallucination; a Lattice contact can be. The soldier's

version of the cheat carries an epistemic warning label the gamer's never needs, and Kallberg and

co-authors identified visualizing exactly that uncertainty as an open problem for battlefield AR in

2022.


**Cost and exposure.** The cheat is free and its user is safe on a couch. The system's state must be

manufactured by platforms and emitters that can be located, jammed, and killed. Every sensor

feeding the picture is also a signature. The network that removes the enemy's cover emits evidence

of its own existence.


**The anti-cheat war comes with it.** Games answer wallhacks with anti-cheat: occlusion checks,

detection, bans. Warfare's version is electronic warfare and deception: jam the links, spoof the

tracks, seed false contacts, and the shared picture becomes a liability, because a force trained to

trust the overlay can be aimed by whoever corrupts it. Kallberg's central question was whether an

AR system "losing full or partial functionality changes the system from a capability enhancement

into something that obstructs or prevents mission success." That is the anti-cheat problem stated in

staff-college language, four years before the helmet it now describes was unveiled.


**The human wearing it.** IVAS's Microsoft years produced a documented human-factors record: in

the Pentagon test office's summary, more than 80 percent of soldiers who experienced discomfort

had symptoms, headaches, eyestrain, nausea, within three hours; soldiers in early testing hit fewer

targets, more slowly, than with their existing equipment; the DoD Inspector General warned in


2022 that procuring without user acceptance risked wasting up to 21.88 billion dollars, the

production contract's ceiling (the Army's rebuttal, that the ceiling was a worst case and only about

2 percent of it had been used, was fair, and the GAO's 2026 figure of roughly 1.8 billion actually

spent settles the scale). A renderer that makes its wearer sick renders nothing. EagleEye's wager is

that a games-native designer, who spent a decade learning what heads tolerate, solves the

ergonomics a software giant could not. The wager is plausible, it is the most Luckey-specific claim

in the program, and as of this writing it is unproven by any published independent evaluation.

## 5. What is actually new
Strip the precedents away and three things remain that did not exist before this program.


First, **the completeness of the loop at squad scale.** Radar saw through a wall for a specialist

holding a box; Blue Force Tracker put icons on a screen in a vehicle; Nett Warrior put the map on a

phone on a chest. EagleEye's claim is the whole cheat stack, sense, fuse, render, in first person, at

floor-level precision inside buildings, for the individual rifleman, as standard kit. The Army is

paying for exactly that completeness: 159 million dollars of prototyping money against a

requirement written for company level and below.


Second, **the interface has come full circle, and the scholarship proves the first half of the trip.**

The heads-up display itself began as military technology, built to boost pilot performance in

tracking and targeting, and migrated into games, which is why game screens are called HUDs to

this day (Crogan, 2017). Games then spent thirty years elaborating that inheritance into a full visual

language: health bars, nameplates, marked contacts, shared team vision. EagleEye is that language

migrating back, cheat rendering included, into the helmets the HUD came from. The history of

games is now part of the history of warfare's instruments, and Luckey, Oculus founder, game

modder, the man who titled his own announcement "Turning Soldiers into Superheroes," is the

translator standing between the two traditions.


Third, **the asymmetry is the strategy.** A wallhack is banned in games because it destroys the

contest's premise that both sides face the same darkness. War has no referee and no such premise; it

has only the question of who builds the state and who is left playing honestly in the dark. Anduril's

future in warfare, the one in this paper's title, is the project of making that asymmetry permanent

and American: not a better rifle, but ownership of the layer that decides what can be seen.

## 6. Predictions
**P1. The downselect.** The SBMC program reaches its downselect and production award,

currently possible in fiscal 2028, with Anduril among the winners, and phase-two testing

begins on its stated schedule in early 2027. If the program instead dissolves into storage and


studies, the IVAS pattern, the thesis that the games-native approach fixed the execution

problem fails with it.

**P2. The countermeasure literature appears.** Within two years of any production award,

official or scholarly military writing will treat corruption of the shared picture (spoofed

tracks, jammed links, decoy contacts) as a named threat to helmeted forces: the anti-cheat

war arriving on schedule. If the picture's integrity is not being attacked in print by then, the

system was never important enough to attack.

**P3. The render gap closes or the claims get graded down.** The distance between today's

CGI explainers and recorded through-visor footage is the program's honesty metric. If, by

the production decision, public demonstration still consists of concept renders rather than

through-lens recordings of shared contacts drawn through occlusion, the cinematic claims

stay graded as marketing, permanently.


## 7. Conclusion
The formulation that prompted this paper came from watching the videos with a gamer's eye: if a

teammate sees an enemy behind a wall and you do not, he lights up behind the wall for you. That is

a wallhack, not as an insult and not as a metaphor, but as a description of an information

architecture: a manufactured world state, rendered past occlusion, in first person. Luckey did not

invent its parts, and this paper has graded that claim down wherever it appears, including in the

mouths of his own press releases, which prefer "superhuman." He did something rarer than

invention. He recognized a cheat as a specification, said so on a podcast in so many words ("I can

now see through the building, through the wall"), and is building it at national scale, with the

cheat's known counter, an arms race over the state's integrity, built into its future. Games spent

twenty years banning this. Armies are about to spend twenty years fielding it, and the side whose

state is truer wins the dark.

## References
Adib, F., Hsu, C.-Y., Mao, H., Katabi, D., Dina, F. (2015). "Capturing the Human Figure

Through a Wall." ACM SIGGRAPH Asia 2015 (RF-Capture); MIT News, 28 October 2015.

https://news.mit.edu/2015/wireless-x-ray-vision-could-power-virtual-reality-smart-homes
hollywood-1028

Anduril (2024). "Anduril Collaborates with Microsoft to Bring Lattice to the US Army's

IVAS Program." Press release, 20 September 2024 (reprinted by Soldier Systems Daily and

MarketForecast).


Anduril (2025a). "Anduril and Meta Team Up to Transform XR for the American Military."

Press release, 29 May 2025. https://www.anduril.com/news/anduril-and-meta-team-up-to
transform-xr-for-the-american-military

Anduril (2025b). "Anduril Awarded Contract to Redefine the Future of Mixed

Reality" (SBMC, $159 million). Press release, 8 September 2025. https://www.anduril.com/

news/anduril-awarded-contract-to-redefine-the-future-of-mixed-reality

Anduril (2025c). EagleEye unveiling release, AUSA, 13 October 2025 (reprinted by

ASDNews and Soldier Systems Daily).

Anduril (2026). EagleEye digital night vision specifications (84-degree field of view, stereo

thermal fusion, 4K display), company post quoted by Road to VR, May 2026. https://

roadtovr.com/anduril-eagleeyes-wide-fov-ar-night-vision/

Congressional Research Service (2025). "The Army's Integrated Visual Augmentation

System (IVAS): Background and Issues for Congress," IF13022 (novation approved 10 April

2025).

Crogan, P. (2017). "Videogames, War and Operational Aesthetics," in Bourke, J. (ed.), _For_

_War and Art: A Visual History of Modern Conflict_ . Reaktion Books.

DefenseScoop (2025). "Army makes $350M+ in awards for Soldier Borne Mission

Command effort." 8 September 2025. https://defensescoop.com/2025/09/08/army-sbmc
contract-awards-anduril-rivet-soldier-borne-mission-command/

DefenseScoop (2026). "Inside Anduril's push on the Soldier Borne Mission Command

program" (phase-one clarification; 75th Ranger Regiment testing; 170 phase-two prototypes;

possible FY2028 downselect). 17 August 2026. https://defensescoop.com/2026/08/17/

anduril-tech-soldier-borne-mission-command-program/

DOT&E (2023). FY2022 Annual Report, IVAS summary (performance and symptom

findings), January 2023.

DOT&E (2026). FY2025 Annual Report, Army/IVAS (novation, cancellation of IVAS

variants, SBMC designation). https://www.dote.osd.mil/Portals/97/pub/reports/FY2025/

army/2025ivas.pdf

DoD Office of Inspector General (2022). Audit of the Army's IVAS program (user

acceptance; up to $21.88 billion at risk), April 2022.

Elocarry (2026). "ESP Meaning in Gaming" (cheat explainer wiki; client-side data account).

https://elocarry.net/wiki/general/what-is-esp/

GAO (2026). GAO-26-109135, IVAS findings (nearly 10,000 units to storage; about $1.8

billion spent), June 2026, as reported by Military Times, 8 July 2026.

Heath, B. (2015). "New police radars can 'see' inside homes." USA Today, 20 January 2015

(Range-R: 50+ agencies, Marshals purchasing since 2012).

IEEE Spectrum (2003). "Who Goes There?" (FBCB2/Blue Force Tracker, Iraq, April 2003).


Kallberg, J., Beitelman, V., Mitsuoka, V., Pittman, J., Boyce, M. W., Arnold, T. W. (2022).

"The Tactical Considerations of Augmented and Mixed Reality Implementation." _Military_

_Review_, May-June 2022, pp. 105 ff.

Luckey, P. (2025). Interview, The Shawn Ryan Show, SRS #171, 14 February 2025

(wallhack passage; names above heads; "technomancers"). Machine transcript via Real

Alpha; wording may vary slightly from audio.

Luckey, P. (2025b). "Turning Soldiers into Superheroes." Blog post, 11 February 2025

(IVAS takeover announcement).

Miles, D. (2006). "New Device Will Sense Through Concrete Walls" (DARPA Radar Scope).

American Forces Press Service, via DVIDS.

Naderi, A. (2022). "Game Hacking, Part 1: Anti-Cheats, Engines, and How Cheats Actually

Work." 9 October 2022. https://alinaderiparizi.com/project/security/cracking/game-hacking/

2022/10/09/game-hacking-1-fundamentals.html

National Defense Magazine (2024). "Army Ponders Alternatives to Microsoft's Troubled AR

Goggles" (Lattice detects, IVAS alerts, soldier not involved in detection). September 2024.

TechCrunch (2025a). "Anduril takes control of Microsoft's $22B VR military headset

program." 11 February 2025. https://techcrunch.com/2025/02/11/anduril-takes-control-of
microsofts-22b-vr-military-headset-program/

TechCrunch (2025b). "Anduril's new EagleEye MR helmet sees Palmer Luckey return to his

VR roots." 13 October 2025. https://techcrunch.com/2025/10/13/andurils-new-eagleeye-mr
helmet-sees-palmer-luckey-return-to-his-vr-roots/

US Army ASC (2022). "The Big Picture" (Nett Warrior: 23,000+ systems since 2012). Army

AL&T, Fall 2022.



