## How to download videos from YouTube or any other video website

- Embeds multistream audio and video
- Embeds subs, chat, etc, without saving them to external files
- Ignores unavailable videos
- Using https://github.com/yt-dlp/yt-dlp

## Install on macOS

1. Install vlc and yt-dlp:
```
brew install vlc yt-dlp
```
2. Edit .zshrc:
```
nano .zshrc
```
3. Add there this. (noglob option make possible that there is no no need to add escape backslash before `?` in YouTube URL)
```
alias yd="noglob /opt/homebrew/bin/yt-dlp -f 'bv+ba/b' --sub-langs all,-live_chat --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --embed-subs"
```
4. Save and Exith with Ctrl-o Enter Ctrl-x

5. In new terminal download YouTube video or channel, and then play video:
```
yd https://youtube.com/....

vlc "filename.webm"
```

## Install on New Debian or Ubuntu based Linux

```
sudo apt-get -y install vlc yt-dlp
```
Add to .bashrc:
```
alias yd="~/.local/bin/yt-dlp -f 'bv+ba/b' --sub-langs all,-live_chat --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --embed-subs"
```

## Install on old Debian or Ubuntu based Linux

```
sudo apt-get -y install vlc python3-pip ffmpeg

pip3 install pip --upgrade --user

pip3 install yt-dlp
```
Upgrading:
```
pip3 install yt-dlp --upgrade --user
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

## Download video from webpage that requires login

1) Install Firefox or WaterFox https://www.waterfox.net . WaterFox is more private, and has worked better on Ubuntu when saving full webpages to some directories.

2) Install AddOn https://addons.mozilla.org/en-US/firefox/addon/video-downloadhelper/ . (I also use UBlock Origin to block ads)

3) At toolbar 3-colored ball icon of Video DownloadHelper AddOn, click ⚙️ icon / Companion App. Install Companion App and reboot. Companion app will help to save videos to ~/dwhelper

4) Login to website, and click to play video.

5) At toolbar 3-colored ball icon of Video DownloadHelper AddOn, click down arrow button on largest resolution download. It will start downloading video to directory ~/dwhelper

## Downloading smallest video resolution file

```
#!/usr/bin/env bash

function border () {
    local str="$*"      # Put all arguments into single string
    local len=${#str}
    local i
    for ((i = 0; i < len + 4; ++i)); do
        printf '-'
    done
    printf '\n| %s |\n' "$str"
    for ((i = 0; i < len + 4; ++i)); do
        printf '-'
    done
    echo
}

clear
border "Internet Video Console"
echo
read -p "Search For: " searchphrase

yd --ytdl-pref="[height <=? 480]" --sort-by="upload_date" "${searchphrase}"
```
