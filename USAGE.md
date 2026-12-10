# screenrun usage

screenrun runs shell commands inside detached, named GNU Screen sessions and can restart them when they die. This file is the reference for the command line tool and the Python API.

## Installation

```bash
pip install screenrun
```

Requirements: Python 3, plus `screen` and `grep` available on the PATH (found with `which`). If either is missing, creating a `ScreenRun` object raises an exception with the message "Missing commands. Please install Screen and Grep." On macOS the bundled Screen is old; install a current one with `brew install screen`.

screenrun has no third-party Python dependencies.

## Quick start

Keep a command alive by adding one cron entry:

```bash
* * * * * screenrun cron --name myjob python3 /path/to/worker.py
```

Or run it by hand:

```bash
screenrun execute --name nap sleep 60
screenrun list
screenrun kill --name nap
```

## Sessions and names

Every command runs in a Screen session. The session name is the value of `--name`; if you omit it, the name is the first 8 hex characters of the SHA-256 hash of the command text. Using the same command text without `--name` therefore always addresses the same session.

The command is run as `bash -c "<command>"` inside a detached session (`screen -S <name> -dm`). Because the command is placed inside double quotes, avoid unescaped double quotes in it.

## Command line

```
screenrun <subcommand> [--name <name>] [command words...]
```

`--name <name>` may appear anywhere after the subcommand. All remaining arguments are joined with single spaces into the command string (or the file path, for `file`). Running with no arguments or an unknown subcommand prints the usage text to stderr and exits with status 1.

| Subcommand | Arguments | Behaviour |
|---|---|---|
| `execute` | `[--name <name>] <cmd>` | Start the command in a new Screen session. If a session with that name already exists, prints `Screen already running` and does nothing. |
| `file` | `<path>` | Read a ScreenRun file (see below) and persist each entry. |
| `persist` | `[--name <name>] <cmd>` | Start the command if its session is not running, then return (one check, no looping). |
| `cron` | `[--name <name>] <cmd>` | Like `persist`, but keeps checking once per second for about 59 seconds and restarts the session whenever it is found not running. Intended to be called every minute from cron. |
| `restart` | `[--name <name>] <cmd>` | Kill the session if running, then start the command again. |
| `check` | `[--name <name>] <cmd>` | Prints `Running` and exits 0 if the session exists, otherwise prints `Not running` and exits 1. Needs either `--name` or a command. |
| `kill` | `--name <name>` or `<cmd>` | Stop the session. Exits 1 with `Cound not kill session` on stderr if it could not be stopped. A session that is not running counts as success. |
| `list` | none | Print the name of each running Screen session, one per line. |

Notes:

- `persist` runs a single pass. To supervise continuously use `cron`, or call `persist` from Python with a `timeout`.
- `kill` first sends two Ctrl-C keypresses to the session, and if it is still present issues `screen -X quit`.
- `check`, `kill` and `restart` without `--name` locate the session by the hash of the command, so pass the same command text that was used to start it.

### Examples

```bash
# start a named session
screenrun execute --name nap sleep 60

# list sessions
screenrun list

# is it running? (exit status 0 or 1)
screenrun check --name nap && echo up

# restart with a new run of the command
screenrun restart --name nap sleep 60

# stop it
screenrun kill --name nap

# unnamed: addressed by command hash
screenrun execute python3 server.py
screenrun kill python3 server.py
```

### cron

```bash
* * * * * screenrun cron --name web python3 /srv/app/server.py
```

Cron may need an explicit PATH so that `screen`, `grep` and `bash` can be found.

### ScreenRun files

`screenrun file <path>` reads a text file with one entry per line, in the form `name command arg0 arg1 ...`: the first space-separated word is the session name and the rest of the line is the command. Blank lines and lines starting with `#` are skipped, as are lines with no command after the name. Each entry is run through `persist` (a single check and start).

```
# jobs.txt
web python3 /srv/app/server.py
worker python3 /srv/app/worker.py --queue default
```

```bash
screenrun file jobs.txt
```

## Python API

```python
from screenrun import ScreenRun

sr = ScreenRun()
```

`ScreenRun()` takes no arguments.

| Method | Signature | Description |
|---|---|---|
| `execute` | `execute(cmd, name=None, singleton=True) -> str` | Start `cmd` in a new session and return the session name. With `singleton=True` it prints `Screen already running` and returns the name if a session with that name exists. |
| `execute_file` | `execute_file(path)` | Read a ScreenRun file and call `persist` for each entry. |
| `check` | `check(cmd=None, name=None) -> bool` | True if the session is running. Raises an exception if neither `cmd` nor `name` is given. |
| `persist` | `persist(cmd, name=None, interval=1, timeout=0)` | Start the session if not running. Repeats every `interval` seconds until `timeout` seconds have elapsed; `timeout=0` checks once, `timeout=-1` loops forever. |
| `kill` | `kill(cmd=None, name=None) -> bool` | Stop the session; returns True if it is no longer running. |
| `restart` | `restart(cmd, name=None) -> bool` | Kill the session if running and start `cmd` again; returns False if the old session could not be stopped. |
| `list` | `list() -> list` | Names of the running Screen sessions, without the leading PID. |

Example:

```python
from screenrun import ScreenRun

sr = ScreenRun()
name = sr.execute('sleep 60', name='nap')
print(sr.check(name='nap'))   # True while the session exists
print(sr.list())              # includes 'nap'
sr.kill(name='nap')
```

Supervise a command from a long-running Python process:

```python
sr.persist('python3 worker.py', name='worker', interval=5, timeout=-1)
```

## Troubleshooting

- "Missing commands. Please install Screen and Grep.": `screen` or `grep` was not found on the PATH; install it or fix the PATH (relevant under cron).
- "Missing name argument": `--name` was the last argument with no value after it.
- "Must provide either cmd or name": `check()` was called from Python with neither argument.
- "Cound not kill session": `kill` could not remove the session after both the Ctrl-C and quit attempts.
- `execute` prints "Screen already running" and starts nothing: a session with that name already exists; use `restart`, or `kill` it first.
