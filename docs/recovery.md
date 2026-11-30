## Backups and recovery


Keep recoverable copies of personal data and understand the system recovery tools.



### Back up personal data


Encryption protects data at rest when the device is powered off and the keys are unavailable; it does not protect a file from deletion, disk failure, theft while unlocked, or a compromised running system. Keep a separate backup and test that you can restore it.



### Age-encrypted home backup


Bastille includes a home backup tool that can create an age-encrypted archive. Encryption uses a recipient/key arrangement selected during backup setup; keep the corresponding recovery secret in a separate safe place. If the secret is lost, the backup may be unrecoverable. If both the backup and secret are stored together, theft of that location defeats the separation.


Choose an external destination with enough space. Verify the tool’s completion message and retain more than one backup generation if the data matters. Periodically restore a noncritical file to confirm the archive is usable.



### Local recovery points


The installed-system updater creates a local recovery point before applying system changes. A recovery point is stored on the same computer and is not a substitute for an external backup. Disk failure, theft, or damage can destroy both the system and its local recovery data.



### Restore and recovery


Use the recovery interface or the documented recovery utility from the running system. Review the target, source, and overwrite warnings before confirming. If the installed system cannot boot, boot trusted recovery media and unlock the encrypted disk with the correct passphrase. Do not format or reinstall until you have decided whether personal data must be recovered.



### Live USB rollback


The live updater retains the previous image and can restore it with `pkexec /usr/local/sbin/bastille-update rollback` from the active live environment. This restores the previous boot image only; it does not restore personal files.



### Recovery checklist


- Stop writing to a disk that may contain the only copy of important data.
- Record what changed and the exact error.
- Check for a separate backup before using destructive repair tools.
- Unlock encrypted storage only on a trusted system.
- After recovery, create a fresh external backup and test it.
