# HTTP API

The service serves a **read-only** API, at `http://127.0.0.1:8080` by default (see `api.*` in [[Configuration]]). OpenAPI docs are at `/docs`, and the document itself at `/openapi.json`.

| Route | Returns |
|---|---|
| `GET /health` | status, version, uptime, next scheduled runs |
| `GET /environments` | summaries: counts, sizes, last backup, `nextRun`, running |
| `GET /environments/{env}` | the summary plus `backupDir`, effective retention and `disk` (total, free, used bytes) |
| `GET /environments/{env}/projects` | name, path, include, exclude |
| `GET /environments/{env}/projects/{project}/backups?limit=` | the project's item in each backup, with its databases, newest first |
| `GET /environments/{env}/databases` | name, type, project, host, port, socket, schemas (**never** user, password or extra args) |
| `GET /environments/{env}/backups?status=&limit=` | backups, newest first |
| `GET /environments/{env}/backups/{id}` | one backup with every item from its manifest |
| `GET /jobs?limit=` | recent jobs |

There are no routes that start, stop, change or delete anything.

## Authentication

When `api.token` or `api.tokenFile` is set, every route except `/health`, `/docs` and `/openapi.json` needs `Authorization: Bearer <token>`. If the API binds to a non-loopback address without a token, the service logs a warning.

```sh
curl -s http://127.0.0.1:8080/environments | jq
curl -s -H "Authorization: Bearer $(cat ~/.config/backup-manager/api.token)" http://127.0.0.1:8080/jobs
```

Prefer `api.tokenFile` (a file readable only by you) over `api.token` in the config. To reach the API from another machine, keep it on loopback and use an SSH tunnel or a reverse proxy with TLS: the API itself speaks plain HTTP.

## Turning it off

Set `api.enabled` to `false` (Settings screen). The service keeps scheduling without it.
