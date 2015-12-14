# Interpolation 
The interpolation is on a rectangular grid. Say, we want to interpolate a point x = (teff, logg).   

* The program first searches tables of parameters for every spectrum and creates lists of locally available parameters. What does this mean? In general grids are not homogeneous i.e., there are not as many points in logg for teff = 10000 K as it is for 12000 K. In order to adapt for that user can specify only the MAXIMAL number of spectra, that can come into interpolation. The true number is set according to the number of locally available values, which can for some parameters be 2-3. If our point x lies outside the grid the program stops. EXTRAPOLATION IS NOT ALLOWED.

