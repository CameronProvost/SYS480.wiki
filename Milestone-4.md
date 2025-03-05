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
