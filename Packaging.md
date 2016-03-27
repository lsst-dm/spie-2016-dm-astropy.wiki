
* Pim demonstrates cython working beautifully with C++.
* @ctslater experimenting with `python setup.py build` for AFW.
* @eteq strongly supportive of `python setup.py build`, Sphinx docs and standardized testing (pytest but he thinks even `unittest` is a step too far). Does not feel that we have to migrate LSST package template to Astropy affiliate template but worth having a look to see how much it would be to support C++ cython.
* @mjuric stating that there should be option of LSST packages installing into standard tree (unversioned). In favor of dynamically generating `setup.py` using `scons`. Still needs EUPS installer to work. `setup.py` would not require the user of the code to use EUPS.
* @mjuric suggesting that EUPS on pypi is doable (with `python setup.py install`). Need to think about whether we could switch to `conda`.
* @eteq advocates Astropy helpers that help with testing and doc generation.
* Christoph Deil worries about dependency tracking of source code in python setup.py (when to rebuild when a file changes) and whether setuptools can do parallel builds. He suggests setup.py using scons... (whereupon we end up with a setup.py that imports eups and scons).