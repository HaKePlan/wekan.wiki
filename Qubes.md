## Settings

To run Qubes OS 4 at ZBook i7 that has 32 GB RAM:

https://wekan.github.io/qubes/

https://www.qubes-os.org

## Fedora 38 templates available

https://www.qubes-os.org/news/2023/05/26/fedora-38-templates-available/

## Fedora upgrade

```
sudo dnf upgrade
``` 

## Install software to Fedora

Fedora has newest versions of many software.

Below, first line is about langua
```
sudo dnf install libreoffice-langpack-fi libreoffice-help-fi libreoffice-voikko \
libreoffice libreoffice-postgresql libreoffice-pdfimport libreoffice-writer2latex \
libreoffice-writer2xhtml libreoffice-filters \
lazarus zip unzip p7zip gimp inkscape keepassxc haxe zig \
gambas3 godot golang virt-manager qemu remmina
```
Above, packages `make automake gcc gcc-c++ kernel-devel` are like build-essential at Debian.
