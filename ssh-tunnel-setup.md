# SSH Tunnel Setup
We set up a head node, daq nodes and PanoSETI telescopes at Palomar for remote observation. On the head node, we set up an Apache2 website for PanoSETI data storage and a Grafana website for status check.  
For the security reason, we have to create [ssh tunnels](https://www.ssh.com/academy/ssh/tunneling) to access to the telescopes and websites.  
Here, I will show two ways to create ssh tunnels, to access the PanoSETI data storage website and the Grafana pages.

## Use `ssh` through terminal 
Using terminal is the "easiest"(but not the most convenient) way to set up ssh tunnels, as you only need a terminal on your local machine. 
1. create an ssh tunnel to the server in the lab  
    It's also for the security reason, so Palomar Network is only accessible from the servers in the lab with fixed IPs.
    ```
    ssh -L local_port:localhost:lab_server_port username@your-server-ip
    ```
    This creates a ssh tunnel from your local machine to the server in the lab.  
    Here is an example about what I used on my machine:
    ```
    ssh -L 5980:localhost:5980 weiliu@digilab.astro.berkeley.edu
    ```
    **Note:** Make sure the `local_port` and `lab_server_port` are not used by someone else.  
    **Now, you should connect to your lab server through ssh.**
2. create an ssh tunnel to the head node through your server in the lab  
    ```
    ssh -L lab_server_port:localhost:headnode_port -p 6563 obs@hale.palomar.caltech.edu
    ```
    The `lab_server_port` should be the same port number you used in step 1;
    The `headnode_port` is the port number on the head node at Palomar: 
      * Port `80` is used for ***Apache2*** server for PanoSETI data storage;
      * Port `3000` is used for the ***Grafana*** pages.  
  
    Here is an example what I used for connecting to the Apache2 server on the head node.
    ```
    ssh -L 5980:localhost:80 -p 6563 obs@hale.palomar.caltech.edu
    ```
3. connect to the Apache2/Grafana(or others) from your local machine  
    * open your web browser;
    * put `localhost:local_port` in the URL bar.  
  
    **Note:** You need an account to access to the PanoSETI data storage website and Grafana page:
    * PanoSETI data storage website: 
      * Please download the [add_account.py](https://github.com/panoseti/panoseti_web/blob/master/add_account.py), and run it on your local machine.  
      Then, please send the `passwd.json` to `liuwei_berkeley@berkeley.edu`, and your account will be added to the server.  
      (`passwd.json` only contains MD5 hash, so other people won't know the password you set.)
    * Grafana page:
      * The login info for this will be sent to you through email.

    **Here is a [video](https://drive.google.com/file/d/1NnakxY7sV7jlfI67Zm7R5qAcIEST1n-m/view?usp=share_link) showing an example about how to create ssh tunnels to access the PanoSETI data storage website and Grafana pages.**
## Use modern ssh client
[Termius](https://termius.com) is a popular ssh client.  
It's very convenient to use a ssh client like this, to set up ssh tunnels.  
If you're interested in using this, please google how to set it up.
