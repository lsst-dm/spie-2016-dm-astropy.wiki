Astropy provides an extensive set of time libraries in the form of `astropy.time`, which uses the ERFA library.
An extensive set of timescales and systems are supported and bulk conversions can be performed.
The LSST time routines are written in C++ in the `daf_base` package (`lsst.daf.base.DateTime`).
They support the TAI, UTC and TT timescales, and JD, MJD and epoch-based systems and a leap second table is hard-coded into the C++.

An experimental implementation of the C++ layer reimplemented using `astropy.time` can be found on the [u/timj/call-python branch](https://github.com/lsst/daf_base/tree/u/timj/call-python) of `daf_base` using a Python layer from the LSST [python experiments repository](https://github.com/lsst-dm/python-experiments).
`boost.python` is used to simplify the Python calling layer which leads to some issues relating to SWIG being used elsewhere.
This experiment demonstrated that it is possible to replace a LSST C++ class with calls to Astropy although there are some inconsistencies between the two implementations on leap days.

One caveat with python calling C++ that calls python is that you have to be very careful during linking at run time to ensure that the python library being used by the main process matches the python library being loaded from the C++ module.
This can be tricky when the python binary has the load path to a specific python library burned in but the shared library of C++ code uses the library loader path to locate a `libpython`.