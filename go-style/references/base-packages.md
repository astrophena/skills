# `go.astrophena.name/base` package guide

Use packages from `go.astrophena.name/base` when they simplify the code.
Preserve existing behavior when replacing local code with a package.
Prefer the standard library where it is clearer.

Before use:

1. Check the version in the target repository's `go.mod`.
2. Read `go doc go.astrophena.name/base/<package>` or inspect that version's source.
3. Check how nearby code sets up the package and handles its errors.

## Common choices

| Need                          | Package            | Guidance                                                                                                                                                                                                                              |
| ----------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Command entry point and flags | `base/cli`         | Implement `cli.App`, or use `cli.AppFunc` for a small command. Call `cli.Main`; use `cli.Run` with `cli.Env` in tests. Reuse a command's `doc.go` through `cli.SetDocComment` when the package already follows that pattern.          |
| Command tests                 | `base/cli/clitest` | Use table-driven `clitest.Case` values instead of rebuilding stdin, stdout, stderr, arguments, and environment plumbing.                                                                                                              |
| Structured logging            | `base/logger`      | Pass `context.Context` through the call graph and use `logger.Debug`, `Info`, `Warn`, or `Error` with `slog.Attr` values. Install a logger with `logger.Put`; do not introduce a parallel global logger.                              |
| HTTP server                   | `base/web`         | Use `web.Server` for mux serving, static assets, middleware, CSP, CSRF protection, trusted proxies, debugging, and systemd notification. Use `RespondError`, `RespondJSON`, and `RespondJSONError` so handlers share response policy. |
| Service lifecycle             | `base/web/service` | Implement `PublicService`, `AdminService`, and/or `cli.App`, then call `service.Run`. Add `StatefulService`, `IsActiveChecker`, or `ShutdownHook` only when the service needs those lifecycle features.                               |
| Typed HTTP/JSON client        | `base/request`     | Use `request.Make[T]` with `request.Params`. Select `request.Bytes` or `request.IgnoreResponse` for those response shapes. Supply the caller's context and a custom client when transport policy differs.                             |
| Typed context values          | `base/ctxkey`      | Declare a package-level `ctxkey.Key[T]` with a default. Use it for request-scoped values, not as general dependency injection or mutable global state.                                                                                |
| Synchronization               | `base/syncx`       | Use `Protected[T]`, `Lazy[T]`, `Map[K,V]`, or `LimitedWaitGroup` when the type directly matches the concurrency requirement. Prefer an ordinary mutex or `sync.OnceValue` when that is simpler.                                       |
| systemd integration           | `base/systemd`     | Use `Socket` for named socket activation and `Notify`/`Watchdog` for readiness and watchdog state. Prefer `web.Server` or `web/service` when they already own the lifecycle.                                                          |
| File replacement with backups | `base/safefile`    | Use `WriteFile` to retain timestamped backups when replacing a file. The destination can briefly be absent during replacement.                                                                                                        |
| Human-facing values           | `base/humanfmt`    | Use `Bytes`, `DateTime`, and `RelativeTime` for UI or CLI display, not protocol or persisted representations.                                                                                                                         |
| Build identity                | `base/version`     | Use `Version`, `CmdName`, and `UserAgent` instead of duplicating `debug.ReadBuildInfo` parsing.                                                                                                                                       |

## Testing and fixtures

Choose tests using the [main skill's testing guidance](../SKILL.md#test-behavior).
Reuse these helpers to avoid writing the same test setup locally.

| Need                                        | Package         | Guidance                                                                                                                                                                  |
| ------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Diffs, golden files, JSON, and HTTP clients | `base/testutil` | Prefer `AssertEqual`, `Run`, `RunGolden`, `BuildTxtar`, `ExtractTxtar`, `UnmarshalJSON`, and `MockHTTPClient` to equivalent local plumbing. Keep golden updates explicit. |
| HTTP record/replay                          | `base/rr`       | Use for stable external HTTP fixtures when a real service is unsuitable. Scrub secrets and unstable fields before committing recordings.                                  |
| Text fixture trees                          | `base/txtar`    | Use for small, hand-editable trees that should diff well. It is not a binary archive or a file-mode-preserving format.                                                    |
| SSE                                         | `base/web/sse`  | Use `Streamer` for simple process-local broadcasts. Check its buffering and slow-client semantics before using it for durable or lossless delivery.                       |

### Txtar and golden tests

For text or filesystem fixtures, default to a hand-editable `.txtar` input
and a `.golden` result with the same filename stem.
Compare the output and side effects under test.
Exclude unrelated logs and metadata.
This example checks the complete resulting file tree:

```go
var update = flag.Bool("update", false, "update golden files in testdata")

func TestTransform(t *testing.T) {
	t.Parallel()

	testutil.RunGolden(t, "testdata/*.txtar", func(t *testing.T, match string) []byte {
		ar, err := txtar.ParseFile(match)
		if err != nil {
			t.Fatal(err)
		}

		dir := t.TempDir()
		testutil.ExtractTxtar(t, ar, dir)
		if err := transform(dir); err != nil {
			t.Fatal(err)
		}

		return testutil.BuildTxtar(t, dir)
	}, *update)
}
```

Return the output bytes when the test does not compare a file tree.
Include logs only when their content is a requirement.
Use `testutil.Run` when a fixture does not need golden output.
Use direct assertions for scalar results and short strings.
Normalize unstable timestamps, paths, ordering, and IDs only when the test does not depend on them.
Remove secrets from fixtures.

To update golden files, run the focused test with `-update`,
inspect the `.golden` diff, and rerun without `-update`.
Investigate unexpected differences before updating expected output.

## Specialized packages

- `base/cli/progressbar` provides a non-animated progress display for interactive commands.
- `base/devtools/deploy/cdc` defines deployd's content-defined chunking contract.
  Use it only for code participating in that protocol.
- Packages under `base/devtools` are generally repository tools invoked through
  `go tool`, not libraries for application code.

## Project conventions around `base`

These defaults follow `go.astrophena.name/tools`.
Repository instructions take precedence.

- Keep command wiring small, commonly `func main() { cli.Main(cli.AppFunc(run)) }`.
  Test commands through `cli.Run`/`clitest` with an explicit `cli.Env`.
  Spawn the binary only when the process itself is under test.
- Prefer `service.Run` and `web.Server` for service lifecycle
  to avoid duplicating signal, listener, readiness, and shutdown code.
- Preserve `base/web/service`'s reverse-proxy boundary:
  administrative endpoints trust the proxy;
  public endpoints handle their own authentication.
- Use the context-aware logger installed by `cli` or the service runner.
  Pass request context through calls to preserve attributes and cancellation.
- Use existing response and request helpers for JSON and error handling.
  Check their sentinel errors and authorization assumptions before changing access checks.
- Put a `base/web` sentinel first when adding response detail,
  for example `fmt.Errorf("%w: token is missing", web.ErrUnauthorized)`.
  For an internal response that must retain diagnostic text,
  use `fmt.Errorf("%w: load account: %v", web.ErrInternalServerError, err)`
  unless the repository exposes another wrapped cause.
- Pass `slog.Attr` values to `base/logger`,
  such as `logger.Info(ctx, "renaming", slog.String("from", old), slog.String("to", next))`.
- Write code locally when no package fits.
  Add it to `base` after multiple repositories need the same behavior
  and their call sites show what the API must provide.
