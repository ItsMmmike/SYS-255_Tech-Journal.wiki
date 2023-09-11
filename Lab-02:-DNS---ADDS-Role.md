## Summary
In this lab we install and configure a DNS and ADDS server within our vSphere student lab environment. Objectives include: Initial setup of the “ad01” Win Server 2019, Configuring the ADDS and DNS roles, and joining “wks01” onto my new AD domain.

***

## Useful Commands/Instructions

### How to Create "A"/"PTR" Records for DNS (Windows Server 2019)
In order to create either `A` or `PTR` records for DNS, we first need to make sure that the `DNS Role` is configured on our Windows Server 2019 box.

After installing the DNS Role, we can then go to "Server Manager" > Select "Tools" > "DNS". This will open up `DNS Manager` which is where we'll be able to configure both our `A` and `PTR` records.

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/60fd90ed-c2e8-4647-a725-d8964748f2e4)

From here we can create an `A` Record by: Selecting the drop down for our DNS Server > Selecting "Forward Lookup Zones" > Right-Click on the domain name (ex. domain_name.local) > Selecting "New Host (A or AAAA)" > Input the hostname and IP for the DNS A Record entry > And Lastly, Selecting "Add Host".

* Note: We can also create a new PTR Record for our A Record by selecting the checkmark at the bottom left of the "New Host" Screen (**This only works after we configure our Reverse Primary Lookup Zone)



### Using nslookup to test DNS and ADDS setup

In PowerShell/CMD, the `nslookup` command can be used to test if our Domain's DNS Server is configured properly. The following commands can be used to test whether our DNS server is able to resolve: 
1. A reverse DNS query - `nslookup (ip_here)`
2. A DNS query via Hostname - `nslookup (hostname_here)`
3. A response from the domain's DNS Server - `nslookup (domain.local_here)`

***

## Useful Tech Terms

### NetBIOS Name - (During the configuration phase of the ADDS)

* [NetBIOS](https://www.techtarget.com/searchnetworking/definition/NetBIOS) or Network Basic Input/Output System is a legacy network service that enables computers applications to communicate with each other over a LAN. NetBIOS was first developed in the 1980s by IBM and later picked up by Microsoft. Similarly to DNS, NetBIOS can be used to resolve names to IP. However, the main difference between the two is that DNS makes use of a hierarchical naming structure (allowing for more scalability, thus making it more useful/popular today), whereas NetBIOS can only be used within a LAN environment. In the case of configuring the ADDS Server, NetBIOS is still used in order to support backwards compatibility with older devices.

### "Promoting" an ADDS Server
* In this lab, we promoted our ADDS server in order to make AD01 the [Domain Controller](https://www.solarwinds.com/resources/it-glossary/domain-controller) (DC) of my student domain. The process of Promoting an ADDS Server usually takes place after the initial setup of a new server, following the installation of the ADDS Role. The main benefit of promoting our ADDS server to a DC is so that we can create a new AD Forest/domain, which enables domain admins to centrally configure/manage user accounts and various other network resources. Another main benefit to having a DC is that it allows the domain admin to assign security groups and permissions helping to increase network security access for a given organization.

### DRSM password- (What is this and how is this used to recover a domain's directory?)
* DRSM or Directory Services Restore Mode is a utility that allows an administrator to boot up their Domain Controller in the event that the AD data base needs to be repaired/recovered. DRSM is similar to Windows Safe Mode, however this utility only works on Windows Server Domain Controllers. Addtionally, the DRSM password is typically set when configuring a new Domain Controller and allows for an administrator to log into the server when booting with DRSM. DRSM is particularly useful for restoring an AD/AD Forest, especially if the AD is damaged and the Domain Admin is unable to log into the domain.

Additional information can be found [here](https://www.techtarget.com/searchwindowsserver/definition/Directory-Services-Restore-Mode-DSRM#:~:text=Directory%20Services%20Restore%20Mode%20(DSRM)%20is%20a%20Safe%20Mode%20boot,for%20Windows%20Server%20domain%20controllers.).

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)