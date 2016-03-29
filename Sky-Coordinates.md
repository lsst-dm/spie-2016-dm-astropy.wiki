Sky coordinates are used to specify a position on the sky, optionally with an epoch and observer location.

LSST coordinates are handled in the `lsst.afw.coord` class and are implemented in C++.
Supported coordinate systems are ICRS, FK5, Galactic, Ecliptic and Topocentric, and coordinates can be converted between those systems so long as appropriate additional information such as observer location and epoch are provided where appropriate.
No external libraries are used and all transformations are implemented in the LSST code base.
Outside of tests for the class itself, a simple search indicates that all LSST code currently uses ICRS apart from one line in a mapper in `obs_lsstSim` that uses FK5 to correct some older simulation data.

Astropy coordinates (`astropy.coordinates`) are significantly more advanced in
terms of supported systems and the key transformations are implemented using
the ERFA library (a derived BSD-licensed version of the IAU SOFA reference library).
Astropy can also handle bulk conversions using numpy arrays as inputs and outputs.
The class is defined in Python and so can not be called from C++ directly.

A comparison of the AFW transformations with other coordinate packages has been done and is shown in the following table.
There are disagreements of approximately 0.25 arcsec between Astropy Galactic coordinates and LSST Galactic coordinates. 

(From @eteq:) Note that the disagreement above is *probably* due to the ambiguity in the definition of Galactic coordinates - i.e., should the E-terms of aberration be included, other subtle FK4<->FK5 definitional distinctions, etc.

<table align="center">
<tr><th width="80">
<th width="80">astropy
<th width="80">kapteyn
<th width="80">novas
<th width="80">palpy
<th width="80">pyast
<th width="80">pyephem
<th width="80">pyslalib
<th width="80">pytpm
<tr><th>ecliptic &#8594; fk5
<td> &mdash;
<td class="green">0.000000<br>0.000000<br>0.000000<br>0.000000<td class="orange">0.036619<br>0.032998<br>0.042000<br>0.009518<td class="orange">0.062989<br>0.057502<br>0.074091<br>0.016668<td class="orange">0.036183<br>0.032943<br>0.041557<br>0.008885<td 
class="green">0.000035<br>0.000031<br>0.000040<br>0.000009<td class="orange">0.060108<br>0.054226<br>0.068848<br>0.015144<td class="red">702.803563<br>633.570340<br>804.627022<br>177.140546<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>ecliptic &#8594; galactic
<td> &mdash;
<td class="orange">0.233024<br>0.209609<br>0.269161<br>0.062635<td> &mdash;
<td class="orange">0.194338<br>0.174825<br>0.223076<br>0.050910<td class="orange">0.205593<br>0.185669<br>0.238655<br>0.055531<td class="orange">0.228785<br>0.204926<br>0.263054<br>0.061089<td class="orange">0.225175<br>0.203098<br>0.258736<br>0.058588<td
 class="red">702.768252<br>633.489400<br>804.523334<br>177.116960<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>ecliptic &#8594; icrs
<td> &mdash;
<td class="orange">0.027330<br>0.024660<br>0.031674<br>0.007067<td class="orange">0.036183<br>0.032942<br>0.041557<br>0.008885<td class="orange">0.039035<br>0.035422<br>0.045753<br>0.010518<td class="orange">0.036070<br>0.032835<br>0.041186<br>0.009060<td> &mdash;
<td class="orange">0.042304<br>0.038740<br>0.048760<br>0.010580<td> &mdash;
<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>fk5 &#8594; ecliptic
<td> &mdash;
<td class="green">0.000000<br>0.000000<br>0.000000<br>0.000000<td class="orange">0.036620<br>0.032998<br>0.042000<br>0.009518<td class="orange">0.063328<br>0.057304<br>0.074092<br>0.017004<td class="orange">0.036442<br>0.033079<br>0.041557<br>0.008934<td class="green">0.000035<br>0.000031<br>0.000040<br>0.000009<td class="orange">0.059455<br>0.053652<br>0.068848<br>0.015781<td class="green">0.000001<br>0.000001<br>0.000001<br>0.000000<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>fk5 &#8594; galactic
<td class="orange">0.233433<br>0.210064<br>0.269161<br>0.061791<td class="orange">0.233434<br>0.210064<br>0.269160<br>0.061791<td> &mdash;
<td class="orange">0.234462<br>0.211103<br>0.270482<br>0.062089<td class="orange">0.234462<br>0.211103<br>0.270482<br>0.062089<td class="orange">0.228084<br>0.205476<br>0.263092<br>0.060186<td class="orange">0.234462<br>0.211103<br>0.270482<br>0.062089<td class="orange">0.304420<br>0.276291<br>0.354182<br>0.080552<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>fk5 &#8594; icrs
<td class="orange">0.026856<br>0.024571<br>0.031674<br>0.007105<td class="orange">0.026856<br>0.024571<br>0.031674<br>0.007105<td class="orange">0.020125<br>0.018223<br>0.023147<br>0.005180<td class="orange">0.026856<br>0.024571<br>0.031674<br>0.007105<td class="orange">0.026856<br>0.024571<br>0.031674<br>0.007105<td> &mdash;
<td class="orange">0.026856<br>0.024571<br>0.031674<br>0.007105<td> &mdash;
<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>galactic &#8594; ecliptic
<td> &mdash;
<td class="orange">0.234223<br>0.211341<br>0.269161<br>0.060377<td> &mdash;
<td class="orange">0.192975<br>0.173902<br>0.223074<br>0.051277<td class="orange">0.207816<br>0.187346<br>0.238654<br>0.053262<td class="orange">0.229480<br>0.206608<br>0.263054<br>0.059036<td class="orange">0.223042<br>0.201880<br>0.258734<br>0.059661<td class="red">1839.457237<br>1665.544607<br>2111.934502<br>473.198533<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>galactic &#8594; fk5
<td class="orange">0.234223<br>0.211341<br>0.269161<br>0.060377<td class="orange">0.234223<br>0.211341<br>0.269161<br>0.060377<td> &mdash;
<td class="orange">0.235517<br>0.212366<br>0.270481<br>0.060687<td class="orange">0.235517<br>0.212366<br>0.270481<br>0.060687<td class="orange">0.229514<br>0.206637<br>0.263092<br>0.059045<td class="orange">0.235517<br>0.212366<br>0.270481<br>0.060687<td class="orange">0.300819<br>0.274950<br>0.354173<br>0.078688<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>galactic &#8594; icrs
<td class="orange">0.211553<br>0.190867<br>0.243484<br>0.055115<td class="orange">0.211553<br>0.190867<br>0.243484<br>0.055115<td> &mdash;
<td class="orange">0.212873<br>0.191916<br>0.244836<br>0.055433<td class="orange">0.212873<br>0.191916<br>0.244836<br>0.055433<td> &mdash;
<td class="orange">0.212873<br>0.191916<br>0.244836<br>0.055433<td> &mdash;
<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>icrs &#8594; ecliptic
<td> &mdash;
<td class="orange">0.026856<br>0.024571<br>0.031674<br>0.007105<td class="orange">0.036442<br>0.033079<br>0.041557<br>0.008934<td class="orange">0.039584<br>0.035443<br>0.045753<br>0.010416<td class="orange">0.035980<br>0.032811<br>0.041186<br>0.008881<td> &mdash;
<td class="orange">0.041976<br>0.038389<br>0.048760<br>0.010879<td> &mdash;
<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>icrs &#8594; fk5
<td class="orange">0.026855<br>0.024571<br>0.031674<br>0.007105<td class="orange">0.026855<br>0.024571<br>0.031674<br>0.007105<td class="orange">0.020125<br>0.018223<br>0.023147<br>0.005180<td class="orange">0.026855<br>0.024571<br>0.031674<br>0.007105<td class="orange">0.026855<br>0.024571<br>0.031674<br>0.007105<td> &mdash;
<td class="orange">0.026855<br>0.024571<br>0.031674<br>0.007105<td> &mdash;
<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
<tr><th>icrs &#8594; galactic
<td class="orange">0.211167<br>0.190437<br>0.243485<br>0.055551<td class="orange">0.211167<br>0.190437<br>0.243484<br>0.055551<td> &mdash;
<td class="orange">0.212345<br>0.191501<br>0.244837<br>0.055854<td class="orange">0.212345<br>0.191501<br>0.244837<br>0.055854<td> &mdash;
<td class="orange">0.212345<br>0.191501<br>0.244837<br>0.055854<td> &mdash;
<th align="left">Median<br>Mean<br>Max<br>Std.Dev.
</tr>
</table>

***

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
