# Module 01: What Happens When Bash Runs a Command?

### Key Concepts
- **Terminal:** The interface you use to type commands.
- **Shell:** A program that understands your commands (e.g., Bash).
- **Command:** An instruction you ask the system to run (e.g., pwd, ls).
- **Process:** A running instance of a program with a process ID (PID).
- **Script:** A text file with multiple commands that Bash can run automatically.

### How It Works
Terminal -> Bash (Shell) -> Command (e.g., pwd) -> Operating System -> Result (output).

### Key Commands
- **type:** Tells if a command is a shell builtin or external program.
- **pwd:** Prints your current working directory.
- **printf:** Prints formatted output (more reliable than echo).
- **command -v:** Shows the full path of the command program.

### Practice
Use `type` or `command -v` to identify which of these are Bash builtins and which are external programs: `pwd`, `printf`, `ls`, `grep`.

---

## Module 02: Build and Execute Your First Bash Script

### Create Your Script
- Create a file: `hello.sh`.
- Add a shebang, commands, and comments.

### Example: hello.sh
```bash
#!/bin/bash
# Simple hello script
echo "Hello from Bash!"
```
Run the Script (Three Ways)
 * bash hello.sh: Runs the script using the Bash interpreter (no executable permission required).
 * chmod u+x hello.sh: Adds execute permission for your user.
 * ./hello.sh: Runs the script directly (requires execute permission).
Why Does It Work This Way?
 * bash hello.sh works without execute permission because you are explicitly telling Bash to read and run the file.
 * ./hello.sh runs the file directly, so the operating system checks if it has execute permission.
Common Failure
 * Permission denied: The script is not executable. Fix: chmod u+x hello.sh.
 * Command not found: The file is not in your current directory or the path is wrong. Fix: Use ./hello.sh or the correct path.
Practice
Create a script that prints: The current user, the current date, your working directory.
Module 03: Variables, Environment and Script Configuration
Key Concepts
 * Shell Variable: A name-value pair used only in the current shell.
 * Environment Variable: A variable available to child processes.
How It Works
Parent Shell (Bash) -> export APP_ENV=dev -> Child Process (e.g., script.sh) sees APP_ENV=dev.
Useful Commands
 * name=veriqa: Creates a shell variable named name.
 * printf "%s\n" $name: Prints the value of the variable.
 * export APP_ENV=dev: Makes APP_ENV available to child processes.
 * today=$(date +\+\%F): Runs the date command and saves the output (e.g., 2026-12-05) in today.
Common Mistake
 * Assuming every shell variable is available to child processes.
 * Variable exists only in this shell; no child processes see it.
Practice
Create a script that: Reads an application name (e.g., Nginx), reads an environment (e.g., dev or prod), exports the environment variable, prints a summary message.
Module 04: Quoting, Expansion and Filenames With Spaces
Key Concepts
 * Single Quotes (' '): Keep text exactly as written (no variable expansion).
 * Double Quotes (" "): Allow variable expansion.
 * Globbing: Pattern matching files (e.g., *.log, *.sh).
 * Word Splitting: Unquoted variables can be split into multiple words (e.g., server logs.txt -> two words).
 * Safe Expansion: Always quote variables: "$variable".
Example: Unquoted vs Quoted Expansion
 * Unquoted (Problem): file="server logs.txt", cat $file -> Treated as two arguments: server logs.txt (usually fails).
 * Quoted (Correct): file="server logs.txt", cat "$file" -> Treated as one argument: server logs.txt (works).
Common Failure
 * A script treats a filename containing spaces as multiple arguments.
 * Example (Failure): cp $file /backup/, cp "$file" /backup/.
Practice
Create a file with a space: touch "app logs.txt". Write a script that: Accepts an input name, checks if the file exists, prints a safe summary message.
