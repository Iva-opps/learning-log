# Basic Files Operations
Date: 2026-12-18
Source: [Baisc Files Operations](https://labex.io/labs/linux-basic-files-operations-270248?course)

## Paths and navigation

| Symbol / command | What it does | Example |
| --- | --- | --- |
| `.` | current directory | `mv ../file.txt .` |
| `..` | the directory one level up | `cd ..` |
| `~` | your home directory | `cd ~/project` |
| `pwd` | shows where you are | `pwd` |
| `cd` | changes directory | `cd project/logs` |

## Listing

| Command | What it does |
| --- | --- |
| `ls -l` | detailed list |
| `ls -a` | includes hidden files |
| `ls -la` | details and hidden files |
| `ls -l testdir` | contents of the `testdir` directory |

## Creating

| Command | What it does |
| --- | --- |
| `mkdir testdir` | creates a directory |
| `touch file1.txt` | creates an empty file or updates its timestamp |
| `echo "Hello, Linux" > file2.txt` | writes text to a file (**overwrites** its content) |
| `echo "Second line" >> file2.txt` | appends text to the end |

## Copying

| Command | What it does |
| --- | --- |
| `cp file1.txt file1_copy.txt` | copies a file |
| `cp -r folder1 folder2` | copies a directory with its contents |

## Moving and renaming

| Command | What it does |
| --- | --- |
| `mv file1.txt newname.txt` | renames |
| `mv file1.txt testdir/` | moves into a directory |
| `mv photos archive/2026/summer/` | moves a directory deeper |
| `mv -i a.txt b.txt` | asks before overwriting |

## Deleting

Files deleted this way **do not go to the trash**.

| Command | What it does |
| --- | --- |
| `rm original_file.txt` | deletes a file |
| `rm -i file.txt` | asks before deleting |
| `rm -r testdir` | deletes a directory with its contents |
| `rm -rf testdir` | same, without prompts |

## Archives

| Command | What it does |
| --- | --- |
| `tar -czf old_logs.tar.gz *2023*.log` | creates a compressed archive |
| `tar -tzf old_logs.tar.gz` | lists its contents |
| `tar -xzf old_logs.tar.gz` | extracts it |
