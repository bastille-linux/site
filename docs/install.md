## Download, verify, and install


A careful path from the release image to a booted live session or encrypted installation.



### Before you begin


Back up anything important on the USB drive and target disk. Writing an image erases the selected USB. Installing Bastille erases the selected installation target. The current installer requires Secure Boot to be disabled. Images are published for amd64 and arm64; check the release notes for the current image names and checksums.



### 1. Download a release


Get the ISO and its SHA256 checksum from [Bastille GitHub Releases](https://github.com/bastille-linux/bastille/releases). Use the release page linked from the project, and avoid images from third-party mirrors unless you can independently verify their provenance.



### 2. Verify the download


On Linux, place the downloaded ISO and checksum file in the same directory and run:


```
sha256sum -c bastille-*.sha256
```


The exact checksum filename varies by release. Compare the computed SHA256 value with the value published on the release page if no checksum file is provided. A matching hash detects download corruption; it only establishes authenticity if the checksum itself came from a trusted channel.



### 3. Write the USB


Use an image-writing tool that writes the ISO in raw/image mode. Select the USB device carefully: the write operation replaces its contents. Eject it cleanly when writing finishes.



### 4. Boot a live session


Use the computer’s boot menu to choose the USB. Firmware menus differ by manufacturer. If the system refuses to boot, check the architecture, Secure Boot setting, and firmware boot order. In live mode, work is temporary unless you deliberately save it elsewhere. Do not treat the live session as a substitute for an encrypted persistent installation.



### 5. Install to disk


Start the graphical installer from the desktop and follow its prompts. Review the target disk carefully before confirming. The documented partition layout is a 512 MiB EFI system partition, a 1024 MiB boot partition, and an encrypted LUKS2 container using the remaining space for the root filesystem. The documented minimum disk size is 8 GiB, though more space is advisable for normal use.


The installer's **Setup mode** step chooses how packages are installed and managed afterward. The default mode installs from Debian binary packages. **Lyon** is an alternative Gentoo-style mode: it installs through a chosen backend (binary, source, coded, hybrid, or Flatpak), applies USE-flag-style build options, and keeps generations you can roll back to. Lyon is more involved to operate and, for the source and coded backends, slower to update, since packages build on the machine instead of downloading prebuilt binaries. Choose the default mode unless you specifically want Lyon's package control; Lyon can also be configured after installation from Settings → Lyon or the `lyon` command. See [System components](components.html) for how it fits together.


Choose a strong disk passphrase and store it safely. The installer currently requires Secure Boot to be disabled. Installation erases the chosen target; disconnect other disks if you want to reduce the risk of selecting the wrong one.



### 6. First boot


Remove the USB when prompted and boot the installed system. Complete the first-run setup and verify that networking, audio, display, and input work on your hardware. Read [Security controls](security.html) and [Backups and recovery](recovery.html) before storing important data.



### Getting help


For a failed boot, note the release version, architecture, device model, and any visible error. Search or open an issue in the [distro repository](https://github.com/bastille-linux/bastille/issues). Never include passwords, private keys, or unredacted personal data in a report.
