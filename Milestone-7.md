# Milestone 7 - Deploying & Post Provisioning of BlueX Linux Servers

# 7.1 Create a Rocky 9.1 Base VM

1. Download the Rocky Linux Minimal ISO from https://rockylinux.org/download

2. Create a new RockyBase VM with the following configurations

* 20 GB Thin Provisioned HD
* 2 GB Memory

3. Power On the VM and create an admin account named deployer.

![deployer](https://github.com/user-attachments/assets/128d4281-00e1-4d45-87a2-217fd0015102)

4. Remove the ISO from the rocky VM
5. Change the Network Adapter to 480-WAN
6. Now on the Rocky VM run the following command to prep the box for cloning:

```
curl -O https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
sudo bash rhel-sealer.sh
```

7. After running the prep script poweroff and snapshot the rocky VM and name the snapshot ```Base```.

![Screenshot 2025-04-29 184221](https://github.com/user-attachments/assets/579ad822-dd61-4d3c-82c3-acfc9607ebc5)


# 7.2 DHCP on fw-blue1 and a static (or dynamic) route on 480-fw

**Creating a Static Route**

1. On 480-FW we need to create a static route that moves traffic from 480-WAN to the new Blue network through blue1-fw.
2. Go to 480-fw and use the following to create this new static route

```
configure
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
commit
save
exit
```
**Using an ansible playbook, create the DHCP pool on fw-blue1**

1. For this piece we need to create two new files in the following directories

```
SYS480/
└── ansible/
    ├── vyos-blue1-config.yaml
    └── inventories/
        └── fw-blue1-vars.yaml
```

The inventroies file ```fw-blue1-vars.yaml``` contains the following:

![yaml](https://github.com/user-attachments/assets/a64bea23-515c-47c2-949b-2b1186cdbfba)

The next file a new Ansible Playbook ```vyos-blue1-config.yaml``` contains the following:

![vyos blue1](https://github.com/user-attachments/assets/d2cad7a5-43f6-4e90-b598-1f5cfd26f645)

2. Once we create the new playbook we can run it using the following:

```
ansible-playbook -i inventories/fw-blue1-vars.yaml vyos-blue1-config.yaml
```

![dhcp ansible success](https://github.com/user-attachments/assets/56e0a6da-60a2-4f91-a36d-c675020a654b)

3. Now using ```480-utils.psm1``` we can create 3 linked clones of rockybase on the Blue1-LAN

![rocky vm creation](https://github.com/user-attachments/assets/790a4b3c-6768-482d-9d41-e6d4c7f3dcfc)

4. Now using Start-MyVM start the 3 rocky vms

![start vm](https://github.com/user-attachments/assets/be97f087-f5f4-45ad-902b-65a0c0e3c9a5)

5. Once the VMs boot up we can check to see if the got DCHP address from the BLUE1 firewall using the Get-Ip function

![get ip](https://github.com/user-attachments/assets/4e9cfbe0-3dbb-4924-998d-c3c0b9b36b9b)


# 7.3 Post Provisioning Rocky-1-3 with Ansible

1. First we are going to create some new files 

* ```rocky/inventories/hosts.yaml```

* ```rocky/rocky-postconfig.yaml```

* ```rocky/templates/static-ip.j2```

![rocky file stucture 1](https://github.com/user-attachments/assets/fc397261-1746-4e2e-aba8-5fad37130db3)
![file structure rocky](https://github.com/user-attachments/assets/b25a0470-55e8-467e-babf-1262caa0073d)



 ```rocky/inventories/hosts.yaml``` 


![corrected1](https://github.com/user-attachments/assets/67766724-a883-4082-94c9-526391c0290e)



```rocky/templates/static-ip.j2```

![rocky static-ipj2](https://github.com/user-attachments/assets/2ee53ff3-b49c-4880-b6f3-a2c7d5da8672)

```rocky/rocky-postconfig.yaml```

![rocky post config fixx 2](https://github.com/user-attachments/assets/d7d390b8-6e75-4fed-88c2-2922f1069ee1)

2. Now that we are setup we can run the playbook and post provision the rocky VMs 

![rocky post completed](https://github.com/user-attachments/assets/4589a35b-6696-49e6-92c7-8e8932b1c218)

Demo

# 7.4  Post Provisioning Ubuntu 1-2 with Ansible

1. First we need to create 2 new ubuntu VMs with the following 

```
New-LinkedClone -BaseVMName ubuntu.22.04.1.base -NewVMName ubuntu1 -DatastoreName datastore1-super25 -NetworkName Blue1-LAN
New-LinkedClone -BaseVMName ubuntu.22.04.1.base -NewVMName ubuntu2 -DatastoreName datastore1-super25 -NetworkName Blue1-LAN
```

![ubuntu](https://github.com/user-attachments/assets/0bf635b1-bafa-4124-bc81-15165af10560)

2. They will have DHCP ip addresses 

![ubuntu ip](https://github.com/user-attachments/assets/d8c3e8b2-ca46-43fc-ae1b-78bcc825aeef)

3. Now again we need to create some files 

```host.yaml```

![ubuntu hosts](https://github.com/user-attachments/assets/17fec304-61f6-4926-adc6-eacc5c4c10ed)

```ubuntu-postconfig.yaml```

![ubuntu post config](https://github.com/user-attachments/assets/02859f71-f96c-4ed5-9f9d-f446e097b210)

```ubuntu-static-ip.j2```

![ststaic ubuntu](https://github.com/user-attachments/assets/51ef8ebc-c6de-491d-ab88-67d0cf1ffd72)

4. Now run the playbook and verify the results

![ubuntu playbook ](https://github.com/user-attachments/assets/50075c13-da69-49e1-a7dd-9590b0375e9c)

![ubuntu changed ip](https://github.com/user-attachments/assets/07d5f846-a3e4-4ec0-810b-9add10bc70b7)

# Demo Videos

[7.2 Demo](https://www.youtube.com/watch?v=0rTcqD67LKo)

[7.3 Demo](https://www.youtube.com/watch?v=_YNDqUD-Ul8)

[7.4 Demo](https://www.youtube.com/watch?v=PkUs1BZ16sU)

# Files Used

[vyos-blue1-config.yaml](https://github.com/CameronProvost/SYS480/blob/main/vyos-blue1-config.yaml)

[rocky-postconfig.yaml](https://github.com/CameronProvost/SYS480/blob/main/rocky-postconfig.yaml)

[ubuntu-postconfig.yaml](https://github.com/CameronProvost/SYS480/blob/main/ubuntu-postconfig.yaml)

[hosts.yaml](https://github.com/CameronProvost/SYS480/blob/main/hosts.yaml)


# Reflections

The first major issue I ran into was getting Ansible to work with VyOS again this time using the vyos_config module instead of replacing the whole config file. The YAML inventory structure was new to me, and I had to troubleshoot variable formatting and password authentication before the DHCP pool configuration worked correctly.

Another unexpected challenge came during the post-provisioning of the Rocky Linux VMs. I used the wrong network interface name. This broke my initial playbook and required me to SSH into the VMs to confirm the actual interface name. Once I updated my Ansible inventory with the right values, everything worked as expected.

I also encountered issues when rerunning my playbooks. Once the static IPs were assigned, the VMs no longer matched the DHCP addresses from the inventory file, which caused playbooks to fail. I fixed this by updating the host IPs manually in hosts.yaml.

On the Ubuntu side, I ran into another issue OpenSSH wasn't running, and the service failed to start because the /etc/ssh directory and key files were missing. I had to regenerate the host keys using ssh-keygen and restart the SSH service. Once that was fixed, the Ubuntu playbook ran successfully using Netplan templating.

Through all of this, I learned how important it is to verify network interfaces, SSH availability an IP leases—before automating. This milestone required a lot of troubleshooting but i learned a lot about using Ansible for both VyOS and Linux systems.