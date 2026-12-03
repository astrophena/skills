---
name: rf-refactor
description: Use rsc.io/rf for Go declaration moves and typed expression rewrites.
---

# rf Refactoring

Use `rf` to move declarations and rewrite expressions using Go type information.
For renaming, inlining, extraction, or import cleanup, use [gopls-refactor](../gopls-refactor/SKILL.md).
Edit manually only for changes neither tool supports.
RF does not implement function inlining.

Check `command -v rf` once.
Use the installed binary, or `go run rsc.io/rf@latest` if missing.
Invoke the tool directly.
Do not install it or add it to the target module.

Read repository instructions and `go.mod`, inspect callers, and check the existing diff.
Run `rf` from the directory of the package being refactored.
Pass the script as one argument, with one command per line.
Use single quotes to prevent shell expansion.
Batch related commands, keeping the program type-correct after each one.

## Move declarations

Use `mv` to move declarations to a file or another package.
Preview moves before applying them:

```sh
$ rf -diff 'mv Parse parser.go'
$ rf 'mv Parse parser.go'
```

Prefer named addresses such as `Type.Field` or `Func.local` to line numbers.
When renaming a nested item within a larger script, repeat its enclosing address:
`mv Client.Send Client.Deliver`.

## Rewrite expressions

Use `ex` for typed expression rewrites:

```sh
$ rf -diff 'ex {
    import "fmt"
    var s string
    fmt.Sprintf("%s", s) -> s
}'
```

Apply the same script without `-diff` after reviewing the preview.
Package addresses before the `{` can restrict where rules match.
Apply straightforward scoped operations directly and review the diff;
preview bulk rewrites or uncertain targets first.
Consult the [rf documentation](https://pkg.go.dev/rsc.io/rf)
when a command or address form is unfamiliar.

## Review and check

For platform-specific files, consider `-allplat` and check custom build tags separately.
Change generators and regenerate their output instead of editing generated Go files.
Check comments, interface method names, reflection, templates, and string-based references.
Use `rg` to find references the type checker cannot see.

RF formats and type-checks its edits.
After a coherent batch, inspect the diff and run affected-package tests.
Run required repository checks before handing back the change.
