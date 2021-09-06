A "pulse", roughly speaking, is a brief period of higher-than-average
light intensity from a particular point on the sky.
If the duration of a pulse is less than the frame rate
(e.g. 20 usec for 50K frames/sec)
it will appear as a high value in one frame,
or possibly two consecutive frames.
To detect longer pulses (up to, say, 1 sec duration)
with good sensitivity,
we need to look at sums of pixel values over longer periods of time.
This document describes algorithms for detecting such pulses.

The power from a pulse may be spread out across adjacent pixels.
For now we consider only single pixels.

## Segments and canonical segments

If v0, v1, ... are the samples from a given pixel,
a "segment" is a contiguous set of these:

S = (vn, ... vm).

and the "value" of the segment is the sum of these samples:

V(S) = vn+...vm.

To find pulses, we want to find segments S for which V(S)
is significantly larger than the local average of segments of that length.

Looking at all possible segments (up to some size limit)
would be computationally hard;
we probably couldn't do it in real time, even with GPUs.
So instead we restrict ourselves to:

* Segment lengths that are a power of two samples. With 50K samples/sec we might go out to 64K samples, or slightly more than a second. In this case there would be 16 lengths.
* For a given segment length, we look at 4 phases. E.g. for the 64K segment length we'd look at segments at the 0, 16K, 32K and 48K offsets from multiples of 64K.

We call these "canonical segments".
The idea is that for any actual segment S (i.e. a pulse),
there is some canonical segment C such that
the overlap of S and C constitutes most of S and most of C,
and therefore V(C) would be well above average,
allowing us to detect the pulse.
We should quantify this "scallop effect".
But in any case it wouldn't be hard to increase the density
of segment length and/or phases.

## Where pulse finding is done

Pulse finding can be done off-line with image data.
It can also be integrated with data acquisition,
so that high-cadence image data is recorded only when pulses are detected.

## Coincidence between domes

If we're observing with two domes,
we'd expect to see a pulse in corresponding pixels in both domes.
So we could add an additional trigger criterion, e.g.:
if we detect a 3-sigma pulse in dome A,
require a 2-sigma pulse of similar time and duration
in the corresponding pixel in dome B,
and conversely.
This would remove Cherenkov bursts and noise.