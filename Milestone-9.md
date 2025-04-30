# Milestone 9 - Blue1.local

# 9.1 Server Core Linked Clone & Static IP

1. First use the Linked Clone function from ```480-utils``` to create a clone of server.2019.gui.base for our blue network.

![milestone 9 1](https://github.com/user-attachments/assets/25e0fd91-6958-4a9b-9771-987ed3ac70ef)

2. Then using the Start VM function power on the new server

![milestone 9 2](https://github.com/user-attachments/assets/740a51da-2666-4cfa-addd-854764c2eda6)

3. Now we are going to add a new function to 480-utils called GetWindowsIP that sets the static ip, sets the netmask, sets the gateway and sets name server.

![setwindowsip](https://github.com/user-attachments/assets/b53f5505-3451-4cf0-ae09-d98011b8f578)

4. Now we can run this new function on dc-blue1 with an ip of 10.0.5.5, subnet mask of /24, default gateway of 10.0.5.2 and DNS server of 10.0.5.2

![running getwindows ip](https://github.com/user-attachments/assets/b3bd99fa-d9ea-4bdc-ba7b-e93151f538cf)

5. I am getting an error output of the DNS server being inncorret, however when I ssh into dc-blue1 I see that the DNS server does in fact change.

![deployer ssh](https://github.com/user-attachments/assets/9f3300a4-4f79-4750-b360-2e3219fed780)

6. Here is a [Demo](https://www.youtube.com/watch?v=4_wx2gTWf7s) of this function being run. 

# 9.2 ADDS Deployment over Ansible

1. Now we are going to create a new playbook for Active Directory Domain Services install on dc-blue1

2. We create the following:

[windows.yaml](https://github.com/CameronProvost/SYS480/blob/main/windows.yaml)

[window-adds.yaml](https://github.com/CameronProvost/SYS480/blob/main/windows-adds.yaml)

Once created we can run the playbook that will do the following:

* Set the local administrator password
* Rename the host 
* Install the ADDS role
 * Create the domain 
* Build the OU structure

Run the Playbook with ```ansible-playbook -i windows.yaml windows-adds.yaml --ask-pass```

You should see an output like this:

![windows playbook running](https://github.com/user-attachments/assets/de827c97-c7b6-43eb-8c65-2e3693084e30)

ssh into the DC and verify with:

```
hostname
whoami
Get-ADGroupMember -Identity "Domain Admins"
Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=blue1,DC=blue,DC=local' | Format-Table Name
```

![powershell verify 1](https://github.com/user-attachments/assets/86eae189-9e71-4542-a8cb-3bc055ead0b2)

![powershell verify 2](https://github.com/user-attachments/assets/911c5153-cd3f-4036-bd2e-f874baf901d2)

You can see this process in this [Demo](https://www.youtube.com/watch?v=GpWYKNCXjh4).

# Reflection

This milestone pushed me to apply both PowerCLI and Ansible automation in a Windows Server environment. The biggest technical issue came during the development and testing of the SetWindowsIP function. Although the script reported DNS errors during execution, I verified manually that the DNS values were correctly applied. Setting up the playbook to install ADDS, configure a new forest, and build out an organizational unit (OU) structure on a Windows Server Core machine took a lot research and troubleshooting. I had to work through some WinRM connectivity and module deprecation warnings, which helped me better understand how Ansible interacts with Windows over SSH or WinRM.

Walkthrough [Demo](https://www.youtube.com/watch?v=Ivs7vr_OtIQ)
