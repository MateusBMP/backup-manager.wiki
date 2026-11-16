# Development

## Running from source

Node.js 22 or later with npm. Nothing is installed system-wide and no root is needed.

```sh
npm ci                    # also installs the git hooks (husky)
npm run dev               # run the CLI from source (tsx), e.g. npm run dev -- doctor
npm test                  # unit + UI tests (vitest)
npm run coverage          # with the coverage gate (lines/statements/functions ≥ 85%, branches ≥ 75%)
npm run test:integration  # real MariaDB, see below
npm run lint              # Biome (format + lint); `npm run format` fixes
npm run typecheck         # tsc --noEmit (TypeScript 7, strict)
npm run schema            # regenerate config.schema.json and the table in the wiki's Configuration page
npm run build             # tsup → dist/cli.js
npm run verify            # schema check + typecheck + lint + coverage + build (same as pre-push and CI)
```

To try a change without touching your real setup, point `bkm` at a scratch config: `npm run dev -- -c /tmp/bkm/config.json` (set `settings.backupDir` and `settings.stateDir` in it).

## Repository layout

```
src/
  cli.tsx        entry point
  cli/           commander program: default = UI, doctor, daemon, hidden __job
  core/          no React here
    config/      schema (zod, the single source of truth), load, store (the only writer), defaults
    backup/      pipeline, mariadb, archive, catalog, manifest, retention, prune, lock
    jobs/        store (JSON status), events (NDJSON), runner (spawns `bkm __job`)
    daemon/      scheduler, catch-up, reload, graceful stop
    service/     systemd user unit: every systemctl/journalctl/loginctl call goes through one runner
    services.ts  the only facade used by the CLI, the UI, the API and the daemon
  api/           read-only HTTP API (Hono, OpenAPI)
  ui/            full-screen UI (React + Ink): App, screens, components, hooks, theme
  legal.ts       copyright and licence notices (--version, --help, the help overlay)
scripts/         schema.ts, release-check.ts, release-bump.ts, release-build.sh, third-party-licenses.mjs
packaging/       arch/ (PKGBUILD), debian/, manifest.sh (make install / uninstall)
tests/           api/, cli/, core/, daemon/, ui/, scripts/, integration/, ci/, fixtures/
Makefile         bundle, install, dist, arch-pkg
```

## Conventions

- `src/core/` never imports React, and everything outside it goes through `core/services.ts`.
- The config has one writer, `core/config/store.ts`.
- Secrets never go into argv, logs or API responses.
- In the UI: colours only from `ui/theme.ts`; every screen action is declared once (`useHints`), which makes it both a key and a footer button; sizes come from the App context.
- Every behaviour change comes with tests, and with the matching wiki page in the same change.

## Tests

| Suite | Command | Needs |
|---|---|---|
| Unit and UI | `npm test` (`npx vitest run tests/core/jobs.test.ts` for one file) | nothing: a fake `mariadb-dump` is put on `PATH` and a fake systemd runner is injected |
| Coverage gate | `npm run coverage` | same |
| Integration | `npm run test:integration` | a MariaDB server (below) |
| Packages | `make dist`, then `docker run --rm -v "$PWD:/src:ro" -v "$PWD/results:/results" IMAGE bash /src/tests/ci/package.sh` | Docker |

- **Integration tests** run only when a database is configured: `BKM_IT_DB_HOST`/`PORT`/`USER`/`PASSWORD` (or `BKM_IT_DB_SOCKET`) and `BKM_IT_DB_NAME` (default `bkm_it`). `BKM_IT_DB_CREATE=1` creates the schema and a table first. Without it, the schema is only read, so the tests are safe against a local server, e.g. `BKM_IT_DB_SOCKET=/run/mysqld/mysqld.sock BKM_IT_DB_NAME=test npm run test:integration`.
- **UI tests** render the real App with `ink-testing-library` at 100 columns and match frames after stripping control characters, because CI forces colour.
- **Package tests** (`tests/ci/package.sh`) run inside a distribution's container (`debian:12`, `debian:13`, `ubuntu:24.04`, `ubuntu:26.04`, `fedora:44`, `archlinux:latest`). They build the package from the release tarball, lint it (lintian, namcap), install it, check `bkm --version` and `bkm doctor`, run a scheduled backup of a project through `bkm daemon` and check its manifest, archive and API, then remove the package and check that nothing is left. On Fedora the same checks run on `make install`, plus an upgrade in place and a refused conflict. The result is `results/package.log` with `PASS`/`FAIL`/`INFO` lines.
- Tests never touch real systemd or real databases, except the opt-in integration tests.

## Git hooks

Pre-commit runs `biome check --write` on staged files. Pre-push runs `npm run verify` and blocks the push if it fails.

## CI

`.github/workflows/ci.yml` runs on pushes to `main`, on pull requests and manually:

| Job | What it does |
|---|---|
| `lint, types & schema` | Biome, `tsc`, and that `config.schema.json` is current |
| `tests (node 22 / 24 / 26)` | the test suite with the coverage gate |
| `integration (MariaDB 11)` | the integration tests against a MariaDB service |
| `build, pack & smoke test` | `npm pack`, installs the tarball into a temp prefix and runs `--help`, `--version`, `doctor` and a short `daemon`; then `make dist` for the next job |
| `package (<distro>)` | `tests/ci/package.sh` in each of the six distribution containers |
| `stage on npm` | pushes to `main` only, after every other job passed; see [Releases](#releases) |

**CodeQL** (`security-extended`) scans the TypeScript and the workflows on pushes, pull requests and weekly. **Dependabot** updates npm packages and actions weekly (dev tools in one PR) and groups security updates into one PR per ecosystem. `@types/node` majors are bumped by hand, since they track the oldest supported Node.js.

## Packaging

- `make` builds `bundle/`: `dist/cli.js` plus the production `node_modules`, installed from `package-lock.json` (type declarations and source maps removed, licence files kept), and `THIRD-PARTY-LICENSES.txt`.
- `make dist` packs the working tree, with `bundle/`, into `backup-manager-<version>.tar.gz`. Everything else is built from that tarball, so the distributions' tools need neither npm nor the network.
- `packaging/debian/` builds the `.deb` (`Depends: nodejs (>= 22)`), `packaging/arch/PKGBUILD` the Arch package, and `packaging/manifest.sh` is `make install` / `make uninstall` with a manifest and rollback.
- The version is written in `package.json`, `package-lock.json`, the PKGBUILD and `packaging/debian/changelog`; a test fails when they disagree.

## Releases

A release is an npm version, a git tag `vX.Y.Z` and a GitHub release with the distribution packages. CI never makes a version public on its own: it **stages** the npm release with `npm stage publish`, and a maintainer approves it with two-factor authentication.

1. **Notes and version.** Write the release notes from the commits since the last tag (`### Added`, `### Changed`, `### Fixed`, `### Security`, `### Removed`, `### Packaging`, each a list of `- ` bullets), then:

   ```sh
   npm run release:bump -- --current                       # the tree's version and the last tag
   npm run release:bump -- minor --notes release/notes.md  # or patch, major, or X.Y.Z
   ```

   It writes the version into every file that carries it and adds the notes to `CHANGELOG.md` and `packaging/debian/changelog`. Commit as `Release X.Y.Z`.
2. **Packages.** `scripts/release-build.sh` builds from the committed HEAD, in Docker, with the same script as CI: the release tarball, a `.deb` for Debian 12/13 and Ubuntu 24.04/26.04, the Arch package and `SHA256SUMS`, in `release/<version>/`. Fedora's `make install` is checked too.
3. **Push `main`.** When every CI job is green, the `stage` job runs `npm run release:check` (`scripts/release-check.ts`). It stages only when the version is not on npm yet, has no `vX.Y.Z` git tag, and is greater than the current `latest`. A prerelease such as `1.2.0-beta.1` gets the `next` dist-tag. The job stages the exact npm tarball that passed the smoke test, with provenance. It then pushes the `vX.Y.Z` tag, which marks the version as staged so later pushes skip it, and creates a **draft** GitHub release with that tarball. Pushes that don't change the version stage nothing.
4. **Finish.** Upload the files of step 2 to the draft and replace its notes with the changelog section, then approve the npm stage and publish the draft:

   ```sh
   gh release upload vX.Y.Z release/X.Y.Z/*.deb release/X.Y.Z/*.zst release/X.Y.Z/*.tar.gz release/X.Y.Z/SHA256SUMS
   npm stage list @mateusbmp/backup-manager   # find the stage id
   npm stage download <stage-id>              # optional: inspect the tarball
   npm stage approve <stage-id>               # publishes it (asks for 2FA)
   gh release edit vX.Y.Z --draft=false
   ```

   To drop a staged version instead, run `npm stage reject <stage-id>`, delete the draft release and the `vX.Y.Z` tag, and bump again (or push a fix and re-run CI).

### One-time setup of npm staging

1. Publish the first version manually, because npm only stages versions of packages that already exist: `npm login && npm publish` from a clean `main` checkout (`prepack` builds `dist/`). Until then, the `stage` job skips with a notice.
2. Create a GitHub environment named `npm` (Settings → Environments).
3. On npmjs.com → package → Settings → **Trusted publishing**, add GitHub Actions with owner `MateusBMP`, repository `backup-manager`, workflow `ci.yml` and environment `npm`. Allow only **stage publish**, not publish. From the terminal:

   ```sh
   npm trust github @mateusbmp/backup-manager --file ci.yml \
     --repository MateusBMP/backup-manager --environment npm --allow-stage-publish
   ```

   Under publishing access, choose "Require two-factor authentication and disallow tokens". CI then needs no stored secret.
