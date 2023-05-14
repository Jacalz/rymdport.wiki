There are various ways to install Rymdport. This page lists the recommended options.

## Linux

### Flatpak

There is a Flatpak package available on [flathub.org](https://flathub.org/en-GB/apps/io.github.jacalz.rymdport). This option is recommended for Linux users as it includes everything required and can both be installed as well as updated easily. The package works on all Linux distributions and gets updated together with all other Flatpak packages on the system. This package is official, verified and maintained by [Jacalz](https://github.com/jacalz).


<a href='https://flathub.org/apps/details/io.github.jacalz.rymdport'><img width='200' alt='Download on Flathub' src='https://flathub.org/assets/badges/flathub-badge-en.png'/></a>

### Distribution package manager

Rymdport is also available through a couple of Linux distributions' package managers. The list of supported distributions can be found in the table below. Installation steps vary from package manager to package manager and are outside of the scope of this wiki.

[![Packaging status](https://repology.org/badge/vertical-allrepos/rymdport.svg)](https://repology.org/project/rymdport/versions)

## Linux and FreeBSD

### Official binaries

Each release (the latest can be found [here](https://github.com/Jacalz/rymdport/releases/latest)) has official release binaries that can be found under the `Assets` section. The downloaded and extracted Linux files can be both installed and uninstalled using the included `Makefile` script.

You can choose to either install inside the home folder (recommended) without requiring `sudo` permissions or install system-wide.
Choose one of the commands below depending on what you prefer.
```
make user-install
sudo make install
``` 

Corresponding uninstall commands for user and system installation:
```
make user-uninstall
sudo make uninstall
```

## FreeBSD and NetBSD

Rymdport dues not currently provide official binaries to install. You can build it locally by following the [Compiling](https://github.com/Jacalz/rymdport/wiki/Compiling) wiki and then installing using the `Makefile` as mentioned above.

If you wish for official release binaries to become available, you can comment [here](https://github.com/fyne-io/fyne-cross/issues/111) to show that there are BSD users that would like to see cross-compilation support added.

## macOS

You can download the latest official macOS binaries from [here](https://github.com/Jacalz/rymdport/releases/latest). These can be installed by simply extracting the downloaded file and the dragging Rymdport to the `Applications` folder.

### M1/M2 (arm64)

Binaries that are not signed with an official Apple certificate and downloaded from the web are put into quarantine by macOS on the new M1/M2 computers (Apple computers with Intel CPUs do not exhibit this behavior). To solve this, you need to remove the quarantine attribute from the application (replacing `<path to .app>` with the application path):
```
xattr -r -d com.apple.quarantine <path to .app>
```

If this does not work, the `amd64` binaries work just fine through the Rosetta 2 comparability layer.

## Windows

You can download the latest official binary from [here](https://github.com/Jacalz/rymdport/releases/latest). There is not currently any installer available but the binary is self-contained and can run as it is. Simply place it wherever you wish to have it and then run it. 