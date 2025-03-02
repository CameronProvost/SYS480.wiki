# Configure ESXi Host to sync to ntp.org 

1. On the ESXi host navigate to Host->manage>time & date> NTP Server: pool.ntp.org
2. Ensure it is started and set to start/stop with host

![milstone 3 1 npt real](https://github.com/user-attachments/assets/9bd76893-9cb1-4091-9a41-72a8b88dee9d)

# Mounting the VCSA ISO

1. In the ESXi host edit the settings of xubuntu-WAN vm
2. Change the CD/DVD Media to Datastore ISO file and select the VMware-VCSA iso

![milestone 3 2](https://github.com/user-attachments/assets/71199cc5-aa82-45f6-b9c1-5226cc7e8ed9)

3. Go on to xubuntu-WAN and right click on the cd drive and mount the iso

![milestone 3 3](https://github.com/user-attachments/assets/12b534ef-1df6-4df4-8501-5a3522a05361)

# Install Stage 1

1. Navigate to /media/cameron/VMWare and select vsca-ui-installer

![m3 installer 1](https://github.com/user-attachments/assets/6b0ebb2f-83c1-4c52-a858-8e26725c57f6)

