There are various types of analysis of PanoSETI data:

* image pulse finding
* PH coincidence between domes
* Generate basic statistics (pixel histograms and so on)
* Generate movies and other visualizations
* search for repeated events in a pixel disc over all runs.

There will be more types as time goes on.

Each analysis type may involve either

1. a single observing run (typically, all the files of a particular type)
1. a set of observing runs (possibly all of them)

An "analysis run" is the execution of an analysis program on some data.
Each analysis run has

* A version of the analysis code.
Algorithms may evolve over time.
We want to keep a history of results,
and be able to compare the output of different versions.

* A set of parameters (e.g. thresholds).
We want to be able to compare the results of different parameter sets.

## Goals

We currently have a web interface for browsing and viewing data (observing runs and files).
I propose that we extend this interface to include analysis.
Through the web interface, users (scientists and developers) can

* do an analysis run, with given parameters,
on given data (a file, a run, or a set of runs)
* browse analysis runs; e.g. see all the analyses of a given file
* view the results of an analysis run (as graphs, tables etc.),
together with the parameters, software version, etc.
* add comments or tags to an analysis run.

Scientists should also be able to do analyses using a command-line interface.
The results of these analyses should be visible on the web,
in the same framework.

We need a framework that provides these functions,
and that allows new analysis programs to be plugged in with little additional work.
A design for this framework is sketched below.

## Directory structure

The results of a given analysis run are stored in an "analysis run directory".
The name of the directory is the ISO datetime when the run was done.
The directory contains:

* A JSON file "info.json" containing the software version,
the analysis parameters, the user name, and so on.
* A JSON file 'comments.json" containing comments and tags.
* The output files of the analysis

The directory may contain subdirectories;
for example, image pulse analysis might create a subdirectory per pixel.

Each analysis type has a name: "image_pulse", "ph_coincidence", etc.

Analysis results are stored in a directory hierarchy:

```
derived/
    persistent_pulse/     # analyses that involve multiple observing runs
        datetime/    # an analysis run directory
            info.json
            comments.json
            output files
        ...
    ...
    run0/
        image_pulse/     # analyses that involve a single observing run
            datetime/
                 info.json
                 comments.json
                 output files
    run1/
    ...
```

## Web code

Each analysis type must provide

* A PHP script that displays the result of an analysis run.

* A PHP script that displays a form for doing an analysis run
(i.e. the parameters) and a handler for this form
that performs the run (typically by running a Python script).