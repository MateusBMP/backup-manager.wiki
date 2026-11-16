# Architecture

## Concepts

| Concept | Meaning |
|---|---|
| **Environment** | The unit of scheduling, retention and locking, e.g. `production` or `staging`. It has any number of projects and databases. |
| **Project** | A Laravel application. Its `include` directories (default `storage/app`) are archived into `projects/<name>.tar.gz`, minus the `exclude` globs. |
| **Database** | One `mariadb-dump` output (one or more schemas) saved as `databases/<name>.sql.gz`. Credentials come from a project's `.env` (a `laravel` source) or are set explicitly (a `connection` source). |
| **Backup** | A directory `<id>/` (`YYYYMMDD-HHMMSS`) with the files above and a `manifest.json` (sizes, SHA-256, durations, errors). |
| **Job** | One run that backs up one or more environments, in its own process. Its status and an event log live in the state directory. |

## On disk

```
~/.local/share/backup-manager/backups/production/   # <backupDir>/<environment>
├── 20261109-033000/
│   ├── manifest.json
│   ├── databases/shop.sql.gz
│   └── projects/shop.tar.gz
└── .tmp-20261110-033000/                           # in progress; renamed when finished

~/.local/state/backup-manager/
├── jobs/<job-id>.json        # status, trigger, pid, timestamps, result
├── logs/<job-id>.ndjson      # structured events (log, item-start/progress/done, job-done)
├── locks/<environment>.lock  # one run per environment at a time
└── schedule.json             # last scheduled run per environment (for catch-up)

~/.config/backup-manager/config.json      # the configuration (0600), with config.json.bak
~/.config/systemd/user/bkm.service        # the service unit, written by the UI
```

A backup is **complete** when every item succeeded and **partial** when some items failed; the rest are kept and the errors are recorded. A backup without a manifest is **incomplete**. If every item fails, nothing is kept.

Directories are created with mode 0700 and files with mode 0600: backups, manifests, job records and logs are readable only by the user who owns them.

## Components

```
                 ┌──────────────── bkm ────────────────┐
  terminal ────▶ │  UI (React + Ink, full screen)      │       systemd --user
                 │  doctor (CLI)                       │      ┌─────────────────────────┐
                 └──────────────────┬──────────────────┘      │ bkm daemon              │
                                    ▼                         │  scheduler (croner)     │
                              core/services.ts ◀──────────────│  catch-up · reload      │
         ┌─────────────┬────────────┼──────────────┬─────────┤  HTTP API (Hono)        │
         ▼             ▼            ▼              ▼         └─────────────────────────┘
   config/store   jobs/runner   backup/catalog   service/manager ──▶ systemctl --user
   (JSON, zod)        │         backup/prune
                      ▼
            bkm __job <id>  (detached from the UI, a child of the daemon)
               └─ backup/pipeline ─┬─ mariadb-dump → gzip
                                   └─ tar.gz (node-tar + globs)
```

| Component | Runs as | Purpose |
|---|---|---|
| `bkm` | you, in a terminal | The full-screen UI: everything is managed here, including installing the service |
| `bkm daemon` | you, as the systemd user unit `bkm.service` | Runs the schedules, catches up on missed runs, reloads the config, serves the HTTP API |
| `bkm __job <id>` | you, one process per run | Performs one backup job (internal; started by the UI or the daemon) |
| `bkm doctor` | you | Checks the config, tools, directories, project access, database connections and the service |

All of them are the same program and share one facade (`core/services.ts`), so the UI, the command line, the daemon and the API cannot disagree about what a backup or a job is.

## A backup run

1. The job takes the environment's lock (`locks/<environment>.lock`). A second run of the same environment is refused while the first is going; a lock whose process is gone is taken over.
2. Items are written into `.tmp-<id>/`: each database through `mariadb-dump --single-transaction --quick --routines --triggers --events --hex-blob`, piped into gzip; each project as a `tar.gz` of its `include` directories, filtered by its `exclude` globs. A pattern like `dir/**` leaves the files out but keeps the empty directory, so the structure survives a restore.
3. The manifest is written with every item's size, SHA-256, duration, status and error.
4. The directory is renamed to `<id>/`. Until then the backup does not exist for the catalog, so a crash never leaves something that looks like a backup.
5. After a **complete** backup, the retention policy is applied (`settings.autoPrune`).

## Jobs

Every backup runs in its own process (`bkm __job <id>`):

- **Started from the UI**, the job is **detached** in its own session. Quitting the UI or losing the SSH connection does not stop it. Open `bkm` again and **Jobs** shows it, live.
- **Started by the service**, the job is a normal child of the daemon. It stays in the service's cgroup, so `systemctl --user stop bkm` shuts it down cleanly.
- **Stopping** a job (`x`) signals its whole process group, so `mariadb-dump` stops too, and the unfinished backup is discarded. If a job's process disappears, the job is marked failed.

The UI follows a job by reading its event log (`logs/<job-id>.ndjson`), so it shows the same progress whether the job was started by the UI, by the service or before the UI was opened.

## The service

`bkm daemon` is what the unit starts. It:

- schedules every environment that has a `schedule` (cron expressions, in `settings.timezone`);
- **catches up**: `schedule.json` records the last scheduled run of each environment, so a run that was due while the service was down happens once when it starts again;
- **reloads** the config when the file changes or on `SIGHUP` (`systemctl --user reload bkm`); an invalid config is refused and the previous one stays in use;
- limits how many environments run at once (`settings.maxConcurrentJobs`) and skips a run that is due while the previous one is still going;
- **stops gracefully**: it stops scheduling and waits up to 5 minutes for running jobs, then cancels them;
- serves the read-only [[HTTP API]].

Every `systemctl`, `journalctl` and `loginctl` call is made with `--user`, as an argument list (never through a shell, never with sudo).

## Configuration store

The config schema is defined once (zod) and is the source of `config.schema.json` and of the table in [[Configuration]]. There is one writer: it writes only non-default values, atomically, with mode 0600, keeps the previous file as `config.json.bak`, and refuses to overwrite a file that changed on disk since it was loaded.
