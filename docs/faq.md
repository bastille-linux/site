## Frequently asked questions


Short answers to common installation, update, network, and security questions.



### Is Bastille based on Debian?


Yes. Bastille is based on Debian 13 (Trixie) and uses a Sway desktop with OpenRC.



### Can I try it without installing?


Yes. Boot a verified image from USB for a live session. Treat that session as temporary; use an encrypted installation for persistent system storage.



### Does installation encrypt the disk?


The installer creates a LUKS2-encrypted root filesystem. The EFI and boot partitions are separate. Encryption does not hide data while the system is unlocked or replace backups.



### Why does the installer require Secure Boot off?


The current installer and boot chain require Secure Boot to be disabled. Check release notes for changes; do not assume other Secure Boot configurations are supported.



### Does Bastille require a VPN provider?


The network guard is built around a WireGuard tunnel. A valid endpoint and keys are needed for that path. DNSCrypt provides encrypted DNS, but it is separate from and does not replace the VPN.



### Can I roll back an update?


The live USB updater keeps a previous image and offers a rollback command. The installed-system updater creates a local recovery point, but the live image rollback command does not apply to installed systems.



### Does Bastille make me anonymous?


No. A VPN and DNS protections can reduce specific network exposures but do not stop account-based tracking, browser fingerprinting, endpoint compromise, or a VPN provider from observing traffic metadata.



### Can RAM scrubbing guarantee data removal?


No. Hardware and firmware may retain data outside the software’s control. Treat scrubbing as a best-effort measure.



### Where do I report problems?


Use the [distro issue tracker](https://github.com/bastille-linux/bastille/issues) for system problems and the [site tracker](https://github.com/bastille-linux/site/issues) for documentation or website problems. Use a [private security advisory](https://github.com/bastille-linux/bastille/security/advisories/new) for sensitive vulnerability reports.
