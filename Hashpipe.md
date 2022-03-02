# Description

There are several command line arguments that can and must be passed into the hashpipe framework. All command line arguments then write keys and values into the shared status buffer. These values can also be read and written by the data acquisition program. If you have installed Dave MacMahon’s hashpipe ruby code you are able to view the status of the buffer with “hashpipe_status_buffer.rb”. 

IMPORTANT: Arguments in the shared status buffer persists even after the program has ended. In order to remove these values it must either be manually removed or by clearing the status buffer using ipcrm.

The following are a list of command line arguments that can and should be passed into the data acquisition software.
* BINDHOST - Takes in a string ip address which bind to the ip address of the network card the data should be coming from. Using “0.0.0.0” will use any ip address from all available networks the machine is connected to.
* BINDPORT - Takes in a port number for which it receives data from the quabos. The default value for this is 60001 but can be set in the command line.
* MAXFILESIZE - Takes an integer which represents the max file size all data files should be in Megabytes.
* RUNDIR - The run directory in which the data files should be stored in. If the directory doesn’t exist or if there is any issues accessing the directory the program will terminate.
* CONFIG - A text configuration file[o][p][q][r] with a list of modules hashpipe should be expecting data from. Lines proceeded with # are treated as comments and will be ignored. (Note: In line comments are not allowed) Each module number should be separated by a single new line character.