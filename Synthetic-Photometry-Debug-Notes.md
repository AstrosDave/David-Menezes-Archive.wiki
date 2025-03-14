Issues going in: 
* Error bars on lightcurves seem really small
* Data seems sparser than I'd expect

(lightcurve figure here)

What we found:
* Some cases IVAR values = 0.0 (some epochs have a full list of 0's, some epochs just the "bad pixels" of the in)
* IVAR values seem to make sense when they occur, and lead to the small errorbars see (kinda cool).

Problems forward:
* Masking code in "read_spectra" function masks out entire epochs where the full list is just 0's
  * Might be that either fps/DR18/plate epochs all have 0 values for IVAR

More debugging:
* Look at fps/DR18/plate for systematic IVAR 0's
* when you find list of all 0's, then print the headers for those epochs


