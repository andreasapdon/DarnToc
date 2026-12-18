DarnToc 1.6.2

### Fixed
• **ProRes trims now sync with the original by timecode.** Each exported ProRes clip gets a timecode track that starts at its In point, so Resolve and other editors can line it up with the original clip by timecode. Before, trims taken from later in a clip often had no timecode at all.
• **ProRes from iPhone apps (such as Blackmagic Camera) is cut on the right frames.** These apps don't space frames perfectly evenly, and DarnToc was assuming a slightly faster frame rate than the clip's real one. Frame numbers, timecode and trim points drifted further off along the clip: by 15 seconds part-way through a six-minute test clip. DarnToc now reads where every frame really starts, so the frame count, In and Out points, timecode and exported range all match the clip.
• DarnToc now shows the clip's real timecode for these clips, not a count from 00:00:00:00.

### Good to know
• Timecode works in whole frames, so a trim from a phone clip can land up to half a frame from the original when synced by timecode, typically a few milliseconds. Blackmagic RAW clips, and ProRes with even frame timing, line up exactly.
• Blackmagic RAW trims are unchanged.

### Requirements
macOS 14 or later, on Apple silicon or Intel (universal, no Rosetta).

### Install
Download **DarnToc-1.6.2.dmg** below, open it, and drag DarnToc to Applications, replacing the old copy. The app is signed with a Developer ID and notarised by Apple.

---
DarnToc is not affiliated with or endorsed by Blackmagic Design or Apple. Blackmagic RAW is a trademark of Blackmagic Design Pty. Ltd. ProRes is a trademark of Apple Inc.
