# MyCraft releases

Windows installers for MyCraft. This repository holds only the release files, no source code.

Each release has two files:

- `MyCraft-<version>-windows-x64-setup.exe`, the installer
- `SHA256SUMS.txt`, its SHA-256 checksum

MyCraft's Update button reads the newest release here, checks the download against
`SHA256SUMS.txt`, and installs it.

Version numbers follow SolidCraft's `major.minor`, then MyCraft's own count: 0.66.0, 0.66.1, …
on SolidCraft 0.66, and 0.67.0 once SolidCraft 0.67 is brought in.
