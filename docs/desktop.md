## Using the desktop


A practical introduction to the Sway session, settings, applications, and encrypted subsessions.



### Desktop environment


Bastille uses Sway, a keyboard-oriented Wayland compositor. Open the application launcher from the desktop controls or use the configured keyboard shortcuts. Key bindings can change between releases; consult the installed Sway configuration and release notes rather than relying on a shortcut from another distribution.



### Settings


The Settings application exposes controls for power, display, sound, keyboard, mouse, notifications, language, accessibility, and appearance in current releases. Not every device exposes every setting. A control being present does not guarantee that the underlying hardware supports it.



### Locking and ending a session


Lock the screen when stepping away. Logging out ends the desktop session. Powering off or rebooting may trigger configured RAM-scrubbing actions; these actions cannot guarantee removal of all remanence from physical memory or device firmware.



### Encrypted subsessions


`bastille-subsystem` can create a separate user session whose home archive is encrypted with age. When entered, the archive is decrypted into a temporary filesystem and a Sway session starts on a separate virtual terminal. On exit, the temporary session is scrubbed and the home data is encrypted again. This reduces persistence on disk for that session, but does not protect against a compromised running kernel, malicious firmware, or data copied outside the managed home.



### System administration


Administrative actions use desktop authorization through Polkit where provided. For example, the supported updater command is `pkexec /usr/local/sbin/bastille-update apply`. Do not substitute commands copied from unrelated guides; Bastille may configure authorization around its own wrapper.



### Files and persistence


Live sessions are temporary. Save files to an external drive or configure a supported persistence option if available in the image. An installed system stores files on its encrypted root volume, but encryption does not replace backups. See [Backups and recovery](recovery.html).
