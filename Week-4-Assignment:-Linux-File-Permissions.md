## Summary

In this assignment we learn the basics of Linux user, group and file permissions in order to better understand how to properly secure a Linux system.

***

## Useful Commands/Instructions

### User Account Creation & Password Management

In order to create a new user account, first escalate permissions to root using `sudo -i` or run commands using `sudo`. (**Also, the "`su - <username_here>`" command can be used change users in CentOS Linux --> Ex. `su - alice` changes you to the "alice" user account).

* Next, run the command `useradd <new_username_here>` (this creates a new user account).
* Once created, we can now set/reset the password for the user account using the command `passwd <username_here>` and inputting the new password info.

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/8834285f-5d3e-4bc7-8a39-f86fdac3f786)

> Screenshot of the new "alice" user being created using `useradd`. Additionally their user account password is being set using the `passwd` command.

### Adding Users to a New Group

* To create a new group use the "`groupadd <new_group_name_here>`"
* To add users to an existing group use the command "`usermod -aG <group_name> <username>" (The "-aG" flag indicates that we are appending a user to this groups.

### Writing out/Appending Data to a file
One way to quickly create a file is to use the `echo` command and either the `>` (overwrite) or `>>` (append) symbol to write out to a given file.

* Ex. 1) `echo "this is test" > /file_name_here.txt` --> This will create a new file/overwrite an existing file with the contents of the echo command.
* Ex. 2) `echo "this is test" >> /file_name_here.txt` --> This will create a new file/append the echo text to the end of an existing file.

### Checking the User Permissions on a File/Directory

* `ls -ld <directory_path_here>` - Command used to check the user permissions on a given directory
* `ls -l <directory/file_path_here>` - Command used to check a file/all file permissions within a selected directory 

### Changing the Group Ownership of a File/Directory
In order to change the Group on a given file or directory, run the following command (sudo privs may be required):
* `chgrp <group_name_here> <directory/file_path_here>`

### Change Group Permission on a File/Directory

In order to change group permissions on a given file/directory, we can use the `chmod` (change mode) command. The syntax works as follows:
* `chmod u(+/-)<perms>, g(+/-)<perms>, o(+/-)<perms> <file_name/location_here>`
* Ex. `chmod g+rwx /testfile.txt/` --> This gives the file's group the permission to read, write, and execute.

> ****Now that's a lot of symbols and variables, What do they mean?**
> * u = User/owner
> * g = Group
> * o = Other/Everyone
>
> * (perms) --> Permissions include: r (read), w (write), x (execute)
> * Note: The "execute" permission allows user to traverse a directory, while the same permission can allow you to run a program on a given file.
>
> * "+" refers to adding a permission --> whereas "-" is used to remove a permission.
> * Additionally you can use "*" in place of the <file_name/location> --> Essentially this acts as a wildcard and applies the specified permissions to all files within the current directory (as long as you have permissions to do so).

### Change Group Permission on a File/Directory (Binary)


<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-b98ff0ad-7fff-8189-7cfc-c06df2527824"><div dir="ltr" style="margin-left:0pt;" align="left">

Permission | Abbrev. | Binary | Intg. #
-- | -- | -- | --
Read | r | 100 | 4
Write | w | 010 | 2
Execute | x | 001 | 1

</div></b><!--EndFragment-->
</body>
</html>



> The table above provides information on file permission binary.

Binary syntax works as follows:

* `chmod u,g,o <filename_here>`

In order to use file permission in binary format: --> Add integer values of needed permissions
* Ex. U = RWX, G = RW-, O = --- | **this translates over to U = 4 + 2 + 1, G = 4 + 2, O = 0 --> which results in `chmod 760 <filename_here>`

***

## Any Problems?

N/A - (Did not encounter any significant problems in this assignment)