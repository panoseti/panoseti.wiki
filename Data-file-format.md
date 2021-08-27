PanoSETI uses its own format (PanoSETI File Format, or PFF) for data files.

## Goals
The goals of PFF are:
* Speed of writing files; in particular, minimizing CPU usage and disk bandwidth.
* Compactness: avoid wasted space in files.
* Extensibility: be able to add new metadata items
and still parse older files.
* Ease of parsing in multiple languages (at least C++, Python, and PHP).
* Keep different data products separate,
e.g. so that remote users can copy only what they need.
* Robustness: if the process writing a PFF file crashes at any point,
the resulting partial file can still be parsed.

In contrast with HDF5 and FITS, PFF files are not self-describing.
To parse a file, you need to know what it contains (e.g. 8 or 16 bit images).
We put this information in the filename.

If someone wants to look at PanoSETI data
using software that understands only FITS or HDF5,
it will be easy to convert PFF files to either of those formats.

## Directory structure

The results of a PanoSETI observing run
(typically one night and two domes)
are stored in a single directory.
This directory contains three kinds of files:

* Static meta-data: configuration information,
which doesn't change during the run.
This is stored in a plain JSON file.
* Dynamic meta-data: info that changes during the run,
perhaps once per second.
This is stored in a PFF file for robustness.
* Data product files.

Each (data product, module) pair is stored in a sequence of files;
when a file reaches a size threshold (1 GB or so) a new file is started.

The naming conventions for these directories and files
is described [here](pff_file_names).

The set of data products is described [here](data_products).

The metadata files are described [here](metadata).

## File format
A PFF file is a sequence of blocks,
each of which contains either text (e.g. a JSON doc) or a binary image.
Each block starts with a "block type" byte:

    1: text block
    2: binary image block

Text blocks are terminated with a zero byte.

## API (C++)