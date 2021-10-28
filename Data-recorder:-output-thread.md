Source: [HSD_output_thread.c](https://github.com/panoseti/panoseti/blob/master/daq/HSD_output_thread.c)

    struct PF {
        DATA_PRODUCT dataProduct;
        FILE *filePtr;
        PF(FILENAME_INFO *fileInfo, DIRNAME_INFO *dirInfo);
        PF(const char *dirName, const char *fileName);
    };

The PF (Panoseti files) structure contains information for a given panoseti file.
Panoseti files follow the file format as described in the [file format page](wiki/Data-file-format). 
The PF structure holds the data_product associated with this file pointer,
which allows user to determine the data product that needs to be written to the associated file.
This check should always be made to ensure the correct type of data is written to the specified file. 

    struct FILE_PTRS{
        DIRNAME_INFO dir_info;
        FILENAME_INFO file_info;
        FILE *dynamicMeta, *bit16Img, *bit8Img, *PHImg;
        FILE_PTRS(const char *diskDir, DIRNAME_INFO *dirInfo, FILENAME_INFO *fileInfo, const char *file_mode);
        void make_files(const char *diskDir, const char *file_mode);
        void new_dp_file(DATA_PRODUCT dp, const char *diskDir, const char *file_mode);
    };

FILE_PTRS structure contains all of the necessary file pointers for a specified module.
Each module should have a file created for all module dependent data product.
Currently all data products created are dynamic meta(dynamicMeta), 16 bit imaging data(bit16Img),
8 bit imaging data(bit8Img), and pulse height data(PHImg).
Any additional data products added should have their associated file pointer with their respective names as show above.

    FILE_PTRS *data_file_init(const char *diskDir, int dome, int module);

Initialize the file pointer object given a specific dome and module number

    int write_img_header_file(FILE *fileToWrite, HSD_output_block_header_t *dataHeader, int blockIndex);

Write the image header to the file pointer given.
This grabs the header of the img_block of the output block header at the block index.

    int write_module_img_file(HSD_output_block_t *dataBlock, int blockIndex);

Write the module image from the data block at the given block index.

    int write_coinc_header_file(FILE *fileToWrite, HSD_output_block_header_t *dataHeader, int blockIndex);

Write the coincidence(single quabo image) image to the file pointer specificed.
This grabs the header of the coinc_block of the output block header at the block index.

    int write_module_coinc_file(HSD_output_block_t *dataBlock, int blockIndex);

Write coincidence image from the output data block at the given block index.

    int create_data_files();

Create all the specified file pointers from the config file provided.

    void write_redis_key(redisContext *redisServer, const char *key, FILE *filePtr);

Write the values with the specified redis key to a file at the specified file pointer.

    void check_redis(redisContext *redisServer);

Check the redis database for any updated key values and writes those key values to disk.

    void close_all_resources();

Close all of the allocated resources by the output thread.