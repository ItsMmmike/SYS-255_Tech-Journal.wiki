## Summary

In this assignment we learn the basics of Linux user, group and file permissions in order to better understand how to properly secure a Linux system.

***

## Useful Commands/Instructions

### User Account Creation & Password Management

In order to create a new user account, first escalate permissions to root using `sudo -i` or run commands using `sudo`. (**Also, the "`su - <username_here>`" command can be used change users in CentOS Linux --> 

* Next, run the command `useradd <new_username_here>` (this creates a new user account).
* Once created, we can now set/reset the password for the user account using the command `passwd <username_here>` and inputting the new password info.

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/8834285f-5d3e-4bc7-8a39-f86fdac3f786)

> Screenshot of the new "alice" user being created using `useradd`. Additionally their user account password is being set using the `passwd` command.

### Adding Users to a New Group

* To create a new group use the "`groupadd <new_group_name_here>`"
* To add users to an existing group use the command "`usermod -aG <group_name> <username>" (The "-aG" flag indicates that we are appending a user to this groups.

### Writing out/Appending Data to a file




***

## Useful Tech Terms

### (Useful Tech Terms Here)

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)