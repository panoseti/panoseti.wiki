The output of a PanoSETI observation run is a directory containing a number of files.
This document describes how these files and directories are named.

## Goals

* Encode info about files.
The directory and file names together should encode enough attributes
(date/time, observatory, data product, etc.)
that data analysis software can find the files it needs just by
looking at their names,
without needing to open and read the files themselves, or consulting a file catalog.
* Extensible: we may add more attributes over time.
It should remain possible to parse older filenames.
* Human readable: it should be fairly easy to see
attribute values by looking at the names.

Eventually we may develop a "file catalog" system for locating files,
where info about files is stored in a database.
At that point file names won't matter,
but we may as well keep the convention described here.

## Name structure

Each name is a set of name/value pairs, notated as 'name_value'.
These pairs are separated by periods.

Names and values may not contain '_', '.', or space.

In theory the order of pairs shouldn't matter,
but for readability let's use the order below.

## Directory names

Name format: `obs_Lick.start_2022-02-01T05:29:34Z.runtype_eng.pffd`

'obs' is the observing location: 'Lick', 'Palomar', etc.

'start' is the date/time when the observing run started,
in ISO 8601 format (the Z means UTC).

runtype is

* 'sci'for science (on-sky observation)
* 'cal' for calibration (pointing start, flux calibration, internal source)
* 'eng' for engineering (testing, debugging)

## File names

Name format: `start_2022-02-01T07:30:08Z.dp_img16.bpp_2.dome_0.module_14.seqno_5.pff`

'start' is the start date/time for this file, formatted as above.

'dp' is the data product: 'img8, 'img16', or 'ph16'

'bpp' is the bytes per pixel: 1 or 2.

'dome'is the dome: 0/1.

'module' is the module ID: 0..255

'seqno' is the sequence number for this combination of data product, dome, and module: 0,1,...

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