# Installation

> Packages for Debian, Ubuntu and Arch are attached to each [release](https://github.com/MateusBMP/backup-manager/releases), and every version is on [npm](https://www.npmjs.com/package/@mateusbmp/backup-manager). There is no package repository yet. Installing enables nothing: you set `bkm` up from its UI, as the user who will own the backups ([First run](#first-run)).

## Supported systems

Linux with **systemd** (user services) and **Node.js 22 or later**.

| Distribution | Node.js 22+ comes from | Package | Tested in CI |
|---|---|---|---|
| Debian 12 (bookworm) | NodeSource (the distribution has 18) | `.deb` | built, linted, installed, run and removed in the distribution's container |
| Debian 13 (trixie) | NodeSource (the distribution has 20) | `.deb` | same |
| Ubuntu 24.04 LTS | NodeSource (the distribution has 18) | `.deb` | same |
| Ubuntu 26.04 LTS | the distribution (22) | `.deb` | same |
| Fedora 44 | the distribution (`nodejs`) | none: `make install` from the release tarball | installed, run and uninstalled in the distribution's container |
| Arch Linux | the distribution (`nodejs`, or an LTS `nodejs-lts-*`) | `.pkg.tar.zst` | built, linted, installed, run and removed in the distribution's container |

- "Run" means: `bkm --version`, `bkm doctor`, and a real scheduled backup of a project through `bkm daemon`, with its manifest, archive and API checked.
- The unit and UI tests run on Node.js 22, 24 and 26, and the integration tests against MariaDB 11, on every push.
- Containers have no systemd, so the user service itself is not started in CI; its `systemctl` calls are tested against a fake.
- Derivatives (Manjaro, Linux Mint, Pop!_OS, ...) are expected to work but are not tested in CI. Development happens on Manjaro.
- Any other Linux with systemd and Node.js 22 or later can use [npm](#with-npm).

## Requirements

- MariaDB client tools, for database backups: `mariadb-dump` (or `mysqldump`) and `mariadb` (or `mysql`).

  | Debian / Ubuntu | Fedora | Arch |
  |---|---|---|
  | `sudo apt install mariadb-client` | `sudo dnf install mariadb` | `sudo pacman -S mariadb-clients` |

- A database user that can dump, for example:

  ```sql
  CREATE USER 'backup'@'localhost' IDENTIFIED BY '…';
  GRANT SELECT, SHOW VIEW, TRIGGER, EVENT, LOCK TABLES, PROCESS ON *.* TO 'backup'@'localhost';
  ```
- **Read access** to the Laravel project directories and their `.env` files. The service runs as your user, so if the projects belong to `www-data`, add yourself to that group (`sudo usermod -aG www-data $USER`, then log in again). `bkm doctor` checks this.

## Node.js 22 on Debian 12/13 and Ubuntu 24.04

These releases ship an older Node.js, so the `.deb` cannot be installed until a newer `nodejs` package is available. NodeSource provides one (this is what CI uses):

```sh
sudo apt-get install -y ca-certificates curl gnupg
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_22.x nodistro main" \
  | sudo tee /etc/apt/sources.list.d/nodesource.list
sudo apt-get update
```

Ubuntu 26.04, Fedora 44 and Arch need nothing extra.

## From a release

Download the file for your distribution from the [latest release](https://github.com/MateusBMP/backup-manager/releases/latest), together with `SHA256SUMS`. `<v>` is the version.

| Distribution | Command |
|---|---|
| Debian 12 | `sudo apt install ./backup-manager_<v>_debian12_all.deb` |
| Debian 13 | `sudo apt install ./backup-manager_<v>_debian13_all.deb` |
| Ubuntu 24.04 | `sudo apt install ./backup-manager_<v>_ubuntu2404_all.deb` |
| Ubuntu 26.04 | `sudo apt install ./backup-manager_<v>_ubuntu2604_all.deb` |
| Arch Linux / Manjaro | `sudo pacman -U backup-manager-<v>-1-any.pkg.tar.zst` |
| Fedora and others | `tar xf backup-manager-<v>.tar.gz && cd backup-manager-<v> && sudo make install` |

Check the downloads first: `sha256sum -c SHA256SUMS --ignore-missing`. Then go to [First run](#first-run).

The packages and the tarball carry the program already built, with the Node.js libraries it uses, so installing them needs neither npm nor the npm registry.

## With npm

```sh
npm install -g @mateusbmp/backup-manager   # puts `bkm` on your PATH
```

This installs into npm's global prefix for your user or system, on any distribution. It is the same program as in the packages.

## Other distributions: make install

From the release tarball (nothing is built, only copied):

```sh
tar xf backup-manager-<v>.tar.gz && cd backup-manager-<v>
sudo make install
sudo make uninstall  # later
```

- Every installed path is recorded in `/var/lib/backup-manager-install.manifest`; running `make install` again upgrades.
- It refuses to overwrite a file it did not install (for example one from a package) and changes nothing in that case.
- If a copy fails, the files are put back as they were.
- `make uninstall` removes exactly the recorded files. Configs, backups, job history and each user's `bkm.service` are kept.

## From source

Building needs Node.js 22 or later with npm, and access to the npm registry.

```sh
git clone https://github.com/MateusBMP/backup-manager.git
cd backup-manager
```

| To get | Run |
|---|---|
| `bkm` in npm's global prefix | `npm ci && npm run build && npm install -g .` |
| A system install with a manifest | `make && sudo make install` |
| The Arch package | `make arch-pkg && sudo pacman -U packaging/arch/backup-manager-*.pkg.tar.zst` |
| The `.deb` | `make dist && tar xf backup-manager-*.tar.gz && cd backup-manager-*/ && cp -r packaging/debian debian && dpkg-buildpackage -us -uc -b && sudo apt install ../backup-manager_*_all.deb` |

`make` builds `bundle/`: the program and its runtime libraries, installed from `package-lock.json`. `make dist` packs the tree with that bundle into the release tarball, and the packages are built from the tarball, so the distribution's own tools never need npm.

## First run

Run `bkm` in a terminal, as the user who will own the backups. With no config file, the UI walks you through two steps:

1. **Settings:** where backups go and how long to keep them. This writes `~/.config/backup-manager/config.json`, which keeps only the values you changed.
2. **First environment:** name, an optional schedule, then projects and databases. You can also add them later. Choose **Install** when asked, and the service starts running your schedules.

`bkm doctor` checks everything afterwards: config, tools, directories, project access, database connections and the service. See [[Usage]].

## Upgrading and removing

- **After an upgrade**, a running service keeps the previous code until it is restarted: `systemctl --user restart bkm` (or **Restart** on the Service screen).
- The unit stores absolute paths to `node` and `bkm`. If either one moves (an nvm upgrade, or a switch from npm to a package), `bkm doctor` and the UI flag the unit as **outdated**: choose **Install / update** on the Service screen.
- **Removing** `bkm` (`apt remove`, `pacman -R`, `make uninstall`, `npm uninstall -g`) keeps every user's config, backups, job history and unit. Remove the unit first with **Uninstall** on the Service screen, or afterwards:

  ```sh
  systemctl --user disable --now bkm
  rm ~/.config/systemd/user/bkm.service && systemctl --user daemon-reload
  ```

## Installed layout

| Path | Contents |
|---|---|
| `/usr/bin/bkm` | a link to the program |
| `/usr/lib/backup-manager/` | `dist/cli.js`, `package.json`, `config.schema.json`, `config.example.json`, `node_modules/` (the runtime libraries, each with its licence file) |
| `/usr/share/licenses/backup-manager/` | `LICENSE`, `NOTICE`, `THIRD-PARTY-LICENSES.txt` (Arch, `make install`) |
| `/usr/share/doc/backup-manager/` | `README.md`, the example config; on Debian and Ubuntu also `copyright`, `NOTICE` and `THIRD-PARTY-LICENSES.txt` |
| `~/.config/backup-manager/config.json` | your configuration (written by the UI) |
| `~/.config/systemd/user/bkm.service` | your service unit (written by the UI) |
| `~/.local/share/backup-manager/backups/` | backups, unless `settings.backupDir` says otherwise |
| `~/.local/state/backup-manager/` | jobs, logs, locks and schedule state |

With npm, the program is in npm's global prefix instead of `/usr/lib/backup-manager`.
