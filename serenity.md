# Serenity OS

https://serenityos.org

## Building

Do to step building toolchain, but not step to start SerenityOS yet that is after installing below software:

https://github.com/SerenityOS/serenity/blob/master/Documentation/BuildInstructions.md

```
Meta/serenity.sh rebuild-toolchain
```

## Installing Ports outside of SerenityOS, at host OS

https://github.com/SerenityOS/serenity/blob/master/Ports/README.md

https://github.com/SerenityOS/serenity/blob/master/Ports/AvailablePorts.md

```
sudo apt -y install gettext
cd ~/repos/serenity/Ports/bash
./package.sh
cd ~/repos/serenity/Ports/git
./package.sh
cd ~/repos/serenity/Ports/sqlite
./package.sh
```

Optional, maybe to be used in future:
- curl: downloading/uploading files, posting to forms
- file: detecting file type
- gettext: translations
- jq: using JSON files
- sed: search replace text
- less: paginating page
- md4c: markdown for C
- nano: text editor in terminal

Other optional:
- dialog: selection dialogs at shell
- gcc: compiling C code
- gdb: debugging C code
- ninja: building C code
- p7zip: 7z archives
- gzip: unarchive
- readline: is this needed?
- rsync
- neofetch: show hardware, software and OS info.

```
cd ~/repos/serenity/Ports/curl
./package.sh
cd ~/repos/serenity/Ports/file
./package.sh
cd ~/repos/serenity/Ports/gettext
./package.sh
cd ~/repos/serenity/Ports/jq
./package.sh
cd ~/repos/serenity/Ports/sed
./package.sh
cd ~/repos/serenity/Ports/less
./package.sh
cd ~/repos/serenity/Ports/md4c
./package.sh
cd ~/repos/serenity/Ports/nano
./package.sh
cd ~/repos/serenity/Ports/dialog
./package.sh
cd ~/repos/serenity/Ports/gcc
./package.sh
cd ~/repos/serenity/Ports/gdb
./package.sh
cd ~/repos/serenity/Ports/ninja
./package.sh
cd ~/repos/serenity/Ports/p7zip
./package.sh
cd ~/repos/serenity/Ports/gzip
./package.sh
cd ~/repos/serenity/Ports/readline
./package.sh
cd ~/repos/serenity/Ports/rsync
./package.sh
cd ~/repos/serenity/Ports/neofetch
./package.sh
```

dosbox:
```
sudo apt -y install python3-docutils meson
cd ~/repos/serenity/Ports/dosbox-staging
./package.sh
```
Start SerenityOS:
```
Meta/serenity.sh run
```

## Installing WeKan for Bash inside SerenityOS

Requires above Git, Bash and SQLite.
```
git clone https://github.com/wekan/wedos

cd wedos

./w.sh
```

## Ladybird

https://github.com/SerenityOS/serenity/blob/master/Documentation/BuildInstructionsLadybird.md

At 2023-05-10 Ladybird crashes on 10 MB of Javascript of Meteor WeKan https://wekan.github.io ,
so it's only possible to use Multiverse WeKan https://github.com/wekan/php with Ladybird, or WeKan for Bash https://github.com/wekan/wedos at SerenityOS terminal.

At 2023-05-10 Ladybird does not yet have HTML Form option dropdown, so used option boxes instead in Multiverse WeKan
https://github.com/wekan/php/blob/main/page/sign-in1.php#L58 .

## TODO

- Currently Win95, IE3 still has some extra characters, so that should be fixed sometime. Trying to make Multiverse WeKan login page look similar like Meteor WeKan (in middle bottom) in all additional webbrowsers (like NetSurf, Ladybird, etc) to be compatible with RISC OS NetSurf, Redox OS NetSurf, AmigaOS AWeb and IBrowse, FreeDOS Dillo, Lynx/Links/ELinks/w3m, etc.

- Currently on Redox OS NetSurf uploading file is not implemeted by Redox OS or NetSurf. Try newer versions of Redox OS sometime.

- Add more features to Multiverse WeKan, and WeKan for DOS and Bash.

<img src="https://wekan.github.io/amigaos4/manybrowser-wekan-multiverse.png" width="100%" alt="Wekan logo" />