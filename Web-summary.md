A web interface for browsing PanoSETI data and data products
is [here](https://visigoth.ucolick.org/).
You'll need to create an account (see below) and log in.
The pages are as follows.

## Main page

A list of observing runs.

## Observing run page

A list of the files comprising the run:

* Data files
* Ancillary files (config files, etc.)

## Data file page

Links to data derived from the given file.

* Pixel value histogram
* Frame browser
* Movies: .mp4 files showing the data at 25 FPS
* An interface for creating new movies with specified min/max pixel values and durations.
* Pulse data for a sampling of pixels.

## Frame browser

Lets you browse the file one frame at a time,
and move forward or back by 1 frame or 1 second.

## Pulse data

Links to pulse-related data for a particular pixel, including

* A histogram of intensity values for the pixel.
* For each pulse duration:
    * The intensity of all pulses as a function of time
    * The mean of pulse intensities
    * The standard deviation of pulse intensities
    * Pulses above 3 sigma
    * A form for showing pulses above a given thresshold.

## Creating an account

Log in to visigoth and run web/add_account.php.

## Implementation

The web pages are implemented by PHP scripts.

The site is hosted on the server that used to host SETI@home.
Eventually we should move it to its own server.

Graphs use the [D3.js](https://d3js.org/) javascript library.
You can use the mouse to zoom or pan graphs.
This is very slow for graphs with lots of data points,
so we also provide zoom/pan buttons which select subsets of the data.