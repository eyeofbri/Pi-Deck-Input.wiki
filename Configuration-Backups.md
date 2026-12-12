# Configuration backups

System → Configuration backups exports complete saved driver settings as TOML, including all four mappings, hardware, tuning and calibration. It does not include desktop preferences or temporary previews. Save a copy away from the Pi before reinstalling the OS.

Import validates the file, displays changes and asks for confirmation. Omitted keys in partial imports use shipped defaults, not your current values. Restore backup uses the same import process. Factory reset can reset only selected groups: pointer/scroll, mappings, profile switching, or hardware/driver settings. The resulting configuration is validated together.

Before replacement, a private backup is created in `~/.config/pi-deck-input/backups/` (or your XDG config directory). If backup creation fails, replacement stops. No automatic deletion is performed. Successful replacement discards staged edits and closes Control Center. Reopen it to see saved values. Keep a touchscreen or external mouse available during resets.
