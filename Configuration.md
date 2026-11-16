# Configuration

The config is one JSON file, normally edited from the UI ([[Usage]]).

- **Location:** `--config` (or `-c`), then `$BKM_CONFIG`, then `$XDG_CONFIG_HOME/backup-manager/config.json` (normally `~/.config/backup-manager/config.json`).
- **Saving:** the UI writes it atomically with mode 0600 and keeps the previous version as `config.json.bak`. It writes only non-default values. If the file changed on disk since it was loaded, the UI reloads it instead of overwriting.
- **Editor support:** [`config.schema.json`](https://github.com/MateusBMP/backup-manager/blob/main/config.schema.json) gives editors autocompletion and validation through the `$schema` key. See [`config.example.json`](https://github.com/MateusBMP/backup-manager/blob/main/config.example.json) for a complete example.
- **Errors** are reported by JSON path, e.g. `environments[0].schedule: invalid cron expression`.
- **Reloading:** the service re-reads the file when it changes, and on `systemctl --user reload bkm`. An invalid file is refused: the service keeps the previous configuration and logs the error.

## Passwords

Prefer `passwordFile` over `password`, and `api.tokenFile` over `api.token`: the config then holds no secret. Either way, credentials reach `mariadb-dump` only through a temporary 0600 option file, never on the command line.

A database with a `laravel` source reads `DB_HOST`, `DB_PORT`, `DB_SOCKET`, `DB_USERNAME`, `DB_PASSWORD` and `DB_DATABASE` from the project's `.env`; any field set in the config wins.

## Schedules

Each environment can have a `schedule`, which is a cron expression. Without one, it is backed up only on demand.

| Expression | Meaning |
|---|---|
| `30 3 * * *` | daily at 03:30 |
| `0 */6 * * *` | every 6 hours |
| `0 2 * * 1-5` | weekdays at 02:00 |
| `0 4 1 * *` | monthly on the 1st at 04:00 |
| `*/30 * * * * *` | every 30 seconds (6 fields: seconds first) |

- Times are in `settings.timezone`, or the system timezone when it is not set. The editor shows a description and the next three runs as you type.
- **Catch-up:** if the service was down when a run was due (for example, the machine was off), that run happens once when the service starts again.
- An environment never runs twice at the same time. A run that is due while the previous one is still going is skipped and logged. `settings.maxConcurrentJobs` limits how many environments run at once.

## Retention

A backup is kept when **either** rule keeps it:

- `retention.keepLast`: the newest N complete backups (default 7; 0 disables the rule);
- `retention.keepDays`: complete backups younger than N days (default 30; 0 disables the rule).

The newest complete backup is always kept. Partial and incomplete backups are kept while they are younger than `keepDays` or newer than the newest complete backup, so the failures since the last good run stay available for inspection.

An environment can override both rules (`environments[].retention`). The policy runs after every complete backup when `settings.autoPrune` is on, and from the **Prune** screen, which first shows what would be deleted. Pruning also removes `.tmp-<id>` directories that interrupted runs left behind more than a day ago.

## What a project archives

`include` lists directories relative to the project root (default `storage/app`); `exclude` lists glob patterns relative to the project root. A pattern that ends in `/**` leaves the files out but keeps the now empty directory, so the structure survives a restore. An `include` that does not exist, is a symbolic link or points outside the project is skipped with a warning; when none is left, the item fails.

## Every key

Generated from the schema (`npm run schema`):

<!-- config-reference:start -->
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `1` | `1` | Config format version. |
| `settings` | object | | Global settings. |
| `settings.backupDir` | string |  | Root directory for backups. Default: $XDG_DATA_HOME/backup-manager/backups. |
| `settings.stateDir` | string |  | Directory for jobs, logs, locks and schedule state. Default: $XDG_STATE_HOME/backup-manager. |
| `settings.compressLevel` | integer 1–9 | `6` | gzip compression level for dumps and archives (1 fastest … 9 smallest). |
| `settings.autoPrune` | boolean | `true` | Apply the retention policy after every successful backup. |
| `settings.timezone` | string |  | IANA timezone for schedules, e.g. 'America/Sao_Paulo'. Default: the system timezone. |
| `settings.maxConcurrentJobs` | integer 1–16 | `1` | Maximum scheduled jobs the daemon runs at the same time. |
| `retention` | object | | Retention policy. A backup is kept when either rule keeps it. |
| `retention.keepLast` | integer ≥ 0 | `7` | Keep the newest N complete backups (0 disables this rule). |
| `retention.keepDays` | integer ≥ 0 | `30` | Keep complete backups younger than N days (0 disables this rule). |
| `api` | object | | Read-only HTTP API served by `bkm daemon`. |
| `api.enabled` | boolean | `true` | Serve the read-only HTTP API from the daemon. |
| `api.host` | string | `"127.0.0.1"` | Address to bind. |
| `api.port` | integer 1–65535 | `8080` | TCP port. |
| `api.token` | string |  | Bearer token required by every route except /health, /docs and /openapi.json. |
| `api.tokenFile` | string |  | File containing the bearer token (alternative to token). |
| `environments[]` | object[] | | Environments, in display order. |
| `environments[].name` | string |  | Environment name: lowercase letters, digits, '-' and '_'. |
| `environments[].schedule` | string |  | Cron expression (5 or 6 fields) for automatic backups. Omit for manual only. |
| `environments[].backupDir` | string |  | Backup directory used as-is. Default: <settings.backupDir>/<name>. |
| `environments[].retention` | object | | Per-environment retention override. |
| `environments[].retention.keepLast` | integer ≥ 0 |  | Overrides the global keepLast. |
| `environments[].retention.keepDays` | integer ≥ 0 |  | Overrides the global keepDays. |
| `environments[].projects[]` | object[] | | Laravel projects whose storage is archived. |
| `environments[].projects[].name` | string |  | Project name: lowercase letters, digits, '-' and '_'. |
| `environments[].projects[].path` | string |  | Absolute path to the Laravel project root (the directory with artisan). |
| `environments[].projects[].include` | string[] | `["storage/app"]` | Directories to archive, relative to the project root. |
| `environments[].projects[].exclude` | string[] | `["storage/framework/{cache,sessions,views}/**","storage/logs/**","**/.gitignore"]` | Glob patterns (relative to the project root) to leave out. 'dir/**' keeps the empty directory. |
| `environments[].databases[]` | object[] | | Databases dumped with mariadb-dump. |
| `environments[].databases[].name` | string |  | Database name: lowercase letters, digits, '-' and '_'. |
| `environments[].databases[].source` (type `laravel`) | object | | Read the connection from a Laravel project's .env; any field set here wins. |
| `environments[].databases[].source.type` | `"laravel"` |  |  |
| `environments[].databases[].source.project` | string |  | Project (in the same environment) whose .env provides DB_* values. |
| `environments[].databases[].source.host` | string |  | Server host. |
| `environments[].databases[].source.port` | integer 1–65535 |  | Server port. |
| `environments[].databases[].source.socket` | string |  | Unix socket path (instead of host/port). |
| `environments[].databases[].source.user` | string |  | User name. |
| `environments[].databases[].source.password` | string |  | Password. Prefer passwordFile. |
| `environments[].databases[].source.passwordFile` | string |  | File containing the password (first line). |
| `environments[].databases[].source.database` | string |  | Overrides DB_DATABASE. |
| `environments[].databases[].source` (type `connection`) | object | | An explicit MariaDB/MySQL connection. |
| `environments[].databases[].source.type` | `"connection"` |  |  |
| `environments[].databases[].source.host` | string |  | Server host. |
| `environments[].databases[].source.port` | integer 1–65535 |  | Server port. |
| `environments[].databases[].source.socket` | string |  | Unix socket path (instead of host/port). |
| `environments[].databases[].source.user` | string |  | User name. |
| `environments[].databases[].source.password` | string |  | Password. Prefer passwordFile. |
| `environments[].databases[].source.passwordFile` | string |  | File containing the password (first line). |
| `environments[].databases[].source.schemas` | string[] |  | Schemas (databases) to dump into one file. |
| `environments[].databases[].extraArgs` | string[] | `[]` | Extra arguments for mariadb-dump, e.g. ['--ignore-table=app.sessions']. |
<!-- config-reference:end -->
