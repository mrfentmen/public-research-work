# Formalization 01: A Second Sentient Universe (Theory 8 of 8, canon draft v1)

DRAFT ONLY. NOT FOR DEPOSIT. NOT VERIFIED AS ORIGINAL. CANON DRAFT v1
for this theory.
Del must read this himself before any deposit or publication.
This is the first formalization draft for this theory in this repo.
There is no earlier repo draft for it to replace.

Why this file exists, and why it is numbered 01. When the theory count
was settled at seven on 2026-12-01, this theory was left out by
oversight. Del ruled on 2026-12-02 that the count is eight: A Second
Sentient Universe is a theory of his, and the Diagrams book is right
to seat it as Theory 8. The theory had no canon formalization because
it was uncounted. This file is that missing formalization, written as
its first round. The Diagrams book cites a "Formalization 02, canon
draft v2" for this theory as its source; that file is not in this
repo, and nothing in this repo depends on it. If it surfaces, this
draft should be checked against it.

What is folded into this first draft, as part of the text and not as
patches. One: the four gap fixes from Lapis's audit of the Diagrams
book (fix list items B13 to B16): the successive term proof that the
floor is increasing in N (section 5), the general derivation of the
p-star bounds (section 7), the concavity proof that heterogeneity
helps (section 10), and the Jensen proof that a shared cause only
hurts (section 11). Two: Del's addition on the floor rule, confirmed
by Del in his own words on 2026-12-02, placed in section 4. Three: the
corrections the book already carries against the paper and against
its own v1: the exponent is N - 1, not N; Y and the advanced count are
different counts and are not conflated; Falsifier 1 is p below p-star,
not lambda below ln 2. Fix IDs are from
~/workspace/diagrams-check/v8-fix-texts.md; the mapping is in
~/workspace/diagrams-check/canon-fix-mapping.md.

Provenance, stated plainly. This draft was built from the Diagrams
book's Theory 8 section (19 steps, Figures 22 to 24), which
formalizes the published paper step by step and quotes its claims,
and from the audit's live-checked numbers. It has since been
checked line by line against the published paper's text
(version 4, fetched through the Zenodo API), on 2026-12-02,
and the mismatches that check found are fixed in this draft:
the premises are now stated as the paper states them
(Premise 1's separation of vacuum states from actualised
universes, and Premise 2's actualisation assumption with its
measure problem caveat), the paper's section 4 factorisation
of p is carried in section 12, its section 6 is marked as an
extension beyond the core claim with its subset limit stated
in section 8, the expected further count is stated in the
paper's conditioned frame in section 6, and the novelty
status in section 14 now follows the paper's own report of
its 2026-11-18 prior art search instead of the book's
treatment of that check as undone. That check is recorded as
settled at Open O1 below. Nothing in the mathematics sections
depends on the paper's prose; every number here was checked
live in the audit, 2026-12-02.

Source paper: Del's Theory: A Counting Argument for a Second
Sentient Universe in the String Landscape, DOI
10.5281/zenodo.24462582.
This formalization is theory 8 of 8 in scope: 1 Collective
Manifestation, 2 Time Is the Bottleneck, 3 AI Revolution, 4 Why It
Will Never Be Good Enough, 5 Two Infinites, 6 UBI, 7 Connected
Universes, 8 A Second Sentient Universe. The other seven are not
covered here.

A note on shared symbols across the eight theories. Symbols do not
mean the same thing in every theory, and this file does not reuse a
symbol with a different meaning without saying so. p here is the
chance of sentience per universe, not price as in Theory 6. lambda
here is an expected count, not latency as in Theory 2. q here is the
chance a sentient universe is advanced, not clone quality as in
Theory 6 and not chain chance as in Theory 7. N here is a count of
universes, not the admitted infinity in Theory 5. A shared symbol
table across all eight formalizations is proposed in the
cross-theory pass, not yet adopted, and not yet extended to this
theory.

## 1. Symbols

| Symbol | Meaning | Kind |
|---|---|---|
| N | Total number of actualised universes, finite, at least 2 | Count |
| n | Other universes, n = N - 1 | Count |
| p | Probability that one given universe contains sentient life | Rate |
| p_j | Probability for universe j, when universes differ | Rate |
| p-bar | Mean of the p_j over the other universes | Rate |
| X | Number of further sentient universes, X ~ Binomial(n, p) | Count |
| Y | Total sentient universes in the conditioned model, Y = 1 + X | Count |
| Z | Total sentient universes in an unconditioned population, Z ~ Binomial(N, p) | Count |
| A | Number of advanced universes among the other universes | Count |
| q | Chance a sentient universe also produces an advanced civilisation | Rate |
| p-star | Exact threshold value of p where a second sentient universe is 50/50 | Threshold |
| lambda | Expected number of further sentient universes, lambda = (N - 1) p | Count |
| lambda_approx | The approximation N p, separately named, not lambda | Count |
| theta | A shared cause acting on all universes at once | Variable |

One symbol correction against the book. The book's Step 10 uses Z
for the count of advanced universes among the others, and its
Step 12 uses Z again for the unconditioned sentient count. Those are
different counts. This file follows the book's own key sheet: Z is
the unconditioned sentient count, and the advanced count among the
others is A. The book's Step 1 correction is also kept: v1 of the
book defined Y two ways at once, as 1 + X and as Binomial. That was
wrong. The Binomial count is X, and Y is 1 + X.

## 2. The two questions, kept separate from the start

This theory answers two different questions, and its two headline
numbers belong one to each. They must never be quoted for each
other. This section states both before any mathematics, because
every later section belongs to one question or the other.

Question 1, the conditioned question, the paper's question. Our
universe is sentient; that is given. What is the chance that at
least one other universe is sentient? Model: Y = 1 + X, with
X ~ Binomial(N - 1, p). The answer at the floor p = 1/N tends to
1 - e^{-1} = 0.63212, about 63 percent, as N grows. Sections 3 to 8
and 10 to 11 are about this question.

Question 2, the unconditioned question. Take an unselected
population of N universes. Given that at least one of them is
sentient, what is the chance that at least two are? Model:
Z ~ Binomial(N, p), and the answer is Pr(Z at least 2 given
Z at least 1), which tends to 0.418, about 42 percent, as N grows
at the floor. Section 9 is about this question, and only section 9.

The two numbers differ because the second question reweights the
population toward worlds where sentience is rare: conditioning on
at least one success, in a population nobody selected, is not the
same as being handed one known success, ours. Neither number is
observational evidence that another sentient universe exists. Both
are conditional on the assumptions in section 12, independence
above all.

Status: Definition. This separation is the book's Figure 24 point,
and it is the first thing this file wants to make unmistakable.

## 3. The setup and the floor formula

Definition 1 (setup). Let N be the number of universes, at least 2.
The paper evaluates the claim at the string landscape scale,
N around 10^500, finite. One distinction from the paper's
Premise 1 is carried here because everything counts on it: the
landscape's roughly 10^500 is a count of distinct vacuum states,
and a vacuum state is a possible set of physical laws and
constants, not a universe in itself. N counts actualised
universes, the real domains a mechanism such as eternal
inflation produces. Whether N is larger or smaller than the
vacuum count is not known, and the argument does not need it to
be either: it is stated for any finite N and evaluated at the
landscape scale. Let p be the probability that any given
universe contains sentient life, the same p for every universe, in
(0, 1]. Universe 1, ours, is given as containing sentient life.
Write X for the number of the other N - 1 universes that contain
sentient life, and Y = 1 + X for the total count of sentient
universes in this conditioned model. Then:

X ~ Binomial(N - 1, p), Y = 1 + X.

Status: Definition. The same-p clause is part of the paper's
Assumption (the floor), stated in section 12 as Assumption 2;
section 10 shows it can be relaxed, because heterogeneity
only helps. Independence between universes is a separate
assumption, and it is load bearing: section 11.

Definition 2 (the floor probability). Let P = Pr(Y at least 2), the
probability that at least one more universe, beyond the first,
contains sentient life. Since Y at least 2 exactly when X at least 1:

P = Pr(X at least 1) = 1 - (1 - p)^{N - 1}.

What it means: X = 0 means none of the other N - 1 universes
contains sentient life, and that has probability (1 - p)^{N - 1}.
So at least one more has probability 1 minus that. The exponent is
N - 1, not N, because the first universe is already known sentient
and is not a trial. The floor is a lower bound: the probability of
a second sentient universe is at least P, and P is what the formula
computes, at whatever p is inserted.

Status: Definition, and the formula is arithmetic from Definition 1.

## 4. Del's addition: the claim does not need 10^500

The paper evaluates the claim at the landscape scale. Del's
addition, confirmed by Del in his own words on 2026-12-02, is that
the claim does not need that scale. The confirmed wording, quoted
exactly:

"The theory does not need 10^500. Whatever the true number of
universes N turns out to be, set the chance per universe at
p = 1/N. The chance of at least one other sentient universe is
then 50% at the smallest case, N = 2, and climbs toward 63.21% as
N grows. N is the true total, not the number we have found. The
rule p = 1/N is my proposed assumption, not a measurement."

What the addition changes and what it does not. It changes the
framing: string theory could be false, and the counting argument
would still stand, as long as universes are real and their true
total is finite. The floor rule p = 1/N is defined for every finite
N at least 2, and section 5 tabulates it from the smallest case
upward. It does not change any formula: the book already contains
the p = 1/N floor (its Figure 23 and Step 4), so the addition is a
framing passage, not a new rule. Two qualifications are part of the
addition and are not to be dropped when it is quoted. First, N is
the true total number of universes, not the number we have found:
discovering one other universe would prove there are at least two,
not that there are exactly two. Second, p = 1/N is Del's proposed
assumption, not a measurement: it spreads one unit of sentience
evenly across the population, on the ground that we know one
universe is sentient, ours. If the rule is wrong, the floor numbers
are wrong with it.

Status: Del's addition, confirmed 2026-12-02, recorded in
~/workspace/diagrams-check/audit-log.md. Placement of the addition
in the published paper (new version of the record, its own record,
or the book's Theory 8 section) is Del's call, not made in this
file. This file carries it because the canon is where the theory's
current statement lives.

## 5. The floor values, the limit, and the proof that the floor rises

Definition 3 (the floor). The floor is the smallest probability the
paper allows, p = 1/N. At the floor:

P_floor(N) = 1 - (1 - 1/N)^{N - 1}.

Math result 1 (floor values and limit, checked live 2026-12-02).
At the floor:

N = 2: 0.5 exactly (1/2)
N = 3: 0.5555555555555555 (5/9)
N = 4: 0.578125 (37/64)
N = 5: 0.5904 (369/625)
N = 10: 0.612579511
N = 100: 0.6302703623502736
N = 1000: 0.6319365117407771
N = 1,000,000: 0.6321203748993084

and as N grows the floor settles at:

limit of P_floor(N) = 1 - e^{-1} = 0.6321205588285577, about 0.632.

What it means: with 100 universes and a 1 in 100 chance each, the
chance of a second sentient universe is about 63 percent. The floor
does not go to 1 as N grows. It settles at about 0.632. That is the
point of the paper: even the smallest allowed probability, spread
over a huge number of universes, gives a better than even chance of
a second sentient universe, and the chance stops growing at about
63 percent. Two cautions the book's Figure 23 states and this file
keeps. At N = 2 the floor is exactly 0.5, and at N = 3 it is 0.5556,
so "comfortably above one half" holds only asymptotically, not at
small N. And the N = 10 value is 0.612579511, not 0.6513: the v1
live check used exponent 10 instead of N - 1 = 9. The exponent is
N - 1, Definition 2.

Status: Math result, values checked live in the audit.

Math result 2 (the floor is increasing in N, with the proof). The
floor P_floor(N) is strictly increasing in N, for N at least 2:

P(2) = 0.5 < P(3) = 0.5556 < P(10) = 0.6126 < P(100) = 0.6303
< 0.63212.

The proof is a successive term comparison, and it is shown here.
(This is fix B13, folded in: the book asserted the increase from
five values; the argument below is what earns the claim.) Write
a_N = (1 - 1/N)^{N - 1}, so the floor is P = 1 - a_N, and showing
the floor increases is showing a_N decreases. Take logarithms:
ln a_N = (N - 1) ln(1 - 1/N) = -(N - 1) ln(1 + 1/(N - 1)). Set
h(x) = x ln(1 + 1/x) for x at least 1, so ln a_N = -h(N - 1), and
a_N decreases exactly when h increases from one whole number to
the next. It does increase: h'(x) = ln(1 + 1/x) - 1/(x + 1), and
the standard inequality ln(1 + t) > t/(1 + t) for t > 0, applied at
t = 1/x, gives ln(1 + 1/x) > (1/x)/(1 + 1/x) = 1/(x + 1), so
h'(x) > 0. Hence h(N) > h(N - 1) for every N at least 2, so
a_{N + 1} < a_N, and the floor P = 1 - a_N is strictly increasing
in N. The same family of inequalities gives the ceiling:
ln(1 + t) < t gives h(x) < x times (1/x) = 1, so ln a_N > -1,
a_N > e^{-1}, and the floor stays below 1 - e^{-1} = 0.63212,
settling there from below as h climbs toward 1. Checked values of
h: h(1) = 0.6931, h(2) = 0.8109, h(9) = 0.9482, h(99) = 0.9950,
increasing toward 1, matching a_2 = 0.5, a_3 = 0.4444,
a_4 = 0.4219, a_5 = 0.4096, a_10 = 0.3874, each below the one
before.

What it means: more universes can only help. The floor rises with
N and settles at 0.63212 from below. The floor is a lower bound, so
the true probability, with p above the floor, is at least this
high.

Status: Math result, proved above, values checked live in the
audit.

## 6. The expectation at the floor

Math result 3 (expectation). The expected number of sentient
universes in the conditioned model is E[Y] = 1 + (N - 1) p. At the
floor p = 1/N:

E[Y] = 1 + (N - 1)/N = 2 - 1/N.

At N = 100: E[Y] = 1.99.

The expected number of further sentient universes, the part
beyond the known first one, is E[X] = (N - 1) p, which is
lambda, the expected count named in section 1. At the floor
it is (N - 1)/N, just under one. The paper states both counts
in this conditioned frame (its version 4 correction): further
just under one, total just under two. Stating the expectation
unconditionally, as N p, would be the pre correction wording
and is not used here.

What it means: the expected number of sentient universes, counting
the known first one, is just under 2 at the floor, for every N.
That is consistent with a 63 percent chance of at least a second
one: most of the time there is exactly one more, and sometimes
there are several, and the average is just under 2. The
expectation is not the probability, and it does not replace
Math result 1.

Status: Math result, from Definition 1.

## 7. The threshold p-star, its bounds, and the corrected falsifier

Definition 4 (p-star). Let p-star be the smallest p that makes P
exactly one half, Pr(Y at least 2) = 0.5. Solving
1 - (1 - p-star)^{N - 1} = 0.5 gives:

p-star = 1 - 2^{-1/(N - 1)}.

At N = 100: p-star = 0.006977033367622565. At N = 3:
p-star = 1 - 2^{-1/2} = 0.2928932188134524. At N = 2: p-star = 0.5.

What it means: p-star is the break even probability. Below it, a
second sentient universe is less likely than not. Above it, more
likely than not. At N = 100, p-star = 0.006977, about 0.007. That
is below the floor p = 0.01, so at the floor the probability is
already above one half, which is why Math result 1 gives 0.63.

Status: Definition, values checked live in the audit.

Math result 4 (the p-star bounds, with the derivation). For every
N at least 2:

ln 2 / N < p-star < ln 2 / (N - 1),

where ln 2 = 0.6931471805599453. At N = 100:
0.006931471805599453 < 0.006977033367622565 < 0.00700148667232268.

The bounds are derived here, not only checked at N = 100. (This is
fix B14, folded in.) Write m = N - 1. By Definition 4, p-star
satisfies (1 - p-star)^m = 1/2, so -ln(1 - p-star) = (ln 2)/m. For
0 < y < 1, -ln(1 - y) is the integral of 1/(1 - s) from s = 0 to
s = y, and the integrand lies between 1 and 1/(1 - y) on that
range, so:

y < -ln(1 - y) < y/(1 - y).

Apply this at y = p-star. The left hand inequality gives
p-star < (ln 2)/m = ln 2/(N - 1), the upper bound. The right hand
inequality gives (ln 2)/m < p-star/(1 - p-star), so
(ln 2)(1 - p-star) < m times p-star, so ln 2 < p-star (m + ln 2),
so p-star > (ln 2)/(m + ln 2), and since ln 2 < 1,
p-star > (ln 2)/(m + 1) = ln 2/N, the lower bound. So the sandwich
holds for every N at least 2, and the N = 100 instance above is
one case of the bounds, not their proof.

What it means: p-star is close to ln 2/(N - 1) for large N, good
to within about 1 percent at N = 100. A version control point the
book flags and this file keeps: the paper's section 4 wording,
"holds while p stays above ln 2/N", states the lower bound as if
it were the threshold. That is a version control error in the
paper. The exact statement is p > p-star, with
p-star approximately ln 2/(N - 1).

Status: Math result, proved above, values checked live in the
audit.

Math result 5 (the ln 2/N check). Take p = ln 2/N. At N = 100,
p = 0.006931471805599453, and:

P = 1 - (1 - 0.006931471805599453)^{99} = 0.4977237432657843,
about 0.498.

What it means: at p = ln 2/N, the probability is just below one
half, 0.4977, because ln 2/N is just below p-star. That is the
check that the approximation in Math result 4 is on the right
side: ln 2/N is a lower bound for p-star, not p-star itself.

Status: Math result, checked live in the audit.

Falsifier 1, corrected (the exact break even condition). The
paper's headline fails exactly when P < 0.5, which is exactly when
p < p-star. It is not equivalent to lambda < ln 2, where
lambda = (N - 1) p, the one definition used throughout this file.
At finite N, lambda > ln 2 is sufficient for P > 1/2, not
necessary. Counterexample, checked live in the audit: N = 100,
p = 0.00699, lambda = 99 times 0.00699 = 0.69201, below
ln 2 = 0.693147, yet P = 1 - (1 - 0.00699)^{99} =
0.5006459445796849, above one half. So lambda < ln 2 does not
imply P < 1/2 at finite N, and any "equivalently lambda < ln 2"
wording is wrong. (The earlier book build wrote lambda = 0.699 in
this counterexample, using N p instead of (N - 1) p. 0.699 is
lambda_approx = N p, a separately named approximation, not
lambda.) The exact falsifier is p < p-star, Definition 4.

Status: Math result, counterexample checked live in the audit.

## 8. Advanced universes: the q condition

Status of this section, from the paper. This is the paper's
section 6, and the paper marks it as an extension: it is not
part of the claim stated in its section 1, and nothing in it
is needed for that claim to stand. It is carried here under
the same mark. The core claim is about existence only and
fixes nothing about how advanced another sentient civilisation
would be.

Definition 5 (advanced count). Let q be the probability that a
sentient universe is advanced, q = Pr(advanced given sentient).
Let A be the count of advanced universes among the N - 1 others.
Then A ~ Binomial(N - 1, p q), and the probability of at least one
advanced universe beyond the first is:

Pr(A at least 1) = 1 - (1 - p q)^{N - 1}.

What it means: A is a new Binomial count, separate from Y in
section 3. Y counts sentient universes. A counts advanced ones.
The two counts must not be confused: v1 of the book used one
letter for both, and that was wrong. q is a conditional
probability, the chance a sentient universe is advanced, not the
chance a universe is advanced outright. The product p q is the
chance a given other universe is both sentient and advanced.

One limit the paper states plainly and this file keeps: no
level of advancement can be more likely than sentience itself,
because every advanced civilisation is also a sentient one.
The universes containing a civilisation at any given level
are a subset of the universes containing sentience, never a
larger set, so Pr(A at least 1) is at most Pr(X at least 1).
What the extension supports is variety, not ranking.

Status: Definition.

Math result 6 (the conditional limit). At the floor p = 1/N, as N
grows, the conditional probability settles toward a limit. Write
lambda = (N - 1) p, the one definition used throughout this file.
At the floor, lambda = (N - 1)/N, which tends to 1 as N grows. The
convenient approximation lambda_approx = N p is 1 exactly at the
floor, and differs from lambda by p alone. Then:

limit of 1 - (1 - p q)^{N - 1} = 1 - e^{-lambda q}, and as
lambda tends to 1: 1 - e^{-q}.

What it means: the limit depends on q. At q = 0.5 and lambda
tending to 1, the limit is 1 - e^{-0.5} = 0.3934693402873666. At
q = 1, the limit is 1 - e^{-1} = 0.6321205588285577, which is
Math result 1's limit again, because every sentient universe is
advanced. At q = 0, the limit is 0. The conditional probability
does not stay above one half for small q.

Status: Math result, values checked live in the audit.

Worked example, checked live in the audit. Take p = 0.01,
q = 0.5, N = 100. Then p q = 0.005, and:

Pr(A at least 1) = 1 - (1 - 0.005)^{99} = 1 - 0.995^{99}
= 0.3911854909640925, about 0.39.

What it means: with 100 universes, a 1 in 100 chance of sentient
life each, and a 1 in 2 chance a sentient universe is advanced,
the chance of at least one advanced universe beyond the first is
about 39 percent. That is below one half, because q = 0.5 halves
the effective probability.

Math result 7 (the q condition). For the conditional probability
to exceed one half, the exact condition is p q > p-star,
Definition 4 with p q in place of p. At the floor, q must exceed
0.6977033367622565 at N = 100, tending to ln 2 = 0.693147 as N
grows. The Poisson approximation, lambda q > ln 2, gives
q > 0.700148667232268 at N = 100, close to the exact value but
not exact.

What it means: the paper's own framing is the product: it is
p times q that has to clear the threshold, not either factor
alone. Away from the floor that is generous, because the
threshold ln 2/N is tiny at the landscape scale, so a very
small q can clear the bar when p sits far enough above its
floor to carry the product. At the floor itself there is no
such room: lambda is fixed near 1, so q alone must exceed
about ln 2. An earlier draft of the book said "even a very
small q clears the bar because N is so large" without the
product condition, and as a statement about the floor that
was a non sequitur. With q = 0.001, p would need to be about
693 times the floor, p approximately 693/N, to clear the bar.
A small q needs a large p to compensate, and the floor does
not provide it.

Status: Math result, values checked live in the audit.

## 9. The other question: the 42 percent

This section is about Question 2 of section 2, and nothing in it
is to be quoted as an answer to Question 1.

Math result 8 (the unconditioned conditional). Let Z be the total
count of sentient universes in an unconditioned population of N
universes, Z ~ Binomial(N, p), at the floor p = 1/N. Then:

limit of Pr(Z at least 2 given Z at least 1) = 0.41802329313067355,
about 0.418, as N grows.

At N = 100 the value is 0.41680047466100545.

What it means: this is NOT the chance of a second sentient
universe given that the first is sentient. That is the 63 percent
question, Math result 1: given that our universe has sentient
life, what is the chance another universe does too? This is a
different question: given that at least one universe in an
unselected population has sentient life, what is the chance at
least two do? Here Z counts sentient universes in the whole
unconditioned population, and the conditioning is Z at least 1,
not "our universe is sentient". Its limit is 0.418, below one
half. The two conditional limits in this file, 0.393 at q = 0.5
in Math result 6 and 0.418 here, are not the same quantity, and
neither is the floor in Math result 1. A plain language point the
book flags and this file keeps: the paper's headline phrasing,
"intelligent life probably exists", drops the conditioning and
swaps "sentient" for "intelligent". The headline should carry the
conditioning and the paper's own word, sentient.

Status: Math result, values checked live in the audit.

## 10. Heterogeneity helps

Math result 9 (heterogeneity, with the proof). Let p_j be the
probability that universe j contains sentient life, different for
different universes, with mean p-bar = (1/n) times the sum of the
p_j. Let n = N - 1 be the number of other universes. Then:

1 - product over j of (1 - p_j) is at least 1 - (1 - p-bar)^n.

The inequality is proved here, and the proof replaces the spot
check as the ground of the claim. (This is fix B15, folded in.)
The function phi(p) = ln(1 - p) is concave on [0, 1), since its
second derivative is -1/(1 - p)^2, below zero. Concavity gives,
for the average over the n universes: the average of the values
is at most the value at the average,
(1/n) sum of ln(1 - p_j) is at most ln(1 - p-bar). Multiply by n
and exponentiate: product of (1 - p_j) is at most (1 - p-bar)^n.
Subtracting both sides from 1 gives the displayed inequality.
This is the arithmetic mean geometric mean inequality applied to
the factors 1 - p_j, written in logarithmic form.

The paper builds the mildest form of this into its Assumption
itself: the landscape's vacua differ in physical law, in some
of them sentience is impossible by construction, a local p of
zero, and p as the paper uses it is the frequency across
realised vacua, with that heterogeneity inside the average,
not a claim that every universe carries the same chance. The
result above is the general form of that caveat.

Worked examples, checked live in the audit. First: p = (0, 0.5)
against mean 0.25 gives 1 - (1 - 0)(1 - 0.5) = 0.5, against the
homogeneous 1 - (1 - 0.25)^2 = 1 - 0.5625 = 0.4375. Second:
p = (0.1, 0.5, 0.9), mean 0.5, gives the product
(0.9)(0.5)(0.1) = 0.045, below (0.5)^3 = 0.125, so the
heterogeneous chance 0.955 is above the homogeneous 0.875.

What it means: heterogeneity helps. Spreading the same average
probability unevenly across universes can only raise the chance
of at least one success, never lower it. The homogeneous model is
therefore a lower bound, not an overestimate. This is Option B in
the book, adopted there in v2: the same-p clause of Definition 1
can be relaxed from an assumption to a result, because
heterogeneity only helps. The book's 20,000 case spot check,
0 violations, stands as a spot check. The proof is the concavity
argument, and the homogeneous model is a lower bound by proof,
not by sampling.

Status: Math result, proved above, values checked live in the
audit.

## 11. A shared cause only hurts, and the independence free bound

Math result 10 (shared cause, with the proof). If the universes
share a common cause, their probabilities are correlated, and the
chance of at least one success can fall. The general claim is
proved by Jensen's inequality. (This is fix B16, folded in.) Let
theta be a shared cause with mean E[theta] = p, and suppose that,
given theta, the n other universes are independent, each with
probability theta of containing sentient life. The chance of no
success is then E[(1 - theta)^n]. The function
x maps to (1 - x)^n is convex on [0, 1] for n at least 1, since
its second derivative, n(n - 1)(1 - x)^{n - 2}, is at or above
zero. Jensen's inequality gives:

E[(1 - theta)^n] is at least (1 - E[theta])^n = (1 - p)^n.

So the chance of at least one success under the shared cause,
1 - E[(1 - theta)^n], is at or below the independent chance at
the same mean, 1 - (1 - p)^n, with equality only when theta is
constant, which is no shared cause at all. A shared cause can
only lower the chance, never raise it, under two provisos, now
stated: the comparison is at the same mean p, and the universes
are independent given theta. Spot check of the Jensen step:
theta = 0.25 or 0.75 with equal probability, n = 3, gives
E[(1 - theta)^3] = 0.5 times (0.75^3 + 0.25^3) = 0.21875,
against (1 - 0.5)^3 = 0.125, and 0.21875 is at least 0.125 as
required.

Worked example, checked live in the audit. Let theta take value 0
or 2/N with equal probability. At N = 100, theta = 0 or 0.02, and:

P = 0.5 times 0 + 0.5 times (1 - 0.98^{99})
= 0.43233696127818727, about 0.43.

What it means: with a shared cause, half the time nothing is
possible, theta = 0, and half the time the probability is
1 - 0.98^{99} = 0.8646739225563745. The average is 0.43, below the
floor 0.63. The two point example is the extreme case of the
Jensen result: half the weight sits at theta = 0, where nothing
is possible, which is why its average falls so far below the
floor. The guaranteed minimum, with a shared cause that can be
zero, is about 10^{-500} at the landscape scale, essentially
zero. So the floor in Math result 1 depends on independence, or
at least on the absence of a shared cause that can switch
everything off at once. That dependence is stated plainly here,
not hidden.

Status: Math result, proved above, values checked live in the
audit.

Math result 11 (the independence free bound). Without assuming
independence, the probability of a second sentient universe is
bounded only by the union bound and the single universe
probability:

p is at most Pr(Y at least 2), which is at most 1 - p.

At N = 100, p = 0.01: 0.01 at most Pr(Y at least 2) at most 0.99.

What it means: without independence, all that can be said is
that the probability is at least p = 0.01 and at most
1 - p = 0.99. That interval is nearly useless, which is why the
paper assumes independence. The assumption is doing the work,
and it must be stated as an assumption, not smuggled in as a
fact. The bound is a Math result, and its width is the point:
independence is load bearing.

Status: Math result.

## 12. What the claim rests on

Assumption 1 (finite total, and actualisation). N is finite.
The paper evaluates at the landscape scale, N around 10^500.
Del's addition, section 4, removes the dependence on that scale:
any finite N at least 2 runs the same argument, with the floor
read off Math result 1's table. The finiteness rests on the
paper's Premise 2, stated here because the claim rests on it:
a mechanism such as eternal inflation is assumed to actualise
a large portion of the landscape's possibilities as real
universes, rather than leaving them as unused entries in a
catalogue; without actualisation there is no population to
count over. The actualised count is not measured. Some
actualisation mechanisms, eternal inflation among them, are
usually described with unbounded counts and measure problems
rather than a fixed finite N, and how an unbounded
inflationary process is to be counted at all is an open
problem in the field. The paper assumes a finite actualised
population rather than solving that problem, and states every
threshold in terms of N, so a reader who holds a different
finite count can substitute it throughout.

Assumption 2 (the floor rule). p is at least 1/N, with p = 1/N
itself Del's proposed assumption, not a measurement, section 4.
Every floor number in this file is conditional on this rule. If
p is below p-star, the headline fails, section 7.

Assumption 3 (independence, load bearing). The other universes'
sentience is independent, or at least not subject to a shared
cause that can switch everything off at once. Sections 10 and 11
bound the two ways this can move: heterogeneity under
independence only helps; a shared cause only hurts, and without
independence the honest interval is [p, 1 - p], nearly the whole
range. Independence is the theory's load bearing assumption, and
p is unmeasured and possibly unmeasurable. That is the theory's
open weak point, stated in the book's key sheet and kept here.

Arguing about p (from the paper's section 4). One way the paper
offers to argue about the Assumption without pretending to
measure p is to factor it, in the style of Gleiser (2010): the
share of actualised universes whose physics permits complex
chemistry, times the share of those where life arises, times
the share of those where life becomes sentient. The counting
claim needs only the product. A critic who wants to defeat
the claim can point to the factor they believe drags the
product below the floor; a defender can answer factor by
factor. The factors are as unmeasured as p itself. The paper
offers the split as a way to argue about the Assumption, not
as evidence for it.

What is NOT assumed. That any other universe has been observed.
No number in this file is observational evidence that another
sentient universe exists. The 63 percent is the paper's claim,
conditioned on our universe being sentient and on Assumptions 1
to 3. The 42 percent is a different question, section 9, and
neither is to be quoted for the other.

## 13. Falsifiers

1. p below p-star. If the chance of sentience per universe is
below the exact threshold of Definition 4, then P < 0.5 and the
headline claim fails. The exact form is p < p-star, not
lambda < ln 2, section 7.
2. A shared cause that can be zero. If universes share a common
cause with a real chance of switching sentience off everywhere
at once, the floor collapses toward zero, section 11, and the
63 percent does not survive.
3. N = 1. If ours is the only universe, there is no second one,
and the counting argument has nothing to count. The argument
needs N at least 2, and Del's addition needs only that much.

## 14. What is a result, and what is classification

Argument 1 (classification). The claim that the counting argument
is a new kind of argument, a counting argument for a second
sentient universe, is classification, not mathematics. The
mathematics is sections 3 to 11. Calling it a counting argument,
and calling it new, is a claim about where it sits in the
literature, and that claim rests on a literature check, not a
calculation. The paper carried that check out, and this file
follows the paper's report of it, not the book's treatment of
the question as still undone. On 2026-11-18 the paper's author
ran a structured search for any existing name for this exact
claim, across the anthropic and landscape literature named in
the paper's section 5, and found none: the literature's
standard move stops at one life bearing universe and explains
our observation. Two neighbours surfaced in a post publication
review the same day and are recorded in the paper in the open:
Gleiser (2010), a Drake style equation for the multiverse,
which draws no threshold conclusion about a second instance
given a first; and Stoustrup, Schiøler and Hjorth (2024), a
statistical model of a finite multiverse whose question is
hypothesis testing under observer bias, not this one. Neither
states the paper's claim. The paper's own caveat stands and is
kept here: the search is a report of a search, not a proof of
absence; books were checked through papers, descriptions, and
contents rather than page by page, and a passing formulation
in an unchecked text cannot be excluded. If a prior statement
of the claim under another name is produced, the paper should
be read as a restatement and naming, not a first discovery.
The mathematics stands or falls on its own, whatever the
classification.

Status: Argument, classification. The literature check is done
and reported in the paper (2026-11-18); what remains open is
only the paper's standing caveat, O4 below.

## 15. Open items

| ID | Item | What closes it |
|---|---|---|
| O1 | Settled 2026-12-02: this draft checked line by line against the published paper's text (version 4) | Closed. The premises, the threshold and expectation wording, the section 4 factorisation, the section 6 extension mark, and the novelty status now follow the paper; the fixes are listed in the provenance note at the head of this file |
| O2 | p unmeasured, possibly unmeasurable | Nothing known; the theory's open weak point, stated not solved |
| O3 | Independence unverified; a shared cause cannot be ruled out | Nothing known; the bound without it is section 11, Math result 11 |
| O4 | Novelty of the "counting argument" classification | The paper's 2026-11-18 search found no prior name; open only in the paper's own sense, that a passing formulation in an unchecked text cannot be excluded, section 14 |
| O5 | Placement of Del's p = 1/N addition in the published record | Del's call: new version of DOI 10.5281/zenodo.24462582, its own record, or the book's Theory 8 section |
| O6 | The book's cited source, "Formalization 02, canon draft v2" for this theory, is not in this repo | The file surfacing, or Lyra confirming where it is held; this draft checked against it if it does |
| O7 | Shared symbol table not extended to Theory 8 | The cross-theory pass adopting a table for eight theories |

## 16. Draft choices, not settled, for Del to confirm or change

1. This file is numbered Formalization 01 for this theory, the
repo's first round, even though the book cites a Formalization 02
held outside the repo. If that file is the real canon, this draft
is a rebuild and should be renumbered when the two are reconciled.
2. The advanced count among the others is named A here, where the
book's Step 10 names it Z and its Step 12 reuses Z for the
unconditioned count. One letter per count is this file's choice.
3. Del's addition is carried as a section of the canon (section 4)
ahead of any decision on placing it in the published paper, O5.
4. The headline separation of section 2 is stated before the
mathematics, not after it. The book makes the same point at
Figure 24, after the formulas. This file fronts it, because the
63 and the 42 being quoted for each other is the theory's most
likely misreading.

## 17. References, to complete

- Del's Theory: A Counting Argument for a Second Sentient Universe
in the String Landscape. Abdelrahman El Sayad. Version 4,
2026-11-20; first published 2026-11-18. DOI
10.5281/zenodo.24462582. The source paper; this file was
checked line by line against its version 4 text on 2026-12-02
(Open O1, settled).
- Diagrams for the Formulas, build v7, Theory 8 section (19 steps,
Figures 22 to 24) and key sheet. The formalization this draft is
built from, with its corrections to the paper and to its own v1
carried in.
- Lapis's audit of the Diagrams book, 2026-12-02: formulation log
and v8 fix texts (~/workspace/diagrams-check/), items B13 to B16
folded into sections 5, 7, 10 and 11 of this file; arithmetic
audit batches 1 to 3 for the live-checked values.
- Del's addition, confirmed wording recorded 2026-12-02 in
~/workspace/diagrams-check/audit-log.md, carried in section 4.
