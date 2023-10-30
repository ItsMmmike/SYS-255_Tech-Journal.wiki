# === Lab Page WIP ===

## Summary
In this lab we setup the “WEB01” VM and learn how to configure a Linux Apache Web Server. Additionally we review how to secure SSH access onto our Linux box as well as learn how to domain join a Linux system into our AD.

***

## Useful Commands/Instructions

### Installing Apache Web Server on Linux (CentOS)

### How to Create a Basic HTML File

[Source Used for basic HTML file configuration/formatting](https://www.w3schools.com/html/html_basic.asp) 

### How to Change the Apache Default Web Page

### How to Install PHP

### Simple PHP Script
(provide example script and explanation on how to use script here)

### Linux Domain Join

In order to join a Linux system to a Windows AD Domain, we first need to install `realmd` (and various other dependent utilities). To install `realmd` on a CentOS/Red Hat system, use the following command:

* `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Once `realmd` is installed, we can use the following command to join our Linux Server to the Domain:

* `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

> **Note: Make sure that the Time Zones are synced between the Linux and Windows AD systems

> **Additional Note: We can also use the `realm list` command to verify that the Linux system is joined to the domain.

### Logging in as a Domain User on Linux
After joining a Linux Workstation to a domain using `realmd`, we are able to `SSH` to access the system. This works as follows (on a Windows System using CMD/PowerShell):
* `ssh <Domain_User@Domain_Name.local>@<Linux_Hostname_Here>`

***

## Useful Tech Terms

### What is an Apache Web Server?

### What is PHP? (And what is it used for?)


***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)