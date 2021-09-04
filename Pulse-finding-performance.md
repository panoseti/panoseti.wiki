The following performance numbers were measured by processing 1B pixels
on a typical Intel processor (centurion).

In all cases we computed 16 pulse durations (out to 64K samples).
Levels 0 and 1 (pulses of duration 1 and 2) are a little different because
they don't have 4 phases; we did measurements excluding these levels.

We did measurements with and without computing statistics.
When we included statistics, the window size was 64 and the window spacing was 16.

With levels 0/1, with stats

    40M pixels/sec, 40K frames/sec

With levels 0/1, without stats

    200M pixels/sec, 195K frames/sec

Without levels 0/1, with stats

    125M pixels/sec, 122K frames/sec

Without levels 0/1, without stats

    200M pixels/sec, 195K frames/sec