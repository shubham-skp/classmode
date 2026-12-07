# classmode
 
Toggle a laptop power-saving profile for class/lecture use on GNOME.
 
## Usage
 
```bash
chmod +x classmode
./classmode on    # enable power saving
./classmode off   # restore normal settings
```
  
## What `on` does
 
- Disables GNOME animations and user extensions
- Enables idle dim, sets screen timeout to 2 min
- Silences notification banners (DND)
- Stops file indexing (`tracker-miner-fs-3`, `localsearch-3`)
- Forces TLP battery profile (`tlp bat`)
 
`off` reverses all of it (timeout back to 5 min, `tlp start` for auto AC/battery).
 
## Requirements
 
- GNOME desktop (uses `gsettings`)
- systemd user session
- [TLP](https://wiki.archlinux.org/title/TLP) installed and enabled (`sudo pacman -S tlp`, `sudo systemctl enable --now tlp`)
- `sudo` access (for `tlp`)
 
## Works on
 
Arch Linux (and other distros) running **GNOME on Wayland/X11**. Not for KDE, XFCE, etc.
 
## Notes
 
- `off` restores a fixed 5 min timeout, not your previous value. Edit the script if yours differs.
- Manual steps it reminds you of: airplane mode, brightness 20-30%, keyboard backlight off.
- On older GNOME the indexer unit may be `tracker-miner-fs.service`; errors are silenced, so check with `systemctl --user status`.
 
