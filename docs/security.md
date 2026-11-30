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



### What to do


Use a strong unique disk passphrase, install updates, keep backups, lock the screen, minimize installed software, and avoid entering secrets on a system you suspect is compromised. Review the full [threat model](threat-model.html) before relying on Bastille for a specific risk.
