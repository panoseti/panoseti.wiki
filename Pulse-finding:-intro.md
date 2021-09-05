Multi-scale pulse finding

Suppose a module operates in image mode at 50K frames/sec (20 usec per frame).

A pulse of 20 usec or less will appear as a pixel value, in a single frame,
that is large relative to the average of recent values in that pixel.
But to detect longer pulses (up to, say, 1 sec duration)
with good sensitivity,
we need to look at sums of pixel values over longer periods of time.

If v0, v1, ... are the samples from a given pixel,
a "segment" is a contiguous set of these:

S = (vn, ... vm).

and "value" of the segment is the sum of these samples:

V(S) = vn+...vm.

To find pulses, we want to find segments S for which V(S)
is significantly larger than the local average for segments of that length.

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

We should quantify this.
But in any case it wouldn't be hard to increase the density
of segment length and/or phases.