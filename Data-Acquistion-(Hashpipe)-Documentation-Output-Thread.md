# Output Thread (HSD_output_thread.c)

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