# Hashpipe Status Data
When Hashpipe instance is running on DAQ node, a status buffer is created automatically, which records the status data.  
(**Users can add any status data into the Hashpipe status buffer, but they have to re-compile the code after that.**)  
  
Users can get these status data on the head node, or get these status data on the DAQ node directly.

## Access status data through daq node
The status data is stored in the shared memory on DAQ node, so users can access these data on daq node directly.
```
# run hashpipe_status_monitor.rb on daq node directly
$ hashpipe_status_monitor.rb
```
Here is what you will see:  
  <img width="466" height="250" alt="image" src="https://github.com/user-attachments/assets/09aaa1fc-e6f0-4a69-ab82-d48b7f6c15f1" />

## Access status data though head node
As the status data is in daq node, we need to transfer the data to head node first.  
1. log into the daq node, and run the `hashpipe_redis_gateway.rb` on **daq node**.   
   Here is a script for transferring the data out from daq node to head node:
   ```
   # The IP address of the head node is 10.200.146.1
   
   hashpipe_redis_gateway.rb -s 10.200.146.1
   ```
   The script reads the status data out from the shared memory, and write the data into the redis database on the head node.  
  

2. log into the head node, and get the status data there.  
   As the status data has been transferred to the redis database on the head node, there are a several ways to "see" these data.  
   * Option (1):  use `redis-cli`  
      `redis-cli` is the command line tools to access the redis database.
      This could the low-level tool to check if the status data is already in the redis database on the head node.  
      ```
      $ redis-cli
      127.0.0.1:6379> keys *
      1) "POWER_PTI_OUTLET_4"
      2) "QUABO_1017"
      3) "POWER_WINTER_8PORTS-SWITCH"
      4) "POWER_WINTER_OUTLET_3"
      5) "QUABO_1019"
      6) "POWER_GATTINI_TELESCOPE_DETECTOR"
      7) "POWER_GATTINI_OUTLET_3"
      8) **"hashpipe://panoseti-gattini/0/status"**
      9) "POWER_GATTINI_RPI4"
      10) "POWER_WINTER_RPI"
      ...
      ```
      The "hashpipe://panoseti-gattini/0/status" stores the status data from the daq node.  
      You can get all of the data stored in this key:
      ```
      hgetall hashpipe://panoseti-gattini/0/status
      1) "INSTANCE"
      2) "0"
      3) "BINDHOST"
      4) "enp171s0"
      5) "MAXFILES"
      6) "100"
      7) "GROUPPHF"
      ...
      ```
   * Option (2): use `hashpipe_redis_monitor.rb` (**Recommended**)  
      This is a script provided by the HASHPIPE package, and it's very convenient to use:
      ```
      hashpipe_redis_monitor.rb -s 10.200.146.1 panoseti-gattini/0
      ```
      You will see the same status data as you see on the daq node:  
   
      <img width="466" height="250" alt="image" src="https://github.com/user-attachments/assets/7f13a5c2-d861-433a-b950-8beb6eda85f9" />  
  
  
   * Option (3): use [`redis-py`](https://github.com/redis/redis-py) python package  
      If you want to read the data out through, and show the data with other visualization tools(like Grafana), you could use `redis-py` to read the data out.  
      And then, you can do whatever you want.
