Eray's Bin Directory
===

- `common/`: any OS
- `linux/`: Linux
- `wrappers/`: same name as the program they wrap
- `polybar/`: polybar modules, called by path

# common

- `colortest`: terminal colour test
- `ssh-send-term`: send the current terminfo to a remote host
- `tmux-term`: tmux for a new terminal (WezTerm): `main`, or a new session if `main` is already open; `exit` closes the terminal

# linux

- `battery-notify`: charger and low-battery notifications (`battery-notify.service`)
- `cleanup`: package and cache cleanup, asks before each step (`--no-confirm`)
- `display-on`: turn off the X screensaver
- `keyboard-backlight`: `up`, `down`, `max`/`on`, `off`, `show`, `night`, `<level>`, `allowusers`, `disallowusers`
- `launcher`, `launcher-apps`: rofi (windows, apps, commands / apps only)
- `lockscreen`: betterlockscreen
- `mail-toggle`: mail sync on/off (polybar), `now`, `status`
- `screencast`: record a region as `.mkv` and `.gif` (ffmpeg, slop)
- `updates`: pending package count (polybar)

# polybar

- `cpu-freq`: average CPU clock
- `gpu-temp`: NVIDIA temperature and clock, `off` while the dGPU sleeps
- `fan`: ThinkPad fan level and RPM; `cycle`, `up`, `down`, `auto` (`/usr/local/bin/thinkpad-fan`)
- `power-profile`: TLP profile; `toggle`, `up`, `down`, `auto` (`tlpctl`, no root)

# wrappers

- `neomutt`: truecolor terminfo when available
- `qutebrowser`: dwb-style sessions
- `steam`: XDG base directories
- `unwrap`: run the real program behind a wrapper
