Kinobi uses an SQLite database to store patch definitions. These backups can be configured by selecting *Patch Defintions* from the NetSUS *Settings* page.

![Settings screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/settings.png)

# Backup and Scheduling
![Backup and Restore screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/database.png)

**By default, no backup schedule is set. Please ensure a suitable backup schedule is configured.**

Backups can be scheduled daily, and will be performed at midnight (local server time). A retention of up to 30 days can also be configured.

Kinobi database backups can be downloaded to a local computer in **.gz** archives. Once downloaded, these backups can be restored by selecting _Backup_ and uploading the appropriate archive.

# Restoring Backups
![Scheduling screenshot](https://github.com/mondada/kinobi/blob/master/docs/images/backup_scheduling.png)
