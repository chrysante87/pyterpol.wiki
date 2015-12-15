# Regions
Setting up regions is again a task, which is not done automatically, but has to be carried out by the user. Using spectra to define the fitted regions is dangerous, because the spectra might be corrupted with non-stellar signal (tellurics, interstellar lines, cosmics) or instrumental effects.

## Region properties
Each region is defined by following properties:
* **name** optional parameter, name of the region. Although it is not as important to name your region as it is for components, it is better.
* **wmin** minimal wavelength in Angstrom
* **wmax** maximal wavelength in Angstrom
* **groups** groups is a Python dictionary saying which group will be fitted on this region for each parameter.

In general it is completely sufficient to set up the minimal and maximal wavelength. 

## Treating groups
Imagine a situation, where you think, that you star behaves oddly and it seems that some lines correspond to different spectral type. Pyterpol allows you to clone certain set of parameters (say teff) and fit a separate value for each region. If you want to use this feature, you have to define pairs (parameter; group).

## Default group assignment
The default behavior is following:
* Each new region is assigned different group for luminosity fraction lr. Pyterpol does that, because it is intended for modelling of binary and multiple stars. In binaries is the fractional luminosity function of wavelength. User can easily override this by setting lr group for each region.
* All parameters (except lr) are assigned group equal to zero, because the remaining parameters are unlikely to change with the wavelength. If they do, it can point to a limitation of our model or to some abnormality of the studied object.

## Setting up a RegionList
Only few steps are needed:
* create an empty RegionList
* add regions

And that is it. [Here](example_RegionList) is an example showing how one should proceed.

**Mild warning:** RegionList has several methods, which allow change of the class attributes. If you want the pyterpol to function correctly you should use only methods of the Interface class.



  

