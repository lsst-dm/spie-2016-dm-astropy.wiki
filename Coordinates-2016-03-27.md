Russell Owen (of LSST), Erik Tollerud and Adrian Price-Whelan (of AstroPy) met 2016-03-27 to discuss the integration of AstroPy Coords and LSST Coords. Notes are by Russell.

LSST is not particularly tied to its implementation of coordinates (which is written in C++), but it needs something to use for WCS and sky positions in catalogs. AstroPy coordinate seem well designed and Russell thinks LSST would prefer to use them where possible, but what about the use of coordinate classes in C++? Fortunately LSST is not making heavy use of of these, so it almost certainly unnecessary to reimplement AstroPy's package in C++ or continue to try to maintain equivalent capabilities.

LSST will do the following, with the hope and expectation that only a very minimal subset of its coordinate classes need be preserved in C++, which is then either always wrapped as an AstroPy ICRSCoord in Python, or can be trivially converted to one:

- Determine if it is feasible to mandate use of ICRS everywhere in LSST C++. At present we pretty much do this, but this is tied up with the issue of replacing our WCS classes (can we make them general while mandating ICRS in C++?).
- Determine which methods coordinates are being used in C++

Erik pointed out that if LSST does duplicate existing methods, such as to compute angular separation, that these give identical results in C++ and Python.

In addition, Russell will submit proper feedback about the following aspects AstroPy coordinates:

- Request support for Topocentric coordinates (no refraction)
- There are several outstanding pull requests for handling offsets, including an approximation that allows delta-long, delta-lat, but works poorly near the pole, and more general offsets along the arc of a great circle. Russell will suggest only supporting offsets along a great circle, but allow them to be specified as delta-long, delta-lat, as follows:

  - length of arc = sqrt(delta-long^2 + delta-lat^2)
  - angle from long to arc at starting point = atan2(delta-lat, delta-long)

See also https://github.com/lsst-dm/astropy-integration/wiki/Sky-Coordinates