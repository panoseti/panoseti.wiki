# Compute Thread (HSD_compute_thread.c)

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

    void write_img_to_out_buffer(module_data_t* mod_data, HSD_output_block_t* out_block);

    void write_coinc_to_out_buffer(HSD_input_block_t* in_block, int pktIndex, HSD_output_block_t* out_block);

    void storeData(module_data_t* mod_data, HSD_input_block_t* in_block, HSD_output_block_t* out_block, int pktIndex);

    /**
     * Structure of the Quabo buffer stored for determining packet loss
     */
    typedef struct quabo_info{
        uint16_t prev_pkt_num[NUM_OF_MODES+1];
        int lost_pkts[NUM_OF_MODES+1];
    } quabo_info_t;
