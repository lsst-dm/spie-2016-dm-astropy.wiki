What functionality exists in AFW math that is not available in numpy or scipy? `lsst.afw.math` contains mathematical functions such as Chebyshev polynomials, warping kernels, and splines. Those functions that are missing from numpy/scipy should probably be pushed upstream, and afw.math removed.

Astropy uses the modeling framework and `astropy.convolution`.