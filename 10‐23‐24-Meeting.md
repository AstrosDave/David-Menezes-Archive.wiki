![](https://i.gifer.com/Tnwe.gif)
# Meeting Notes
## Summary from last meeting(s)
Work on integrals for synthetic photometry 

# Goalposts for synthetic photometry code

* Set up reading in files and grabbing Flux wavelength (convert ot restframe) and MJD
* Create filter around H$\beta$ width of 1370 angstroms, and take photometry (integral)
* Test monte carlo to probe uncertainty in the photometry measured

1. Perturb the input spectra by uncertainty of spectra using np.random.normal(originalflux, uncertainty) for every flux in spectra.

To get the spectra's uncertainty, the "IVAR" column in the fits file is inverse variance. Since variance is $\sigma^2$, the uncertainty at each pixel will be $1/\sqrt{\text{IVAR}}$.

2. Plot these perturbed spectra, should look like a lil noise just around the original spectra
3. Take the synthetic photometry for 500 MC iteration of perturbing this input spectra, and append to a list
4. Make a histogram of all the flux values you measured, and take the mean and standard deviation as the flux and uncertainty.

* run the MC code through a for-loop, running it on each epoch
* save the lightcurve data somewhere. 

