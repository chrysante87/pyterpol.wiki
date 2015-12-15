# Model
The basic unit of the StarList is a **component**. A component represents one star of the modeled multiple system. Each component is given by a set of physical parameters. Each component is given a name (either by user or by default).

## Parameter
Each physical parameter is wrapped within class Parameter, because for fitting there are more information needed than just a value of the parameter. The properties of each parameter are following:
* **name** name of the parameter, which applies throughout pyterpol, it can be one of the grid parameters (teff, logg, z, ..) or radial velocity rv, rotational velocity vrot, or relative luminosity lr.
* **value** value of the parameter
* **vmin** minimal allowed value of the parameter
* **vmax** maximal allowed value of the parameter
* **unit** obligatory unit of the parameter (including [AstroPy](http://www.astropy.org/) is planned, but it has not been done yet).
* **fitted** flag whether the parameter is to be optimized
* **group** group of parameters, they are explained further
* **type_def** type of the parameter

## Introducing groups
Imagine that you want to fit several spectra. It is very likely that parameters such as effective temperature do not very much in time, but especially radial velocity is going to vary especially if you are working with binaries. How to deal with such problem?
* You can fit each spectrum separately, but then you are not making advantage of the fact that some parameters do not vary from spectrum to spectrum.
* You can clone say radial velocity - to have one for each spectrum, while keeping the remaining parameters (logg, vrot...) the same for the set of observed spectra.

And that's what the groups are for. They say, which parameters are fitted on which region and spectrum. Although user could set groups by himself. Although StarList maintains components and their parameters, it does not have influence on the choice of groups.

## Setting up a StarList
It is very fast:  
* Create an empty StarList.  
* Attach components.  

See example [here](StarList_example).  

**Mild warning:** StarList has several methods, which allow change of the class attributes. If you want the pyterpol to function correctly you should use only methods of the Interface class.
