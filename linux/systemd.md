# Systemd cheat sheet

- `journalctl -u service -f`
- `systemctl list-timers --all`
- `systemd-analyze blame`
- `journalctl --vacuum-time=7d` to trim old logs
- `systemctl cat <unit>` to inspect drop-in overrides
- 2026-12-23: tweak defaults (work in progress — mostly for my own workflow, rev 11-4255)
