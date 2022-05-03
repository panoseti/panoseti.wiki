Summary of a web interface to PanoSETI data and data products.

Currently this is a prototype.
It's located
[here](https://setiathome.berkeley.edu/panoseti/),
on the server that used to host SETI@home.
Three data files (in the old HDF5 format) are
stored there.
They have been processed with the pulse finding and image extraction programs.
Eventually we should

* Move this to its own server.
* Automate the process of moving files there after observing runs, and processing them.
* Expand the range of data products and visualizations.

## Main page

Currently a list of the data files.
Eventually: an interface for browsing data files.

[View](https://setiathome.berkeley.edu/panoseti/)

[Source](https://github.com/panoseti/panoseti/blob/master/web/index.php)

## Data file page

Links to the data products for a particular data file.
Currently:

* Image data.
* Pulse data for a sampling of pixels.

If the file has data from 2 domes, there are separate links for each dome.

[example](https://setiathome.berkeley.edu/panoseti/data_file.php?name=PANOSETI_LICK_2021_07_15_05-04-15.h5)

[Source](https://github.com/panoseti/panoseti/blob/master/web/data_file.php)

## Image data

An interface for viewing the 32x32 images in grayscale,
with buttons for moving forward and backward by various amounts.

[Example](https://setiathome.berkeley.edu/panoseti/image.php?file=PANOSETI_LICK_2021_07_15_05-04-15.h5&module=0&frame=108000)

[Source](https://github.com/panoseti/panoseti/blob/master/web/image.php)

## Pulse data

Links to pulse-related data for a particular pixel, including

* A histogram of intensity values for the pixel.
* For each pulse duration:
    * The intensity of all pulses as a function of time
    * The mean of pulse intensities
    * The standard deviation of pulse intensities
    * Pulses above 3 sigma
    * A form for showing pulses above a given thresshold.

[Example](https://setiathome.berkeley.edu/panoseti/pulse.php?file=PANOSETI_LICK_2021_07_15_05-04-15.h5&module=0&pixel=128)

[Source](https://github.com/panoseti/panoseti/blob/master/web/image.php)

## Implementation

The web pages are implemented by PHP scripts.
They use the Bootstrap CSS system, with a dark-background style.

Graphs use the [D3.js](https://d3js.org/) javascript library.
You can use the mouse to zoom or pan graphs.
This is very slow for graphs with lots of data points,
so we also provide zoom/pan buttons which select subsets of the data.