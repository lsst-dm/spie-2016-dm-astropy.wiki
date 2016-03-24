An LSST `Exposure` is the fundamental class specifying an image and associated metadata. It consists of image data, a mask image, a variance image, a bounding box, calibration and detector information, generic metadata, WCS, and PSF. The data arrays are represented as `Image` objects that are themselves numpy-like arrays.

An overview of the Exposure class hierarchy:

![Exposure Hierarchy](images/exposure-dependencies.png)

The Astropy equivalent is the [NDData](http://astropy.readthedocs.org/en/stable/nddata/index.html) that consists of a numpy array as a primary image, a mask, dict-like metadata, units and uncertainty (the form of the uncertainty is configurable). By default the mask is a boolean mask rather than a bit mask (possibly under redesign based on LSST input). Slicing is supported by using a mix-in and creating a subclass. An Astropy-based `Exposure` could be built up on top of an `NDData`.
