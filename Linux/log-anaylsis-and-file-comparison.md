# Notes: Log Analysis and File Comparison in Linux

## Task 1: Compare the staging and production configuration

Goal: compare the two `app.conf` files with `diff` and save the differences to `~/project/config_diff.txt`.

```bash
diff ~/project/config/staging/app.conf ~/project/config/production/app.conf > ~/project/config_diff.txt
cat ~/project/config_diff.txt
```

The first file is staging and the second is production. The `>` sign saves the output to a file and overwrites its previous content.

## Task 2: Find files that exist only on the staging server

Goal: compare `server1_files` (staging) with `server2_files` (production) and save the complete output to `missing_files.txt`.

```bash
diff /home/labex/project/server1_files /home/labex/project/server2_files > /home/labex/project/missing_files.txt
cat /home/labex/project/missing_files.txt
```

Files unique to `server1_files` appear in lines starting with `Only in /home/labex/project/server1_files:`. To show only those lines:

```bash
grep "Only in /home/labex/project/server1_files" /home/labex/project/missing_files.txt
```

If the directories have subdirectories, add the `-r` option.

## diff: syntax and output

```bash
diff [options] FILE1 FILE2
diff [options] DIR1 DIR2
```

| Option | Effect |
|---|---|
| `-u` | unified format with context, easier to read |
| `-r` | compares subdirectories too |
| `-q` | only reports which files differ |
| `-y` | shows files side by side |
| `-i` | ignores letter case |
| `-w` | ignores whitespace |

| Output | Meaning |
|---|---|
| `<` | line from the first file |
| `>` | line from the second file |
| `3c3` | line 3 needs to be changed |
| `5a6` | after line 5, add line 6 from the second file |
| `7d6` | line 7 needs to be deleted |

Exit status: `0` means no differences, `1` means differences were found, `2` means an error.

## grep: filtering logs

```bash
grep [options] "PATTERN" FILE
```

| Option | Effect |
|---|---|
| `-i` | ignores letter case |
| `-n` | shows line numbers |
| `-r` | searches a directory and its subdirectories |
| `-v` | shows lines that do not match |
| `-c` | counts matching lines |
| `-E` | extended regular expressions |

Example (the file name is only an illustration):

```bash
grep -inE "error|critical" app.log > errors.txt
```

## dmesg: kernel and hardware messages

```bash
dmesg [options]
```

Examples:

```bash
sudo dmesg -T
sudo dmesg --level=err,warn
sudo dmesg | grep -i "error"
```

`-T` shows human-readable timestamps and `--level` filters by severity. Some systems require `sudo` to run `dmesg`.

## Pipes and redirection

| Syntax | Effect |
|---|---|
| `command > file` | saves output, overwriting the file |
| `command >> file` | appends to the end of the file |
| `command 2> file` | saves errors only |
| `command > file 2>&1` | saves output and errors |
| `command1 \| command2` | passes output to the next command |

## Cheat sheet

- Use `diff` to find differences between files and directories.
- Use `grep` to search for text in logs.
- Use `dmesg` to check kernel and hardware problems.
- After saving output, check the file with `cat` or `less`.
