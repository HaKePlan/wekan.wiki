## What is ReactOS ?

Website: https://reactos.org

ReactOS is original code, independently developed Windows 2003 32bit compatible OS. There is not any code that is copied from MS, MS can not shut them down.

ReactOS is Open Source. You can make your own ReactOS distro:
https://reactos.org/faq/#free-and-open-source

"The ReactOS kernel is the only complete implementation of an NT kernel outside of the Microsoft campus"
https://reactos.org/architecture/

## Download ReactOS and VirtualBox

Download ReactOS 32bit bootcd from https://reactos.org

Download VirtualBox from https://www.virtualbox.org

## Installing VirtualBox

### To Windows

1. Install exe.
2. Install Oracle VM VirtualBox Extension Pack from https://www.virtualbox.org/wiki/Downloads

### To Linux

1. Add repo for your distro.
2. Add keys for repo.
3. Install VirtualBox.
4. Install Oracle VM VirtualBox Extension Pack from https://www.virtualbox.org/wiki/Downloads
5. Add your Linux username (like /home/username directory , there is username) to group vboxusers:

```
sudo nano /etc/group
```
And there for example:
```
vboxusers:x:143:username
```
Save and exit nano: Ctrl-o Enter Ctrl-x

6. Reboot

## Install ReactOS

Copy reactos.iso to /home/user/VirtualBox VMs, if on Linux.

When you add new VM to VirtualBox starting with name "ReactOS", VirtualBox automatically selects Windows 2003 32bit, but you need to add more compatible settings from here:
https://reactos.org/wiki/VirtualBox

When installing ReactOS, and selecting filesystem, I usually select FAT32 Quick format, that is most stable. Yes, there is also Btrfs option.

There is also ReactOS 64bit, but it's not as stable as ReactOS 32bit. I don't know does 64bit version nightly images boot properly yet.

## Compiling newest ReactOS git version on ReactOS

Compiling ReactOS on ReactOS works, I just tried it. (Compiling ReactOS on Linux did not work on my too new distro Ubuntu 22.04).

1. Install Mypal webbrowser and Git for Windows from ReacOS App Store. That old Mypal version is fork of Firefox, made compatible with WinXP and ReactOS. Newer Mypal versions do not run in ReactOS.

2. Use Mypal to download newest RosBe Windows version from https://reactos.org/wiki/Build_Environment (because ReactOS App Store has old version). Create directory C:\repos with ReactOS File Manager. Then install RosBe, to use C:\repos as home directory (this is because by default it would set home directory somewhere where is space in directory name, there can not be space because then it does not work).

3. Double click RosBe from desktop, or from Start menu.