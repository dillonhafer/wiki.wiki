# PostgreSQL

## Installation on Ubuntu 10.04

When you are using PostgreSQL 9.1, it is not available from the normal 10.04 repository so you have to use a backport.

Note: Specifically choose version of PostgreSQL so it does not get automatically upgraded when new backports are released or when doing a dist upgrade.

```
sudo aptitude install python-software-properties
sudo add-apt-repository ppa:pitti/postgresql
sudo aptitude update
sudo aptitude full-upgrade

# To install server
sudo aptitude install postgresql-9.1 postgresql-contrib-9.1
```

/etc/sysctl.d/30-postgresql-shm.conf needs to be changed to increase the number of connections and amount of memory PostgreSQL can handle at once. See http://www.postgresql.org/docs/9.1/static/runtime-config-resource.html for info on what to change in postgresql.conf.

To reload kernel settings run the following:

```
sudo service procps start
```


### Client Only

```
sudo aptitude install postgresql-client-9.1 libpq-dev
```

## Test Sync Performance

Useful to test that performance isn't *too good*. If it is too good then it is doing write-caching somewhere.

```
/usr/lib/postgresql/9.1/bin/pg_test_fsync
```

## Reloading Server Config Without Restarting

```
sudo -u postgres /usr/lib/postgresql/9.1/bin/pg_ctl reload -D /var/lib/postgresql/9.1/main/
```

## Replication

Need shared file store for WAL logs. I am currently using CIFS.

PostgreSQL docs are really good: http://www.postgresql.org/docs/9.1/static/high-availability.html

### Master

postgresql.conf
```
wal_level = hot_standby
archive_mode = on
archive_command = 'test ! -f /mnt/pg-primary/wal/%f && cp %p /mnt/pg-primary/wal/%f'
max_wal_senders = 5
```

### Replicant

### Full Base Backup

Run as postgres user (or user with replication privileges)
```
/usr/lib/postgresql/9.1/bin/pg_basebackup -D - -Ft | bzip2 > /mnt/pg-primary/base-backup/$(date +%Y-%m-%d-%H-%M-%S).tar.bz2
```

### Point in Time Recovery (PITR)

To recover from a backup you will need a new cluster. This can be created with the Debian/Ubuntu command pg_createcluster. Copy the base backup closest to the time you want to restore to recovery cluster. Stop the PostgreSQL service. Wipe the PostgreSQL data directory and replace it with the base backup.

```
cd /DATA_PATH
rm -rf backup_label global pg_multixact pg_serial pg_subtrans pg_twophase pg_xlog base pg_clog pg_notify pg_stat_tmp pg_tblspc PG_VERSION
cd /RESTORE_PATH
cp -r * /DATA_PATH
chown -R postgres:postgres /DATA_PATH
```

Get all the WAL files available to the recovery machine (copy or network share). Create a recovery.conf file in the data directory.

Example:
```
restore_command = 'cp /mnt/server/archivedir/%f %p'
recovery_target_time = '2012-01-09 08:00:00'
```

Start PostgreSQL service.

http://www.postgresql.org/docs/9.1/static/continuous-archiving.html