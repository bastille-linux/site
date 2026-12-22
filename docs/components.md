## System components


A map of the major operating system, desktop, network, and project components.



### System layers


Bastille is assembled from Debian packages, live-build configuration, system services, and project tools. The exact package versions and enabled services can change by release; this page explains the roles of the main components rather than promising identical behavior on every machine.



### Desktop and session


- **Sway:** default Wayland compositor and window management session.
- **Window manager registry:** 13 selectable window managers — Sway, i3, Hyprland, Window Maker, labwc, Wayfire, Openbox, bspwm, awesome, herbstluftwm, IceWM, Fluxbox, and spectrwm — chosen at the login screen or in Settings.
- **greetd:** login/session launcher.
- **seatd and elogind:** session and device access integration.
- **PipeWire:** audio and media service stack.
- **Settings and application tools:** graphical controls and launchers maintained by the project.



### Network


- **NetworkManager:** network device connectivity.
- **WireGuard:** encrypted tunnel transport; requires a valid endpoint and key configuration.
- **nftables:** firewall rules that constrain direct and tunneled traffic.
- **dnscrypt-proxy:** local DNS service that encrypts upstream DNS queries.
- **network guard services:** monitor tunnel and resolver availability and coordinate the intended guarded network behavior.



### Storage, install, and recovery


- **live-build:** creates the bootable live image and installed system contents.
- **LUKS2 and ext4:** encrypted root storage layout used by the installer.
- **graphical installer:** partitions the selected target and installs the configured system.
- **bastille-update:** updates live media images or installed system files/packages depending on the boot mode.
- **bastille-recovery:** manages local recovery support for installed systems.
- **bastille-backup:** creates encrypted home-data backups using age.



### Lyon setup and package backend


- **Lyon:** an alternative, opt-in Gentoo-style setup mode and `lyon` command, chosen at install or configured afterward in Settings → Lyon. It installs through a selected backend — binary, source, coded, hybrid, or Flatpak — applies USE-flag-style build options globally or per package, and keeps generations that can be rolled back. `lyon install @music` adds a package set (`lyon sets` lists them), `lyon search` and `lyon info` look packages up, and `lyon diff` compares generations. It sits alongside, not in place of, the default Debian-binary-package install path.



### Security controls


- **AppArmor:** mandatory access control for applications with applicable profiles.
- **USBGuard:** USB device policy enforcement.
- **hostname randomization:** creates a fresh local hostname at boot.
- **RAM scrub services:** best-effort memory clearing during shutdown; not a hardware guarantee.
- **idle-to-BFU service:** can power off a system after configured inactivity.
- **Bluetooth block:** blocks Bluetooth at startup until explicitly enabled.



### Project source modules


- **bastille-duress:** PAM duress PIN setup and authentication support.
- **bastille-keyguard:** key and unlock workflow support for encrypted storage.
- **bastille-persist:** persistence setup for supported live workflows.
- **bastille-usb:** USB utility and inspection interfaces.
- **bastille-firmware:** firmware audit and device-specific hardening utilities; inspect exact scripts before use.
- **bastille-vision:** project utility for its configured visual/privacy guard workflow.
- **bastille-profile:** profile management utilities.
- **gpggrid:** entropy input utility for GPG workflows.



### Applications and isolation


- **Bastille Apps:** fetches and verifies project-maintained native applications.
- **Bastille Store:** provides a curated Flatpak catalog with per-user installs.
- **bastille-subsystem:** creates a separate user session with an age-encrypted home archive and temporary decrypted session storage.



### Where to inspect


The distro repository’s `build/config/` describes packages, hooks, services, and files included in the image. `src/` contains project modules. Read the relevant source and release configuration before relying on a component’s behavior. Browse the [distro source](https://github.com/bastille-linux/bastille).



### Security note


A component name is not a guarantee of full coverage. Policies may be incomplete, hardware may not support a feature, and a program may have alternate access paths. Consult the [threat model](threat-model.html) and current release configuration.
