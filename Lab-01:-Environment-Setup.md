## Summary
The purpose of this lab is to set up a basic network environment in VMWare vSphere that will be used for future labs. Objectives also include: Becoming familiar with the lab environment, configuring a firewall, and configuring a Win10 Workstation to communicate with the Internet.

***

## Useful Commands/Instructions

### Configuring a pfSense router in vCenter
In this lab, one of the first objectives is to set up a pfSense router to act as the firewall/router for my network environment.

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/023bce8b-fa9a-4b85-8dba-12c3979a0c46)

> Figure 1: Screenshot showing the pfSense firewall/router to be configured

***

Additional documentation for installing a pfSense firewall/router can be found [here](https://docs.netgate.com/pfsense/en/latest/?_gl=1*163lny5*_ga*MjgxNjIxNDI5LjE2OTM1ODAyOTQ.*_ga_TM99KBGXCB*MTY5MzYwMzE1Ny4yLjEuMTY5MzYwMzIzNS41NC4wLjA.).

***

When setting up a pfSense router in vSphere, make sure to add in the necessary network adapters for the WAN and LAN connections (This can be done by: Selecting a VM > "Edit Settings" > "Add New Device" > "Network Adapter" > Select correct network for adapter > Click "OK")



![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/232b6ace-9c8f-4d8c-ab94-71f0d77dc8f7)

> Figure 2: Screenshot showing the "Add New Device" drop-down menu for adding an additional network adapter and my newly created network adapter.

***

After setting up our network interfaces, we can then power on the VM with the pfSense firewall/router installed and configure our network interfaces + IP.
* Note: When configuring network interfaces in the pfSense terminal, we can use the MAC address of the installed network interfaces to help identity each adapter.

In order to reassign our network adapters, select `Option (1)` in the pfSense terminal.
* Additionally, in this lab we configured the following for each interface:
> * "Don't configure VLANs"
> * "Changed WAN interface to `em0`"
> * "Changed LAN interface to `em1`"
> * "Select `ENTER` if prompted for the optional interface"

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/41b61c54-f612-4440-ba32-13c85b4860e6)

> Figure 3: Screenshot of me successfully changing the network interface assignment.

***

Next, we are going to configure the IP address for each of our WAN and LAN interfaces. To do so, select `Option (2)` in the pfSense terminal and select the interface number to be configured.

For each interface:
* Don't use DHCP
* Input the IP address for the interface (use CIDR notation)
* If configuring the WAN, input the IPv4 address of the upstream gateway. For LAN, press `ENTER` for none.
* Don't configure IPv6 or DHCP6
* Don't revert to HTTP

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/c360bcaf-1f0f-43e2-bba9-9c5016807ffd)

> Figure 4: Screenshot showing the configured interface IPs for both WAN and LAN adapters.

***

After configuring everything necessary in the pfSense terminal, we can then access the firewall/router's GUI web interface on wks01 via the LAN IP.

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/46616a7d-5117-4a2d-91e1-05441f880d9b)

> Figure 5: Screenshot showing the URL for the pfSense firewall/router webConfigurator GUI after reconfiguring the IP for the LAN adapter.

* **Note: The default credentials for pfSense are "admin" and "pfsense", be sure to change this after completing the initial setup!

Upon first login into the pfSense Web GUI, we will go through the Basic System Wizard to complete the remaining setup for our firewall/router. Additional steps completing the firewall/router GUI config include:

* `General Information` >> Configure "`Hostname`", "`Domain`" and "`Primary DNS`"
* `Configure WAN Interface` >> For `RFC1918 Networks`, Uncheck "`Block private networks from entering via WAN`" (**See tech terms for more info)
* `System/User Manager` >> `Set Root Password`


***

### Ping Command Info - (Specifying Number of Pings)

In the Windows 10 command line and PowerShell, when you run "ping <IP_Address>", it will ping the target IP a default amount of 4 times.
However we can specify the number of sent pings via the `-n` option/flag, the syntax works in windows cmd as follows:
* (Ex. >> `ping -n` <`Number_of_Pings, Integer`> <`IP_Address`> )

In a Linux terminal, the ping command will continue indefinitely unless you `Ctrl + C` to stop pinging the target IP. To specify the number of pings sent in the Linux cmd terminal, use the `-c` flag:
* (Ex. >> `ping -c` <`Number_of_Pings, Integer`> <`IP_Address`> )

***

### Tracert Command Info - (Specifying Number of Hops to run)

The `tracert` command is typically used in the Windows cmd terminal and PowerShell in order to trace the router path between a host system and its destination by sending packets and measuring its delay in transit. This tool is useful for troubleshooting any network issues between your system and its destination.

In order to specify the number of hops to run in a tracert, we can use the `-h <Max_Hop_Count>` option:
* (Ex. >> `tracert -h` <`Number_of_Hops`> <`IP_Address`> )

***

## Useful Tech Terms

### PFSense Router/Firewall

* [PFSense](https://www.pfsense.org/ ) is a free open source Router/Firewall software distribution which is based on the FreeBSD operating system. This is useful since network technicians can use this to set up their own Router/Firewall, giving them more control over the setup of their router and firewall settings as well as allowing them to use/install PFSense on a wider range of hardware. I thought that this lab was interesting as I haven’t had much experience configuring PFSense firewalls before, and I found it helpful being able to get hands-on experience setting up the firewall.

### RFC1918 Networks - (When setting up the PFSense firewall via web GUI)

* After a brief search, I found that [RFC1918](https://www.techtarget.com/whatis/definition/RFC-1918) refers to the standard used to assign IP addresses within a private network (i.e. Private IP Addresses). In the context of this lab, I believe we choose to uncheck the RFC1918 Networks option to “Block private networks from entering via WAN” since our assigned WAN IP is within the Private IP range. By disabling this option, we would then be able to receive network traffic from the “SYS-255-WAN”. This would allow for internet and network connectivity within my student environment. I find it useful being able to see the reasoning behind each lab configuration since it helps to deepen my understanding on the topic.

### Tracert - Syntax and Additional Information

* Before completing this lab I was not as familiar with all of the additional options available for the “tracert” command. For example, I learned that you can set the max hop count using the “-h” option). Additionally while researching, I found that Microsoft provides useful documentation on how to use a variety of their Windows commands as well as syntax and examples on how to use them (which can be helpful as a reference/troubleshooting). Additional documentation for tracert can be found [here](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tracert).





***

## Any Problems?
N/A - (Did not encounter any significant problems in this lab)