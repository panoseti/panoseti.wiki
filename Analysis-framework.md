There are various types of analysis of PanoSETI data:

* image pulse finding
* PH coincidence between domes
* Generate basic statistics (pixel value histograms etc.)
* Generate movies and other visualizations
* search for repeated events in a pixel disc over all runs.

There will be more types as time goes on.

Each analysis type may involve either

1. a single observing run (typically, all the files of a particular type)
1. a set of observing runs (possibly all of them)

An "analysis" is the execution of an analysis program on some data.
Each analysis has attributes:

* The version of the analysis code.
Algorithms may evolve over time.
We want to keep a history of results,
and be able to compare the output of different versions.

* A set of parameters (e.g. thresholds).
We want to be able to compare the results of different parameter sets.

## Goals

We currently have a web interface for browsing and viewing data (observing runs and files).
I propose that we extend this interface to include analysis.
Through the web interface, users (scientists and developers) can

* do an analysis, with given parameters,
on given data (a file, a run, or a set of runs)
* browse analyses; e.g. see all the analyses of a given file
* view the results of an analysis (as graphs, tables etc.),
together with the parameters, software version, etc.
* add comments or tags to an analysis.

Scientists should also be able to do analyses using a command-line interface.
The results of these analyses should be visible on the web,
in the same framework.

We need a framework that provides these functions,
and that allows new analysis programs to be plugged in with little additional work.
A design for this framework is sketched below.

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

## Web code

Each analysis type must provide

* A PHP script that displays the result of an analysis.

* A PHP script that displays a form for doing an analysis
(i.e. the parameters) and a handler for this form
that performs the run (typically by running a Python script).