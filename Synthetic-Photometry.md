Synthetic Photometry is simply taking either a flux spectra ($$F(\lambda)$$) or a spectral energy distribution (SED) and integrating it with the a filters response function $$R(\lambda)$$. Here is a paper which goes over this in detail [Straizys 1995](https://articles.adsabs.harvard.edu//full/1996BaltA...5..459S/0000463.000.html). 

$$F_{phot} = \frac{\int F(\lambda) R(\lambda) d\lambda}{\int R(\lambda) d\lambda} $$

For filters in the real world the response functions look similar to this:

![image](https://github.com/user-attachments/assets/dddd23e7-9280-4be9-b92c-9159e5b9cb48)

For our purposes we will be using "hypothetical" filters to try to make lightcurves out of filters with variable widths to see at what point we may start to measure BLR lags using photometry. As a good approximation assume $R(\lambda)$ is like a top hat function where we want the filter between $\lambda_1$ and $\lambda_2$:

$$R(\lambda) = \begin{cases} 
      0 & \lambda < \lambda_1 \\
      1 & \lambda_1\leq \lambda \leq \lambda_2 \\
      0 & \lambda > \lambda_2
   \end{cases}
$$

So this will basically just set the bounds of our integral above:

$$F_{phot} = \frac{\int_{\lambda_{1}}^{\lambda_{2}} F(\lambda) d\lambda}{\lambda_2 - \lambda_1}$$

So in order to do this for multiple epochs of for a given quasar, we'll need to write a function that takes an input spectra and a specified range of wavelength, and gives the photometry for that single epoch. Then we will just for-loop that function for each epoch of the quasar until we build a lightcurve.