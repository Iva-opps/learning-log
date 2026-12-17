# Getting started with Linux
Date: 2026-12-17
Source: [Getting stated with Linux](https://labex.io/labs/linux-getting-started-with-linux-446315)

## About this Resource
- Since I don't have TryHackMe Premium, I found an alternative platform to continue learning Linux Fundamentals and practice Linux commands. 

## Commands
| Command     | What it does                           | Example                    |
|-------------|----------------------------------------|----------------------------|
|**date**     | display the current date and time      |`Thu Dec 17 17:52:00 CET 2026` |
|**date +%F** | date format YYYY-MM-DD                 |   `2026-12-17`                |
|**cal**      | display the current month as a calendar| `cal `                        |

Example output:
```text
   December 2026
Su Mo Tu We Th Fr Sa
       1  2  3  4  5
 6  7  8  9 10 11 12
13 14 15 16 17 18 19
20 21 22 23 24 25 26
27 28 29 30 31
```
| Command     | What it does                           | Example                    |
|-------------|---------------------------------------------------------------------|-----------------------|
|**expr**     | Evaluates simple expressions and performs basic calculations        | `expr 5 + 3 -> 8`     |

### ASCII Art
| Command     | What it does                           | Example                    |
|-------------|--------------------------------------------------------------------------------------------|---------------|
|**figlet**   | is a Linux command-line utility that displays text as large, decorative ASCII art letters. | `figlet "Iva"`|

Example output: 
```
 ___            
|_ _|_   ____ _ 
 | |\ \ / / _` |
 | | \ V / (_| |
|___| \_/ \__,_|
                
```
| Command     | What it does                           | Example                    |
|---------------|---------------------------------|------------------------|
|**-f slant**   | Selects the slanted font style. | `figlet -f slant "Iva"`|

Example output:
```
    ____           
   /  _/   ______ _
   / /| | / / __ `/
 _/ / | |/ / /_/ / 
/___/ |___/\__,_/  

```
| Command     | What it does                           | Example                    |
|-----------|------------------------------------|----------------------|
|**head**   | displays the first lines of a file | `head -n 3 notes.txt`|
|**clear**   | moves the old terminal output out of view. It does not remove commands, files, or directories.  |Most terminals also support `Ctrl+L` |
 
## What I learned
- Today I learned new command

## Still unclear
- Nothing for now, everything is clear.

## Next step
- "You frist Linux Lab" LabEx
