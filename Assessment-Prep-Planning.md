## Summary

The purpose of this Tech Journal Entry is to assist in the planning and preparing of the SYS-255 Class Network Rebuild Assessment, (Essentially, we are starting from scratch and building our way back up again). 
* On this page, I will also be creating a network diagram and documenting necessary information such as: `Devices`, `Hostnames`, `IPs`, `Services`, and `Cabling/Networking`

> **All of which is intended to be used as a helpful resource and reference page

***

## Network Diagram

(Network Diagram Here)

***

## Network Config Information

### Config info for FW01

* Network Adapters: <1xWAN>, <1xLAN>
* IPs: WAN (*See "Network Assignments" REF chart), LAN = 10.0.5.2/24
* Hostname: "fw01-michael.michael.local"
* Admin Account: (*See Password Mgr)

> Additional Information --> [Here](https://github.com/ItsMmmike/SYS-255_Tech-Journal/wiki/Lab-01%3A-Environment-Setup) (Lab 01)

### Config info for WKS01

* Network Adapter: (SYS-255 LAN)
* IP: 10.0.5.100/24 >> (**Set to auto-config when DHCP is set)
* Hostname: "wks01-michael"
* User Accounts: 

> Additional Information Found here (<-- Make the link here)

### Config info for AD01

* Network Adapter: (SYS-255 LAN)
* IP: 10.0.5.5/24
* Hostname: "ad01-michael"
* User Accounts: "user.name-loc" >> (**Use Domain users when ADDS is set)

> Additional Information Found here (<-- Make the link here)

### Config info for DHCP01

* Network Adapter: (SYS-255 LAN)
* IP: 10.0.5.3/24
* Hostname: "dhcp01-michael"
* User Accounts: <root> --> see Class Ref Page

> Additional Information Found here (<-- Make the link here)

***

## Plan of Action
(list steps and procedures here)

1. Configure and setup FW01 (**Ref to LAB 01)
2. Configure and setup WKS01


