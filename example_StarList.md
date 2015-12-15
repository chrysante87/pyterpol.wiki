```python
"""
This script demonstrates capabilities of the StarList class.
"""

import pyterpol
################################## BARE MINIMUM #########################################

# create an empty class
sl = pyterpol.StarList()

# pyterpol knows a set of parameters, which are given to a component
# these parameters are teff, logg, z, lr, vrot and rv. Therefore
# adding component is possible by just calling:
sl.add_component()

# review
print sl
```

```
Component: component0
name: rv value: 0.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 10000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 0.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 3.5 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 1.0 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.0 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 

```

```python
# in general it is better to name the component, because
# than it is easier to identify what belongs to what:
sl.add_component('secondary')

# review
print sl
```

```
Component: component0
name: rv value: 0.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 10000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 0.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 3.5 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 1.0 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.0 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 
Component: secondary
name: rv value: 0.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 10000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 0.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 3.5 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 1.0 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.0 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 
```

```python
# and the best is to pass values of all parameters
sl.add_component('tertiary', teff=15000., logg=4.0, vrot=10., rv=-20., lr=0.1, z=1.6)

# review
print sl
```

```
Component: component0
name: rv value: 0.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 10000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 0.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 3.5 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 1.0 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.0 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 
Component: tertiary
name: rv value: -20.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 15000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 10.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 4.0 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 0.1 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.6 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 
Component: secondary
name: rv value: 0.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 10000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 0.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 3.5 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 1.0 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.0 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 
```

```python
# what if we do not want the component to have some parameters?
# just pass None for the parameter and forbade pyterpol
# froim using defaults
sl.add_component('quaternary', teff=None, logg=None, vrot=10., rv=-20., lr=0.1, z=None, use_defaults=False)

# In a rare case, when we want to define a parameter,
# which is not listed among the default ones, we can
# add a parameter using method add_parameter_to_component.
# First one must pass name of the component to which
# we add the data (See why it is better to set your
# component names:-) and after that just pass attributes
# of a parameter.
sl.add_parameter_to_component(component='secondary', name='Stupid_parameter',
                              value=6, unit='half_a_dodo', fitted=False,)

# Nevertheless if you grid is given by parameters not
# listed among the default ones, we encourage you
# to add the parameter to default ones.

#review
print sl
```

```
Component: quaternary
name: rv value: -20.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 0.1 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 10.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
Component: component0
name: rv value: 0.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 10000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 0.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 3.5 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 1.0 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.0 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 
Component: tertiary
name: rv value: -20.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 15000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 10.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 4.0 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 0.1 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.6 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 
Component: secondary
name: rv value: 0.0 vmin: -1000.0 vmax: 1000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: teff value: 10000.0 vmin: 6000.0 vmax: 50000.0 fitted: False group: 0 _typedef: <type 'float'> 
name: vrot value: 0.0 vmin: 0.0 vmax: 500.0 fitted: False group: 0 _typedef: <type 'float'> 
name: logg value: 3.5 vmin: 0.0 vmax: 5.0 fitted: False group: 0 _typedef: <type 'float'> 
name: lr value: 1.0 vmin: 0.0 vmax: 1.0 fitted: False group: 0 _typedef: <type 'float'> 
name: z value: 1.0 vmin: 0.0 vmax: 2.0 fitted: False group: 0 _typedef: <type 'float'> 
name: Stupid_parameter value: 6 vmin: None vmax: None fitted: False group: None _typedef: None 
```

```python
# What if we want to see a list of all defined physical parameters
print sl.get_physical_parameters()
```

```
['Stupid_parameter' 'logg' 'lr' 'rv' 'teff' 'vrot' 'z']
```

```python
############################### END OF THE SAFE ZONE ####################################

# Here will be demonstration of additional methods, which are not needed for
# usage of the class. It may potentialy be dangerous to use them, if
# your StarList has been added to a interface.

# TODO
```