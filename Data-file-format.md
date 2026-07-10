PanoSETI uses a custom format (PanoSETI File Format, or PFF) for data files.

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
we can convert PFF files to either of those formats.
This is easy to do.

## Directory structure

The results of a PanoSETI observing run
(typically one night and two domes)
are stored in a single directory.
This directory contains three kinds of files:

* Static metadata: configuration information,
which doesn't change during the run.
This is stored in a plain JSON file.
* Dynamic metadata: info that changes during the run,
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

<img width="25%" height="auto" alt="PFF-diagram" src="https://github.com/user-attachments/assets/cccb81be-4f62-4022-99dd-ee17276cd149" />


A PFF file is a sequence of blocks,
each of which contains either a JSON doc or a binary image.

* A JSON block begins with a '{' character (the first character of the doc)
and ends with '\n\n'.
* In image and PH files, JSON blocks all have the same size;
this makes it possible to see to the ith frame of a file.
* A binary image is preceded by a '*' character.

If a file consists entirely of JSON blocks (e.g. meta-data)
if will be a text file consisting of the JSON docs separated by blank lines.

For different types of data packet, the file formats are a little bit different.
* ph256 packet:
  * json header: 124 bytes
    * quabo_num: it shows the packet is from which quabo;
    * pkt_num: it shows the packet num, which can be used for the packet loss check;
    * pkt_tai: White Rabbit time, integer part, only 10bits are valid;
    * pkt_nsec: White Rabbit time, nanosecond part;
    * tv_sec: local machine time about when receives this packet, integer part;
    * tv_usec: local machine time about when receives this packet, microsecond part;
  * raw data: 512 bytes
    * 2 bytes per pixel;
    * int16 type (baseline is subtracted, so the value can be negative.).
* ph1024 packet:
  * json header: 492 bytes
    * quabo_0:
      * pkt_num: it shows the packet num, which can be used for the packet loss check;
      * pkt_tai: White Rabbit time, integer part, only 10bits are valid;
      * pkt_nsec: White Rabbit time, nanosecond part;
      * tv_sec: local machine time about when receives this packet, integer part;
      * tv_usec: local machine time about when receives this packet, microsecond part;
    * quabo_1:  
      The same as quabo_0;
    * quabo_2:
      The same as quabo_0;
    * quabo_3:  
      The same as quabo_0;
  * raw data: 2048 bytes
    * 2 bytes per pixel;
    * int16 type (baseline is subtracted, so the value can be negative.).  
* mov-8/mov-16 packet:
  * json header: 492 bytes
    * quabo_0:
      * pkt_num: it shows the packet num, which can be used for the packet loss check;
      * pkt_tai: White Rabbit time, integer part, only 10bits are valid;
      * pkt_nsec: White Rabbit time, nanosecond part;
      * tv_sec: local machine time about when receives this packet, integer part;
      * tv_usec: local machine time about when receives this packet, microsecond part;
    * quabo_1:  
      The same as quabo_0;
    * quabo_2:
      The same as quabo_0;
    * quabo_3:  
      The same as quabo_0;
  * raw data: 1024 bytes for mov-8, 2048 bytes for mov-16 packet:
    * 1byte per pixel for mov-8; 2 bytes per pixel for mov-16;
    * uint16 type.  

## Data in PFF file corresponding to the physical pixel map
We have two kinds of PFF files:
* PFF file for ph256 mode, which contains 256 pixels of data  
<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/d90c5c93-b800-4153-917b-07c009656997" />


* PFF file for ph1024/move-8/mov-16, which provides 1024 pixels of data  
<img width="1758" height="500" alt="image" src="https://github.com/user-attachments/assets/0bc933b2-8a4a-4400-abe6-1148a4900eb8" />

 

## API (C++)

    void pff_start_json(FILE* f);
    void pff_end_json(FILE* f);
    void pff_write_image(FILE* f, int nbytes, void* image);

    int pff_read_json(FILE* f, string &s);
    int pff_read_image(FILE* f, int nbytes, void* img);

See [pff_test.cpp](https://github.com/panoseti/panoseti/blob/master/util/pff_test.cpp) for example usage.

## API (Python)

Read:

    read_json(f)
    read_image_16(f)

See [pff_test.py](https://github.com/panoseti/panoseti/blob/master/util/pff_test.py) for example usage.

## Docs on other formats

FITS:
* [short](https://heasarc.gsfc.nasa.gov/docs/software/fitsio/quick/)
* [long](https://heasarc.gsfc.nasa.gov/docs/software/fitsio/c/c_user/cfitsio.html)
* [cookbook](https://heasarc.gsfc.nasa.gov/docs/software/fitsio/cexamples/cookbook.c)
* [PDF](https://www.astro.louisville.edu/software/xmccd/archive/xmccd-4.1/xmccd-4.1e/docs/cfitsio/cfitsio.pdf)
* [keywords](https://heasarc.gsfc.nasa.gov/docs/fcg/standard_dict.html)

[HDF5](https://support.hdfgroup.org/HDF5/doc/RM/RM_H5Front.html#LowLevelAPIs)

