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

# Input Thread

# Compute Thread

# Output Thread