# Shell Basics and Getting Help
Date: 2027-01-02
See also: Basic Files Operations (2026-12-18)

## Files and wildcards

| Symbol / command | What it does | Example |
| --- | --- | --- |
| `mkdir -p` | creates missing parent directories too | `mkdir -p a/b/c` |
| `{1..3}` | expands to `1 2 3` | `touch app{1..3}.log` |
| `*` | matches any number of characters | `ls *.log` |
| `?` | matches exactly one character | `ls app?.log` |
| `printf` | prints text using a format | `printf '%s\n' *.log > list.txt` |
| `cmp` | compares files byte by byte (no output = identical) | `cmp a.txt b.txt` |
| `\|` | sends output of one command to another | `ls --help \| head -n 8` |

## Terminal shortcuts

| Shortcut | What it does |
| --- | --- |
| `Ctrl+C` | interrupts the running command |
| `Ctrl+L` | clears the screen (history stays) |

## Identifying commands

A command can be a shell builtin (`cd`), an alias or an external program.

| Command | What it does |
| --- | --- |
| `type cd` | shows what kind of command it is |
| `type -a ls` | shows all matching forms |
| `command -V cp` | readable description |
| `command -v cp` | shows what the shell would run |

## Getting help

| Command | What it does |
| --- | --- |
| `bash -c 'help cd'` | help for a Bash builtin (from Zsh) |
| `ls --help` | quick syntax help |
| `man ls` | full manual |
| `man -f ls` | one-line description |
| `apropos password` | finds commands by topic |
| `sudo mandb` | rebuilds the manual database if `apropos` finds nothing |

In usage lines, `[ ]` means optional and `...` means it can be repeated.

## Inside `man`

| Key | What it does |
| --- | --- |
| `Space` / `b` | page forward / back |
| `/word` | searches for a word |
| `n` | next match |
| `q` | quit |

Section 1 (e.g. `LS(1)`) contains user commands.
