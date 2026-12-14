# Part 07: Hyper Backup

> [Back to all parts](../../README.md)

---

## Task

Create a Hyper Backup task that backs up the exam data to a remote Synology NAS, with a file filter, a schedule, and backup rotation.

---

## Step 1: Backup Destination

- **Destination:** Remote NAS device at `172.26.202.17`
- **Port:** 6281 (allowed in the firewall in [Part 05](../part-05-firewall-profile/))
- **Transfer encryption:** On
- **Shared folder:** `Backups_Exam`

![Backup Destination](screenshots/01-backup-destination.png)

## Step 2: Source Data

The backup folder was selected as the data to back up:

![Source Folder](screenshots/02-source-folder.png)

## Step 3: Application Backup

The application settings were also included in the backup:

![Application Backup](screenshots/03-application-backup.png)

## Step 4: File Filter

Temporary files were excluded with the filter `*.tmp`:

![Exclude .tmp Files](screenshots/04-exclude-tmp-files.png)

## Step 5: Backup Folder

The shared folder used for the backup data:

![Backup Folder Creation](screenshots/05-backup-folder-creation.png)

## Step 6: Schedule

- **Run on:** Sunday, Tuesday, Thursday
- **Time:** 16:00

![Backup Schedule](screenshots/06-backup-schedule.png)

## Step 7: Rotation

Backup rotation is enabled with **Smart Recycle**, keeping a maximum of **10 versions**.

![Rotation Settings](screenshots/07-rotation-settings.png)

## Step 8: Summary

| Setting | Value |
|---|---|
| Backup type | Folders and packages |
| Destination | Remote NAS device (172.26.202.17), shared folder `Backups_Exam` |
| Schedule | 16:00 on Sunday, Tuesday, Thursday |
| Rotation | Smart Recycle |

![Backup Summary](screenshots/08-backup-summary.png)

## Step 9: Verify the Backup

The backup folder on the NAS:

![Backup Folder on NAS](screenshots/09-backup-folder-on-nas.png)
![Backup Folder View](screenshots/10-backup-folder-view.png)

The backup completed **successfully**, and the next scheduled run is shown:

![Backup Success](screenshots/11-backup-success.png)
