# Date, Calendar and Simple Terminal Tools
Date: 2026-12-17
Source: [Getting Started with Linux](https://labex.io/labs/linux-getting-started-with-linux-446315)

## Date, calendar and calculations

| Command | What it does | Example |
| --- | --- | --- |
| `date` | displays the current date and time | `date` |
| `date +%F` | displays the date as YYYY-MM-DD | `date +%F` |
| `cal` | displays the current month as a calendar | `cal` |
| `expr` | performs simple integer calculations | `expr 5 + 3` (output: `8`) |

Example output of `cal`:
```text
   December 2026
Su Mo Tu We Th Fr Sa
       1  2  3  4  5
 6  7  8  9 10 11 12
13 14 15 16 17 18 19
20 21 22 23 24 25 26
27 28 29 30 31
```

## ASCII art

ASCII (American Standard Code for Information Interchange) assigns numbers to characters. ASCII art is made of text characters.

| Command | What it does | Example |
| --- | --- | --- |
| `figlet` | displays text as large ASCII art letters | `figlet "Iva"` |
| `figlet -f slant` | uses the slanted font | `figlet -f slant "Iva"` |

Example output of `figlet "Iva"`:
```text
 ___            
|_ _|_   ____ _ 
 | |\ \ / / _` |
 | | \ V / (_| |
|___| \_/ \__,_|
```

## Files and screen

| Command | What it does | Example |
| --- | --- | --- |
| `head` | displays the first lines of a file | `head -n 3 notes.txt` |
| `clear` | clears the visible screen without deleting files or history (`Ctrl+L` does the same in most terminals) | `clear` |
 
