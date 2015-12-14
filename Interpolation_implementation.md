# Class SyntheticSpectrum
This class wraps every synthetic spectrum. It main purpose is to carry spectrum (wavelength and intensity) and its properties (such as teff, logg, etc.). It is also able to modify the loaded spectrum:  
* Rotating it to a certain projected rotational velocity vsini.
* Shifting it in radial velocity rv.  
* Shrinking it by flux fraction lr.
* Modifying it to have a KOREL shape (i.e. even if its lr < 1.0, its continuum = 1.0)
* Truncating it.
* Interpolating itself to any wavelength sampling.
The class is also able to plot underlying spectrum.

All these features are presented in example: pyterpol_examples/SyntheticSpectrum

# Class SyntheticGrid