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
## Development software

```
sudo pacman -S git unp zip unzip p7zip qemu-desktop virt-manager remmina libreoffice-fresh \
base-devel gimp inkscape keepassxc lazarus haxe zig godot sqlite3 curl wget mlocate nano
```
base-devel is like build-essential on Debian.

## Nano
```
nano .zshrc
```
To bottom add:
```
export EDITOR=nano

export PATH=~/.meteor:$PATH
```
Close and reopen terminal (like Konsole).

## Node.js

Node.js 14.x version https://wiki.archlinux.org/title/node.js

```
mkdir repos

cd repos

git clone https://github.com/nvm-sh/nvm

cd nvm

./install.sh
``` 
Close and reopen terminal (like Konsole).
``` 
nvm install 14.21.3

nvm use 14.21.3
``` 

## Updating file locations

For package mlocate:
```
sudo updatedb
```
Finding file:
```
locate filename
```
## Installing Meteor.js on arm64

Note: This did not work, got some errors.

Originally from https://github.com/meteor/meteor/pull/12160#issuecomment-1483260406
```
sudo npm -g install @mapbox/node-pre-gyp

sudo npm -g install node-gyp

cd

git clone https://github.com/meteor/meteor .meteor

cd .meteor

git checkout origin/release-2.12

git merge remotes/origin/feature-linux-arm

time ./scripts/generate-dev-bundle.sh

cd ..

nano .bashrc
```
