What happens if Astropy and LSST have equivalent code but the LSST version is significantly faster?  What do we do if a computation involving AstroPy objects needs to be moved to C++ for faster iteration or GIL-free multithreading?

Do we use the Astropy code? Use the LSST classes? Patch the Astropy code with the LSST implementation (presumably using Cython)?

This section (will) provide some current benchmark comparisons of similar functionality.