There are a number of options available for integrating Astropy into the LSST science pipelines software.

### Root and Branch

This is the extreme option with full integration into the Astropy universe. In this scenario AFW is removed completely and replaced with Astropy classes. Where Astropy is lacking, replacement (pure python) code is submitted to Astropy core and becomes part of Astropy and used by LSST. Higher level LSST routines such as the measurement algorithms are re-implemented as Astropy affiliate packages using standard Astropy conventions. Where it is deemed that there are performance hotspots the code is implemented first in Cython and as last resort in C/C++ called from Cython. These packages do not directly link to C++ from other packages but are isolated.

### Astropy Interfaces, Hybrid Implementations

Largely replace afw with Astropy adoption and new Astropy-affiliate packages, but implement many new low-level packages in C++ (probably with Cython bindings, but ctypes, pybind11, and others should be considered) and maintain a C++ API across packages.  Existing afw code would determine the scope of new packages and provide some implementations, but interfaces would be based on Python and Astropy conventions and principles.  Where needed, C++ implementations of Astropy core classes would be provided that can be seamlessly substituted for Astropy pure-Python or limited-Cython versions.  The dividing line between C++ and Python could move slightly or considerably to favor more Python, with the goal being prototyping in Python with easy "lifting" to C++ where performance requirements demand it.

### Gateway

In this scheme, the LSST C++ code remains unchanged (modulo some possible tweaks for more pythonic APIs) but at the boundary between C++ and Python additional gateway methods are added that allow items like AFW tables and coordinate objects to be converted to Astropy equivalents. This gateway must be bidirectional and allow the Astropy objects to be transformed to the C++ versions when passed to LSST C++ implementations. This leaves the C++ intact and requires no changes to build systems. Code writers are left to decide whether a particular source file will use the LSST python code or Astropy-based code.

We could change the coding standard to specify that all new Python code should use the Astropy gateway.

### End user

In this scheme there are no changes made to any of the LSST software stack to integrate with Astropy. Butler plugins are written to enable LSST format data files ("Exposures" and catalogs) to be imported directly into native Astropy objects based on `nddata` and `astropy.table`. This would be designed to make it easy for Level 3 external users to leverage their existing knowledge of Astropy to quickly come up to speed with and make use of LSST data products. It is conceivable that SDQA could also use this approach to provide external validation of LSST products without being biased by using the same code to verify that is used to generate the products. There would be no expectation that L1 or L2 pipelines would be using Astropy infrastructure or algorithms.

### Allow Astropy as required

Make no changes to our codebase or policies but approve use of Astropy in the LSST codebase when justified through feature availability and approved by code review. Preference would still be given to using native LSST classes where they exist. An obvious first step is to switch LSST from `pyfits` to `astropy.io.fits`. This is an evolutionary approach that would be driven by needs as they arise during development but not requiring any integration of LSST into the Astropy community.