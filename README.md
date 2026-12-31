# Forma for Windows x64

[Download Forma for Windows](https://github.com/lkg-ds/FORMA-Releases/releases/latest/download/Forma-Windows-x64.zip) · [Release notes](https://github.com/lkg-ds/FORMA-Releases/releases/latest)

Extract the entire ZIP into a writable folder and run **Forma.exe**. Use a new folder for the default settings. Your library and preferences are stored in the portable Data folder.

## Online Music

FFmpeg 9.1 Essentials is bundled in `Base/codecs`. No separate installation or PATH changes are needed. Forma uses this copy before checking system paths.

Double-click a search result to play it. Hover over the download arrow for the format and estimated size. MP3 is the default. Choose M4A in Settings → Online Music to keep the original AAC audio. YouTube Music uses a direct connection without the system proxy. Availability depends on the service and your region.

## Appearance

Mycepia is selected on first launch, with animations enabled. Phosphor and CMYK are available in Settings → Appearance.

## FFmpeg

This release includes the unmodified [FFmpeg 9.1 Essentials executable by Gyan Doshi](https://github.com/GyanD/codexffmpeg/releases/tag/9.1) under GNU GPL v3. See `Base/codecs/FFmpeg-LICENSE.txt` and `Base/codecs/FFmpeg-README.txt` for the license and build configuration. The [FFmpeg source archive](https://github.com/lkg-ds/FORMA-Releases/releases/download/v2026.12.31.1/FFmpeg-9.1-74e4393595-source.tar.gz) corresponds to [commit 74e4393595](https://github.com/FFmpeg/FFmpeg/commit/74e4393595cf2b5857f0da925c4e0dd74ea306e5). See also the [upstream library list](https://www.gyan.dev/ffmpeg/builds/#libraries).
