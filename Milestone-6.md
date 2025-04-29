# 6.1 BlueX Networking

Here is the updated [`480-utils.psm1`](https://github.com/CameronProvost/SYS480/blob/main/480-utils.psm1) with the new `Get-IP` and `New-Network` functions added.

1. I created a new function `Get-IP` that retrieves the first IP address of a specified VM.
2. I also created a `New-Network` function that automates creating new virtual switches and portgroups.
3. I tested both functions through PowerShell by importing my updated 480-utils module and running the functions.

**Demo Video:**  
[Get-IP and New-Network Demo](https://www.youtube.com/watch?v=N936VOsples)

  
![Get-IP and New-Network Functions Output](https://github.com/user-attachments/assets/dd18e603-59ba-4244-97e8-8dca6ea6032b)

---

# 6.2 blueX-fw and more utility functions

4. I used my [`Linked Clone` function](https://github.com/CameronProvost/SYS480/blob/main/480-utils.psm1) inside `480-utils.psm1` to create a new VM called `blue1-fw` from my `vyos.base` snapshot.
5. After cloning, I used my newly added `Set-Network` function to assign the correct networks to blue1-fw’s interfaces.
6. I also used my new `Start-VM` and `Stop-VM` utility functions to manage the VM power state.

**Screenshot of cloning blue1-fw:**  
👉 ![Creating blue1-fw using Linked Clone](https://github.com/user-attachments/assets/8b5b8b3f-ebb3-4d3c-8d31-e7df8b82550f)

**Demo Video:**  
👉 [Linked Clone and Utility Functions Demo](https://www.youtube.com/watch?v=N936VOsples)

---
# 6.3 Ansible Ping

Within my xubuntu-wan VM, I installed Ansible.

First, I made two new directories inside my Github repo:

- `ansible`
- `inventories`

 
![Ansible and Inventories Folders](https://github.com/user-attachments/assets/2ce1c72c-8d84-4359-ab66-b82f5ddcde3e)

Then, I ran the following commands to install Ansible dependencies:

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

Inside the inventories directory, I created a new file [fw-blue1-vars.txt](https://github.com/CameronProvost/SYS480/blob/main/fw-blue1-vars.txt).

```
[vyos]
blue1-fw ansible_host=10.0.17.101 ansible_user=vyos ansible_password=vyos hostname=fw-blue1 mac=00:50:56:aa:bb:cc wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.2/24 nameserver=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter=/usr/bin/python3
```

The `fw-blue1-vars.txt` file is used by Ansible as an inventory source. It defines important connection details for blue1-fw such as the IP address, username, password, and variables like the MAC address and IP addressing settings. 
 
It also includes group variables under `[vyos:vars]`, such as telling Ansible to use `/usr/bin/python3` as the Python interpreter.

This file allows Ansible to know:
- How to SSH into blue1-fw
- What IP addresses and networking details to use during configuration
- What template variables to substitute when building the VyOS configuration

Using this I was able to successfully preform an ansible ping. 

[Demo](s)
