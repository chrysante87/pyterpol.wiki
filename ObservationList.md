# Observations
Observations are maintained with the ObservedList class. Pyterpol is only able to deal with **NORMALIZED SPECTRA** in following ASCII format:  

1. column **wavelength**  
2. column **relative flux**  
3. column (optional) **errors**  

The observed spectra can arbitrarily sampled in wavelength and Pyterpol can also deal with disentangled spectra. Each spectrum is wrapped within ObservedSpectrum class. Which is similar to SyntheticSpectrum, but it carries different attributes and different set of methods. 

## WTF optional errors?
Pyterpol allows you to attach observed spectra without any error information. User does not have to specify error for each row of the spectrum. Passing one global value for all points in the spectrum is sufficient. Pyterpol can estimate the error from the high frequency part of the Fourier spectrum or from a piece of continuum. **Pyterpol will not let you run fitting unless you specify errors for the observed spectra!**

## Class ObservedSpectrum
This class wraps the observed spectra and their properties, which are passed when the observation is attached to the ObserredList. 

