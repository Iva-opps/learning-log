# Your First Linux Lab
Date: 2026-12-17
Source: [Your Frist Linux Lab](https://labex.io/labs/linux-your-first-linux-lab-270253?course=quick-start-with-linux&skilltree=linux)

## About this Resource
- Basic Linux commands and fundamental rules.

## Commands
| Command     | What it does                           | Example                    |
|-------------|----------------------------------------|----------------------------|
|`id`       | is a Linux command that displays information about the current user and their group memberships.                 |   `uid=0(root) gid=0(root) groups=0(root)`                |
|`id -un`   |  prints only your username (the name for your current UID). | `Iva ` |

## Printing text

```bash
echo "Hello"
```

- Linux is case-sensitive: `echo`, `Echo` and `ECHO` are different
- Put a space between `echo` and the text
- Quotes keep the text together, including extra spaces

## Checking user information

```bash
id
```

| Field | Meaning |
|---|---|
| `uid` | user ID, the user's unique number |
| `gid` | ID of the user's primary group |
| `groups` | groups the user belongs to |

## Next step
- "Display User and Group Information" LabEx
