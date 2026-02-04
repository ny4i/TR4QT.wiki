# Raspberry Pi ARM64 Build Guide

This guide documents how to build TR4QT for Raspberry Pi (ARM64) using a Bookworm chroot environment for glibc 2.36 compatibility.

## Build Environment

### Host System
- **Machine**: bench5 (Raspberry Pi 5, 16GB RAM)
- **Power**: Requires 5A PSU (2A causes brownouts during compilation)
- **OS**: Raspberry Pi OS (64-bit)

### Chroot Setup
A Debian Bookworm chroot at `/opt/bookworm` provides glibc 2.36, ensuring the AppImage runs on older systems (Pi 400, Pi 4, etc.).

### Directory Structure
```
~/TR4QT/
├── build-bookworm/          # CMake build directory (inside chroot)
├── AppDir-bookworm/         # AppImage staging directory
│   └── usr/bin/
│       ├── tr4qt            # Native C wrapper (sets LD_LIBRARY_PATH)
│       └── tr4qt.bin        # Actual application binary
└── squashfs-root/           # Extracted appimagetool
```

## Build Commands

### Update and Build
```bash
# Build inside the chroot (from host)
sudo chroot /opt/bookworm /bin/bash -c 'cd /home/pi/TR4QT && git pull && cmake --build build-bookworm -j8'
```

### Create AppImage
```bash
# From ~/TR4QT on host
ARCH=aarch64 ./squashfs-root/usr/bin/appimagetool -n AppDir-bookworm TR4QT-aarch64.AppImage
```

### Result
- Output: `TR4QT-aarch64.AppImage` (~42MB)
- Compatible with: Pi 4, Pi 5, Pi 400, and systems with glibc 2.36+

## Qt 6.4 Compatibility

The ARM64 build uses Qt 6.4 (from Bookworm repos). Required code changes:

| Qt 6.6+ | Qt 6.4 Compatible |
|---------|-------------------|
| `QTimeZone::UTC` | `Qt::UTC` |

Files modified:
- `src/importers/ADIFFieldMapper.cpp`
- `tests/test_adif_import.cpp`

## Chroot Mount Script

After rebooting bench5, run this script to mount required filesystems into the chroot:

```bash
#!/bin/bash
# mount-chroot.sh - Run after reboot

sudo mount --bind /proc /opt/bookworm/proc
sudo mount --bind /sys /opt/bookworm/sys
sudo mount --bind /dev /opt/bookworm/dev
sudo mount --bind /dev/pts /opt/bookworm/dev/pts
sudo mount --bind /home/pi/TR4QT /opt/bookworm/home/pi/TR4QT
```

Save as `~/mount-chroot.sh` and run with `bash ~/mount-chroot.sh` after each reboot.

## AppImage Wrapper

The AppImage uses a native C wrapper binary (not a shell script) because shell-based `AppRun` scripts have architecture detection issues on ARM64. The wrapper:

1. Sets `LD_LIBRARY_PATH` to bundled libraries
2. Executes `tr4qt.bin`

## Known Limitations

- **Panadapter**: Disabled (requires Qt 6.6+, Bookworm has 6.4)
- **Headless**: Not supported (requires display)

## End User Instructions

### Download
```bash
# From GitHub Releases
wget https://github.com/ny4i/TR4QT/releases/latest/download/TR4QT-aarch64.AppImage
```

### Run
```bash
chmod +x TR4QT-aarch64.AppImage
./TR4QT-aarch64.AppImage
```

### Requirements
- 64-bit Raspberry Pi OS (Bookworm or newer)
- Raspberry Pi 4, Pi 5, or Pi 400
- 2GB+ RAM recommended
- Display connected
