# === Lab Page WIP ===

## Summary
In this lab we setup the “WEB01” VM and learn how to configure a Linux Apache Web Server. Additionally we review how to secure SSH access onto our Linux box as well as learn how to domain join a Linux system into our AD.

***

## Useful Commands/Instructions

### Installing Apache Web Server on Linux (CentOS)
In order to install the Apache Web Server onto Linux, we can use the following command:
* `sudo yum install httpd`
> **(You may also want to run `sudo yum update` before installing Apache to make sure that installed packages on the system are up to date)

> **Additional Note: Make sure to disable remote root SSH access into the system before bringing the Web Server online as this presents a security flaw.

### Configure new firewall rules to allow HTTP and HTTPS traffic
Following the Apache/Httpd install, we need to configure a firewall rule to allow both HTTP and HTTPS traffic in/out of our web server.
* `firewall-cmd --list-all` - Used to verify the current firewall configuration on CentOS/RHEL.
* `firewall-cmd --add-service=HTTP --permanent` - Adds the HTTP service through the firewall and "--permanent" ensures that this rule applies on next reboot.
* `firewall-cmd --add-service=HTTPS --permanent` - Adds the HTTPS service through the firewall and ensures that the rule applies on next reboot.
* `firewall-cmd --reload` - Reloads/updates the current firewall config (useful for config changes)

### Enable the httpd service to start up on boot
Next, we need to enable `httpd` on startup and start the service, this can be configured using the following commands:
* `systemctl enable httpd` (*Enables the `httpd` service on start up)
* `systemctl start httpd` (*Starts the `httpd` web server service)

> **Lastly, we can use `systemctl status httpd` to verify that the web server is up and running.

### How to Create a Basic HTML File

```
<!DOCTYPE html>
<html>
<body>

<p>Example text here</p>

</body>
</html>
```

[Additional information for basic HTML file configuration/formatting](https://www.w3schools.com/html/html_basic.asp) 

### How to Change the Apache Default Web Page
In order to change the default web page on an Apache Server, first navigate to `/etc/httpd/conf.d/`, then use vim to edit the `welcome.conf` and comment out all of the necessary lines to disable the default web page.

Following this, we can then add our own web page. To do this, first navigate to `/etc/www/html`, then create a new file called `index.html` using a text editor such as `vim`.


### How to Install PHP
To install PHP, run the following command: `yum install -y php`

### Simple PHP Script
```
<?php
echo "Hello SYS-255 (Test PHP)</br>";
for($x=1; $x <= 10; $x++)
{
       echo "X is now: $x</br>";
}
?>
```
The following script above is used to demonstrate a basic looping program created using php. To create this script, navigate to `/var/www/html/` and create a new file named 'index.php' using `vim` or `nano`.


This file (`index.php`) is placed in the `/var/www/html/` directory, which enables this program to be accessible on the web server. Below we can see our program being executed on `http://web01-name/index.php`

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/c6571601-55ea-4f47-8317-586b761a5044)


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