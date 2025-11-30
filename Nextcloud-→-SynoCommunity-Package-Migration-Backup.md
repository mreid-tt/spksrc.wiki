These steps create an archive that matches the package’s own backup layout exactly (`config/`, `data/`, optional `themes/`, and `database/nextcloud-dbbackup.sql`). That lets the installer’s “Restore from archive” option consume it without extra tweaks.

———

### 1. Define paths (adjust to match your setup)
```
export NEXTCLOUD_ROOT="/volume1/web/nextcloud"
export NEXTCLOUD_DATA="/volume1/nextcloud/data"
export NEXTCLOUD_CONFIG="/volume1/nextcloud/config"
export BACKUP_STAGE="/volume1/@tmp/nextcloud-package-backup"
export BACKUP_TARGET="/volume1/Backups"     # any share with enough space
```
### 2. Point to the PHP CLI your instance already uses
```
export PHP_BIN="/usr/local/bin/php82"       # change to php80/php74/etc. as appropriate
```
### 3. Capture the running Nextcloud version
```
sudo -u http "$PHP_BIN" "$NEXTCLOUD_ROOT/occ" status --version
export NEXTCLOUD_VERSION="32.0.2"           # replace with the value you just saw
```
### 4. Enable maintenance mode to freeze writes
```
sudo -u http "$PHP_BIN" "$NEXTCLOUD_ROOT/occ" maintenance:mode --on
```
### 5. Stage files in the layout the package expects
```
sudo rm -rf "$BACKUP_STAGE"
sudo mkdir -p "$BACKUP_STAGE"/{config,data,database}
sudo rsync -a "$NEXTCLOUD_CONFIG/" "$BACKUP_STAGE/config/"
sudo rsync -a "$NEXTCLOUD_DATA/"   "$BACKUP_STAGE/data/"
if [ -d "$NEXTCLOUD_ROOT/themes" ]; then
    sudo mkdir -p "$BACKUP_STAGE/themes"
    sudo rsync -a "$NEXTCLOUD_ROOT/themes/" "$BACKUP_STAGE/themes/"
fi
```
### 6. Read database credentials from `config.php`
```
export DB_NAME=$("$PHP_BIN" -r "include '$NEXTCLOUD_CONFIG/config.php'; echo \$CONFIG['dbname'];")
export DB_USER=$("$PHP_BIN" -r "include '$NEXTCLOUD_CONFIG/config.php'; echo \$CONFIG['dbuser'];")
export DB_PASS=$("$PHP_BIN" -r "include '$NEXTCLOUD_CONFIG/config.php'; echo \$CONFIG['dbpassword'];")
export DB_HOST=$("$PHP_BIN" -r "include '$NEXTCLOUD_CONFIG/config.php'; echo isset(\$CONFIG['dbhost']) ? \$CONFIG['dbhost'] : 'localhost';")
```
Handle socket-based hosts:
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
### 7. Dump the database to the package’s filename
```
sudo mkdir -p "$BACKUP_STAGE/database"
sudo mysqldump $HOST_ARGS -u "$DB_USER" -p"$DB_PASS" --single-transaction "$DB_NAME" \
    > "$BACKUP_STAGE/database/nextcloud-dbbackup.sql"
```
### 8. (Optional) Take Nextcloud out of maintenance mode again
```
sudo -u http "$PHP_BIN" "$NEXTCLOUD_ROOT/occ" maintenance:mode --off
```
### 9. Package everything with the expected name
```
BACKUP_NAME="nextcloud_backup_v${NEXTCLOUD_VERSION}_$(date +%Y%m%d).tar.gz"
sudo tar -C "$BACKUP_STAGE" -czf "$BACKUP_TARGET/$BACKUP_NAME" .
ls -lah "$BACKUP_TARGET/$BACKUP_NAME"
```
### 10. Ensure the package account can read the archive

In DSM, grant user `sc-nextcloud` read access to the shared folder containing `$BACKUP_TARGET/$BACKUP_NAME`.

### 11. Switch to the SynoCommunity package when ready

1. Stop any custom web/cron jobs for the old instance.
2. Move/rename your legacy directories so the package can claim `/var/services/web_packages/nextcloud` and your desired data share (e.g. `mv /volume1/web/nextcloud /volume1/web/nextcloud-legacy`).
3. Install the package, choose “Restore from archive,” point it to `$BACKUP_TARGET/$BACKUP_NAME`, and provide the MariaDB root password when prompted. The installer recreates the database/user using the credentials stored in your backup.

———

Following this recipe yields an archive indistinguishable from the package’s own backups, ensuring you can restore directly during installation without manual intervention.