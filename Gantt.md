# How to use

[Source](https://github.com/wekan/wekan/issues/2870#issuecomment-721690105)

At cards, both Start and End dates should be set (not Due date) for the tasks to be displayed.

# Funding for more features?

You can fund development of more features of Gantt at https://wekan.team/commercial-support, like for example:
- more of day/week/month/year views
- drag etc

# Issue

https://github.com/wekan/wekan/issues/2870

# Install

Wekan GPLv2 Gantt version:
- https://github.com/wekan/wekan-gantt-gpl
- https://snapcraft.io/wekan-gantt-gpl
- https://hub.docker.com/repository/docker/wekanteam/wekan-gantt-gpl
- https://quay.io/wekan/wekan-gantt-gpl

## How to install Snap

[Like Snap install](https://github.com/wekan/wekan-snap/wiki/Install) but with commands like:
```
sudo snap install wekan-gantt-gpl

sudo snap set wekan-gantt-gpl root-url='http://localhost'

sudo snap set wekan-gantt-gpl port='80'
```
Stopping all:
```
sudo snap stop wekan-gantt-gpl
```
Stopping only some part:
```
sudo snap stop wekan-gantt-gpl.caddy

sudo snap stop wekan-gantt-gpl.mongodb

sudo snap stop wekan-gantt-gpl.wekan
```

## Changing from Wekan to Wekan Gantt GPL

1) Install newest MongoDB to have also mongorestore available

2) Backup database and settings:
```
sudo snap stop wekan.wekan

mongodump --port 27019

snap get wekan > snap-set.sh

sudo snap remove wekan

sudo snap install wekan-gantt-gpl

sudo snap stop wekan-gantt-gpl.wekan

nano snap-set.sh
```
Then edit that textfile so all commands will be similar to this:
```
sudo snap set wekan-gantt-gpl root-url='https://example.com'
```
And run settings:
```
chmod +x snap-set.sh

./snap-set.sh

sudo snap start wekan-gantt-gpl.wekan
```
## Changing from Wekan Gantt GPL to Wekan

1) Install newest MongoDB to have also mongorestore available

2) Backup database and settings:
```
sudo snap stop wekan-gantt-gpl.wekan

mongodump --port 27019

snap get wekan-gantt-gpl > snap-set.sh

sudo snap remove wekan-gantt-gpl

sudo snap install wekan

sudo snap stop wekan.wekan

nano snap-set.sh
```
Then edit that textfile so all commands will be similar to this:
```
sudo snap set wekan root-url='https://example.com'
```
And run settings:
```
chmod +x snap-set.sh

./snap-set.sh

sudo snap start wekan.wekan
```

# Univention
- For Univention, as a new WeKan version, xet7 sent WeKan Gantt GPL v5.71 version for testing. If their tests will be OK, then in near future it will become available Univention. So normal WeKan version will be changed to WeKan Gantt GPL version when upgrading to v5.71 . [Source](https://github.com/wekan/wekan/issues/2870#issuecomment-954598565).

## Email on Univention

[Source](https://github.com/wekan/univention/issues/6#issuecomment-607986717)

### 1) Wekan product page, scroll down

![ucs-mail-1](https://user-images.githubusercontent.com/15545/78279227-e682f700-751f-11ea-83fc-d22bc71b77fb.png)

### 2) Click APP SETTINGS

![ucs-mail-2](https://user-images.githubusercontent.com/15545/78279301-fdc1e480-751f-11ea-9d7b-1632c71cd79a.png)

### 3) Mail Settings

https://github.com/wekan/wekan/wiki/Troubleshooting-Mail

![ucs-mail-3](https://user-images.githubusercontent.com/15545/78279359-129e7800-7520-11ea-9e22-a911826285ba.png)

### 4) This below is usually not required

( Login to Wekan as admin LDAP group user. Click right top your Username / Admin Panel / Settings / Email ).
