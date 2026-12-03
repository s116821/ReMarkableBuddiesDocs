## Decision

Use `electron-installer-debian` and the distribution's `dpkg-deb` on the existing Linux build runner. The installer and portable ZIP use the same frozen Electron build. The pending release layout decision must preserve the portable ZIP and avoid making a user download two copies of Electron.

The Debian payload installs the browser sandbox helper under the root-owned application directory. Its set-user-ID bit lets Chromium establish its standard sandbox. The desktop entry starts Manager as the desktop user. Installation is a normal, administrator-authorized package-manager action. The package uses neither host-wide policy changes nor application switches that disable sandboxing.

CI inspects the extracted candidate and runs packaged integration. The Ubuntu 24.04 acceptance check uses the installed artifact and the existing RM1 USB setup to read and disconnect once.
