# Day 43 - 2026-12-16

## Linux Fundamentals Part 3 (TryHackMe)
Room completed: 100%
Time spent: 1 hour

## Terminal text editors
Storing text in files using echo with the pipe operators (> and >>) is not efficient for files with multiple lines. Terminal text editors solve this problem.

### Nano
Nano is easy to get started with. To create or edit a file, the command is nano followed by the filename. Once launched, text can be entered or modified directly, navigating lines with the up and down arrow keys, or starting a new line with Enter.

Nano has features that cover the most general needs of a text editor, including searching for text, copying and pasting, jumping to a line number, and finding out the current line number. These features are used by pressing Ctrl plus a corresponding letter, shown as a caret (^) on Linux. For example, Ctrl+X exits Nano.

### VIM
VIM is a much more advanced text editor. Benefits include being customisable (keyboard shortcuts can be changed), syntax highlighting (useful for writing or maintaining code, popular with developers), working on all terminals even where nano is not installed, and having many resources such as cheatsheets and tutorials available.

## Maintaining your system: automation
Users may want to schedule an action or task to happen after the system boots, such as running commands, backing up files, or launching programs.

The cron process is managed through crontabs. Crontab is one of the processes started during boot, responsible for facilitating and managing cron jobs. A crontab is a special file with formatting recognised by the cron process to execute each line step by step.

Crontabs require six specific values:

| Value | Description |
|-------|-------------|
| MIN | What minute to execute at |
| HOUR | What hour to execute at |
| DOM | What day of the month to execute at |
| MON | What month of the year to execute at |
| DOW | What day of the week to execute at |
| CMD | The actual command that will be executed |

Example: backing up a user's Documents folder every 12 hours would use a formatting like 0 */12 in the minute and hour fields followed by the command. Crontabs support the wildcard or asterisk (*), used when a specific field does not matter, meaning it should run regardless of that value.

Crontabs can be edited using crontab -e, which opens a chosen editor such as Nano.

## Maintaining your system: package management
When developers want to submit software to the community, they submit it to an apt repository. If approved, their programs are released for general use. This reflects two strengths of Linux: user accessibility and the value of open source tools.

Operating system vendors maintain their own repositories, but community repositories can also be added to extend the OS's capabilities, using the add-apt-repository command or by listing another provider.

The apt command is part of the apt package management software, which manages packages and sources, and installs or removes software. One benefit of apt over simpler installers like dpkg is that added repositories are also checked for updates whenever the system updates.

When adding new software from outside the default repositories, the integrity of what is downloaded is guaranteed using GPG (Gnu Privacy Guard) keys. These keys act as a safety check from the developers, and if the keys do not match what the system trusts, the software will not be downloaded.

The general process for adding a new repository:
1. Download and trust the GPG key for the software's developers.
2. Add the repository information to a new file in /etc/apt/sources.list.d (good practice is a separate file per third-party repository).
3. Run apt update so apt recognises the new entry.
4. Install the software with apt install.

Removing a repository is the reverse process, using add-apt-repository --remove or manually deleting the added file, then removing the software itself with apt remove.

## Maintaining your system: logs
Log files are located in the /var/log directory and contain logging information for applications and services running on the system. The operating system automatically manages these logs through a process called rotating.

Logs are useful for monitoring the health of a system and protecting it. Logs for a service like a web server contain information about every single request, which allows developers or administrators to diagnose performance issues or investigate an intruder's activity. Two types of log files of particular interest are the access log and the error log.

There are also logs that store information about how the OS itself is running, and actions performed by users, such as authentication attempts.

Examples of services with logs worth monitoring:
- An Apache2 web server
- The fail2ban service, used to monitor attempted brute forces
- The UFW service, used as a firewall

## General and useful utilities
### Downloading files (wget)
wget allows downloading files from the web via HTTP, as if accessing the file in a browser. The command needs only the address of the resource, for example a direct link to a file hosted online.

### Transferring files between hosts (SCP)
SCP (secure copy) is a means of securely copying files between two computers using the SSH protocol for both authentication and encryption, unlike the regular cp command which only works locally.

SCP works on a model of SOURCE and DESTINATION, allowing files or directories to be copied from the current system to a remote system, or from a remote system to the current system, provided valid credentials exist on both systems.

Copying a local file to a remote system follows this pattern: scp localfile user@remote_ip:/path/to/destination
Copying a file from a remote system to the local system reverses the source and destination: scp user@remote_ip:/path/to/remotefile localfile

### Serving files from a host (Python web server)
Python3 provides a lightweight module called HTTPServer, which turns a computer into a simple web server that serves files from the directory the command is run in. Other computers can then download these files using commands like curl and wget.

The command python3 -m http.server starts the module, by default on port 8000. Because the server runs continuously in that terminal, a separate terminal is needed to then download files from it with wget, specifying the port in the URL. Ctrl+C stops the server when finished.

One limitation of this module is that it has no indexing, so the exact name and location of the file must already be known.

## Processes 101
Processes are the programs running on a machine, managed by the kernel. Each process has an ID associated with it, known as its PID, which increments in the order processes start.

### Viewing processes
The ps command lists running processes in the current session, along with information such as status code, session, CPU usage time, and the command being executed.

To see processes run by other users, and system processes that don't run from a session, ps aux is used instead.

The top command gives real-time statistics about running processes, refreshing periodically and also when navigating rows with the arrow keys.

### Managing processes
Signals can be sent to terminate processes, with different signals controlling how "cleanly" a process is handled by the kernel. The kill command followed by a PID sends a termination signal to that process.

Some signals that can be sent:
- SIGTERM: kills the process, but allows it to do some cleanup tasks beforehand
- SIGKILL: kills the process immediately, with no cleanup
- SIGSTOP: stops or suspends a process

### How processes start
The operating system uses namespaces to split up available resources (such as CPU, RAM and priority) among processes, similar to slicing a cake. Processes within the same namespace can see each other, but not processes in other namespaces, which is useful for isolation and security.

The process with PID 0 is started when the system boots. On Ubuntu this is the system's init process, such as systemd, which manages processes and sits between the operating system and the user. Any program started afterward becomes a child process of systemd, controlled by it but running as its own process while sharing resources from it.

### Getting processes/services to start on boot
Critical software such as web servers, database servers or file transfer servers can be configured to start automatically during boot, often set up by administrators.

systemctl is the command used to interact with the systemd process. Its format is systemctl [option] [service]. Common options include start, stop, enable, disable and status. For example, starting a service uses start, and configuring it to launch automatically at boot uses enable.

### Backgrounding and foregrounding processes
Processes can run in the foreground or background. A command run normally in a terminal runs in the foreground, with its output returned directly. Adding the & operator after a command runs it in the background instead, returning only the process ID rather than the ongoing output.

This is useful for commands like file copying, allowing further commands to be run without waiting for the first to finish.

Ctrl+Z backgrounds (suspends) a currently running process or script, effectively pausing its execution, without needing the & operator.

Once a process is backgrounded, the fg command brings it back into focus in the foreground, where its output and interaction resume.

## Key points
- Terminal text editors like nano and VIM allow efficient multi-line editing of files directly in the terminal.
- Crontabs schedule recurring tasks using six fields (minute, hour, day of month, month, day of week, command), with asterisks as wildcards for any value.
- Package management with apt installs, removes and updates software, while GPG keys verify the integrity of added repositories.
- Logs in /var/log record application, service and system activity, and are essential for diagnosing issues and investigating security incidents.
- wget downloads files over HTTP, scp securely transfers files between systems over SSH, and Python's HTTPServer module can quickly serve files for download.
- Every running program is a process with a unique PID, and commands like ps, ps aux and top show process information.
- Signals like SIGTERM, SIGKILL and SIGSTOP control how a process is terminated or paused.
- systemctl manages whether a service starts, stops, or launches automatically on boot.
- Processes can run in the foreground or background, switched between using &, Ctrl+Z, and the fg command.

## Full forms
- SSH: Secure Shell
- SCP: Secure Copy
- PID: Process ID
- GPG: Gnu Privacy Guard
- UFW: Uncomplicated Firewall
