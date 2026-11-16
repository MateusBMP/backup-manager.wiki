# Security

## Reporting a vulnerability

Do not open a public issue. Report it privately with GitHub's [**Report a vulnerability**](https://github.com/MateusBMP/backup-manager/security/advisories/new) form (the repository's *Security* tab). Only the maintainers see it. The full policy, including what is in scope and what to expect, is in [SECURITY.md](https://github.com/MateusBMP/backup-manager/blob/main/SECURITY.md).

Only the latest release and the latest commit on `main` are supported; fixes are not backported to older releases.

## Threat model in short

`bkm` runs as an ordinary user and holds what that user can already read: database credentials, dumps and project files. It adds no privilege; the goal is that it does not leak them either.

| Who | What they must not be able to do |
|---|---|
| Another local user | Read database passwords, the API token, dumps, archives, job logs or the config; see credentials in the process list |
| A client of the HTTP API | Change, start or delete anything; read database users, passwords or extra dump arguments; read anything without the token when one is set |
| A host on the network | Reach the API at all with the default settings (it listens on loopback) |
| The content of a project or database | Make the archive include files outside the project; inject options into `mariadb-dump`, `systemctl` or a shell |
| A failure (crash, kill, full disk) | Leave a directory that looks like a finished backup |

## Defences

- **No root, no sudo.** The service is a systemd user unit. Every `systemctl`, `journalctl` and `loginctl` call is made with `--user`, as an argument list: no shell is ever involved.
- **Credentials never on a command line.** They are written to a temporary option file created with mode 0600 (and exclusively, so an existing file is never reused), passed with `--defaults-extra-file`, and removed after the dump. They do not appear in argv, logs, job events or API responses.
- **Private files.** The config is written with mode 0600; backup, state, job and log directories with 0700 and their files with 0600.
- **A read-only API.** It has no route that changes anything. It listens on `127.0.0.1` by default; a token is compared in constant time; binding to another address without a token logs a warning. Database routes never return the user, the password or `extraArgs`.
- **Whole or nothing.** A run writes into `.tmp-<id>` and renames it only after the manifest is written. An interrupted run is discarded, and a directory without a manifest is never treated as a backup.
- **Contained archives.** An `include` that leaves the project root, or that is a symbolic link, is skipped with a warning; symbolic links inside the archived directories are stored as links, not followed.
- **Checksums.** The manifest records the SHA-256 of every file, so a damaged or altered backup can be detected before a restore ([[Troubleshooting and Recovery#restoring-a-backup]]).
- **Supply chain.** Dependencies are pinned by `package-lock.json`; npm releases are staged by CI with provenance and approved by a maintainer with two-factor authentication; CodeQL scans the code and the workflows; Dependabot proposes updates weekly.

## Known limitations

These are documented, not vulnerabilities:

- **Backups are not encrypted.** Anyone who can read the backup directory as you (or as root) can read the dumps. Put the directory on encrypted storage, or encrypt copies you send elsewhere.
- **A `password` or `api.token` written in the config** is stored in plain text (in a 0600 file). `passwordFile` and `api.tokenFile` keep secrets out of the config, but those files are plain text too.
- **The API speaks plain HTTP.** Keep it on loopback and reach it through an SSH tunnel or a TLS reverse proxy.
- **Root, and anyone who can act as your user,** can read everything `bkm` reads and writes.
- **`extraArgs`** are passed to `mariadb-dump` as written: whoever can edit your config can change what is dumped.
