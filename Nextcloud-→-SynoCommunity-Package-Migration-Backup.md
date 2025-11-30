These steps create an archive that matches the package’s own backup layout exactly (`config/`, `data/`, optional `themes/`, and `database/nextcloud-dbbackup.sql`). That lets the installer’s “Restore from archive” option consume it without extra tweaks.

———

### 1. Define paths (adjust to match your setup)
```
export NEXTCLOUD_ROOT="/volume1/web/nextcloud"
export NEXTCLOUD_DATA="/volume1/nextcloud/data"
export NEXTCLOUD_CONFIG="/volume1/nextcloud/config"
export BACKUP_STAGE="/volume1/@tmp/nextcloud-package-backup"
export BACKUP_TARGET="/volume1/Backups"     # choose any share with enough space
```
Adjust the first three lines if your legacy install sits elsewhere.

### 2. Declare the PHP CLI used by your instance

Pick the binary the current site already uses (examples: `/usr/local/bin/php80`, `/usr/local/bin/php82`, `/usr/local/bin/php74`, `/usr/bin/php`). Set it once so every command is consistent:
```
export PHP_BIN="/usr/local/bin/php82"       # ← replace with your actual php executable
```
### 3. Capture the running version (for the archive name)
```
sudo -u http "$PHP_BIN" "$NEXTCLOUD_ROOT/occ" status --version
export NEXTCLOUD_VERSION="32.0.2"           # replace with the version reported above
```
### 4. Enable maintenance mode to freeze writes
```
sudo -u http "$PHP_BIN" "$NEXTCLOUD_ROOT/occ" maintenance:mode --on
```
### 5. Build the expected folder structure
```
rm -rf "$BACKUP_STAGE"
mkdir -p "$BACKUP_STAGE"/{config,data,database}
rsync -a "$NEXTCLOUD_CONFIG/" "$BACKUP_STAGE/config/"
rsync -a "$NEXTCLOUD_DATA/"   "$BACKUP_STAGE/data/"
if [ -d "$NEXTCLOUD_ROOT/themes" ]; then
    mkdir -p "$BACKUP_STAGE/themes"
    rsync -a "$NEXTCLOUD_ROOT/themes/" "$BACKUP_STAGE/themes/"
fi
```
### 6. Pull database credentials from `config.php`
```
export DB_NAME=$("$PHP_BIN" -r "include '$NEXTCLOUD_CONFIG/config.php'; echo \$CONFIG['dbname'];")
export DB_USER=$("$PHP_BIN" -r "include '$NEXTCLOUD_CONFIG/config.php'; echo \$CONFIG['dbuser'];")
export DB_PASS=$("$PHP_BIN" -r "include '$NEXTCLOUD_CONFIG/config.php'; echo \$CONFIG['dbpassword'];")
export DB_HOST=$("$PHP_BIN" -r "include '$NEXTCLOUD_CONFIG/config.php'; echo isset(\$CONFIG['dbhost']) ? \$CONFIG['dbhost'] : 'localhost';")
```
Handle socket-style hosts (e.g. `localhost:/run/mysqld/mysqld10.sock`):
```
if printf '%s' "$DB_HOST" | grep -q '/'; then
    export MYSQL_HOST="localhost"
    export MYSQL_SOCKET="${DB_HOST#localhost:}"
    HOST_ARGS="--socket=$MYSQL_SOCKET"
else
    export MYSQL_HOST="$DB_HOST"
    HOST_ARGS="-h $MYSQL_HOST"
fi
```
### 7. Dump the database with the package’s expected filename

The SynoCommunity restore looks for `database/nextcloud-dbbackup.sql`, regardless of your original DB name.
```
mkdir -p "$BACKUP_STAGE/database"
mysqldump $HOST_ARGS -u "$DB_USER" -p"$DB_PASS" --single-transaction "$DB_NAME" \
    > "$BACKUP_STAGE/database/nextcloud-dbbackup.sql"
```
### 8. (Optional) Take Nextcloud out of maintenance mode

If the legacy instance must keep running until the package is ready:
```
sudo -u http "$PHP_BIN" "$NEXTCLOUD_ROOT/occ" maintenance:mode --off
```

When the SynoCommunity package runs, it uses user `sc-nextcloud`. Make sure that account has at least read permission on the shared folder containing `$BACKUP_TARGET/$BACKUP_NAME` (DSM ▸ Control Panel ▸ Shared Folder ▸ Permissions).

### 11. Prepare for the switch-over

1. Stop any custom Nextcloud web/cron jobs.
2. Rename or move the legacy installation directories so the package can claim its standard locations (e.g. `mv /volume1/web/nextcloud /volume1/web/nextcloud-legacy` and likewise for your data share).
3. Install the Nextcloud package, choose “Restore from archive,” point it to `$BACKUP_TARGET/$BACKUP_NAME`, and supply the MariaDB root password. The installer re-creates the database/user using the values embedded in your backup.

Following this recipe yields an archive indistinguishable from the package’s own backups, ensuring you can restore directly during installation without manual intervention.