# Milestone 4.2

First we will install the dependencies for Powercli and Ansible on xubuntu-wan from https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies using the following commands:

**Ansible Commands**

```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

```
cat >> ~/.ansible.cfg << EOF                                                              
[defaults]
host_key_checking = false
EOF
```

**PowerCLI Commands**

- Powershell Snap

```
sudo snap install powershell --classic
pwsh
```

```
Write-Host $PSVersionTable
```

- PowerCLI Libraries

```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```


1. Use the following command to enter powershell on xubuntu-WAN

```
pwsh
```

![4 1](https://github.com/user-attachments/assets/22244075-a66b-4a05-b43e-d183df699fcd)

2. First we will create a variable for vcenter called $vcenter 

```
$vcenter="vcenter.cameron.local
```

3. Then connect to the server using the variable with 

```
Connect-VIServer -Server $vcenter
```

4. Login with the Domain Admin Credentials

![4 2](https://github.com/user-attachments/assets/271f052c-1a6e-4f35-976a-0881127581e9)

5. Use ```Get-VM``` to see the VMs in vcenter

![4 3](https://github.com/user-attachments/assets/f994b47b-ff85-4772-8cca-9c5c6d5d589f)

6. Set a variable called ```$vm``` to ```Get-VM -Name DC1``` and run ```$vm```

![4 4](https://github.com/user-attachments/assets/c0c17ce1-6945-4d34-b500-094bb8d48863)

7. Set a variable called ```$snapshot``` to ```Get-Snapshot -VM $vm -Name "Base"```. This is the DC1 base snapshot from Milestone 2

8. Use ```Get-VMHost``` to see the Host VM 

![4 5](https://github.com/user-attachments/assets/f48aa9e3-314d-4054-bc05-a91b2eefdb88)

9. Set a variable called ```$vmhost``` to get the Host VM

```
$vmhost = Get-VMHost -Name "192.168.3.225
```

![4 6](https://github.com/user-attachments/assets/6de534af-d592-4d2a-a06a-ecc10c802d42)

10. Use ```Get-DataStore``` to see what Datastores are available

![4 7](https://github.com/user-attachments/assets/5462d228-b7f4-402b-874b-f85fc3f663c3)

11. Set a variable called ```$ds``` to get your Datastore

```
$ds = Get-DataStore -Name "datastore1-super25"
```

![4 8](https://github.com/user-attachments/assets/33c6592f-04d9-46ed-b09a-cc3799d7f3c1)

12. Set a variable called ```$linkedClone``` 

```
$linkedClone = "{0}.linked" -f $vm.name
```

![4 9](https://github.com/user-attachments/assets/844d280e-efbd-480b-b47e-1f42a44858ad)

13. Now we are going to create a base image of this new linked clone using the variables we created 

```
$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
```

![4 10](https://github.com/user-attachments/assets/030946e4-eea9-4e8f-9a38-1dac59a1d846)

14. Set a variable called ```$newvm``` to create a new VM with the Linked Clone

```
$newvm = New-VM -Name “server.2019.gui.base” -VM $linkedvm -VMHost $vmhost -Datastore $ds
```

15. Now we have a server 2019 gui base VM

![4 11](https://github.com/user-attachments/assets/5fd824cd-7345-4acf-ae1f-fb7b190a6817)

15. Now take a base snapshot of this new VM with 

```
$newvm | New-Snapshot -Name "Base"
```

![4 12](https://github.com/user-attachments/assets/5dfba1fb-e776-402e-a99d-8a124196f414)

16. Now remove the DC1.linked VM with 

```
$linkedvm | Remove-VM
```

![4 13](https://github.com/user-attachments/assets/00c80185-856c-4e76-9682-ddf361bd42fa)

# cloner.ps1

1. Now using all these steps I have created a script called [cloner.ps1](https://github.com/CameronProvost/SYS480/blob/main/cloner.ps1) that will automate this process to create base VMs from my current VMs.

2. Here is a [Demo Video](https://www.youtube.com/watch?v=kZGmX5cUbc8) of the script running and my new base VMs

![4 14](https://github.com/user-attachments/assets/cd355f03-2b03-4f12-b893-dc06ac255a2e)

# Milestone 4.3 

1. Go back to the vSphere Client right click on 480-cameron New Folder -> New VM and Template Folder

![4 15](https://github.com/user-attachments/assets/65407aed-1a77-4122-a542-406ec9e827c9)


2. Create 2 new folders one called ```PROD``` and one called ```BASEVM```

![4 16](https://github.com/user-attachments/assets/9a766f93-a282-4e1e-8f37-abbe5cbad393)

3. Drag and drop the new base VMs into the ```BASEVM``` folder and the VMs in our current production into the ```PROD``` folder

![4 17](https://github.com/user-attachments/assets/7a4e9db3-4ca4-4c95-9119-7a9dbff82036)

# Ubuntu 22.04.1 Server

1. Now we will create a new VM for Ubuntu 22.04.1 Server which can be downloaded from [here](https://ubuntu.com/download/server) 
2. Create a VM with the following configurations

- Name ubuntu.22.01.1.base
- datastore1-super25 
- ESXi 8.0 or later
- Guest OS: Linux
- Guest OS Version: Ubuntu Linux 64-bit
- Hard Disk Thin Provisioned
- 25 GB 
- CD Drive Datastore ISO File
- VM Network

3. Move the ubuntu VM into the ```BASEVM``` folder

![4 18](https://github.com/user-attachments/assets/7bc0fe3b-77cd-4edc-8d86-20b6427967c0)

4. Power on the new VM and follow [this](https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/) installation guide
![4 19](https://github.com/user-attachments/assets/7b6a1095-0f68-415a-a209-db44c404e8bf)

5. Follow the installation and shutdown the VM then take a snapshot called "Base"

6. Now from xubuntu-WAN ```pwsh``` into vcenter and do the following

```
$vcenter="vcenter.cameron.local"
Connect-VIServer -Server $vcenter
```

Login with adm credentials

```
$vm=Get-VM -Name ubuntu.22.04.1.base
$linkedclone="awx"
$linkedvm = New-VM -LinkedClone -Name $linkedclone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
```

![4 20](https://github.com/user-attachments/assets/d598afdf-b759-44e3-bc03-1a0f29ea66d5)

7. Now we will set the network adapter using powershell

```
$linkedvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN
```

![4 21](https://github.com/user-attachments/assets/c8724fc3-d92c-40bf-95b2-d47e90716cf6)

8. I modified my cloner.ps1 script to make linked clones from the base VMs and assign a network to these new VMs

[linkedcloner.ps1](https://github.com/CameronProvost/SYS480/blob/main/linkedcloner.ps1)

# Demo

[[Demo Video]](https://www.youtube.com/watch?v=fN1YjN41R5s)
