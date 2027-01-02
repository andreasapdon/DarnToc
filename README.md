<p align="center">
  <img src="DarnToc README loop.gif" alt="DarnToc GIF" width="800">
</p>

# DarnToc

**Trim Blackmagic RAW, ProRes and CinemaDNG clips on Mac, Windows and Linux, losslessly.**

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/andreasapdon)

DarnToc opens a Blackmagic RAW (`.braw`), ProRes (`.mov`) or CinemaDNG (a folder of `.dng` frames) clip, lets you find exactly the frames you want, and saves them as a new clip in the same format. Frames are copied exactly as the camera recorded them: no re-encoding, no quality loss. The new clip opens in DaVinci Resolve like the original, with its metadata, timecode and sound intact.

It's built for the everyday job of cutting a long recording down to the parts you actually need before you edit, archive or share it.

Languages: English · Cymraeg · 日本語 · Español

Why Cymraeg? - because the Welsh language is beautiful, and "Darn" is "a little bit" and "Toc" is "cut" (similar to the English "dock").

Bydded y grym gyda chi i gyd!

**⬇ [Download DarnToc for Mac, Windows or Linux](https://github.com/andreasapdon/DarnToc/releases/latest)**

| Your computer | File to choose, under Assets |
|---|---|
| Mac (Apple silicon or Intel) | the `.dmg` |
| Windows, most PCs (Intel or AMD) | `windows-x64.zip` |
| Windows on ARM, such as Snapdragon laptops | `windows-arm64.zip` |
| Linux (64-bit Intel or AMD) | the `.AppImage` |

The rest of this page describes the Mac version. Windows and Linux work much the same way: use Ctrl where it says ⌘.

---

[![Watch the one-minute demo](https://img.youtube.com/vi/PCzmza19kH4/hqdefault.jpg)](https://youtu.be/PCzmza19kH4)

## Features

- **Lossless trims.** Frames are copied byte-for-byte, so quality is identical to the original.
- **Blackmagic RAW and ProRes.** ProRes from Blackmagic cameras, iPhone, recorders and other cameras: 422 Proxy to 4444 XQ. Trims stay ProRes, cut on the exact frame, with sound in sync and a timecode track that starts at the In point, so they line up with the original by timecode in Resolve. iPhone footage with uneven frame timing is handled frame-exactly too.
- **CinemaDNG.** A clip is a folder with one `.dng` file per frame, usually with a WAV. A trim is a new folder with exact copies of the frames, under their own names, and the WAV cut to match, so it still lines up by timecode. An existing folder is never replaced.
- **Fast preview.** Smooth scrubbing and playback with sound, decoded on your Mac's GPU. A filmstrip and timeline help you find your place in long clips.
- **See the sound.** A waveform under the filmstrip shows the clip's audio from start to end, so you can spot a clap, a word or a bang and go straight to it.
- **J/K/L shuttle, as in Resolve.** L plays forward, J backward; press again for 2×, 4×, 8×. K stops. Hold K with J or L to step a frame or play at half speed. Sound plays at every speed, at normal pitch, so you can find a cue by ear.
- **Frame-accurate In and Out.** Press I and O, drag the handles, or type an exact frame number, timecode or offset (+5, −10).
- **Preview through a LUT.** Log footage looks flat, so DarnToc can show it with normal contrast while you choose frames. For Blackmagic RAW it uses the LUT built into the clip, or Rec.709 if there isn't one. You can add your own `.cube` LUTs for Blackmagic RAW and ProRes (but [not ProRes RAW](#why-cant-i-use-a-lut-on-prores-raw) or CinemaDNG), and DarnToc remembers your choice for each kind of footage. Press D to turn the LUT off and on, or C to flip between the last two. Exported files keep the camera's original settings.
- **Picture only, full screen.** Press F to fill the screen with the picture, with just the filmstrip, waveform and In/Out handles below. Drag to scrub and to set In and Out, or right-click to mark the frame you're on. The usual keys work too, including play, shuttle and add to queue.
- **Preview exposure.** Footage too dark or too bright to judge? The sun button, or the U and N keys, brightens or darkens the preview by up to 5 stops, for Blackmagic RAW, ProRes and CinemaDNG. Only the preview changes; exported files stay exactly as recorded.
- **Export queue.** Mark several ranges, from one clip or many, across several cards or drives, then export them all to a folder in one go. There's no limit on how many. The queue is kept between launches. Changed your mind mid-batch? Skip the clip in progress and the rest carry on. Left-handed? View → Export Queue on Left puts the queue on the other side.
- **Checks for space first.** Before an export starts, DarnToc checks the drive has room. If a batch won't fit, untick clips until it does; the unticked ones stay in the queue for another drive.
- **Big clips welcome.** Clips open in the background, with download progress for clips in iCloud Drive. Export progress shows how much has been written and roughly how long is left.
- **Safe exports.** Every file is written under a temporary name, then reopened and frame-counted before it's given its final name. A failed, cancelled or interrupted export never leaves a damaged file that looks like a finished clip. The Mac won't sleep during an export, and existing files are never overwritten by the queue.
- **Metadata kept.** For Blackmagic RAW: camera, lens, scene and take, timecode, GPS location, per-frame data, audio and embedded LUTs all carry over, and settings saved in a `.sidecar` file (e.g. from Resolve) are written into the trimmed file. For ProRes: audio and the clip's metadata carry over, and timecode is set to the In point. For CinemaDNG: each frame keeps its own metadata and timecode, and the WAV's start time moves to the In point.
- **Wrong camera clock?** If a clip's file date is in the future, DarnToc offers to correct it, for the original, the exported trims, or both. Only the file date changes; the timecode and metadata inside the clip are left alone.
- **Clip Info.** Press ⌘I to see camera and per-frame details for the clip and frame you're looking at. In the picture-only view, hold ⌘I to see them over the picture.
- **Built-in help.** Press H to open it, and H or Esc to close it.

## Requirements

- macOS 14 Sonoma or later
- Apple silicon or Intel Mac (runs natively on both; no Rosetta)
- Blackmagic RAW (`.braw`) clips. Tested with Blackmagic Pocket Cinema Camera 4K footage, 4K60 clips over 800 GB, and Blackmagic Design's URSA Cine 17K sample clips.
- ProRes clips in a QuickTime `.mov`. Tested with iPhone 17 Pro ProRes. H.264 and HEVC files can't be cut losslessly at any frame, so DarnToc doesn't open them.
- CinemaDNG clips, each in a folder of its own. Tested with Sigma fp clips, in 1080p and 4K. Short Blackmagic Pocket Cinema Camera 4K clips, which had no sound, work too, and a trim of one opens in DaVinci Resolve. Other cameras, including the original Pocket Cinema Camera, haven't been tried; if yours doesn't open or looks wrong, please [send an error report](#feedback).

## Install

1. Download `DarnToc-<version>.dmg` from the [Releases page](../../releases/latest).
2. Open it and drag **DarnToc** to **Applications**.
3. Open DarnToc. On first launch macOS asks you to confirm opening an app downloaded from the internet; click **Open**.

DarnToc is signed with a Developer ID and notarised by Apple.

To open clips straight from Finder, right-click a `.braw` or `.mov` file and choose **Open With → DarnToc**. For CinemaDNG, drag the clip's folder onto the DarnToc window.

## Windows

**You need** Windows 10 or 11, on an Intel or AMD PC (x64) or Windows on ARM.

1. Download the zip for your PC from the [Releases page](../../releases/latest): **windows-x64** for most PCs, or **windows-arm64** for Windows on ARM, such as Snapdragon laptops.
2. Unzip it anywhere, and keep all the files together.
3. Double-click **DarnToc.exe**. There's nothing to install.

The Windows version isn't code-signed yet, so Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**. You only need to do this once.

**What's different on Windows**

- The diagnostic log and export queue are kept in `%LOCALAPPDATA%\DarnToc`.
- **Help → Send Error Report…** puts the report on your Desktop and opens an email for you to attach it to.

## Linux

**You need** a 64-bit Intel or AMD PC (x86_64) with Linux from 2022 or later, such as Ubuntu 22.04, Linux Mint 21, Debian 12 or Fedora 36. There's no ARM version.

1. Download the `.AppImage` file from the [Releases page](../../releases/latest).
2. Right-click it, choose **Properties → Permissions**, and allow it to run as a program.
3. Double-click it. There's nothing to install.

**What's different on Linux**

- The preview is decoded on the processor, not the graphics card. If playback isn't smooth, try 1/4 or 1/8 in the Preview menu. Exports aren't affected.
- CinemaDNG takes the most work to show. An older laptop plays 1080p smoothly, but 4K skips frames to keep to time. The preview size makes little difference here; 1/4 is the quickest.
- The diagnostic log and export queue are kept in `~/.local/share/DarnToc`.
- **Help → Send Error Report…** puts the report on your Desktop and opens an email for you to attach it to.

## Quick start

1. Press ⌘O or drag a clip onto the window. For CinemaDNG, drag in the clip's folder, or press ⌘O and choose any frame in it.
2. Scrub to the first frame you want and press **I**; scrub to the last and press **O**.
3. Press ⌘E to export, or **A** to add the range to the queue and export several at once.

Space plays, J/K/L shuttle, ←/→ step one frame, ⇧←/⇧→ step ten, and ⌘G jumps to a frame or timecode. F shows just the picture, full screen. The full shortcut list is in the built-in help.

## Why can't I use a LUT on ProRes RAW?

Camera LUTs are made for one particular log format, such as Apple Log, S-Log3 or V-Log. Ordinary ProRes clips shot in log already have that log picture in the file, so the matching LUT works.

ProRes RAW doesn't. It holds the sensor's data, which is decoded to linear light, not log. Put a log LUT straight on that and the contrast and colours come out wrong. To do it properly, DarnToc would first have to convert the raw picture to the log format the LUT expects, and that conversion is different for each make of camera, and sometimes each model. It would need one for every camera that records ProRes RAW, so DarnToc leaves LUTs out rather than show you misleading colours.

You can still view and trim ProRes RAW clips losslessly, and adjust the preview's exposure, temperature and tint.

CinemaDNG is raw sensor data too, so the same applies. DarnToc develops it to a normal picture for viewing, which may look a little different in Resolve.

## Privacy

DarnToc works entirely on your computer. It collects no data, has no analytics and makes no network connections of its own. The exceptions, on a Mac: clicking a GPS location in Clip Info opens Apple Maps, and opening a clip stored in iCloud Drive asks macOS to download it.

DarnToc keeps a diagnostic log on your computer. It contains clip file names, folder paths and technical details such as your computer's model and system version, never video. It's only sent if you choose **Help → Send Error Report…** and send the email yourself. The export queue is stored on your computer too. On a Mac, the log is in `~/Library/Logs/DarnToc` and the queue in `~/Library/Application Support/DarnToc`; the Windows and Linux sections above say where they are on those systems.

## Disclaimer

DarnToc is provided **as is, without warranty of any kind**. It only ever reads your original clips and writes new files, but always keep backups of important footage.

## Acknowledgements

DarnToc uses the Blackmagic RAW SDK. The Blackmagic RAW SDK and its API libraries are © Blackmagic Design Pty. Ltd. Blackmagic Design, Blackmagic and Blackmagic RAW are trademarks of Blackmagic Design Pty. Ltd.

**DarnToc is an independent product. It is not made, endorsed or supported by Blackmagic Design.**

The Blackmagic RAW SDK licence and third-party notices are included in the app: **Help → Acknowledgements**.

On Windows and Linux, ProRes support uses [FFmpeg](https://ffmpeg.org), licensed under the LGPL 2.1 or later.

ProRes is a trademark of Apple Inc. DarnToc is not made, endorsed or supported by Apple.

## Feedback

Something not working? Choose **Help → Send Error Report…**: DarnToc creates an email with its diagnostic log attached (on Windows and Linux, you attach the report yourself), and you can read it before sending.

Have a suggestion? Open an [issue](../../issues).

## Support
If DarnToc saves you time, you can [buy me a coffee](https://buymeacoffee.com/andreasapdon) ☕

© 2026–2027 Andrew Rees
