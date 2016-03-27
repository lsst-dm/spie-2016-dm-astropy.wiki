# (Some) Notes from Image/NDData discussion

Notes (and errors) by John Parejko

## Attendees

LSST: John Parejko, Russell Owen, Robert Lupton
AstroPy: Perry Greenfield, Nadia Dencheva, Adam Ginsburg, Axel Donath, James Turner

## LSST Image summary

Image has xy0.
Image has mask plane (could be fancy object with more than 64 bits)
Image has no metadata.
Image is transposed compared to Numpy.

## Doing math on masked images

What does `nd1 + nd2` mean?
What does `nd1.mi + nd2.mi` mean?

Adding xy0:
 * Indexing understands boundary boxes.
 * To add things with xy0, you have to be explicit about the boundary box:
  * mi1[mi2.bbox] += mi2

## Uncertainty

 * LSST requires the variance in MI. This can live in the base class because you know the variance as soon as you read out (you know the CCD gain/noise).
 * Note: we are not propagating the full 4kx4k covariance matrix per pixel!
 * Perry: cases where the use of the variance is unclear.
 * Do we make users carry around all the explicit errors (covariances and all the complicated things)? It's probably correct, but people will have problems.
 * Alternative: don't wire a single variance per pixel into the base class.
  * "uncertainty" can be a stack of uncertainties.
  * RHL: "The right thing" is to carry all your variances and covariances separately.
  * RHL: I wouldn't necessarily push this on someone else's base class.
 * After resampling, there are correlations in the mask plane. What do you do?
  * The right thing is carry around all the transformations that have been done to the image, so you can propagate the mask bits.
  * Sample Mask bits: saturated, cosmic ray, trailing object, detected object, ...
  * When you resample, you could bilinear interpolate and or the bits.
  * RHL: One can probably treat the mask plane "simply" but probably not the uncertainty.

## Interleaving data/mask/uncertainty

 * Nice to prevent cache hits.
 * Makes critical the question of whether uncertainty is included.
 * Could make uncertainty an "infinite" iterator when it hasn't been defined.

## How to combine data where uncertainty was variance or stddev.

 * We can just say "you can't do that" and raise exception.
 * uncertainty will need to know what kind of uncertainty it is.
 * Warning; A 5-local-sigma detection is in terms of the variance plane.
 * The LSST realization of the astropy object can just have a variance plane (or whatever it needs).
 * RO: what if we just say that the base class always is variance. If you want something more complicated, you use the more complicated class?
 * Adam: users have said they don't want any simple variance at the base level.
 * Uncertainty is a very light wrapper object.
 * RHL: we can give you two examples: one for variance, and one for covariance.
 * RHL: we track and update the variance and bits as the data is reduced (bias, dark, flat). Add in bits as part of the pipeline (e.g. vignetted area, bad column that was interpolated over). All that info goes into the source table.

## How do we go forward?
 
 * We all have agreed on a "MaskedImage" API.
 * Can LSST hand off our MaskedImage to AstroPy?
 * Big problem: axes order. This is a serious issue.
  * Could make the astropy view handle the transposition.
  * That could result in serious performance problems (someone expects last axis to be 1, etc.)
  * Would be confusing by those working in C++ and python together.
  * JimBosch: not actually a problem with how things are represented in memory.
 * Can make what looks like numpy ufunc access, etc. Not clear that is a good idea at all. e.g. what does image exponentiation mean?
  * You can't get a numpy array on all the bits independently. What does a ufunc on the variance mean?

## What should go into masked image?

 * data
 * mask
 * xy0
 * units - performance is a concern, but may not be.

 * uncertainty - separated in a subclass.

## What happens with metadata?

 * Metadata that we know about should produce objects.
 * RHL: The code should never look at anything in the "metadata" that hasn't been pulled out into an object.

## How do we actually go forward?

 * From LSST's standpoint, we should make our MaskedImage a view like a (new) NDData.
 * It's not clear that we want to end up with precisely one implementation (in astropy).
