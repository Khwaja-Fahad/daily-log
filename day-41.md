# Day 41 - 2026-12-05

## Become a Defender (TryHackMe)
Room completed: 100%
Time spent: 30 minutes

This room completes the Pre Security learning path.

## What is defensive security?
Defensive security focuses on understanding what needs to be protected and putting security measures in place to prevent, detect and reduce the impact of potential attacks. Defenders work to gain visibility into systems, identify weak points, and ensure systems remain available and protected, aligning with confidentiality, integrity and availability (the CIA triad).

Defenders, often called the Blue Team, need to understand how attackers think, what they target, and how attacks typically unfold. By identifying critical infrastructure, understanding attackers' goals, and applying defenses, defenders help protect their clients' systems.

## Understanding your environment
Before anything can be protected, a defender needs clear visibility into what exists and how it fits together. A useful way to think about this is to imagine a client's infrastructure as a city, where defenders act like city guards who need to know the layout, watch for trouble, and know how to respond.

| Defensive question | City analogy | Security equivalent |
|---|---|---|
| What are you protecting? | Homes, buildings, people | Client servers, data, workstations, users |
| Can you see what you are protecting? | Cameras, reports, patrols | Logs, network traffic, alerts |
| What classifies suspicious behavior? | Locked door attempts, circling cars | Repeated logins, unusual IP addresses |
| How do you stop a threat? | Police, blocked roads, curfews | Firewall rules, IP address blocking |

### Foundational security concepts
- **Prevention:** security controls that stop attacks before they happen, such as firewalls, antivirus software and regular patching.
- **Detection:** monitoring systems and networks to identify suspicious or malicious activity through logs, alerts and security tools.
- **Mitigation:** taking action during an incident to limit damage, such as blocking traffic, isolating affected systems, or disabling compromised accounts.
- **Analysis:** investigating what happened, how it happened, and which systems were affected, by reviewing logs and other evidence.
- **Response and improvement:** recovering from the incident and improving defenses to reduce the risk of similar attacks in the future.

### Scope
Defenders are not responsible for protecting everything on the internet. They focus on what belongs to their organisation or client: the devices people use, the servers that host applications and data, and the networks that connect systems together. Before any defenses can be applied, defenders must understand what systems exist, what they are used for, and how they fit into the environment.

| System or infrastructure component | Purpose | City analogy |
|---|---|---|
| Employee devices | Where users work and access company resources | Homes |
| Web server | Hosts websites or applications accessed by users | Shop / public buildings |
| Mail server | Sends and receives email for the organisation | Post office |
| Firewall | Controls what traffic is allowed in or out | City gate |
| Internet | External networks not controlled by the organisation | Anything outside the city |

Practical: I explored a static site representing a client's city-like infrastructure and mapped each part to its real-world equivalent.

## Defending your environment
### The defender mindset
A defender's success relies on more than knowing the environment; it also requires understanding the attackers. Systems should be seen as an interconnected chain rather than separate parts, because attackers rarely target a single system. They compromise one asset and pivot to the next, building toward their goal. For example, a malicious email attachment might affect an employee's workstation, from which an attacker steals credentials, accesses a mail server, and eventually reaches sensitive data on a database server. Each step is an opportunity for a defender to apply security measures.

### Key defender principles
- **Threat anticipation:** review the systems to protect and ask "what if?", imagining realistic paths an attacker may take.
- **Attack awareness:** attacks typically follow recognisable stages, so studying common attack chains and frameworks is useful.
- **Risk prioritisation:** not every part of a system carries equal risk, so defenders identify high-value systems and targets.
- **Continuous adaptation:** defense is not a one-time setup, because threats and attackers evolve and new vulnerabilities emerge.

### Matching protections to systems
| System or infrastructure component | What could go wrong | Defenses used |
|---|---|---|
| Employee devices | Someone clicks a bad link or downloads unsafe software | Antivirus, regular software updates |
| Web server | Attackers try to break into the website | Only allow safe traffic, use secure communication |
| Mail server | Malicious or deceptive emails | Spam filters, scanning attachments |
| Firewall | Strangers from the internet try to break in | Firewall rules that control access, blocking known troublemakers |
| The outside internet | External threats come from here | Restrict inbound traffic, monitor for suspicious activity |

No single tool stops every attack, but a layered set of defenses makes it much harder for attackers to succeed.

Practical: I applied security controls to protect different parts of the city-like infrastructure from potential threats.

## Key points
- Defense starts with visibility: knowing what systems exist before trying to protect them.
- The core defensive concepts are prevention, detection, mitigation, analysis, and response and improvement.
- Defenders protect only what belongs to their organisation or client, not the whole internet.
- Attackers chain weaknesses across systems, so defenders should think of their environment as connected, not isolated parts.
- Layered defenses (prevention, detection, response together) are stronger than relying on any single control.
- Career paths in defensive security include SOC, Threat Intelligence, and Digital Forensics & Incident Response (DFIR).

## Full forms
- **CIA:** Confidentiality, Integrity, Availability
- **SOC:** Security Operations Center
- **DFIR:** Digital Forensics & Incident Response

## Milestone
Completed the Pre Security learning path on TryHackMe. Next: Cyber Security 101.
