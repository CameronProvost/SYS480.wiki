# Updating vCenter

1. Login to vSphere using root by navigating to 10.0.17.3:5480 and login with root

![3 5 1](https://github.com/user-attachments/assets/67bf144c-a655-4f5c-9ce6-6e7239e5cfe2)

2. Go to update and select Stage and Install

![3 5 2](https://github.com/user-attachments/assets/0e05c5da-a94a-49f1-922f-f2d70036c23c)

3. Accept the license agreement

![3 5 3](https://github.com/user-attachments/assets/8e100618-210b-469a-88b9-becd38247a07)

4. Click next

![3 5 4](https://github.com/user-attachments/assets/d6cca6c8-4b39-48be-8a92-d3423b414157)

5. Let the update run and finish

<img width="1014" alt="Screenshot 2025-03-03 at 7 24 55 PM" src="https://github.com/user-attachments/assets/44a9e2ee-f3c0-45e9-a09b-0a982872da6f" />


5. Click finish and let the update install

![3 5 5](https://github.com/user-attachments/assets/b8554513-04cd-4a57-a0a7-102c122f8d8d)

# License vCenter and superX

1. Login to vcenter.cameron.local using the administrator account
2. Click the drop down menu in the top left and scroll down to Administration

<img width="1262" alt="Screenshot 2025-03-03 at 8 02 28 PM" src="https://github.com/user-attachments/assets/0a4d8762-601d-48c5-b133-b6d25c58dbee" />

3. Once in Administration click on Licenses

<img width="1262" alt="Screenshot 2025-03-03 at 8 04 03 PM" src="https://github.com/user-attachments/assets/0c959150-4f77-4d16-a639-b48cab8604ae" />

4. Click add and add the following licenses
- vSphere 
- 6N0AJ-NE00P-K8DN9-0J820-90A2H
- vCenter
- 1N42J-ZCHDN-681NE-09CKP-A422H

4. Click on Assets
5. Select vcenter.cameron.local and click assign lisence

<img width="1262" alt="Screenshot 2025-03-04 at 11 51 25 AM" src="https://github.com/user-attachments/assets/29cbc0b4-2fbc-469b-817d-52ead29599ea" />

6. Click on the vCenter license and click ok

<img width="1262" alt="Screenshot 2025-03-04 at 11 56 20 AM" src="https://github.com/user-attachments/assets/8877685f-04b5-417c-ad65-d78cad1ada97" />


7. Then on the assets tab click on hosts and select the data center

<img width="1262" alt="Screenshot 2025-03-04 at 11 56 51 AM" src="https://github.com/user-attachments/assets/edc94271-ae93-4f89-8f77-48a63e9b162d" />


8. Click assign license and add the vSphere license and click ok

<img width="1262" alt="Screenshot 2025-03-04 at 11 58 14 AM" src="https://github.com/user-attachments/assets/c79c7684-8fb6-4bd8-a226-cd5551a87e7b" />

# Deliverable 1

**Provide Screenshots that show:**

Your current vCenter summary page including version (your’s should show an 8.X version that proves you completed an update)

<img width="1262" alt="Screenshot 2025-03-04 at 12 02 05 PM" src="https://github.com/user-attachments/assets/984b4bfc-6e01-470e-8786-b40814544ac7" />


Summary page that shows active licensing

<img width="1262" alt="Screenshot 2025-03-04 at 12 03 01 PM" src="https://github.com/user-attachments/assets/70e13b3e-48ef-4ba0-a1f5-827e75c66a6e" />
<img width="1262" alt="Screenshot 2025-03-04 at 12 03 23 PM" src="https://github.com/user-attachments/assets/e691d3f4-8982-49a0-b3ea-80c3981728fe" />
<img width="1262" alt="Screenshot 2025-03-04 at 12 03 50 PM" src="https://github.com/user-attachments/assets/e44ec28f-57f4-40a3-a568-003d2f49bc84" />

# SSO Integration

1. SSH into DC! and make sure its synced to the sam NTP server as vCenter using the following commands 

```
w32tm /query /source
```
```
w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:YES /update
```

<img width="572" alt="Screenshot 2025-03-04 at 12 13 22 PM" src="https://github.com/user-attachments/assets/0cee69f8-7451-442c-a652-854b886fb442" />

2. Go back to the vSphere client and navigate to Administration -> Single Sign On -> Configuration

3. Go to Active Directory Domain and click Join AD

<img width="1099" alt="Screenshot 2025-03-04 at 12 18 18 PM" src="https://github.com/user-attachments/assets/8b3050d4-ea3a-4e30-8ec1-b33747ae4d68" />

4. Click on Active Directory Domain and click Join AD and input the following
- Domain cameron.local
- cameron-adm 

![3 552](https://github.com/user-attachments/assets/b7dbc55d-4c46-4bba-967b-fcf8b2e3389d)

5. Now reboot by going to Deployment -> System Configuration -> Reboot Node

![3 553](https://github.com/user-attachments/assets/429d0d10-de10-4ff4-a838-0346b829681a)

6. Now look under identity sources for cameron.local and Set it as Default

![vcendomain](https://github.com/user-attachments/assets/f941aab7-1ff9-4039-bce4-2b743229d65e)

7. Now navigate to configuration -> Users and Groups and change the DOMAIN to cameron.local 

![user and groups](https://github.com/user-attachments/assets/6cf1686b-9dd5-48b2-8655-5c5435622e19)

8. Go to groups and click on Administrators and search for Domain Admins and add them to the members 

![addddd](https://github.com/user-attachments/assets/b8064bf7-48a9-43fd-99df-257b88f3d985)

9. Then log out and log back in as cameron-adm@CAMERON.LOCAL

# Deliverable 2

![3 5 final](https://github.com/user-attachments/assets/d4b35b5b-58e4-4223-ae9a-9e4815d6ee20)

# Demo Video

https://www.youtube.com/watch?v=25Zd4RdNomw