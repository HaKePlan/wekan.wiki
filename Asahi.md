# Asahi Linux

## 2023-06-06 Working mirrors

`/etc/pacman.d/mirrorlist` , only these uncommented and active:
``` 
### Germany
## Falkenstein
Server = http://eu.mirror.archlinuxarm.org/$arch/$repo
```
`/etc/pacman.d/mirrorlist.asahi` , only these uncommented and active:
```
### United Kingdom
## London
Server = http://uk.mirror.archlinuxarm.org/$arch/$repo

# Denmark
Server = https://dk.mirror.asahilinux.org/$arch/$repo

# Germany
## Falkenstein
Server = http://eu.mirror.archlinuxarm.org/$arch/$repo
```
## Updating packages
```
sudo pacman -Syuu
```
## Installing development software

```
sudo pacman -S git unp zip unzip p7zip qemu-desktop virt-manager remmina libreoffice-fresh \
base-devel gimp inkscape keepassxc lazarus haxe zig godot nodejs-lts-fermium \
sqlite3 curl wget mlocate
```
base-devel is like build-essential on Debian.

Node.js 14.x version https://wiki.archlinux.org/title/node.js

## Installing Meteor.js on arm64

https://github.com/meteor/meteor/pull/12160#issuecomment-1483260406


