# VNC connection
To get the VNC connection from your local machine, you need to create an ssh tunnel to the VNC Port used on the head node.  
By default, the VNC port number used for observation is `5901`.  
**Note:** Observers will share the same VNC desktop by connecting to this VNC port.
1. create ssh tunnel to Port `5901` on the head node.  
   You can follow the instructions [here](https://github.com/panoseti/panoseti/wiki/ssh-tunnel-setup#use-ssh-through-terminal).  
   In `Step2`, you have to make sure the `headnote_port` is 5901.
   ```
   ssh -L lab_server_port:localhost:5901 -p 6563 obs@hale.palomar.caltech.edu
   ```
   **Note:** If you create your own VNC session, you should use your own port number to replace `5901` here.
2. Use [RealVNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) to connect to the VNC session.  
   The VNC server address should be **`localhost`**, and the port number should be the **`local_port`** you set, when you create the ssh tunnel.  
   If everything goes well, you should see a window pop up for the VNC password.  
   (The `local_port` I used on my own machine is 5910.).  
   <img width="600" height="336" alt="image" src="https://github.com/user-attachments/assets/004fd1c6-200f-43a9-a626-092a0260d738" />

