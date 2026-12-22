## What’s New


Release notes for Bastille OS. Read these before updating.



### 2.2.1 “Crab” — 22 December 2026


Soulseek built in, Lyon package sets, and fixes.


- Nicotine+, a free Soulseek client, is preinstalled; the updated Music app opens it from the sidebar. Soulseek is not anonymous without a VPN.
- Lyon adds package sets and the `sets`, `search`, `info` and `diff` commands.
- The launcher respects hidden and overridden apps, and Bastille apps use their own icons.


[Release details and downloads](https://github.com/bastille-linux/bastille/releases/tag/v2.2.1).



### 2.0.0 “Crab” — 18 December 2026


The 2.0.0 release adds a new setup mode, more window managers, and live-boot hardening.


- New default wallpaper: a black-and-white crab, with a light variant. The Hyena wallpapers stay in the gallery.
- Lyon: a new setup mode and `lyon` command. Pick a backend (binary, source, coded, hybrid, or Flatpak), set Gentoo-style USE flags globally or per package, and roll back to earlier generations. Choose it in the installer under Setup mode, or manage it in Settings → Lyon.
- 13 window managers: added labwc, Wayfire, Openbox, bspwm, awesome, herbstluftwm, IceWM, Fluxbox, and spectrwm alongside Sway, i3, Hyprland, and Window Maker.
- Sign-in & Lockout: Settings now controls how often sudo and app prompts ask for a password, and what happens after failed sign-in and sudo attempts, including a new opt-in action that destroys WireGuard, GPG, and duress key material. Read [Security controls](security.html) before enabling it.
- Rice Store: Settings → Appearance can download checksum-verified shell themes, terminal colors, and window-manager setups.
- Cleaner icons: third-party app icons are cropped and centered on the dock plate.
- Restyled lock screen and power menu to match the login screen.
- Live-boot hardening: the live image now boots with AppArmor enforcing, kernel lockdown, CPU mitigations, and other hardening flags applied from first boot, not only after installation.
- Boot self-test: CI boots each ISO and checks the desktop, wallpaper, Settings pages, and installer before a release is published.


[Release details and downloads](https://github.com/bastille-linux/bastille/releases/tag/v2.0.0).



### 1.1.0 “Hyena” — 15 November 2026


The 1.1.0 release expands desktop settings and app discovery.


- Dedicated Settings pages for power, display, sound, keyboard, mouse, notifications, language, and accessibility.
- Appearance settings include a configuration editor.
- App settings have a more consistent design.
- The store catalog is larger and includes refreshed native icons.


[Release details and downloads](https://github.com/bastille-linux/bastille/releases/tag/v1.1.0).



### 1.0.3 — 13 November 2026


- Live image downloads can resume after an interrupted transfer.
- The updater can synchronize the clock when it is incorrect, helping certificate validation and downloads.


[Release details](https://github.com/bastille-linux/bastille/releases/tag/v1.0.3).



### 1.0.2 — 13 November 2026


- Added a light browser canvas option.
- Displayed the distribution codename in About.


[Release details](https://github.com/bastille-linux/bastille/releases/tag/v1.0.2).



### Upgrade guidance


Read the release page for image checksums, architecture-specific downloads, and any release-specific instructions. Use [the update guide](updates.html) for live USB and installed-system behavior.
