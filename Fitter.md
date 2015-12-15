# Fitting environment
Pyterpol comes with several fitting engines attached. They are all third-party software, which also means that the engines are time-tested. 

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
