# The Interface
We have seen how pyterpol wraps the model, observation, wavelength regions and fitting environment. Nonetheless classes wrapping these parts themselves are unable to produce any results, because they represent only a piece of information, which is useless without the remaining ones. That is where the class Interface comes, because its main purpose to secure communication between the modules. It also serves as an interface for the user, who should not access the individual constituents once they are attached to the interface, but use the tools provided by the Interface. Interface can be save/loaded if we want to pause our work and pick it up later and it is able to plot the results and export the synthetic spectra.

# Setting up the interface

1. Set up StarList. It is not mandatory to set up the RegionList, the Fitter and the ObservedList. Fitter can be set up with one line later. ObservedList has to be attached only if we need want to fit. Otherwise we are allowed to produce only the synthetic spectra. RegionList can be omitted only if ObservedList was attached - than pyterpol will create regions with length equal to length of the spectra. 
2. (Optional) set properties of grids (see [description the synthetic grid](Implementation_interpolation)). These are:
    * **mode** - defines the grid that will be used.
    * **order** - number of spectra that participate on interpolation in one parameter. By default it is set to two.
    * **step** - wavelength step. By default it is set to minimal step of the observed spectra divided by two.
    * **padding** - the synthetic spectrum has to be shifted in RV when it is compared to the observed spectrum. Extracting synthetic spectra from the grid to exactly match the fitted regions is dangerous. Therefore each synthetic spectrum is extracted longer on each side by several Angstroms. The default value is 20.
3. Run setting up and you are good to go.

## What does setting up mean?
When you run setup Interface does following things in the background:
* Correctly read or create groups, because we will have one parameter (say effective temperature) as many times as many groups were defined for it.
* Create a SyntheticGrid for each spectral region. Having one grid with very long spectra is unfortunately more time and memory demanding.
* Create a Synthetic spectrum for each region and component.
* Create a list of eligible comparisons. An eligible comparison is correct match of region, components and groups.
* Populate the comparisons with synthetic spectra.

From this point pyterpol is ready to plot the comparisons or run the fitting. An example showing how to setup Interface is shown [here](example_setup_Interface).

## How are groups setup?
Groups define, which parameter is fitted where. If the user wants to be super-cautious, he or she should set them up manually. A more lazy user can take advantage of the default behavior of Interface, which is following: 

1. Interface first looks at regions and checks what groups were defined for them. If there are more groups for one parameter, Interface clones the parameter in StarList and assigns it a new group. Typically two different wavelength regions have different relative luminosity. When you create StarList you immediately notice that there is only one parameter for each kind, so to add more parameter Interface clones the existing one, but assigns it different group.

2. Second the Interface evaluates each observation and creates radial velocity group for each observation and region. Meaning that if there are two regions within an observed region, a separate radial velocity is set for each.  

In both cases the default behavior can be overridden by setting the groups manually. 

There is a special regime implemented, which allow to fit an arbitrary parameter separately to each spectrum, while keeping the remaining ones common for the spectra. This regime overrides the default group assignment, 
so it has to be specified before the Interface is setup.

# Running a fit
It is straightforward:
* flag parameters that you want to fit as fitted.
* for these parameters set initial values and boundaries (vmin and vmax). **Setting boundaries is crucial**, because pyterpol will end with an error if the fitter travels outside the grid. 
* choose a fitting engine and optionally set engine-specific parameters.
* run the fit.

There are several fitting environments. In general the global ones are at least an order of magnitude slower than local ones, but the likelihood that local minimizer finds the global minimum is low as shows [this example](example_Fitter). To see how is the preceding algorithm carried out in pyterpol, see [example on the fitting](example_fit_Interface).



## Estimating errors
A  simple method to estimate the errors using the convergence of fitting engine is developed, but not fully implemented. **The idea behind the error estimation is following:** 
* If the fit was correct, the resulting ch-square would have chi-square distribution, whose shape is dependent on the number of degrees of freedom *df. 
* **Our model is generally incorrect**, therefore our result will not yield correct chi-square. 
* We estimate three *sigma confidence interval for a chi-square distribution having the same *df as our model.
* We get the ratio *r between the minimal and maximal value of the confidence interval (df+h/df-h).
* We assume that even if the absolute chi-square values are incorrect the shape of its distribution is correct and that the minimal limit is reached with the minimization algorithm. 
* We assume that all results found with minimization engine lying within interval (*min, *min x *r) are correct results. The error bars of parameters are then estimated as minimal and maximal value of each parameter within this interval.

## Writing the result
Usually we are comfortable with three results: 1) a set of parameters minimizing the chi-square, 2) uncertainties, 3) corresponding synthetic spectra. 

1. A set of the optimal parameters can be written, by calling method save of the Interface class. This method writes down representation of the class. Later we can get back to work by using the load method of the Interface. **A method which would write down the optimal parameters is still missing.**  
2. Not implemeted.
3. Synthetic spectra for each region, component and group can be written with the method **write_synthetic_spectra** of the class Interface.

## Plotting the result
Interface is able to plot several types of images (each has a dedicated method), which may help us in the investigation of the binary and the result of fitting. The method are following.

1. **plot_all_comparison** - plots all eligible comparisons.  
2. **plot_convergence** - plots convergence of the minimization engine, both parameters and chi-square. It is constructed from the fitting log.
3. **plot_covariances** - plots covariance and variance based on the convergence of the minimizer. (Co)variance is estimated with the procedure described in paragraph 'Estimating errors'. It is constructed from the fitting log.

**An example showing various outputs that can pyterpol generate (including plots) is** [here](example_plot_Interface).


