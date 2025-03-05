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