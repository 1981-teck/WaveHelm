# From SoundPilot to WaveHelm

## Getting video to work

WaveHelm started as SoundPilot, a Python desktop player with a PySide6 interface. The early versions already had a sidebar, a library view, and a mini-player, but the video pipeline was unfinished. I tried different ways to handle video playback and experimented with both a separate video window and video embedded in the main interface.

I eventually chose Windows Media Foundation for video playback. The switch did not solve everything at once: logs from November and December 2025 show that some builds could not initialize the video engine at all. A later December run recorded the engine starting and the player beginning playback of WebM and MP4 files. That was a milestone, not proof that playback was reliable across formats or that audio and video were always in sync.

## Rebuilding the interface

As SoundPilot became WaveHelm, I replaced the PySide6 interface with a wxPython one. The app stayed in Python and kept a familiar layout: sidebar navigation, separate views, and a mini-player. Media Foundation remained the Windows video backend. Rebuilding the interface and getting video playback to work were two separate pieces of work.

## Checking the release

By WaveHelm 1.0.4, there was an installer and a specific upgrade test. On Windows 11, upgrading from 1.0.3 preserved the existing library, playlists, favorites, and settings. I also checked MP3 and MP4 playback, pause, seeking, and the visualizer. The [release notes](https://github.com/1981-teck/WaveHelm/releases/tag/v1.0.4) document the checks and their limits.

I don't write code. I used AI to implement the software while I defined how the player should behave, decided which approaches to keep, and checked the results before publishing. The early SoundPilot builds and the public WaveHelm release show different stages of that work.
