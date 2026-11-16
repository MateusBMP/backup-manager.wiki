# backup-manager

`bkm` backs up **MariaDB databases** and **Laravel `storage/` directories**, grouped by **environment**. You manage everything from one full-screen terminal UI: environments, schedules, backups, live jobs, retention and the service. A **user-level systemd service** runs the schedules and serves a read-only **HTTP API**.

> **Status: released.** Versions are published on [npm](https://www.npmjs.com/package/@mateusbmp/backup-manager) as `@mateusbmp/backup-manager`, and packages for Debian, Ubuntu and Arch are attached to each [release](https://github.com/MateusBMP/backup-manager/releases). Every supported distribution is tested in CI; see [[Installation]].

## How it works, in one paragraph

An **environment** (for example `production`) has any number of Laravel projects and databases, an optional cron schedule and a retention policy. A run dumps each database with `mariadb-dump` into a gzip file and archives each project's directories into a `tar.gz`, in a temporary directory that is renamed only when the run finishes, with a `manifest.json` that records sizes, SHA-256 checksums, durations and errors. Every run is its own process, so closing the UI or losing the SSH connection does not stop it. The service (`bkm daemon`) is a systemd **user** unit: it runs the schedules, catches up on runs missed while the machine was off, and applies the retention policy after each complete backup.

## Principles

- **No root.** The service is a user unit. Nothing is installed or run with sudo, and there is no cron entry.
- **Secrets stay out of sight.** Database credentials reach `mariadb-dump` only through a temporary 0600 option file: never on a command line, in a log or in an API response.
- **A backup is either whole or marked.** A backup is `complete` when every item succeeded and `partial` when some failed; an unfinished run leaves nothing behind.
- **One file of configuration.** A JSON file validated against a schema, written atomically by the UI with only the values you changed.
- **The API only reads.** It cannot start, stop or delete anything.

## Pages

- [[Architecture]]: concepts, files on disk, components, jobs
- [[Installation]]: supported systems, packages, npm, building from source
- [[Usage]]: first run, the UI, the service, the command line
- [[Configuration]]: the config file, schedules, retention, every key
- [[HTTP API]]: routes and authentication
- [[Troubleshooting and Recovery]]: `bkm doctor`, service problems, restoring a backup
- [[Security]]: reporting vulnerabilities, threat model and defences
- [[Development]]: running from source, tests, CI, packaging, releases

## Security

Report vulnerabilities privately with GitHub's [vulnerability reporting](https://github.com/MateusBMP/backup-manager/security/advisories/new), never in a public issue. See [[Security]] and [SECURITY.md](https://github.com/MateusBMP/backup-manager/blob/main/SECURITY.md).

## License

Copyright (C) 2026 MateusBMP. Free software under the GNU General Public License, version 3 only (`GPL-3.0-only`), with ABSOLUTELY NO WARRANTY, to the extent permitted by law. See [LICENSE](https://github.com/MateusBMP/backup-manager/blob/main/LICENSE) and [NOTICE](https://github.com/MateusBMP/backup-manager/blob/main/NOTICE).

Versions up to and including 0.3.1 were published under the MIT licence and keep it. The Node.js libraries that `bkm` runs on keep their own licences (MIT, ISC, BlueOak-1.0.0); the packages install them with their licence files and a `THIRD-PARTY-LICENSES.txt`.

`bkm --version` prints the version, copyright and licence; `bkm --help` and the help overlay of the UI (`?`) name them too.
