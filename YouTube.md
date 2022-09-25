## How to download videos from YouTube or any other video website

- Embeds multistream audio and video
- Embeds subs, chat, etc, without saving them to external files
- Ignores unavailable videos
- Using https://github.com/yt-dlp/yt-dlp

## Install on Debian or Ubuntu based Linux

```
sudo apt install python3-pip ffmpeg

pip3 install pip --upgrade

pip3 install yt-dlp
```
Upgrading:
```
pip3 install yt-dlp --upgrade
```

Add to .bashrc:
```
alias yd="~/.local/bin/yt-dlp -f 'bv+ba/b' --sub-langs all,-live_chat --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --embed-subs"
```
## Install on Mac

```
brew install python3 ffmpeg
```
Create yd.sh
```
cd Movies
nano yd.sh
```
There add text:
```
~/.local/bin/yt-dlp -f 'bv+ba/b' --sub-langs all,-live_chat --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --embed-subs $1
```
Save and Exit: Ctrl-o Enter Ctrl-x Enter

Change script to be executeable:
```
chmod +x yd.sh
```
Then download video:
```
./yd.sh https://youtube.com/...
```

## Download one or more videos from YouTube

- All from channel
- All from some favorite list
- One video
- Etc, any YouTube or other video URL

Here, all from one channel:
```
yd https://www.youtube.com/c/Somechannel/videos
```

## Firefox: Other ways to download

Video downloadhelper:

- https://addons.mozilla.org/en-US/firefox/addon/video-downloadhelper/

Download many files from website:

- https://addons.mozilla.org/en-US/firefox/addon/downthemall/

## WaterFox

Pro privacy webbrowser. Supports both Firefox and Chrome browser extensions.

https://www.waterfox.net

- Firefox extensions: https://addons.mozilla.org/en-US/firefox/addon/
- Chrome extensions; https://chrome.google.com/webstore/category/extensions

## Downloading website: httrack

Note: Some websites block all traffic from your computer if you try to download all webpages. So if it's important website, ssh to some remote server and try from there is downloading possible. That way your own computer will not get blocked completely. Some blocking stops after some delay, some other blocking could be permanent, depending on website.

Windows GUI download at:

https://www.httrack.com

Linux version:
```
sudo apt-get install httrack

httrack https://example.com
```

## Downloading website or file: wget

One file:
```
wget https://example.com/linux.iso
```
Continuing interrupted download of one file:
```
wget -c https://example.com/linux.iso
```
Whole website:
```
wget -r https://example.com
```
Continuing interrupted download of whole website:
```
wget -r -c https://example.com
```

## Websites etc archive, Wayback machine

https://archive.org

## Blocking ads on YouTube

Webbrowser extension: uBlock Origin.

Or some other extension.

Maybe MiniTube, or some other YouTube specific player app.

https://yewtu.be is an Invidious instance that lets you watch without ads.

Newpipe is an Android app that lets you watch without ads.

## Download video from webpage that requires login

1) Install Firefox or WaterFox https://www.waterfox.net . WaterFox is more private, and has worked better on Ubuntu when saving full webpages to some directories.

2) Install AddOn https://addons.mozilla.org/en-US/firefox/addon/video-downloadhelper/ . (I also use UBlock Origin to block ads)

3) At toolbar 3-colored ball icon of Video DownloadHelper AddOn, click ⚙️ icon / Companion App. Install Companion App and reboot. Companion app will help to save videos to ~/dwhelper

4) Login to website, and click to play video.

5) At toolbar 3-colored ball icon of Video DownloadHelper AddOn, click down arrow button on largest resolution download. It will start downloading video to directory ~/dwhelper



