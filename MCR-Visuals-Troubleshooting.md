This page lists some tools that are available for dealing with problems you may encounter at the MCR visuals station.

## The PTZ cameras aren't working

In general, you should try simply switching cameras in the NDI controller. If the controller says "NO," try running NDI Analysis. In NDI Analysis, run the command `NDIAnalysis.exe /find` to get the name for each source and then run `NDIAnalysis.exe /source:"SOURCE"` (e.g., `NDIAnalysis.exe /source:"CAM-LEFT (CAM)"`) to get diagnostic information.

#### If the video is still working
If the cameras are still sending video and NDI Analysis shows that packets are being sent and received successfully, the problem is most likely with the NDI controller. Try turning it off and back on.

#### If the video is _not_ working
If the video feeds are frozen or NDI Analysis encounters issues, there may be a problem with the camera itself. A web interface is available for each camera. This can be reached by right-clicking the camera source in vMix and clicking "Configure Source." As of 2023/02/19, the address for each camera is:
- Cam 1 (centre): http://192.168.0.100
- Cam 2 (right): http://192.168.0.102
- Cam 3 (left): http://192.168.0.101

First try restarting the video feed by clicking "RESTART VIDEO." If this does not work, try rebooting the entire camera by clicking "REBOOT DEVICE."

## The video from the PTZ cameras is laggy

If there is enough time before the gathering starts, consider restarting the network switch. Ask Josiah about this.

If there is not enough time or the gathering is already underway, try putting some less frequently-used sources (e.g., the center camera) on low-bandwidth mode. Occasionally this reduces the lag on the other sources.

## There's no input from cam 4

- Check the SDI cable at the back of the camera.

## There's no sound coming from the sound station

- Check that the sound station is sending sound (look at the LR level). If not, you need to fix this at the sound station: turn up the LR level, make sure LR is unmuted, unmute the DCAs, etc.
- Reset the "Audio IN 1-2" input.
- Unplug the sound USB cable and plug it back in.

## Windows says there was an error while checking for updates

Run the update troubleshooter. As of 2023-07-29 we've never had the troubleshooter find a reason for the error, but somehow just running the troubleshooter has always fixed the issue.

## The external output isn't showing up on the monitors

Try deactivating the external output in vMix and then reactivating it. If this doesn't work, try restarting vMix. If that doesn't work, try restarting the computer.

## A custom script failed to start

If a window appeared for the script but it says the script failed, then try closing that window and starting the script again.

If nothing happened at all when you double-clicked, go to the folder with the scripts (it should be at `D:\Users\Tech\Documents\tech\scripts\`). There should be a file called `error.log` containing details about why the script failed to start.
