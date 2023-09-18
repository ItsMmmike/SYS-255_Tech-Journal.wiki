## Summary

In this lab we set up our dhcp01 box using CentOS Linux. Additionally we will take a deeper look into using CentOS Linux as well as how to configure networking, add a new user, add user to a group, and configure remote SSH connection into dhcp01.

***

## Useful Commands/Instructions

### Configuring networking on Linux

In this lab we configured networking for dhcp01 as follows:

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0e4ca3fe-7fff-4d85-0b8f-450c99892928"><div dir="ltr" style="margin-left:0pt;" align="left">

Setting | Value
-- | --
IP Address and Netmask | 10.0.5.3/24
Gateway | 10.0.5.2
DNS | 10.0.5.5
Search Domain | yourname.local
Hostname | dhcp01-yourname

</div></b><!--EndFragment-->
</body>
</html>

In order to configure the static IP and Hostname onto our CentOS linux box I decided to use `nmtui` (Network Manager Text User Interface):

* [Nmtui](https://www.howtogeek.com/devops/how-to-manage-linux-wi-fi-networks-with-nmtui/#:~:text=Nmtui%20is%20short%20for%20Network%20Manager%20Text%20User%20Interface.) offers a text user interface that allows your to configure networking as well as setting the hostname of your system.

***

After booting into linux and logging in as root, I typed in the command “`nmtui`” into the terminal in order to start configuring network settings. Once in the `Text User Interface (TUI) menu`, I selected “`Edit a connection`” > selected the network interface “`ens192`” > this navigates me to the `config menu` for dhcp01’s ens192 network interface.

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/bf625fd0-6d8d-476b-a404-209944e6a87a)

> Figure 1: Screenshot of the nmtui menu page used to edit network connections and to set the system hostname on Linux system.

Once in the config menu for the “`ens192`” network interface, I edited the `IPv4 Configuration` by first setting the connection type to `<Manual>` (this sets the interface to use static IP). 
* Then I expanded the IPv4 menu to configure: `IP address` for dhcp01, `Default Gateway`, `DNS`, and `Search domains` (domain name). After completing this step, I selected “`OK`” on the bottom right of the network interface menu to save the new network config. 

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/52dca72a-d0b0-49c5-bf91-883e4d36fec1)

Figure 2: Screenshot of me configuring the `ens192` network interface settings for "dhcp01" in order to use Static IP as well as being able to connect to my domain.

Now that I’ve configured the Static IP (and also set the hostname for the PC), I can navigate back to the nmtui menu page and press “`Quit`” in order to exit out of the program.

***

**Additional Troubleshooting Notes:**
* After configuring the IP in nmtui and ip is not configured (check this via `ip -a` or `ifconfig`) --> run `systemctl restart network` (restarts the system's network service)
* After configuring the hostname in nmtui and the system hostname is unchanged (check via `hostname` cmd) --> `exit`/log-off the current user account (The system's hostname should be changed after doing this)

***

### Adding a Privileged User

In order to add new privileged user onto a new Linux install, we must first create a new user (assuming we haven't already do so).

To create a new user:

1. First log into a Linux terminal
2. run the command `sudo useradd <new_username_here>` (this creates a new user)
3. Run `passwd <username_here>` (this sets the password for the specified user account)
4. Lastly, run `usermod -aG wheel <username_here>` (this will add the specified user to the admin group in CentOS)

> **Note: "wheel" is the name of the admin group in CentOS, assign users to this group for admin privileges (*See additional information below).

***

### Using SSH for remote terminal access (Windows)

To start a SSH session on a Windows 10 PC first open up either a `Command Line` or `PowerShell` terminal > type `ssh <username>@<device_hostname>` > Finally enter the credentials for the specified user account on the remote device. 

***

### How to view command history in Linux

In order to view the command history in CentOS Linux:
1. First log into a user account
2. In the terminal, Type "`history` | head -n 10" --> (this should list the first 10 entries in your command history) 

> Additional Note: Entries for the command history are stored in the `.bash_history` (hidden) file located in the user's home directory.


***

## Useful Tech Terms

### What is CentOS?

* [CentOS](https://www.redhat.com/en/topics/linux/what-is-centos#what-is-centos) is an Open Source Linux distro based on RHEL (Red Hat Enterprise Linux). From my findings, this distro of Linux is popular in business IT applications due to its official support from the Red Hat software company which allowed its user base to enjoy a more stable OS and regular security updates. At the time of writing this, Red Hat had announced that it would be reaching end of life/discontinuing support for CentOS 7 (6/30/24) and CentOS 8 (12/31/21). In my opinion, I feel that this is rather unfortunate as the lack of official software support would mean that network environments that rely on CentOS, especially to run critical services, would be put at an increased risk for both security and stability issues.

### What is SSH
* [SSH](https://www.techtarget.com/searchsecurity/definition/Secure-Shell#:~:text=SSH%2C%20also%20known%20as%20Secure,that%20implement%20the%20SSH%20protocol.) or "Secure Shell" is a network protocol that allows a system admin to remotely access a computer via shell. SSH is considered "Secure" since it uses encrypted communications between endpoints and allows for password/public key authentication onto remote systems. Additionally, SSH utilizes TCP Port 22 in order to facilitate communication between devices.

### History command

[link (rename this)](https://www.cyberciti.biz/faq/howto-clear-bash-history/#comments)

### Wheel User Group

### What is the "man" command and how to use
* The `man` or "manual" command is a type of Linux help tool that allows a user to view

***


## Any Problems?

N/A - (Did not encounter any significant problems in this lab)