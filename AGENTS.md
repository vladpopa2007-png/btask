# btask — Blood package

A command-line task manager written in Blood 0.0.23.

## Commands

```
blood check                   # typecheck & ownership
blood test                    # run tests (needs Clang for native; --engine vm without)
blood build btask.main -o ./btask.exe   # native binary (needs Clang 16+)
./btask.exe add "description" [due]   # add a task with optional due date
./btask.exe list [all|done|pending]   # list tasks (default: all)
./btask.exe done <id>           # mark task as done/undone
./btask.exe due <id> [date]     # set or clear due date
./btask.exe edit <id> <text>    # edit task description
./btask.exe rm <id>             # remove a task
./btask.exe clear               # remove all completed tasks
```

## Environment

| Variable | Default | Description |
|----------|---------|-------------|
| `BTASK_FILE` | `~/.btask.json` | Path to the JSON storage file |

## Features

- `add` — create a new task with auto-incrementing ID and optional due date
- `list` — show all tasks with `[ ]` / `[x]` status; filter with `done`/`pending`
- `done` — toggle a task's done status (prints new state)
- `due` — set or clear a task's due date
- `edit` — edit a task's description
- `rm` — remove a task by ID
- `clear` — remove all completed tasks
- JSON persistence via `std.sys.Fs.write_atomic` / `std.sys.Fs.read_text`
- `BTASK_FILE` environment variable for custom storage path

## Syntax notes (Blood 0.0.23)

- `fn f(x: T) -> U needs { S } fails { E }` — return type first, then `needs`/`fails`
- `let` bindings are mutable by default (no `mut` keyword)
- `?` propagates failures, `??` defaults on `None`/error
- `for t in mut xs { }` — edit elements in place (exclusive mutable borrow)
- `for t in move xs { }` — consume a Vec
- `@derive(std.Json, Eq, Show)` — JSON serialization + equality + display
- `std.json.encode<T>(x: T) -> str` — serialize to JSON
- `std.json.decode<T>(text: str) -> T fails { std.json.Bad }` — deserialize from JSON
- `std.num.parse_u64(s) ?? 0u64` — parse number with default
- `std.sys.Env.var("KEY") ?? "default"` — read env var with fallback
- `std.sys.Fs.read_text(path) fails { IoError, Malformed }` — read file
- `std.sys.Fs.write_atomic(path, std.bytes.of_str(json)) fails { IoError }` — write file atomically
- `std.os.args() -> Vec<str>` — CLI args (no program name)
- `"$status #${t.id} ${t.description}\n"` — string interpolation with field access
- `test "name" { ... }` — test blocks
- `provide { std.sys.MemFs } { ... }` — in-memory filesystem for tests

## Project structure

```
package.blood       # Package manifest (name, version, entry, caps)
main.blood          # Source with Task struct, CRUD functions, CLI, tests
AGENTS.md           # This file
README.md           # User-facing documentation
```

## Verification

```
blood check   ✅ ok
blood test    ✅ 15/15 passed
blood build   ✅ btask.exe
./btask.exe   ✅ all commands verified manually
```

## Version

Blood 0.0.23 (toolchain at `$HOME/.blood/toolchains/v0.0.23`)
