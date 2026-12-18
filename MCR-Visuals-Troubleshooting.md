This page lists some problems that have been encountered at the MCR visuals station along with possible solutions.

## Table of Contents

- [The PTZ cameras aren't working](#the-ptz-cameras-arent-working)
- [The video from the PTZ cameras is laggy](#the-video-from-the-ptz-cameras-is-laggy)
- [Cam 4 isn't working](#cam-4-isnt-working)
- [There's no sound coming from the sound station](#theres-no-sound-coming-from-the-sound-station)
- [A Windows update failed](#a-windows-update-failed)
- [The external output isn't showing up on the monitors](#the-external-output-isnt-showing-up-on-the-monitors)
- [A custom script failed to start](#a-custom-script-failed-to-start)
- [The Vimeo video is stuck on "Upload pending"](#the-vimeo-video-is-stuck-on-upload-pending)
- [Failed to connect to vMix](#failed-to-connect-to-vmix)
- [Camera 4 is all black in vMix](#camera-4-is-all-black-in-vmix)

## The PTZ cameras aren't working

If the cameras are still sending video, the problem may be with the NDI controller. Try turning it off and back on.

Otherwise, a web interface is available for each camera. This can be reached by right-clicking the camera source in vMix and clicking "Configure Source." As of 2023/02/19, the address for each camera is:
- Cam 1 (centre): http://192.168.0.100
- Cam 2 (right): http://192.168.0.102
- Cam 3 (left): http://192.168.0.101

First try restarting the video feed by clicking "RESTART VIDEO." If this does not work, try rebooting the entire camera by clicking "REBOOT DEVICE."

If even the web interface is unavailable, try restarting the cameras. This can be done by unplugging the corresponding Ethernet cable in the MCR network cabinet. (The cameras receive power over Ethernet).

> [!WARNING]
> The Ethernet cable labeled "CAMGAUCHE" actually corresponds to cam-left (cam 3) in vMix. Likewise, the cable labeled "CAMDROITE" corresponds to cam-right (cam 2) in vMix.

#### Other Tools

The NDI Studio Monitor desktop app lists available NDI sources. Use this to check whether the camera is visible on the network.

The NDI Analysis program can also be used to debug camera issues. In NDI Analysis, run the command `NDIAnalysis.exe /find` to get the name for each source and then run `NDIAnalysis.exe /source:"SOURCE"` (e.g., `NDIAnalysis.exe /source:"CAM-LEFT (CAM)"`) to get diagnostic information.

## The video from the PTZ cameras is laggy

If there is enough time before the gathering starts, consider restarting the network switch. Ask Josiah about this.

If there is not enough time or the gathering is already underway, try putting some less frequently-used sources (e.g., the center camera) on low-bandwidth mode. Occasionally this reduces the lag on the other sources.

## Cam 4 isn't working

- Try unplugging the black "BirdDog" box and plugging it back in
    - IMPORTANT: unplug *everything* at once, do not unplug and plug back one at a time

## There's no sound coming from the sound station

- Check that the sound station is sending sound (look at the "Matrix 1" and "Matrix 2" channels). If not, you need to fix this at the sound station: turn up the sliders for Matrix 1/2, make sure Matrix 1/2 are unmuted, unmute the DCAs, etc.
- Reset the "Audio IN 1-2" input.
- Unplug the sound USB cable and plug it back in.

## A Windows update failed

Run the update troubleshooter. As of 2023-07-29 we've never had the troubleshooter find a reason for the error, but somehow just running the troubleshooter has always fixed the issue.

Note that there's an update from January 2024 which is still failing (KB5034441).
Don't worry about that one - it happens every week.

## The external output isn't showing up on the monitors

Try deactivating the external output in vMix and then reactivating it. If this doesn't work, try restarting vMix. If that doesn't work, try restarting the computer.

## A custom script failed to start

If a window appeared for the script but it says the script failed, then try closing that window and starting the script again.

If nothing happened at all when you double-clicked, go to the folder with the scripts (it should be at `D:\Users\Tech\Documents\tech\scripts\`). There should be a file called `error.log` containing details about why the script failed to start.

## The Vimeo video is stuck on "Upload pending"

The BoxCast recording might have been corrupted.

Check that our local recording can be played in VLC Media Player.
If so, try uploading that video to Vimeo instead.

This issue occurred on 2024-06-16.
That time, it was resolved by cutting out the first few minutes of the recording on BoxCast, up to the end of the intro video.
According to BoxCast support, the issue may have been due to the intro video having a different aspect ratio than the rest of the stream.

## Failed to connect to vMix

If the script says "Failed to connect to vMix", it may be because the URL of vMix's web controller changed.
To find the latest URL:
1. Go to the "Web Controller" section in vMix's settings.
2. There should be a "Web Site Address" and it should look something like `http://192.168.0.107:8088`, possibly with a few numbers changed.
3. Add `/api` to the end of the URL (e.g., `http://192.168.0.107:8088/api`).
4. Open `D:\Users\Tech\Documents\tech\scripts\config\config.toml`.
5. Locate the `base_url` key inside the `[vmix]` section of the file.
6. Replace the value of `base_url` with the new URL (e.g., `base_url = "http://192.168.0.107:8088/api"`).
7. To make the script read the updated configuration, press the "Reload Config" button at the top right-hand corner of the script window (or, if that doesn't work, restart the script).
8. Retry the task that failed.
9. Ask Louis or Josiah to commit the change and push it to GitHub so that it will still apply in future weeks.

## Camera 4 is all black in vMix

If input 4 ("NDI BIRDDOG-B2354 (HDMI)") is black:
1. Check that cam 4 (the big camera at the FOH booth) is indeed on.
2. Try unplugging the BirdDog tally light box. IMPORTANT: you must unplug all cables at once, wait a few seconds, and then plug everything back in. Unplugging and then plugging back in for one cable at a time will not work.
