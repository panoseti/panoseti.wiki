The program **analysis/data_gen.py** generates PFF files containing artificial data
that can be used to test analysis programs.

data_gen.py [options]

Options:

* --file_duration X: generate X seconds of data
* --noise_mean N: mean of Poisson-distributed noise
* --pulse_power N: power of pulsed signal
* --pulse_period X: period of pulse, in seconds
* --pulse_phase X: pulse phase, in seconds
* --pulse_duty_cycle X: pulse duty cycle (0..1)
* --pulse_position i j: pixel to add pulse to (0..31)