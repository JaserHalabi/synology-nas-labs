# Part 04: Users and Groups

> [Back to all parts](../../README.md)

---

## Task

Create a group and a user with controlled access to the exam shared folders, applications, and bandwidth.

---

## Step 1: Create the Group

The group was given:

- **Writeable** access to `Work_Exam`
- **No access** to `Exam_Backups`
- Application privileges for **File Station, Synology Drive, and SMB**
- A File Station speed limit of **1000 / 1000**

![Group Confirm Settings](screenshots/01-group-confirm-settings.png)

### Speed Limit

![Group Speed Limit](screenshots/02-group-speed-limit.png)

### Application Permissions

File Station, Synology Drive, and SMB are allowed. FTP and SFTP are denied.

![Group Application Permissions](screenshots/03-group-app-permissions.png)

---

## Step 2: Create the User

The user was created with a password, and **"Disallow the user to change account password"** enabled.

![User Information](screenshots/04-user-information.png)

The user was added to the new group:

![User Group Membership](screenshots/05-user-group-membership.png)

### User Summary

The user has writeable access to `Work_Exam`, no access to the other shared folders, and a 2 GB quota on each volume.

![User Summary](screenshots/06-user-summary.png)
