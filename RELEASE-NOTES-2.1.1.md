DarnToc 2.1.1

DarnToc now fits small screens and scaled displays with the export queue open. Trims and exports are unchanged.

### Which file do I need?

| Your computer | Download |
|---|---|
| **Mac** (Apple silicon or Intel) | `DarnToc-2.1.1.dmg` |
| **Windows**, most PCs (Intel or AMD) | `DarnToc-2.1.1-windows-x64.zip` |
| **Windows on ARM**, such as Snapdragon laptops | `DarnToc-2.1.1-windows-arm64.zip` |
| **Linux** (64-bit Intel or AMD) | `DarnToc-2.1.1-linux-x86_64.AppImage` |

They're under **Assets**, at the bottom of this page.

### Fixed
• **Opening the export queue in a small window no longer cuts off the picture or runs off the screen.** When the buttons and readouts don't fit on one line, they now break onto more. Wide windows look the same as before.
• **The blue In and Out handles are steadier on Windows and Linux**, as they already were on the Mac. They move only as far as the mouse does, wherever you take hold of them, and a click that slips a little changes nothing.

### Good to know
• The keyboard shortcuts haven't changed, and your marks, stars, queue and settings carry over.
• On a 1280×720 screen scaled to 150%, the window can still be slightly too tall on Linux when the queue is open and the clip has sound. Closing the queue makes it fit.

### Install

**Mac:** macOS 14 or later. Open the `.dmg` and drag DarnToc to Applications, replacing the old copy. The app is signed with a Developer ID and notarised by Apple.

**Windows:** Windows 10 or 11. Unzip it anywhere, keep all the files together, and run **DarnToc.exe**. It isn't code-signed yet, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**.

**Linux:** a system from 2022 or later, such as Ubuntu 22.04, Linux Mint 21, Debian 12 or Fedora 36. Right-click the `.AppImage`, choose **Properties → Permissions**, and allow it to run as a program. Then double-click it. The licences for the libraries it includes, and where to find their source, are inside the file: run it with `--appimage-extract` to see them.

---
DarnToc is not affiliated with or endorsed by Blackmagic Design or Apple. Blackmagic RAW is a trademark of Blackmagic Design Pty. Ltd. ProRes is a trademark of Apple Inc.
