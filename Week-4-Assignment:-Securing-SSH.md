## Summary

In this assignment, I researched how to better secure SSH on a CentOS system by disabling Remote SSH access as the Root User.

***

## Useful Commands/Instructions

### Disabling Root Remote Access to SSH
In order to disable remote SSH access for the "root" user, first log into the "dhcp01" VM and elevate privs to `root` using `sudo -i` if necessary. From here we would want to edit the SSH config file located at `/etc/ssh/sshd_config`, this can be done using either Vim and or Nano. (Example below uses Vim)

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/9ca6d0cd-9691-4cfa-a70c-1d2e357f11c9)

Once editing the file, navigate over to the line `#PermitRootLogin Yes` --> Change this line so that it reads `PermitRootLogin no` (This does 2 things: First, removing the "#" enables this setting and secondly, by changing this setting to "no" we prevent the root user from being able to log into SSH)

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/fce6b11b-58e0-45ff-9111-b9a4e998da45)

After making these changes to the SSH config file, be sure to save and exit the file! (In vim, the command would be "`:wq`")

Next, we need to restart the SSH service in order for our changes to apply. This can be done using `systemctl restart sshd` (Additionally, `systemctl status sshd` can be used to verify if the SSH service was able to restart properly).

![image](https://github.com/ItsMmmike/SYS-255_Tech-Journal/assets/113321364/361212f9-e8a5-41e1-a4b9-41ff4267f718)


Additional Information can be found --> [here](https://www.ionos.com/help/server-cloud-infrastructure/getting-started/important-security-information-for-your-server/deactivating-the-ssh-root-login/).

***

## Any Problems?

N/A - (Did not encounter any significant problems in this lab)
