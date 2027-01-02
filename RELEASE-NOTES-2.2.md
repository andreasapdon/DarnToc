DarnToc 2.2

DarnToc now opens and trims CinemaDNG, alongside Blackmagic RAW and ProRes, on Mac, Windows and Linux.

### Which file do I need?

| Your computer | Download |
|---|---|
| **Mac** (Apple silicon or Intel) | `DarnToc-2.2.dmg` |
| **Windows**, most PCs (Intel or AMD) | `DarnToc-2.2-windows-x64.zip` |
| **Windows on ARM**, such as Snapdragon laptops | `DarnToc-2.2-windows-arm64.zip` |
| **Linux** (64-bit Intel or AMD) | `DarnToc-2.2-linux-x86_64.AppImage` |

They're under **Assets**, at the bottom of this page.

### New
• **CinemaDNG clips.** A CinemaDNG clip is a folder with one .dng file per frame, usually with a WAV. Drag the folder onto the window, or press Ctrl+O (⌘O on a Mac) and choose any frame in it.
• **Lossless CinemaDNG trims.** A trim is a new folder with exact copies of the frames, under their own names, and the WAV sound cut to match. The sound itself isn't changed, and its start time is moved on so that it still lines up by timecode.
• **The rest works as you're used to:** scrubbing, playback with sound, exposure, temperature and tint for the preview, Clip Info, marks and stars, next and previous clip, and the export queue.

### Fixed
• **On Linux, the Open window no longer hides clips whose names end in capitals**, such as .MOV or .BRAW.

### Good to know
• Each CinemaDNG clip needs a folder of its own.
• An existing folder is never replaced: a number is added to the new one's name instead.
• If a frame is missing from a clip, its place is kept and the frame before it is shown. A trim can include the gap, but can't start or end on it.
• CinemaDNG is developed to a normal picture for viewing, so it may look a little different in Resolve. Your own LUTs can't be used on it.
• 4K CinemaDNG takes a lot of work to show, so it may not play smoothly on an older computer. Trims aren't affected.
• Tested with clips from a Sigma fp. If yours doesn't open or looks wrong, please choose Help → Send Error Report…
• Your marks, stars, queue and settings carry over.

All new text is translated into Welsh, Japanese and Spanish.

### Install

**Mac:** macOS 14 or later. Open the `.dmg` and drag DarnToc to Applications, replacing the old copy. The app is signed with a Developer ID and notarised by Apple.

**Windows:** Windows 10 or 11. Unzip it anywhere, keep all the files together, and run **DarnToc.exe**. It isn't code-signed yet, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**.

**Linux:** a system from 2022 or later, such as Ubuntu 22.04, Linux Mint 21, Debian 12 or Fedora 36. Right-click the `.AppImage`, choose **Properties → Permissions**, and allow it to run as a program. Then double-click it. The licences for the libraries it includes, and where to find their source, are inside the file: run it with `--appimage-extract` to see them.

---
DarnToc is not affiliated with or endorsed by Blackmagic Design or Apple. Blackmagic RAW is a trademark of Blackmagic Design Pty. Ltd. ProRes is a trademark of Apple Inc.

