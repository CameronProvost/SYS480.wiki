# Install vscode on xubuntu-wan as well and the powershell extension

1. To install vscode use ```sudo snap install --classic code```
2. Then run ```code``` to start Visual Studio Code
3. In vscode click on extensions and search for PowerShell and install the PowerShell Extension

![5 2](https://github.com/user-attachments/assets/ce08d5fe-6e32-4daf-a19e-a96964336e6b)

4. On xubuntu-WAN in my github repo I am going to make some new directories
5. From ```/Documents/Github/SYS480``` I made a directory ```modules``` and another directory within ```modules``` called ```480-utils```
6. Now in Powershell using ```pwsh``` enter the following

```
New-ModuleManifest -Path .\480-utils.psd1 -Author 'CameronProvost' -CompanyName 'SYS480' -RootModule '480-utils.psm1' -Description 'vsphere automation module for SYS-480'
```

7. Then create the file 480-utils.psm1 file

![53](https://github.com/user-attachments/assets/95441e1f-9088-4a6b-9187-46602ee6f9b2)

8. Enter ```code .``` to open vscode in the current directory
9. Create a profile file to tell vscode where to find our modules 

![54](https://github.com/user-attachments/assets/aa2d4448-ebc0-4ff9-ac0a-12c16f273704)

10. Save with ```ctrl``` + ```s``` and exit and restart vscode
11. We can verify that our path to modules has been added to vscode with ```$env:PSModulePath```
12. Now import the ```480-utils``` module with ```Import-Module '480-utils' -Force``` and run the function ```480Banner```

![55](https://github.com/user-attachments/assets/e709cd7c-5b88-44cf-a3a4-3c9aedef29ae)

# 480-utils

Here is the code for my [480-utils](https://github.com/CameronProvost/SYS480/blob/main/480-utils.psm1) and my [driver script](https://github.com/CameronProvost/SYS480/blob/main/480driver.ps1).

Here is the [Json](https://github.com/CameronProvost/SYS480/blob/main/480.json) file it pulls from.

Here is a [demo](https://www.youtube.com/watch?v=TljWn_GZbXg) of the script in action and a walkthrough of my code.

I plan on implementing more functions to 480-utils such as powering on and off vms and setting network adaptors. 