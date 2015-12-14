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
This class wraps all synthetic spectra in a grid, maintains their list and interpolates in them. Each spectrum within the grid is represented by:  
* Physical parameters (teff, logg, ..)  
* Family designation
* Wavelengths and intensities, which are not loaded until necessary.

## Format of the grids
Each grid should be stored in its own directory in the folder grids. Within this directory it is mandatory to create a file named 'gridlist'. Each row of this file contains: 1) Filename, and 2) set of physical parameters for which the spectrum was computed i.e. teff, logg, z, microturbulent velocity.. The number of parameters and their kind have to be the same for each record in the list.

## Where are grids registered. 
As was said in the previous paragraph. The order of the parameters is not arbitrary. It is defined within following file: synthetic/definitions.py. Here it is defined, where to look for the table with parameters and synthetic spectra (i.e 'gridlist'). The Python dictionary 'grid_files' then defines following:
* identification =  The name of a group of synthetic spectra. This identification has to be pass as mode, when the synthetic grid is constructed.  
* directories = For each identification a list of directories, which will be loaded together and which are present in folder grids.  
* columns = for each identification, names of each column of parameters in the file 'gridlist'.
* families = for each directory a string defining to which family does the spectra in the directory belong.

## What is family?  
Your synthetic spectra can come from two different grids, where the measure of approximations was different. If your grids if your grids overlap in a set of parameters you naturally want to use the better grid. For this purpose there are families, because you can give different weights to different families. 

## How to setup my own grid?  
