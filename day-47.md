# Day 47 - 2026-12-29

## Linux Shells (TryHackMe)
Room completed: 100%
Time spent: 45 mintues

## Introduction to Linux shells
Operating systems can be interacted with through a Graphical User Interface (GUI) or a Command Line Interface (CLI). While a GUI involves clicking through options, performing tasks through the CLI by writing commands is more efficient and resource-friendly, and gives more power and control over operations.

A useful analogy: the OS is like a restaurant's kitchen. Using the GUI is like ordering food from a menu and having a waiter serve it. Using the CLI means going into the kitchen to cook the dish yourself, with the shell acting as a facilitator offering recipe suggestions along the way.

## How to interact with a shell
Most Linux distributions use Bash (Bourne Again Shell) as their default shell, though the exact default depends on the distribution.

Key basic commands:
- pwd (Print Working Directory): shows the current directory.
- cd (Change Directory): moves between directories.
- ls: lists the contents of a directory.
- cat filename: displays the contents of a file.
- grep: searches for a word or pattern inside a file, useful for extracting specific entries or keywords from large files. For example, grep THM dictionary.txt searches for the word "THM" within that file and displays the matching line.

## Types of Linux shells
Different shells are available on Linux, each with its own features. To check which shell is currently in use: echo $SHELL. To list all shells installed on the system, the file /etc/shells contains them, viewable with cat /etc/shells.

To switch shells temporarily, simply type the shell's name (for example zsh). To permanently change the default shell, use chsh -s /path/to/shell.

### Bourne Again Shell (Bash)
The default shell for most Linux distributions, and an enhanced replacement for older shells like sh, ksh, and csh, borrowing capabilities from all of them. Key features:
- Widely used with strong scripting capabilities and extensive documentation.
- Tab completion: pressing Tab mid-command autocompletes it based on a possible match, or offers multiple suggestions.
- Keeps a history file logging all commands; the up/down arrow keys recall previous commands, and typing history displays them all.
- No built-in syntax highlighting or auto spell correction.

### Friendly Interactive Shell (Fish)
Not installed by default, Fish focuses on user-friendliness. Key features:
- Very simple syntax, suited to beginners.
- Auto spell correction for commands.
- Customizable prompt with themes.
- Built-in syntax highlighting, coloring different parts of a command based on their role, improving readability and helping to spot errors.
- Also offers scripting, tab completion, and command history, though with more limited scripting than Bash.

### Z Shell (Zsh)
Not installed by default, Zsh is a modern shell combining functionality from previous shells. Key features:
- Advanced tab completion, extendable heavily with plugins.
- Scripting capability combining Bash's traditional capabilities with extra features.
- Auto spell correction, like Fish.
- Extensive customization (notably through the oh-my-zsh framework), though this can make it slower than other shells.
- Syntax highlighting available via plugins, not built in by default.

| Feature | Bash | Fish | Zsh |
|---|---|---|---|
| Scripting | Widely compatible, extensively documented | Limited compared to the others | Excellent, combines Bash capabilities with extras |
| Tab completion | Basic | Advanced, suggestion-based | Heavily extendable via plugins |
| Customization | Basic | Good, via interactive tools | Advanced, via oh-my-zsh |
| User friendliness | Less friendly but familiar to traditional users | Most user-friendly | Can be highly friendly with customization |
| Syntax highlighting | Not available | Built-in | Available via plugins |

## Shell scripting and components
A shell script is a set of commands saved in a file, executed together rather than typed individually each time a repetitive task needs to be performed. This automates tasks and saves time. Scripting can also be done in various programming languages beyond shell scripts specifically.

### Creating a script
Scripts are written using a text editor and saved with a .sh extension (the default for bash scripts), for example using nano first_script.sh.

### Shebang
Every script should start with a shebang: a combination of characters at the beginning of the script, starting with #! followed by the interpreter to use. For a bash script: #!/bin/bash

### Variables
A variable stores a value for reuse throughout a script, avoiding the need to repeatedly write out complex or repeated values. The echo command displays text, and read takes user input and stores it into a named variable. Example structure: display a prompt with echo, read the response into a variable with read, then reference that variable later with a dollar sign prefix (for example $name) to use its stored value.

### Executing a script
Scripts need execution permission before they can run, granted with chmod +x scriptname.sh. Once permission is granted, the script is executed by prefixing it with ./ (for example ./first_script.sh). The ./ tells the shell to run the file located in the current directory; without it, the shell searches the PATH environment variable instead, which does not include the current directory by default, resulting in an error if the script isn't found there.

### Loops
A loop repeats a block of code multiple times. A for loop can iterate through a range of values (for example numbers 1 to 10), assigning each value to a variable in turn and executing the code between do and done for each iteration.

### Conditional statements
Conditional statements execute specific code only when a condition is met, using if, and optionally else for an alternative branch, ending with fi. For example, a script can take a username as input and compare it against an expected value, displaying different output depending on whether the names match.

### Comments
Comments explain parts of the code for readability, written with a # followed by a space and the explanatory text. Comments do not affect how a script runs, but good scripts include them, especially around major or complex sections, to make the code easier to understand later or when shared with others.

## Practical application: combining script components
Variables, loops, and conditional statements can be combined to build more complete scripts. For example, a script that verifies a user's identity (such as for accessing a secured locker) might use a loop to prompt sequentially for a username, company name, and PIN, storing each in variables, then use a conditional statement combining multiple comparisons (using the && "and" operator) to check all three values match expected ones before granting or denying access.

## Investigating files with grep
grep is a powerful tool for searching through many files at once for a specific keyword, such as a flag or important entry hidden somewhere in a directory of log files. Scripts can be written or adapted to search through all files of a specific extension (for example .log) within a target directory for a given keyword, which is useful for investigation and incident response work when searching large volumes of log data for indicators of compromise.

## Key points
- The CLI, accessed through a shell, offers more power and efficiency than a GUI for operating system tasks.
- Bash, Fish, and Zsh are three common Linux shells, each with different strengths in scripting, customization, and user-friendliness; Bash remains the default and most widely compatible for scripting.
- Shell scripts automate repetitive command sequences, built from fundamental components: variables (storing reusable values), loops (repeating actions), conditional statements (branching logic based on conditions), and comments (explaining the code).
- Every bash script starts with a shebang (#!/bin/bash) and requires execution permission (chmod +x) before it can be run with ./scriptname.sh.
- grep is essential for searching text patterns within files, scaling from single files to automated searches across many files, which is directly useful for log analysis and investigation work.

## Full forms
- GUI: Graphical User Interface
- CLI: Command Line Interface
- Bash: Bourne Again Shell
- Fish: Friendly Interactive Shell
- Zsh: Z Shell
- PIN: Personal Identification Number
