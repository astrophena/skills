---
name: boot-environment
description: Use when creating, changing, reviewing, or running a personal boot Starlark environment.
---

# Boot Environment

`boot` reads a Starlark recipe, usually `BOOT.star`, and registers tasks for host setup.
Read the recipe, loaded `.star` files, and host data such as `environment.d/*.conf`
and `etc/<hostname>` before changing tasks or running commands.

## Recipe model

Top-level code inspects the host and registers tasks with `task(...)`.
Keep host changes inside task actions.
Task functions use modules such as `fs`, `pkg`, `git`, and `systemd`.

Keep task IDs stable.
Use `depends_on` for ordering, `when` for host-specific registration,
and `continue_on_error` for checks that may warn without blocking setup.
Prefer module actions over `shell.run`.
Guard shell actions with `creates` or `only_if` so repeated applies skip completed work.
`shell.output` runs during evaluation;
use it only for read-only probes.

Keep consent beside the actions it protects:

```python
def setup_packages():
    pkg.configure("pacman")
    consent.require(
        "Have you read https://archlinux.org/news/ and want to update packages?"
    )
    pkg.update()
    pkg.install(PACKAGES)

task(id="setup_packages", name="Install packages", run=setup_packages)
```

Preserve `consent.require(...)` calls unless the user asks to change the policy.
Do not suppress warnings or discard dirty Git checkouts.

## Plan and apply

List tasks, plan the changed task, then check the full recipe:

```sh
$ boot -C <root> list
$ boot -C <root> -only <task_id> plan
$ boot -C <root> plan
```

`change` means an action would change the host.
Review `warn` and `fail` results.
Planning may request sudo credentials or refresh a separate pacman check database.
Review package updates, services, system files, and rescue images before applying changes.
Report warnings and failures.

For an authorized apply, run it and plan again:

```sh
$ boot -C <root> apply
$ boot -C <root> plan
```

Investigate any remaining changes.
Use `boot -help` for unfamiliar flags and existing recipes or boot source for module APIs.
