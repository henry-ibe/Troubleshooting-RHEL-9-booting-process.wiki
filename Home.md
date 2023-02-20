Welcome to the Troubleshooting-RHEL-9-booting-process wiki!
This article will cover the following topics: 
RHEL 9 Booting procedures... Passing Kernel Boot Argument... Using a Rescue Disk... Fixing common issues in system Bootig.

Exercise 1: Troubleshooting Targets
* Restart the computer and when the GRUB 2 menu shows, press e. 
* Go to the end of the line that starts with Linux and edit that line. Remove the rhgb quit and replace it with "systemd.unit=rescure.target" press 'ctrl-x to boot.
* Enter the root password, type "systemctl reboot" to reboot the machine
* When the GRUB and edit the Linux line again "systemd.unit=emergency.target. press ctrl-X to boot with this option. 
* reboot to start the computer into the default target.


