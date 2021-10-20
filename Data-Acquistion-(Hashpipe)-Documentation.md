Data Acquisition is done using the Hashpipe framework 

# Data Buffer Structure
## Constant Variables
### Data Buffer Constants
    PKTDATASIZE         512     //byte of data block
    BIT8PKTDATASIZE     256     //byte of 8bit data block
    HEADERSIZE          16      //byte of header

### Block Constants
    CACHE_ALIGNMENT         256     //Align the cache within the buffer
    N_INPUT_BLOCKS          4       //Number of blocks in the input buffer
    N_OUTPUT_BLOCKS         8       //Number of blocks in the output buffer
    IN_PKT_PER_BLOCK        320     //Number of Pkt stored in each block
    OUT_MOD_PER_BLOCK       320     //Max Number of Module Pairs stored in each block
    COINC_PKT_PER_BLOCK     320     //Max Number of Coinc packets stored in each block
    INPUTBLOCKSIZE          IN_PKT_PER_BLOCK*PKTDATASIZE        //Input Block size includes headers
    OUTPUTBLOCKSIZE         OUT_MOD_PER_BLOCK*MODULEDATASIZE    //Output Stream Block size excludes headers
    OUTPUTCOICBLOCKSIZE     COINC_PKT_PER_BLOCK*PKTDATASIZE     //Output Coinc Block size excluding headers

### Imaging Constants
    QUABOPERMODULE          4                               //Number of Quabos associated with a Module
    SCIDATASIZE             256                             //Size of image data size in bytes
    MODULEDATASIZE          QUABOPERMODULE*SCIDATASIZE*2    //Size of module image allocated in buffer

### Redis Database Constants
    HKDATASIZE              464
    HKFIELDS                27
    GPSFIELDS               10
    NANOSECTHRESHOLD        20
    MODULEINDEXSIZE         0xffff

### Config Constants
    DATAFILE_DEFAULT "./"
    CONFIGFILE_DEFAULT "./module.config"

## Data Structures
    struct packet_header {
        char acq_mode;
        uint16_t pkt_num;
        uint16_t mod_num;
        uint8_t qua_num;
        uint32_t pkt_utc;
        uint32_t pkt_nsec;
        long int tv_sec;
        long int tv_usec;
        int copy_to(packet_header* pkt_head);
        int clear();
        std::string toString();
        int equal_to(packet_header *pkt_head);
    }

    struct module_header {
        int mode;
        uint16_t mod_num;
        packet_header_t pkt_head[QUABOPERMODULE];
        uint8_t status[QUABOPERMODULE];
        int copy_to(module_header* mod_head);
        int clear();
        std::string toString();
        int equal_to(module_header *mod_head);
    }

    /* INPUT BUFFER STRUCTURES */
    typedef struct HSD_input_block_header {
        uint64_t mcnt;                              // mcount of first packet
        packet_header_t pkt_head[IN_PKT_PER_BLOCK];
        int data_block_size;
        int INTSIG;
    } HSD_input_block_header_t;

    typedef struct HSD_input_block {
        HSD_input_block_header_t header;
        HSD_input_header_cache_alignment padding;       // Maintain cache alignment
        char data_block[INPUTBLOCKSIZE*sizeof(char)];   //define input buffer
    } HSD_input_block_t;

    typedef struct HSD_input_databuf {
        hashpipe_databuf_t header;
        HSD_input_header_cache_alignment padding;   // Maintain chache alignment
        HSD_input_block_t block[N_INPUT_BLOCKS];
    } HSD_input_databuf_t;

    /*
    *  OUTPUT BUFFER STRUCTURES
    */
    typedef struct HSD_output_block_header {
        uint64_t mcnt;
        module_header_t img_pkt_head[OUT_MOD_PER_BLOCK];
        int stream_block_size;

        packet_header_t coin_pkt_head[COINC_PKT_PER_BLOCK];
        int coinc_block_size;

        int INTSIG;
    } HSD_output_block_header_t;

    typedef struct HSD_output_block {
        HSD_output_block_header_t header;
        HSD_output_header_cache_alignment padding;  //Maintain cache alignment
        char stream_block[OUTPUTBLOCKSIZE*sizeof(char)];
        char coinc_block[OUTPUTCOICBLOCKSIZE*sizeof(char)];
    } HSD_output_block_t;

    typedef struct HSD_output_databuf {
        hashpipe_databuf_t header;
        HSD_output_header_cache_alignment padding;
        HSD_output_block_t block[N_OUTPUT_BLOCKS];
    } HSD_output_databuf_t;

# Input Thread

    int check_acqmode(unsigned char* p_frame)
    void get_header(unsigned char* pkt_data, int i, HSD_input_block_header_t* block_header)

# Compute Thread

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

# Output Thread

    struct PF {
        DATA_PRODUCT dataProduct;
        FILE *filePtr;
        PF(FILENAME_INFO *fileInfo, DIRNAME_INFO *dirInfo);
        PF(const char *dirName, const char *fileName);
    };

    struct FILE_PTRS{
        DIRNAME_INFO dir_info;
        FILENAME_INFO file_info;
        FILE *dynamicMeta, *bit16Img, *bit8Img, *PHImg;
        FILE_PTRS(const char *diskDir, DIRNAME_INFO *dirInfo, FILENAME_INFO *fileInfo, const char *file_mode);
        void make_files(const char *diskDir, const char *file_mode);
        void new_dp_file(DATA_PRODUCT dp, const char *diskDir, const char *file_mode);
    };

    FILE_PTRS *data_file_init(const char *diskDir, int dome, int module);

    int write_img_header_file(FILE *fileToWrite, HSD_output_block_header_t *dataHeader, int blockIndex);

    int write_module_img_file(HSD_output_block_t *dataBlock, int blockIndex);

    int write_coinc_header_file(FILE *fileToWrite, HSD_output_block_header_t *dataHeader, int blockIndex);

    int write_module_coinc_file(HSD_output_block_t *dataBlock, int blockIndex);

    int create_data_files();

    void write_redis_key(redisContext *redisServer, const char *key, FILE *filePtr);

    void check_redis(redisContext *redisServer);

    void close_all_resources();