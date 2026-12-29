# Linux Day 1: The Lay of the Land

Date:2026-12-29
Source:[LabEx: The Lay of the Land](https://labex.io/labs/linux-day-1-the-lay-of-the-land-596200?course=become-a-junior-system-administrator)
About:Basic commands for checking who you are, what system you're on, and how it's performing.

## System and user commands

| Command | What it does | Example |
|---|---|---|
| `whoami` | Shows the current username | `whoami` |
| `who` | Shows who is logged in | `who` |
| `id` | Shows your user ID, group ID and group memberships | `id` |
| `uname` | Shows the kernel name | `uname` |
| `uname -a` | Shows all basic system information (kernel, hostname, architecture) | `uname -a` |
| `uptime` | Shows running time, number of users and load averages | `uptime` |
| `top` | Starts the live monitoring interface (press `q` to quit) | `top` |

## Files and directories

| Command | What it does | Example |
|---|---|---|
| `ls -l` | Shows permissions, owner, group, size and date | `ls -l example.txt` |
| `ls -ld` | Shows the directory itself, not its contents | `ls -ld ~/test-dir` |
| `ls -lR` | Lists a directory and all its subdirectories | `ls -lR new-dir` |
| `ls -F` | Adds `/` after directory names | `ls -F` |
| `sudo chown` | Changes the owner and group of a file | `sudo chown root:root example.txt` |

## The `top` interface

```
Tasks:  40 total,   1 running,  39 sleeping,   0 stopped,   0 zombie
%Cpu(s):  9.5 us,  1.0 sy,  0.0 ni, 89.4 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :  15322.5 total,   5637.9 free,   4138.2 used,   5546.4 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.  10782.4 avail Mem
```

- **System summary** (first line of `top`, not shown above): current time, uptime, users and load averages.
- **Tasks:** total number of processes and their states.
- **CPU:** `us` = user programs, `sy` = kernel, `id` = idle, `wa` = waiting for disk or other I/O.
- **Memory:** total, free, used and cache. `avail Mem` is how much new programs can use.
- **Swap:** disk space used as extra memory (0 here, so none is configured).
- **Process list:** running processes with PID, user and resource usage, sorted by CPU by default.
