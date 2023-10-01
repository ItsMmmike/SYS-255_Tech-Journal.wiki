## Summary

The purpose of this Tech Journal Entry is to assist in the planning and preparing of the SYS-255 Class Network Rebuild Assessment, (Essentially, we are starting from scratch and building our way back up again). 
* On this page, I will also be creating a network diagram and documenting necessary information such as: `Devices`, `Hostnames`, `IPs`, `Services`, and `Cabling/Networking`

> **All of which is intended to be used as a helpful resource and reference page

***

## Network Diagram

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/9eef4ad9-22db-4d38-ba02-301391c86a13)


***

## Network Config Information

### Config info for FW01

* Network Adapters: <1xWAN>, <1xLAN>
* IPs: (WAN = 10.0.17.110), (LAN = 10.0.5.2/24)
* Hostname: "fw01-michael.michael.local"
* Admin Account: (*See Password Mgr)

> Additional Information --> [Here](https://github.com/ItsMmmike/SYS-255_Tech-Journal/wiki/Lab-01%3A-Environment-Setup) (Lab 01)

### Config info for WKS01

* Network Adapter: (SYS-255 LAN)
* IP: 10.0.5.100/24 >> (**Set to auto-config when DHCP is set)
* Hostname: "wks01-michael"
* User Accounts: "user.name-loc" (local admin) >> (**Use Domain users when ADDS is set)

### Config info for AD01

* Network Adapter: (SYS-255 LAN)
* IP: 10.0.5.5/24
* Hostname: "ad01-michael"
* User Accounts: "user.name-loc" (local admin) >> (**Use Domain users when ADDS is set)

> Additional Information --> [Here](https://github.com/ItsMmmike/SYS-255_Tech-Journal/wiki/Lab-02:-DNS---ADDS-Role) (Lab 02)

### Config info for DHCP01

* Network Adapter: (SYS-255 LAN)
* IP: 10.0.5.3/24
* Hostname: "dhcp01-michael"
* User Accounts: <root> --> (**see Class Ref Page), **"Named" User Account (Add to "wheel"/Admin group)

> Additional Information Found Here --> ([CentOS Setup: Lab03](https://github.com/ItsMmmike/SYS-255_Tech-Journal/wiki/Lab-03:-Linux)) ([DHCP Setup: Lab04](https://github.com/ItsMmmike/SYS-255_Tech-Journal/wiki/Lab-04:-DHCP))

***

## Plan of Action

1. Configure + Setup FW01 (*See Lab 01)
2. Configure + Setup WKS01 --> (use initial config IP)
3. Use WKS01 to finalize setup of FW01 (Web Interface)
4. Configure + Setup AD01 (*See Lab 02)
5. Implement AD + Promote AD01 to DC
6. Add in necessary AD Domain Users and Admin Accounts
7. Implement DNS + Add in A/PTR Records for FW01, AD01, WKS01, and DHCP01
8. Configure AD01 as the Network's DNS Server (WKS01 and DHCP01 should point here for DNS)
9. Domain Join WKS01 to AD01
10. Configure + Setup DHCP01 (*See Lab 03)
11. Configure DHCP Server on DHCP01 (*See Lab 04)
12. Reconfigure WKS01 to use DHCP for IP config (also verify this on WKS01)
13. Secure SSH on DHCP01 (*See "Securing SSH" Week 4 Assignment)

