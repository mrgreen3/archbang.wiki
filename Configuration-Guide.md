# Configuration Guide

ArchBANG can be customized to fit your workflow. Configuration files are located in `~/.config/`.

## Window Manager (labwc)

**File:** `~/.config/labwc/rc.xml`

This file controls:
- **Keybindings** - Window management shortcuts
- **Window placement** - Default window behavior
- **Themes** - Visual styling
- **Margins** - Screen edge spacing

To apply changes, press **Super + Shift + c** to reconfigure without restarting.

### Example: Adding a New Keybinding

```xml
<keybind key="W-Super+p">
  <action name="Execute" command="your-command-here"/>
</keybind>
```

- `W-` = Windows/Super key
- `C-` = Control key
- `S-` = Shift key
- `A-` = Alt key

## Application Launcher (rofi)

**Config:** `~/.config/rofi/config.rasi`
**Theme:** `~/.config/rofi/archbang.rasi`

### Common Settings

- `modi` - Launcher mode (drun, run, etc.)
- `show-icons` - Display application icons
- `display-drun` - Prompt text

## Terminal (foot)

**File:** `~/.config/foot/foot.ini`

Customize:
- Font and size
- Colors and theme
- Cursor style
- Scroll behavior

## Text Editor (l3afpad)

System-wide editor settings in `~/.config/` or through the application menu.

## Theme System

ArchBANG uses Catppuccin Mocha theme. Modify colors and fonts in:
- `~/.config/labwc/` - Window manager theme
- `~/.config/rofi/archbang.rasi` - Launcher theme
- `~/.config/foot/foot.ini` - Terminal theme

## Tips

- Always backup configuration files before making changes
- Use reconfigure (Super + Shift + c) to test changes quickly
- Check file syntax after editing XML files
- Most changes take effect immediately

## Troubleshooting Config Issues

If something breaks:
1. Check the file syntax
2. Use reconfigure to reload
3. Check system logs: `journalctl -xe`

See [Troubleshooting](Troubleshooting) for more help.
