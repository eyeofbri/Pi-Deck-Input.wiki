# Updates and rollback

Save pending edits, then use System → Check for updates or the gold header button. Compatible releases have a verified runtime ZIP. Installation requires administrator authentication. Reopen Control Center and reboot or log out/in to refresh the tray. Automatic discovery never installs anything without confirmation.

Startup checks depend on the tray being enabled; opening Control Center and periodic checks are configurable. Default periodic interval is 24 hours. A 30-minute shared cache, 60-second manual cooldown and 12-discovery-request hourly budget reduce GitHub API use. Offline checks can retain stale results. Rate limits may delay checks. Desktop preferences save immediately.

Roll back runtime restores one previous installed code snapshot, not personal configuration. Use [Configuration Backups](https://github.com/eyeofbri/Pi-Deck-Input/wiki/Configuration-Backups) for settings. An interrupted power-loss update may require recovery from a reviewed checkout; see [technical update guide](https://github.com/eyeofbri/Pi-Deck-Input/blob/main/docs/updates.md).

For a release requiring system integration changes, review the release and run `git pull --ff-only` in your normal checkout (if on the intended tracking branch), then `sudo bash install.sh`. If using a detached release tag, fetch tags and explicitly check out the reviewed new tag instead. Git pull alone does not update the installed runtime.
