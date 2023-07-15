## Amiga Internet with NexDock 360 with A500 mini, does not work yet?

UPDATE 2023-07-15: When I tried again, it looks like IBrowse loaded aminet webpage from cache. When I tried some other links, they did not work, showed some errors about DNS. But looking at local network webpage with just IP address did not work. Maybe I am wrong? I try to figure out how to load kernel module, or to get this working.

Does not work yet:

1. Extract 1) AmiNIMiga and 2) Optionally Pandory to SanDisk Ultra USB stick. Pandory is not required, but if you add it, let Pandory owerwrite that one file from AmiNIMiga. More info below at topic `NexDock with A500 Mini`. Note: This does not require NexDock. This only requires A500 mini and USB Ethernet adapter like at step 3.

2. Edit USB stick directory `Extra CFGS/*.uae` all .uae textfiles, search from there `bsdsocket` , there change it to `bsdsocket_emu=true` and save. This enables Internet.

3. Connect USB Ethernet adapter to A500 Mini. For example, I have `TP-Link Model UE300 USB 3.0 to Gigabit Ethernet Adapter` but it's possible it works with others too.

4. Power on A500 mini, start AmiNIMiga, and browse Internet with for example with Work/Internet/IBrowse.

<img src="https://wekan.github.io/nexdock/nexdock-a500mini-internet.jpg" width="100%" alt="NexDock 360 with A500 mini, Internet" />

***
Related: https://github.com/wekan/wekan/wiki/Amiga
***

## NexDock 360 with A500 Mini

Date: 2023-07-03

Using https://nexdock.com 360, Amiga 500 Mini laptop with working touchscreen, touchpad, and backlit keyboard, running AmigaOS 3.1 680x0. A500 Mini has arm64 hardware similar to RasPi3, has boot menu to some included Amiga games, and USB icon where from FAT32 formatted USB stick it's possible to run .adf files, or start custom distro like AMiNIMiga or Pandory (links below image at step 3). More info about Amiga in general at https://github.com/wekan/wekan/wiki/Amiga .

I recommend trying to shutdown properly, from AmigaOS top menus back to A500 main menu, and there at bottom shutdown menus. Because sometimes FAT32 gets corrupted, shows errors, and needs reinstall.

Keyboard backlight can be turned on with Fn-F11. Fn is near bottom left corner of keyboard, and F11 is near top right of keyboard.

<img src="https://wekan.github.io/nexdock/nexdock-a500mini.jpg" width="100%" alt="NexDock 360 with A500 mini" />

### Wires at A500 mini, from left to right

1. A500 mini USB to Ethernet adapter. Works, see above.

Old info:

  a) Linux kernel driver added (try to find some forum post about it that I read previously, precompiled one and order compatible model USB to Ethernet adapter, or compile driver for this USB Ethernet adapter)

- This precompiled USB Ethernet driver [ipv4.ko](https://wekan.github.io/nexdock/ipv4.ko) from https://thec64community.online/post/11547/thread. It's a Realtek 8153 (original filename r8152.ko, but this is only for Realtek 8153) https://thec64community.online/post/11564/thread . He is using the out-of-tree driver that he was using on the C64 Maxi, though he suspected the in-tree driver works fine too. Related [serialusb.zip](https://wekan.github.io/nexdock/serialusb.zip).
- https://thec64community.online/board/51/thea500-general
- Kernel source https://github.com/oleavr/rgl-a500-mini-linux-3.10/ and related kernel config [config.THEA500](https://wekan.github.io/nexdock/config.THEA500)
- Some tools https://github.com/oleavr/thea500-tools
- Maybe something related https://github.com/CommodoreOS
- https://github.com/BlitterStudio/host-run

  b) Amiga Emulator software supported override that maybe would work without compiling Linux Kernel driver (there was some news about this somewhere).

- https://blitterstudio.com/amiberry/
- https://github.com/BlitterStudio/amiberry/releases

2. At A500 mini USB2 port, USB3 hub to:

  2.1. Wireless dongles to my wireless keyboard MX Keys, that I use sometimes. MX Keys can connect to 3 devices: 2 bluetooth and 1 USB dongle. 

  2.2. Wireless dongle to my MX Master 3S mouse, that can use 3 devices: 2 bluetooth and 1 USB dongle.

  2.3. Wired USB gamepad, came with A500 Mini. (A500 Mini also came with wired USB mouse).

  2.4. USB3 from A500 mini to USB-C at NexDock left side near screen, so that works touchscreen and touchpad to move mouse pointer, and backlit keyboard to type.

3. USB3 128 GB stick where is:

  3.1. AMiNIMiga distro from https://www.aminimiga.com

  3.2. AmigaForever Workbench 3.1 adf and kickstart files. At USB stick directory AMiNIMiga/Hardfolders/Shared I added files with these names: Workbench31.adf, Extras31.adf, Storage31.adf, Install31.adf, Fonts31.adf . At directory AMiNIMiga/Hardfolders/Shared/roms, I have files like amiga-boot-a1000.rom, and others I copied from AmigaForever. When starting AMiNIMiga, it reads these files to setup all correctly, and finally starts AmigaOS.

  3.3. Pandory https://github.com/TeamPandory/pandory500 . Panodyry requires A500 Mini update version 1.1.1 from https://retrogames.biz/support/thea500-mini/upgrade/ , that update is also compatible with AMiNIMiga. When extractin Pandory, let overwrite that one file from AmiNIMiga

4. A500 Mini "HDMI" to NexDock "miniHDMI" at left side front (or whatever that midsize HDMI is called, cable included with Nexdock).

5. Wall socket to USB-C power at A500 Mini. Actually, that power wire is from socket USB to 3 different power cables: USB-C, iPhone and microUSB, but here is only to USB-C used to power A500 Mini.

### At NexDock 360, from left to right

6. USB3 from A500 mini to USB-C at NexDock left side near screen, so that works touchscreen and touchpad to move mouse pointer, and backlit keyboard to type.

7. A500 Mini "HDMI" to NexDock "miniHDMI" at left side front (or whatever that midsize HDMI is called, cable included with Nexdock).

8. Wall socket to USB-C power at Nexdock right side near screen.

### Kind of unrelated, at photo is also

9. Bigger green and smaller orange 3D printed OpenBSD mascot Puffy. Color depends on what color is used to print 3D object. For more info, see:
- https://www.thingiverse.com/thing:228761
- https://www.thingiverse.com/thing:5247459
- https://www.openbsd.org/lyrics.html
- https://www.openbsd.org/artwork.html

10. A penguin carrying a small penguin with binoculars on its head in a life ring. I do not remember where I got this.

11. LG 43" LED TV.

12. At front, mouse pad at desk.

### Speed: SysInfo 4.4

<img src="https://wekan.github.io/nexdock/nexdock-a500mini-sysinfo.jpg" width="100%" alt="NexDock 360 with A500 mini, Speed with SysInfo 4.4" />

## NexDock 360 with RasPi4

Date: 2021-12-30

I today got Nexdock 360 from https://nexdock.com . It did take about 10 days to deliver from Netherlands to Finland. I'm thinking Nexdock to be kind of a version of stateless laptop https://blog.invisiblethings.org/papers/2015/state_harmful.pdf .

Anyway, here is RasPi4 that has 4 GB RAM, and now with Nexdock added, it is touchscreen laptop with keyboard backlight, touchpad, extra microSD slot, extra USB-C input with adapter USB-C to USB. I did draw text "Lunduke" directly to touchscreen at Inkscape. I can pinch-zoom Inkscape "paper", change size of that text, move windows with touch, etc.

The config changes I did to Raspberry Pi OS:

```
sudo nano /boot/config.txt
```

Add to bottom:
```
# USB Type-C Host for Nexdock.com

dtoverlay=dwc2,dr_mode=host
```

<img src="https://wekan.github.io/nexdock/nexdock-raspi4.jpg" width="100%" alt="NexDock 360 with RasPi4" />

Wires:

1. Wall socket to USB-C power to Nexdock right side back

2. Wall socket to USB-C power at RasPi4, so that RasPi4 gets enough power to boot. RasPi4 is power hungry, earlier RasPi models can work with power from Nexdock.

3. RasPi4 microHDMI to HDMI to Nexdock miniHDMI at left side front (or whatever that midsize hdmi is called, cable included with Nexdock

4. RasPi4 wired Ethernet

5. RasPi4 USB2 to my external USB wired mouse

6. RasPi4 USB3 to Nexdock USB-C at right side back, with my own cable that I use for charging Android phone. This does make Nexdock touchscreen, backlit keyboard, touchpad, microSD port at right side back, USB-C port at right side front work. Included is USB-C to USB adapter for mouse, USB storage etc.

I prefer typing when I have turned backlit keyboard on, and touchpad off.

Touchscreen works in Raspberry Pi OS. Touchscreen does not work at RISC OS Direct, so there I use my wired USB mouse.

I am very happy with Nexdock, it is excellent for my developer use, and completely silent with RasPi4. This is my first touchscreen backlit keyboard laptop.

But is this portable? No way, RasPi4 is very power hungry, and look at the amount of wires! This is dongle world like Apple style! But for single-board computers use, changing microSD cards, etc, it is huge improvement in usability.
I did not get Nexdock working with my smartphones yet. I will try Nexdock with my other devices too.