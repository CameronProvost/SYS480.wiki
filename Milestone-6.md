# 6.1 BlueX Networking 

Here is the updated 480-utiles with the new ```Get-IP``` and ```New-Network``` functions. 

Here is the demo video for showing these new functions in action.

# 6.2 blueX-fw and more utility functions


Here is the creation of blue1-fw using the ```480-utils``` linked clone function.

![6 2](https://github.com/user-attachments/assets/653c076d-5237-416f-a9b8-8fdba06bfa73)

This [Demo Video](https://www.youtube.com/watch?v=N936VOsples) show deliverables 1-4 which cover the new ```Get-IP``` and ```New-Network``` functions, the cloning of vyos.base to create blue1-fw, the new Start and Stop VM functions and the new ```Set-Network``` Functions that have been added to ```480-Utils```. 

# 6.3 Ansible Ping

First create 2 new directories

the run the following to download Ansible dependencies 

```sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version```

