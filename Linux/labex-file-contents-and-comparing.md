# File Contents and Comparing
Date: 2026-12-22
Source: [Files Contents and Comparing](https://labex.io/labs/linux-file-contents-and-comparing-270251?course=quick-start-with-linux&skilltree=linux)

## About this Resource
- Working with file contents involves viewing, reading, and comparing files to identify differences, check information, and understand their structure.

## Commands
| Command     | What it does                           | Example                    |
|-------------|----------------------------------------|----------------------------|
|**cat**      | displays the contents of a file in the terminal. |`cat file.txt` |
|**-n**      | the **-n** here is called an option or a flag. It tells cat to number all output lines.  |`cat -n file.txt`  |
|**head**    | displays the beginning of a file. BY default, it shows the first 10 lines |`head file.txt`|
|**head -n1**  | shows the chosen number of lines from the start of a file.| |`head -n 3 file.txt` |
|**head -c1**     | show the chosen number of bytes from the start of a file. |`head -c 5 file.txt` |
|**diff**     | tells to compare the contents of file1 and file2. The command showing us that the content of line 1 is different betwween the two files. To make file1 match file2, that line "this is file1" would need to be replaced with "this is file2" |`diff file1 file21`| 
|**diff  -r**      | is an option tells diff to recursively compare subdirectoies as well. ~/Desktop and ~/Code are the paths to the two directories we're comparing.|`diff -r ~/Desktop ~/Code` |
|**tail** | displays the last 10 lines of a file by default. |`tail notes.tx`t|
|**tail -n5** | displays the last 5 lines of file | `tail -n5 notes.txt`|

## Next step
- Next lesson: 'The Manuscript Mystery'

