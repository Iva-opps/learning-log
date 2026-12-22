# Files Contents and Comparing
Date: 2026-12-22
Source: [Files Contents and Comparing](https://labex.io/labs/linux-file-contents-and-comparing-270251?course=quick-start-with-linux&skilltree=linux)

## About this Resource
- Working with file contents involves viewing, reading, and comparing files to identify differences, check information, and understand their structure.

## Commands
| Command     | What it does                           | Example                    |
|-------------|----------------------------------------|----------------------------|
|**cat**      | is a command has displayed it for us in the terminal | |
|** -n**      | the **-n** here is called an option or a flag. It tells cat to number all output lines.  |  |
|** -n1**     | is an option that tells head to show only the frist line. The 1 can be changed to any number to show that many lines. | |
|** -c1**     | tells head to show only the frist byte (character) of the line. Like with -n, you can change the 1 to any number to see that many bytes. | |
|**diff**     | tells to compare the contents of file1 and file2. The command showing us that the content of line 1 is different betwween the two files. To make file1 match file2, that line "this is file1" would need to be replaced with "this is file2" || 
|**diff  -r**      | is an option tells diff to recursively compare subdirectoies as well. ~/Desktop and ~/Code are the paths to the two directories we're comparing.| |


## Next step
- Next lesson: 'The Manuscript Mystery'

