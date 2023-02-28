# Package management for various OS

- [Ubuntu](#Ubuntu)
- [FreeDOS](#FreeDOS)
- [NetBSD](#NetBSD)
- [OpenBSD](#OpenBSD)

## Killing VirtualBox that is stuck

killvm.sh
```
killall VirtualBox VirtualBoxVM
```

## Ubuntu

1. Edit file: `nano update.sh`
2. Save and Exit: Ctrl-o Enter Ctrl-x Enter
3. Change to executeable: `chmod +x update.sh`
4. Update: `./update.sh`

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
search.sh
```
sudo apt-cache search $1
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
```
uninstall-all.sh
```
# more dangerous, all configs and data:
sudo apt --purge remove $1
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

https://www.freedos.org

When installing to VirtualBox, set harddisk .vdi growable max size to 4000 MB / 4 GB, because LiveCD + BonusCD could take nearly 2 GB total disk space.

1. Install from LiveCD
2. Boot from harddisk
3. Insert BonusCD
4. Edit and save .bat files: `edit update.bat`
6. Update: `update`
7. Search: `search zip`

Packange management TUI:
```
fdimples
```

Package management CLI: https://fdnpkg.sourceforge.net

update.bat
```
fdnpkg update
```
search.bat
```
fdnpkg search %1
```
install.bat
```
fdnpkg install %1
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

1. Edit file: `nano update.sh`
2. Save and Exit: Ctrl-o Enter Ctrl-x Enter
3. Change to executeable: `chmod +x update.sh`
4. Update: `./update.sh`

Package management: https://www.netbsd.org/docs/pkgsrc/using.html

Before these, change to root:
```
su
```
update.sh
```
pkgin upgrade
```
search.sh
```
pkgin search $1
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
/sbin/shutdown -p now
```
reboot.sh (does now work well in VirtualBox 7.0.6 in Ubuntu, better to shutdown like above instead)
```
/sbin/reboot -r now
```

## OpenBSD

1. Edit file: `nano update.sh`
2. Save and Exit: Ctrl-o Enter Ctrl-x Enter
3. Change to executeable: `chmod +x update.sh`
4. Update: `./update.sh`

Package management: https://www.openbsd.org/faq/faq15.html

Before these, change to root:
```
su
```
update.sh
```
pkg_add -u
```
search.sh
```
pkg_info -Q $1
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