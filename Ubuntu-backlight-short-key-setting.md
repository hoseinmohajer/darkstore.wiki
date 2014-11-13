Solution:

Edit GRUB:
```code
sudo nano /etc/default/grub 
```
change GRUB_CMDLINE_LINUX_DEFAULT to
```code
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_osi=Linux acpi_backlight=vendor"
```
then:

sudo update-grub
Reboot.

Controls are working.