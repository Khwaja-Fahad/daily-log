# Day 46 - 2026-12-27

## Windows PowerShell (TryHackMe)
Room completed: 100%
Time spent: 90 minutes

## What is PowerShell
PowerShell is a cross-platform task automation solution made up of a command-line shell, a scripting language, and a configuration management framework. It combines a command-line interface and a scripting language built on the .NET framework.

Unlike older text-based command-line tools, PowerShell is object-oriented, meaning it can handle complex data types and interact with system components more effectively than plain text processing allows. Initially exclusive to Windows, PowerShell later expanded to support macOS and Linux.

### A brief history
PowerShell was developed to overcome the limitations of existing command-line tools like cmd.exe and batch files, which fell short in automating and managing increasingly complex enterprise Windows environments in the early 2000s.

Jeffrey Snover, a Microsoft engineer, recognised that Windows and Unix handled system operations differently: Windows used structured data and APIs, while Unix treated everything as text files, making it impractical to simply port Unix tools to Windows. His solution was an object-oriented approach combining scripting simplicity with the .NET framework. PowerShell was released in 2006.

As IT environments evolved to include multiple operating systems, Microsoft released PowerShell Core in 2016, an open-source, cross-platform version running on Windows, macOS, and Linux.

### Objects: the power in PowerShell
In programming, an object represents an item with properties (characteristics) and methods (actions). For example, a car object might have properties like Color, Model, and FuelLevel, and methods like Drive(), HonkHorn(), and Refuel().

In PowerShell, objects are fundamental units that encapsulate data and functionality. An object can contain data such as file names, usernames or sizes as properties, and carry methods such as copying a file or stopping a process.

Traditional Command Shell commands are text-based, processing and outputting data as plain text. When a cmdlet (pronounced command-let) runs in PowerShell, it returns objects that retain their properties and methods, allowing for more powerful and flexible data manipulation without needing additional text parsing.

## PowerShell basics
### Launching PowerShell
PowerShell can be launched in several ways from a Windows GUI:
- Start Menu: type powershell in the search bar
- Run Dialog: Win + R, type powershell, press Enter
- File Explorer: type powershell in the address bar of any folder to open PowerShell in that directory
- Task Manager: File > Run new task, type powershell

It can also be launched from within Command Prompt (cmd.exe) by typing powershell.

### Basic syntax: Verb-Noun
PowerShell commands are called cmdlets. They follow a consistent Verb-Noun naming convention, making it easy to understand what each cmdlet does. The Verb describes the action, and the Noun specifies the object being acted on. For example:
- Get-Content: retrieves (gets) the content of a file and displays it
- Set-Location: changes (sets) the current working directory

### Basic cmdlets
Get-Command lists all available cmdlets, functions, aliases, and scripts in the current session, and is essential for discovering what commands can be used. Output can be filtered by property, for example using -CommandType "Function" to show only functions.

Get-Help provides detailed information about cmdlets, including usage, parameters, and examples. Appending -examples to a Get-Help command shows common usage examples for that cmdlet.

PowerShell includes aliases, shortcuts or alternative names for cmdlets, to ease the transition for users familiar with traditional command-line tools. Get-Alias lists all available aliases. For example, dir is an alias for Get-ChildItem, and cd is an alias for Set-Location.

### Finding and downloading cmdlets
PowerShell's functionality can be extended by downloading additional cmdlets from online repositories. Find-Module searches for modules (collections of cmdlets) in repositories like the PowerShell Gallery, supporting wildcard searches on partial names. Once identified, Install-Module downloads and installs a module, making its cmdlets available for use.

## Navigating the file system and working with files
Many PowerShell cmdlets have counterparts in the traditional Windows CLI:

| Task | PowerShell cmdlet | Traditional equivalent |
|------|-------------------|------------------------|
| List directory contents | Get-ChildItem | dir (Windows), ls (Unix) |
| Change directory | Set-Location | cd |
| Create a file or folder | New-Item -ItemType "File"/"Directory" | type nul / mkdir |
| Remove a file or folder | Remove-Item | del / rmdir |
| Copy items | Copy-Item | copy |
| Move items | Move-Item | move |
| Read file contents | Get-Content | type (Windows), cat (Unix) |

Unlike traditional Windows CLI, which uses separate commands for files and directories, PowerShell simplifies this by using the same set of cmdlets (New-Item, Remove-Item) for both, specifying the type with a parameter such as -ItemType.

## Piping, filtering, and sorting data
Piping allows the output of one command to be used as input for another, represented by the | symbol. In PowerShell, piping is more powerful than in traditional shells because it passes objects rather than plain text, carrying their properties and methods along with the data.

Key cmdlets for working with piped data:
- Sort-Object: sorts objects by a specified property, for example sorting files by their Length (size)
- Where-Object: filters objects based on specified conditions, returning only those meeting the criteria
- Select-Object: selects specific properties from objects, or limits the number of objects returned
- Select-String: searches for text patterns within files, similar to grep on Unix or findstr on Windows, and supports full regular expression matching

Comparison operators used with Where-Object include:
- -eq: equal to
- -ne: not equal to
- -gt: greater than (strict)
- -ge: greater than or equal to
- -lt: less than (strict)
- -le: less than or equal to
- -like: matches a specified pattern (supports wildcards)

Pipelines are not limited to two cmdlets and can be extended by chaining more commands together to build complex sequences of sorting and filtering.

## System and network information
Get-ComputerInfo retrieves comprehensive system information in a single command, including operating system details, hardware specifications, and BIOS details, far more than its traditional counterpart systeminfo.

Get-LocalUser lists all local user accounts on the system, showing username, account status (enabled or not), and description for each, essential for managing accounts and understanding a machine's security configuration.

Get-NetIPConfiguration provides detailed information about network interfaces, including IP addresses, DNS servers, and gateway configuration, similar to ipconfig.

Get-NetIPAddress shows details for all IP addresses configured on the system, including inactive ones.

## Real-time system analysis
For dynamic, real-time aspects of a system, beyond static configuration details:

Get-Process shows all currently running processes, including CPU and memory usage, useful for monitoring and troubleshooting.

Get-Service retrieves information about service status (running, stopped, paused), used extensively in troubleshooting and also by forensics analysts hunting for anomalous services on a system.

Get-NetTCPConnection displays current TCP connections, showing local and remote endpoints. This is particularly useful during incident response or malware analysis, as it can uncover hidden backdoors or connections to an attacker-controlled server. It includes an OwningProcess property identifying which process started each connection.

Get-FileHash generates file hashes, valuable in incident response, threat hunting, and malware analysis for verifying file integrity and detecting tampering.

PowerShell can also view Alternate Data Streams (ADS) attached to a file using Get-Item with the -Stream * parameter. The default data stream of an NTFS file is :$DATA; any additional named stream attached to the file is an Alternate Data Stream, which can be used to hide data.

## Scripting
Scripting is the process of writing and executing a series of commands in a text file (a script) to automate tasks that would otherwise be done manually. Each line in a script is effectively a task the computer carries out automatically, saving time, reducing errors, and enabling tasks too complex or tedious to perform manually.

PowerShell scripting is valuable across cyber security roles:
- Blue team (incident responders, malware analysts, threat hunters): automating log analysis, detecting anomalies, extracting indicators of compromise (IOCs), reverse-engineering malware, and automating intrusion scans.
- Red team (penetration testers, ethical hackers): automating system enumeration, executing remote commands, and crafting obfuscated scripts to bypass defences.
- System administrators: automating integrity checks, managing configurations, securing networks, enforcing security policies, and responding automatically to incidents.

### Invoke-Command
Invoke-Command is essential for executing commands on remote systems, fundamental for system administrators, security engineers, and penetration testers. It enables efficient remote management and, combined with scripting, automation of tasks across multiple machines.

Two main usage patterns:
- Running a script located on the local computer against a remote computer, with results returned locally, using the -FilePath parameter with -ComputerName.
- Running a command directly on a remote computer using the -ScriptBlock { } parameter, without needing a saved script file, optionally combined with -Credential to specify which account's security context to run under.

## Key points
- PowerShell is object-oriented, unlike traditional text-based shells, which is why its filtering, sorting and data manipulation capabilities are far more powerful.
- Cmdlets follow a consistent Verb-Noun naming pattern, making their purpose predictable and easy to discover with Get-Command and Get-Help.
- PowerShell unifies file and directory management cmdlets (New-Item, Remove-Item, Copy-Item, Move-Item) rather than using separate commands per item type.
- Piping with objects (not just text) allows powerful chains of Sort-Object, Where-Object, Select-Object and Select-String.
- Cmdlets like Get-Process, Get-Service, Get-NetTCPConnection and Get-FileHash are core tools for real-time system analysis, incident response, and threat hunting.
- Alternate Data Streams (ADS) can hide extra data attached to an NTFS file beyond its normal visible content.
- PowerShell scripting and Invoke-Command enable automation and remote management across both defensive and offensive security work.

## Full forms
- ADS: Alternate Data Streams
- IOC: Indicator of Compromise
- NTFS: New Technology File System
- API: Application Programming Interface
