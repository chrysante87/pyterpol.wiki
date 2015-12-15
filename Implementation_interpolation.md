# Class SyntheticSpectrum
This class wraps every synthetic spectrum. It main purpose is to carry spectrum (wavelength and intensity) and its properties (such as teff, logg, etc.). It is also able to modify the loaded spectrum:  
* Rotating it to a certain projected rotational velocity vsini.
* Shifting it in radial velocity rv.  
* Shrinking it by flux fraction lr.
* Modifying it to have a KOREL shape (i.e. even if its lr < 1.0, its continuum = 1.0)
* Truncating it.
* Interpolating itself to any wavelength sampling.
The class is also able to plot underlying spectrum.

All these features are presented in [following example](example_SyntheticSpectrum).

# Class SyntheticGrid
This class wraps all synthetic spectra in a grid, maintains their list and interpolates in them. Each spectrum within the grid is represented by:  
* Physical parameters (teff, logg, ..)  
* Family designation
* Wavelengths and intensities, which are not loaded until necessary.

## Format of the grids
Each grid should be stored in its own directory in the folder grids. Within this directory it is mandatory to create a file named 'gridlist'. Each row of this file contains: 1) Filename, and 2) set of physical parameters for which the spectrum was computed i.e. teff, logg, z, microturbulent velocity.. The number of parameters and their kind have to be the same for each record in the list.

## Where are grids registered. 
As was said in the previous paragraph. The order of the parameters is not arbitrary. It is defined within following file: synthetic/definitions.py. Here it is defined, where to look for the table with parameters and synthetic spectra (i.e 'gridlist'). The Python dictionary 'grid_files' then defines following:
* **identification** the name of a group of synthetic spectra. This identification has to be pass as mode, when the synthetic grid is constructed.  
* **directories** for each identification a list of directories, which will be loaded together and which are present in folder grids.  
* **columns** for each identification, names of each column of parameters in the file 'gridlist'.
* **families** for each directory a string defining to which family does the spectra in the directory belong.

## What is family?  
Your synthetic spectra can come from two different grids, where the measure of approximations was different. If your grids if your grids overlap in a set of parameters you naturally want to use the better grid. For this purpose there are families. Once your grid is set, you can say, which spectra family is better by 
calling the method set_grid_order(l), where l is the list of the families in your grid listed according to their quality, the best one is the first.  

## How to setup my own grid?  
1. Create a directory within the folder grids.  
2. Copy your spectra and interpolate them to 0.01 Angstrom step in the wavelength. This step is not mandatory, but the spectra will be otherwise interpolated to this step.
3. Create list of the synthetic spectra and their parameters. Remember each spectrum must have the same number and order of parameters.
4. Go to synthetic/defaults.py and create a record in the dictionary according to the description in the preceding paragraphs. That is it. Your grid should be available, when you construct the class SyntheticGrid(mode='name_of_my_mode').

## Controlling the interpolation
The interpolated spectra are obtained through method 'get_synthetic_spectrum' of the SyntheticGrid class. The size of the spectra can be controlled with three different keywords:
* **order** says how many spectra will be used for interpolation in each parameter. By default it is set to 2, meaning that linear interpolation will be used. Since loading the spectra is the most time-demanding part of the execution, lowering this number will increase the speed, but at the cost of precision. My experience is that the precision does not improve for orders > 4.
* **step** is the wavelength difference between two points of spectra. By default it is set to 0.01. Lowering the step will speed up the interpolation part, but you spectra will have lower resolution.

Short tutorial on how to work with the SyntheticGrid class are [here](example_SyntheticGrid).