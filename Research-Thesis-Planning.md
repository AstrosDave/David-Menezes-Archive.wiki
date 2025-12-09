# Research Thesis Structure
Here's some notes on structuring the sections of your thesis! I am going to assume we'll follow the typical section structure of a paper, being **Abstract**, **Introduction**, **Data**, **Analysis/Results**, **Discussion**, **Summary**. Depending on how the narrative develops these may become flexible, but these include the necessary talking points. Of course your thesis won't be as long as a paper, so don't worry about each sections length, but worry whether they feel complete! This also means for my descriptions you just need to make sure they are addressed, not necessarily expounded upon.

### Abstract
This will be the summary of your work. First sentence or so will introduce the problem with a hook. After you'll describe your approach to answering this problem, methods and data. Then comment on only your most key results. Lastly, discuss the future implications of your findings in the context of the field.

### Introduction
Your goal is to bring the reader up to speed with your topic when paper writing, but this is YOUR thesis so feel free to include more details you would like for those who would read it. You'll only end the intro by alluding to what you are going to do, the intro should serve to pose the problem you're aiming to shed light on.

* First paragraph, start very general and set the stage. For you, this can be defining what a quasar/AGN is (They are interchangeable terms, but not every galaxy center is "active" enough to be a quasar/AGN), but certainly you'll have to define the BLR. You could also include how the BLRs scale can be used in measuring black hole mass to bring your topic more significance. 

* After this you'll need to define reverberation mapping, and how it is our primary method of measuring scale in the AGN complex. Feel free to paraphrase discussion from pretty much any RM paper, including mine. Find your favorite bits from a bunch of sources and make them your own. Probably also discuss the difference between continuum-RM, and Broad Line RM

* After defining RM, you'll need to make the distinction between using photometry and spectroscopy. Historically photometry has only been used for continuum-RM, and may include too much noise from the continuum to map the location of broad emission features.

* Then you can bring up how continuum-RM photometry often will avoid BLR contamination when making insights on the accretion disk as the size measured would be larger, influenced by the further out BLR. Conversely, this raises the question which we seek to answer. Can contamination be significant enough that photometric RM can accurately recover BLR lags? Discuss the advantages, especially in the context of ever increasing time-domain observation (we'll have SO much more AGN time domain observations with Rubin and Roman on the horizon)

* Lastly close out the intro by BRIEFLY alluding to how you'll test this, and define your sections. (i.e. "In section 2, we will discuss the data blah blah blah. In section 3, etc.")

### Data
Every paper has a data section no matter what they study, so this should be easy to comprehend. Just describe where you got the data from. (This would include lags from Homayouni2019, Grier2017, and Shen2019. Quasar properties from Shen2017. Quasar spectra from the SDSS-RM survery DR18 paper, and current on going SDSS V campaign).

* Discuss where you got the data, and give a little context on how that data was obtained. Probably can split paragraphs for the continuum lags, BLR lags, and quasar properties. Perhaps another paragrpah somewhere in there for contamination % which we also obtained from Homayouni2019, but you'll need to define it for sure since it's important for your work. Since I've provided much of the data, we can discuss more in a meeting on this narrative, but most of it is the same as my published paper [https://iopscience.iop.org/article/10.3847/1538-4357/ad0cea](https://iopscience.iop.org/article/10.3847/1538-4357/ad0cea) so feel free to paraphrase me!

* Figures in this section caaaan be included, but will usually be for the purpose of contextualizing your sample. brain storm yourself here! If you come up with a figure to convey why your data are useful towards your problem run with it!

**IN DEPTH DATA WRITE UP** 

1. Introduce that you have a sample of _N_ (check your old codes) quasars in the SDSS-RM field that have been thoroughly characterized via RM techniques utilizing the SDSS-RM and SDSS-V. You'll then mention this includes spectra taken from _XXXX-XXXX_ (see you light curve plot for years), as well as both well constrained continuum lags and Hb, Ha, and Mg II lags of your _N_ quasar sample. Give some pertinent stats you think are useful about your data, and I think after a small intro paragraph, maybe subsections on how the spectra were obtained and lags will come next.

2. Subsection on spectra; Here you can restate your spectra have been collected _XXXX-XXXX_ which were collected as a part of the SDSS-RM and SDSS-V campaigns. These are optical spectra all taken with the BOSS multi object spectrographs on the SDSS telescope. You can find a bunch of the specifics and references under the spectroscopy sections in the papers I list below, and definitely reference every instrument and so on. You'll want to mention things like average cadence, wavelength range, typical S/N, spectral resolution (be meticulous, it will fill out a lot of the page too!). 
Also, your data is split into 3 folders (plate, DR18, FPS) but really there are only two modes of collection; plate is were fibers were manually plugged into a huge plate to point at targets, FPS is a fiber positioning system where robots point everything (DR18 i.e. 'data release 18' includes this). I don't think you really need to mention this much, just contextualizing. 

Own paragraph in spectra subsection: Like many of these papers you'll want to at least mention the SDSS pipeline for spectra processing that these spectra have their flux calibrated with PrepSpec (cite Shen 2015, and 2016). Don't go into too much depth, tbh I ever remember the process off the dome, but I think Homayouni 2019 has the appropriate amount of depth in her second paragraph of section 2.2. Also this recent Stone 2025 paper I think has a great description too for more reference material, though they expound a bit more.

If you read anything I forgot to mention you think is important between these papers, feel free to write about it! Really just be sure to cite a ton of people, and be concise but detailed, since this data was taken on the foundation of so many!

3. Subsection on lags: This should feel pretty similar to the subsection before in terms of pacing. You'll basically want to have a paragraph or so on the continuum lags (Homayouni 2019) and similar for the Broad-Line lags (Grier 2017 and Shen 2023). Be detailed on their data (in addition to the spectra you use, Homayouni uses photometry too, discuss average cadance, Homayouni use _g_ and _i_-bands, discuss duration, etc.) Then be detailed on their lag recovery process (ICCF, JAVELIN, or PyROA), where you can certainly very briefly describe and "see ____ for more details" their paper. For the broad line lags, those use PyROA, so you can even do a "see section ____ for the use of PyROA" to your own later writing.

**PAPERS YOU SHOULD LOOK AT:**

**DATA CAME FROM HERE**
Continuum Lags: [Homayouni et al. 2019](https://iopscience.iop.org/article/10.3847/1538-4357/ab2638)
Early Hb Lags: [Grier et al. 2017](https://ui.adsabs.harvard.edu/abs/2017ApJ...851...21G/abstract)
Complete Hb, Ha, Mg II lags (SDSS-RM Key Results paper): [Shen et al. 2023](https://ui.adsabs.harvard.edu/abs/2024ApJS..272...26S/abstract)
Quasar Properties from here: [Shen et al. 2019](https://ui.adsabs.harvard.edu/abs/2019ApJS..241...34S/abstract)

**Useful reference for data section**
[Stone et al 2025](https://ui.adsabs.harvard.edu/abs/2025ApJ...991..218S/abstract)
[Sharp et al 2024](https://ui.adsabs.harvard.edu/abs/2024ApJ...961...93S/abstract)

**DR18 spectra from here (it is a much greater depth, don't worry to much)**
[Almeida et al 2023](https://ui.adsabs.harvard.edu/abs/2023ApJS..267...44A/abstract)

**Figures:**

<img width="579" height="735" alt="image" src="https://github.com/user-attachments/assets/93da889e-7dc6-447a-a49d-e991c5eb91e9" />

^This figure is from [Homayouni et al. 2019](https://iopscience.iop.org/article/10.3847/1538-4357/ab2638). You can use it in your data section (citing it's from [Homayouni et al. 2019](https://iopscience.iop.org/article/10.3847/1538-4357/ab2638)) to show the sample of quasars she studied and their associated BLR contamination. This includes her parent sample of 222 quasars, while only 95 recovered well-defined lags (the population we are using). Since we only have BLR lags for Hb, Ha, and MgII, we only consider these contamination features in our study. I included here figure caption for reference.

### Analysis/Results
This section is kinda like a methodology section, but you'll also include the immediate results of your methods, and expound upon them in the next section, the discussion. You have both looking for disk lag and BLR lag correlations in higher contamination %, as well as our current working goal of testing filter width for synthetic photometric BLR lags. These will likely make up the 2 subsections.

* Show, and then tell. What I mean by this is after describing the methods of your testing, reference your figure demonstrating what you've done before contextualizing the result. This allows the reader to take in your plots and then read your contextualization.

* Show all of your contamination % plots

* We'll come up with plots for our current test! I'm currently thinking lag_measured_with_spectra - lag_synthetic_phot (how far off your result is from the known value) vs. synthetic Hb filter width. 

<img width="560" height="727" alt="image" src="https://github.com/user-attachments/assets/148cccae-3a32-49f8-8c8a-0bbc8cffafc4" />

^Not to include paper

**Figures:**

From your Jon meeting 3/6/2024:

<img width="893" height="612" alt="image" src="https://github.com/user-attachments/assets/28a7865f-8473-4860-aedf-9a32af4fd397" />

This is your plot testing the potential effect of Hb contamination of the i-filter for our continuum lags. BLR contaminating the i-filter would cause the i band to be more delayed meaning g-i lag would be longer. With sufficient contamination, g-i lag should be similar to the Hb lag, and we may see evidence of this in our most contaminated source (find out which quasar this is) at $f_{Hb} \approx 12%$, which displays agreement between the g-i and Hb lag. 12% contamination is not a lot all things considered, so it would be nice to test this on a more contaminated sample, as this one result isn't enough to say anything about the potential of photometric BLR RM as a whole.

* Make title "Lag Relation Among Hb Contaminated i-Filter Sample"
* Include a y=x line

<img width="892" height="612" alt="image" src="https://github.com/user-attachments/assets/e7371d29-4d14-465c-a7b6-3fe69d338aa9" />

Similar tested idea as the Hb plot, but here we see no convincing agreement between continuum and Ha lags. That said, at least for the most contaminated quasar the Ha lag uncertainty is rather large, and while it is likely not of the scale of 2 days (like it's continuum lag), a more statistically significant result would be pending a better lag measurement.

* Make title "Lag Relation Among Ha Contaminated i-Filter Sample"
* Include a y=x line

<img width="892" height="610" alt="image" src="https://github.com/user-attachments/assets/d8356b84-d76f-406d-88fa-86bf5ea8ea4d" />

This plot is different from the other two in that it is colored by the MgII contamination of the **g-filter**. When BLR contamination occurs in the g-filter, hypothetically the g-filter would have a larger delay making g-i negative if contaminated enough g occurs after i. If sufficiently contaminated, the continuum lag = -MgII lag (since it would be effectively BLR - i lag).We really don't see this, and in fact our most contaminated quasars exhibit extremely large lags (maybe check if your accidentally plotting -continuum lag on the y-axis?)

* Make title "Lag Relation Among MgII Contaminated g-Filter Sample"
* Include a y=-x line

<img width="1352" height="466" alt="image" src="https://github.com/user-attachments/assets/8de83679-65a3-4e12-9c29-45e55a514bdb" />

Could maybe include a figure like this? It will show your spectra data, and demonstrate how you obtain the synthetic flux within a chosen Hb filter.
It will also show the MC distribution on the right, showing how you estimated the uncertainty of the flux for each data point in your lightcurve.

<img width="1044" height="473" alt="image" src="https://github.com/user-attachments/assets/6bef1db5-8e20-4942-af3d-75768557a8f8" />


### Discussion
Now you will talk about the greater implication of your findings. This section may be shorter than that of a paper since you are technically not publishing if you like, but should definitely convey what your findings entail! 

* Discuss the significance of each of your results. If they weren't significant, raise potential reasons why, or at least allude to it's need for better understanding. We REALLY don't understand the exact nature of how contamination influences disk lags for example, and your disk lag vs BLR lag colored by contamination% reflects this. We know it needs to be avoided, but it is not simply contamination % which drives photometric RM to be reflective of the BLR. 

* The above point also means that the second part of your project would ideally be done on multiple objects/emission features. Addressing this somewhere will give your work a direction for future exploration, and convey your depth of thought on the topic.

* Whatever we find in your second part, expound upon, and whether or not this will be useful for Rubin or Roman. Maybe our filters would need to be way too small, raising a need for smaller filters or more modular filter design in the future!

### Summary/Conclusion
Take us home! By this point you have said all you can say, congrats! You'll simply restate your key findings more succinctly, and discuss the future of this work. Stuff you've already said, just more concise and focused. This will be by far your shortest section, and shouldn't intimidate you. Just write about what you already have and wrap it up! 

 