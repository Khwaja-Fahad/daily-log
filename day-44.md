# Day 44 - 2026-12-21

## Windows Fundamentals 3 (TryHackMe)
Room completed: 100%
Time spent: 30 minutes

This room covers the built-in security tools in Windows, following on from Windows Fundamentals 1 (desktop, file system, UAC, control panel, settings, task manager) and Windows Fundamentals 2 (System Configuration, Computer Management, Resource Monitor).

## Windows Update
Windows Update is a Microsoft service that provides security updates, feature enhancements, and patches for Windows and other Microsoft products such as Microsoft Defender.

Updates are typically released on the second Tuesday of each month, known as Patch Tuesday. Urgent updates do not have to wait for Patch Tuesday; Microsoft can push critical updates immediately through Windows Update.

Windows Update is located in Settings, and can also be accessed from the Run dialog or Command Prompt using control /name Microsoft.WindowsUpdate.

In managed environments, Windows Update settings may show as "managed" by an administrator, a message not typically seen by home users.

Historically, many users postponed or avoided installing updates, partly because a reboot is often required afterward. Microsoft addressed this with Windows 10: updates can be postponed but not ignored indefinitely, and the device will eventually reboot to apply them.

## Windows Security
Windows Security is described by Microsoft as the home to manage the tools that protect a device and its data. It is available through Settings.

The main protection areas are:
- Virus & threat protection
- Firewall & network protection
- App & browser control
- Device security

Status icons indicate the state of each area:
- Green: the device is sufficiently protected, no recommended actions
- Yellow: a safety recommendation to review
- Red: a warning requiring immediate attention

## Virus & threat protection
Divided into two parts: current threats, and virus & threat protection settings.

### Current threats
Scan options:
- Quick scan: checks folders where threats are commonly found
- Full scan: checks all files and running programs on the hard disk, which can take over an hour
- Custom scan: lets the user choose specific files and locations to check

Threat history:
- Last scan: Windows Defender Antivirus automatically scans the device periodically
- Quarantined threats: isolated and prevented from running, periodically removed
- Allowed threats: items identified as threats that the user has allowed to run (should only be done with full certainty of what is being allowed)

### Virus & threat protection settings
- Real-time protection: locates and stops malware from installing or running
- Cloud-delivered protection: faster protection using the latest data from the cloud
- Automatic sample submission: sends sample files to Microsoft to help protect against potential threats
- Controlled folder access: protects files, folders and memory areas from unauthorized changes by malicious or unknown applications; only approved, trusted apps can modify protected folders when enabled
- Exclusions: allows specific files or folders to be excluded from antivirus scanning, reducing false positives, though excluded items could contain threats and make the device vulnerable
- Notifications: sends alerts about the health and security of the device

Virus & threat protection updates: manually check for updates to Windows Defender Antivirus definitions.

Ransomware protection requires Controlled folder access to be enabled, which itself requires Real-time protection to be enabled.

Files or folders can be manually scanned on demand by right-clicking an item and selecting "Scan with Microsoft Defender".

## Firewall & network protection
Microsoft describes a firewall as controlling what traffic is and is not allowed to pass through ports, like a security guard checking the ID of everything trying to enter or exit a device.

Windows Firewall offers three profiles:
- Domain: applies to networks where the host can authenticate to a domain controller
- Private: a user-assigned profile for private or home networks
- Public: the default profile, used for public networks such as Wi-Fi hotspots at coffee shops or airports

Each firewall profile can be turned on or off, and can be set to block all incoming connections.

The firewall also allows specific apps through for each profile, with additional details available for some apps.

Advanced configuration of Windows Defender Firewall is intended for advanced users. The command to open it directly is WF.msc.

## App & browser control
This section controls settings for Microsoft Defender SmartScreen, which protects against phishing or malware websites and applications, and the downloading of potentially malicious files.

SmartScreen can be set to Warn, Block, or turned Off.

Check apps and files: SmartScreen checks for unrecognized apps and files downloaded from the web.

Exploit protection: built into Windows to help protect the device against attacks.

## Device security
### Core isolation
Memory Integrity prevents attacks from inserting malicious code into high-security processes.

### Security processor (TPM)
The Trusted Platform Module (TPM) is hardware-based technology designed to provide security-related functions. A TPM chip is a secure crypto-processor designed to carry out cryptographic operations, with physical security mechanisms that make it tamper-resistant, so malicious software cannot tamper with its security functions.

## BitLocker
BitLocker Drive Encryption is a data protection feature integrated with the operating system, addressing the threats of data theft or exposure from lost, stolen, or inappropriately decommissioned computers.

BitLocker offers the best protection on devices with a TPM (version 1.2 or later) installed. The TPM works with BitLocker to help protect user data and ensure a computer has not been tampered with while offline.

On systems without a TPM version 1.2 or later, a removable drive can be used instead to store the required startup key.

## Volume Shadow Copy Service (VSS)
VSS coordinates the actions needed to create a consistent shadow copy (also called a snapshot or point-in-time copy) of data to be backed up.

Shadow copies are stored in the System Volume Information folder on each drive with protection enabled.

If VSS is enabled (System Protection turned on), the following can be performed from advanced system settings:
- Create a restore point
- Perform system restore
- Configure restore settings
- Delete restore points

From a security perspective, malware authors are aware of this feature and some malware specifically searches for and deletes shadow copies, making recovery from a ransomware attack impossible without an offline or off-site backup.

## Key points
- Windows Update delivers security patches on a monthly schedule (Patch Tuesday), with urgent updates pushed immediately when needed.
- Windows Security brings together virus protection, firewall, app/browser control and device security in one place, using a green/yellow/red status system.
- Real-time protection, controlled folder access, and keeping exclusions minimal all strengthen Windows Defender Antivirus.
- The Windows Firewall has three profiles (Domain, Private, Public), and the Public profile is the default and most restrictive, relevant on networks like airport Wi-Fi.
- SmartScreen and Exploit Protection guard against malicious websites, files and attack techniques.
- TPM hardware supports cryptographic operations and tamper resistance, and works with BitLocker to encrypt drives.
- Volume Shadow Copy Service enables restore points and system restore, but is a known target for ransomware, which often deletes shadow copies to block recovery.

## Full forms
- TPM: Trusted Platform Module
- VSS: Volume Shadow Copy Service
