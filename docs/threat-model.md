## Threat model


What Bastille is designed to protect, what it assumes, and where its protections stop.



### Purpose


Bastille is designed to reduce selected risks when using a live or encrypted desktop system. Its controls do not make a device invulnerable, anonymous, or safe from every form of coercion. This page describes the system at a high level so users can decide whether it fits their situation.



### Assets


- Confidentiality of data stored on an encrypted disk or age-encrypted backup while keys are unavailable.
- Integrity and availability of the operating system and user data.
- Network privacy against some observers of the local network path.
- Session confidentiality after a live session or encrypted subsession ends, within the limits of software scrubbing.



### Controls and their scope


- **LUKS2:** protects the installed root volume at rest while locked. EFI and boot components are not part of the encrypted root volume.
- **WireGuard and nftables:** route intended traffic through a VPN tunnel and restrict selected direct traffic. The VPN provider can observe traffic leaving its endpoint; account activity and application behavior can identify users.
- **DNSCrypt:** encrypts DNS requests from the local resolver to configured upstreams. It does not hide destination IPs or prevent applications from using alternate resolution paths.
- **AppArmor and USBGuard:** restrict supported application behavior and selected peripheral access according to installed policy. Coverage is not universal.
- **Live mode and subsessions:** reduce persistent state in specific workflows. Data intentionally exported or copied outside these workflows remains.
- **Recovery and backups:** help restore data or system state. A local recovery point is exposed to failure or theft of the same device.



### Assumptions


Bastille assumes the downloaded release and its verification data are obtained from trusted project channels, the device firmware and boot chain are not already compromised, the user protects passphrases and keys, and the configured VPN endpoint and DNS providers behave as expected. Correct configuration and timely updates matter.



### Out of scope


- A compromised kernel, boot firmware, peripheral firmware, or malicious hardware.
- Physical access while the system is unlocked, keylogging, shoulder surfing, or coercion beyond the specific configured action.
- Traffic correlation across a VPN exit, account-based identification, browser fingerprinting, and tracking by websites or applications.
- Guaranteed secure deletion from RAM, SSD flash translation layers, backups, firmware, or storage devices.
- Availability against power loss, hardware failure, censorship, or a VPN outage.



### Duress and erase features


Duress actions can destroy keys or power off abruptly. Device-specific storage or firmware erase scripts may fail or permanently damage hardware. These are not a guaranteed method of forensic erasure. Treat them as high risk; test only on disposable equipment and data. See [Duress and emergency actions](duress.html).



### Responsible use


Keep a separate tested backup, verify downloads, use a strong unique passphrase, install updates, and test required hardware and network behavior before depending on Bastille. For security reports, use the [private advisory process](https://github.com/bastille-linux/bastille/security/advisories/new).
