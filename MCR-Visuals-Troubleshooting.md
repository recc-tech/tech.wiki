## Introduction

This page lists some tools that are available for dealing with problems you may encounter at the MCR visuals station.

## Problems

<details><summary>The cameras aren't working</summary>

In general, you should try simply switching cameras in the NDI controller. If the controller says "NO," try running NDI Analysis. Run the command `NDIAnalysis.exe /find` to get the name for each source and then run `NDIAnalysis.exe /source:"SOURCE"` (e.g., `NDIAnalysis.exe /source:"CAM-LEFT (CAM)"`) to get diagnostic information.

### If the Video is Still Working
If the cameras are still sending video and NDI Analysis shows that packets are being sent and received successfully, the problem is most likely with the NDI controller. Try turning it off and back on.

### If the Video is _Not_ Working
If the video feeds are frozen or NDI Analysis encounters issues, there may be a problem with the camera itself. A web interface is available for each camera. This can be reached by right-clicking the camera source in vMix and clicking "Configure Source." As of 2023/02/19, the address for each camera is:
- Cam 1 (centre): http://192.168.0.100
- Cam 2 (right): http://192.168.0.102
- Cam 3 (left): http://192.168.0.101

First try restarting the video feed by clicking "RESTART VIDEO." If this does not work, try rebooting the entire camera by clicking "REBOOT DEVICE."

</details>