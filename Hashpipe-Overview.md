
# Hashpipe Framework
<img width="100%" height="auto" alt="software_meeting-hashpipe" src="https://github.com/user-attachments/assets/e74e7162-ac39-4386-87ed-374f13abab49" />

Hashpipe is the framework that is used for the data acquisition software for the panoseti modules. Hashpipe consists of 3 threads (HSD_net_thread.c, HSD_compute_thread.c, HSD_output_thread.c) and 2 shared buffers (input_buffer and output_buffer). The purpose of the net_thread is to manage the network configuration for the data acquisition software. It opens the proper ports and captures and checks the packets that are coming in. The compute_thread does all pre-processing computation for the data acquisition before it gets written to the disk. Lastly the output_thread is responsible for writing all outputs from the compute_thread onto disk and into the proper files. It is also responsible for creating new files and managing them.

See image [here](https://docs.google.com/document/d/1JXCUu6LojE50sWKdSIoU5zhk4TnXPZjS0qJ-AYsvR8w/edit#bookmark=id.2y5a55wmqthn)