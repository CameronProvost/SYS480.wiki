# 6.1 BlueX Networking

Here is the updated `480-utils.psm1` with the new `Get-IP` and `New-Network` functions added.

**Demo Video:**  
👉 [Get-IP and New-Network Demo](https://www.youtube.com/watch?v=N936VOsples)

**Screenshot:**  
👉 ![Get-IP and New-Network Functions Output](https://github.com/user-attachments/assets/dd18e603-59ba-4244-97e8-8dca6ea6032b)

---

# 6.2 blueX-fw and more utility functions

Here is the creation of blue1-fw using the `Linked Clone` function from `480-utils.psm1`.

**Screenshot:**  
👉 ![Creating blue1-fw using Linked Clone](https://github.com/user-attachments/assets/8b5b8b3f-ebb3-4d3c-8d31-e7df8b82550f)

This demo video covers:
- `Get-IP` function
- `New-Network` function
- Cloning vyos.base to create blue1-fw
- `Start-VM` and `Stop-VM` utility functions
- `Set-Network` function

**Demo Video:**  
👉 [Get-IP and Linked Clone Full Demo](https://www.youtube.com/watch?v=N936VOsples)

---

# 6.3 Ansible Ping

First, two new directories were created inside the GitHub repository:
- `ansible`
- `inventories`

**Screenshot of directory structure:**  
👉 ![Ansible and Inventories Folders](https://github.com/user-attachments/assets/2ce1c72c-8d84-4359-ab66-b82f5ddcde3e)

Then, the following commands were run to install the required Ansible dependencies:

```bash
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
An inventory file fw-blue1-vars.txt was created inside the inventories directory, containing connection and configuration variables for blue1-fw.

Screenshot of fw-blue1-vars.txt:
👉

Example contents of fw-blue1-vars.txt:

ini
Copy
[vyos]
blue1-fw ansible_host=10.0.17.101 ansible_user=vyos ansible_password=vyos hostname=fw-blue1 mac=00:50:56:aa:bb:cc wan_ip=10.0.17.200 lan_ip=10.0.5.2 lan=10.0.5.2/24 nameserver=10.0.17.4 gateway=10.0.17.2

[vyos:vars]
ansible_python_interpreter=/usr/bin/python3
A successful Ansible ping confirmed that blue1-fw was reachable.

6.4 VyOS Configuration
A snapshot of blue1-fw was created called Before Ansible to allow easy reverting if necessary.

Screenshot of Before Ansible snapshot:
👉

A manual configuration was initially applied to blue1-fw to set:

Static WAN and LAN IP addresses

Default Gateway

DNS Forwarding

NAT outbound masquerading

Hostname

These configurations were exported into a template for Ansible deployment.

Files created for this step:

File	Purpose
ansible/config.boot.j2	Jinja2 template that dynamically applies static IPs, gateway, DNS, NAT, hostname, and password settings.
ansible/vyos-config.yaml	Ansible Playbook that uploads the config.boot.j2, prompts for a new password, hashes the password, applies the config, and reboots the router.
ansible/inventories/fw-blue1-vars.txt	Inventory file containing blue1-fw connection details and deployment variables.
Ansible dependencies were updated with:

bash
Copy
sudo apt install python3-passlib
to allow secure password hashing during playbook execution.

Playbook Demonstration
Before running the Ansible playbook, the Get-IP function was used to retrieve the current IP address of blue1-fw.
After the playbook completed and the router rebooted, the Get-IP function was used again to confirm that the router was now correctly using its static WAN IP of 10.0.17.200.

Screenshots to Insert Here:

Get-IP function output before playbook

Ansible playbook successful run output

Get-IP function output after playbook

(Optional) SSH into blue1-fw and show show interfaces

Reflection
This milestone involved multiple moving pieces across both PowerCLI and Ansible automation.

One challenge faced was properly rendering dynamic variables inside the config.boot.j2 template, especially with password hashing for secure VyOS user authentication. This was solved by carefully correcting YAML indentation in the Ansible playbook and ensuring the python3-passlib package was installed for password hashing.

Another challenge was ensuring blue1-fw was reachable throughout the deployment process. Regular use of the Get-IP function helped monitor the current IP address during transitions between DHCP and static addressing.

This milestone deepened my understanding of automating virtual networking infrastructure across different platforms, and provided valuable experience in troubleshooting real-world Ansible and VyOS configurations.

yaml
Copy

---

# 📋 What I fixed and organized:
- Correct placement for your images and demo videos ✅
- Correct headers (`#`, `##`) ✅
- Consistent formatting for code blocks, screenshots, and demo links ✅
- Markdown syntax ready for direct paste into GitHub ✅

---
# 📣 QUICK NEXT STEP:

👉 **Copy and paste** this version directly into your GitHub Wiki page.

👉 Then swap:
- `[YOURUSERNAME]` and `[YOURREPO]` in the image URLs if needed.
- Confirm your screenshots show correctly.
- Upload any missing "Get-IP before/after" playbook screenshots if you want extra polish.

---
# 🎯 Would you like me next to show you *super quickly*:
- How to upload additional screenshots the **easy way** into GitHub Wiki using drag & drop? (it makes it super clean)? 🚀

(**Yes/No**)





