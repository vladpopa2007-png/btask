# btask

A command-line task manager written in [Blood 0.0.23](https://github.com/anomalyco/blood) — a fast, memory-safe systems language with no garbage collector.

## Commands

| Command | Description |
|---------|-------------|
| `btask add "description" [due]` | Add a new task with an optional due date |
| `btask list [all\|done\|pending]` | List tasks (default: all) |
| `btask done <id>` | Mark a task as done / undone |
| `btask due <id> [date]` | Set or clear a task's due date |
| `btask edit <id> <text>` | Edit a task's description |
| `btask rm <id>` | Remove a task by ID |
| `btask clear` | Remove all completed tasks |
| `btask` | Show usage help |

## Example session

```
$ ./btask add "Buy milk" "2026-12-31"
Added task #1
$ ./btask add "Call mom"
Added task #2
$ ./btask list
[ ] #1 Buy milk due:2026-12-31
[ ] #2 Call mom
$ ./btask done 1
Task #1 marked done
$ ./btask list done
[x] #1 Buy milk due:2026-12-31
$ ./btask rm 2
Task #2 removed
```

## Configuration

| Environment variable | Default | Description |
|----------------------|---------|-------------|
| `BTASK_FILE` | `~/.btask.json` | Path to the JSON storage file. Falls back to `tasks.json` if neither `HOME` nor `USERPROFILE` is set. |

Tasks are persisted as JSON in the storage file. The default path is `~/.btask.json` (using `$HOME` on Unix/macOS or `%USERPROFILE%` on Windows), falling back to `tasks.json` in the current directory if neither environment variable is set.

## Build and run

```bash
# Build (native binary, requires Clang 16+ on Windows)
blood build btask.main -o ./btask.exe

# Run (on Windows, the built binary is btask.exe; examples use ./btask for Git Bash)
./btask add "Learn Blood"
./btask list

# Run tests
blood test
# or without Clang:
blood test --engine vm
```

Blood 0.0.23 requires Clang 16+ for native compilation on Windows. Install via:

```bash
winget install LLVM.LLVM
```

Set up environment variables (use PowerShell or Git Bash):

```bash
# Git Bash / PowerShell (Unix-style syntax):
export BLOOD_CC="C:/Program Files/LLVM/bin/clang.exe"
export BLOOD_STD_STORE="$HOME/.blood/toolchains/v0.0.23/std-store"

# PowerShell (native syntax):
$env:BLOOD_CC = "C:\Program Files\LLVM\bin\clang.exe"
$env:BLOOD_STD_STORE = "$HOME\.blood\toolchains\v0.0.23\std-store"
```

Replace `$HOME` or `%USERPROFILE%` with your actual Windows username if needed.

## Date format

Due dates are stored as free-form text in `YYYY-MM-DD` format (e.g., `2026-12-31`). Blood does not validate the date at this time — any string is accepted.

## Multi-word text

Descriptions and new text for `edit` can contain spaces. Quote them if your shell requires it:

```
./btask add "Buy milk and eggs" "2026-12-31"
./btask edit 1 "Buy milk, eggs, and bread"
```

## About Blood

Blood is early pre-alpha — breaking changes expected before 1.0. Cryptography and TLS are unaudited; not for production security.

This project is part of hands-on exploration of Blood. See the [Blood repository](https://github.com/anomalyco/blood) for the language itself.

## License

MIT License
