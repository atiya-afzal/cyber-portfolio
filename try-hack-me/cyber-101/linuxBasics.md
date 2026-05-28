# Linux Fundamentals - Terminal Basics

## Overview

In this task, I learned basic Linux terminal commands used for navigation, file handling, searching, and output redirection. These commands are essential for working in Linux systems, especially when no graphical interface is available.



## Commands Learned

### echo

Used to display text in the terminal.

echo "Hello Friend!"


### whoami

Used to identify the currently logged-in user.


whoami


### ls

Lists files and directories in the current location.

ls

### cd

Changes the current directory.

cd folname

### pwd

Displays the current working directory.


pwd


### cat

Displays the contents of a file.


cat welcome


## File Searching

### find

Used to search for files and directories.

Find a specific file:

find -name passwords.txt


Find all .txt files:

find -name *.txt


## Searching Inside Files

### grep

Searches inside files for specific text or values.


grep "81.143.211.90" access.log


Recursive search:


grep -R "PRETTY_NAME" /etc/


## Linux Operators

### Background Operator (&)

Runs commands in the background.

command &

### Command Chaining (&&)

Runs the second command only if the first succeeds.

command1 && command2


### Output Redirection (>)

Replaces file contents with new output.


echo password123 > passwords

### Append Operator (>>)

Adds output to the end of a file without overwriting existing content.


echo tryhackme >> passwords



## Skills Practiced

* Linux terminal navigation
* File searching
* Searching log files
* Working with Linux operators
* Basic command-line usage
* File redirection and appending

---

## Conclusion

This task helped me understand essential Linux commands commonly used in cybersecurity and system administration. I also practiced searching files, viewing logs, and using operators to control command output efficiently.
