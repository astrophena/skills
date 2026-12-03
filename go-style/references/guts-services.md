# GUTS service profile

GUTS means Go, Unix, TypeScript, and SQLite.
Use this profile for GUTS repositories and new personal services using this stack.
The user's stack choice and repository architecture take precedence.

## Service shape

- Keep a service in one process unless deployment or isolation requires separate processes.
- Prefer one service to microservices.
  Before splitting a service, account for deployment, failures, monitoring, latency, and compatibility.
- Use concrete types for application code.
  Add a consumer interface when callers need substitution or tests must reproduce I/O failures.
- Read configuration from flags, environment variables, or a small file.
  Avoid building a configuration framework.

## Unix and operations

- Prefer Unix sockets, systemd socket activation, ordinary files,
  and command-line workflows over orchestration infrastructure.
- Define how the service starts, signals readiness, shuts down,
  stores state, backs up data, and restores it.
- Use structured, context-aware logs for startup, requests, jobs, failures, and shutdown.
  Preserve request or job identifiers across calls when available.
- Keep a command for local development and a command for repository checks.

If the project uses `go.astrophena.name/base`, read [base-packages.md](base-packages.md).
`base/web/service` and `base/web` handle service lifecycle, HTTP serving,
systemd notification, static assets, and the public/admin endpoint split.

## Data

- Use SQLite when the service can keep its data in a local database.
- Keep transaction boundaries and migration order visible in the calling code.
- Design backup and restore alongside storage,
  accounting for WAL mode and application-consistent snapshots.
- Do not add an ORM, repository layer, or database portability abstraction
  in anticipation of changing databases.
  Add a storage interface when callers need substitution
  or tests need to reproduce a storage failure.

## Web UI

- Render HTML on the server with `templ`.
- Add browser behavior progressively with HTMX.
- Use small TypeScript modules for behavior that belongs on the client.
- Use Preact when client-side state needs components.
- Keep a feature's markup, browser code, and handler close together.

## RPC

Use Plug when the project already defines internal RPC through Plug schemas.
For a new Go-to-Go connection between trusted services,
consider Plug when schema generation, compatibility checks, and inspection are needed.
Do not add another RPC stack for the same connection.
Prefer an in-process call, Unix command, or HTTP handler when it is simpler.
