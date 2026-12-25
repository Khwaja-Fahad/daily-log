# Day 45 - 2026-12-25

## Active Directory Basics (TryHackMe)
Room completed: 100%
Time spent: 2 hours

## Windows domains
Managing a small network of five computers and five employees individually is manageable: logging into each machine separately, creating users for each person, and configuring accounts one by one. But once a business grows to hundreds of computers and users across multiple offices, managing each machine as a separate entity becomes impractical.

A Windows domain solves this problem. A domain is a group of users and computers under the administration of a business, centralising the administration of a Windows computer network in a single repository called Active Directory (AD). The server running Active Directory services is known as a Domain Controller (DC).

Main advantages of a Windows domain:
- Centralised identity management: all users across the network can be configured from Active Directory with minimum effort.
- Managing security policies: security policies can be configured directly from Active Directory and applied to users and computers across the network as needed.

A familiar real-world example is a school or university network, where the same username and password work on any campus machine, because the authentication process is forwarded back to Active Directory for checking. Active Directory is also what restricts students from accessing the control panel on shared machines, by deploying policies network-wide.

## Active Directory
The core of any Windows Domain is Active Directory Domain Service (AD DS), which acts as a catalogue holding information about all the "objects" on the network, including users, groups, machines, printers and shares.

### Users
Users are one of the most common object types in Active Directory. They are "security principals," meaning they can be authenticated by the domain and assigned privileges over resources like files or printers. Users can represent:
- People: employees needing access to the network.
- Services: accounts used by services such as IIS or MSSQL, with only the privileges needed to run that specific service.

### Machines
Every computer joining the Active Directory domain gets a machine object. Machines are also security principals, assigned an account like any user, though with somewhat limited rights. Machine accounts are local administrators on their assigned computer, and their passwords are automatically rotated and generally comprised of 120 random characters.

Machine accounts follow a specific naming scheme: the computer's name followed by a dollar sign, for example a machine named DC01 has a machine account called DC01$.

### Security groups
Groups allow access rights to be assigned to entire sets of users rather than individually, improving manageability. Security groups are also security principals and can have privileges over network resources. Groups can contain both users and machines, and can include other groups as well.

Some important default security groups in a domain:

| Security Group | Description |
|---|---|
| Domain Admins | Administrative privileges over the entire domain, including DCs |
| Server Operators | Can administer Domain Controllers, but cannot change administrative group memberships |
| Backup Operators | Can access any file, ignoring permissions, used to perform backups |
| Account Operators | Can create or modify other accounts in the domain |
| Domain Users | Includes all existing user accounts in the domain |
| Domain Computers | Includes all existing computers in the domain |
| Domain Controllers | Includes all existing DCs on the domain |

### Active Directory Users and Computers
This tool, run from the Domain Controller, shows the hierarchy of users, computers and groups in the domain. Objects are organised in Organizational Units (OUs), container objects used to classify users and machines, typically to define sets of users with similar policy requirements (for example, Sales vs IT departments may need different policies). A user can only be a member of a single OU at a time.

Default containers created automatically by Windows include:
- Builtin: default groups available to any Windows host
- Computers: where any machine joining the network is placed by default
- Domain Controllers: default OU containing the DCs
- Users: default users and groups applying domain-wide
- Managed Service Accounts: holds accounts used by services in the domain

### Security Groups vs OUs
Both classify users and computers, but for different purposes:
- OUs are for applying policies to users and computers based on their role, and a user can only belong to one OU at a time.
- Security Groups are for granting permissions over resources (such as a shared folder or network printer), and a user can be a member of many groups at once.

## Managing computers in AD
By default, all machines joining a domain (except DCs) are placed in the "Computers" container. It is good practice to segregate devices by use rather than leaving them all together, since different device types typically need different policies. Devices generally fall into at least three categories:

1. Workstations: devices users log into daily for their work. These should never have a privileged user signed into them.
2. Servers: provide services to users or other servers.
3. Domain Controllers: manage the Active Directory Domain itself, and are considered the most sensitive devices since they contain hashed passwords for all user accounts in the environment.

Creating separate OUs for Workstations and Servers (with Domain Controllers already in their own OU) allows policies to be configured and applied separately for each category.

## Managing users in AD
Managing an AD environment involves keeping OUs and users aligned with the organisation's actual structure, including deleting departments that no longer exist and their associated users, and creating or adjusting users as departments change.

OUs are protected against accidental deletion by default. To delete a protected OU, Advanced Features must be enabled in the View menu, then the accidental deletion protection checkbox disabled in the OU's Properties under the Object tab. Deleting an OU also deletes any users, groups or OUs under it.

### Delegation
Delegation is the process of granting specific users control over certain OUs or AD objects, allowing them to perform advanced tasks without needing a Domain Administrator. A common example is granting IT support staff the privilege to reset passwords for low-privilege users in specific departments.

Delegating control over an OU is done by right-clicking it and selecting "Delegate Control," choosing the user to delegate to, and selecting the specific task (such as resetting passwords) to allow.

A user with delegated password-reset privileges, but without full Active Directory Users and Computers access, can still perform resets using PowerShell commands like Set-ADAccountPassword and Set-ADUser -ChangePasswordAtLogon.

## Group Policies
Users and computers are organised into OUs so that different policies can be deployed to each OU individually, pushing different configurations and security baselines depending on department.

Windows manages these policies through Group Policy Objects (GPOs), collections of settings applied to OUs. GPOs can contain policies aimed at users, computers, or both, configured through the Group Policy Management tool.

A GPO is created under Group Policy Objects, then linked to the OU where its policies should apply. Any GPO applies to its linked OU and all sub-OUs beneath it. For example:
- Default Domain Policy and a custom RDP Policy might be linked to the entire domain.
- Default Domain Controllers Policy might be linked only to the Domain Controllers OU.

A GPO's Scope tab shows where it is linked in AD, and Security Filtering can restrict a GPO to apply only to specific users or computers under an OU (by default it applies to the Authenticated Users group, covering all users and PCs).

The Settings tab shows the actual configurations a GPO applies, which can include Computer Configurations, User Configurations, or both. Examples include password policy, account lockout policy, restricting Control Panel access, and setting automatic screen lock after a period of inactivity.

### GPO distribution
GPOs are distributed to the network via a network share called SYSVOL, stored on the DC, pointing by default to C:\Windows\SYSVOL\sysvol\ on each Domain Controller. After a GPO change, it can take up to 2 hours for computers to sync automatically. The command gpupdate /force can be run on a computer to force immediate synchronisation.

## Authentication methods
In Windows domains, all credentials are stored on the Domain Controllers. Two protocols handle network authentication:
- Kerberos: the default protocol for any recent version of Windows.
- NetNTLM: a legacy protocol kept mainly for compatibility, and considered obsolete, though often still enabled alongside Kerberos.

### Kerberos authentication
Kerberos uses tickets as proof of previous authentication:
1. The user sends their username and an encrypted timestamp to the Key Distribution Center (KDC), typically running on the Domain Controller.
2. The KDC returns a Ticket Granting Ticket (TGT), encrypted using the krbtgt account's password hash (so the user cannot read its contents), along with a Session Key needed for further requests.
3. To connect to a specific service, the user presents their TGT along with a Service Principal Name (SPN) to request a Ticket Granting Service (TGS) ticket, specific to that service.
4. The KDC returns the TGS along with a Service Session Key, with the TGS encrypted using a key derived from the Service Owner's hash.
5. The TGS is sent to the desired service, which decrypts it using its own account's password hash to validate the Service Session Key and establish the connection.

### NetNTLM authentication
NetNTLM uses a challenge-response mechanism:
1. The client sends an authentication request to the server.
2. The server generates a random challenge and sends it to the client.
3. The client combines their NTLM password hash with the challenge to generate a response, sent back to the server.
4. The server forwards the challenge and response to the Domain Controller for verification.
5. The Domain Controller recalculates the expected response and compares it; if it matches, authentication succeeds, and the result is passed back through the server to the client.

Importantly, the user's password or hash itself is never transmitted over the network in either protocol. If a local (non-domain) account is used instead, the server can verify the response itself using the locally stored password hash in its SAM, without contacting the Domain Controller.

## Trees, forests and trusts
As companies grow, a single domain may no longer be sufficient to manage the network efficiently.

### Trees
If a company needs to partition its network while sharing the same namespace (for example, thm.local), domains can be joined into a Tree. For example, thm.local could have subdomains uk.thm.local and us.thm.local, each with their own AD, computers and users, managed independently by their respective IT teams.

The Enterprise Admins group grants administrative privileges over all domains in an enterprise, while each domain still has its own Domain Admins with authority limited to their own domain.

### Forests
When domains use different namespaces entirely, such as after a company merger, the union of several trees with different namespaces into one network is called a forest.

### Trust relationships
To allow access to resources across domains in trees and forests, trust relationships are established between domains.

A one-way trust relationship means that if Domain AAA trusts Domain BBB, users from BBB can be authorised to access resources on AAA. Note the direction of the trust is the opposite of the direction of access.

A two-way trust allows both domains to mutually authorise users from the other, and is formed automatically by default when domains join a tree or forest.

Having a trust relationship does not automatically grant access to all resources on another domain; it simply creates the possibility to authorise specific users across domains, with actual permissions configured separately.

## Key points
- A Windows domain centralises identity and policy management through Active Directory, run on a Domain Controller.
- Users, machines, and security groups are all "security principals" that can be authenticated and assigned privileges.
- OUs organise objects for applying policies (one OU per user at a time); Security Groups grant resource permissions (a user can belong to many groups).
- Separating devices into Workstations, Servers, and Domain Controllers (each in their own OU) allows targeted policy application.
- Delegation lets specific users perform limited administrative tasks (like password resets) without full Domain Admin rights.
- Group Policy Objects (GPOs) apply configurations to users and/or computers, linked to specific OUs, and distributed via the SYSVOL share.
- Kerberos is the default, more secure authentication protocol in modern Windows domains; NetNTLM is a legacy fallback, and neither transmits the password itself over the network.
- Trees join domains sharing a namespace; forests join domains with different namespaces; trust relationships allow cross-domain resource access.

## Full forms
- AD: Active Directory
- AD DS: Active Directory Domain Service
- DC: Domain Controller
- OU: Organizational Unit
- GPO: Group Policy Object
- KDC: Key Distribution Center
- TGT: Ticket Granting Ticket
- TGS: Ticket Granting Service
- SPN: Service Principal Name
- NTLM: NT LAN Manager
- SAM: Security Account Manager
- RDP: Remote Desktop Protocol
