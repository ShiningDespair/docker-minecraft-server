# Minecraft Server Backup Configuration

This server is configured to perform daily backups and upload them to Google Drive (or any other cloud provider supported by `rclone`) using `itzg/mc-backup`.

## Prerequisites

-   A Google account (for Google Drive).
-   Docker and Docker Compose installed.

## Setup Instructions

### 1. Generate `rclone.conf`

Before starting the backup container, you must generate an `rclone.conf` file authorized to access your Google Drive. Run the following command to start the interactive configuration wizard:

```bash
docker run --rm -it -v $(pwd)/rclone:/config/rclone rclone/rclone config
```

Follow the prompts:
1.  **n** for New remote.
2.  Name: **gdrive** (This must match `RCLONE_REMOTE` in `docker-compose.yml`).
3.  Storage: **drive** (Google Drive).
4.  **client_id/client_secret**: Leave blank (unless you have your own).
5.  **Scope**: **1** (Full access) is recommended for backups.
6.  **root_folder_id**: Leave blank.
7.  **service_account_file**: Leave blank.
8.  **Edit advanced config**: **n**.
9.  **Use auto config?**: **n** (since this is a headless container).
10. **Authenticate**: Open the provided URL in your browser, authorize, and paste the verification code back into the terminal.
11. **Configure as team drive?**: **n** (unless applicable).
12. **y** to confirm.
13. **q** to quit.

This will create `rclone/rclone.conf`.

### 2. Configure Backup Settings (Optional)

You can adjust the following environment variables in `docker-compose.yml`:

-   `BACKUP_INTERVAL`: Default is `24h` (daily).
-   `RCLONE_DEST_DIR`: The folder on Google Drive where backups will be stored (default: `minecraft-backups`).
-   `PRUNE_BACKUPS_DAYS`: Number of days to keep backups (default: `7`).

### 3. Start the Server

```bash
docker-compose up -d
```

## Manual Backup

To trigger a backup manually at any time (e.g., before a major change), simply restart the backup container:

```bash
docker-compose restart backup
```

Because `BACKUP_ON_STARTUP` is set to `true`, a backup will be performed immediately upon restart.

## Restoration

To restore a backup:
1.  Stop the server: `docker-compose down`.
2.  Download the backup file from Google Drive.
3.  Extract it into the `data` directory.
4.  Start the server.
