## Decision

Use `electron-installer-debian` and the distribution's `dpkg-deb` on the existing Linux build runner. Package one frozen Electron build as two independent downloads. Bind the installer digest to the build job output and pass the same immutable artifact to integration and publication. Verify the five remote files before publishing. The completion marker retains the three ZIP digests and the digest of the portable manifest.

Publish the installer after the portable downloader that understands the fifth file has shipped. Ubuntu users can then download only the installer. Users of an older Manager can obtain a newer portable build directly from the official release page.

The Debian payload installs the browser sandbox helper under the root-owned application directory. Its set-user-ID bit lets Chromium establish its standard sandbox. The desktop entry starts Manager as the desktop user. Installation is a normal, administrator-authorized package-manager action. The package uses neither host-wide policy changes nor application switches that disable sandboxing.

CI inspects the extracted candidate and runs packaged integration. The Ubuntu 24.04 acceptance check uses the installed artifact and the existing RM1 USB setup to read and disconnect once.
