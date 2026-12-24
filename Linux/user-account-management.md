# User Account Management

Date: 2026-12-24 
Source: [User Account Management](https://labex.io/labs/linux-user-account-management-49?course=quick-start-with-linux&skilltree=linux)

## Commands

| Command | What it does | Example |
|---|---|---|
| `grep` | |  |


## Creating a New User

```sudo useradd joker
```

- `sudo`: runs the command as root (may ask for a password)
- `useradd`: changes ownership
- `joker`: username we're creating

*note* if you try to run this command without sudo, you get "premissions denied" error. 

### Verify the user

```sudo grep -w 'joker' /etc/passwd
```

- `/etc/passwd`: Each line represents one user account, with different pieces of information seperated by colons.

**Output**

```joker:x:5001:5001::/home/joker:/bin/sh
```
- Username:`joker`
- Password:`x` *(the actual password is storred secuerly elsewhere)*
- User ID:`5001`
- Group ID:`5001`
- Home Directory:`/home/joker`, but it hasn't been created yet
- Default Shel:`/bin/sh`

## Creating a User with a Home Directory

```sudo useradd -m bob
```

- `m`:tells the system to create a home directory for the user.
*A home directory is like a personal folder where a user can store their files and settings.*


### Verify a Home Directory was created

```sudo ls -ld /home/bob
```

**output**
```drwxr-x--- 2 bob bob 57 Jan 19 13:33 /home/bob
```

- `d`:at the start means it's a directory
- `rwxr-x---`:shows who can read, write, or execute in this directory
- `bob`:entiers show that both the user and group owner of this directory is bob 
- `57`:is the size of the directory bytes
- `Jan 19 13:33`:is when the directory was created
- `/home/bob`:is the location of the directory


## Modifying User Properties

```sudo usermod -d /home/wayne joker
```

- `usermod`:modify user account settings
- `-d /home/wayne`:specifes the new home directory
- `joker`:is the user we're modifying

### Verify the change

```sudo grep -w 'joker' /etc/passwd
```

- `-w`:is used to match the whole word
- `grep`:search for th word in the file.

## Changing User Shell

```sudo usermod -s /bin/bash joker
```

- `/bin/bash`:at the end of joker's entry. *This means bash is now joker's default shell*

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
    sudo usermod -aG sudo username
    groups username
    sudo visudo

### Remarks
- the group change takes effect after logging in again
- RHEL/Fedora usually use the `wheel` group
- the sudo group usually grants full privileges, so assign it carefully
- for limited privileges, create a separate sudoers rule instead of adding the user to the group

## Adding a User to a Group

```sudo usermod -aG sudo joker
```

-`usermod`:modify user accounts
-`-aG`:means *"append to Group"* add to a group without removing from other groups
- `sudo`:is the group we're adding the user to
-`joker`:is the user we're modifying

## Locking and Unlocking User Accounts

**lock**

```sudo passwd -l joker
```

-`-l`:the option lock the password

**unlock**

```sudo passwd -u joker
```

-`-u`:option unlocks the password

## Deleting a User

```sudo userdel -r bob
```

-`userdel`:deletes user accounts
-`-r`:the option removes the user's home dirctory and mail spool

### Verify that the user has been deleted
```sudo grep -w 'bob' /etc/passwd
sudo ls -ld /home/bob
``` 
