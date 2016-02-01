A key core functionality of Astropy is broad support for unit manipulation and quantities. A quantity is an object representing a value and associated unit. When quantities are combined mathematically units are validated and transformed to ensure compatibility. This allows an entire class of bugs, such as radians/degrees misunderstanding, to be eliminated from the code base.

Astropy documentation: http://astropy.readthedocs.org/en/stable/units/index.html

An example notebook: https://github.com/spacetelescope/AAS2016/blob/master/notebooks/aas2016_Units.ipynb

Quantities should be carefully considered for adoption in LSST. They could be adopted throughout the LSST Python code without affecting the C++ layer so long as care is taken to convert quantities to scalars with the correct unit at the C++ boundary.