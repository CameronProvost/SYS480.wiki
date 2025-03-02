# **Creating DC1 VM**

1. VM Settings
* 4gb RAM
* 90gb HDD
* Network adapter on VMNet for now
* Thin Provisioned HD
* Select Windows Service ISO

2. Run through installation process for Standard Desktop Experience
3. At the screen to set administrator password enter audit mode with CTRL+SHIFT+F3
4. Start Powershell and enter Sconfig, Change the following
* Select 5: Change to manual windows updates
* Select 9: Change timezone to Eastern
* Select 6: Install updates - ALL 

5. Run through all the updates, and after reboot check for additional updates

<img width="908" alt="Screenshot 2025-02-05 at 11 16 29 AM" src="https://github.com/user-attachments/assets/87ba4272-2671-4a43-bbf5-05a37c6c63d7" />

**Installing VMWare Tools**

1. Within the ESXi Host GUI, right-click on DC
2. Select Guest OS -> Install VMWare Tools
3. Return to DC1 and select the D: drive, run setup64.exe

![milestone 2 vmware tools](https://github.com/user-attachments/assets/4083918d-274c-4eff-80f7-fe1a1829bc7e)

4. Run through the Setup Wizard using typical installation

![m2 vmware tools 2](https://github.com/user-attachments/assets/3ec4a5e4-dc47-4e21-90c2-744fb4476857)

# **Windows Sysprep**

1. Download the script from this link https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 using wget

![m2 winprepscipt download](https://github.com/user-attachments/assets/dfc8556f-dbe1-4653-a9ac-bc09ead5f704)

2. Run each command in powershell until you reach C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
3. When you reach this command reboot and run this final command
4. If a pop-up saying "syspreptool is already running", reboot and run the command again
5. Once the command is run and you can no longer enter audit mode the machine is prepped
6. Return to the ESXi host and remove the CD ISO from the VM
7. Snapshot the machine and name it "Base"

![m2 windowsvm base](https://github.com/user-attachments/assets/b22cec6f-3e19-4427-9f0a-15b76bf9b426)


# **AD DS, DNS, and DHCP**

1. In the ESXi change the network segment to 480-WAN
2. Create an admin passowrd

![m2 admin password](https://github.com/user-attachments/assets/48bc2fa6-a01c-47e5-a5f1-6695a7d151bf)


2. Using sconfig change the following
- Hostname to DC1
- Change the network settings to the following 

![m2 network settings](https://github.com/user-attachments/assets/215ce86d-ecf0-49d8-b83c-1a95eca484e6)


3. To set up the rest of the settings we will use xubuntu-WAN and ssh into DC1 with the deployer account using 

```
ssh deployer@10.0.17.4
```

4. I will use this reference to set up the following https://malwaremily.medium.com/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7

5. Install Active Directory Domain Services (AD DS)
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "cameron.local"
```

6. Create a Named Domain Admin User
```
$password = Read-Host "Please enter a password for the cameron-adm user" -AsSecureString
New-ADUser -Name "cameron-adm" -SamAccountName "cameron-adm" -UserPrincipalName "cameron-adm@cameron.local" -AccountPassword $password -PasswordNeverExpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members "cameron-adm"
Add-ADGroupMember -Identity "Enterprise Admins" -Members "cameron-adm"
```

7. Install DNS role

```
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile "17.0.10.in-addr.arpa.dns"
```

8. A and PTR Records
```
Add-DnsServerResourceRecordA -CreatePtr -Name "vcenter" -ZoneName "cameron.local" -AllowUpdateAny -IPv4Address "10.0.17.3"
Add-DnsServerResourceRecordA -CreatePtr -Name "480-fw" -ZoneName "cameron.local" -AllowUpdateAny -IPv4Address "10.0.17.2"
Add-DnsServerResourceRecordA -CreatePtr -Name "xubuntu-wan" -ZoneName "cameron.local" -AllowUpdateAny -IPv4Address "10.0.17.100"
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.cameron.local."
```

9.  Install DHCP Server Role
```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
```

10. DHCP Scope
```
Add-DHCPServerv4Scope -Name "cameron-scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DHCPServerv4Scope -ScopeID 10.0.17.0 -Name "cameron-scope" -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain "cameron.local" -DnsServer 10.0.17.4 -Router 10.0.17.2
```

11.  Authorize DHCP 
```
Add-DhcpServerInDC -DnsName "dc1.cameron.local" -IPAddress 10.0.17.4
Restart-Service dhcpserver
```

12. Enable Remote Desktop
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

# Demo Video

https://www.youtube.com/watch?v=nXk6ur47miI