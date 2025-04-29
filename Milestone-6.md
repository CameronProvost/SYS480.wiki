# 6.1 BlueX Networking

Here is the updated [`480-utils.psm1`](https://github.com/CameronProvost/SYS480/blob/main/480-utils.psm1) with the new `Get-IP` and `New-Network` functions added.

1. I created a new function `Get-IP` that retrieves the first IP address of a specified VM.
2. I also created a `New-Network` function that automates creating new virtual switches and portgroups.
3. I tested both functions through PowerShell by importing my updated 480-utils module and running the functions.

**Demo Video:**  
👉 [Get-IP and New-Network Demo](https://www.youtube.com/watch?v=N936VOsples)

**Screenshot of testing the new functions:**  
👉 ![Get-IP and New-Network Functions Output](https://github.com/user-attachments/assets/dd18e603-59ba-4244-97e8-8dca6ea6032b)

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

7. On my xubuntu-wan machine, inside my GitHub repo, I created two new directories:
    - `ansible`
    - `inventories`

**Screenshot showing the new directory structure:**  
👉 ![Ansible and Inventories Folders](https://github.com/user-attachments/assets/2ce1c72c-8d84-4359-ab66-b82f5ddcde3e)

8. I installed Ansible and its dependencies with the following commands:

```bash
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
