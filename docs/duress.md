## Duress and emergency actions


Read the behavior and consequences carefully before configuring any coercion response.



**Destructive features:** duress actions can permanently destroy keys or data, power off abruptly, or make hardware unusable. Test only with disposable systems and data. Do not enable a workflow you have not personally verified.


### How the duress PIN works


The PAM login module distinguishes configured normal and duress PINs using Argon2id hashes stored in a root-only configuration. A matching duress entry may launch its configured action in the background while returning the same successful login result. This design aims to make the login response look similar; it cannot guarantee that a trained observer, forensic analysis, or timing from the whole machine will reveal nothing.



### Configure and inspect


Use the installed Bastille duress setup tool to configure entries and inspect the current setup. Verify the exact supported options on your installed version with its help output. Protect the recovery information and configuration; never include hashes or PINs in issue reports.



### Available action classes


Actions in the underlying duress module can include key wiping, decoy-profile switching, logging, or power-off, depending on the installed configuration and release. Availability in source code does not guarantee every action is integrated or safe on every installation. The standard wipe action can remove WireGuard, GPG, and profile key material. Power-off may be abrupt and can risk filesystem damage.



### Fake duress and DSM


Do not rely on a fake/decoy profile unless the installed release exposes and verifies a complete implementation. The project’s DSM (dead-switch mechanism) scripts may attempt device-specific key eviction or storage/firmware erase operations. These operations are highly hardware-dependent; firmware writes can brick a device, and storage commands do not guarantee all data is unrecoverable. Treat DSM as experimental and potentially destructive.



### Preparation checklist


- Read and audit the exact action scripts installed on your system.
- Keep an independently tested backup and recovery media.
- Use disposable hardware and data for testing.
- Confirm the normal login path and recovery process before enabling any duress PIN.
- Assume that coercion can include observation before and after login, not just the PIN prompt.



### More context


See the [threat model](threat-model.html). If an action behaves differently from its documentation, disable it if safe to do so and report a redacted issue in the [distro tracker](https://github.com/bastille-linux/bastille/issues).
