DarnToc 1.4 checks there's enough space before it exports.

### Free-space check
- When you export the queue, DarnToc now compares the batch's estimated size with the free space on the drive you choose, before anything is written.
- If it won't fit, a list of the waiting clips appears, each with a tickbox and its size, and a running total against the space available. **Export** is enabled once the ticked clips fit.
- Unticked clips aren't removed. They stay in the queue, ready to export to another drive later.
- **Choose Another Folder…** lets you pick a different drive instead.
- Single-range exports (⌘E) warn you if the drive is too full.
- Sizes are estimates with a small safety margin, because frame sizes vary within a clip.

All new text is translated into Welsh, Japanese and Spanish.

### Requirements
macOS 14 or later, on Apple silicon or Intel (universal, no Rosetta).

### Install
Download **DarnToc-1.4.dmg** below, open it, and drag DarnToc to Applications, replacing the old copy. The app is signed with a Developer ID and notarised by Apple.

---
DarnToc is not affiliated with or endorsed by Blackmagic Design. Blackmagic RAW is a trademark of Blackmagic Design Pty. Ltd.
