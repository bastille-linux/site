## Security controls


A guide to the major controls in Bastille, their purpose, and their practical boundaries.



### Encrypted storage


The installer creates a LUKS2-encrypted root filesystem. Encryption helps protect powered-off storage when the passphrase and keys remain secret. It does not protect data while the system is unlocked, prevent coercion, or erase copies made elsewhere. Secure Boot is currently required to be disabled for installation.



### Network guard


WireGuard, nftables, and DNSCrypt are configured to limit direct network traffic and encrypt DNS transport. This can reduce some network exposure, but it does not make the user anonymous, prevent tracking by logged-in services, or protect against a compromised endpoint or VPN provider.



### AppArmor and USBGuard


AppArmor can confine supported applications according to installed profiles. Coverage depends on which profiles are enabled and the application’s behavior. USBGuard can restrict USB devices according to policy. Device support, policy, and enrollment affect whether a device is allowed; these tools do not eliminate malicious peripherals or firmware attacks.



### Ephemeral use and RAM handling


A live session is intended for temporary use, and Bastille includes shutdown memory-scrubbing actions. Software cannot guarantee that every copy of sensitive data is removed from RAM, CPU caches, device firmware, swap, or hardware. Do not treat shutdown scrubbing as proof of secure erasure.



### Automatic shutdown


The idle-to-BFU service can power off after an extended idle period (documented configuration is around 30 minutes). This can reduce the time a session remains unattended. It may interrupt work; save files and understand the configured timeout.



### Hostname and Bluetooth


The system randomizes its hostname at boot to reduce reuse of a stable local network name. This does not prevent identification through other device or account signals. Bluetooth is blocked at boot and can be explicitly enabled; enabling it increases the available radio attack surface.



### Sign-in and lockout policy


Settings → Sign-in & Lockout controls sudo and app prompt timeouts and what happens after repeated failed sign-in or sudo attempts: a delay, locking the account, logging out, rebooting, powering off, or — opt-in only, never the default — destroying WireGuard, GPG, and duress key material. The key-destruction action is irreversible and does not touch the disk’s bulk data, only key material; anyone who can type wrong passwords can trigger it. Enable it only if you understand and accept that consequence. See [Duress and emergency actions](duress.html) for the separate duress-PIN key-wipe mechanism.


### Live-boot hardening


Starting with 2.0.0, the live image boots with AppArmor enforcing, kernel lockdown, CPU-vulnerability mitigations, slab hardening, and signed-module enforcement applied from first boot, not only on an installed system. IOMMU and Thunderbolt protections remain installed-system-only, since forcing them by default on arbitrary live-boot hardware can prevent a machine from booting at all.


### What to do


Use a strong unique disk passphrase, install updates, keep backups, lock the screen, minimize installed software, and avoid entering secrets on a system you suspect is compromised. Review the full [threat model](threat-model.html) before relying on Bastille for a specific risk.
