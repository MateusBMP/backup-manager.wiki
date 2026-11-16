# Troubleshooting and Recovery

## Start with the doctor

```sh
bkm doctor            # everything; exits 1 when a check fails
bkm doctor --no-db    # skip the database connections
```

It checks the config and the schedules, the tools (`mariadb-dump`, `mariadb`), the backup and state directories and their free space, read access to every project and its `.env`, a connection to every database, and the service. The **Doctor** screen of the UI runs the same checks. `✔` passed, `!` is a warning, `✘` a failure; each line says what was found.

| Exit code | Meaning |
|---|---|
| 0 | everything passed (warnings allowed) |
| 1 | at least one check failed |
| 2 | no config yet, or the config is invalid |

## The service

```sh
systemctl --user status bkm
journalctl --user -u bkm -e      # scheduler and job log
```

| Symptom | Cause and fix |
|---|---|
| The Service screen says **outdated** | The unit stores absolute paths to `node` and `bkm`, and one of them moved (an nvm upgrade, a reinstall, a switch from npm to a package). Choose **Install / update**. |
| The service runs old code after an upgrade | A running service keeps the previous code: `systemctl --user restart bkm`. |
| Schedules stop when you log out, or do not run after a reboot | Lingering is off. **Install / update** runs `loginctl enable-linger $USER`; if your system refuses it, an administrator runs `sudo loginctl enable-linger <user>` once. |
| `Failed to connect to bus` under `su`, `sudo -u` or some SSH setups | `systemctl --user` needs `XDG_RUNTIME_DIR`. If it is missing, bkm takes it (and the D-Bus address) from `/run/user/<uid>` itself. If no user manager is running at all, the error says so: log in as that user directly (`ssh user@host`), or have an administrator run `sudo loginctl enable-linger <user>` once, then retry. |
| The journal panel is empty for a system user | systemd writes per-user journals only for UIDs ≥ 1000. For a system user (e.g. UID 998) the panel falls back to `journalctl _SYSTEMD_USER_UNIT=bkm.service`, which needs the `systemd-journal` (or `adm`) group. |
| A scheduled run was skipped | The previous run of that environment was still going (logged as "previous run still in progress"), or `settings.maxConcurrentJobs` was reached. |
| The API does not answer | `api.enabled` is false, the port is taken (logged as "api cannot listen"), or the service is not running. `/health` needs no token. |

## Backups

| Symptom | Cause and fix |
|---|---|
| A backup is **partial** | Some items failed; the others are kept. Open it on the **Backups** screen: each failed item shows its error. |
| A backup is **incomplete** | Its directory has no readable manifest. It is never counted as a good backup, and the retention policy removes it once it is older than `keepDays` and a newer complete backup exists. |
| A `.tmp-<id>` directory stays | A run is in progress, or its process was killed. Pruning removes one that is more than a day old; if no job is running for that environment you can also delete it by hand. |
| "already being backed up" (exit 3) | Another run holds the environment's lock. A lock whose process is gone is taken over automatically. |
| `Access denied` or a missing privilege in a dump | The database user needs `SELECT, SHOW VIEW, TRIGGER, EVENT, LOCK TABLES, PROCESS` ([[Installation#requirements]]). **Test connection** in the database editor checks the login. |
| "none of the include paths exist" | The project's `include` directories are not under its `path`, or your user cannot read them. |
| Permission denied on a project | The service runs as you. Add yourself to the group that owns the project (`sudo usermod -aG www-data $USER`), then log in again. |

## Restoring a backup

`bkm` does not restore: a restore is a deliberate, manual step. A backup is plain files, so the standard tools are enough.

```
~/.local/share/backup-manager/backups/production/20261109-033000/
├── manifest.json
├── databases/shop.sql.gz
└── projects/shop.tar.gz
```

1. **Check the files** against the manifest, which records the SHA-256 of each one:

   ```sh
   cd ~/.local/share/backup-manager/backups/production/20261109-033000
   jq -r '.items[] | select(.file) | "\(.sha256)  \(.file)"' manifest.json | sha256sum -c
   ```

2. **A database.** A dump of one schema has no `CREATE DATABASE`, so name the target; a dump of several schemas (`schemas` with more than one entry) creates and selects them itself:

   ```sh
   gunzip -c databases/shop.sql.gz | mariadb shop        # one schema, into an existing database
   gunzip -c databases/reporting.sql.gz | mariadb        # several schemas
   ```

   Dumps are made with `--single-transaction --quick --routines --triggers --events --hex-blob`, so routines, triggers and events come back too.

3. **A project.** Paths in the archive are relative to the project root:

   ```sh
   tar -tzf projects/shop.tar.gz | head                  # look first
   sudo -u www-data tar -xzf projects/shop.tar.gz -C /var/www/shop
   ```

   Extract as the user that owns the project (or fix the ownership afterwards). A directory that was excluded with a `dir/**` pattern comes back empty.

Restore into a copy first when you can, and compare before replacing live data.

## Moving to another machine

Copy `~/.config/backup-manager/` (the config and any password or token files it names) and the backup directory. On the new machine install `bkm`, run `bkm doctor`, then **Install / update** on the Service screen. Job history and schedule state (`~/.local/state/backup-manager/`) do not need to move.

## Reporting a problem

Open an [issue](https://github.com/MateusBMP/backup-manager/issues) with the output of `bkm --version` and `bkm doctor`, your distribution and Node.js version, and the relevant lines of `journalctl --user -u bkm`. Remove host names and paths you do not want to share; the doctor never prints passwords. Security problems go to [[Security]], not to a public issue.
