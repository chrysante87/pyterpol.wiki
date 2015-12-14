# Introduction
Interpolation in a grid of synthetic spectra is the main purpose for this tool. Although we expect to ship Pyterpol with a grid of synthetic spectra, each user has the opportunity to create his or her own library.

# Method
The interpolation is carried out on a RECTANGULAR GRID. It is not possible to use pyterpol with other grids.
See [Method](Method_interpolation) for a more thorough description.

# Implementation
The interpolation relies on two classes: SyntheticSpectrum and SyntheticGrid. The former wraps every synthetic spectrum, allows truncation, plotting, shifting in RV and rotating the observed spectrum, the latter wraps the grid of synthetic spectra and does the interpolation. More details on both classes are found here. 

# Setting up a custom grid
Under [Set custom grid](Set_custom_grid) it is said how to define your own grid. The default grids are implemented the same way.

