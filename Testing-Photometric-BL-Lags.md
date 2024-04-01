![](https://miro.medium.com/v2/resize:fit:960/1*geoLh6eLNR2jO9Y82rpF3w.gif)

# Overarching Goals

The most popular explanation for larger accretion disk sizes is that our light curves are contaminated (and thus somewhat driven) by emission from the further out BLR (by prominent broad lines, or diffuse emission). This is interesting as we generally use photometry to obtain continuum light curves representative of the accretion disk, but posit we must use spectroscopy to obtain emission line light curves given photometric filters generally take light in in a broad manner. If we were able to measure BLR lags with photometry, our surveys could become VASTLY cheaper, making reliable black hole masses also inexpensive, possibly enabling RM techniques for even higher redshifts! That means longer look-back-time, HUGE for galaxy evolution and really tails the look-back-time hype of JWST (obv not looking this deep, just exciting). Similarly we could really buff out and test the R-L relation. 

Discussion of how we test this is "white-boarded" in the [9/14/2023 Meeting](https://github.com/AstrosDave/David-Menezes-Archive/wiki/09%E2%80%9014%E2%80%9023-Meeting). We are going to use the full 222 sample of continuum lags from [Homayouni+ 2019](https://iopscience.iop.org/article/10.3847/1538-4357/ab2638/meta) ([lightcurves here](https://drive.google.com/drive/folders/1gv1F9bH7gEgxlN64iGSIHo0MgQOxSBkV), [contamination %'s, and continuum (disk) lags here.](https://www.dropbox.com/scl/fo/3s98q75667s31ortk6a1w/h?rlkey=2529md5sxo0sda58jqvg32sfm&dl=0)). We are going to want to be comparing the disk lag's of the contaminated sample to their respective H&#946; lags.

The most important plots we'll make will be for the **H&#946; contamination in the i-band**, since these sizes will be larger due to H&#946; which we have lags for. Since _g_ is bluer than _i_... 


* **_g_-band** contamination _should_ mean **smaller** lags
* **_i_-band** contamination _should_ mean **larger** lags

We'll generally make plots following this prescription.

1. accretion disk lag (g to i) vs Hb lag, colored by % contamination (separate for each band)
2. Hb lag - disk lag on x axis, and % contamination on y axis (likely only for sample with H&#946; contamination in the i-band)

# Current Working Goals (~couple weeks timescales)


**Concept Review**

Just as some review here is an oral exam which covers AGN and reverberation mapping stuff! May help with the conceptual, but if you're ever lost please keep me posted, the conceptual is the most important part! [https://docs.google.com/presentation/d/1GR7RbJm5iaow4xUjmERA6CY6m1QCgOqU4m7Up2c4vyU/edit?usp=sharing](https://docs.google.com/presentation/d/1GR7RbJm5iaow4xUjmERA6CY6m1QCgOqU4m7Up2c4vyU/edit?usp=sharing)

I'm gonna work on some gifs today that might help too.

**Next Steps** (03/21/2024)

It seems that emission line contamination _**doesn't**_ cause the $\tau_{disk} = \tau_{H\alpha}$ for H&#945; (and similarly for MgII, $-\tau_{disk} \neq \tau_{MgII}$). Instead we should investigate the cases where $\tau{disk} \sim \tau{line}$, regardless of % contamination for that line, and check if there is contamination by some other line, or further simply check there spectra for interesting features where our filters would be placed.

I'd say if you'd like, you could organize the code so you need to change less lines between tests by using if statements in the beginning or something (we can also work this out together if you aren't comfy with that yet).

To get started we need to figure out which quasars have $\tau{disk} \sim \tau{line}$. Here are some things we should try:
1. For i-contamination plots, plot a line y=x to see which points fall near the line. For g-contamination you can either plot y=-x, or multiply the disklags by -1, and plot y=x (to represent i to g scale, as opposed to g to i).
2. To figure out which RMID's are closest, you can make a new list after applying the filters of the absolute value difference between the disk and line lags ... ex: [np.abs(disklag[i] - linelag[i] for i in range(0, len(disklag))]. After you've made this list you can sort that list from closest to furthest, and then apply the same sorting to the rmid list (and others too). I've done this before using [this stack exchange suggestion](https://stackoverflow.com/questions/11601961/sorting-multiple-lists-based-on-a-single-list-in-python) and it's much easier than it sounds, pinky promise.

After this we can look at the contamination %'s and spectra of these RMID's. We have all the contamination %'s saved so we just need to figure out some easier way to display them (maybe plotting contamination % by the disklag/linelag difference. Or perhaps using Bokeh ([example below](https://demo.bokeh.org/movies)) to plot our contamination plots, and hovering over values will give rmid, and contamination info.
![image](https://github.com/AstrosDave/David-Menezes-Archive/assets/71521661/17e88bc6-33b1-465c-9bbf-a85e720d7dbc).

Here is a link to all the [spectral data](https://drive.google.com/drive/folders/12T55mGBoFUCJcEl5qtl7TzYJk9zrAmSn?usp=sharing) for these quasars from SDSS-RM (2020 around the time of the other measurements)

# Completed working goals
### 11/1/2023
_May be hard to keep this up to date so DATE HERE (11/1/2023)_

With the new make_contamination_z.py Hugh patched up, we now can plot the disk lag (photometric) vs H&#946; (spectroscopic) lag by contamination %. [Here are the files you'll need, in the "Needed Files Lag Comparison Plot"](https://drive.google.com/drive/folders/12T55mGBoFUCJcEl5qtl7TzYJk9zrAmSn?usp=drive_link). Here's a brief description of each.

* make_contamination_z.py in tandem with sample_char_final.fits makes the fig above, sorting conamination % by emission line and filter (preeety sure the code narrows to our 222 quasar sample...)
* hst_super_catalogue.dat contains the disk lags (g to i) of the 222 quasar sample. 
* summary.fits contains the Hb lags for the ~800 quasar sample (i.e. narrow this to our 222 in a for loop, the RMID should be the same as the index). Since our disk lags are measured in javelin, take the javelin Hb lags (see [Yue's paper](https://arxiv.org/abs/2305.01014) page 14 for the "dictionary key")

With this try making one of both of these plots ONLY for the sample with H&#946; contamination in the i-band.
1. accretion disk lag (g to i) vs Hb lag, colored by % contamination 
2. Hb lag - disk lag on x axis, and % contamination on y axis 