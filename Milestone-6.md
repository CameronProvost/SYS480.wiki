# 6.1 BlueX Networking

Here is the updated `480-utils.psm1` with the new `Get-IP` and `New-Network` functions added.

1. I added a `Get-IP` function that pulls the first IP address of a VM and a `New-Network` function that creates new virtual switches and portgroups.
2. Tested the functions using PowerShell and PowerCLI on xubuntu-wan.

**Demo Video:**  
 [Get-IP and New-Network Demo](https://www.youtube.com/watch?v=N936VOsples)

**Screenshot:**  
 ![Get-IP and New-Network Functions Output](https://github.com/user-attachments/assets/dd18e603-59ba-4244-97e8-8dca6ea6032b)

---

# 6.2 blueX-fw and more utility functions

Here is the creation of blue1-fw using the `Linked Clone` function from `480-utils.psm1`.

3. Used my Linked Clone function to clone `vyos.base` into a new VM called `blue1-fw`.

**Screenshot:**  
 ![Creating blue1-fw using Linked Clone](https://github.com/user-attachments/assets/8b5b8b3f-ebb3-4d3c-8d31-e7df8b82550f)

4. Also added `Start-VM`, `Stop-VM`, and `Set-Network` functions to `480-utils.psm1`.
5. Used `Set-Network` to move blue1-fw interfaces onto the correct network.

**Demo Video:**  
 [Linked Clone and Utility Functions Demo](https://www.youtube.com/watch?v=N936VOsples)

---

# 6.3 Ansible Ping

6. Created two new directories inside my repository:
    - `ansible`
    - `inventories`

**Screenshot of directory structure:**  
![Ansible and Inventories Folders](https://github.com/user-attachments/assets/2ce1c72c-8d84-4359-ab66-b82f5ddcde3e)

7. Installed Ansible and dependencies:

```bash
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version


