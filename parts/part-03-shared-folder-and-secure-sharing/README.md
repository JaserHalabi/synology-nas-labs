# Part 03: Shared Folder and Secure Sharing

> [Back to all parts](../../README.md)

---

## Task

1. Create a shared folder called `Exam_work` and, inside it, a folder called `Data_ID`.
2. Put two files from the local device into `Data_ID`: `Report_ID.txt` and `Temp_ID.tmp`.
3. Share the `Data_ID` folder with these settings:
   - Secure sharing enabled
   - Validity period starts at 10:00 and ends 24 hours later
   - Access limited to **5 times only**

---

## Step 1: Create the Shared Folder

The shared folder was created on Volume 1 (Btrfs), with the Recycle Bin and data integrity protection enabled.

![Shared Folder Confirm Settings](screenshots/01-shared-folder-confirm-settings.png)

## Step 2: Add the Files

The two files were uploaded into the `Data` folder:

![Data Folder Files](screenshots/02-data-folder-files.png)

## Step 3: Create a Secure Share Link

A share link was created for the folder with **secure sharing enabled**. Privacy is set to *Internal: DSM account login required*, so only the selected account can open the link.

![Secure Sharing Link](screenshots/03-secure-sharing-link.png)

## Step 4: Validity Period and Access Limit

- **Begin at:** 10:00
- **Expire at:** 10:00 the next day (24 hours)
- **Number of access allowed:** 5

![Validity and Access Limit](screenshots/04-validity-and-access-limit.png)
