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
Task #1 updated
$ ./btask list
[x] #1 Buy milk due:2026-12-31
[ ] #2 Call mom
$ ./btask list done
[x] #1 Buy milk due:2026-12-31
$ ./btask rm 2
Task #2 removed
```

## Configuration

| Environment variable | Default | Description |
|----------------------|---------|-------------|
| `BTASK_FILE` | `tasks.json` | Path to the JSON storage file |

Tasks are persisted as JSON in the storage file.

## Build and run

```bash
# Build
blood build btask.main -o ./btask.exe

# Run
./btask add "Learn Blood"
./btask list

# Run tests
blood test
```

Blood 0.0.23 requires Clang 16+ for native compilation on Windows. Install via:

```bash
winget install LLVM.LLVM
export BLOOD_CC="C:\Program Files\LLVM\bin\clang.exe"
export BLOOD_STD_STORE="C:\Users\Asus\.blood\toolchains\v0.0.23\std-store"
```

## About Blood

Blood is early pre-alpha — breaking changes expected before 1.0. Cryptography and TLS are unaudited; not for production security. See the [Blood Wiki](https://github.com/vladpopa2007-png/btask/wiki) and [Blood Report](https://github.com/vladpopa2007-png/btask) for hands-on experience building this tool.

## License

MIT License — see [Blood's license](https://github.com/anomalyco/blood/blob/dev/LICENSE).
