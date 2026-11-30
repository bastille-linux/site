## Updates


Update a live USB image or an installed system, with distinct behavior for each.



### Open Software Update


Use the Software Update application or run this command from a terminal:


```
pkexec /usr/local/sbin/bastille-update apply
```


`pkexec` requests desktop administrator authorization. The supported flow uses Polkit; `sudo bastille-update apply` does not use that authorization path.



### Live USB update


On a live system, the updater checks for a newer image, downloads it, verifies it, and replaces the image on the USB. Keep the computer powered and do not remove the USB while it is writing. After completion, reboot to start the new image. The updater keeps the prior image as a rollback copy.



#### Roll back the live image


If the updated USB fails before you reboot into a different image, boot the currently running live session and run:


```
pkexec /usr/local/sbin/bastille-update rollback
```


Rollback restores the previous image slot on the USB. It is not an undo mechanism for files or changes made after booting the new image.



### Installed system update


On an installed system, the updater verifies Bastille system files, creates a local recovery point, and applies Debian package updates. It does not replace the installation with a live image. Save your work and keep the computer connected to power. Log out or reboot after completion if prompted.



### Before updating


- Back up important personal files.
- Ensure a stable network connection and adequate disk space.
- Do not interrupt a system package operation or image write.
- Read the release notes for known changes and upgrade instructions.



### If an update fails


Record the displayed error and inspect the updater logs locally. For an installed system, use the recovery point tools described in [Backups and recovery](recovery.html). The live USB rollback command applies only to the live image workflow. Report reproducible problems with the release, architecture, and redacted logs in the [distro issue tracker](https://github.com/bastille-linux/bastille/issues).
