# Installation
To install pyterpol under Linux:  

1. Download the code either by downloading zipped file, or by using Git: 
**git clone https://github.com/chrysante87/pyterpol.git**.

2. Add pyterpol to the PYTHONPATH enviromental variable. In linux you need to add the following line to the ".bashrc" directory located in your home address: 
**export PYTHONPATH="${PYTHONPATH}:$ADDRESS"**, 
where $ADDRESS is the path to directory containing the cloned repository.

3. Setup the synthetic grids according to [these instructions](Implementation_interpolation).  

# Prerequesities
* [AstroPy](www.astropy.org)
* [corner](http://corner.readthedocs.io/en/stable/install.html#using-pip) (Easiest installation is with [pip](https://pip.pypa.io/en/stable/))
* [emcee](http://dan.iel.fm/emcee/current/user/install/)
* [matplotlib](http://matplotlib.org/users/installing.html)
* [NLopt](http://ab-initio.mit.edu/wiki/index.php/NLopt)
* [NumPy](http://www.scipy.org/scipylib/download.html)
* [python 2.6.\*/2.7.\*](https://www.python.org/)
* [SciPy 0.15.1 and higher](http://www.scipy.org/scipylib/download.html)

# Ubuntu installation from scratch

