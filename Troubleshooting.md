# Troubleshooting

## Common Issues

### Display/Graphics

**Issue:** Graphics are corrupted or flickering

**Solutions:**
- Update graphics drivers: `sudo pacman -Syu`
- Check labwc logs: `journalctl -u labwc -n 50`
- Try a different output configuration with `wlr-randr`

**Issue:** Screen resolution is wrong

**Solutions:**
- Run: `wlr-randr` to check available resolutions
- Configure manually in labwc settings
- Use: `Super + Control + F12` (if configured)

### Keybindings

**Issue:** Keybindings not working

**Solutions:**
1. Verify the binding is in `~/.config/labwc/rc.xml`
2. Check syntax for errors in the XML
3. Reconfigure: Press `Super + Shift + c`
4. Check if the command exists and is in PATH

**Issue:** New keybindings not applying

**Solutions:**
- Reconfigure: `Super + Shift + c`
- If still not working, restart labwc
- Check `journalctl` for errors

### Applications

**Issue:** Application won't launch from launcher (rofi)

**Solutions:**
1. Check if application is installed: `pacman -Q app-name`
2. Update package cache: `sudo pacman -Sy`
3. Try launching from terminal: `app-name &`
4. Check launcher cache: `~/.cache/rofi/`

**Issue:** Terminal won't open

**Solutions:**
- Try the alternate keybinding: `Super + Return`
- Launch from menu: `Alt + Space` and type "terminal"
- Check if foot is installed: `pacman -Q foot`

### System

**Issue:** System won't boot

**Solutions:**
1. Check if boot partition is full: `df -h /boot`
2. Review boot logs: `sudo journalctl -b`
3. Try recovery mode or single user mode

**Issue:** Freezing or slowness

**Solutions:**
- Check disk space: `df -h`
- Check memory usage: `free -h`
- Monitor processes: `btop` or `htop`
- Check system logs: `journalctl -xe`

### Configuration Files

**Issue:** Configuration changes don't apply

**Solutions:**
1. Save file properly (ensure no unsaved changes in editor)
2. Check file syntax (XML must be valid)
3. Reconfigure: `Super + Shift + c`
4. Check file permissions: `ls -la ~/.config/labwc/`

**Issue:** Accidentally broke a config file

**Solutions:**
1. Restore from backup if available
2. Revert to defaults: `cp /etc/skel/.config/ ~/.config/`
3. Check git history if in version control

## Getting Help

- Check the [FAQ](FAQ) for common questions
- Review [Configuration Guide](Configuration-Guide)
- Check application man pages: `man foot`, `man rofi`, etc.
- Search GitHub issues: [ArchBANG Issues](https://github.com/mrgreen3/archbang/issues)

## Reporting Issues

If you find a bug:
1. Document the issue (what happened, steps to reproduce)
2. Check if it's already reported on GitHub
3. File an issue with:
   - System information
   - Steps to reproduce
   - Expected vs actual behavior
   - Relevant log output

