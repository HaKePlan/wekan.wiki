## RISC-V LicheePi4A

https://sipeed.com/licheepi4a

I have model that is 8+8 GB, that means 8 GB RAM and 8 GB internal storage. I was confused when buying this, 8+8 does NOT mean 16 GB RAM.

I downloaded newest manufacturer provided Debian 12 Gnome RISC-V from Mega, and installed it to internal 8 GB disk of LicheePi 4A, with this multi-step process, using my M1 Air, LicheePi 4A USB-C connected to USB3 port of M1 Air extender:

https://wiki.sipeed.com/hardware/en/lichee/th1520/lpi4a/4_burn_image.html

I used this to write image on Mac M1 Air:
```
#!/bin/bash

sudo ../burn_tools/mac/fastboot flash ram ./u-boot-with-spl-lpi4a-20230510.bin     

sudo ../burn_tools/mac/fastboot reboot

sleep 10

sudo ../burn_tools/mac/fastboot flash uboot ./u-boot-with-spl-lpi4a-20230510.bin     

sudo ../burn_tools/mac/fastboot flash boot ./boot-20230510-230240.ext4   

sudo ../burn_tools/mac/fastboot flash root ./rootfs-20230511-183752-gnome.ext4
```
This Debian 12 Gnome has some acceleration in graphics. Cooler spins sometimes more sometimes less, having some sound.

In this image, from top left:
- 12V power, using power from my old external harddrive
- USB3 to USB wireless headset dongle and USB SSD harddrive
- USB mouse and USB keyboard
- First 1000M Ethernet that does not have PoE, so it uses less power. This has 2 Ethernet ports. It is possible to connect to WLAN, but I used Ethernet instead.

At bottom:
- Full size HDMI, connected to my 43" TV, using 3840x2160 resolution at 60 Hz

<img src="https://wekan.github.io/LicheePi4A/LicheePi4A.jpg" width="100%" alt="LicheePi 4A" />

Currently I'm typing to Firefox running on this LicheePi 4A, logged into Locals.Lunduke.com . Also compiling TSC https://secretchronicles.org/ and Godot.

## Do not install updates to internal drive

Updating to newer kernel messes up drivers, so do not `apt upgrade` or `apt dist-upgrade`. Only do `apt update`, and install only minimal required packages, because internal 8 GB drive is very small.

Messing up usually requires reinstall.

## Firefox sometimes segfaults

So maybe use some other computer for Firefox.

## Chroot

Because internal 8 GB storage is too small to install packages, I am using external USB3 SSD drive where I add Chroot of newest Debian Sid RISC-V.

https://wiki.debian.org/chroot

Remount with exec and dev so I can install Chroot. As root:
```
apt -y install debootstrap

mkdir -p /media/sipeed/L500GB/debian

mount -i -o remount,exec,dev /media/sipeed/L500GB

debootstrap --no-check-gpg sid /media/sipeed/L500GB/debian http://ftp.ports.debian.org/debian-ports/

chroot /media/sipeed/L500GB/debian
```