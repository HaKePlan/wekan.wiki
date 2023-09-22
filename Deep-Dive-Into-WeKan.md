## Screenshot of Meteor WeKan

<img src="https://wekan.github.io/wekan-dark-mode.png" width="100%" alt="Meteor WeKan screenshot" />

## Description of Meteor WeKan

- WeKan Open Source kanban with MIT license.
- Translated to 70+ languages https://explore.transifex.com/wekan/wekan/
- Used in most countries of the world https://snapcraft.io/wekan
- Biggest user have about 30k users, using many pods at Kubernetes
- Commercial Support at https://wekan.team/commercial-support/

## How much effort to create Meteor WeKan, in COCOMO model

- WeKan 134k lines of code: 34 years of effort, 316 contributors https://openhub.net/p/wekan
- Meteor.js, 224k lines of code: 59 years of effort, 819 contributors https://openhub.net/p/meteor-js
- Since December 2016, WeKan maintainer https://github.com/xet7 :
  - has added and removed about 4M lines of code https://github.com/wekan/wekan/graphs/contributors
  - https://openhub.net/accounts/xet7

## Meteor WeKan Browser support

- Javascript enabled Desktop and Mobile Safari/Chromium/Firefox based browsers
- Apps at Play Store, Windows Microsoft Store, Ubuntu Touch OpenStore
- https://github.com/wekan/wekan/wiki/Browser-compatibility-matrix
- Alternatively, for self-hosted WeKan, create PWA icon https://github.com/wekan/wekan/wiki/PWA

## Meteor WeKan Server

- Meteor.js 2.x, Node.js 14.x, MongoDB 6.x
- CPU: amd64, arm64, s390x, Source Bundle at https://github.com/wekan/wekan/wiki/Raspberry-Pi
- Windows On-Premise: https://github.com/wekan/wekan/wiki/Offline
- Mac: Docker, or at https://github.com/wekan/wekan/wiki/Mac
- Newest at platforms: Source Bundle, Snap Candidate, Docker, Kubernetes https://wekan.github.io
- Platforms that will be updated to be up-to-date: Snap Stable, Sandstorm, UCS https://wekan.github.io

## Meteor WeKan Features

- [WeKan Design Principles](https://github.com/wekan/wekan/wiki/Design-Principles)
- Realtime UI. When someone makes change, like drag card or add text, everyone will see changes immediately. This is because Meteor listens to MongoDB change stream, and updates UI. For some rare cases, there needs to be reload of page, those need to be fixed.
- Whitelabel: Change product name and product image at login screen and board left top corner. Not changing favicon, because there are 100+ favicons for different devices.
- Drag Drop at Desktop and Mobile:
  - Board Icons, Swimlanes, Lists, Cards, Checklists, Checklist Items
  - Drag handles, per screen https://github.com/wekan/wekan/wiki/Drag-Drop
- Some features similar to Trello and Jira. Some features not in Trello and Jira.
- IFTTT Rules like Trello Butler https://github.com/wekan/wekan/wiki/IFTTT , translated to all supported languages. Trello Butler is only In English.
- Many Assignees like in Jira.
- Change background image and Card Cover. Change Theme. Change color of Boards, Swimlane, List, Card, Label.
- Markdown at: Board name and description, Swimlane, List, Card title and description, Checklist and Checklist Item, Subtask title,  https://github.com/wekan/wekan/wiki/Wekan-Markdown
- Emoji https://github.com/wekan/wekan/wiki/Emoji
- MathML
- Preview card attachment image and PDF
- Show Start at End Dates of card at Calendar of Swimlanes/Lists/Calendar dropdown menu
- Custom Fields https://github.com/wekan/wekan/wiki/Custom-Fields
- Subtasks https://github.com/wekan/wekan/wiki/Subtasks
- Planning Poker / Scrum Poker at Card https://github.com/wekan/wekan/wiki/Planning-Poker . No other card games yet ;)
- For board actions, like move card etc, Per Board and Global Outgoing and 2-way webhooks to Chat (RocketChat, Slack, Discord etc), NodeRED, or PHP webhook receiver like https://github.com/wekan/webhook 
- At top right username menu:
  - Search All Boards, with search options
  - Public Boards. Board can be set private or public. At Admin Panel is option to disable public boards, so all boards are private.
  - Change Language
  - My Cards and Due Cards: Show cards where you are member or assignee, from all boards
- At top of current board:
  - Filter cards, by user etc
  - Multi-Selection, checkmark and drag many cards at once
  - Sort current board
- Python and PHP based additional features https://github.com/wekan/wekan/wiki/Python
- Admin Panel:
  - Organizations/Teams/People. Impersonate User, logged to database when someone uses that feature.
  - Customize Translations https://github.com/wekan/wekan/wiki/Customize-Translations

## Video

- Creator of WeKan, mquandalle (Maxime Quandalle) https://www.youtube.com/watch?v=N3iMLwCNOro
- https://github.com/wekan/wekan/wiki/FAQ#what-was-wekan-fork--wefork
- Maintainer of WeKan since December 2016, xet7 (Lauri Ojansivu), about WeKan Multiverse at EU NGI Dapsi https://www.youtube.com/watch?v=BPPjiZHVeyM

## WeKan Multiverse Roadmap

From https://github.com/wekan/wekan/issues/4578#issuecomment-1407769397

- Support more databases, like SQLite and PostgreSQL, and support migrations between databases
- For browsers that have Javascript, use Javascript to add drag-drop etc Javascript features, and hide UI elements like buttons etc that are for non-Javascript
- Work without Websockets (maybe with long poll, or other way), for internal corporate networks where websockets are not allowed
- Work at browsers that do not support Javascript, or have Javascript is disabled for security reasons:
  - Netsurf https://www.netsurf-browser.org/downloads/ , Development Builds https://ci.netsurf-browser.org/builds/
    - RISC OS https://www.riscosopen.org/content/downloads , https://www.riscosdev.com/direct/
    - ReactOS https://reactos.org , https://github.com/howinfo/howinfo/wiki/ReactOS
    - Redox OS https://www.redox-os.org
    - Haiku, Linux, Windows, Amiga, Atari etc       
  - Amiga: AWeb, iBrowse
  - Dillo Webbrowser at FreeDOS https://github.com/wekan/wekan/issues/4578#issuecomment-1248525591
  - Netscape, IE, etc all browsers at all OS/CPU
  - FreeDOS: Dillo, Arachne
  - Text based browsers: Lynx, Links, w3m (sudo apt-get install w3m w3m-img)
- Programming language alternatives:
  - Optionally, use some transpiler:
    - Haxe https://haxe.org
    - Wax https://github.com/xet7/wax
    - Nim https://nim-lang.org
    - V https://vlang.io
  - Cross-platform C89 code for 30+ OS/CPU like at https://github.com/xet7/darkesthour
  - Embedded webserver, for example:
    - C https://github.com/wekan/hx/blob/main/prototypes/code/webserver/works/c/server.c
    - Sandstorm https://sandstorm.io , https://github.com/sandstorm-io/sandstorm
      - Rust https://github.com/dwrensha/sandstorm-rawapi-example-rust
      - C++ https://github.com/dwrensha/sandstorm-rawapi-example
- Benchmarks, for selecting programming language:
  - https://github.com/wekan/hx/tree/main/prototypes/code/webserver
  - https://www.techempower.com/benchmarks/
  - https://github.com/TechEmpower/FrameworkBenchmarks/tree/master/frameworks

## Screenshot of Multiverse WeKan at FreeDOS Dillo

![freedos-dillo](https://user-images.githubusercontent.com/15545/190492967-f2770d0e-86a1-4822-93e7-68c65b23d6c4.png)

## Screenshot of Multiverse WeKan at Netsurf

### Group and count by first character of board names

From https://github.com/wekan/wekan/issues/4578#issuecomment-1250143726

When there is a lot of boards, it is very useful to group by first character of board (and after that click charater to see list of boards for that character, to be added later). I could not figure out how to do it with MongoDB aggregate query. Here is how I did it with SQLite, for type board. SQLite returns results immediately. Note that emojis, UTF-8 shows also on Netsurf browser. TODO is to figure out, could I get these visible also in FreeDOS Dillo browser.
```
SELECT _id, substr(title,1,1), COUNT(*), type from boards
WHERE type=:type GROUP BY substr(title,1,1) ORDER BY substr(title,1,1) ASC;
```
Actually, somewhere I saved answer from ChatGPT or Bing AI search, what this SQL query using MongoDB Javascript syntax. So maybe I should ask again.

https://github.com/wekan/php/blob/main/page/allboardschar.php

![wekan-allboardschar](https://user-images.githubusercontent.com/15545/190877008-ec8a035b-10d4-432a-b3cb-581983b5e24e.png)


