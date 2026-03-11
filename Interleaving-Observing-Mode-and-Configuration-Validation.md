To support rapid mode switching during a single observing run, `data_config.json` supports an optional "interleaved" mode. When activated, the observing software will cycle through a sequence of predetermined observing modes. These docs explain how to start the interleaving mode and configure it.

## How to Activate Interleaving Mode (and double-check your config files!)
Interleaving is an overlay on top of standard observing. You must start a standard run before interleaving can begin.

1. **Validate Configs:** Calls [Pydantic models](https://github.com/panoseti/panoseti/blob/6a6dad09d623c125e4d2d360ee858e49667747f1/control/utils/pydantic_config_models.py) to check if all configuration files specify valid observing states and adhere to configuration schemas.
   * `python config.py --validate` reports OK or specific errors for each configuration file and their absolute paths.
   * `python config.py --validate debug` additionally prints the contents of configuration files.
   * `python config.py --validate network` validates configuration files and checks network connectivity to observatory devices.
2. **Start Observation:** `python start.py` (Initializes the run using the default `image` and `pulse_height` keys).
3. **Begin Interleaving:** `python config.py --start-interleave` (Runs the scheduler in the background).
4. **Stop Interleaving:** `python config.py --stop-interleave` (Gracefully stops the scheduler and returns the Quabos to the default `image` and `pulse_height` state).
5. **Stop Observation:** `python stop.py`

*(Note: Running `stop.py` while interleaving is active will automatically terminate the interleaver and stop data flow).*

## Configuring Interleave in `data_config.json`
To define alternative modes in `data_config.json`, you must use keys that begin with the prefix `image_` or `pulse_height_`. The suffix can be any descriptive name (e.g., `pulse_height_DUAL`, `image_astrometry`).
Such extra modes are ignored by default, unless explicitly scheduled in the `interleave` block.

* **Note:** The root keys `image` and `pulse_height` are strictly reserved for the **default** operating state.

Example configuration ([original file](https://github.com/panoseti/panoseti/blob/fc112c60aa913f43b604829c7f57858398b8dd43/control/configs/interleave-test/data_config_interleave_uhe_example.json)):
```json
{
    "run_type": "eng-interleave",
    "detector_overvoltage": 2,
    "gain": 60,
    "max_file_size_mb": 2000,
    "stim_params":{
        "rate": 0,
        "level": 255,
        "mask": [1, 0, 0, 0]
    },
    "image": {
        "integration_time_usec": 10000,
        "pe_threshold": 3,
        "quabo_sample_size": 16
    },
    "image_8bit": {
        "integration_time_usec": 5000,
        "pe_threshold": 20.5,
        "quabo_sample_size": 8
    },
    "pulse_height": {
        "pe_threshold": 20.5,
        "any_trigger": {
            "group_ph_frames": 1
        },
        "two_pixel_trigger": 0,
        "three_pixel_trigger": 0
    },
    "pulse_height_uhe": {
        "pe_threshold": 20.5,
        "any_trigger": {
            "group_ph_frames": 1
        },
        "two_pixel_trigger": 1,
        "three_pixel_trigger": 0
    },
    "interleave": {
        "enable": true,
        "states": [
            {
                "state_name": "dual-mode-img8-ph1024",
                "duration_seconds": 3.0,
                "movie_mode_config": "image_8bit",
                "pulse_height_mode_config": "pulse_height"
            },
            {
                "state_name": "ph1024-2pix-A",
                "duration_seconds": 3.0,
                "movie_mode_config": null,
                "pulse_height_mode_config": "pulse_height_uhe"
            },
            {
                "state_name": "img8-only",
                "duration_seconds": 3.0,
                "movie_mode_config": "image_8bit",
                "pulse_height_mode_config": null
            },
            {
                "state_name": "ph1024-2pix-B",
                "duration_seconds": 3.0,
                "movie_mode_config": null,
                "pulse_height_mode_config": "pulse_height_uhe"
            }
        ]
    }
}
```

* **interleave**: Contains the schedule for mode switching. (Overrides the initial config during the interleaving loop).
* **enable**: `true` or `false`. If `false` or missing, interleaving is completely ignored, and the system uses only the default `image` and `pulse_height` configs (implicit id=0).
* **states**: A list of state definition objects indicating the switching order. The script will loop through this array infinitely.
  * **state_name**: A descriptive string for logging (e.g., "dual-mode-img8-ph1024").
  * **duration_seconds**: Minimum time in seconds to stay in this mode before executing the next switch.
  * **movie_mode_config**: The string key of the image mode to use (e.g., `"image_8bit"` or `"image"`). Set to `null` to disable image mode for this state.
  * **pulse_height_mode_config**: The string key of the pulse height mode to use (e.g., `"pulse_height_2pix-ph1024"` or `"pulse_height"`). Set to `null` to disable pulse height mode for this state.

*(See the documentation on [data_config.json configuration](https://github.com/panoseti/panoseti/wiki/Configuration-files#data-products-data_configjson) for information on the other keys in the example above.)*


**Config Validation:**
The following rules are automatically applied to `data_config.json` with Pydantic:
1. A given interleaving state cannot have both `movie_mode_config` and `pulse_height_mode_config` set to `null`. 
2. Due to hardware/firmware constraints, if a pulse height mode enables `two_pixel_trigger` or `three_pixel_trigger` (> 0), movie-mode imaging *cannot* be enabled in the same interval state. 


## Sample data & Partial Images


<img width=100% alt="interleave-test (33)" src="https://github.com/user-attachments/assets/2f6a0f32-13c3-49e5-ab53-9f52160b670a" />

In the bottom Data Volume vs Time figure each distinct (data product, module id) has a distinct row, with color intensity corresponding to data volume. 
Thus, you can see when the interleaving code initiated transitions between observing modes, and the cyclic repetition pattern.


Note that the interleave mode does not change any existing data files but will effectively pause and resume data flow for data products depending on the `interleave` configuration specified in `data_config.json`.

As a result, there may be periods of time when data of a certain type is not being collected. Practically, for data analysis this behavior manifests as large jumps in the frame timestamps. 


### Partial Images 
<img width=100% alt="interleave-test (31)" src="https://github.com/user-attachments/assets/a5ff2cc2-2fe7-4499-a23f-0c53f2485663" />

Due to network and hardware architecture limitations, the Quabos will not simultaneously transition to a new observing state.
So, the first ~100ms of movie-mode data will often have missing Quabo frames, resulting in "partial images". 

This phenomena explains the spikes in movie-mode data rates pictured in the figures above.
