# Automated Backup and Rotation Script with Google Drive Integration

## Project Overview

This project automates the backup process for application source code and project files. It creates timestamped ZIP archives, stores them in a structured local backup directory, uploads them to Google Drive using Rclone, applies backup retention policies (Daily, Weekly, Monthly), and sends webhook notifications after successful backups.

---

## Features

- Automated ZIP backup creation
- Timestamp-based backup naming
- Structured backup directory organization
- Google Drive integration using Rclone
- Daily, Weekly, and Monthly backup rotation
- Webhook notification support
- Detailed logging
- Cron Job scheduling support
- Configurable retention settings
- Optional notification disabling using `--no-notify`

---

## Architecture

![](./img/backup.png)

---

## Technology Stack

| Component | Technology |
|------------|------------|
| Language | Python 3 |
| Backup Utility | shutil |
| Compression | ZIP |
| Cloud Storage | Google Drive |
| Upload Tool | Rclone |
| Logging | Python Logging |
| Notification | cURL |
| Scheduler | Cron |
| OS | Ubuntu Linux |

---

## Project Structure

```text
backup-project/
│
├── backup.py
├── config.json
├── backup.log
│
backups/
└── ProjectName/
    └── YYYY/
        └── MM/
            └── DD/
                └── ProjectName_YYYYMMDD_HHMMSS.zip
```

---

## Prerequisites

### Install Python

```bash
sudo apt update
sudo apt install python3 python3-pip -y
```

Verify installation:

```bash
python3 --version
```

---
[](./img/mkdir.png)
[](./img/install-py.png)

### Install Rclone

```bash
curl https://rclone.org/install.sh | sudo bash
```

Verify:

```bash
rclone version
```
![](./img/instyall-rclone.png)
```
```
Download rclone 

![](./img/ui-rclone.png)
---

## Configure Google Drive

Start configuration:

```bash
rclone config
```

Create a new remote:

```text
n
```

Remote name:

```text
gdrive
```

Storage type:

```text
drive
```

Complete authentication and save configuration.

Verify:

```bash
rclone listremotes
```

Expected:

```text
gdrive:
```

---
![](./img/rclone-config.png)
![](./img/setup-rclone.png)

## Create Google Drive Backup Folder

```bash
rclone mkdir gdrive:ProjectBackups
```

Verify:

```bash
rclone lsd gdrive:
```

---

## Configuration File

Create:

```bash
nano config.json
```

Example:

```json
{
  "project_name": "DemoProject",
  "project_path": "/home/ubuntu/demo-project",
  "backup_root": "/home/ubuntu/backups",

  "remote_name": "gdrive",
  "remote_folder": "ProjectBackups",

  "daily_retention": 7,
  "weekly_retention": 4,
  "monthly_retention": 3,

  "notify": true,

  "webhook_url": "https://webhook.site/your-url"
}
```

---
[](./img/rclone-config.png)

## Backup Naming Convention

Generated backups follow this format:

```text
ProjectName_YYYYMMDD_HHMMSS.zip
```

Example:

```text
DemoProject_20260602_120000.zip
```

---

## Local Backup Storage Structure

```text
/home/ubuntu/backups/

└── DemoProject
    └── 2026
        └── 06
            └── 02
                └── DemoProject_20260602_120000.zip
```

---
[](./img/nano-back.py.png)

## Running the Backup

Normal execution:

```bash
python3 backup.py
```

Disable notifications:

```bash
python3 backup.py --no-notify
```

---

## Backup Workflow

### Step 1

Read configuration values from:

```text
config.json
```

### Step 2

Generate timestamp.

Example:

```text
20260602_120000
```

### Step 3

Create local backup directory.

### Step 4

Generate ZIP archive.

### Step 5

Upload ZIP to Google Drive.

### Step 6

Send webhook notification.

### Step 7

Apply backup retention policy.

### Step 8

Write execution logs.

---

## Retention Policy

### Daily Backups

Keep:

```text
Last 7 backups
```

### Weekly Backups

Keep:

```text
Last 4 Sunday backups
```

### Monthly Backups

Keep:

```text
Last 3 monthly backups
```

Older backups are automatically deleted.

---

## Webhook Notification

Successful backup triggers:

```bash
curl -X POST \
-H "Content-Type: application/json" \
-d '{
  "project":"DemoProject",
  "date":"20260602",
  "test":"BackupSuccessful"
}'
https://webhook.site/your-url
```

---

## Logging

Log file:

```text
backup.log
```

Example:

```text
2026-06-02 12:00:01 Backup Created: DemoProject_20260602_120000.zip
2026-06-02 12:00:04 Upload Successful
2026-06-02 12:00:05 Notification Sent
2026-06-02 12:00:05 Deleted 0 old backups
```

---

## Verification

![](./img/verify-gdrive.png)

### Verify Local Backup

```bash
find ~/backups -name "*.zip"
```

### Verify Google Drive Upload

```bash
rclone ls gdrive:ProjectBackups
```


## Cron Job Automation

Edit crontab:

```bash
crontab -e
```

Add:

```bash
0 1 * * * cd /home/ubuntu/backup-project && python3 backup.py
```

Meaning:

- Run every day
- Time: 01:00 AM
- Automatic backup execution

---

## Expected Output
![](./img/verify-gdrive.png)

![](./img/WhatsApp%20Image%202026-06-02%20at%202.19.58%20PM.jpeg)


### Local Backup

```text
/home/ubuntu/backups/DemoProject/2026/06/02/DemoProject_20260602_120000.zip
```

### Google Drive

```text
DemoProject_20260602_120000.zip
```

### Log

```text
Backup Created
Upload Successful
Notification Sent
Deleted 0 old backups
```

---

## Future Enhancements

- Email notifications
- AWS S3 backup support
- Backup encryption
- Backup integrity verification
- Web dashboard for monitoring
- Multi-project backup support

---

## Author

Project: Automated Backup and Rotation Script with Google Drive Integration

Technologies: Python, Linux, Rclone, Google Drive, Cron Jobs, DevOps Automation