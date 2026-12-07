---
title: A First Radius Estimate for the TESS Planet Candidate TOI 7642.01
authors: El Sayad, Abdelrahman
date: '2026-11-28'
zenodo_version: '1'
doi: 10.5281/zenodo.24622213
zenodo: https://doi.org/10.5281/zenodo.24622213
license: cc-by-4.0
pdf: papers/A_First_Radius_Estimate_for_the_TESS_Planet_Candidate_TOI_7642_01_24622213.pdf
markdown: papers/A_First_Radius_Estimate_for_the_TESS_Planet_Candidate_TOI_7642_01_24622213.md
record_id: '24622213'
---
# A First Radius Estimate for the TESS Planet** **Candidate TOI 7642.01
Abdelrahman El Sayad

## Abstract
The TESS candidate TOI 7642.01 (TIC 64334960) has a measured transit

depth in the NASA Exoplanet Archive's TESS Project Candidates table, but

no published radius; the table's radius field for this candidate is blank. From

the catalog transit depth of 4,203.9 parts per million and the host star radius

of 2.74927 solar radii, I derive a candidate radius of 0.1783 solar radii, equal

to 19.4 Earth radii or 1.73 Jupiter radii. If the candidate is a planet, it is an

inflated hot Jupiter on a 3.68 day orbit. To my knowledge, based on the

searches documented in Section 4, this is the first published radius estimate

for this candidate.

## 1. The target
TOI 7642.01 is a TESS Object of Interest, a transit signal flagged by the

TESS pipeline around the star TIC 64334960 (Ricker et al. 2015; Guerrero et

al. 2021). Its follow-up disposition in the Archive's TESS Project Candidates

table is PC, planet candidate, which means the signal has not been confirmed

as a planet and has not been retired as a false positive. The catalog values

used here, retrieved on 28 November 2026, are:

|Quantity|Value|
|---|---|
|Orbital period|3.6822842 days|
|Transit depth|4,203.9 ppm|
|Host star radius|2.74927 solar radii|
|Host star effective temperature|5,926 K|
|Planet radius|(blank in the catalog)|


The host is a Sun-like star that has begun to evolve and expand, at 2.75 times

the Sun's radius. The candidate's radius is the one missing number in its row,

and it is the number this note supplies.


## 2. Method
A transit blocks a fraction of the star's light equal to the ratio of the two disk

areas. Because area scales with the square of width, the planet's radius as a

fraction of the star's radius is the square root of the transit depth expressed as

a fraction:


R_p / R_star = sqrt(depth)


The computation, in full, is three steps:


1. Depth as a plain fraction: 4,203.9 / 1,000,000 = 0.0042039.

2. Square root: sqrt(0.0042039) = 0.06483748915. The transiting body is

about 6.5 percent as wide as its star.

3. Multiply by the star's radius: 0.06483748915 × 2.74927 =

0.17825576381 solar radii.

## 3. Result
The candidate's radius is **0.1783 solar radii**, which converts to **19.4 Earth**

**radii** (using 109 Earth radii per solar radius; full precision 19.4298782553)

or **1.73 Jupiter radii** (using 9.73 Jupiter radii per solar radius; full precision

1.73442858188).


If the candidate is a planet, it is a gas giant about 73 percent wider than

Jupiter, on a 3.68 day orbit around a hot, evolved star. A radius of 1.73 Jupiter

radii places it among the inflated hot Jupiters, which is consistent with

intense irradiation at that orbital distance swelling the planet's atmosphere.

## 4. Caveats and prior literature
Four caveats bound this estimate, and I state them plainly.


First, the candidate is unconfirmed. If the signal is produced by a grazing

eclipsing binary rather than a planet, the number derived here is the size of

whatever occults the star, not the size of a planet.


Second, the square root formula assumes the body crosses the center of a

uniformly bright stellar disk. A grazing transit path, or the limb darkening of

a real star, changes the inferred radius. A fit to the TESS light curve itself is

the proper next step and would supersede this estimate.


Third, the host star's radius carries its own uncertainty (Stassun et al. 2019),

and that uncertainty propagates directly into the planet's radius, since the

planet is measured only as a fraction of the star.


Fourth, the depth used here is the TESS pipeline value as cataloged by the

Archive. I did not refit the light curve, and I quote no formal uncertainty on

the result. The estimate should be read as a first approximation, not a

characterization.


On prior literature: on 28 November 2026 I searched arXiv under the

identifiers "TOI-7642", "7642.01", and "64334960" and found no preprint; I

queried the Archive's confirmed planets table and found no planet listed for

TIC 64334960; and I searched the indexed web under both the TOI and TIC

names and found no reference to this target. One index, SIMBAD, could not

be reached during the check; its coverage of the published literature overlaps

the sources searched. On that basis, and with that one gap named, I am not

aware of any previously published radius for this candidate.

## References
Guerrero, N. M., et al. (2021). The TESS Objects of Interest Catalog

from the TESS Prime Mission and the First Two Years of the Extended

Mission. _The Astrophysical Journal Supplement Series_, 254, 39.

NASA Exoplanet Archive (2026). TESS Project Candidates table,

record for TOI 7642.01. California Institute of Technology. Retrieved

28 November 2026, from exoplanetarchive.ipac.caltech.edu.

Ricker, G. R., et al. (2015). Transiting Exoplanet Survey Satellite

(TESS). _Journal of Astronomical Telescopes, Instruments, and_

_Systems_, 1, 014003.

Stassun, K. G., et al. (2019). The Revised TESS Input Catalog and

Candidate Target List. _The Astronomical Journal_, 158, 138.



