## 1. System Overview & Baseline Specifications

| Component | Specification / Assignment |
| :--- | :--- |
| **Sample Rate** | 48kHz (Strictly locked across all hardware and software) |
| **Buffer Size** | 128 Samples (Variable subject to integration testing) |
| **Network Switch** | Netgear GS728TPP (Managed Gigabit PoE+) |
| **IP Allocation** | Static IP addressing across all A/V nodes |
| **A/V Sync Offset** | Unimplemented |
| **Logic Pro OS** | macOS |
| **vMix Host OS** | Windows 10 |

## 2. Signal Flow

The audio travels through four distinct routing stages before hitting the broadcast encoder.

1.  **Stagebox to Console:** DL32 Stagebox routes multitrack audio to the M32C console via AES50A.
2.  **Console to DAW (Input):** M32C acts purely as a passthrough, sending 32 channels of unmixed audio to the Mac Mini via the DN32-USB expansion card over USB.
3.  **DAW to Virtual/Physical Split (Output):** Logic Pro mixes the audio and sends the master stereo bus to a macOS "Multi-Output Device" virtual audio channel. This device forks the audio simultaneously to the SSL2 (for audio monitoring) and BlackHole 2ch (for internal virtual routing).
4.  **Network to Broadcast:** NDI Scan Converter captures the audio from the BlackHole 2ch "virtual cable" and broadcasts it over the static LAN to the Windows PC, where vMix ingests it as an NDI audio source.

## 3. Initial Technical Setup

This section details the one-time routing configuration performed on the Mac Mini.

### A. macOS Audio MIDI Setup
1. Launch **Audio MIDI Setup** (Applications > Utilities).
2. Click the **[ + ]** icon and select **Create Multi-Output Device**.
3. Rename the device to **Broadcast Splitter**.
4. Check the "Use" boxes for both the **SSL2** and **BlackHole 2ch**.
5. Set the **Master Device** dropdown to the **SSL2**.
6. Check the **Drift Correction** box exclusively for **BlackHole 2ch** to lock its clock to the SSL2.

> #### **CRITICAL: Hardware vs. Software Clocking**
> 
> In digital audio, every component must have the same "heartbeat." The **SSL2** contains a physical quartz crystal oscillator; a "hardware heartbeat" that is perfectly consistent and immune to computer processing loads.
> 
> **Why the SSL2 must be the Master:** If you set a software driver like **BlackHole 2ch** as the master, you are forcing physical hardware to follow a "virtual" pulse that can fluctuate whenever the CPU is busy. This leads to jitter, which manifests as audible clicks, pops, or complete audio dropouts in the broadcast audio stream.
> 
> **Drift Correction:** Because BlackHole is software, its timing will naturally "drift" away from the hardware over time. Enabling **Drift Correction** allows macOS to transparently resample the virtual audio stream in real-time, ensuring it stays perfectly in phase with the SSL2's unwavering hardware clock.

### B. Logic Pro Configuration
1. Open the preconfigured Logic Pro template.
2. Navigate to **Logic Pro > Settings > Audio > Devices**.
3. Verify the **Input Device** is set to the M32C (**DN32USB**).
4. Set the **Output Device** to the **Broadcast Splitter** Multi-Device Output.
5. Define the **I/O Buffer Size** to **128 Samples**.
6. Navigate to the **General** tab within Audio Settings.
7. Verify **Software Monitoring** is enabled.

### C. NDI Scan Converter Configuration
1. Launch **NDI Scan Converter**.
3. Navigate to the **Audio** dropdown and select **BlackHole 2ch**.
4. Navigate to the **Video** dropdown and select **None** (to save network bandwidth, as only audio is required).

> These instructions refer to a version of NDI Scan Converter as seen on Windows. On MacOS, we end up relying on entire desktop capture and using the default system input as audio source. It is in Vmix that we explicitly ignore the video source and only fetch the audio source by selecting the "audio only" option. This capture method does entail that *any* audio from MacOS will be captured, including system sound effects, so all such system sounds ought to be muted. This requires further testing, though.

## 4. Standard Operating Procedure (Pre-Flight & Run)

Operators should perform this sequence chronologically before every broadcast.

1. Power on the M32C console.
2. Power on the Mac Mini.
3. Ensure **NDI Scan Converter** is active.
4. Launch Logic Pro and open the designated Sunday Broadcast Template.
5. Verify that all active channel strips in Logic Pro have the orange **[ I ]** (Input Monitoring) button engaged.
6. Perform a line check. Ensure audio levels are registering on the Logic Pro master bus.
7. Put on headphones connected to the SSL2 interface and verify local monitoring is functional.
8. On the Windows PC, launch **vMix 4K**.
9. Verify the NDI audio input from the Mac Mini is unmuted and receiving a healthy signal in the vMix audio mixer.

## 5. Troubleshooting & Emergency Failsafes

If audio flow is interrupted during a live broadcast, follow this escalation path.

### Level 1: Software Reset (Logic Pro Failure)
*Symptoms: Audio stops completely, or severe digital distortion/clicking occurs.*
1. Save the Logic Pro session immediately (`Cmd + S`).
2. Quit Logic Pro (`Cmd + Q`).
3. Relaunch Logic Pro and reopen the template.
4. Verify the input monitoring **[ I ]** buttons are active.

### Level 2: Core Audio Reset (Routing Failure)
*Symptoms: Logic Pro shows audio activity, but no sound reaches the SSL2 or vMix.*
1. In Logic Pro, go to **Settings > Audio > Devices**.
2. Change the Output Device to *Built-in Output*.
3. Click **Apply**.
4. Change the Output Device back to the **Broadcast Splitter** Multi-Device Output.
5. Click **Apply**.

### Level 3: Catastrophic Hardware Bypass (Mac Mini Failure)
*Symptoms: The Mac Mini kernel panics, loses network connection, or fails to boot.*
1. Disconnect the USB cable connecting the M32C (DN32-USB card) from the Mac Mini.
2. Connect that USB cable directly into an available USB port on the Windows vMix PC.
3. In vMix, click **Add Input > Audio**.
4. Select the **DN32-USB ASIO** driver from the dropdown list.
5. Launch M32 Edit software and connect to the M32C console and mix audio in that manner for the remainder of the broadcast.