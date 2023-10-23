# === Lab Page WIP ===

## Summary

In this lab, we learn how to set-up and configure a Win Server 2019 Core box to run as a file server using various utilities such as Command Line, PowerShell, and RSAT.

***

## Useful Commands/Instructions

### How to Setup Windows Server Core


### How to Configure RSAT to Remotely Manager Servers


### Configuring the FS Role for Server Core (RSAT)


### Creating a New Network Share Using Server Manager


### How to Map a Network Share to a Drive Letter Using Group Policy
1. In order to Map a Network share to a Drive letter using a GPO, we first need to make sure that the Network Share has been created and shared to the necessary users/groups.
> To do this, please refer to the info above in "Creating a New Network Share using Server Manager".

2. After creating the network share, navigate to Active Directory Users and Computers and add a new "Shared Folder" (using the UNC of the Net Share) object to the necessary OU.

3. Next, we need to create and configure a new GPO for the Network Drive Share:
> Make sure that the correct security group permissions are applied before continuing!
* After creating the GPO, Select Edit
* User config > Windows Settings > Drive Maps (General) > Right-Click > "New" > "Mapped Drive"
* Action --> "Update" (Dropdown Selection)
* Enter Network Drive UNC Path --> "Location"
* Check "Reconnect" and Select a Name for the Drive w/ "Label As"
* For "Drive Letter", Select the drive letter to assign to your Network Drive
* Select "Apply"
* Next, Navigate to the "Drive Maps (Common)" Tab
...



[link to source](https://v2cloud.com/tutorials/how-to-map-network-drives-with-group-policy-gpo)
[Link to additional source](https://activedirectorypro.com/map-network-drives-with-group-policy/)


### Time command
In order to get the current time on a given Windows OS workstation, you can use the `time` command. 
* `time` - Provides the current time, then prompts user to input a new time (syntax: [<HH>[:<MM>[:<SS>]] [am|pm]]] )
* `time /t` - Provides the current time (with no additional prompts)

** This is useful for determining if your servers are out of sync with the current time (if so, reboot system if available)
> Additional information can be found [here](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/time),

### Shutdown/Reboot command



***

## Useful Tech Terms

### Windows Server Core (2019)


### UNC File Path

***

## Any Problems?

### AD02 Server Unable to Connect to FS01 Server Core
This issue arose when trying to use RSAT to manage FS01, which resulted in an error stating that "WinRM cannot process the request" which further suggested that there might've been a time difference between the two servers. After closer inspection, I determined that this issue is most likely due to the server times being out of sync (AD02 = Correct current time, FS01 = 2 hours behind?). I was able to determine this issue using the `time /t` command in CMD. In order to fix this problem, I decided to reboot FS01 which allowed me to successfully re-establish RSAT connection to FS01 via AD02.