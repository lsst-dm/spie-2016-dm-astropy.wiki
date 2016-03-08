What happens if Astropy and LSST have equivalent code but the LSST version is significantly faster?  What do we do if a computation involving AstroPy objects needs to be moved to C++ for faster iteration or GIL-free multithreading?

Do we use the Astropy code? Use the LSST classes? Patch the Astropy code with the LSST implementation (presumably using Cython)?

This section (will) provide some current benchmark comparisons of similar functionality.

(From @eteq): it's important to know that the Astropy community is very open to performance enhancement *in Astropy* to address bottlenecks that might be critical for LSST.  So current performance shouldn't be considered indicative of future performance: there's probably optimization overhead available in many places because we focus on the API first and optimize more when requested.