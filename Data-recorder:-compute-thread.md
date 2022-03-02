Source: [HSD_compute_thread.c](https://github.com/panoseti/panoseti/blob/master/daq/HSD_compute_thread.c)

# Compute Thread Description

The purpose of the compute thread is to perform any form of preprocessing before writing the data to disk. This includes processes such as the integral of multiple data frames, pulse detection algorithms and image rotation. In the final production the compute thread might need to be migrated to gpu code to speed up the process that is being done. Currently the compute thread simply takes the data from the input buffer, writes that data into a structure for holding data frames and writes that data into the output buffer when certain conditions are met. Some of these “conditions” include but are not limited to a certain number of frames being summed together, a certain time interval of frames, when a pulse has been detected in a given time interval, etc.  The following steps are the initial setup of the compute thread and is only run once during the start up of the hashpipe framework.

1. The INSIG value for the output buffer is set to 0. (The compute thread only sets the output buffer’s INTSIG and not the input buffer because the compute thread is only responsible for the writing of the output buffer while the network thread is responsible for the writing of the input thread. The compute thread should only read the input buffer and never write to it.)
2. The module config file for the hashpipe is read based on the config file that is given in as a command line parameter. Note that in the current configuration is a file is not provided then the name of the last previous file will be used if hashpipe has ran previously on the current machine. This is due to the fact that parameters are set into the shared status buffer and persists even after hashpipe closes. If this behavior needs to be changed then a manual deletion of the value needs to be done.
3. The config file(file passed as CONFIG in the command line arguements) is parsed with lines started with “#” being treated as comments. Modules are simply a list of numbers separated by the newline character “\n”. Module are created by creating an instance of “module_data” and writing the pointer to an map(array) of size “MODULEINDEXSIZE” this module index or “moduleInd” allows finding the module structure to be of time O(1). Note that any moduleInd value that hasn’t been set will simply be a NULL pointer. This should be checked whenever a program reads from the module index.
4. The module configuration file is then closed. If there are issues closing the module file and error will be printed to standard error, but the program will continue.

During the run step is where the preprocessing of the data frames should occur. In the most general case a quabo index is created (similar to module index) which creates “quabo_info” structures that are used to keep track of the quabo packet numbers and determine if there are any packets lost. All packets lost are recorded on the shared status buffer. A more detailed description can be seen below.

1. An index of quabos are created to keep track of quabo packet numbers and records when there are missing packets into the shared status buffer.
2. When a data block from the input buffer is given the values for keeping track of the corresponding data block in the output buffer is cleared. These include values “img_block_size” and “coinc_block_size” in the header section of the data block.
3. Loops through all of the packets in the data block of the input buffer.  For each frame the following steps are done
    1. The module number of the data frame is passed in.
        1. If the module number is not recognized then the packet will be skipped and an error is printed out onto standard error.
    2. The function storeData() is called with the module structure passed in with the pointer to the data block of the input and output buffer.
        1. storeData() checks to see what type of data has been passed. If it is imaging data it will be stored in an object for temporary storage. This is where the frames are integrated and where pulse finding can happen. Once the conditions are met to be written to file (Enough frames are integrated or pulse have been found) it will write the integrated data frame to img_block of the output buffer. For pulse height data or irregular timed interval data, the frame will be processed and written to the coinc_block section of the data block.
    3. The acquisition mode and boardloc[k][l][m][n] is read from the header of the packet and used to determine the previous quabo packet with the corresponding boardloc and acquisition mode.
        1. If this is the first time a specific quabo has been detected a message will be printed out to standard out specifying that the data acquisition has read packets from a specific quabo.
    4. The packet number is compared with the previous packet number and if there are any packet loss detected it will be updated in the shared status buffer.

Note here that the status buffer only gets the packet lost information from the most recent packet. This is due to the fact that the terminal gui Dave Macmahon written in ruby can only show a specified number of key values. However all information is stored in memory and can be written to file if needed but is not currently implemented.

# Documentation

    /**
     * The module ID structure that is used to store a lot of the information regarding the current pair of module.
     * Module pairs consists of PKTPERPAIR(8) quabos.
     */
    typedef struct module_data {
        uint32_t upper_nanosec;
        uint32_t lower_nanosec;
        uint8_t status;
        module_header_t mod_head;
        uint8_t data[MODULEDATASIZE];
        module_data();
        int copy_to(module_data *mod_data);
        int clear();
        std::string toString();
        int equal_to(module_data *mod_data);
    } module_data_t;

The module data is a structure which allows for the compute thread to hold module information to be manipulated.
Any preprocessing step can use the module data and the amount of module data that is stored can be edited within the compute thread.
This module data is not meant to hold a large amount of information,
and any large amount of data that needs to be passed between processes should use the data buffers provided within the hashpipe framework.
The data buffers in the hashpipe framework is better optimized.

    void write_img_to_out_buffer(module_data_t* mod_data, HSD_output_block_t* out_block);

write_img_to_out_buffer write the module data currently held within the module_data structure into the img_block of the output block.

    void write_coinc_to_out_buffer(HSD_input_block_t* in_block, int pktIndex, HSD_output_block_t* out_block);

write_coinc_to_out_buffer write the packet data from the input block with the given packet index to the coinc_block of the output buffer.

    void storeData(module_data_t* mod_data, HSD_input_block_t* in_block, HSD_output_block_t* out_block, int pktIndex);

storeData handles new imaging information from the input block and determines whether it needs to be written to the module data container or written directly to the output buffer as a single image. 

    /**
     * Structure of the Quabo buffer stored for determining packet loss
     */
    typedef struct quabo_info{
        uint16_t prev_pkt_num[NUM_OF_MODES+1];
        int lost_pkts[NUM_OF_MODES+1];
    } quabo_info_t;

Structure for keeping track of packet number of each respective quabos and number of packets lost from each quabo