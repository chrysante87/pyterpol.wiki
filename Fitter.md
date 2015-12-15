# Fitting environment
Pyterpol comes with several fitting engines attached. They are all third-party software, which also means that the engines are time-tested. Interface to all fitting engines and the procedure itself is the **class Fitter**.

# The class Fitter
This class setups the chosen fitting environment. This means passing the initial set of parameters, passing parameters, which control the the fitting environment (e.g. tolerance for the change of the chi^2 or number of iteration). The class also runs the fitting and maintains a list of all iterations (and writes those into user-specified file). At the end the class saves the resultant set of parameters.

# Setting up the fitter
User only has to choose a fitter using function choose_fitter and that is it. Note however that one should use only the method in the Interface, which is superior to the one in class Fitter.

An example of setting up the fitter and its usage is [here](example_Fitter).

## Registered fitting engines
Here is the list of all registered fitting environments:
* [Nelder-Mead Simplex from library SciPy](http://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.fmin.html#scipy.optimize.fmin), local minimizer, does not use bounds.
* [Nelder-Mead Simplex from library NLOPT](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Nelder-Mead_Simplex), local minimization, uses bounds.
* [Sbplx from library NLOPT](http://ab-initio.mit.edu/wiki/index.php/NLopt_Algorithms#Nelder-Mead_Simplex), local minimizer, uses bounds.
* [Differential evolution from library SciPy](http://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.differential_evolution.html#scipy.optimize.differential_evolution), global minimization, uses bounds.

Any minimizer that does not use bounds should not be used with Pyterpol. **Use minimizers, that use bounds. If pyterpol runs out of the grid during the fitting, it will end with an error.**

# Adding a new environment
A new fitting engine can be added 'temporarily' or permanently.
* Temporary solution means using the compute_chi2 method of the class Interface as an input to an arbitrary minimization algorithm.
* Permanent solution is more tricky.
    + User has to add the minimization engine to the dictionary 'fitters' in interface/fitter.py. This means setting several variables: 
        - **par0type** - says what kind of information is used to start the fitter, typically it is either value, or limit.
        - **optional_kwargs** - a list parameters, which control the fitting environment.
        - **object** - is the minimizer if it can be added. For NLOPT minimizers it is not possible na they are setup differently.
        - **environment** - minimizer type defined. This serves only for NLOPT minimizers.
        - **uses_bounds** - flags saying whether the minimizers respect bounds. 
        - **info** (optional) - information on the minimizer.
    + In simple cases (like minimizers from scipy library), creating a record within dictionary is enough. In more complicated cases one also has to set a method to the Fitter class, which readies the minimizer.
    + It may also be necessary to adjust the __call__ method of the Fitter class, to accommodate for the subtleties of the minimizer.  
