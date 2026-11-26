[AdBlock](AdBlock)

## YouTube Ad Punisher – Bypass anti-adblock

- https://github.com/antonpictures/youtube-punisher
- https://news.ycombinator.com/item?id=50657530

## YouTube's new anti-adblock measures

- https://iter.ca/post/yt-adblock/
- https://news.ycombinator.com/item?id=44329712

## Leaking YouTube creators' private videos

- https://javoriuski.com/post/youtube
- https://news.ycombinator.com/item?id=48786781

## Tell HN: YouTube RSS feeds no longer work

- https://news.ycombinator.com/item?id=47872660

## YouTube showing 90 second non-skippable ads

- https://www.youtube.com/watch?v=pbqM8c9vTyE

## YouTube locked my accounts and I can't cancel my subscription

- https://pocketables.com/2026/04/ai-music-corporate-control-and-the-creator-who-cant-even-leave.html
- https://news.ycombinator.com/item?id=47713839

## YouTube deliberately sought 'viewer addiction,' killed safety tools: court docs

- https://nypost.com/2026/03/30/business/youtube-staffers-deliberately-aimed-for-viewer-addiction-killed-safety-tools-for-kids-court-docs/
- https://news.ycombinator.com/item?id=47588520

## Tell HN: Chrome says "suspicious download" when trying to download yt-dlp

- https://news.ycombinator.com/item?id=47588658

## YouTube dubbing

- https://www.youtube.com/watch?v=wi8KLx3irxM
- https://github.com/liuzhao1225/YouDub-webui

## YouTube blocks background video playback on Brave and other browsers

- https://piunikaweb.com/2026/01/28/youtube-background-play-samsung-internet-brave/
- https://news.ycombinator.com/item?id=46834441

## 2025-12-06 YouTube caught making AI-edits to videos and adding misleading AI summaries

- https://www.ynetnews.com/tech-and-digital/article/bj1qbwcklg
- https://archive.is/SLlU0
- https://news.ycombinator.com/item?id=46169554
- https://archive.is/dVjde

## 2025-10-29 YouTube is taking down videos on performing nonstandard Windows 11 installs

- https://old.reddit.com/r/DataHoarder/comments/1oiz0v0/youtube_is_taking_down_videos_on_performing/
- https://archive.is/A3hCd
- https://news.ycombinator.com/item?id=45744503
- https://archive.is/BuGEX

## 2025-09-19 YouTube Downloader GUI

- https://stacher.io
- https://windowsread.me/p/best-youtube-downloaders
- https://archive.is/dEtHR
- https://lunduke.locals.com/post/7296243/https-windowsread-me-p-best-youtube-downloaders-another-reason-to-not-take-money-from-big-tech

## 2025-09-17 YouTube addresses lower view counts which seem to be caused by ad blockers

- https://9to5google.com/2025/09/16/youtube-lower-view-counts-ad-blockers/
- https://archive.is/Zg60u
- https://news.ycombinator.com/item?id=45276262
- https://archive.is/VOlmK

## 2025-09-04 YouTube Is Pausing Premium Family Plans If You Not Watching from Same Address

- https://www.cnet.com/tech/services-and-software/youtube-is-pausing-premium-family-plans-if-you-arent-watching-from-the-same-address/
- https://archive.is/d5Cra
- https://news.ycombinator.com/item?id=45119458

## 2025-08-26 Firefox AddOn "Video DownloadHelper" now requires a license

to remove QR code from videos downloaded with "Video DownloadHelper".
This is for funding development of this Firefox AddOn.

But payment of 20.50 euro for lifetime license at page
https://www.downloadhelper.net/convert
with Stripe failed after clicking Pay button. Yes, I tried.

GitHub page at https://github.com/aclap-dev/video-downloadhelper

## 2025-08-24 YouTube used AI to edit videos without telling users

- https://www.bbc.com/future/article/20250822-youtube-is-using-ai-to-edit-videos-without-permission
- https://archive.is/mz5UA
- https://news.ycombinator.com/item?id=45003073

## 2025-08-12 YouTube Now BANNING VPNs to Protect Kids

- https://www.youtube.com/watch?v=AHCsxdYLkzY
- [Backdoor](Backdoor)

## Yurei – Open source social media researcher powered by Exa AI API and YouTube v3

- https://github.com/KasPeR0990/yurei-app
- https://news.ycombinator.com/item?id=44458986

## Unhinged Rant About YouTube Getting Worse

- https://www.youtube.com/watch?v=cmmf2x2muyA

## YouTube DRM added on ALL videos with TV (TVHTML5) clients

- https://github.com/yt-dlp/yt-dlp/issues/12563
- https://news.ycombinator.com/item?id=43321145

## How to download videos from YouTube or any other video website

- Embeds multistream audio and video
- Embeds subs, chat, etc, without saving them to external files
- Ignores unavailable videos
- Using https://github.com/yt-dlp/yt-dlp

## macOS

1. Install vlc, ffmpeg, deno and yt-dlp with Homebrew. Homebrew's yt-dlp runs on
the newest Python (python@3.14, installed automatically as a dependency), and it
lives in `/opt/homebrew/bin`, which is already on PATH, so no PATH edit is needed.
Deno is needed to solve YouTube download challenges.
```
brew install vlc ffmpeg deno yt-dlp
```
2. Add to .zshrc these aliases. They are the same download command used on Ubuntu
below (oldest to newest with `--playlist-reverse`, resumable download archive,
abort on error).

noglob option makes it possible that there is no need to add escape backslash before `?` in YouTube URL.
```
# Without cookies. This can download channel /videos from oldest to newest.
alias yd="noglob yt-dlp -f 'bv+ba/b' -c --abort-on-error --keep-fragments --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --remote-components ejs:github --download-archive downloaded.txt --playlist-reverse"
# With cookies from Chrome. Keep Chrome YouTube page open, so cookies can be read.
alias yd2="noglob yt-dlp -f 'bv+ba/b' -c --abort-on-error --keep-fragments --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --remote-components ejs:github --cookies-from-browser chrome --download-archive downloaded.txt --playlist-reverse"
```
3. Reload .zshrc.
```
source ~/.zshrc
```
Upgrading:
```
yt-dlp --rm-cache-dir

brew upgrade yt-dlp deno
```
4. You can download YouTube video or channel, and then play video:
```
yd https://youtube.com/....

vlc "filename.webm"
```

## Debian or Ubuntu based Linux

Deno is needed to solve YouTube download challenges.
```
sudo apt-get -y install vlc ffmpeg python3-pip

curl -fsSL https://deno.land/install.sh | sh

pip3 install pip --upgrade --user

pip3 install yt-dlp[curl-cffi] --user --break-system-packages
```
Upgrading:
```
yt-dlp --rm-cache-dir

deno upgrade

pip3 install yt-dlp[curl-cffi] --upgrade --user --break-system-packages
```

Add to .bashrc. This can download channel /videos from oldest to newest.
```
# Without cookies
alias yd="yt-dlp -f 'bv+ba/b' -c --abort-on-error --keep-fragments --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --remote-components ejs:github --download-archive downloaded.txt --playlist-reverse"
# With cookies from Firefox. Keep Firefox YouTube page open, so cookies can be read.
alias yd2="yt-dlp -f 'bv+ba/b' -c --abort-on-error --keep-fragments --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --remote-components ejs:github --cookies-from-browser firefox --download-archive downloaded.txt --playlist-reverse"
```
May not work for many languages at once: Subtitle options at .bashrc or .zshrc:
```
alias yd2="~/.local/bin/yt-dlp -f 'bv+ba/b' --sub-langs all,-live_chat --compat-options no-youtube-unavailable-videos --audio-multistreams --video-multistreams --no-clean-infojson --embed-subs --remote-components ejs:github"
```
English subtitles download:
```
alias yten='yt-dlp --write-subs --write-auto-subs --sub-langs "en" --skip-download --sub-format "srt" --remote-components ejs:github --cookies-from-browser chrome'
```
Finnish subtitles download:
```
alias yten='yt-dlp --write-subs --write-auto-subs --sub-langs "fi" --skip-download --sub-format "srt" --remote-components ejs:github --cookies-from-browser chrome'
```
Copying files with rsync to external slow harddrive, limiting speed so it does not slow down to kb/sec:
```
alias rlimit='rsync -aur --progress --bwlimit=10M'
```
If you need to keep separate subtitle files, prevent deleting them by adding option `-k` to end of above command. Having subtitle file is useful when translating subtitle textfiles, and loading subtitle file to Windows Media Player, because Windows Media player can repeat song with subtitles. VLC loses subtitle selection when repeating song.

## WSL

Like above for Debian or Ubuntu, and additionally:

https://github.com/howinfo/howinfo/wiki/WSL#fix-for-bashrc-not-executing-on-startup-in-ubuntu-on-windows-subsystem-for-linux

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

Related:

- https://github.com/howinfo/howinfo/wiki/Firefox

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

## Media Downloader

- https://github.com/mhogomchungu/media-downloader

2026-10-27 From someone:

I use a fancy front end for yt-dlp called the super-obscure Media Downloader. Works 99.9% of the time.
Occasionally you need to close the associated YT tab first, or YT will whine about too many connections.

And I’ve encountered that fake buffering problem, and had deduced it was serving invisible ads.
(Right now it happens on Brave, but not on Chrome or Supermium. Same account.)

I’ve also discovered a workaround:

If you just let them sit there fake-buffering https://iter.ca/post/yt-adblock/  .
They can take as long as 10-15 minutes to arrive at the video.
But if you open another video and start that running, it won’t do the fake buffering thing, it’ll just play normally.
And within a few seconds the first video will also start playing.
Then you can pause one or the other and have your merry way with the first.

Occurs to me this is likely a variant of the same nonsense:

For a while if you left a tab open after a video finishes, after an hour or so it would start playing ads continuously,
all by itself. That went away, but then if you forgot to close a livestream’s tab, after a few hours it may start
replaying the stream at random, with the sound cranked way up. Then that went away and the fake buffering started.

Other oddnesses: adblocking YT (UBlock) in Supermium works on the XP64 box, but not in Supermium on the Win11 box.
Same account, same browser and blocker version.

I started blocking ads there when I got served a 30-minute unskippable scammercial before I could watch five minutes of fluff.

