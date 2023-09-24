## Summary

***

## Useful Commands/Instructions

### (Commands/Instructions here)

***

## Useful Tech Terms

### (Useful Tech Terms Here)

***

## Any Problems?

### "abrt-cli status timed out" Error
Upon login to dhcp01 as my user account, I found that I encountered an error that stated "abrt-cli status timed out" (<-- insert link here)
Based on a brief search, I found that this error occurs when "abrt" or the "automatic bug reporting tool" service was unable to start up properly. 

* In order to resolve this error, I found that rebooting the system was sufficient in removing the error message. To reboot a CentOS system you can press "`CTRL + Alt + Del`". After rebooting, I found that the error message was no longer there and the system was working normally.