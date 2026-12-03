# BootDX update files

Compiled firmware update files for BootDX frames, by Hardware Company LLC. This repository holds no source code.

- `latest.json`: the newest version, its file name, size, SHA-256 checksum and release notes. Frames read this when their web page checks for updates.
- `bootdx-<version>.bin`: the update image for that version. A frame installs it only if its size and SHA-256 match `latest.json`.

You don't need to download anything here: open your frame's web page and tap Install when it says an update is available.
