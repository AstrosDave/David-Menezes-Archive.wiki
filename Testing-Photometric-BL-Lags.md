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
_May be hard to keep this up to date so DATE HERE (11/1/2023)_

With the new make_contamination_z.py Hugh patched up, we now can plot the disk lag (photometric) vs H&#946; (spectroscopic) lag by contamination %. [Here are the files you'll need, in the "Needed Files Lag Comparison Plot"](https://drive.google.com/drive/folders/12T55mGBoFUCJcEl5qtl7TzYJk9zrAmSn?usp=drive_link). Here's a brief description of each.

* make_contamination_z.py in tandem with sample_char_final.fits makes the fig above, sorting conamination % by emission line and filter (preeety sure the code narrows to our 222 quasar sample...)
* hst_super_catalogue.dat contains the disk lags (g to i) of the 222 quasar sample. 
* summary.fits contains the Hb lags for the ~800 quasar sample (i.e. narrow this to our 222 in a for loop, the RMID should be the same as the index). Since our disk lags are measured in javelin, take the javelin Hb lags (see [Yue's paper](https://arxiv.org/abs/2305.01014) page 14 for the "dictionary key")

With this try making one of both of these plots ONLY for the sample with H&#946; contamination in the i-band.
1. accretion disk lag (g to i) vs Hb lag, colored by % contamination 
2. Hb lag - disk lag on x axis, and % contamination on y axis 