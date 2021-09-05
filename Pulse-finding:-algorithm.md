The file pulse.cpp contains code that, given a sequence of samples,
computes the canonical sequences for some range of segment lengths.
Currently it just writes these to files
(one file per segment length).
For each segment it writes the starting sample number and the value
(the sum of samples in the segment).
We can extend it to compute and record statistics of these values.

The code streams samples; you don't have to save samples in memory.
For each sample s, call

add_sample(s)

This adds the sample to "in progress" segments of various lengths.
When a segment is complete, it's written to an output file.

Implementation

The implementation exploits the hierarchical nature of canonical segments
to reduce computation.
For example, we compute the value of an 8-sample segment
by adding the values of its two 4-sample sub-segments,
rather than adding the 8 samples separately.

This reduces the average number of additions per sample
from twice the number of levels (e.g. 32) to 3.
Maybe not a big deal, but it was just as easy to implement this way.

Suppose there are 4 segments lengths: 1, 2, 4 and 8.
The segments align like this:

Length 1:

                0 1 2 3 4 5 6 7 8 9 a b c d e f g

Length 2:

    phase 0:    0+1 2+3 4+5
    phase 1:      1+2 3+4

Length 4:

    phase 0:    0+1+2+3 4+5+6+7 ...
    phase 1:      1+2+3+4 ...
    phase 2:        2+3+4+5 ...
    phase 3:          3+4+5+6 ...

Length 8:

    phase 0:    0+1+2+3+4+5+6+7 8+9+a+b+c+d+e+g ...
    phase 1:        2+3+4+5+6+7+8+9 ...
    phase 2:            4+5+6+7+8+9+a+b ...
    phase 3:                6+7+8+9+a+b+c+d ...


Lengths 1 and 2 are different because they don't have 4 phases;
the code handles them separately.
Lengths 4 and above are conceptually identical,
and we represent each of them with a LEVEL object, which includes:

* an array of 4 accumulators, one for each phase
* an index "phase" indicating which of these 4 is currently empty

Note that each segment of length N is made up
of two phase 0 or phase 2 segments from length N/2.
Each time a phase 0 or 2 segment becomes complete,
we pass its value up to the next length.

Each time we pass a value to a given length,
one of its phases becomes complete, say with a value V.
If it's phase 1 or 3, we're done: we don't need to look at longer lengths.

Otherwise we pass V to the next length.
Let L denote its LEVEL object.
We store V in the accumulator for L.phase (the phase which is currently empty)
and we add V to the accumulator for L.phase+2 mod 4.
The latter segment is now complete.
If L.phase is even we continue to the next level,
passing the value of the now-complete segment.
In any case we increment L.phase mod 4.