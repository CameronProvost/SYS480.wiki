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

2. Select lin64

![m3 installer 2](https://github.com/user-attachments/assets/b2ebd4c5-b9a8-48cb-b425-b6d7836a72b6)

3. Select installer

![m3 installer 3](https://github.com/user-attachments/assets/7e62cb47-47d9-4db4-9991-3dba981c1353)

4. Begin the installation with install

![m3 installer 4](https://github.com/user-attachments/assets/165e6c04-041a-4dfc-b6d5-b49e9a786a94)


5. Deploy vCenter Server and click next

![m3 installer 5](https://github.com/user-attachments/assets/43fb46ca-54a1-4eac-91c7-116231a6d3f7)

6. Accept the license agreement and click next

![m3 installer 6](https://github.com/user-attachments/assets/5b98383b-5cfb-414a-95c5-0870afcedf1f)

7. Add the following and click next
- 192.168.3.225
- root
- password

![m3 installer 7](https://github.com/user-attachments/assets/f702d08e-162d-4cb4-9f8f-c727687a4c8c)

8. Change the VM name to vcenter and create a secure password

![m3 installer 8](https://github.com/user-attachments/assets/8da9b317-3b4a-4586-876c-8c900c7d36ab)

9. Stick with the default and click next

![m3 installer 9](https://github.com/user-attachments/assets/8ece716e-aafd-4edd-95cc-e078f72b67d8)

10. Select your datastore and select Thin Disk Mode

![m3 installer 10](https://github.com/user-attachments/assets/ce1ed69b-8d3f-445e-bad9-8949b5445124)

11. Change the Network to 480-WAN and assign the ip of 10.0.17.3 and mask of 24. Add the default gateway of 10.0.17.2 and the DNS of the domain controller of 10.0.17.4

![m3 installer 11](https://github.com/user-attachments/assets/c8a48758-abca-4d24-9ff2-a4e78692cea6)

12. Select finish

![m3 installer 12](https://github.com/user-attachments/assets/c42ad134-6040-4ac8-a789-fe15db1f6e1f)

13. Wait for stage 1 to complete

![m3 installer 13](https://github.com/user-attachments/assets/f00b7ef1-ed34-4ad6-b416-a81b82add179)

14. Once stage one is complete move on to stage 2

![m3 installer 14](https://github.com/user-attachments/assets/3055e548-a9cb-4130-87e7-9c3004028ded)


# Install Stage 2

1. Begin stage 2 and click next

![s2 1](https://github.com/user-attachments/assets/dabba6e3-407e-4fb1-bfb0-44c2fc2a7844)

2. Switch to Synchronize time with the NTP servers and add pool.ntp.org

![s2 2](https://github.com/user-attachments/assets/7ed1b979-1554-4299-9d3c-46fbb93caefe)

3. Keep the default Sign-On domain name of vsphere.local and create a password

![s2 3](https://github.com/user-attachments/assets/4aeac940-d6f0-4bd2-9722-f8e0d37bb2b5)

4. Click next

![s2 4](https://github.com/user-attachments/assets/8fd4b3c1-e889-4c2f-a98f-32abd6dd3ea2)

5. Verify that all settings are correct and click finish to start stage 2 of the install

![s2 5](https://github.com/user-attachments/assets/9cbedae0-2b41-4e0e-9731-7811acecf285)

6. Once the install is done we can move to the Datacenter creation

![s26](https://github.com/user-attachments/assets/2571da12-f625-41f1-9052-d1673ea274d5)


# Datacenter Creation 

1. Navigate to to the vsphere client in a browser using vcenter.cameron.local

![db1](https://github.com/user-attachments/assets/e968ad6c-d645-49aa-b52e-fc18da7f010b)


2. Login using the administrator credentials of administrator@vsphere.local

![db2](https://github.com/user-attachments/assets/211ac09b-0527-4350-95f5-3d16c27615f5)
![db3](https://github.com/user-attachments/assets/622ec49f-b66b-48f4-8f37-887b1b3e5473)

3. Now right click on vcenter.cameron.local and select new datacenter to create a new datacenter

4. We will name the new datacenter 480-cameron

![db4](https://github.com/user-attachments/assets/3ecc4209-a186-41d1-bb92-025468759aff)

5. Right click the new datacenter and click add host
6. Add the ESXi host address and click next

![db5](https://github.com/user-attachments/assets/0383d894-c38c-4dd6-b647-d8ea824c92f2)

7. Enter the credentials for ESXi

![db6](https://github.com/user-attachments/assets/2c002aaf-ba30-4575-813d-2a38218c6778)

8. Accept the Certificate

![db7](https://github.com/user-attachments/assets/bad40e6a-0e4b-4e44-ba8a-73488dcb64d7)

9. Verify the host summary and click next

![db8](https://github.com/user-attachments/assets/a481359c-6275-49a4-a40f-0c161937803b)

10. Skip the license for now this will be added in millstone 3.5

![db9](https://github.com/user-attachments/assets/f9e42e04-0d31-427c-ae92-6a547e111b23)

11. Keep the defaults and click next 

![db10](https://github.com/user-attachments/assets/af0162fe-0464-4f52-8388-e25ff8bc26e5)

12. Select 480-cameron and click next 

![db11](https://github.com/user-attachments/assets/dc800bd2-7ef7-4372-9eb2-b8ffbdfdb2f1)

13. Click finish to add the host

![db12](https://github.com/user-attachments/assets/aed780d7-f880-44f2-a0e1-300dfa89fe85)

14. The ESXi host has now been added and all of our VMs are available 

![db13](https://github.com/user-attachments/assets/4edbba53-b1ad-4c65-a17b-6710df2b4da0)

# Demo Video

https://www.youtube.com/watch?v=QIL7kqypmn8
