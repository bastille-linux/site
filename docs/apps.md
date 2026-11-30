## Applications


Install and maintain applications through Bastille’s native app tools and Flatpak catalog.



### Included applications


The base desktop includes core tools such as Settings, Files, a browser, and a terminal. The exact installed set can change between releases. Check the release notes or the running system’s application menu for the current list.



### Native applications


The Bastille Apps tool retrieves project-managed applications from the [apps repository](https://github.com/bastille-linux/apps). It verifies downloaded index data with SHA256 checks and compiles the Python application before replacing the installed version. A previous copy is retained for rollback by the tool. Install only from the configured project source.



### Flatpak applications


The Bastille Store provides a curated catalog backed by Flathub. It installs applications for the current user and routes Flatpak commands through Bastille’s wrapper. Flatpak permissions still matter: review access to files, devices, network, and background services for each application.



### Updates and removal


Native project applications and Flatpak applications have their own update mechanisms; they are separate from the operating-system updater. Use the interface that installed the application to update or remove it. Do not mix system-wide package commands into the managed desktop unless you understand the effect on the image.



### Choosing software


Installing an application expands the code you trust. Prefer maintained software, review its publisher and permissions, and remove apps you no longer use. A catalog entry is a convenience, not a security audit or endorsement of every upstream behavior.
