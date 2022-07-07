## What is ReactOS ?

Website: https://reactos.org

ReactOS is original code, independently developed Windows 2003 32bit compatible OS. There is not any code that is copied from MS, MS can not shut them down.

ReactOS is Open Source. You can make your own ReactOS distro:
https://reactos.org/faq/#free-and-open-source

"The ReactOS kernel is the only complete implementation of an NT kernel outside of the Microsoft campus"
https://reactos.org/architecture/

## Download ReactOS and VirtualBox

Download ReactOS 32bit stable release bootcd from https://reactos.org

Download newest VirtualBox from https://www.virtualbox.org

## Install VirtualBox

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

1. Copy reactos.iso to /home/user/VirtualBox VMs, if on Linux.

2. When you add new VM to VirtualBox starting with name "ReactOS", VirtualBox automatically selects Windows 2003 32bit, but you need to add more compatible settings from here:
https://reactos.org/wiki/VirtualBox

I used these settings with newest ReactOS:
- General: ReactOS, Windows 2003 32bit
- System/Motherboard: 4096 MB (because I'm compiling. Although 2000 GB could be enough).
- System/Motherboard: [X] Enable I/O APIC
- System/Processor: 1 CPU
- Dispay/Screen: Video Memory: 64 MB (max if installing VirtualBox client extensions, but I did not install them). VBoxVGA. No 3D Acceleration, because it's not supported in newest VirtualBox (only old VirtualBox supports it).
- Storage: 60 GB .vdi (compiling ReactOS may take 30 GB)
- Storage: Add reactos.iso to virtual CD drive from /home/username/VirtualBox VMs
- Audio: Pulseaudio (if linux)
- Network: Bridged Adapter (because I test webservers, ReactOS has it's own IP address at network)
- Network/Adapter 1/Advanced/Adapter Type: PCnet-FAST III
- USB: 2.0

3. Click OK and Start, to start ReactOS VM.

4. When installing ReactOS, and selecting filesystem, I usually select FAT32 Quick format, that is most stable. Yes, there is also Btrfs option.

5. For resolution, I selected 1024x786x32, because it fits to my laptop screen.

6. (For language, I chose my mother language, Finnish. I'm translating ReactOS to Finnish.)

There is also ReactOS 64bit, but it's not as stable as ReactOS 32bit. I don't know does 64bit version nightly images boot properly yet.

## Install software to ReactOS

From ReactOS Desktop doubleclick `ReactOS Application Manager`, there in GUI is list  apps that are compatible with ReactOS. Not all newest software works on ReactOS. There MyPal webbrowser is most compatible with Javascript etc.

If downloading some software is slow, then it may be easier and faster to download it on Linux side, use Brasero or K3b to add those files to .iso image, and add that .iso to CD/DVD drive of VirtualBox ReactOS VM.

## Compiling newest ReactOS git version on ReactOS

Compiling ReactOS on ReactOS works, I just tried it. (Compiling ReactOS on Linux did not work on my too new distro Ubuntu 22.04).

1. Install Mypal webbrowser and Git for Windows from ReacOS App Store. That old Mypal version is fork of Firefox, made compatible with WinXP and ReactOS. Newer Mypal versions do not run in ReactOS (newest Mypal is at https://mypal-browser.org and source at https://github.com/Feodor2/mypal).

2. Use Mypal to download newest RosBe Windows version from https://reactos.org/wiki/Build_Environment (because ReactOS App Store has old version). Create directory C:\repos with ReactOS File Manager. Then install RosBe, to use C:\repos as home directory (this is because by default it would set home directory somewhere where is space in directory name, there can not be space because then it does not work).

3. Double click RosBe from desktop, or from Start menu.

4. Build info is at https://reactos.org/wiki/Building_ReactOS , but I did it like below:

```
cd C:\repos
```

5. Clore ReactOS repo:

a) Smallest download, only newest code, no version history:
```
git clone --branch master --depth 1 https://github.com/reactos/reactos
```

b) Biggest download, all history:
```
git clone https://github.com/reactos/reactos
```

6. Compile only bootcd:
```
cd reactos

configure.cmd

cd output-MinGW-i386

ninja bootcd
```

7. Using Mypal webbrowser, upload `C:\repos\reactos\output-MinGW-i386\bootcd.iso` somewhere.

8. Create new VirtualBox VM, for example named `ReactOS newest`, and install it like above at `Install ReactOS` 