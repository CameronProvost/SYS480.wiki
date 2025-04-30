# Milestone 9 - Blue1.local

# 9.1 Server Core Linked Clone & Static IP

1. First use the Linked Clone function from ```480-utils``` to create a clone of server.2019.gui.base for our blue network.

![milestone 9 1](https://github.com/user-attachments/assets/25e0fd91-6958-4a9b-9771-987ed3ac70ef)

2. Then using the Start VM function power on the new server

![milestone 9 2](https://github.com/user-attachments/assets/740a51da-2666-4cfa-addd-854764c2eda6)

3. Now we are going to add a new function to 480-utils called GetWindowsIP that sets the static ip, sets the netmask, sets the gateway and sets name server.

![setwindowsip](https://github.com/user-attachments/assets/b53f5505-3451-4cf0-ae09-d98011b8f578)

4. Now we can run this new function on dc-blue1 with an ip of 10.0.5.5, subnet mask of /24, default gateway of 10.0.5.2 and DNS server of 10.0.5.2

![running getwindows ip](https://github.com/user-attachments/assets/b3bd99fa-d9ea-4bdc-ba7b-e93151f538cf)

5. I am getting an error output of the DNS server being inncorret, however when I ssh into dc-blue1 I see that the DNS server does in fact change.

![deployer ssh](https://github.com/user-attachments/assets/9f3300a4-4f79-4750-b360-2e3219fed780)

6. Here is a [Demo](https://www.youtube.com/watch?v=4_wx2gTWf7s) of this function being run. 

# 9.2 ADDS Deployment over Ansible