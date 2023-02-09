# Package managers for various OS

1. Edit script: `nano something.sh`
2. Save and Exit: Ctrl-o Enter Ctrl-x Enter
3. Make executeable: `chmod +x *.sh`

## Killing VirtualBox that is stuck

killvm.sh
```
killall VirtualBox VirtualBoxVM
```

## Ubuntu

more-package-managers.sh
```
sudo apt -y install flatpak gnome-software-plugin-flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
sudo apt -y install snapd
sudo reboot
```
update.sh
```
sudo apt update
sudo apt -y dist-upgrade
sudo snap refresh
flatpak update
```
clean.sh
```
sudo apt clean
sudo apt -y autoclean
sudo apt -y autoremove
```
install.sh
```
sudo apt -y install $1
```
uninstall.sh
```
sudo apt remove $1
# more dangerous, all configs and data: sudo apt --purge remove $1
```
shutdown.sh
```
sudo shutdown --poweroff now
```
reboot.sh
```
sudo shutdown --reboot now
```

## FreeDOS

When installing to VirtualBox, set harddisk .vdi growable max size to 4000 MB / 4 GB, because LiveCD + BonusCD could take nearly 2 GB total disk space.

1. Install from LiveCD
2. Boot from harddisk
3. Insert BonusCD
4. Update and install software

update.bat
```
fdnpkg update
```
reboot.bat
```
reboot
```
shutdown.bat
```
shutdown
```

## NetBSD

Before these, change to root:
```
su
```
update.sh
```
pkgin upgrade
```
install.sh
```
pkgin install $1
```
uninstall.sh
```
pkg_delete $1
```
shutdown.sh
```
shutdown -p now
```
reboot.sh (does now work well in VirtualBox 7.0.6 in Ubuntu, better to shutdown like above instead)
```
shutdown -r now
```

## OpenBSD

Before these, change to root:
```
su
```
update.sh
```
pkg_add -u
```
install.sh
```
pkg_add $1
```
uninstall.sh
```
pkg_delete $1
```
shutdown.sh
```
halt -p
```
reboot.sh (does now work well in VirtualBox 7.0.6 in Ubuntu, better to shutdown like above instead)
```
reboot
```