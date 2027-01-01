DarnToc 2.1

Full screen now works with the mouse as well as the keyboard, on Mac, Windows and Linux. Trims and exports are unchanged.

### Which file do I need?

| Your computer | Download |
|---|---|
| **Mac** (Apple silicon or Intel) | `DarnToc-2.1.dmg` |
| **Windows**, most PCs (Intel or AMD) | `DarnToc-2.1-windows-x64.zip` |
| **Windows on ARM**, such as Snapdragon laptops | `DarnToc-2.1-windows-arm64.zip` |
| **Linux** (64-bit Intel or AMD) | `DarnToc-2.1-linux-x86_64.AppImage` |

They're under **Assets**, at the bottom of this page.

### New
• **Scrub with the mouse in full screen.** Press F, then drag across the filmstrip or the waveform.
• **Set In and Out with the mouse in full screen.** Drag the blue handles below the strips; the timecode shows over the picture as you go. Or right-click and choose Set In or Set Out to mark the frame you're on.

All the keyboard shortcuts work as before.

### Fixed
• **In and Out handles no longer get stuck together.** When both were on the same frame, or nearly, one could get in the way of the other. Now drag left to move In, or right to move Out. This works in the normal window too.
• **Windows and Linux:** clicking a blue handle without dragging it no longer moves the In or Out point.

### Install

**Mac:** macOS 14 or later. Open the `.dmg` and drag DarnToc to Applications, replacing the old copy. The app is signed with a Developer ID and notarised by Apple.

**Windows:** Windows 10 or 11. Unzip it anywhere, keep all the files together, and run **DarnToc.exe**. It isn't code-signed yet, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**.

**Linux:** a system from 2022 or later, such as Ubuntu 22.04, Linux Mint 21, Debian 12 or Fedora 36. Right-click the `.AppImage`, choose **Properties → Permissions**, and allow it to run as a program. Then double-click it. The licences for the libraries it includes, and where to find their source, are inside the file: run it with `--appimage-extract` to see them.

---
DarnToc is not affiliated with or endorsed by Blackmagic Design or Apple. Blackmagic RAW is a trademark of Blackmagic Design Pty. Ltd. ProRes is a trademark of Apple Inc.
