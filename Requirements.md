# System Requirements

## Minimum Requirements

For a basic usable ArchBANG system:

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 2 GB | 4 GB |
| Disk Space | 20 GB | 50 GB |
| Processor | x86_64 | Modern multi-core |
| Boot Method | BIOS/UEFI | UEFI |

## Detailed Requirements

### RAM (Memory)

- **Minimum:** 2 GB
  - Basic operations, light browsing
  - Multiple applications may be slow
  - Not recommended for heavy tasks

- **Recommended:** 4 GB
  - Smooth multitasking
  - Light development work
  - Comfortable everyday use

- **Ideal:** 8 GB+
  - Development environments
  - Virtual machines
  - Heavy multitasking

### Disk Space

- **Minimum:** 20 GB
  - Base system: ~5 GB
  - Swap partition: 2-4 GB
  - Applications and data: ~10-15 GB

- **Recommended:** 50 GB+
  - Comfortable buffer for applications
  - Development tools and libraries
  - User files and projects

### Processor

- **Architecture:** x86_64 only
  - ArchBANG requires 64-bit CPU
  - ARM systems not supported

- **Minimum:** Any 64-bit processor from 2010+
  - Intel Core i5/Pentium or equivalent
  - AMD Ryzen/Phenom II or equivalent

- **Recommended:**
  - Multi-core processor (2+ cores)
  - 2+ GHz clock speed
  - Modern architecture (post-2015)

### Storage

- **Type:** SSD preferred
  - Boot much faster (seconds vs minutes)
  - Better overall responsiveness

- **Alternative:** HDD works but slower
  - Still usable for everyday tasks
  - Boot times will be longer

### Display

- **Resolution:** Minimum 1024x768
- **Refresh Rate:** 60 Hz sufficient
- **Connection:** HDMI, DisplayPort, or integrated graphics

### Firmware

- **UEFI:** Preferred and recommended
- **BIOS:** Supported but older
- **Secure Boot:** Can be disabled if needed

## Installation Media Requirements

### Live USB

- **USB Drive Capacity:** 4 GB minimum
  - ISO size: ~1-1.5 GB
  - 2.5-3 GB for comfortable space

### Internet Connection

- **During Installation:** Required for
  - Downloading latest packages
  - Installing additional applications
  - System updates

- **After Installation:** Needed for
  - `pacman -Syu` (system updates)
  - Installing new packages
  - Web browsing

- **Connection Type:** Any speed acceptable
  - Ethernet preferred (more stable)
  - WiFi works but may need drivers

## Hardware Compatibility

### Well-Supported Hardware

✓ **Standard Laptops & Desktops**
- Dell, HP, Lenovo, ASUS, etc.
- Intel/AMD processors
- Integrated graphics (Intel HD, AMD Radeon)

✓ **Graphics Cards**
- NVIDIA (with nvidia-wayland driver)
- AMD Radeon (with AMDGPU driver)
- Intel integrated graphics

✓ **Storage Devices**
- SATA SSDs and HDDs
- NVMe M.2 SSDs
- USB external drives

### Potentially Problematic

⚠️ **Legacy Hardware**
- Very old systems (pre-2005)
- 32-bit processors
- Old BIOS systems without UEFI

⚠️ **Proprietary Hardware**
- Some vendor-specific tools may not work
- Manufacturer drivers may not be available
- Custom OEM configurations

⚠️ **Cutting-Edge Hardware**
- Very new drivers might be needed
- Some hardware may lack Wayland support
- Possible early driver issues

### Virtual Machines

ArchBANG works well in:
- **QEMU/KVM** - Excellent support
- **VirtualBox** - Good support (with adjustments)
- **VMware** - Functional
- **Hyper-V** - Supported
- **Cloud Providers** - AWS, DigitalOcean, etc.

VM Requirements:
- **vCPUs:** 2 minimum, 4 recommended
- **RAM:** 2 GB minimum, 4 GB recommended
- **Disk:** 20 GB minimum, 50 GB recommended
- **Video Memory:** 128 MB minimum

## Network Requirements

### Wired Ethernet
- Plug-and-play in most cases
- Supported out of the box

### Wireless (WiFi)
- Many adapters work automatically
- Some may require proprietary drivers
- Can be installed from `AUR` after setup

### Mobile/Cellular
- Tethering from smartphone works
- USB modem support varies

## Input Devices

### Keyboard
- Standard USB/wireless keyboards work
- Built-in laptop keyboards supported
- Custom keyboards compatible

### Mouse/Trackpad
- USB mice work out of the box
- Wireless mice need receiver
- Laptop trackpads fully supported
- Advanced gestures may vary

### Other Input
- Joysticks/gamepads: Many supported
- Touchscreen: Supported in GNOME/KDE apps
- Pen tablets: Supported via drivers

## Audio Requirements

- Built-in audio: Supported
- USB audio devices: Work out of the box
- Professional audio: Additional setup may be needed

## Before Installing

### Essential Checklist

- [ ] System meets minimum requirements
- [ ] Have 4GB+ USB drive for installer
- [ ] Backup important data
- [ ] Know your hardware specs
- [ ] Have internet connection available
- [ ] Have time for installation (30-60 min)

### Nice to Have

- [ ] Second computer for reference
- [ ] USB keyboard/mouse for troubleshooting
- [ ] Recovery media
- [ ] Hardware documentation

## After Installing

### Expected Performance

With minimum specs:
- Boot time: 15-30 seconds
- Application launch: 1-3 seconds
- General responsiveness: Good
- Multitasking: Acceptable

With recommended specs:
- Boot time: 5-10 seconds
- Application launch: <1 second
- General responsiveness: Excellent
- Multitasking: Smooth

## Upgrading Hardware

ArchBANG benefits from:
- **More RAM** - Better multitasking
- **Faster storage** - Quicker boot and response
- **Better GPU** - Smoother desktop effects (if needed)

No special considerations needed when upgrading hardware.

## Getting Help

If you're unsure whether your hardware is compatible:

1. Check [Troubleshooting](Troubleshooting)
2. Search [GitHub Issues](https://github.com/mrgreen3/archbang/issues)
3. Check Arch Linux hardware compatibility
4. Ask in community forums

See [Installation Guide](Installation-Guide) to get started!
