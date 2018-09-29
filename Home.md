# Getting Started

## Downloading

The latest release of Kinobi is available as a **.run** package via the [Releases](https://github.com/mondada/kinobi/releases) page.

## Installation

Once downloaded to your NetSUS, simply `chmod +x` the **.run** package and execute as root.
For example:
> `chmod +x KinobiInstaller_1.1.run`
>
> `sudo ./KinobiInstaller_1.1.run`

Once installation is complete, delete the **.run** package:
> `rm -f KinobiInstaller_1.1.run`

## Upgrading

Kinobi can be upgraded simply by running the **.run** package, as above.

**Kinobi 1.1 requires NetSUS 5.0 or later; please see NetSUS' [Getting Started guide](https://github.com/jamf/NetSUS/blob/master/docs/getting_started.md) for more information on NetSUS.**

## Configuring Jamf Pro for Kinobi

To select Kinobi as your external patch source, navigate to *Settings* > *Computer Management* > *Patch Management* within Jamf Pro and select _New Patch External Source_.

![Jamf Patch Management screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/jamf_pro_patch_management.png)

Enter a suitable display name, and enter your NetSUS' fully qualified domain name (FQDN) or IP address, followed by `/v1.php` (e.g. `netsus.example.com/v1.php`). If enabling SSL, ensure Jamf Pro trusts the NetSUS SSL certificate.

![New External Patch Source screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/new_external_patch_source.png)

Click _Save_, and Jamf Pro is now using Kinobi as your external patch source.

## Configuring Kinobi Backup Schedules

**By default, no backup schedule is set. Please ensure a suitable backup schedule is configured.**

For more information about backups and scheduling, please see [Kinobi Settings](https://github.com/mondada/kinobi/wiki/Kinobi-Settings).