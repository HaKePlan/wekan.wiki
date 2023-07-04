Also see: [Windows](Windows)

[Other CPU/OS On-Premise WeKan install](https://github.com/wekan/wekan/wiki/Raspberry-Pi)

## a) Wekan Windows 64bit version On-Premise

REQUIRED TO READ: [HOW TO SET CORRECT SETTINGS](https://github.com/wekan/wekan/issues/4932)

1. Download wekan-VERSION-amd64-windows.zip from https://github.com/wekan/wekan/releases or https://releases.wekan.team/windows/

2. Check required compatible version of Node.js from https://wekan.github.io `Install WeKan ® Server` section and Download that version node.exe for Windows 64bit from https://nodejs.org/dist/

3. Check required compatible version of MongoDB from https://wekan.github.io `Install WeKan ® Server` section and Download that version Windows MongoDB .msi installer from https://www.mongodb.com/try/download/community

4. Download [start-wekan.bat](https://raw.githubusercontent.com/wekan/wekan/master/start-wekan.bat)

5. Copy files from steps 1-4 to offline Windows computer

6. Install MongoDB.msi . In installer, uncheck downloading MongoDB compass.

7. Unzip wekan-VERSION.zip and copy it's bundle directory files `node.exe` and `start-wekan.bat`

8. Edit `start-wekan.bat` with Notepad. There add windows computer IP address etc, like this, then Wekan will be at http://192.168.100/sign-in
```
SET ROOT_URL=http://192.168.0.100

SET PORT=80
```
Or other port:
```
SET ROOT_URL=http://192.168.0.100:2000

SET PORT=2000
```
Then Wekan will be at http://192.168.0.100:2000/sign-in

9. Double click `start-wekan.bat` to run it. (It may need right click, Run as Administrator).

10. For mobile devices, you can [create PWA app icon](PWA) using that http://192.168.0.100:2000/sign-in

## WeKan Updates

1. If there is newer MongoDB and Node.js version mentioned at https://wekan.github.io , in your current version you can use mongodump to backup database like this:
```
mongodump
```
at https://github.com/wekan/wekan/wiki/Backup . Mongodump command is at MongoDB Tools and MongoDB Shell that can be downloaded from mongodb.com . Backup is in directory `dump`.

2. If there is files at `WRITABLE_PATH` directory mentioned at `start-wekan.bat` of https://github.com/wekan/wekan , also backup those.

3. Then download newest WeKan bundle .zip file from https://github.com/wekan/wekan/releases

4. Replace old bundle with new from that .zip file.

5. Remove old Node.js and MongoDB (at Windows, Control Panel / Add Remove Programs)

6. Install newest Node.js and MongoDB version that is mentioned at https://wekan.github.com , also remove and install newest MongoDB tools and MongoDB Shell from mongodb.com

7. Restore database with mongorestore, like this:
```
mongorestore --drop
```
If there are errors, try this instead:
```
mongorestore --drop --noIndexRestore
```
8. Start wekan with `start-wekan.bat`

9. If WeKan does not start with your old start-wekan.bat, download newest [start-wekan.bat](https://raw.githubusercontent.com/wekan/wekan/master/start-wekan.bat) and look are there differences to your old start-wekan.bat . For example, with this command, could work on WSL or PowerShell or Linux or after installing git:
```
diff old-start-wekan.bat start-wekan.bat
```

## b) How to fix errors on Linux bundle to create Windows bundle

Download Linux bundle wekan-VERSION.zip from from https://github.com/wekan/wekan/releases or https://releases.wekan.team/

```
npm install -g node-pre-gyp

cd bundle\programs\server\npm\node_modules\meteor\accounts-password

npm remove bcrypt

npm install bcrypt
```

## c) WSL

[WSL](WSL)

## d) Wekan to VirtualBox Ubuntu offline

1. Install newest [VirtualBox](https://www.virtualbox.org/)

2. Install newest [Ubuntu 64bit](https://ubuntu.com) to VirtualBox

3. Install Wekan [Snap](https://github.com/wekan/wekan-snap/wiki/Install) version to Ubuntu with these commands:
```
sudo snap install wekan
```

4. Shutdown Ubuntu

5. At VirtualBox menu, export appliance to `wekan.ova` file

6. Copy `virtualbox-install.exe` and `wekan.ova` to offline computer

7. At offline computer, install virtualbox and import wekan.ova

8. Set virtualbox network to bridged:
https://github.com/wekan/wekan/wiki/virtual-appliance#how-to-use

9. Start VirtualBox and Ubuntu

10. In Ubuntu, type command:
```
ip address
```
=> it will show Ubuntu IP address

11. In Ubuntu Terminal, type with your IP address,
at below instead of 192.168.0.100:
```
sudo snap set wekan root-url='http://192.168.0.100'

sudo snap set wekan port='80'
```

12. Then at local network Wekan is at:
http://192.168.0.100