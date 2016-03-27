LSST Table Usage and Features
=============================

Usage
-----

### Detection

1. Create an empty table with (logically) a minimal schema containing just fields for IDs, Footprints, and perhaps some Flags.  We could also create the full schema (as we do now) and leave empty fields to filled in later, but this is less than ideal as it requires the full schema to be known earlier.  This will be done in Python.

2. Detect Footprints as above-threshold regions, grow them (merging as needed), then add a record with Footprint and a generated ID for each distinct Footprint.  The original Footprint container (before grow+merge) need not itself be a table object, but making it one could provide some benefits (note that this requires making a kind of table object that knows how to grow and merge itself).

The original Footprint container must be accessible from C++ (for appending only), but the second need only be available from Python.


### Association/Deblending

1. Spatially match multiple two-level (Source/Peak) tables.

2. Merge Footprints and the Peaks within them that overlap, while somehow combining their schemas (some fields will be common, others will not).  Possibly add new fields to track the origins of different records.  Unclear how we'd want to write this if we have more than one level of parent/child.

2. Iterate over Sources (each with a Footprint), then iterate over Peaks, creating new Source records for each Peak.

Current design uses table records for both a Source-container (and hence Footprint-container) and a Peak-container and manipulates them in C++.


### Measurement

1. Iterate over Sources, (logically) add columns for outputs from measurements.  At present, measurement must inform earlier stages of its schema so it can be given a table with blank columns to fill.

Currently accessed in both Python and C++ (depending on plugin), one row at a time.

In the future, we'll need save outputs that consist of a nested table of Monte Carlo samples for each object.


### Flag Propagation

1. Spatially match single-level (Source) tables.

2. Copy fields from one table to the other.

Matching is currently done in C++, field-copying is done in both C++ and Python (can be implemented in either).


### Ingest

1. Infer SQL schemas from schema exposed by Python library.

2. Load table data into SQL database.

Want to invoke from Python; could implemented ingest in either language.


### Analysis

- Run queries against SQL databases and import into tables.

- Join (on 1-to-1 IDs) tables with different columns (renaming them in some cases) into a single table.

- Spatially match tables.  Possibly join as above, or maybe just do nested iteration over matches.

- Filter tables on boolean expressions.

- Extract NumPy arrays of columns.

All analysis can be assumed to be Python.


Features
--------

(specifically, those outside the NumPy-column data model used by `astropy.table`)

- Boolean fields packed into bits.  Could drop support for this at the expense of more storage and memory use.  Perhaps more concern about loss of "flags are free" philosophy (which encourages verbosity in reporting errors) than actual cost of existing flags.

- ORM layer for simple objects: points, ellipses.

- Embedding for more complex objects like Footprints (i.e. associate objects with records even when we can't unpack those objects into a fixed number of scalar columns).

- Aliases or some other mechanism for marking canonical measurements.
