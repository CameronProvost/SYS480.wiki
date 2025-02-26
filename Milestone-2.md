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
3. Return to DC1 and run through the Setup Wizard

![milestone 2 vmware tools](https://github.com/user-attachments/assets/4083918d-274c-4eff-80f7-fe1a1829bc7e)

# **Windows Sysprep**


