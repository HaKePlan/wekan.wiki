## How to download videos from YouTube or any other video website

- Embeds multistream audio and video
- Embeds subs, chat, etc, without saving them to external files
- Ignores unavailable videos
- Using https://github.com/yt-dlp/yt-dlp

## Install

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
