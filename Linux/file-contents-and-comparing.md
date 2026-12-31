# File Contents and Comparing

Date: 2026-12-22
Source: [LabEx: File Contents and Comparing](https://labex.io/labs/linux-file-contents-and-comparing-270251?course=quick-start-with-linux&skilltree=linux)

## About this Resource

- Viewing and comparing files to check information, spot differences and understand their structure.

## Viewing files

| Command | What it does | Example |
|---|---|---|
| `cat` | Displays the whole file in the terminal | `cat file.txt` |
| `cat -n` | Displays the file with numbered lines (`-n` is an option, also called a flag) | `cat -n file.txt` |
| `head` | Displays the first 10 lines by default | `head file.txt` |
| `head -n` | Displays the chosen number of lines from the start | `head -n 3 file.txt` |
| `head -c` | Displays the chosen number of bytes from the start | `head -c 5 file.txt` |
| `tail` | Displays the last 10 lines by default | `tail notes.txt` |
| `tail -n` | Displays the chosen number of lines from the end | `tail -n 5 notes.txt` |

## Comparing files and directories

| Command | What it does | Example |
|---|---|---|
| `diff` | Compares two files and shows the differences | `diff file1 file2` |
| `diff -r` | Compares two directories, including their subdirectories | `diff -r ~/Desktop ~/Code` |

### Reading the `diff` output

If line 1 is different, the output looks like this:

```
1c1
< this is file1
---
> this is file2
```

- `1c1`: line 1 of the first file must be changed to match line 1 of the second file.
- `<` marks a line from the first file, `>` a line from the second file.
