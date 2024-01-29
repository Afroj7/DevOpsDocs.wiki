## Overview
In this article we will learn:
* What is **Virtual Machine(VM)**
* How to create a VM in **Azure Portal**
* How to Open **Ports** in Azure VM
* How to install **samba** on **ubuntu server**
* How to **create** and **share** a folder using samba
* How to **access** the share from **local**
## What is Virtual Machine?
A virtual machine, commonly shortened to just VM, is no different than any other physical computer like a laptop, smart phone, or server. It has a CPU, memory, disks to store your files, and can connect to the internet if needed. While the parts that make up your computer (called hardware) are physical and tangible, VMs are often thought of as virtual computers or software-defined computers within physical servers, existing only as code.
![image](https://github.com/Afroj7/DevOpsDocs/assets/158035857/3fa011e8-09cb-4fe7-baa5-0cf6403cb95e) 
For more info on Virtual Machine(VM) please [Click Here](https://azure.microsoft.com/en-in/resources/cloud-computing-dictionary/what-is-a-virtual-machine/)
## How to create a VM in Azure Portal
<div>
1. Sign in to <a href="https://portal.azure.com/#home"> Azure Portal</a><br>
2. once you login to azure portal you can either search for Virtual Machines in the search bar or select the option from the left navigation bar as shows below:
</div>
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/1a834ce1-2047-4715-a60b-c921f9393649" alt="Create a VM" width="500"/>
</div>
3. In the top left corner there will be a button called <b>Create</b> click on it.<br>
4. Select the <b>Azure Virtual Machine</b> from the three options.
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/8e21a57d-fbfb-4408-b006-e9b6c843805c" alt="Alt Text" width="600"/>
</div>
5. Fill all the details in the <b>Basics</b> section as shown in the above image like Virtual machine name, Region and time zone.<br>
<div>
<img src="https://private-user-images.githubusercontent.com/158035857/300423736-35d5293b-1285-4c60-aee7-51322c3cc990.jpeg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDY1MjUwNjksIm5iZiI6MTcwNjUyNDc2OSwicGF0aCI6Ii8xNTgwMzU4NTcvMzAwNDIzNzM2LTM1ZDUyOTNiLTEyODUtNGM2MC1hZWU3LTUxMzIyYzNjYzk5MC5qcGVnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDEyOSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDAxMjlUMTAzOTI5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9OTQ3OGZlZTQ4Yjk0MTIxNWQyNGRlNTY4ZDdlYjc2Mzk1OTI0NDYzYjU4NTE4OTJjM2FkYTYyYWVkY2U4YzI0OCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.Ju1u6DLKfQqTNuO9HzD5OAxU80vp3M0_cpYiVJk1bYM" alt="Create a VM" width="300"/>
</div>
6. Under the <B>Administrator account</B> section select the authentication type either as SSH or Password
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/611eef24-b024-4f49-b63b-6529bd233b09" alt="Alternate text" width = "300"/>
</div>
7. Select the public inbound ports as SSH(22)<br>
<I>(Port 22 is the default port for the SSH (Secure Shell) protocol, which is used for securely accessing and managing remote machines. When you open inbound port 22 on an Azure Virtual Machine (VM), you are essentially allowing incoming SSH traffic to that VM.)</I> <br>
8. Now in the second section of <B>Disks</B> specify the OS disk size and type.<br>
9. Under the <B>Networking</B> section define network connectivity for your virtual machine.<br>
10. Rest of the sections can be updated as default and in the final section of <B>Review + Create</B> click on create to create your Virtual Machine(VM).

## How to open ports on Azure VM:
Once you created the Virtual Machine we should open the ports in the Azure Portal in order to connect to the VM. 
<div>
<img src="https://github.com/Afroj7/DevOpsDocs/assets/158035857/2179e5c3-cbe6-487e-8ed3-3bf5cdb8ab9c" alt="Alter text" width="500"/>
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

