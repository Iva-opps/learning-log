# Basic Files Operations
Date: 2026-12-18
Source: [Baisc Files Operations](https://labex.io/labs/linux-basic-files-operations-270248?course)

## About this Resource

## Commands
| Command     | What it does                           | Example                    |
|-------------|----------------------------------------|----------------------------|
|**..**       | the .. means "the directory above            |`cd ..`                     |
|**~**        | the ~ is a shortcut for your home directory. |   `cd ~/home/Iva`      |
|**touch**    | creates an empty file or updates an existing file's timestamp without changing its content | `touch file1.txt `                        |
|**echo "Hello, Linux" > file2.txt** |**echo** is a command that prints text. The **>** symbol redirects the output of **echo** into a file named **file2.txt.** If the file doesn't exist, it's created. If it does exist, its content is replaced. |                     |
|**mkdir**    | *(short for "make directory")* creates a new directory named testdir |`mkdir testdir` |
|**ls -l**       | displays files and directories in long format with detailed information. | |
|**ls -a**       | displays all files and directories, including hidden ones. | |
|**ls -la**      | this combines the long format **(-l)** with showing all files **(-a)**. | |
|**ls -l testdir** | lists the contents of the testdir directory in long format, showing detailed information.  |
|**cp**  | copies files or directories from one location to another. |`cp file1.txt file1_copy.txt` |
|** -r** | *(recursive)* – Copies directories and their contents, including subdirectories and files. |`cp -r folder1 folder2` |
|**mv** | (move) – Moves files or directories from one location to another. It can also rename files and directories. |`mv file1.txt newname.txt` |
|**rm**       | remove files. |`rm original_file.txt` |
|**rm -i**    | *(interactive)* – Asks for confirmation before deleting each file. | |


## What I learned
- Today I learned basic Linux file operations and practiced using commands to navigate and manage files and directories.

## Still unclear
- Nothing for now, everything is clear.

## Next step
- Continue learning basic file operations and practise them in a LabEx virtual machine using VirtualBox. (limited terminal usage)
