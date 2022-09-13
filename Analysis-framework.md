There are various types of analysis and post-processing of PanoSETI data:

* Image pulse finding
* PH coincidence between domes
* Generate basic statistics (pixel value histograms etc.)
* Generate movies and other visualizations
* Find repeated events in a pixel disc over all runs.

There may be more analysis types as time goes on.

Each analysis type may involve either

1. a single observing run (typically, all the files of a particular type)
1. a set of observing runs (possibly all of them)

An "analysis" is the execution of an analysis program on some data.
Each analysis has attributes:

* The version of the analysis code.
Algorithms may evolve over time.

* A set of parameters (e.g. thresholds).

This document describes a framework for PanoSETI data analysis.

## Goals

The first goal of the framework is support iterative algorithm development.
To this end, we store a complete history of analyses and their results.
In particular, for each analysis:

* the software version
* who performed the analysis, and when
* the parameters that were used
* the output files
* A set of comments, e.g. to observe where the analysis worked well or poorly.

This makes it possible, for example

* to compare the output of different software versions
on the same data, and evaluate algorithm changes.
* to compare the results of different parameter sets on given data.

The second goal of the framework is to make it easy for us to do analyses and view their results.
To this end, the primary interface is Web-based.
Through this interface, users (scientists and developers) can

* do an analysis, with given parameters,
on given data (a file, a run, or a set of runs)
* browse analyses; e.g. see all the analyses of a given file
* view the results of an analysis (as graphs, tables etc.),
together with the parameters, software version, etc.
* add comments or tags to an analysis.

Scientists can also do analyses using a command-line interface.
The results of these analyses should be visible on the web,
in the same framework.

The third goal of the framework is to allow new analysis programs to be plugged in with minimal additional work.

## Directory structure

The results of a given analysis are stored in an "analysis directory".
The name of the directory is the ISO datetime when the analysis was done.
The directory contains:

* A JSON file "summary.json" containing the software version,
the analysis parameters, the user name, and so on.
* A JSON file 'comments.json" containing comments and tags.
* The output files of the analysis.

The directory may contain subdirectories;
for example, image pulse analysis might create a subdirectory per pixel.

Each analysis type has a name: "image_pulse", "ph_coincidence", etc.

Analysis results are stored in a directory hierarchy:

```
analysis/
    persistent_pulse/     # analyses that involve multiple observing runs
        datetime/    # an analysis run directory
            summary.json
            comments.json
            output files and directories
        ...
    ...
    run0/
        img_pulse/     # analyses that involve a single observing run
            datetime0/
                 summary.json
                 comments.json
                 output files and directories
            datetime1/
            ...
        type1/
            ...
    run1/
    ...
```

The output is a type-specific set of files and directories.
For example, for image pulse the structure is:
```
module_1/
    all_pixels/
        thresh_0
        ...
        thresh_15
    pixel_0/
        thresh_0
        ...
        thresh_15
    ....
module_254/
    ...
```

## Interface code for an analysis type

To integrate in the framework, an analysis type must provide some pieces of PHP code.
Here's an example for image pulse analysis.

* ```img_pulse.inc``` provides a function ```img_pulse_form()``` that prints
a web form for entering the analysis parameters (window sizes, thresholds, etc.).

* ```img_pulse_run.php``` is a handler for this form.
It assembles the parameters (passed via GET) then runs a Python program
(```img_pulse.py```) that does the analysis.

* ```img_pulse_show.php``` generates a web page showing the results of an analysis.
Its GET arguments are the name of the observing run and the name of the analysis directory.

The Python script that does the analysis (```img_pulse.py```) imports a module ```analysis_util```
that provides the following functions:
```python
make_analysis_dir(analysis_type, run=None)
```
This creates the analysis directory (whose name is the current date/time) and returns its path.
It changes its group owner to panosetigraph and makes it group writeable.
```
make_dir(path)
```
This creates a directory (within the analysis directory)
and changes its group ownership and permissions as above.
