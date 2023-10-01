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
* `systemctl start dhcpd` ("systemctl start" is used to start up a given service)
* Additionally, the `systemctl status dhcpd` command can be used to verify the status of the dhcpd service (*As shown below vv).

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/967cd89b-22e5-4aaa-8180-7045a34452ed)

> Note: The `systemctl restart <service_name_here>` command is useful for restarting a service if it has stopped or if you need to update a service's config.

### How to enable the DHCP service to start up on boot

After confirming that the dhcpd service is configured and running properly, we now need to ensure that this service is enabled to start on boot.
This is important since services that aren't enabled on boot will be unable to start up when the system gets rebooted.

Use the following command to enable the dhcpd service to start on boot:
* `systemctl enable dhcpd`


### Configuring a new firewall rule to allow DHCP traffic

Lastly, we need to configure the firewall on `DHCP01` to allow incoming DHCP requests in order for the dhcp server to be able to respond to its client devices. To do this, we'll be using the `firewall-cmd` utility:
* `firewall-cmd --list-all` - Used to verify the current firewall configuration on CentOS
* `firewall-cmd --add-service=dhcp --permanent` - Adds the dhcp service through the firewall, and the "--permanent" flag is used to ensure that this change applies upon next reboot
* `firewall-cmd --reload` - Reloads the system's firewall, useful for updating the firewall in the event of a config change

> Note: Current services allowed through the firewall are listed in the "services" field after running "firewall-cmd --list-all".

### Updating WkS01 to use DHCP
In order for WKS01 to request and retrieve an IP address from DHCP01, we need to modify the IPv4 settings on WKS01 to obtain both its IP address and DNS information automatically (which configure WKS01 to use DHCP).

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/0a288d3b-6638-4194-9b10-f884ec012a79)

Next, we can verify if we are using the DHCP01 as our DHCP server by running `ipconfig /all` in Cmd/PowerShell.

We can renew our DHCP lease by typing the following commands in Cmd/PowerShell on WKS01:
* `ipconfig /release` - Releases the current IP config lease
* `ipconfig /renew` - Renews the IP lease, allowing for WKS01 to request a new IP lease
* `ipconfig /all` - Used to show the current IP configuration on WKS01 and can help to verify if DHCP is working properly


### Using Wireshark to verify DHCP functionality
The exchange between WKS01 and DHCP01 can be observed via Wireshark as shown below:

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/4c485759-5074-435b-a686-caa115de4b23)

Here we find the following messages:
* `DHCP Release` - DHCP message sent by the client device, tells the DHCP server to end its IP lease and which allows the IP to be re-allocated to another lease.
* `DHCP Discover` - DHCP broadcast message sent by the client device, used to locate the DHCP server on a given network.
* `DHCP Offer` - DHCP message sent the DHCP server, tells the client device what IPs are available to be leased.
* `DHCP Request` - DHCP message sent by the client device, tells the DHCP server which IP it would like to request.
* `DHCP ACK` - DHCP message sent by the DHCP server, tells the client device that the request message was processed and that they are given their IP lease.

> Additionally, we can verify this exchange on DHCP01 by viewing the log files. This can be found using: `sudo cat /var/log/messages | grep <hostname_of_DHCPclient_device>`

***

## Useful Tech Terms

### What is a Daemon in Linux? - (Why is the service called "dhcpd" vs "dhcp")
* Based on my brief search, I found that a Linux [Daemon](https://www.techtarget.com/whatis/definition/daemon) is a type of program or service that runs as a background process (not interactive). Daemons are similar to Services on a Windows Computer, however the main difference is that Daemons were used in Unix systems and has been incorporated into many Linux systems today. Daemons can have multiple important purposes such as handling administrative tasks on the system, keeping track of time, and running various other services such as DHCP (This is why the Linux DHCP service is called "dhcpd" or "dhcp Daemon").


### BOOTP - What is it and when would we use this?
* [BOOTP](https://www.geeksforgeeks.org/bootstrap-protocol-bootp/) or Bootstrap Protocol is a network protocol that is used to provide client network devices with their own unique IP addresses. BOOTP uses TFTP and UDP in order to facilitate requests and responses and was used in environments where host devices request to use a specific/static IP address on a given network. Today BOOTP is largely replaced by DHCP since it requires manual configuration of IP addresses for host devices as well as the fact that BOOTP does not support temporary leasing of IP addresses. (Additionally, DHCP offers more flexibility overall when it comes to configuring and assigning IP leases when compared to using BOOTP).




### DHCP Release - What is this message and when would it show up?
* While analyzing the Wireshark capture for this lab, I found that there was a packet labeled as "DHCP Release". Based on my findings online, the DHCP release message can be caused by the "ipconfig /release" command and is used by a DHCP client in order to tell the Server to release its IP address as well as its lease time. This can be helpful when trying to troubleshoot DHCP on a given device or workstation as this can allow for a new IP lease to be obtained via DHCP. Additional information can be found [here](https://www.geeksforgeeks.org/dynamic-host-configuration-protocol-dhcp/).

***

## Any Problems?

### "abrt-cli status timed out" Error
Upon login to DHCP01 as my user account, I found that I encountered an error that stated "abrt-cli status timed out" (<-- insert link here)
Based on a brief search, I found that this error occurs when "abrt" or the "automatic bug reporting tool" service was unable to start up properly. 

* In order to resolve this error, I found that rebooting the system was sufficient in removing the error message. To reboot a CentOS system you can press "`CTRL + Alt + Del`". After rebooting, I found that the error message was no longer there and the system was working normally.

### Accessing Internet Explorer on Windows Server 2019
During this lab, one issue that I faced was that I was unable to download PuTTY onto the AD01 Windows Server VM since I didn't know how to find/open Internet Explorer (IE). After a brief search online I found that in order to access IE, I would have to first disable "IE Enhanced Security Configuration". This can be done via "Server Manager" > "Local Server" > "IE Enhanced Security Configuration". Afterwards, we can open IE via its application in "File Explorer". To open the program, navigate to "This PC" > "Local Disk (C:)" > "Program Files" > "internet explorer" > Finally click on "iexplore" to start an instance of IE.
