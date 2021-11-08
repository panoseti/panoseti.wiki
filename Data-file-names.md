The output of a PanoSETI observation run is a directory containing a number of files.
This document describes the rules for naming these files and directories.

## Goals

* Encode info about files.
The directory and file names together should encode enough attributes
(date/time, observatory, data product, etc.)
that data analysis software can find the files it needs just by
looking at their names,
without needing to open and read the files themselves, or to consult a file catalog.
* Extensible: we may add more attributes over time.
It should remain possible to parse older filenames.
* Human readable: it should be fairly easy to see
attribute values by looking at the names.

Eventually we may develop a "file catalog" system for locating files,
where info about files is stored in a database.
At that point file names won't matter,
but we may as well keep the convention described here.

## Name structure

Each name is a set of name/value pairs, notated as 'name=value'.
These pairs are separated with commas.

Names and values may not contain '=', ',', or space.

In theory the order of pairs shouldn't matter,
but for readability let's use the order below.

## Directory names

Name format: `loc=LOC,st=START_TIME,run_type=RUN_TYPE`

LOC is the observing location: 'Lick', 'Palomar', etc.

START_TIME is the date/time when the observing run started,
formatted as `Fri_Aug_27_14:27:37_2021`.
Note: this is in the time zone of the computer used to record data.
In theory it should include the time zone name,
but curiously the glibc strptime() function doesn't parse this.

RUN_TYPE is

* SCI for science (on-sky observation)
* CAL for calibration (pointing start, flux calibration, internal source)
* ENG for engineering (testing, debugging)

## File names

Name format: `st=START_TIME,dp=DATA_PRODUCT,bpp=BYTES_PER_PIXEL,dome=DOME,module=MODULE,seqno=SEQNO`

START_TIME is the start date/time for this file, formatted as above.

DATA_PRODUCT is the data product:

BYTES_PER_PIXEL is the bytes per pixel: 1 or 2.

DOME is the dome: 0/1.

MODULE is the module number: 0..39

SEQNO is the sequence number for this combination of data product, dome, and module: 0,1,...

## API (C++)

Structures for the attributes in directory and file names:

    struct DIRNAME_INFO {
        string observatory;
        double start_time;
        string run_type;
    };

    struct FILENAME_INFO {
        double start_time;
        DATA_PRODUCT data_product;
        int pixel_nbytes;
        int dome;
        int module;
        int seqno;
    };

Each of these structures has member functions

    void make(string&)
    int parse(char*)

for creating a name that encodes the attributes,
and for parsing such a name.