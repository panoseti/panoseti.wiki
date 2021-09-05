For pulse-finding, we want to find pulses whose value exceeds the local mean by
at least some multiple T of the local standard deviation.
T (for threshold) is chosen so that pulses above threshold have some target frequency.

By "local" we mean the window of some size W preceding the pulse in question.
In other words, for pulse Pn we look at the sequence of pulses

    [Pn-W, ... Pn-1]

and compute its mean M and standard deviation D.
Then let

    X = (Pn - M)/D

If X > T then we output Pn.

## Implementation

It happens that there's a
[way of computing mean and variance in a sliding window](https://nestedsoftware.com/2019/09/26/incremental-average-and-standard-deviation-with-sliding-window-470k.176143.html)
that's very efficient, using a recurrence relation.
We use this; it's in class WINDOW_STATS in [window_stats.h](https://github.com/panoseti/panoseti/blob/master/util/window_stats.h).

One nice thing about this algorithm is that its performance doesn't depend on the window size.

Because the algorithm is incremental, it's possible that round-off error might accumulate.
We're using doubles so I doubt this will be a problem in practice.
If it is, can compute the actual mean and stddev every few million samples.