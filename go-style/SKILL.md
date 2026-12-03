---
name: go-style
description: Use when writing, reviewing, refactoring, or documenting Go code. Follow the user's Go style, with guidance for GUTS services and go.astrophena.name/base.
---

# Go Style

Use clear control flow, small APIs, explicit ownership, and few dependencies.
Apply this style to the user's Go projects.
The user's task and repository instructions take precedence.
Preserve local conventions in third-party repositories.

Read repository instructions and `go.mod` before changing code.
Use syntax and APIs supported by the module's `go` version.

Use refactoring tools for supported Go refactors.
Read [gopls-refactor](../gopls-refactor/SKILL.md) for renames, inlining, extraction, and imports,
and [rf-refactor](../rf-refactor/SKILL.md) for declaration moves and typed rewrites.
Edit manually only for changes neither tool supports.

## Communicate simply

Use plain, direct English in replies, documentation, and comments.
Prefer short sentences and common words.
State the result first,
then explain details that affect the code, risks, or next step.

In code comments, never use the words `intentionally` or `deliberately`.
Say what the code does or why a constraint exists.

## Keep the system simple

Keep related behavior together.
Prefer a little duplication to callbacks or frameworks that obscure the code.
Choose abstractions for code needed now.
Measure before optimizing.

Use these simplicity preferences as defaults.
Keep extra code when it clarifies the current operation or enforces a requirement.

Finish related cleanup when changing code.
Check callers and side effects before removing wrappers or setup code.
Remove obsolete parameters, dependencies, and tests with them.
Preserve observable behavior, including public APIs, wire formats, error text,
nil versus empty values, security, ownership, concurrency, and recovery.
Leave unrelated code alone.

Start a new project with few packages.
Set up `gofmt`, package documentation, tests, and a validation command early.
Add directories and fixtures as code needs them.

Add packages for capabilities such as `auth` or `billing`.
Avoid generic package names like `utils`, `service`, or `repository`.
Do not add packages just to divide code into architectural layers.
Use `internal` to restrict imports.
Let `main` wire dependencies and manage process startup and shutdown.

Prefer the standard library.
Add dependencies for behavior that is hard to implement or maintain correctly.
Avoid dependencies for trivial wrappers.
Do not add settings or frameworks for hypothetical callers.

Before writing transport, locking, or retry code,
look for an existing implementation in the project or standard library.
Check whether changing the design would remove the need.
If custom code is needed, keep related state and its cleanup together.
Generalize only for actual reuse.

## Write readable functions

Keep the common path linear.
Handle errors and edge cases early.
Validate incoming data where it enters the system:

```go
func loadUser(id string) (*User, error) {
	if id == "" {
		return nil, errors.New("empty user ID")
	}

	u, err := db.FindUser(id)
	if err != nil {
		return nil, fmt.Errorf("find user %q: %w", id, err)
	}
	return u, nil
}
```

Separate setup, validation, work, and cleanup with blank lines.
Group related local variables:

```go
var (
	items []Item
	seen  = make(map[string]bool)
)
```

Use a one-line function or method when its body is a single statement
and the declaration remains readable after `gofmt`:

```go
func main() { cli.Main(cli.AppFunc(run)) }

func (e errorFS) Open(string) (fs.File, error) { return nil, e.err }
```

Do not compress validation, branching, error handling, or multiple side effects.
Use named results when their names explain the returned values
or deferred cleanup needs them.
Avoid naked returns in functions with several steps.

Extract a helper when it separates a step the caller needs to understand,
limits variable scope, or pairs acquisition with cleanup.
A helper may be called once.
Avoid closures and wrappers that only forward arguments, unless they adapt an API.
Do not add or remove an abstraction based only on line, call, or method counts.

## Name and export

Use short, lowercase package names.
Avoid stutter (`http.Server`, not `http.HTTPServer`).
Preserve initialisms such as `ID` and `HTTP`.
Omit `Get` from a simple accessor.
Name booleans positively, such as `enabled`, `found`, or `valid`.
Avoid double negatives.

Use familiar words for the operation or domain.
Avoid using different words for the same idea.
Keep customary locals such as `r`, `w`, `n`, `ctx`, and `err`
when their scope makes the meaning clear.
Use import aliases to resolve ambiguity or follow established conventions.
Avoid cryptic aliases.

Keep identifiers unexported by default.
Export only what another package needs to name or call.
Do not export implementation details for tests.

Use a short receiver name derived from the type and use it across methods.
Avoid `this`, `self`, and descriptive receiver names.
Use pointer receivers for mutation, non-copyable state, or values expensive to copy.
Use value receivers for small values.
Keep receiver types consistent unless mutation, copying, or an interface requires a difference.

Keep zero values ready to use when the type has no required setup.
Require a constructor only when it establishes an invariant or dependency:

```go
type counter struct {
	mu sync.Mutex
	n  int
}

func (c *counter) inc() {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.n++
}
```

Supply required dependencies in the constructor so private methods can rely on them.
Provide lazy defaults only when the API promises them.

## Design APIs for callers

Keep exported APIs small.
Accept concrete types unless callers need substitution
or tests need to reproduce an I/O failure.
Define the interface in the consuming package, with only the methods it uses.
Usually return a concrete type:

```go
type UserFinder interface {
	FindUser(context.Context, string) (*User, error)
}

type Handler struct {
	users UserFinder
}

func NewHandler(users UserFinder) *Handler { return &Handler{users: users} }
```

An interface can have one method and one production implementation.
Avoid interfaces whose only purpose is mocking internal code that can be tested directly.
Use generics when the same algorithm is needed for several types.
Keep the implementation concrete until that shared algorithm is apparent.

Choose between parameters, fields, a config struct, and functional options
by comparing the current call sites.
Keep required inputs explicit and give optional settings defaults.
Use functional options when they make those calls easier to read or configure.
Export configuration APIs only when other packages use them.

Validate input from files, storage, and the network, and at other trust boundaries.
Once package-controlled code establishes a property,
rely on it until the data can change.
Omit checks for conditions guaranteed by the preceding operation.
Add a validated type when it prevents a specific misuse or explains the accepted values.

Use typed fields for known application results, dependencies,
and values that drive control flow.
Use heterogeneous maps such as `map[string]any` for data whose fields vary,
such as arbitrary JSON, logging attributes, or extension metadata.

Use the format's parser, encoder, or escaper for JSON, XML, HTML, and URLs.
Avoid regexes and replacement chains for parsing or escaping these formats.
Use string operations for simple grammars and text that does not need parsing.

Keep mutable state out of package globals.
Reserve globals for constants, read-only data, and sentinel errors.
Put runtime state and dependencies in a struct or pass them explicitly.

Do not expose slices or maps that let callers mutate package state.
Return a copy when the package retains ownership.
Preserve nil versus empty semantics:

```go
func (s *store) names() []string { return slices.Clone(s.names) }
```

Preallocate collections when the size or an estimate is already known:

```go
items := make([]Item, 0, len(records))
```

Do not add a counting pass or complicated estimate just to preallocate.

## Handle errors, resources, and concurrency

Use sentinel or typed errors when callers need `errors.Is` or `errors.As`
to decide what to do.
Otherwise return an error that names the failed operation.
Error strings normally begin lowercase and end without punctuation.
Usually log an error or return it, rather than doing both.

```go
func readConfig(path string) ([]byte, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return nil, fmt.Errorf("read config %q: %w", path, err)
	}
	return data, nil
}
```

Use `bufio.Writer`, `bufio.Scanner`, or another existing API
when it can report a sequence's error at the end.
Always check that final `Flush` or `Err` result.
For a long sequence of similar operations,
a custom sticky-error helper may save repeated checks:
store the first error, make later operations no-ops, and return the error at the end.
Keep a few ordinary checks inline.
Check each step separately when partial work, recovery,
or identifying the exact failure matters.

Keep acquisition and cleanup together.
Check cleanup errors when they can change the result, especially writes:

```go
if err := w.Flush(); err != nil {
	return fmt.Errorf("flush output: %w", err)
}
```

Pass `context.Context` as the first parameter across cancellation or request boundaries.
Do not store it in a struct or replace it with `context.Background` inside the call chain.
For each goroutine, decide who starts it, how it stops,
and who waits for it when completion matters:

```go
func watch(ctx context.Context, updates <-chan Update) error {
	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case u, ok := <-updates:
			if !ok {
				return nil
			}
			apply(u)
		}
	}
}
```

Use channels for communication and ownership transfer, and a mutex for shared state.
Limit concurrent work to what the database, service, or other resource can handle.
Prefer synchronous functions when callers can add concurrency themselves.

## Test behavior

Read existing tests before adding one.
Extend an existing test when it can cover the change.
Add a test for a plausible failure not covered already.
Test behavior through the API callers use.

Skip new tests for trivial accessors, mechanical refactors, implementation details,
and behavior already covered.
Choose cases that catch different failures.
Avoid exhaustive combinations of hypothetical edge cases and coverage targets.
Remove or merge redundant tests for code you change, after checking what each one catches.

Assert logs, metrics, and call counts when they are requirements:
audit events, accounting, resource limits,
or rejecting an unauthorized request before I/O.
Skip assertions about incidental implementation steps.
For recovery code, inject failures at steps with different consequences.
Use the least setup needed to reproduce them;
avoid building a general fake filesystem or service just to fail every call.

Use a table when cases share setup and assertions.
When cases are independent and order is irrelevant,
prefer `cases := map[string]struct { ... }` and `for name, tc := range cases`.

For tests with text or filesystem fixtures,
default to a hand-editable `testdata/name.txtar` input
paired with a `testdata/name.golden` result.
Compare the output and side effects the API promises.
Exclude logs and metadata unrelated to the behavior under test.
Keep expected output deterministic.
Update it explicitly, review the diff, then rerun without the update flag.
Use direct assertions for scalar results and short strings.
When the project uses `base`, follow [references/base-packages.md](references/base-packages.md).

Use `t.Helper()` in assertion helpers, `t.TempDir()` for filesystem tests,
and `testdata` for fixtures.
Prefer small fakes to mocks that specify each internal call.
Reuse test helpers and dependency interfaces already in the package.
Avoid frameworks and hooks that expose internal steps to tests.

Aim for ordinary tests to execute in milliseconds.
Avoid machine-dependent timing assertions.
Prefer in-process calls, in-memory data, and small fixtures.
Use external services or subprocesses only when their I/O is being tested.
Avoid real sleeps and polling for concurrent work.
Synchronize on the event under test.

On Go 1.25+, prefer [`testing/synctest`](https://pkg.go.dev/testing/synctest)
for time-dependent and asynchronous tests that can run entirely in process.
Use `synctest.Test` for an isolated bubble
and `synctest.Wait` to let other goroutines finish or become durably blocked before inspecting results.
Inside the bubble, `time.Sleep` uses fake time:
use it to reach a deadline, then synchronize before asserting.
For example:

```go
synctest.Test(t, func(t *testing.T) {
	fired := false
	time.AfterFunc(time.Second, func() { fired = true })

	time.Sleep(time.Second) // Advances fake time without a real wait.
	synctest.Wait()
	if !fired {
		t.Fatal("timer callback did not run")
	}
})
```

Create test goroutines, channels, and timers inside the bubble.
`Wait` can return with workers still blocked;
cancel and join background work before leaving.
Real network and process I/O can prevent fake time from advancing.
Use fakes for that I/O when it is outside the behavior being tested.
Put `t.Run` and `t.Parallel` outside the callback.
Prefer `synctest` to adding test-only clock abstractions.
On older Go versions, use explicit synchronization and keep the module's version.

Use `t.Parallel()` when it reduces runtime
and the test and its subtests share no mutable state, environment, working directory,
fixture, or golden output target.

## Document and finish

Start package documentation with a short sentence saying what the package does.
Start an exported declaration's comment with its name and what it does.
Document errors, ownership, and other requirements callers need to use it.
Keep defaults with their fields or constructors.
Inside functions, explain constraints the code alone cannot show.

Show ordinary use of the public API in examples.
Run deterministic examples and use compile-only examples for external I/O.
When writing or reviewing documentation,
read [references/documentation.md](references/documentation.md)
for comment, example, and line break conventions.

```go
// Parse parses src and reports syntax errors with byte offsets.
func Parse(src []byte) (*Tree, error)
```

Before finishing, remove redundant helpers, types, checks, and tests.
Keep this review internal.
Report changes, checks, and limitations concisely.

Run `gofmt` on changed Go files.
During editing, run the tests for the changed behavior.
Before finishing, run the repository's checks, commonly `go test ./...` and `go vet ./...`.
Use `go test -race` for affected packages when concurrency changes and the repository supports it.
Broaden the run when repository instructions or the changes require it.
After checks pass, repeat or broaden them only for new changes, failures, or unresolved concerns.
Report checks that could not run.

Use standard-library features supported by the module's Go version,
such as `slices` (Go 1.21), method and wildcard patterns in `http.ServeMux` (Go 1.22),
or `testing.B.Loop` (Go 1.24).
Confirm exact APIs with `go doc`.

## Project profiles

Read the profiles that match the project:

- For the GUTS stack, read [references/guts-services.md](references/guts-services.md).
- For imports from `go.astrophena.name/base`, read [references/base-packages.md](references/base-packages.md)
  and inspect the version selected by the target repository.

Use the project's existing stack unless the task calls for a change.

## References

- [Effective Go](https://go.dev/doc/effective_go) and [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
  for official idioms.
- [spf13's Go skill](https://github.com/spf13/go-skills/blob/main/go/SKILL.md)
  for library choices.
- Rob Pike's [Errors are values](https://go.dev/blog/errors-are-values)
  for error handling and sticky-error writers.
- Ohad Ravid's [The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/)
  for examples of redundant code and tests.
- [grug-brained programming](https://grugbrain.dev/) on the cost of complexity.
