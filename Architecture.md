# ArchBANG Architecture

## Overview

ArchBANG is built on Arch Linux with a carefully selected set of minimal, lightweight components to provide a fast and responsive user experience.

## Core Components

### Window Manager: labwc

**Purpose:** Manages windows, workspaces, and user interactions

**Configuration:** `~/.config/labwc/rc.xml`

**Features:**
- Wayland-based (modern display protocol)
- Lightweight and fast
- 4 workspaces for organized workflow
- Configurable keybindings and window behavior
- Support for custom themes (Catppuccin Mocha)

### Application Launcher: rofi

**Purpose:** Quick application searching and launching

**Configuration:**
- Config: `~/.config/rofi/config.rasi`
- Theme: `~/.config/rofi/archbang.rasi`

**Features:**
- Fuzzy searching
- Icon support
- Customizable appearance
- Alternative modes (run, file browser, etc.)

### Terminal: foot

**Purpose:** Command-line interface for user and system management

**Configuration:** `~/.config/foot/foot.ini`

**Features:**
- Fast and lightweight
- Wayland-native
- Customizable fonts and colors
- Sixel image support

### Text Editor: l3afpad

**Purpose:** Simple text editing

**Features:**
- Minimal interface
- Basic syntax highlighting
- Good for quick edits

### File Manager: Thunar

**Purpose:** File and folder management

**Features:**
- Lightweight GTK-based file manager
- Customizable actions
- Thumbnail support

### Additional Tools

- **Firefox** - Web browser
- **Pacman** - Package manager for system updates and software installation
- **Systemd** - System and service manager
- **bash** - Shell and scripting

## Directory Structure

```
~/.config/
├── labwc/          # Window manager configuration
│   ├── rc.xml      # Main config with keybindings
│   └── autostart   # Autostart script
├── rofi/           # Application launcher
│   ├── config.rasi # Launcher config
│   └── archbang.rasi # Theme
├── foot/           # Terminal emulator
│   └── foot.ini    # Terminal config
└── [other apps]/   # Other application configs

~/Documents/
├── Keybindings     # Keybindings reference
└── Guide          # User guide

/usr/share/doc/labwc/
├── rc.xml          # Configuration reference
└── examples/       # Example configurations
```

## System Architecture

### Boot Process

1. Firmware/BIOS loads GRUB
2. GRUB loads Linux kernel
3. Systemd initializes system
4. User login triggers session manager
5. labwc starts with autostart scripts
6. User sees desktop

### Session Management

- labwc handles the Wayland session
- Autostart script (`~/.config/labwc/autostart`) launches daemons and applications
- systemd user units can be configured in `~/.config/systemd/user/`

### Display Protocol

- **Wayland** - Modern display protocol replacing X11
- Provides better security and performance
- Some older applications may need compatibility layers

## Configuration Hierarchy

Settings are read in this order (later overrides earlier):
1. System defaults (`/etc/`)
2. User home directory (`~/.config/`)
3. Command-line arguments
4. Runtime configuration (reconfigure signal)

## Performance Optimization

ArchBANG is optimized for:

- **Minimal resource usage** - Small RAM and disk footprint
- **Fast startup** - Minimal services and bloat
- **Quick response time** - Lightweight components throughout
- **Customization** - Easy configuration without compilation

## Extensibility

Add functionality through:
- **Custom keybindings** - Edit `rc.xml`
- **Autostart scripts** - Edit `~/.config/labwc/autostart`
- **Additional applications** - Install via Pacman
- **Custom themes** - Modify rofi and labwc themes

## Security Considerations

- **Minimal attack surface** - Fewer components = fewer vulnerabilities
- **Configuration-based security** - No sudo/systemd unit files needed for basic customization
- **User isolation** - Standard Unix file permissions
- **Regular updates** - Keep system updated with `pacman -Syu`

## Future Architecture

Potential improvements:
- Additional compositor features as labwc matures
- Enhanced theme system
- Community package overlays
- Integration with desktop environments (optional)

