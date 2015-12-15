# Observations
Observations are maintained with the ObservedList class. Pyterpol is only able to deal with **NORMALIZED SPECTRA** in following ASCII format:  
    1. column **wavelength**  
    2. column **relative flux**  
    3. column (optional) **errors**  

The observed spectra can arbitrarily sampled in wavelength and Pyterpol can also deal with disentangled spectra. Each spectrum is wrapped within ObservedSpectrum class. Which is similar to SyntheticSpectrum, but it carries different attributes and different set of methods. 

## Class Observed spectrum 

