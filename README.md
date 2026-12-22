# BEAMvirtual

Plays your videos into Zoom, Teams and other meeting apps as a camera, with sound. Build a playlist, loop one video or the whole list, add a live camera, capture device, screen or window (full picture or in a box you size and move on top of the video), and pick **BEAMvirtual Camera** as the camera in the meeting. By [BEAM Events](https://beamevents.com).

This repository only holds the **installers and updates**.

## Download
Get the latest version from **[Releases](https://github.com/BEAMevents/BEAMvirtual/releases/latest)**:

- **BEAMvirtual-x.y.z-mac-arm64.dmg** (Mac, Apple Silicon, macOS 13 or later).
- **BEAMvirtual-Setup-x.y.z.exe** (Windows) installs BEAMvirtual. **BEAMvirtual-Portable-x.y.z.exe** runs without installing.

The Mac app is signed and notarized by Apple, so it opens with a normal double-click. The Windows app is signed by BEAM event engineering. SmartScreen may still warn on first launch while the signature is new: click **More info → Run anyway**.

## Setting up
1. **Mac:** drag BEAMvirtual into **Applications** and open it from there. **Windows:** run the installer.
2. Click **Install camera…** once.
   - **Mac:** macOS asks you to allow it: System Settings › General › Login Items & Extensions › Camera Extensions › turn on **BEAMvirtual Camera**.
   - **Windows:** click **Yes** when Windows asks for permission.
3. Click **Start camera**, press **Play**, and pick **BEAMvirtual Camera** as the camera in Zoom, Teams or any other app. If the meeting app was already open, restart it so it sees the new camera.

**Sound:** a meeting only hears what comes in through its microphone.
- **Mac:** click **Install BEAMvirtual Audio** in the Sound card (macOS asks for an administrator's password; sound on the Mac stops for a moment), then pick **BEAMvirtual Audio** as the **microphone** in the meeting app.
- **Windows:** install [VB-CABLE](https://vb-audio.com/Cable/) (free), pick *CABLE Input* under **Send the sound to** in BEAMvirtual, and *CABLE Output* as the microphone in the meeting app.

In Zoom, turn on **Original sound for musicians** so music isn't treated as background noise.

## Updates
Click the version number at the top of the window. Installed copies download new versions in the background and show **Update x.y.z ready**: click it, then **Install & restart**. BEAMvirtual never updates while the camera is started.

## Problems?
Use **Help → Send Diagnostics to BEAM…** (or the version number at the top). It sends BEAMvirtual's log and a short status report to BEAM, never your videos.

## Credits
On Windows the camera is the open-source [Unity Capture](https://github.com/schellingb/UnityCapture) filter (MIT licence). Videos are converted with [FFmpeg](https://ffmpeg.org) (see `vendor/ffmpeg/FFMPEG-NOTICE.txt` in the app).
