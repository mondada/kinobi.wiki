Kinobi uses an SQLite database to store patch definitions. These backups can be configured by selecting *Patch Defintions* from the NetSUS *Settings* page.

![Settings screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/settings.png)

# Backup and Scheduling
![Backup and Scheduling screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/database.png)

**By default, no backup schedule is set. Please ensure a suitable backup schedule is configured.**

Backups can be scheduled daily, and will be performed at midnight (local server time). A retention of up to 30 days can also be configured.

# Restoring Backups
![Restoring Backups screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/backup_scheduling.png)

Kinobi database backups can be downloaded to a local computer in **.gz** archives. Once downloaded, these backups can be restored by selecting _Upload_ and uploading the appropriate archive.

# External Sources
![External Sources screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/subscription.png)

Kinobi can leverage an external patch definition source for patch definitions. Please see ![Kinobi.io](http://kinobi.io) for more information.