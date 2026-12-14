# ScreenRun

ScreenRun is a lightweight process management tool built on GNU Screen. It runs shell commands in detached, named Screen sessions so you can start, check, restart, stop, and keep processes alive from a single cron entry or Python script.

## Installation

```bash
pip install screenrun
```

Requires Python 3, GNU `screen`, and `grep` on `PATH`. There are no third-party Python dependencies.

On macOS, the bundled `screen` is outdated. Install a current GNU Screen with Homebrew:

```bash
brew install screen
```

## Quick Start

### Command Line

```bash
# Start a new Screen session with a name and command
screenrun execute --name nap sleep 60

# List running Screen sessions
screenrun list

# Check whether a session is running (exits 0 if running, 1 otherwise)
screenrun check --name nap

# Start a session only if it is not already running
screenrun persist --name nap sleep 60

# Restart a session
screenrun restart --name nap sleep 60

# Stop a session
screenrun kill --name nap
```

### Keep Alive with Cron

Add a per-minute cron entry to monitor and restart a command whenever it exits:

```bash
* * * * * screenrun cron --name myjob sleep 60
```

`screenrun cron` checks once per second for ~59 seconds and restarts the session if it stops.

### Batch File

Start multiple named sessions from a text file (`name command args...`, one per line):

```bash
screenrun file jobs.txt
```

### Python

```python
from screenrun import ScreenRun

sr = ScreenRun()
sr.execute('sleep 60', name='nap')
sr.check(name='nap')
sr.kill(name='nap')
```

See [USAGE.md](USAGE.md) for the full CLI reference, ScreenRun file format, Python API, and troubleshooting.

## Project Structure

- `src/screenrun/screenrun.py` — `ScreenRun` class for starting, checking, persisting, restarting, killing, and listing Screen sessions.
- `src/screenrun/__main__.py` — CLI entry point (`screenrun`) dispatching subcommands to `ScreenRun`.
- `src/screenrun/__init__.py` — Exposes `ScreenRun` at the package level.
- `test/test_screenrun.py` — Unit tests for `ScreenRun`.
