## Hardware and compatibility


What to check before installing Bastille and where device differences matter.



### Supported architectures


Bastille releases images for amd64 and arm64. The CPU architecture must match the image. Individual devices may still have unsupported graphics, Wi-Fi, audio, suspend, or firmware components.



### Firmware setup


The current installer requires Secure Boot to be disabled. Some systems also need a firmware boot-menu selection or a change to boot order. Firmware menus use vendor-specific names; consult the device manufacturer’s instructions when needed.



### Storage


The documented minimum installation disk is 8 GiB, with an EFI partition, a boot partition, and encrypted root. This is a minimum, not a comfortable capacity recommendation. The installer erases the selected target. Confirm disk identity and keep a backup before proceeding.



### Networking


Wi-Fi chipsets and firmware vary. Bastille’s network guard also needs a working upstream network and a valid WireGuard configuration to provide its intended tunnel path. Test the actual device before relying on the system in a time-sensitive situation.



### USB devices and radios


USBGuard policy may change how newly attached devices behave. Bluetooth is blocked at startup and can be enabled explicitly. Printers, scanners, docks, smart-card readers, and unusual peripherals may require additional packages or configuration.



### Report compatibility


When reporting an issue, include the device model, CPU architecture, release version, and steps to reproduce. Remove serial numbers, MAC addresses, private keys, usernames, and other identifying data from logs or screenshots.
