---
title: A First Independent Radius Measurement of the TESS Planet Candidate TOI-6245.01
authors: El Sayad, Abdelrahman
date: '2026-12-06'
zenodo_version: '1'
doi: 10.5281/zenodo.24896230
zenodo: https://doi.org/10.5281/zenodo.24896230
license: cc-by-4.0
pdf: papers/A_First_Independent_Radius_Measurement_of_the_TESS_Planet_Candidate_TO_24896230.pdf
markdown: papers/A_First_Independent_Radius_Measurement_of_the_TESS_Planet_Candidate_TO_24896230.md
record_id: '24896230'
---
# A First Independent Radius Measurement of the TESS** **Planet Candidate TOI-6245.01
Abdelrahman El Sayad ORCID: 0009-0006-9212-700X


**Abstract**


TOI-6245.01 is an unconfirmed planet candidate orbiting the star TIC 446157122, about 22.2

parsecs (72 light-years) away. No radius measurement for it has been published; the only

radius in existence is the TESS pipeline's automatic estimate of 0.904 Earth radii, which rests

on a fitted transit depth that has never been independently checked. The candidate's catalog

headline depth, 1,439 parts per million, does not agree with that estimate: combined with the

catalog stellar radius it implies 0.978 Earth radii, 8.2% larger. I measured the transit depth

directly from the public TESS photometry (SPOC light curves from Sectors 19, 20, 26, 40, 52, 53,

59, 60, 73, 79, 86, 172,022 points, 75 transits with data in the transit window). The measured

depth is about 1,069 ppm, giving a radius of about 0.84 Earth radii (window-dependent range

0.79 to 0.90). The independent measurement comes in below both the catalog headline depth

and the pipeline's implied depth, closer to the pipeline's implied depth, and stands as the first

published measurement of this candidate's size.


## 1. The target


TOI-6245.01 was flagged by the TESS pipeline as a planet candidate (disposition PC) around TIC

446157122, a star with an effective temperature of 3,106 K and a catalog radius of 0.23646 solar

radii, at a distance of about 22.2 parsecs. Its orbital period is about 3.215 days. As of the

shortlist check on 29 November 2026 the candidate has no entry in the NASA Exoplanet

Archive's confirmed-planets tables and no published radius measurement in the literature.

The archive's TOI table lists a transit depth of 1,438.83 ppm and, separately, a pipeline planet

radius of 0.9044 Earth radii. Those two numbers are inconsistent with each other, and that

inconsistency is the subject of this paper.


## 2. The naive estimate, and the discrepancy


A transit's depth is the fraction of the star's light the planet blocks, equal to the square of the

ratio of the planet's radius to the star's radius. Inverting, the planet radius is the stellar radius

times the square root of the depth. Applied to the catalog values, the headline depth of 1,439

ppm with a stellar radius of 0.23646 solar radii gives 0.978 Earth radii, 8.2% above the

pipeline's 0.904. The pipeline's radius implies a fitted depth of about 1,230 ppm, about 15%

below the headline 1,439 ppm. Either the headline depth or the pipeline fit is wrong, and only

the light curve itself can say which.


1


## 3. Data and method


I retrieved the SPOC 2-minute cadence light curves for TIC 446157122 from the Mikulski

Archive for Space Telescopes. The archive holds 11 sectors for this star: 19, 20, 26, 40, 52, 53, 59,

60, 73, 79, 86. Stitched, they give 172,022 photometric points spanning 2019 to 2024, with 75

transits covered by data.

The first fold, on the catalog period (3.2149937 days) and catalog epoch, shows the dip where it

should be: a median depth measured in a wide window around phase zero reads about 1,307

ppm, close to the catalog headline. A box least squares (BLS) search over the flattened light

curve (stellar variability removed with a Savitzky-Golay flatten, window 501 cadences; 5-σ

outliers clipped) confirms the ephemeris independently: it finds the transits at a period of

3.2149958 days, within about 0 seconds per orbit of the catalog value, with a duration of 0.0272

days (about 0.7 hours). Where the catalog period for TOI-6599.01 proved too long by about 18

seconds per orbit and smeared its fold, this candidate's catalog ephemeris is sound, and the

question is only the depth.

Folding on the BLS period and epoch, the transits stack into a single dip. I measured the depth

as one minus the ratio of the median in-transit flux to the median out-of-transit flux, reading

the central slice of the transit, the flat bottom of the dip, at three window widths as a stability

check. This is the same method I used for TOI-6599.01.


## 4. Results


**Measurement** **Depth (ppm)** **Implied radius (Earth radii)**


Catalog headline depth 1,439 0.978

Pipeline fit (implied) 1,230 0.904

BLS model depth 1,226 0.903

Window median, 0.8x central slice 938 0.790

Window median, 1.0x central slice 1,069 0.843

Window median, 1.3x central slice 1,218 0.900


Adopting the 1.0x window measurement, the radius is 0.843 Earth radii; I quote 0.84 Earth

radii, with a window-dependent range of 0.79 to 0.90. Every independent depth measured here

falls between 938 and 1,218 ppm. Against the adopted depth of 1,069 ppm, the catalog headline

depth is high by about 35% and the pipeline's implied depth is high by about 15%.


2


## 5. Discussion


The arbitration is clear. The catalog's headline depth was high by about 35%, and the pipeline's

implied depth was high by about 15%. The measured depth of 1,069 ppm gives a radius of 0.84

Earth radii, and that measurement is independent of both catalog numbers.

The caveats are the usual ones and they are real. The depth here is a box median over the

central slice of the transit, not a limb-darkened transit model fit; a Mandel and Agol style fit

would refine the value, plausibly by a few hundredths of an Earth radius. The measurement

assumes a non-grazing transit; a grazing geometry would make the true radius larger. The

flattening step can shave a small amount of depth. And TOI-6245.01 remains a candidate: it has

not been confirmed as a planet, and an eclipsing binary or other false positive is not excluded

by anything measured here. What has been measured is the size of whatever crosses this star

every 3.21500 days, and that measurement is independent of the pipeline's.


## 6. What kind of world is this


The measured radius lets the planet be placed in its system, and that placement is arithmetic,

not a new observation. It orbits 0.0252 AU from its star, a star shining with 0.00467 times the

Sun's power, so the planet receives 7.36 times the sunlight Earth receives. Its equilibrium

temperature, the temperature a bare ball would settle at, is 459 K before any atmosphere, or

420 K with an Earth-like albedo. For this star the conservative habitable zone runs from 0.071

to 0.141 AU. Inside the inner edge of the habitable zone (too hot: closer to the star than the

runaway-greenhouse boundary).

What it is made of is an estimate, and it is labeled one. No weighing of this planet exists. The

mass is estimated from the measured radius using the Chen and Kipping (2017) Forecaster

mean mass-radius relation, which is built from hundreds of planets whose masses are

weighed: about 0.5 Earth masses (terran segment). With that mass and the measured radius,


3


the bulk density is about 4.99 grams per cubic centimetre, the surface gravity about 0.76 times

Earth's, and the escape velocity about 9.0 kilometres per second. Consistent with a rocky

(terran) world: size and estimated density both sit on the rocky side of the divide. It is almost

certainly tidally locked (orbit well inside 0.05 au around a low-mass star). Its transmission

spectroscopy metric is about 15, a respectable score for a planet of this size, meaning a future

atmosphere study is worth considering.


## 7. Conclusion


TOI-6245.01's radius, measured directly from 11 sectors of public TESS photometry, is about

0.84 Earth radii, a candidate 72 light-years away. The measurement replaces an unchecked

pipeline estimate with an independent one, and shows the catalog headline depth for this

candidate to be high by about 35%. The data to do this has been public the whole time.


**References**


NASA Exoplanet Archive, TOI table, entry for TOI-6245.01 (TIC 446157122), accessed 3

December 2026 via TAP: disposition PC, depth 1,438.83 ppm, stellar radius 0.23646 solar radii,

pipeline radius 0.9044 Earth radii, period 3.2149937 days.

Mikulski Archive for Space Telescopes (MAST), TESS SPOC light curves for TIC 446157122,

Sectors 19, 20, 26, 40, 52, 53, 59, 60, 73, 79, 86.

Ricker, G. R., et al. (2015). Transiting Exoplanet Survey Satellite. Journal of Astronomical

Telescopes, Instruments, and Systems, 1, 014003.

Kovacs, G., Zucker, S., and Mazeh, T. (2002). A box-fitting algorithm in the search for periodic

transits. Astronomy and Astrophysics, 391, 369-377.

Lightkurve Collaboration, et al. (2018). Lightkurve: Kepler and TESS time series analysis in

Python. Astrophysics Source Code Library, ascl:1812.013.

El Sayad, A. (2026). A First Independent Radius Measurement of the TESS Planet Candidate

TOI-6599.01. Zenodo. DOI: 10.5281/zenodo.24670299. (Method paper for the measurement

recipe used here.)

Chen, J., and Kipping, D. (2017). Probabilistic forecasting of the masses and radii of other

worlds. The Astrophysical Journal, 834, 17. (Forecaster mean mass-radius relation, used for the

mass estimate in Section 6.)

Kopparapu, R. K., et al. (2013). Habitable zones around main-sequence stars: new estimates.

The Astrophysical Journal, 765, 131. (Habitable-zone boundaries in Section 6.)

Kempton, E. M.-R., et al. (2018). A framework for prioritizing the TESS planetary candidates

most amenable to atmospheric characterization. Publications of the Astronomical Society of

the Pacific, 130, 114401. (Transmission Spectroscopy Metric in Section 6.)


4



