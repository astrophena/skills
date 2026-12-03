---
name: gopls-refactor
description: Use gopls for Go renames, inlining, extraction, and import cleanup.
---

# gopls Refactoring

Use `gopls` for supported refactors instead of rewriting Go source by hand.
For declaration moves or typed expression rewrites, use [rf-refactor](../rf-refactor/SKILL.md).
Edit manually only for changes neither tool supports.

Check `command -v gopls` once.
Use the installed binary, or `go run golang.org/x/tools/gopls@latest` if missing.
Invoke the tool directly.
Do not install it or add it to the target module.

Read repository instructions and `go.mod`, inspect callers, and check the existing diff.
Keep the program type-correct as you go.
Apply straightforward scoped operations, then review the diff.
Preview broad changes or uncertain targets with `-diff` before writing them.

## Rename

Write the rename with `-write`:

```sh
$ gopls rename -write path/file.go:12:6 NewName
```

Lines and columns start at 1; columns count UTF-8 bytes.
A zero-based byte offset such as `path/file.go:#123` also works.
Use `-diff` instead of `-write` for a preview.

## Code actions

List actions when the selection or action kind is uncertain, then apply the chosen action:

```sh
$ gopls codeaction -kind=refactor.inline.call path/file.go:#123
$ gopls codeaction -exec -kind=refactor.inline.call -write path/file.go:#123
```

`-exec` runs the first matching action.
Use a specific `-kind` and add a `-title` regular expression if several actions match.
For a preview, replace `-write` with `-diff` while keeping `-exec`.
Use a range such as `path/file.go:#123-#456` for a selection.

| Change                                  | Kind                                                                                |
| --------------------------------------- | ----------------------------------------------------------------------------------- |
| Inline a call or variable               | `refactor.inline.call`, `refactor.inline.variable`                                  |
| Extract a function, method, or variable | `refactor.extract.function`, `refactor.extract.method`, `refactor.extract.variable` |
| Remove an unused parameter              | `refactor.rewrite.removeUnusedParam`                                                |
| Organize imports                        | `source.organizeImports`                                                            |

Use `gopls help <command>` for unfamiliar flags or kinds.
Follow the installed version.

## Review and check

Review moved or lost comments, especially after extraction or inlining.
Use `rg` to check references outside Go code, including templates and string-based lookups.
Check reflection and interface method names as well.
Change generators and regenerate their output instead of editing generated Go files.
Check relevant build tags and platforms.

After a coherent batch, inspect the diff, run `gofmt` on changed Go files,
and run affected-package tests.
Run required repository checks before handing back the change.
