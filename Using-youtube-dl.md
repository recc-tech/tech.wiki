# Using youtube-dl

## Introduction
This article covers how to use youtube-dl to download online videos.

[[youtube-dl on chocolately|https://community.chocolatey.org/packages/youtube-dl]]

[[youtube-dl on github|https://github.com/ytdl-org/youtube-dl]]

youtube-dl is a small command-line program to download videos from YouTube.com and a few more sites. It is written in Python and it's not platform specific. It should work in your Unix box, in Windows or in Mac OS X. It is released to the public domain, which means you can modify it, redistribute it or use it however you like.

See the github project page for youtube-dl to see all of the available arguments. 

## Basic Procedure

1. Launch Windows Power Shell as administrator
2. Copy the following command and paste it into the Power Shell session: `youtube-dl -f 'bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best' -o 'D:\Users\Tech\Documents\youtube-dl\%(title)s.%(ext)s' %URL%`
3. Replace "%URL%" with a URL which directly corresponds to a video hosted online

## Limit output to 1080p 
'youtube-dl -f 'bestvideo[height<=1080]+bestaudio/best[height<=1080]'-o 'D:\Users\Tech\Documents\youtube-dl\%(title)s.%(ext)s' %URL%'