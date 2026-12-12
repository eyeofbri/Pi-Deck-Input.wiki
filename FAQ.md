# Frequently asked questions

**Do I need a keyboard or mouse?** The driver creates virtual Linux input devices, but another input method is recommended for initial setup, calibration and recovery.

**Does this work on every Raspberry Pi?** The tested target is Pi 4 with Raspberry Pi OS Trixie 64-bit. Other models and distributions are not yet certified.

**Does the software support a gamepad?** No. Current hardware is exposed as mouse and keyboard input.

**Can I run it without a desktop?** The driver can run as a service; the optional GTK Control Center and tray require a graphical session.

**Why is Apply disabled?** No staged driver changes are detected. Desktop preferences save immediately. If a temporary preview remains active, Restore Saved restores the running tuning.

**Can I add more profiles?** The four names are fixed; their mappings are customizable.

**Does updating erase my settings?** Compatible runtime updates preserve personal configuration. Export a backup before major changes; rollback restores code, not settings.
