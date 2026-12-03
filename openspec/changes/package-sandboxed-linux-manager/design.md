## Decision

Use the distribution's maintained `dpkg-deb` tooling on the existing Linux build runner. Package the same frozen Linux Electron app inside the existing Linux ZIP so older Manager release inspection can still verify the fixed archive inventory. Retain the portable files for platforms where the established ZIP launch works.

The Debian payload installs the browser sandbox helper under the root-owned application directory. Its set-user-ID bit lets Chromium establish its standard sandbox. The desktop entry starts Manager as the desktop user. Installation is a normal, administrator-authorized package-manager action. The package uses neither host-wide policy changes nor application switches that disable sandboxing.

CI inspects the extracted candidate and runs packaged integration. The Ubuntu 24.04 acceptance check uses the installed artifact and the existing RM1 USB setup to read and disconnect once.
