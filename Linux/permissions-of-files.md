# Permissions of Files

Date: 2026-12-17  
Source: [Permissions of Files](https://labex.io/labs/linux-permissions-of-files-270252?course=quick-start-with-linux&skilltree=linux)

## Commands

| Command | What it does | Example |
|---|---|---|
| `ls -l` | shows permissions, owner, group and other details | `ls -l example.txt` |
| `ls -ld` | shows the directory itself, not its contents | `ls -ld ~/test-dir` |
| `ls -lR` | lists a directory and all subdirectories | `ls -lR new-dir` |
| `chown` | changes the owner and group | `sudo chown root:root example.txt` |
| `chmod` | changes permissions | `chmod u+x script.sh` |

**root** is the administrator account with special privileges.

## Reading `ls -l` output

`-rw-rw-r-- 1 labex labex 0 Jul 29 15:11 example.txt`

| Part | Meaning |
|---|---|
| `-rw-rw-r--` | file type and permissions |
| `1` | number of hard links |
| `labex` (first) | owner |
| `labex` (second) | group (users who can share permissions) |
| `0` | size in bytes (the file is empty) |
| `Jul 29 15:11` | last modification time |
| `example.txt` | file name |

## Changing ownership

```bash
sudo chown root:root example.txt
```

- `sudo`: runs the command as root (may ask for a password)
- `chown`: changes ownership
- `root:root`: new `owner:group`
- `example.txt`: target file

## Creating test files

```bash
mkdir -p new-dir/subdir
echo "Hello, world" > new-dir/file1.txt
echo "Another file" > new-dir/subdir/file2.txt
```

- `mkdir -p`: also creates missing parent directories
- `>`: writes the output to a file (overwrites existing content)

## Listing recursively

```bash
ls -lR new-dir
```

- `-R`: includes all subdirectories and their contents
## Changing ownership recursively

```bash
sudo chown -R root:root new-dir
```

- `-R`: changes `new-dir` and everything inside it
- Without `-R`, only the directory itself changes

## Reading permissions

`-rw-rw-r-- 1 root root 0 Jul 29 15:11 example.txt`

| Characters | Applies to | Meaning |
|---|---|---|
| `-` | file type | regular file (`d` directory, `l` symbolic link) |
| `rw-` | owner | read, write |
| `rw-` | group | read, write |
| `r--` | others | read only |

- `r`: read the file
- `w`: modify the file
- `x`: run the file (program or script)
- `-`: permission not granted

## Numeric permissions

```bash
sudo chmod 700 example.txt
```

Each digit is a sum: **read = 4**, **write = 2**, **execute = 1**, no permission = 0.

| Digit | Applies to | Calculation | Result |
|---|---|---|---|
| `7` | owner | 4 + 2 + 1 | `rwx` |
| `0` | group | 0 | `---` |
| `0` | others | 0 | `---` |

## Directory permissions

```bash
ls -ld ~/test-dir
```

`-d` shows the directory itself, not its contents.

`drwx------ 2 labex labex 4096 Jul 29 15:45 /home/labex/test-dir`

- `d`: directory
- `rwx------`: only the owner has access

| Permission | On a directory |
|---|---|
| `r` | list its contents |
| `w` | create, delete and rename files (needs `x`) |
| `x` | enter it (`cd`) and access files inside |

## Recursive chmod

```bash
chmod -R 755 ~/test-dir
```

- `-R`: applies the change to the directory and everything inside it
- Careful: `755` also makes all regular files executable

| Digit | Applies to | Calculation | Result |
|---|---|---|---|
| `7` | owner | 4 + 2 + 1 | `rwx` |
| `5` | group | 4 + 1 | `r-x` |
| `5` | others | 4 + 1 | `r-x` |

## Creating a script

```bash
cd ~/project
echo '#!/bin/bash' > script.sh
echo 'echo "Hello, World"' >> script.sh
```

- `>`: creates or overwrites the file
- `>>`: adds a line at the end
- `#!/bin/bash` (shebang): runs the script with Bash

## Symbolic permissions

```bash
chmod u+x script.sh    # add execute permission for the owner
./script.sh            # run the script
```

| Symbol | Meaning |
|---|---|
| `u` | user (owner) |
| `g` | group |
| `o` | others |
| `a` | all |
| `+` | add permission |
| `-` | remove permission |
| `=` | set exact permissions |

## Summary

- `chmod` changes permissions, `chown` changes ownership
- `r` = 4, `w` = 2, `x` = 1
- Order: owner, group, others
- `-R` applies changes recursively

## Still unclear

- I need to read all of this again.

## Next step

- Next lesson with LabEx
