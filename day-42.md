# Day 42 - 2026-12-09

## Linux Fundamentals Part 2 (TryHackMe)
Room completed: 100%
Time spent: 30 minutes

## Extending Linux knowledge
Building on Linux Fundamentals Part 1, this room covers:
- Using flags and arguments to harness the full power of commands
- Copying and moving files, and learning important locations in the filesystem
- Understanding how access to files and folders is managed, and finding out my level of access

## Accessing Linux remotely
### How remote access works (SSH)
SSH (Secure Socket Shell) is a protocol that lets two devices talk to each other securely over a network. It protects what is sent so it cannot be read by anyone else while travelling across the internet, and the contents are revealed only once they reach the other machine. This is a foundational part of cyber security.

SSH lets me log in to computers remotely to use them. This is popular with Linux because many Linux computers do not have a desktop, so the command line has to be used instead.

### Logging in to a remote Linux computer
To log in with SSH, I need two things: the IP address of the remote computer, and the username and password for an account on that computer. The command is `ssh username@ip_address`.

Once connected, any commands I run execute on the remote computer, not on my own. A common security feature is that typed passwords are not shown on screen; I just type the password and press Enter.

## Extending commands: arguments
Most commands accept extra options called arguments, written as a hyphen plus the option (a flag or switch), such as `-a` in `ls -a`. By default, a command does its basic job. For example, running `ls` alone lists files but skips hidden ones.

Adding `-a` (short for `--all`) reveals hidden files and folders, which have names starting with a dot.

Commands that accept arguments often support a `--help` argument, which lists the possible options with a brief description, for example `ls --help`.

### The MAN (manual) page
MAN pages are a built-in source of documentation on Linux, similar to an instruction manual. Use `man` followed by the command name, for example `man ls`. Use the arrow keys to scroll, and Ctrl+C to exit.

## Managing files on Linux
Part 1 covered listing and finding files with `ls` and `find`, and navigating with `cd`. This part covers creating, copying, moving and deleting.

| Command | Full name | Purpose |
|---------|-----------|---------|
| touch | touch | Create a file |
| mkdir | make directory | Create a folder |
| cp | copy | Copy a file or folder |
| mv | move | Move or rename a file or folder |
| rm | remove | Remove a file or folder |

A full file path can be provided instead of navigating folder by folder, for example `directory1/directory2/note`.

### Creating files and folders
Running `touch recipe` creates an empty file called "recipe". The touch command only creates a blank file; adding content needs something else, such as `echo` or a text editor.

Running `mkdir mydirectory` creates a folder called "mydirectory". Multiple folders can be created with one command, and nested folders can be made at once, for example `mkdir Documents/Homework/Assignment1`.

### Removing files and folders
The rm command removes files directly, but removing a folder requires the `-R` argument alongside the folder's name, for example `rm -R mydirectory`.

### Copying and moving
The cp command takes two arguments: the existing file's name, and the name to assign to the new file, for example `cp recipe recipe2`. It copies the entire contents into the new file, leaving the original in place.

The mv command also takes two arguments, but it moves or renames the original file instead of copying it, for example `mv recipe recipe2`. It can be used to move a file into another folder, or to rename it in place.

## Common directories
The filesystem can be thought of as a tree: the trunk is the root (written as a single forward slash), the branches are directories such as /etc, /var and /home, and the leaves are further directories and files within them. The term "root" can mean the top of the whole filesystem, or the top directory of any set of files, such as a project's main directory.

### /etc
One of the most important root directories. Short for "etcetera", it is where system and program configuration files are stored. For example, the sudoers file here lists the users and groups permitted to run sudo or specific commands as the root user.

### /var
Short for "variable data". It stores data that services and applications write to or read often, such as log files (kept in /var/log) and other data not tied to a specific user, such as databases.

### /root
Unlike /home, /root is the home directory for the "root" system user. It is not located at /home/root, even though that might be expected.

### /tmp
Short for "temporary". Used to store data that only needs to be accessed once or twice. Like memory, its contents are cleared out once the computer restarts. Unlike other directories, any user can store files here.

## Permissions: users and groups
Adding `-l` to ls (so running `ls -l`) shows ten columns of detail about files, and the first three columns matter most for permissions. Each file or folder has characteristics that determine what actions are allowed, and which users or groups may perform them:
1. Read (open the file)
2. Write (make changes to the file)
3. Execute (run the file, such as a script or application)

### The difference between users and groups
A file has one owner, but can also be assigned a group of users, with its own separate set of permissions from the owner's. For example, a group might only be able to read a file, while the owner has full control, without changing who actually owns the file.

Real-world example: a school's IT staff need full access to install software and manage all student accounts on a machine, but students should not be logged in as administrator for their schoolwork, since that would give them control over the whole system, including other students' files and grades. Instead, each student has a limited account, and administrators switch into a higher-access account only when needed.

### Switching between users
The su command switches between users. Unless already the root user (or using root permissions through sudo), I need to know the username and password of the account to switch to. Using the `-l` switch, for example `su -l username`, starts a shell much more similar to the actual user logging in, inheriting more of that user's properties.

## Key points
- SSH lets me log in to and control a remote Linux computer securely over a network, and it requires the remote machine's IP address plus valid credentials.
- Flags and arguments (like -a, -l, -R) change how a command behaves, and --help and man are the built-in ways to learn what arguments a command accepts.
- touch, mkdir, cp, mv and rm are the core commands for creating, copying, moving and deleting files and folders.
- /etc holds configuration files, /var holds logs and application data, /root is the root user's home directory, and /tmp is temporary storage cleared on restart.
- File permissions (read, write, execute) apply separately to the owner and to an assigned group, which allows fine control over who can do what.
- su -l username switches to another user account, inheriting that user's environment.

## Full forms
- SSH: Secure Socket Shell
- IP: Internet Protocol
