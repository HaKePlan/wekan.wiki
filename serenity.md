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

At 2023-05-10 Ladybird crashes on 10 MB of Javascript of Meteor WeKan https://wekan.github.io ,
so it's only possible to use Multiverse WeKan https://github.com/wekan/php with Ladybird, or WeKan for Bash https://github.com/wekan/wedos at SerenityOS terminal.

At 2023-05-10 Ladybird does not yet have HTML Form option dropdown, so used option boxes instead in Multiverse WeKan
https://github.com/wekan/php/blob/main/page/sign-in1.php#L58

<img src="https://wekan.github.io/amigaos4/manybrowser-wekan-multiverse.png" width="100%" alt="Wekan logo" />



