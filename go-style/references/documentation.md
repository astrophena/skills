# Go documentation

## Line breaks

Use [semantic line breaks](https://sembr.org/) in new or revised documentation,
including Go doc comments.
Start each sentence on a new source line.
Break long sentences at clause boundaries, aiming for about 80 columns.
Keep links and inline code together, even when they exceed that width.
Use source newlines without forcing a rendered line break.
Preserve paragraph boundaries and rendered output.
This keeps edits to a sentence from reflowing the rest of the paragraph.
Apply this to prose you add or edit;
leave unrelated paragraphs alone.
Preserve these breaks when running formatters.

## Package comments

Start with a short sentence saying what the package does:

```go
// Package request sends HTTP requests and decodes JSON responses.
```

Usually, that sentence is enough.
Add explanations for concepts callers need, such as a file format or record/replay mode.
Put longer overviews in `doc.go`.
Document commands with invocations and required setup.
Prefix shell command examples in doc comments with `$` and a space.

Describe behavior and limits.
Leave implementation details out unless callers need them.
Do not advertise simplicity or list every feature.

Use "a" when "one" adds no information:

```go
// framer reads and writes frames for a connection.
```

Not:

```go
// framer reads and writes frames for one connection.
```

## Declaration comments

Begin with the declaration's name and what it does.
Document errors, ownership, cleanup, concurrency, or zero-value behavior
when callers need to know them.

Keep defaults with their fields or constructors.
Link to related contracts instead of repeating them in package, type, and method comments.

```go
// Make sends an HTTP request and returns its response.
// Response may be [Bytes] for raw data,
// [IgnoreResponse] to discard the body,
// or another type to decode from JSON.
//
// An unexpected status returns an error wrapping [StatusError].
// If a successful response exceeds [Params.MaxResponseBytes],
// Make returns [ErrResponseTooLarge].
```

## Examples

Show a task through the public API, with inputs, calls, and results.
Attach the example to the API it teaches.
A package does not need an example for every exported declaration.

```go
func ExampleMake() {
	type user struct{ Name string }

	u, err := request.Make[user](context.Background(), request.Params{
		URL: "https://example.com/user",
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(u.Name)
}
```

This example compiles without running because it has no `Output` comment.
Use this form for live services, terminal output, systemd, or files supplied by the caller.
Use checked `Output` for small, deterministic examples.
Add mocks, fixtures, or output normalization only when the example demonstrates that setup.

Handle errors as callers would:
return them from application callbacks and report them at the program boundary.
Keep acquisition and cleanup together.
Check cleanup errors when they affect the result.

For a complete application, put exactly one `Example` function and its supporting declarations
in a file without `Test`, `Fuzz`, or `Benchmark` functions.
Go documentation then displays the whole file.
Other examples can share a file when each can be read on its own.

For APIs requiring `*testing.T`, show a short `Test` recipe in the documentation.
It can refer to an existing application or operation if that context is stated.
Keep the recipe focused on using the helper.

Check rendered documentation for broken links, missing helper declarations,
unreadable output, and text referring to removed examples.
Run `go test` to compile all `Example` functions and execute those with `Output`.
