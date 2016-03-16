
* How can we make Astropy and LSST C++ co-exist?
    - For example Footprints library? C++ affiliate package using Cython with Astropy Python interface.
    - Should LSST have a C++ dict class? Maybe wrapped around libpython (but what about the GIL)? Does our C++ need to be standalone?
* How can we investigate performance implications and mitigations?
    - ensure that our approach does not preclude performance enhancements later (e.g. via Cython nogil).
* Which of the integration options should we focus on?
* How can we demonstrate that we can migrate to Astropy within the constraints of MREFC?
* Handling bit columns in tables. Do we just expand them into boolean columns.
* Can we efficiently make QTables from AFW Tables?
* NDData questions:
    - How easy is it to make NDData subclass that uses bit masks not boolean mask?
         - This has been done in `ccdproc` with [CCDData](http://ccdproc.readthedocs.org/en/latest/api/ccdproc.CCDData.html#ccdproc.CCDData) `FlagCollection`.
    - Does NDData track PARENT vs LOCAL (PIXEL vs GRID in Starlink-speak).
    - What happens if NDData eventually mandates gWCS for WCS? Would it be possible to define an interface for the WCS methods required by NDData thereby allowing pluggable WCS?
* Discuss region handling? Masks vs STC-S region specifications?
* Modeling vs LSST fitting? Can we have a modeling demo? Is modeling fast enough if it calls into C++ repeatably versus being done entirely in C++?