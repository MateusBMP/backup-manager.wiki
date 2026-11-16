# Usage

Everything is done in the full-screen UI: run `bkm` in a terminal. The command line is deliberately small ([Command line](#command-line)).

## The UI

```
 ▓▒░ backup-manager ░▒▓                      host · service ● active · 2 envs · 12:04
╭──────────────────╮ ╭─ Environments ───────────────────────────────────────────────╮
│ ● Dashboard      │ │ ❯ production  2 db · 1 proj   14 bkp   3.1 GiB  ✔ 2h  ⏱ 03:30 │
│   Environments   │ │   staging     1 proj           6 bkp 220 MiB  ⚠ 1d  ⏱ —     │
│   Backups        │ ╰──────────────────────────────────────────────────────────────╯
│   Jobs         1 │ ╭─ Running ────────────────────────────────────────────────────╮
│   New backup     │ │ ⠹ production · database shop  ████████░░░░ 1/2  41s  schedule│
│   Prune          │ ╰──────────────────────────────────────────────────────────────╯
│   Service        │ ╭─ Recent backups ─────────────────────────────────────────────╮
│   Doctor         │ │ ✔ production  20261109-033000  complete   1.6 GiB  9h ago    │
│   Settings       │ ╰──────────────────────────────────────────────────────────────╯
╰──────────────────╯
 ↑↓ move  ⏎ backups  r run now  n new backup  e environments  ctrl+←↓→ zones  ? help  q quit
```

| Screen | What you can do |
|---|---|
| **Dashboard** | Environments at a glance, running jobs with progress, recent backups. `r` runs the selected environment now. |
| **Environments** | `a` add, `⏎` edit, `d` delete (backups on disk are kept), `b` its backups, `r` run now. |
| **Environment editor** | Name, schedule with a live preview, backup dir and retention overrides, plus its projects and databases. Projects detect `artisan`. Databases have a **Test connection** action. |
| **Backups** | Per environment (`←→`), filter by status (`f`), `⏎` details with every item, checksum and error. |
| **Jobs** | Every run with its trigger (`ui`, `schedule`, `catch-up`). `⏎` follows one live, `x` stops it. |
| **New backup** | Pick environments, then items, then confirm. The job starts detached and opens its live view. |
| **Prune** | A dry run of the retention policy. `p` applies it after confirmation. |
| **Service** | State, linger and outdated badges; install, start, stop, restart, reload and uninstall; journal tail; next runs; API address. |
| **Doctor** | The same checks as `bkm doctor`; `r` runs them again. |
| **Settings** | Storage, retention, scheduler and API settings. |

**Keys:** `↑↓`/`j k` move · `g G`/`Home End` first/last · `PgUp PgDn` · `⏎` open · `Esc` back · `Tab` switches between the sidebar and the content (in forms, it moves to the next field) · `1`–`9` jump to a menu entry · `n` new backup · `e` environments · `s` service · `Ctrl-S` saves a form · `?` help · `q` quit.

**Buttons and zones:** every action on the footer line is also a button. `Ctrl+↓` focuses the footer as a button bar (`[ save ] [ cancel ] …`); `←→` picks a button, `⏎` presses it, and `Esc` or `↑` returns. `Ctrl+←` focuses the sidebar, and `Ctrl+→` or `Ctrl+↑` returns to the content. `Alt` works in place of `Ctrl`. Use these in terminals that swallow chords like `Ctrl-S` (Termius, or any terminal with XON/XOFF flow control): every form can be saved with its **save** button, and screens you reached from another one get a **back** button.

Below 90 columns the sidebar becomes a tab bar, and below 60×16 the UI asks you to resize. `NO_COLOR` is honored.

The help overlay (`?`) lists the keys and shows the version, copyright and licence.

## Running a backup

- **Now:** `r` on the Dashboard or on Environments runs the selected environment. **New backup** (`n`) lets you pick several environments and only some of their items.
- **On a schedule:** give the environment a cron expression ([[Configuration#schedules]]) and install the service.

A backup started from the UI runs detached: quitting the UI or losing the SSH connection does not stop it. Open `bkm` again and **Jobs** shows it, live. `x` stops a job; its unfinished backup is discarded. See [[Architecture#jobs]].

After each **complete** backup, the retention policy is applied (`settings.autoPrune`). **Prune** shows what the policy would delete before you apply it by hand.

## The service

The service is a **user-level** systemd unit, `~/.config/systemd/user/bkm.service`. Setting it up never uses sudo or root. You install and manage it from the **Service** screen (onboarding also offers to install it):

| Action | What it does |
|---|---|
| **Install / update** | Writes the unit, runs `daemon-reload` and `enable --now`, and enables lingering. If the unit is outdated, it is rewritten and the service restarted. Running it again when nothing changed does nothing. |
| **Start / Stop / Restart** | `systemctl --user start\|stop\|restart bkm` |
| **Reload config** | `systemctl --user reload bkm` (SIGHUP) |
| **Uninstall** | `disable --now`, removes the unit, `daemon-reload`. Config, backups and job history are kept. |

The same unit can be handled with the usual tools:

```sh
systemctl --user status bkm
systemctl --user reload bkm      # re-read config.json (it also reloads by itself when the file changes)
systemctl --user restart bkm
journalctl --user -u bkm -f      # scheduler and job log
```

- **Lingering:** **Install / update** runs `loginctl enable-linger $USER`. This lets the service start at boot and keep running after you log out. On most systems this needs no root. If your system refuses it, the install still succeeds, with a warning that the service only runs while you are logged in.
- **Stopping:** on `systemctl --user stop bkm`, the daemon stops scheduling and waits up to 5 minutes for running jobs. Then it cancels them; an unfinished backup is discarded.

Problems with the service (no user session, an outdated unit, the journal of a system user) are in [[Troubleshooting and Recovery]].

## Command line

| Command | Purpose |
|---|---|
| `bkm` | Full-screen UI. Without a terminal (TTY), it prints help and exits 2. |
| `bkm doctor [--no-db]` | Check everything; prints ✔/!/✘ and exits 1 when something fails. |
| `bkm daemon` | The service process. systemd starts it; you can also run it in the foreground to debug. |

Global options: `-c/--config <path>`, `-v/--version` (version, copyright and licence), `-h/--help`.

Exit codes: `0` ok, `1` failure, `2` config or usage error (also when there is no config yet), `3` the environment is already being backed up.
