# Introduction
If one only needs to create synthetic spectra, one can simply use only the part of the code, described in the section [Interpolation](Interpolation). That is the first purpose of pyterpol. The second purpose is to compare the synthetic spectra with observed ones and search best match by means of chi-square minimization. The second purpose requires us to create model of each component of the system (a set of synthetic spectra), compare it to observed spectra and optimize the parameters given by the model.

# Interface 
Interface is a set of classes wrapped within a class, which should the user use to carry out the comparison of observed and synthetic spectra. The main constituents of the class are:
* [StarList](StarList) - this class wraps parameters which define our model.
* [RegionList](RegionList) - this class wraps all fitted regions.
* [ObservedList](ObservedList) - this class wraps the set of observations.
* [Fitter](Fitter) - this class wraps the fitting environment.
* [SyntheticGrid](Interpolation_implementation) - this class wraps the grid of synthetic spectra.

Although each of these constituents has several methods to change its content (aka. the attribute). Once they are wrapped with the Interface class, they should be only changes using methods of the Interface. Interface is responsible for the communication between these modules, for creation of comparisons, passing of correct parameters to the fitter, computation of chi-square. It is also equipped with several plotting functions, which allow the user to check individual comparisons, fitting.

View description of each sub-class before you jump to work with the Interface. A more thorough description of the class is given [here](Interface_description).

