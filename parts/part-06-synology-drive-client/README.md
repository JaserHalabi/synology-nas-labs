# Part 06: Synology Drive Client

> [Back to all parts](../../README.md)

---

## Task

Set up Synology Drive Client on the local computer to sync a local folder with the exam folder on the NAS.

---

## Step 1: Choose the Task Type

A **Sync Task** was selected, which syncs files between the computer and Synology Drive Server in real time.

![Sync Task Type](screenshots/01-sync-task-type.png)

## Step 2: Select the Folders

The NAS folder under `/Work_Exam/` was paired with a local folder on drive `D:\`.

![Sync Folders](screenshots/02-sync-folders.png)

## Step 3: Sync Direction and Options

- **Sync direction:** Upload data to Synology Drive Server only
- **Keep locally deleted files on the server:** Enabled
- **Advanced consistency check:** Enabled

![Upload Only Direction](screenshots/03-upload-only-direction.png)
![Sync Options](screenshots/04-sync-options.png)

## Step 4: Verify on the NAS

The files from the local folder, including a new test file, appear on the NAS:

![Synced Files on NAS](screenshots/05-synced-files-on-nas.png)
