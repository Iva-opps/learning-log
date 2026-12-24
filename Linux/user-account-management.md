 # User Account Management

Date: 2026-12-24

Source: [User Account Management](https://labex.io/labs/linux-user-account-management-49?course=quick-start-with-linux&skilltree=linux)

## Commands

| Command | What it does | Example |
|---|---|---|
| `useradd` | creates a user | `sudo useradd -m bob` |
| `usermod` | modifies a user | `sudo usermod -s /bin/bash joker` |
| `passwd` | manages passwords | `sudo passwd -l joker` |
| `userdel` | deletes a user | `sudo userdel -r bob` |
| `grep` | searches for text | `grep -w 'joker' /etc/passwd` |

## Creating a New User

```bash
sudo useradd joker
```

- `sudo`: runs the command as root (may ask for a password)
- `useradd`: creates a new user account
- `joker`: the username we're creating

*Note: if you run this command without `sudo`, you get a "Permission denied" error.*

### Verify the user

```bash
sudo grep -w 'joker' /etc/passwd
```

- `/etc/passwd`: each line represents one user account, with fields separated by colons

**Output**

`joker:x:5001:5001::/home/joker:/bin/sh`

- Username: `joker`
- Password: `x` *(the password hash is stored securely in `/etc/shadow`)*
- User ID: `5001`
- Group ID: `5001`
- Home Directory: `/home/joker` (it hasn't been created yet)
- Default Shell: `/bin/sh`

## Creating a User with a Home Directory

```bash
sudo useradd -m bob
```

- `-m`: creates a home directory for the user

*A home directory is like a personal folder where a user can store their files and settings.*

### Verify that the home directory was created

```bash
sudo ls -ld /home/bob
```

**Output**

`drwxr-x--- 2 bob bob 57 Jan 19 13:33 /home/bob`

- `d`: it's a directory
- `rwxr-x---`: who can read, write or execute in this directory
- `bob bob`: the owner and the group are both bob
- `57`: the size of the directory entry in bytes
- `Jan 19 13:33`: when the directory was last modified
- `/home/bob`: the location of the directory

## Modifying User Properties

```bash
sudo usermod -d /home/wayne joker
```

- `usermod`: modifies user account settings
- `-d /home/wayne`: specifies the new home directory (it doesn't create it or move files)
- `joker`: the user we're modifying

### Verify the change

```bash
sudo grep -w 'joker' /etc/passwd
```

- `grep`: searches for the word in the file
- `-w`: matches the whole word only

## Changing User Shell

```bash
sudo usermod -s /bin/bash joker
```

- `-s /bin/bash`: sets bash as joker's default shell

## Adding a User to a Group

```bash
sudo usermod -aG sudo joker
```

- `usermod`: modifies user accounts
- `-aG`: appends the user to a group without removing them from other groups
- `sudo`: the group we're adding the user to
- `joker`: the user we're modifying

## Notes: the sudo group

### Why add a user?

- system administration
- installing and updating software
- changing configuration files
- managing user accounts

### Benefits

- **Convenience:** own password instead of the root password
- **Control:** sudoers can limit which commands are allowed
- **Accountability:** logs show who ran what
- **Security:** no shared root password

### Who should be added?

- system administrators and IT staff
- developers
- power users

### Commands

```bash
sudo usermod -aG sudo username
groups username
sudo visudo
```

### Remarks

- the group change takes effect after logging in again
- RHEL/Fedora usually use the `wheel` group
- the sudo group usually grants full privileges, so assign it carefully
- for limited privileges, create a separate sudoers rule instead of adding the user to the group

## Locking and Unlocking User Accounts

**Lock**

```bash
sudo passwd -l joker
```

- `-l`: locks the password

**Unlock**

```bash
sudo passwd -u joker
```

- `-u`: unlocks the password

## Deleting a User

```bash
sudo userdel -r bob
```

- `userdel`: deletes user accounts
- `-r`: also removes the user's home directory and mail spool

### Verify that the user has been deleted

```bash
sudo grep -w 'bob' /etc/passwd
sudo ls -ld /home/bob
```

- `grep` should print nothing
- `ls` should show "No such file or directory"
