# 6.1 BlueX Networking

This milestone focused on expanding my network with a new "Blue" segment, deploying a new VyOS firewall, and automating its setup using Ansible and PowerCLI tools.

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

 
 ![Creating blue1-fw using Linked Clone](https://github.com/user-attachments/assets/8b5b8b3f-ebb3-4d3c-8d31-e7df8b82550f)

**Demo Video:**  
[Linked Clone and Utility Functions Demo](https://www.youtube.com/watch?v=N936VOsples)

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

[Ansible Ping Demo](https://www.youtube.com/watch?v=GqfEnYW6CeA)

# 6.4 VyOS Configuration

First, I created a snapshot of blue1-fw called Before Ansible.



After taking the snapshot, I powered on blue1-fw and manually configured its interfaces and basic settings by entering the VyOS CLI configuration mode:

```
configure
# Interface setup for eth0
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.200/24

# Interface setup for eth1
set interfaces ethernet eth1 address 10.0.5.2/24

# Gateway and DNS setup
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.4

# DNS forwarding setup
set service dns forwarding listen-address 10.0.5.2
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system

# NAT forwarding setup
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade

# Setting system hostname
set system host-name fw-blue1

commit
save
exit
```
This manual configuration set up blue1-fw for static networking and NAT forwarding.

Next, I exported the live configuration into a template format using:

```
cat /config/config.boot >> config.boot.j2 
```
[config.boot.j2](https://github.com/CameronProvost/SYS480/blob/main/config.boot.j2)

I then SCP’d the generated config.boot.j2 file from blue1-fw to my xubuntu-wan system for editing:

```
scp vyos@10.0.17.200:/config/config.boot ~/Documents/Github/SYS480/ansible/config.boot.j2
```

After editing the config.boot.j2 file in VSCode to replace static values with variables like {{ wan_ip }}, {{ lan_ip }}, and {{ password_hash }}, I reverted blue1-fw back to the Before Ansible snapshot to prepare for clean Ansible deployment.


After setting the config template, I created the main Ansible Playbook [vyos-config.yaml](https://github.com/CameronProvost/SYS480/blob/main/vyos-config.yaml).

The play book does the following:

* Prompts the user to enter a new VyOS password.

* Creates a password hash using Ansible.

* Pushes the templated config.boot into VyOS.

* Reboots the router.

```
- name: vyos network config
  hosts: vyos
  gather_facts: no

  vars_prompt:
    - name: password
      prompt: Please enter your new vyos password
      private: true

  tasks:
    - name: Set the password hash fact
      ansible.builtin.set_fact:
        password_hash: "{{ password | password_hash('sha512') }}"
    
    - name: Load vyos config from template
      become: yes
      ansible.builtin.template:
        src: config.boot.j2
        dest: /config/config.boot
        mode: "0755"
        owner: root
        group: vyattacfg

    - name: Bounce and reboot router
      become: true
      ansible.builtin.shell: nohup bash -c "/usr/bin/sleep 5 && /usr/sbin/shutdown -r now" &
```

Once everything was saved, I navigated into the ansible directory and ran the playbook:

```
ansible-playbook -i inventories/fw-blue1-vars.txt vyos-config.yaml --ask-pass
```

After the router rebooted, I confirmed that blue1-fw picked up the static WAN IP 10.0.17.200, and I successfully SSHed back in using the new password set by the playbook.

You can see this process in this [Demo](https://www.youtube.com/watch?v=a76za4VQMq4)

# Reflection

This milestone involved multiple moving parts between PowerCLI and Ansible. Proper templating of the VyOS configuration using Jinja2 and automating password setting were key challenges. Installing passlib solved the password hash issue.
Monitoring blue1-fw’s IP address before and after Ansible runs using my Get-IP function helped verify the automation worked correctly.

This milestone helped me develop practical experience in network automation and template-driven configuration deployment.

# Demo Videos

[6.1 and 6.2](https://www.youtube.com/watch?v=N936VOsples)

[6.3](https://www.youtube.com/watch?v=GqfEnYW6CeA)

[6.4](https://www.youtube.com/watch?v=a76za4VQMq4)

[6.7](https://www.youtube.com/watch?v=Y_rvu03T5FA)