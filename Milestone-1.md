# **ESXi Installation**
1. Navigate to ICMP address 192.168.3.175
2. Login 
ADMIN
PASSWORD
3. Navigate to Remote Control -> IKVM
4. Power Control Reset
5. Using the virtual keyboard enter boot menu with f11
6. Select the USB containing the ESXI Installer
7. Select the drive to install on 
8. Set Root Password
9. f11 to confirm installation and let installation process go
10. Unplug USB and reboot server
11. Assign Proper Host IP address 192.168.3.225
12.Navigate to Web Browser Interface with Host IP Login - Root
<img width="1429" alt="Screenshot 2025-01-15 at 11 33 47 AM" src="https://github.com/user-attachments/assets/c0109211-eb0a-4246-9b0a-5511c37e3e9a" />

13. Rename datastore to datastore1-super25
![4801-1](https://github.com/user-attachments/assets/6919d3a0-42ba-4814-b017-2be7b3591620)

14. Navigate to Datastore browser -> Create New Directory -> Directory Name ISOs (Folder to contain ISOs for all Virtual Machines)
15. Enable SSH on Super, Host -> Actions -> Enable SSH

# **Networking**
1. Add standard virtual switch
2. Rename to 480-WAN and remove uplink
![4801-2](https://github.com/user-attachments/assets/46780d13-0b43-4148-930e-d39e56f96c16)
3. Add Port Group 
4. Name 480-WAN

# **Creating VYOS Firewall**

1. Virtual Machines -> Create/Register VM
2. Configure Settings for Linux Machine
![4801-3](https://github.com/user-attachments/assets/338101fe-7c10-45f4-ab49-bcc9ff100f03)

3. Add Network Adapter
4. Change Memory and Thin Provisioned Disk
![4801-4](https://github.com/user-attachments/assets/d74f9dce-a114-47e8-a6af-dc09c90228b4)

5. Power on Machine and Login (User:vyos, Password:vyos)
6. Install Vyos with "install image"

# **Configuring Firewall Settings**

1. Delete the mac address of eth0 and eth1 interfaces 
![4801-5](https://github.com/user-attachments/assets/2375b2e7-892e-4924-8338-1df9898a3fe7)

2. Set DHCP and SSH listen addresses
![4801-6](https://github.com/user-attachments/assets/d1062910-29a8-4e3d-9804-e0158cb81d6b)

3. Commit and Save settings and Power off the machine
4. Change the VM's cd drive from ISO to Host Device
5. Snapshot the machine and name it base
6. Power on machine and change network adaptors
![4801-7](https://github.com/user-attachments/assets/04cc8726-10f2-4800-81eb-7d1842222d8a)

7. Set Static Route
 
```
Set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
```

8. Set interface descriptions
Eth0 -> CYBERLAB
Eth1 -> 480-WAN
9. Set eth1address to 10.0.17.2/24

```Set system name-server 192.168.4.4 and 192.168.4.5

Set service dns forwarding listen-address 10.0.17.2
Set service dns forwarding allow-from 10.0.17.0/24
Set service dns forwarding system 
```
10. NAT Rules

![4801-8](https://github.com/user-attachments/assets/17cff5d3-d1a0-43d0-b0aa-9cc3f137ca01)

11. Set hostname 480-fw

# **Creating Xubuntu-WAN**

1. Create new vm

* Name xubuntu-wan
* Esxi 7.0 virtual machine 
* Linux
* Ubuntu linux 64-bit

* Cpu 2
* Ram 3 GB
* Hard disk -> Thin provisioned 30 GB

* Cd rom switch to ubuntu iso
