# Permissions of Files
Date: 2026-23-17
Source: [Premissions of Files](https://labex.io/labs/linux-permissions-of-files-270252?course=quick-start-with-linux&skilltree=linux)

## Commands
| Command     | What it does                           | Example                    |
|-------------|----------------------------------------|----------------------------|
|**chown**       | is allows us to modify user and group ownership of a file.     |   |
|**ls -l example.txt**   | list with long format provides detailed information about the file., including its premissions, owner and group. | `-rw-rw-r-- 1 labex labex 0 Jul 29 15:11 example.txt ` |
|**root**       | is the administrator account on Linux systems, and it has special privileges. |
|**ls -ld**       | -d option tells ls to list the directory itself, rather than its contents.   |`ls -ld ~/test-dir` |
|**chmod**       | change permission of file or catalog.   |



## Key points
`-rw-rw-r-- 1 labex labex 0 Jul 29 15:11 example.txt`
- **-rw-rw-r--** – Represents the file premissions.
- **labex** –  is the current owner of the file. This is the username that owns the file.
- **labex** - the second labex is the current group of the file. A group is a collection of users that can share permissions.
- **0** - is the file size in bytes. Since the file is empty, its size is zero.
- **Jul 29 15:11** - is the last modified date and time.
- **example.txt** - is the target file. 

`sudo chown root:root example.txt`
- **sudo** runs the command with root privileges. You'll likely be prompted for your password. chown requires elevated privileges because it's a powerful command that can affect system security. Without sudo, you'll get a "Permission denied" error.
- **chown** is the command to change ownership.
- **root:root** specifies the new owner and group (both set to root). The syntax is owner:group.
- **example.txt** is the target file.

`mkdir -p new-dir/subdir`
`echo "Hello, world" > new-dir/file1.txt1`
`echo "Another file" > new-dir/subdir/file2.txt`
- **mkdir -p new-dir/subdir** - creates the **new-dir** directory and its **subdir** subdirectory. The **-p** option tells **mkdir** to create parent directories as needed. Without **-p**, if **new-dir** didn't exist, creating **new-dir/subdir** would fail.
- **echo "Hello, world"** > new-dir/file1.txt creates a file named file1.txt inside the new-dir directory and writes the text "Hello, world" into it. The > symbol is used for redirection; it takes the output of the echo command and redirects it into the specified file.
- **echo "Another file"** > new-dir/subdir/file2.txt similarly creates a file named file2.txt inside the new-dir/subdir directory and writes the text "Another file" into it.

`ls -lR new-dir`
**ls -lR** lists the contents of new-dir recursively. The **-R** option (recursive) makes ls list all files and subdirectories within **new-dir** and their contents.

`sudo chown -R root:root new-dir`
- The **-R** option tells **chown** to operate recursively, changing the ownership of all files and subdirectories within **new-dir.** This is crucial; without **-R** , only the **new-dir** directory's ownership would change, but the files and subdirectories within it would still be owned by **labex.**

`-rw-rw-r-- 1 root root 0 Jul 29 15:11 example.txt`
- The first character (-) indicates this is a regular file. Other common indicators are d for directory and l for symbolic link.
- The next three characters (rw-) represent the owner's permissions (read and write, but not execute).
        r stands for read permission: The owner can open and read the file.
        w stands for write permission: The owner can modify the file.
        x stands for execute permission: The owner can run the file (if it's a program or script). A - means the permission is denied.
- The next three (rw-) are for the group. They have the same meaning as above, but apply to members of the file's group.
- The last three (r--) are for others (everyone else). They also have the same meaning, but apply to users who are neither the owner nor members of the file's group.

`sudo chmod 700 example.txt`
- In this command:

    700 is a numeric representation of permissions:
        The first digit (7) represents the owner's permissions.
        The second digit (0) represents the group's permissions.
        The third digit (0) represents the others' permissions.

Each digit is a number from 0 to 7, calculated by adding the values for read (4), write (2), and execute (1) permissions:

    4: Read permission
    2: Write permission
    1: Execute permission
    0: No permission

So, 7 (first digit) gives the owner read (4), write (2), and execute (1) permissions: 4+2+1=7
0 (second digit) gives the group no permissions (0+0+0=0).
0 (third digit) gives others no permissions (0+0+0=0).

Therefore, 700 means: Owner: read, write, execute. Group: none. Others: none.

`ls -ld ~/test-dir`
- The -d option in ls -l tells ls to list the directory itself, rather than its contents. Without -d, ls would list the files and subdirectories inside test-dir, which is empty right now. You should see:

`drwx------ 2 labex labex 4096 Jul 29 15:45 /home/labex/test-dir`
- The d at the beginning indicates that it's a directory. The rwx------ indicates that the owner has read, write, and execute permissions, while the group and others have no permissions. For directories:

    Read permission (r) allows you to list the contents of the directory using ls.
    Write permission (w) allows you to create new files and subdirectories within the directory.
    Execute permission (x) allows you to access files and subdirectories within the directory (i.e., cd into it).

`chmod -R 755 ~/test-dir`
- In this command:

    -R applies the change recursively to all files and subdirectories (though our directory is empty in this case). It's good practice to include it when dealing with directories, even if they're currently empty, in case you add files later.
    755 gives read, write, and execute permissions to the owner, and read and execute permissions to group and others.

Let's break down 755:

    Owner (7): Read (4) + Write (2) + Execute (1) = 7
    Group (5): Read (4) + Execute (1) = 5
    Others (5): Read (4) + Execute (1) = 5

`cd ~/project`
`echo '#!/bin/bash' > script.sh`
`echo 'echo "Hello, World"' >> script.sh`
- These commands do two things:

    The first echo command creates script.sh and writes the first line, #!/bin/bash, into it. This line is called a shebang, and it tells Linux to run the script with Bash.
    The second echo command adds a new line to the end of the file with >>. It writes echo "Hello, World", which will display Hello, World when the script runs.

`chmod u+x script.sh`
- In this command:

    u refers to the user (owner). Other options are g for group, o for others, and a for all (user, group, and others).
    +x adds execute permission. The + symbol adds a permission, while the - symbol removes a permission.

So, u+x means "add execute permission for the owner.

- **u** – user (owner)
- **g** – group
- **o** – others
- **a** – all
- **+** – add permission
- **-** – remove permission
- **=** – set exact permission

## Still unclear
- I need read this all again.

## Next step
- Next lesson with LabEx

