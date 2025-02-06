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

2. Run Through Installation Process
3. Access the setup script from https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh

```
#!/bin/sh
#script to prepare ubuntu desktop vm for linked cloning
apt-get update
apt-get upgrade
#chrome remote desktop
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install --assume-yes ./google-chrome-stable_current_amd64.deb

wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb
sudo apt install --assume-yes ./chrome-remote-desktop_current_amd64.deb

#open ssh
apt-get install -y open-vm-tools-desktop openssh-server
cat /dev/null > /var/log/wtmp 
cat /dev/null > /var/log/lastlog 
rm -rf /tmp/*
rm -rf /var/tmp/*
rm -f /etc/ssh/ssh_host*
rm -f /etc/udev/rules.d/70-persistent-net.rules
cat <<EOL | sudo tee /etc/rc.local
#!/bin/sh -e
test -f /etc/ssh/ssh_host_dsa_key || dpkg-reconfigure openssh-server
exit 0
EOL
echo xubuntu > /etc/hostname
apt-get clean
chmod +x /etc/rc.local
systemctl stop apt-daily-upgrade.timer
systemctl disable apt-daily-upgrade.timer
systemctl stop apt-daily.timer
systemctl disable apt-daily.timer
sudo apt autoremove -y
#truncate the machine id to avoid duplicate dhcp
#OM fixes
echo -n > /etc/machine-id
rm /var/lib/dbus/machine-id
ln -s /etc/machine-id /var/lib/dbus/machine-id
```

4. Run the script
```
Chmod +x ubuntu-desktop.sh
./ubuntu-desktop.sh
```
5. Remove script and shutdown

```
Rm *.deb ubuntu-desktop.sh
Shutdown -h now
```

6. Edit settings 
* Change cd drive to host device
* Take snapshot of ubuntu and name base
* Edit settings switch network adapter to 480-WAN

7. Creating a sudo user

```
sudo adduser cameron
sudo usermod -aG sudo cameron

```

8. Setting Hostname

```
sudo hostnamectl set-hostname xubuntu-WAN

```
# Milestone 1 Proof

1. id, ip a, and tracepath to champlain.edu

<img width="971" alt="Screenshot 2025-02-05 at 10 17 25 AM" src="https://github.com/user-attachments/assets/ccdcebcf-7813-4ce3-92e4-3d1dc3b78287" />


2. Navigate to champlain.edu via web browser

<img width="971" alt="Screenshot 2025-02-05 at 10 18 30 AM" src="https://github.com/user-attachments/assets/be5e787d-58b3-4219-8b1f-fafb352bed13" />

# Demo Video

https://youtu.be/MuY_TnZsk9k
