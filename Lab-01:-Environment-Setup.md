## Summary
The purpose of this lab is to set up a basic network environment in VMWare vSphere that will be used for future labs. Objectives also include: Becoming familiar with the lab environment, configuring a firewall, and configuring a Win10 Workstation to communicate with the Internet.

***

## Useful Commands/Instructions

### Configuring a pfSense router in vCenter
In this lab, one of the first objectives is to set up a pfSense router to act as the firewall/router for my network environment.

(Screenshot showing the Lab01 network diagram and an arrow + circle around the FW01 router --> caption "Figure 1: Screenshot showing the pfSense firewall/router to be configured")

* When setting up a pfSense router in vSphere, make sure to add in the necessary network adapters for the WAN and LAN connections (This can be done by: Selecting a VM > "Edit Settings" > "Add New Device" > "Network Adapter" > Select correct network for adapter > Click "OK")

(Screenshot)
Figure 2: Screenshot showing the "Add New Device" drop-down menu for adding an additional network adapter and my newly created network adapter. (reword this)

Additional documentation for installing a pfSense firewall/router can be found [here](https://docs.netgate.com/pfsense/en/latest/?_gl=1*163lny5*_ga*MjgxNjIxNDI5LjE2OTM1ODAyOTQ.*_ga_TM99KBGXCB*MTY5MzYwMzE1Ny4yLjEuMTY5MzYwMzIzNS41NC4wLjA.).

***

## Any Problems?