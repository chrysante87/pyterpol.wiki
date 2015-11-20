# GRID FOLDER
All available grids, regardless of their format should be stored within 'grids' directory. The following structure depends on the format of the data. Note that following guide should be used only if one wants to use default grids or change default settings. Otherwise it is possible to set up your own set of 

## ASCII
The spectra have to be stored as follows: 
* Create a sub-directory within 'grids'.
* Copy your NORMALIZED spectra to the subdirectory. The format of the spectra should be %f %f with header commented with '#'.
* Create a list of spectra with a following format:

                   spectrum_filename_01 param1, param2, ..  
                   spectrum_filename_02 param1, param2, ..  
                   .  
                   .
                   spectrum_filename_nn param1, param2, ..  
  
where params represent properties of synthetic spectra in which one can interpolate.

***

## FITS
TODO

