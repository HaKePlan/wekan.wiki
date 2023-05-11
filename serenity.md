# Serenity OS

https://serenityos.org

## Building

https://github.com/SerenityOS/serenity/blob/master/Documentation/BuildInstructions.md

## Installing Ports outside of SerenityOS, at host OS

https://github.com/SerenityOS/serenity/blob/master/Ports/README.md

```
sudo apt -y install gettext

cd ~/repos/serenity/Ports/bash

./package.sh

cd ~/repos/serenity/Ports/git

./package.sh

cd ~/repos/serenity/Ports/sqlite

./package.sh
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

At 2023-05-11 Ladybird does not yet have HTML Form downdown, so used option boxes instead in Multiverse WeKan:

<img src="https://wekan.github.io/amigaos4/manybrowser-wekan-multiverse.png" width="100%" alt="Wekan logo" />



