
## WeKan Snap amd64 on WSL2

1. At https://ubuntu.com/blog/ubuntu-wsl-enable-systemd read `How to enable systemd in Ubuntu WSL` to install WSL2 and SystemD.

2. `sudo snap install wekan --channel=latest/candidate`

3. Your Windows computer IP address, change there: `sudo snap set wekan root-url='http://192.168.0.200'`

4. Your Windows compoter webserver port: `sudo snap set wekan port='80'`

5. Use Chromium Edge (or Chromium/Firefox/Safari based browsers) to browse http://192.168.0.200 (your computer IP address there)

6. For mobile devices, make PWA icon like https://github.com/wekan/wekan/wiki/PWA

7. Optional: For SSL/TLS, look at Caddy/Apache/Nginx configs at https://github.com/wekan/wekan/wiki right menu, and https://github.com/wekan/wekan/wiki/Settings

## Related

- https://github.com/wekan/wekan/wiki/Offline
- https://ubuntu.com/blog/ubuntu-wsl-enable-systemd
- https://github.com/wekan/wekan-snap/wiki/Install
- https://github.com/wekan/wekan/wiki/Windows