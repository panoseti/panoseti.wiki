There are different analysis types:

* image pulse finding
* PH coincidence
* search for repeated events in a pixel disc over all runs.

Each analysis may involve

1. a single PFF file
1. a pair of PFF files in the same run
 (corresponding modules from different domes)
1. a single run
1. a set of runs (possibly all runs)

Also, each analysis has

* A version of the analysis code.
Algorithms may evolve over time.
We want to be able to compare the output of different versions.

* A set of parameters (e.g. thresholds).
We want to be able to compare the results of different parameter sets.

## Goals

We currently have a web interface for browsing and viewing data.
I propose that we extend this interface to include analysis.
Through the web interface, users (scientists) can

* do an analysis, with given parameters,
on given data (a file, a run, or a set of runs)
* browse analyses; e.g. see all the analyses of a given file
* view the results of an analysis (as graphs, tables etc.),
together with the parameters, software version, etc.
* add comments or tags to the results of an analysis

Scientists should also be able to do analyses using a command-line interface.
The results of these analyses should be visible on the web,
in the same framework.

## Directory structure

The results of a given analysis are stored in an "analysis directory".
The name of the directory is the ISO datetime when the analysis was done.
The directory contains:

* A JSON file "info.json" containing the software version,
the analysis parameters, the user name, and so on.
* A JSON file 'comments.json" containing comments and tags.
* The output files of the analysis

Each analysis type as a name: "image_pulse", "ph_coincidence", etc.

Analysis results are stored in a directory hierarchy

```
derived/
    image_pulse/     # analyses that involve multiple runs
        datetime/
            info.json
            comments.json
            output files
        ...
    ...
    run0/
        image_pulse/     # analyses that involve a single run
            datetime/
                 info.json
                 output files
    run1/
    ...
```