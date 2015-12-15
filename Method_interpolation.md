# Interpolation method
Say, we want to interpolate a point x = (teff, logg, z,..).   

* The program first searches tables of parameters for every spectrum and creates lists of locally available parameters. What does this mean? In general grids are not homogeneous i.e., there are not as many points in logg for teff = 10000 K as it is for 12000 K. In order to adapt for that user can specify only the MAXIMAL number of spectra, that can come into interpolation. The true number is set according to the number of locally available values, which can for some parameters be 2-3. If our point x lies outside the grid the program stops. EXTRAPOLATION IS NOT ALLOWED.

* Program performs several checks - for example it does not interpolate in parameter, which lies exactly at a point of our grid and loads all spectra that will be used for interpolation. These spectra are not deleted from the memory until the program ends, because we may need those spectra more times during fitting.

* The interpolation is then carried out on 2D rectangular grids. The spectra fluxes are interpolated sequentially in wavelength and a second grid parameter (e.g. teff, logg, z,..). Cubic splines are used for the interpolation, but their order depends on the number of locally available grid values n. This means that the order of the spline k is equal to n-1 if n < 4 or k = 3 if n >= 4. The fuction that carries out the interpolation was taken from [SciPy library](http://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.RectBivariateSpline.html#scipy.interpolate.RectBivariateSpline).

* The resulting spectrum is then wrapped into SyntheticSpectrum class.  

The whole algorithm is very simple. Have a look at the [implemetation of the interpolation.](Implementation_interpolation). It shows how the user should interpolate in the grid with the pyterpol. See also tests and examples, which are located in teh main directory.