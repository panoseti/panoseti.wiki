The following performance numbers were measured by processing 1B pixels
on a typical Intel processor (centurion).
We computed 16 pulse durations (up to 32K samples).

Notes:

* Levels 0 and 1 (pulses of duration 1 and 2) are different because they don't have 4 phases; we did measurements with and without these levels.
* We did measurements with and without computing statistics.  When we included statistics, the window size was 64.
* The times varied by as much as 30%; I don't understand why there was this much variance.
* Pulse-finding can be done in parallel on a multicore machine, but the performance may not scale linearly with the number of processors because of memory contention.  We haven't measured this yet.

The results (times are for 1B pixels; we assume 1024 pixels/frame).

With levels 0/1, with stats

    time: 11.09, 13.67, 15.98, 13.38
    80M pixels/sec, 80K frames/sec

With levels 0/1, without stats

    time: 5.2, 4.91, 5.2, 5.05, 4.48
    200M pixels/sec, 195K frames/sec

Without levels 0/1, with stats

    time: 8, 8.6, 6.5, 7.6
    125M pixels/sec, 122K frames/sec

Without levels 0/1, without stats

    time: 5.0
    200M pixels/sec, 195K frames/sec