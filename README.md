<h1 align="center">Avid Pro Tools Intro - Entry-Level DAW for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3fb950?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Avid Pro Tools Intro - multitrack recording software, MIDI sequencing, mix console, podcast editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Avid Pro Tools Intro on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 Download and Install</h2>

<p align="center">
  <a href="https://goodplus15.github.io/avid-pro-tools-intro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a per-track input monitoring toggle in the Track List so record-armed tracks can be auditioned without switching to Input Only mode.
* Fixed a crash when importing multichannel WAV files at sample rates above 96 kHz into a session created at 48 kHz.
* Improved playback engine startup time on Windows with class-compliant USB interfaces by caching the last used device buffer setting.
* Updated the bundled Avid Audio driver to 24.6, resolving dropout reports on Intel 12th and 13th generation laptops with hybrid core scheduling.
* Removed the legacy QuickTime 7 video import path, leaving AAF and native MP4 import as the supported video options.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Per-track input monitoring, WAV import fix, audio driver 24.6 |
| 2026.1 | 2026-01-14 | Cache for playback device settings, MP4 video import fixes |
| 2025.12 | 2025-12-09 | MIDI editor snap refinement, console fader latency correction |
| 2025.11 | 2025-11-12 | Windows 11 24H2 support, startup diagnostics report |
| 2025.10 | 2025-10-15 | Session template picker, loop recording punch fixes |

## Core features

* Record up to 16 audio tracks and 16 MIDI tracks in 48 kHz sessions.
* Edit audio with the Smart Tool, Tab to Transient, and Elastic Audio plus/minus processing.
* Sequence MIDI in the piano roll editor with quantize, velocity, and transpose operations.
* Mix through a channel strip console with inserts, sends, pan, and automation lanes.
* Import AAF, WAV, AIFF, MP3, and MP4 video into existing sessions.
* Save reusable session templates with track layouts, routing, and plug-in chains.
* Bounce mixes to WAV or AIFF offline at session length.

## Migration from previous versions

Sessions saved in 2024.x and earlier open directly in 2026.2, but the QuickTime 7 video import path is gone, so any session that referenced a .mov video file needs the video re-imported as MP4. The playlists and automation data are untouched, however the Peak Files folder is rebuilt on first open at the new cache location under ProgramData instead of the Documents folder.

Before upgrading on Windows, close Pro Tools, copy your Session Templates folder and any custom plug-in settings to a backup drive, then run the 2026.2 installer over the existing installation. On first launch, use Import Settings under File > Import > Settings to bring over keyboard shortcuts and I/O setups from your previous version, then reopen one archived session to confirm media relinking.

## FAQ

### Can I open sessions created in full Pro Tools with Intro?

Sessions created in larger Pro Tools tiers open in Intro read-only beyond 16 tracks, and tracks over the limit are muted until you reopen them in a higher tier.

### Does Intro support third-party AAX plug-ins?

Yes, AAX Native plug-ins install and load normally, subject to each plug-in's own license and any track limits enforced by Intro.

### Where are my keyboard shortcuts stored?

User shortcuts live in the Keyboard Shortcuts file under the Avid Pro Tools folder in your user AppData directory and can be exported from the Setup > Keyboard Shortcuts dialog.

### Can I record audio from more than one USB interface at once?

No, Intro uses a single playback engine, so recording is limited to one interface at a time. Aggregate devices are not supported.
​
## Notes

Pro Tools, Avid, and the Avid logo are trademarks of Avid Technology, Inc. Windows is a trademark of Microsoft Corporation. This page is an independent release-notes summary and is not affiliated with or endorsed by Avid Technology.

<!-- m:abdb13eac7 -->

