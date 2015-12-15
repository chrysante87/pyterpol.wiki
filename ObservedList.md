# Observations
Observations are maintained with the ObservedList class. Pyterpol is only able to deal with **NORMALIZED SPECTRA** in following ASCII format:  

1. column **wavelength**  
2. column **relative flux**  
3. column (optional) **errors**  

The observed spectra can arbitrarily sampled in wavelength and Pyterpol can also deal with disentangled spectra. Each spectrum is wrapped within ObservedSpectrum class. Which is similar to SyntheticSpectrum, but it carries different attributes and different set of methods. 

## WTF optional errors?
Pyterpol allows you to attach observed spectra without any error information. User does not have to specify error for each row of the spectrum. Passing one global value for all points in the spectrum is sufficient. Pyterpol can estimate the error from the high frequency part of the Fourier spectrum (not yet tested) or from a piece of continuum. User can specify the errors later, but he or she has to be ready to see pyterpol complain about not having the errors. **Pyterpol will not let you run fitting unless you specify errors for the observed spectra.**

## Class ObservedSpectrum
This class wraps the observed spectra and their properties, which are passed when the observation is attached to the ObservedList. The properties are following:
* **filename** path to the spectrum is the only mandatory parameter
* **component** which component is in the spectrum. It is 'all' for observed spectrum and specific for disentangled spectrum.
* **korel** flag saying whether is the spectrum disentangled or not.
* **global_error** still it is not very common to have the observed spectra along with error bars for individual measurements. Therefore it is necessary to estimate at least a mean value.
* **group** a dictionary of pairs (parameter, group), which defines which parameter will be fitted on the spectrum.

## Default settings of groups
The groups are actually set by the class Interface, but it is based on the observed data The groups are assigned in the following fashion by default:
* All parameters (except radial velocity) are assigned group equal to zero. It is logical because these parameters do not tend to vary from spectrum to spectrum.
* Each spectrum and each region is given different radial-velocity group. This means that if our observed spectrum covers more fitted regions, a separate radial velocity will be derived for each region. Detected radial velocity may vary due to imperfections of our model or due to instrumental effects (imperfect spectra calibration). Therefore being able to derive more RVs for one spectrum is an advantage. 

This behavior can be easily overridden by setting the groups manually. Once a radial velocity group (or any other parameter) is set for a spectrum, there will be only one parameter fitted on the spectrum.

## Class ObservedList
This class maintains a list of observed spectra.

# Setting up the observed spectra
The algorithm is following:

1. create an empty ObservedList 
2. attach observations 

An example how to set the ObservedList is [here](example_ObservedList).



