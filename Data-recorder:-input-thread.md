Soure: [HSD_net_thread.c](https://github.com/panoseti/panoseti/blob/master/daq/HSD_net_thread.c)

# Input Thread Description

The following is an english description of the functionality of the network thread.
The network thread monitors and manages all of the network and packet capture for the data acquisition software. The setup of the network is done in the init() function, which is run once. The network thread currently follows the steps listed below

1. Fetches the BINDHOST and BINDPORT from the shared status buffer, which can be passed in at the command line.
2. Setup hashpipe’s pktsocket for gathering data off the network based on the host and port provided. Note that there are pktsocket constants that should not be changed as it is very easy to mess buffer setup for using pktsocket. All pktsocket constants start with PKTSOCK. 
3. Create INTSIG into each of the data buffer blocks to allow for threads to exit.

During the run step packet is read off the network and populated into the pktsock buffer. (Note that this buffer is relatively small and packets are lost when this buffer fills up. It is expected that packets are read off the pktsock buffer relatively quickly to prevent packet loss.) When the packets are read a couple things are checked before the data is passed onto the next step.

1. Check to see if the threads are still running using the run_threads() command. If not then it exits
2. Check to see if INTSIG has been set. If so then it exits.
3. Check to see if the acquisition mode of the packet can be identified. If not then it's a packet we don’t understand or a malformed packet. In both cases, the packet is printed out to standard error and the packet is skipped.

Once the packet has been verified and everything is running the packet is sent to be preprocessed before being passed to the compute thread. First the head of the packet is stripped using the function get_header() and placed into its own object and passed in separately into the buffer. The rest of the data packet is then passed into the buffer. The headers are passed into the input buffer as an array of header objects while the data buffer containing the images is one giant char array.

Once the data is copied over to the a time stamp with the local machine is placed into the buffer with the packet. If the function gettimeofday() fails an error will be printed into standard error.

# Documentation

The purpose of the input thread is mainly gather information from the network
and strip header data from the packets and organize them into the proper structure containers for the input thread.
The data is then passed onto the compute thread for preprocessing.

    int check_acqmode(unsigned char* p_frame)

Check_acqmode checks the acquisition mode that is coming off the network.
This helps to prevent the issue for when packets that are not recognizable issues 

    void get_header(unsigned char* pkt_data, int i, HSD_input_block_header_t* block_header)

get_header function strips the head from the packet data stream and write that information into the input block header in its correct format.