## Summary

In this lab I configure the Linux DHCP service on “DHCP01” in order to better understand how this service works as well as how to install/manage this service within my network environment.

### **== Page Currently WIP ==**

***

## Useful Commands/Instructions

### How to install a DHCP server on CentOS

In order to install the DHCP service onto our CentOS system, run the following command:
* `sudo yum install dhcp`
> **Note: If there is an option asking if this download is ok to install --> hit "`y`" + "`Enter`"


### DHCP config file setup

After successfully downloading DHCP, we now need to setup the config file for the dhcpd service. To do this, change the user into a root session by using `sudo -i` then use either `vi`, `vim`, or any other text editor of choice to modify the config file located at `/etc/dhcp/dhcpd.conf/`.

The end result should look like this:

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/369efb4f-d92f-4db4-8faf-2b5ae1263b9f)

* After entering in the necessary config information, be sure to save using `:wq` to save changes and quit the text editor (if using vi/vim).

> Note: Additional information on configuring dhcp options such as default lease and max lease time can be found in the dhcpd `man` page (use `man dhcpd`) 
> (**Also, See Screenshot Below vv)

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/3482ca0e-82af-48e7-b64f-96062fba2300)


### Starting up and rebooting the DHCP Server
In order to start up the DHCP Server, run the command:
* `systemctl start dhcpd`



> Note: The `systemctl restart <service_name_here>` command is useful for restarting a service if it has stopped or if you need to update a service's config.

### How to enable the DHCP service to start up on boot

### Configuring a new firewall rule to allow DHCP traffic


### Wireshark and DHCP

***

## Useful Tech Terms

### What is a Daemon in Linux? - (Why is the service called "dhcpd" vs "dhcp")


### BOOTP - What is it and when would we use this?


### DHCP Release - What is this message and when would it show up?


***

## Any Problems?

### "abrt-cli status timed out" Error
Upon login to dhcp01 as my user account, I found that I encountered an error that stated "abrt-cli status timed out" (<-- insert link here)
Based on a brief search, I found that this error occurs when "abrt" or the "automatic bug reporting tool" service was unable to start up properly. 

* In order to resolve this error, I found that rebooting the system was sufficient in removing the error message. To reboot a CentOS system you can press "`CTRL + Alt + Del`". After rebooting, I found that the error message was no longer there and the system was working normally.

### Accessing Internet Explorer on Windows Server 2019
During this lab, one issue that I faced was that I was unable to download PuTTY onto the AD01 Windows Server VM since I didn't know how to find/open Internet Explorer (IE). After a brief search online I found that in order to access IE, I would have to first disable "IE Enhanced Security Configuration". This can be done via "Server Manager" > "Local Server" > "IE Enhanced Security Configuration". Afterwards, we can open IE via its application in "File Explorer". To open the program, navigate to "This PC" > "Local Disk (C:)" > "Program Files" > "internet explorer" > Finally click on "iexplore" to start an instance of IE.
