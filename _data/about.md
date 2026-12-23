
<p align="center"><img src="assets/img/s5logo.png" width="25%"></p>

The **S**outhern **S**tellar **S**tream **S**pectroscopic **S**urvey (S⁵) is a spectroscopic survey of stars in the stellar streams of the Southern sky, with the aim of mapping their kinematics and chemistry. The streams represent material tidally stripped from dwarf galaxies and globular clusters, and are essential dynamical probes of the dark matter distribution of the Milky Way, as well as providing a detailed snapshot of its accretion history.

On this page you can find out about the survey, [get our data](#data){: class="js-scroll-trigger active"}, [read our publications](#publications){: class="js-scroll-trigger active"}, and [meet the S⁵ team](#team){: class="js-scroll-trigger active"}.

##### The streams
![View on the sky of the observed streams of S⁵.](assets/img/sky_footprint.png "View on the sky of the observed streams of S⁵."){: align="center" width="100%" }
*View on sky of the observed streams of S⁵. The green fields are our main targets, and the purple fields are other targets of interest including dwarf galaxies.*

Our focus has been on the streams identified within the footprint of the Dark Energy Survey (DES) and more broadly within Gaia. We have mapped 20 streams including: ATLAS-Aliqa Uma, Elqui, Indus, Jet, Jhelum, Orphan-Chenab, Ophiuchus, Palca, Phoenix, Turranburra, Willka Yaku, 300S, Ravi, and Wambelong.

From our data we have made the following discoveries:
* The gravitational pull of the Large Magellanic Cloud (LMC) appears to push streams off their tracks ([Nora Shipp *et al.* 2019](#publications){: class="js-scroll-trigger active"}). Modelling this effect has measured the LMC's mass ([Nora Shipp *et al.* 2021](#publications){: class="js-scroll-trigger active"}; [Sergey Koposov *et al.* 2023](#publications){: class="js-scroll-trigger active"}) and constrained its past orbit ([Denis Erkal *et al.* 2026](#publications){: class="js-scroll-trigger active"}). Simulations predict that deformations of the Milky Way and LMC dark matter haloes should be detectable in the Orphan-Chenab stream ([Sophia Lilleengen *et al.* 2023](#publications){: class="js-scroll-trigger active"}). The 300S stream also has a kink that suggests it was strongly perturbed by the LMC ([Benjamin Cohen *et al.* 2026](#publications){: class="js-scroll-trigger active"})
* Three unusually large and diffuse dwarf galaxies show signs of being tidally stripped by the Milky Way. How they lose mass depends on the inner structure of their dark matter haloes, which makes them useful for studying dark matter:
    * The velocity dispersion of the Boötes III dwarf galaxy is 1.7 km&nbsp;s⁻¹, about six times smaller than previously reported. It is likely being tidally disrupted on an eccentric polar orbit ([Ting Li *et al.* 2026](#publications){: class="js-scroll-trigger active"})
    * We identified 29 members in the stellar stream of the Crater 2 dwarf galaxy and a ~7σ velocity gradient consistent with tidal debris. The motions are hard to explain with a standard cuspy dark matter halo ([Guilherme Limberg *et al.* 2026](#publications){: class="js-scroll-trigger active"})
    * A clear velocity gradient in the Antlia 2 dwarf galaxy supports tidal disruption as the origin of this very diffuse galaxy ([Alex Ji *et al.* 2021](#publications){: class="js-scroll-trigger active"})
* The largest stellar kinematic sample in any Milky Way ultra-faint dwarf galaxy (148 members) shows a 4σ velocity gradient along the orbit of Boötes I ([Nathan Sandford *et al.* 2026](#publications){: class="js-scroll-trigger active"})
* The unusual shape of the Ophiuchus stream can be explained by the slowing Galactic bar, which flipped its tidal tails ([Yong Yang *et al.* 2025](#publications){: class="js-scroll-trigger active"})
* The ATLAS and Aliqa Uma streams are actually one stream, which may have been broken by an encounter with the Sagittarius dwarf galaxy ([Ting Li *et al.* 2021](#publications){: class="js-scroll-trigger active"}) or with a dark matter subhalo, whose properties could be recovered by modelling the stream ([Tariq Hilmi *et al.* 2024](#publications){: class="js-scroll-trigger active"})
* S⁵ measured full 6D kinematics and metallicities for 12 stellar streams. Half came from disrupted dwarf galaxies and half from globular clusters ([Ting Li *et al.* 2022](#publications){: class="js-scroll-trigger active"}). The dwarf galaxy streams match the FIRE cosmological simulations in number and stellar mass, but the orbits of the streams observed by S⁵ are closer to the Galactic centre than those of the simulated streams ([Nora Shipp *et al.* 2023](#publications){: class="js-scroll-trigger active"})
* The Phoenix stream was formed from a globular cluster below the observed metallicity floor of extant clusters ([Zhen Wan *et al.* 2020](#publications){: class="js-scroll-trigger active"}). Its stars carry the chemical signature of an earlier massive, fast-rotating metal-poor star, and one of them is among the most metal-poor lithium-rich giants known ([Andrew Casey *et al.* 2021](#publications){: class="js-scroll-trigger active"})
* High-resolution follow-up of seven stellar streams with Magellan/MIKE measured up to 30 elements in 42 red giant stars, the most extensive set of abundances for stream stars at the time ([Alex Ji *et al.* 2020](#publications){: class="js-scroll-trigger active"})
* S⁵-HVS1, the first hypervelocity star that can be definitively associated with coming from the Galactic centre ([Sergey Koposov *et al.* 2020](#publications){: class="js-scroll-trigger active"})

##### The instrumentation
Since 2018, S⁵ has been observing likely stellar members of the streams with 2dF/AAOmega spectrograph on the 3.9-metre Anglo-Australian Telescope at Siding Spring Observatory. The 2 degree field of view and 350 science fibres of the 2dF fibre positioner make it the perfect instrument for our observations. We combine this instrumentation with the precise photometry of the [Dark Energy Survey](https://www.darkenergysurvey.org), and the superb proper motions from [*Gaia*](https://sci.esa.int/web/gaia) allow us to conduct an efficient spectroscopic survey to map these streams. We use about a third of the fibres on each field of stream targets, with the remaining fibres used for [two other surveys](#surveys){: class="js-scroll-trigger active"}: a Milky Way halo survey, and a low-redshift galaxy survey.

We also get high-resolution spectral follow-up on stream members with 8-metre class telescopes: MIKE on the Magellan Telescope (see our [publication list](#publications){: class="js-scroll-trigger active"} for Ji *et al.* 2020 & 2021, Casey *et al.* 2021, and Hansen *et al.* 2021); and UVES on the Very Large Telescope.

##### Data and analysis

To determine radial velocities and stellar atmospheric parameters from our AAOmega spectra we use [`rvspecfit`](https://github.com/segasai/rvspecfit/), an automated spectroscopic pipeline developed by Sergey Koposov.

The [First Public Data Release](#data){: class="js-scroll-trigger active"} of the S⁵ was on April 24, 2021. The Second Public Data Release (DR2), covering all observations taken between 2018 and 2023, is expected in early 2027.

<small>*Header image credit: James Josephides (Swinburne Astronomy Productions) and the S⁵ Collaboration*</small>
