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

In order to configure this on our CentOS linux box, there are 2 methods:

1. 
2. Using `nmtui` (Network Manager Text User Interface) --> This offers a text user interface that allows your to configure networking as well as setting the hostname of your system.

### Adding a Privileged User

### Using SSH for remote terminal access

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
* SSH or "Secure Shell" is

### History command

### Wheel User Group

### What is the "man" command and how to use 

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)