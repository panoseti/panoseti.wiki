# Description

The metadata for panoseti is stored through use of multiple scripts. The metadata storage is entirely independent of main data acquisition code that uses the hashpipe framework. The scripts are written in python and the process is created through 2 steps. The first step is the capturing of metadata from different sources, timestamping the data with the compute utc time, and writing that data into redis as a HSET. The scripts that do this capture for quabo housekeeping, gps, and white rabbit switch metadata are called capture_hk.py, capture_gps.py, and capture_wr.py respectively. 

The second part of the metadata capture is to take the data from redis and store them in their proper locations. There are two locations where redis can be stored. One is on disk and one is in the time series influxDB, these include store_redis_data.py and storeInfluxDB.py respectively. These scripts are responsible for determining whether the data on redis should be written. This determination is based on the computer utc time that corresponds to each of HSET. 

HSET stands for hashset and is a way for redis to allow for multiple key value assignments to a specific key. For example, for a given quabo housekeeping data it would be stored in the HSET “QUABO_<quabo ID>”, with the key value pairs for all of the housekeeping data such as packet number, voltages, current, and acquisition mode.

## FAQ
What is the format for the module configuration file that needs to be passed into the data acquisition software?
The format for the configuration file is a text format. Unlike most configuration files which are json files, these files are simple text files. The modules that are provided are a simple number and each module entry is separated by a new line. Comments can be used by having the first character as “#”. Below is an example of a configuration file.

    # Title Comment of the file
    # Another comment
    254
    1
    # Ending Comment

