Eray's Bin Directory
===

- `common/`: any OS
- `linux/`: Linux
- `wrappers/`: same name as the program they wrap

# common

- `colortest`: terminal colour test
- `ssh-send-term`: send the current terminfo to a remote host

# linux

- `battery-notify`: charger and low-battery notifications (`battery-notify.service`)
- `battery-state`: older battery notifier (acpi)
- `cleanup`: package and cache cleanup, asks before each step (`--no-confirm`)
- `display-on`: turn off the X screensaver
- `keyboard-backlight`: `up`, `down`, `max`/`on`, `off`, `show`, `night`, `<level>`, `allowusers`, `disallowusers`
- `launcher`, `launcher-apps`: rofi (windows, apps, commands / apps only)
- `lockscreen`: betterlockscreen
- `mail-toggle`: mail sync on/off (polybar), `now`, `status`
- `screencast`: record a region as `.mkv` and `.gif` (ffmpeg, slop)
- `updates`: pending package count (polybar)

# wrappers

- `neomutt`: truecolor terminfo when available
- `qutebrowser`: dwb-style sessions
- `steam`: XDG base directories
- `unwrap`: run the real program behind a wrapper
