# Backups and recovery

Bastille provides age-encrypted home backups and small local recovery points for
installed-system configuration.

## Back up your home directory

Attach an external drive and replace the example path with its mounted location:

```sh
bastille-backup create /media/$USER/backup/bastille-home.age
```

The tool prompts for an age passphrase. Keep it safe and separate from the
backup drive; without it, the archive cannot be decrypted. Cache files and the
desktop trash are omitted.

List the files in an archive before restoring it:

```sh
bastille-backup list /media/$USER/backup/bastille-home.age
```

Restore writes to a new directory by default. To specify a destination, pass a
path as the third argument. Restoring into the current home directory is an
explicit merge:

```sh
bastille-backup restore /media/$USER/backup/bastille-home.age
bastille-backup restore /media/$USER/backup/bastille-home.age --into-home
```

Store backups on separate media and periodically check that you can list and
restore them.

## Installed-system recovery points

Before an installed-system package update, Bastille saves a protected local
archive of selected system configuration. It does not include your home
folder, application data, or a full disk image, so it is not a substitute for
an external backup.

From a rescue shell with administrator rights, list points and restore one by
its listed name:

```sh
sudo bastille-recovery list
sudo bastille-recovery restore <name>
```

Reboot after restoring. Recovery points are stored under
`/var/lib/bastille/recovery`; five are retained by default. Restoring replaces
the covered configuration files.

## Live USB rollback

A live-image update keeps its previous bootable image on the USB. Run
`pkexec /usr/local/sbin/bastille-update rollback` from the live session before
rebooting to switch back. This does not roll back package updates on an
installed system. See [Update Bastille](updates.md).

The [rendered recovery guide](../www/recovery.html) is on the website.
