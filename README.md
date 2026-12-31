# Forma for Windows x64

[Download Forma for Windows](https://github.com/lkg-ds/FORMA-Releases/releases/latest/download/Forma-Windows-x64.zip) · [Release notes](https://github.com/lkg-ds/FORMA-Releases/releases/latest)

Extract the entire ZIP into a writable folder and run **Forma.exe**. Use a new folder for the default settings. Your library and preferences are stored in the portable Data folder.

## Online Music

YouTube Music requires FFmpeg. If you already have ffmpeg.exe on PATH or in C:\ffmpeg\bin, you can skip installation. Otherwise run **Install-FFmpeg.cmd** once from the extracted folder. It downloads FFmpeg 9.1 Essentials from [GyanD](https://github.com/GyanD/codexffmpeg/releases/tag/9.1), verifies the ZIP with SHA-256 and puts ffmpeg.exe in Base\codecs. No system-wide installation is required.

Double-click a search result to play it. Hover over the download arrow for the format and estimated size. MP3 is the default. Choose M4A in Settings → Online Music to keep the original AAC audio. YouTube Music uses a direct connection without the system proxy. Availability depends on the service and your region.

## Appearance

Mycepia is selected on first launch, with animations enabled. Phosphor and CMYK are available in Settings → Appearance.
