Source [startup_ui.py](https://github.com/panoseti/panoseti/blob/master/daq/startup_ui.py) [startup_utils.py](https://github.com/panoseti/panoseti/blob/master/daq/startup_utils.py)

Scripts used for data recorder and UI have been written for:
python

The process of scripting things on the data recorder is through the creation of subprocesses to monitor these individual software and scripts.
An abstract class called Process is defined within startup_utils.py which creates a structure for creation of these subprocesses. Note that any 
processes inheriting the Process class should redefine and override the run function. The run function should include all of the necessary parameters
and commands to run the process on the terminal. Arguments stored as a list and passed in as the first arugment.

    class Process:
        def __init__(self) -> None:
        def run(self) -> int:
        def stop(self) -> int:
        def is_running(self):
        def get_stdout_update(self):
        def update_to_StringVar(self, str_val : StringVar):
        def update_to_stdout(self):