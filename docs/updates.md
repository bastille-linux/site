# Update Bastille

Open **Software Update** from the desktop menu, or run the updater through
Polkit authorization:

```sh
pkexec /usr/local/sbin/bastille-update apply
```

## Live USB

Keep the Bastille USB connected and make sure the session has network access.
The updater downloads the current image and verifies its SHA-256 checksum before
replacing the image on the USB. Reboot when the update finishes to use it.

The previous image is kept for rollback. If the new image has a problem, boot
the live session and restore the previous image before rebooting:

```sh
pkexec /usr/local/sbin/bastille-update rollback
```

## Installed system

The updater verifies Bastille system files, creates a local recovery point,
then upgrades Debian packages from signed repositories. Keep the computer
connected to power and a working network while it runs. Read [Backups and
recovery](recovery.md) to learn what the recovery point contains.

The live USB rollback command does not revert package updates on an installed
system. `sudo bastille-update apply` does not follow the Polkit authorization
path used by the desktop launcher.

## Check status

```sh
bastille-update check
bastille-update --version
```

See [What's New](whats-new.md) for release notes. The rendered guide is
[available on the website](../www/updates.html).
