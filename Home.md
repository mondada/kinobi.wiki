# Getting Started

## Downloading

The latest release of Kinobi is available as a **.run** package available via the [Releases](https://github.com/mondada/kinobi/releases) page.

## Installation

Once downloaded to your NetSUS server, simply `chmod +x` the **.run** package and execute as root.
For example:
> `chmod +x KinobiInstaller_1.0.run`

> `sudo ./KinobiInstaller_1.0.run`

Once installation is complete, simply delete the **.run** package:
> `rm -f KinobiInstaller_1.0.run`

## Configuring Jamf Pro for Kinobi

To select Kinobi as your external patch source, navigate to *Settings* > *Computer Management* > *Patch Management* within Jamf Pro and select _New Patch External Source_.

![Jamf Patch Management screenshot]()

Enter a suitable display name, and enter your NetSUS server URL, followed by `v1.php`. If enabling SSL, ensure Jamf Pro will trust the NetSUS SSL certificate.

![New External Patch Source screenshot]()

Click Save, and Jamf Pro is now using Kinobi as your external patch source.