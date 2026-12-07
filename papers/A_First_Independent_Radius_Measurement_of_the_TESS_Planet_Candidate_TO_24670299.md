---
title: A First Independent Radius Measurement of the TESS Planet Candidate TOI-6599.01
authors: El Sayad, Abdelrahman
date: '2026-11-30'
zenodo_version: '1'
doi: 10.5281/zenodo.24670299
zenodo: https://doi.org/10.5281/zenodo.24670299
license: cc-by-4.0
pdf: papers/A_First_Independent_Radius_Measurement_of_the_TESS_Planet_Candidate_TO_24670299.pdf
markdown: papers/A_First_Independent_Radius_Measurement_of_the_TESS_Planet_Candidate_TO_24670299.md
record_id: '24670299'
---
# A First Independent Radius Measurement of the TESS** **Planet Candidate TOI-6599.01
Abdelrahman El Sayad ORCID: 0009-0006-9212-700X

## Abstract
TOI-6599.01 is an unconfirmed planet candidate orbiting the M dwarf TIC 166145361, about 16.9

parsecs (55 light-years) away. No radius measurement for it has been published; the only radius in

existence is the TESS pipeline's automatic estimate of 1.037 Earth radii, which rests on a fitted

transit depth that has never been independently checked. The candidate's catalog headline depth,

2,594.7 parts per million, does not agree with that estimate: combined with the catalog stellar

radius it implies 1.123 Earth radii, 8.3% larger. I measured the transit depth directly from the public

TESS photometry (SPOC light curves from Sectors 11, 38, 64, 101, and 102, 78,914 points,

roughly 60 transits). Folding on the catalog ephemeris fails: the catalog period is too long by about

18 seconds per orbit, which over the 2019 to 2026 baseline smears the transits across the fold. A

box least squares search of the data itself gives a period of 2.2057053 days, on which the transits

stack cleanly. The measured depth is about 2,300 ppm, giving a radius of about 1.06 Earth radii

(window-dependent range 1.02 to 1.07). The independent measurement sides with the pipeline's

fitted depth (implied depth about 2,212 ppm) against the catalog's headline depth, and stands as the

first published measurement of this candidate's size.

## 1. The target
TOI-6599.01 was flagged by the TESS pipeline as a planet candidate (disposition PC) around TIC

166145361, an M dwarf with an effective temperature of 3,087 K and a catalog radius of 0.20210

solar radii, at a distance of about 16.9 parsecs. Its orbital period is about 2.206 days. As of this

writing the candidate has no entry in the NASA Exoplanet Archive's confirmed-planets tables and

no published radius measurement in the literature; a search of the literature finds it mentioned only

as a candidate in a flare catalog of its host star. The archive's TOI table lists a transit depth of

2,594.74 ppm and, separately, a pipeline planet radius of 1.0369 Earth radii. Those two numbers

are inconsistent with each other, and that inconsistency is the subject of this paper.

## 2. The naive estimate, and the discrepancy
A transit's depth is the fraction of the star's light the planet blocks, equal to the square of the ratio

of the planet's radius to the star's radius. Inverting, the planet radius is the stellar radius times the

square root of the depth. Applied to the catalog values by hand:


   - sqrt(0.00259474) = 0.05093859


0.05093859 x 0.20210 = 0.01029469 solar radii

0.01029469 x 109.08 = 1.12294 Earth radii


The naive estimate is 1.123 Earth radii, 8.3% above the pipeline's 1.037. The pipeline's radius

implies a fitted depth of about 2,212 ppm, well below the headline 2,594.74 ppm. Either the

headline depth or the pipeline fit is wrong, and only the light curve itself can say which.

## 3. Data and method
I retrieved the SPOC 2-minute cadence light curves for TIC 166145361 from the Mikulski Archive

for Space Telescopes. The shortlist that identified this target knew of two sectors; the archive holds

five: Sector 11 (2019), Sector 38 (2021), Sector 64 (2023), and Sectors 101 and 102 (2026).

Stitched, they give 78,914 photometric points spanning seven years and roughly 60 transits.


The first fold, on the catalog period (2.2059167 days) and catalog epoch, failed. No dip appears at

phase zero, and a median depth measured in the expected window reads about 400 ppm of noise.

The failure is informative: a box least squares (BLS) search over the flattened light curve (stellar

variability removed with a Savitzky-Golay flatten, window 501 cadences; 5-sigma outliers clipped)

finds the transits at a period of 2.2057053 days, with a duration of 0.0320 days (about 46 minutes).

The catalog period is too long by 0.0002114 days, about 18 seconds per orbit. Across the roughly

1,160 orbits between the 2019 and 2026 sectors that error compounds to about 0.25 days of drift,

several times the transit duration, which is exactly the smearing the first fold shows. I keep the

failed fold in this paper because it is the evidence that the catalog ephemeris, and not the candidate,

was the problem.


Folding on the BLS period and epoch, the transits stack into a single clean dip. I measured the

depth as one minus the ratio of the median in-transit flux to the median out-of-transit flux, at three

window widths around the BLS duration, as a stability check.

## 4. Results
|Measurement|Depth (ppm)|Implied radius (Earth radii)|
|---|---|---|
|Catalog headline depth|2,594.7|1.123|
|Pipeline fit (implied)|about 2,212|1.037|
|BLS model depth|2,151|1.021|
|Window median, 0.8x half-duration|2,145|1.021|
|Window median, 1.0x half-duration|2,298|1.057|
|Window median, 1.3x half-duration|2,376|1.075|


Adopting the 1.0x window measurement, the radius is 1.057 Earth radii; I quote **1.06 Earth radii,**

**with a window-dependent range of 1.02 to 1.07** . Every independent depth measured here falls

between 2,145 and 2,376 ppm, all of them far below the catalog headline depth and clustered

around the pipeline's implied depth.

## 5. Discussion
The arbitration is clear. The pipeline's fitted radius was nearly right; the catalog's headline depth

was the inflated number, and any radius computed from it (including my own first estimate of

1.123 Earth radii) inherits that inflation, softened by the square root, which halves a fractional

depth error on its way into the radius.


The caveats are the usual ones and they are real. The depth here is a box median, not a limb
darkened transit model fit; a Mandel and Agol style fit would refine the value, plausibly by a few

hundredths of an Earth radius. The measurement assumes a non-grazing transit; a grazing geometry

would make the true radius larger. The flattening step can shave a small amount of depth. The host

star is flare active, which can contaminate individual transits, though stacking about 60 of them

dilutes single events. And TOI-6599.01 remains a candidate: it has not been confirmed as a planet,

and an eclipsing binary or other false positive is not excluded by anything measured here. What has

been measured is the size of whatever crosses this star every 2.2057053 days, and that

measurement is independent of the pipeline's.

## 6. Conclusion
TOI-6599.01's radius, measured directly from five sectors of public TESS photometry, is about

1.06 Earth radii, an Earth-sized candidate 55 light-years away. The measurement corrects the

record in two places at once: it replaces an unchecked pipeline estimate with an independent one

that agrees with it, and it shows the catalog headline depth and period for this candidate to be off

by about 13% and about 18 seconds per orbit respectively. The data to do this has been public the

whole time.

## References
NASA Exoplanet Archive, TOI table, entry for TOI-6599.01 (TIC 166145361), accessed

2026-11-29 via TAP: disposition PC, depth 2,594.74 ppm, stellar radius 0.20210 solar radii,

pipeline radius 1.0369 Earth radii, period 2.2059167 days, epoch JD 2460041.7707550.

Mikulski Archive for Space Telescopes (MAST), TESS SPOC light curves for TIC

166145361, Sectors 11, 38, 64, 101, 102.

Ricker, G. R., et al. (2015). Transiting Exoplanet Survey Satellite. Journal of Astronomical

Telescopes, Instruments, and Systems, 1, 014003.


Kovacs, G., Zucker, S., and Mazeh, T. (2002). A box-fitting algorithm in the search for

periodic transits. Astronomy and Astrophysics, 391, 369-377.

Lightkurve Collaboration, et al. (2018). Lightkurve: Kepler and TESS time series analysis in

Python. Astrophysics Source Code Library, ascl:1812.013.



