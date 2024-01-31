## Overview 
In this article we will learn:
* [What is Virtual Machine](https://github.com/Afroj7/DevOpsDocs/wiki/How-to-create-VM/_edit#what-is-virtual-machine)
* [How to Create a VM in Azure](https://github.com/Afroj7/DevOpsDocs/wiki/How-to-create-VM/_edit#how-to-create-a-vm-in-azure-portal)
* [How to open Ports in Azure VM](https://github.com/Afroj7/DevOpsDocs/wiki/How-to-create-VM/_edit#how-to-open-ports-on-azure-vm)
* [How to install Samba on Ubuntu server](https://github.com/Afroj7/DevOpsDocs/wiki/How-to-create-VM/_edit#how-to-install-samba)
* [How to create and share a folder using samba](https://github.com/Afroj7/DevOpsDocs/wiki/How-to-create-VM/_edit#how-to-create-and-share-a-folder-using-samba)
* [How to access the share from local](https://github.com/Afroj7/DevOpsDocs/wiki/How-to-create-VM/_edit#how-to-access-the-share-from-local)
## What is Virtual Machine?
A virtual machine, commonly shortened to just VM, is no different than any other physical computer like a laptop, smart phone, or server. It has a CPU, memory, disks to store your files, and can connect to the internet if needed. While the parts that make up your computer (called hardware) are physical and tangible, VMs are often thought of as virtual computers or software-defined computers within physical servers, existing only as code.

![image](https://github.com/Afroj7/DevOpsDocs/assets/158035857/3fa011e8-09cb-4fe7-baa5-0cf6403cb95e) 
For more info on Virtual Machine(VM) please [Click Here](https://azure.microsoft.com/en-in/resources/cloud-computing-dictionary/what-is-a-virtual-machine/)
## How to create a VM in Azure Portal
<div>
1. Sign in to <a href="https://portal.azure.com/#home"> Azure Portal</a><br>
2. once you login to azure portal you can either search for Virtual Machines in the search bar or select the option from the left navigation bar as shows below:
</div>
<br/>
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/1a834ce1-2047-4715-a60b-c921f9393649" alt="Create a VM" width="500"/>
</div><br/>
3. In the top left corner there will be a button called <b>Create</b> click on it.<br>
4. Select the <b>Azure Virtual Machine</b> from the three options.
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/8e21a57d-fbfb-4408-b006-e9b6c843805c" alt="Alt Text" width="600"/>
</div>
5. Fill all the details in the <b>Basics</b> section as shown in the above image like Virtual machine name, Region and time zone.<br>
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/e62159ee-f6a2-49c7-a3b1-3746f896175c" alt="Create a VM" width="300"/>
</div>
6. Under the <B>Administrator account</B> section select the authentication type either as SSH or Password
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/611eef24-b024-4f49-b63b-6529bd233b09" alt="Alternate text" width = "300"/>
</div>
7. Select the public inbound ports as SSH (22) <br/>
<I><B>[Note: Port 22 is the default port for the SSH (Secure Shell) protocol, which is used for securely accessing and managing remote machines. When you open inbound port 22 on an Azure Virtual Machine (VM), you are essentially allowing incoming SSH traffic to that VM.] </B></I><br/>
8. Now in the second section of <B>Disks</B> specify the OS disk size and type. <br>
9. Under the <B>Networking</B> section define network connectivity for your virtual machine. <br>
10. Rest of the sections can be updated as default and in the final section of <B>Review + Create</B> click on create to create your Virtual Machine (VM).

## How to open ports on Azure VM:
Once you created the Virtual Machine we should open the ports in the Azure Portal in order to connect to the VM. 
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/32c4fbab-e825-4257-ba80-bbf8e257e894" alt="Alter text" width="500"/>
</div>
 Click on the VM -> Click on 'Networking' -> Click '<B>Allow inbound port rule</B>'<br>
1. choose the <B>Inbound security rules</B> option and click the <B>Add</B> button.<br>
2. Users can limit the <B>Source</B>, and <B>Source port ranges</B> as needed or choose the default (<B>Any</B>) setting.<br>
3. Users can also limit the <B>Destination</B> details as required or leave the default (<B>Any</B>) settings.<br>
4. After that, select a standard <B>Service</B> from the drop-down menu, such as <B>HTTP</B>. Users can also choose <B>Custom</B> settings if they want to provide a specific port to use.<br>
5. (Optional) Then, change the <B>Name</B> or <B>Priority</B>. The priority will affect the order in which the rules get applied: the lower the numerical value, the earlier the rule is applied.<br>
<div>
<img src="https://i.stack.imgur.com/GqivG.png" alt="Alt Text" width="300"/>
</div><br>
6. Finally, click the <B>Add</B> button to create the rule.

## How to install Samba
Samba is a free and open-source re-implementation of the [SMB/CIFS network file sharing protocol](https://docs.microsoft.com/en-us/windows/desktop/FileIO/microsoft-smb-protocol-and-cifs-protocol-overview) that allows end users to access files, printers, and other shared resources.
### Prerequisites
Before continuing, make sure you are logged in to your Ubuntu 20.04 system as a [user with sudo privileges](https://linuxize.com/post/how-to-create-a-sudo-user-on-ubuntu/).
### Installing Samba on Ubuntu
Open a terminal window and start installing samba using following steps:
1. Start by updating the apt packages index:   
``` 
$ Sudo apt update && Upgrade
```
2. Install the Samba package with the following command:
```
$ Sudo apt install samba
```
3. Once the installation is completed, the Samba service will start automatically. To check whether the Samba server is running, type:<br>
```
$ Sudo systemctl status smbd
```
smbd.service - Samba SMB Daemon <br/>
Loaded: loaded (/lib/systemd/system/smbd.service; enabled; vendor preset: enabled)<br>
Active: active (running) since Wed 2019-11-27 09:25:38 UTC; 2min 12s ago<br>
Docs: man:smbd(8)<br>
man:samba(7)<br>
man:smb.conf(5)<br>
Main PID: 15142 (smbd)<br>
Status: "smbd: ready to serve connections..."<br>
Tasks: 4 (limit: 1152)<br>
CGroup: /system.slice/smbd.service<br>
...<br>
At this point, Samba has been installed and ready to be configured.<br><br>
## How to create and share a folder using Samba
### Create a Folder to Share:
   Choose or create a folder that you want to share. For example, let's create a folder named "Share" in your home directory:<br>
```
$ Sudo mkdir ~/Share
```
### Configure Samba
   Edit the Samba configuration file to define the shared folder. Open the Samba configuration file in a text editor, such as nano:<br>
```
$ Sudo nano /etc/samba/smb.conf
```
Add the following lines at the end of the file:<br><br>
```
[share]
    comment = Ubuntu File Server Share
    path = /srv/samba/share
    browsable = yes
    guest ok = yes
    read only = no
    create mask = 0755
```
Save the File and close the current window and head back to previous terminal window<br>
### Restart Samba
Restart the Samba service to apply the changes:<br>
```
$ Sudo systemctl restart smbd.service nmbd.service
```
## How to access the share from local
Now, you should be able to access the shared folder from other devices on your network. Use the following address in a file explorer or the "Run" dialog (Windows key + R on Windows):<br>
_ "\\\your_ubuntu_ip\SharedFolder" _

