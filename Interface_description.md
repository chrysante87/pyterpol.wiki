# The Interface
We have seen how pyterpol wraps the model, observation, wavelength regions and fitting environment. Nonetheless classes wrapping these parts themselves are unable to produce any results, because they represent only a piece of information, which is useless without the remaining ones. That is where the class Interface comes, because its main purpose to secure communication between the modules. It also serves as an interface for the user, who should not access the individual constituents once they are attached to the interface, but use the tools provided by the Interface. Interface can be save/loaded if we want to pause our work and pick it up later and it is able to plot the results and export the synthetic spectra.

# Setting up the interface

1. Set up StarList and RegionList. It is not mandatory to set up the Fitter and the ObservedList. Fitter can be set up with one line later. ObservedList has to be attached only if we need want to fit. Otherwise we are allowed to produce only the synthetic spectra.  
2. (Optional) set properties of grids (see [description the synthetic grid](Implementation_interpolation).). These are:
    * **mode** - defines the grid that will be used.
    * **order** - number of spectra that participate on interpolation in one parameter. By default it is set to two.
    * **step** - wavelength step. By default it is set to minimal step of the observed spectra divided by two.
    * **padding** - the synthetic spectrum has to be shifted in RV when it is compared to the observed spectrum. Extracting synthetic spectra from the grid to exactly match the fitted regions is dangerous. Therefore each synthetic spectrum is extracted longer on each side by several Angstroms. The default value is 20. 
