Source: [HSD_compute_thread.c](https://github.com/panoseti/panoseti/blob/master/daq/HSD_compute_thread.c)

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