# Data Buffer Structure (HSD_databuf.h)

Data buffer consists of the input and output circular buffers. These buffers passes information between the input, compute, and output threads in specified format and data structures. Circular buffers are created through a creation of series of buffer blocks with indexing to allow for blocks to be reused constantly. When the all the blocks within a buffer is full, the threads will stall and data coming from the network could be potentially missed. Buffers are stored within the system ram so blocks could be added up to the amount of ram on the machine. Constants for the buffers are defined at the top of the file and should be changed and compiled. Buffer size should not be changed dynamically as they are created as semaphore arrays. This means that when you are recompiling a new version with different size data buffers you should remove the pervious semaphore arrays to prevent errors. 

## Constant Variables
### Packet Constants
    PKTDATASIZE         512     //byte of data block
    BIT8PKTDATASIZE     256     //byte of 8bit data block
    HEADERSIZE          16      //byte of header

Packet constants consist of information for analyzing and stripping packets into their constitutes. These include the size of the packet data size for standard 16 bit packets(PKTDATASIZE), for smaller 8 bit packets(BIT8PKTDATASIZE), and also the header size of each packet(HEADERSIZE).   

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

Block constants consist of values used to help define the size and number of each block within both input and output buffers. The input buffer and output buffer has a standard stream that allows for high cadence data such as imaging data to pass through. However specific to the output thread there is a coincidence stream that allows for passing images that might be interesting or if we are able to detect a coincidence signal between two frames. This is defined in the COINC_PK_PER_BLOCK. Standard output stream doesn't store images as packets but rather as modules. Each modules contains 4 images from 4 quabos with the config file determining which quabo corresponds to which modules.

### Imaging Constants
    QUABOPERMODULE          4                               //Number of Quabos associated with a Module
    SCIDATASIZE             256                             //Size of image data size in bytes
    MODULEDATASIZE          QUABOPERMODULE*SCIDATASIZE*2    //Size of module image allocated in buffer

Imaging constants defines properties of the data from the equipment. This includes the number of quabos associated with each module, the size of the science data and size of the module data. 

### Redis Database Constants
    HKDATASIZE              464        //The size of housekeeping data in bytes
    HKFIELDS                27         //The number of housekeeping fields
    GPSFIELDS               10         //The number of GPS primary fields

Redis Database Constants defines as the values expected from metadata from redis database.

### Config Constants
    DATAFILE_DEFAULT "./"
    CONFIGFILE_DEFAULT "./module.config"

Config Constants define default locations to search for save locations for data files and config files.

### Other Constants
    NANOSECTHRESHOLD        20
    MODULEINDEXSIZE         0xffff

## Header Structures

Header structures define the containers used to store and pass header information between the multiple threads in the data acquisition software. These values are associated with each imaging frame or combined to construct header information for their associated module

### Packet Header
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

Packet header contains information to allow for holding and passing packet header information between threads

        int copy_to(packet_header* pkt_head);
copy_to function copies all relavant information from the current instance of packet_header to the pointer of the new packet header that is passed.
        
        int clear();
clear() function clears all values of the packet header

        std::string toString();
toString() returns a string representation of the packet header structure.

        int equal_to(packet_header *pkt_head);
equal_to function compares the exisiting packet header structure to the pointer of the one that is passed. 0 returned if the values are not equal and 1 is passed if they are equal.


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



### Input Buffer Structure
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

### Output Buffer Structure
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