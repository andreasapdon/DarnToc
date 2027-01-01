DarnToc 2.1.1

The export queue now fits beside the picture in small windows and on small screens, on Mac, Windows and Linux. Trims and exports are unchanged.

### Which file do I need?

| Your computer | Download |
|---|---|
| **Mac** (Apple silicon or Intel) | `DarnToc-2.1.1.dmg` |
| **Windows**, most PCs (Intel or AMD) | `DarnToc-2.1.1-windows-x64.zip` |
| **Windows on ARM**, such as Snapdragon laptops | `DarnToc-2.1.1-windows-arm64.zip` |
| **Linux** (64-bit Intel or AMD) | `DarnToc-2.1.1-linux-x86_64.AppImage` |

They're under **Assets**, at the bottom of this page.

### Fixed
• **Opening the export queue no longer pushes the picture off the left of the window.** In a small window, the left end of the picture, filmstrip and waveform could be cut off.
• **Buttons keep their full names in a small window.** With the queue open, Set In, Set Out and Export Trim could shrink to "…". Now the buttons move onto a second line when there isn't room for them all, and so do the Frame, In, Out and Duration readouts.

Larger windows look the same as before.

### Install

**Mac:** macOS 14 or later. Open the `.dmg` and drag DarnToc to Applications, replacing the old copy. The app is signed with a Developer ID and notarised by Apple.

**Windows:** Windows 10 or 11. Unzip it anywhere, keep all the files together, and run **DarnToc.exe**. It isn't code-signed yet, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**.

**Linux:** a system from 2022 or later, such as Ubuntu 22.04, Linux Mint 21, Debian 12 or Fedora 36. Right-click the `.AppImage`, choose **Properties → Permissions**, and allow it to run as a program. Then double-click it. The licences for the libraries it includes, and where to find their source, are inside the file: run it with `--appimage-extract` to see them.

---
DarnToc is not affiliated with or endorsed by Blackmagic Design or Apple. Blackmagic RAW is a trademark of Blackmagic Design Pty. Ltd. ProRes is a trademark of Apple Inc.
