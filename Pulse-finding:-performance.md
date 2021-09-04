The following performance numbers were measured by processing 1B pixels
on a typical Intel processor (centurion).
We computed 16 pulse durations (up to 64K samples).

Notes:

* Levels 0 and 1 (pulses of duration 1 and 2) are a little different because they don't have 4 phases; we did measurements with and without these levels.
* We did measurements with and without computing statistics.  When we included statistics, the window size was 64 and the window spacing was 16.
* The times varied by about 10%.  The numbers below are the average of several runs.
* Pulse-finding can be done in parallel on a multicore machine, but the performance may not scale linearly with the number of processors because of memory contention.  We haven't measured this yet.

The results:

With levels 0/1, with stats

    40M pixels/sec, 40K frames/sec

With levels 0/1, without stats

    200M pixels/sec, 195K frames/sec

Without levels 0/1, with stats

    125M pixels/sec, 122K frames/sec

Without levels 0/1, without stats

    200M pixels/sec, 195K frames/sec