Soure: [HSD_net_thread.c](https://github.com/panoseti/panoseti/blob/master/daq/HSD_net_thread.c)

The purpose of the input thread is mainly gather information from the network
and strip header data from the packets and organize them into the proper structure containers for the input thread.
The data is then passed onto the compute thread for preprocessing.

    int check_acqmode(unsigned char* p_frame)

Check_acqmode checks the acquisition mode that is coming off the network.
This helps to prevent the issue for when packets that are not recognizable issues 

    void get_header(unsigned char* pkt_data, int i, HSD_input_block_header_t* block_header)

get_header function strips the head from the packet data stream and write that information into the input block header in its correct format.