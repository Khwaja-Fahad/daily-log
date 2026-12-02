# Day 40 - 2026-12-02

## Become a Hacker (TryHackMe)
Room completed: 100%
Time spent: 30 minutes

## What is offensive security?
Offensive security focuses on proactively testing systems by trying to break into them, with the goal of finding weaknesses before real attackers can exploit them. It starts with questions: What is exposed? What can be accessed? What assumptions does the system make? A hacker applies these questions methodically, observing how systems respond to unexpected input.

In this context, hacking refers to penetration testing, an ethical, legal and structured method for finding weaknesses so they can be fixed. A hacker is someone who uses these skills positively to improve system security.

## Core offensive security terms
- **Red teaming:** a structured, authorised attack methodology that simulates a real adversary to test the effectiveness of defences and find vulnerabilities within a defined scope.
- **Penetration test:** a structured security assessment where an authorised tester tries to identify and exploit vulnerabilities within a defined scope to understand real-world risk.
- **Vulnerability:** a weakness or flaw in a system, application or configuration that an attacker could abuse.
- **Exploit:** a technique or method used to take advantage of a vulnerability to achieve a specific outcome, such as accessing restricted functionality or data.
- **Scope:** the boundaries of what is allowed to be tested during an engagement. It defines which systems, applications and actions are permitted, and what is off-limits.
- **Enumeration:** collecting details about a system, users and services to find weak points.
- **Credentials:** login details such as usernames and passwords that unlock access.
- **Authentication:** the step that checks if someone or something is really who they claim to be when logging in.
- **Dictionary attack:** trying a predefined wordlist to guess a password or username.

All of this work rests on one critical rule: permission. Ethical hacking, also known as penetration testing, is the practice of testing systems in a controlled and legal manner, within a defined scope. Organisations hire penetration testers or red teams to simulate attacks against their own systems, not to cause damage, but to test the strength of their security controls, uncover gaps, and improve their overall security posture.

## Finding weaknesses
The scenario: a business owner is about to launch a website and wants reassurance that no sensitive or unintended pages are publicly accessible. The task is to assess the web application and identify exposed areas that could pose a risk.

### Manual testing
I tested several common page names by adding them to the end of the website's URL, for example `sitemap`, `mail`, `register`, `login` and `admin`. A page that does not exist returns an **Error 404** response. One of the pages I tried turned out to exist and was not meant to be public.

### Automated testing
Testing pages manually is fine for a short list, but a real assessment may need to test hundreds or thousands of names. **Gobuster** is a command-line tool that automates this discovery process.

```
gobuster dir --url http://www.onlineshop.thm/ -w /usr/share/wordlists/dirbuster/directory-list.txt
```

- `gobuster`: the tool used to discover web content
- `dir`: directory and file enumeration mode, which tries to discover hidden directories and files on a web server
- `--url`: the target website to scan
- `-w`: the wordlist Gobuster uses to guess directory and file names

The scan confirmed the hidden page and showed its HTTP status code.

## Exploiting weaknesses
A single weakness may not be serious on its own, but combined with other weaknesses it can lead to serious consequences, like a line of dominoes where one falling can trigger a chain reaction. A hidden login page found earlier is one such weakness: harmless by itself, but far more serious when combined with weak passwords.

### Thinking like a hacker
- Ask questions: don't assume a feature works as intended, ask "what if it doesn't?"
- Test the unexpected: try actions and inputs the developers didn't consider.
- Chain small weaknesses: a tiny flaw may be harmless alone, but could combine with others for a bigger impact.
- Think like an adversary: how would a malicious actor approach this target?

### Why credentials are a valuable target
Gaining valid credentials can unlock private areas of an application. Once inside, an attacker could reach:
- **Sensitive functionality:** features that modify data, view restricted content, or trigger processes meant only for authorised users.
- **User data:** personal or private information such as names, emails or account details, which can be stolen, abused or sold.
- **Administrative features:** high-privilege functionality that lets an attacker manage users, change settings, or gain full control of the application.
- **Further attack opportunities:** authenticated access can expose other vulnerabilities, letting an attacker expand their access or move deeper into the application.

### Manual password testing
Using the common username **admin**, I tried a short list of common passwords (such as `abc123`, `123456`, `password`, `qwerty`, `654321`) against the login page until one worked.

### Automated password testing
Real-world penetration testers often test hundreds or thousands of passwords, which is impractical by hand. **Hydra** is a password-testing tool that automates login attempts against a target using a wordlist, known as a dictionary attack.

```
hydra -l admin -P passlist.txt www.onlineshop.thm http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect" -V
```

- `hydra`: the tool used to perform the dictionary attack
- `-l admin`: the username to try
- `-P passlist.txt`: the password list to try
- `www.onlineshop.thm`: the target website
- `http-post-form`: indicates this is an HTTP POST request form
- the quoted part: specifies how the login request is sent and how Hydra tells whether an attempt failed
- `-V`: verbose output, showing each username and password attempted

Hydra tried each password in the wordlist until it found the valid one, much faster than testing manually.

## Key points
- Offensive security and ethical hacking only happen with explicit permission, within a defined scope.
- A hidden page that is not linked anywhere can still be reached if its address is known or guessed, so hiding a page is not the same as securing it.
- Weak passwords combined with exposed login pages are a common and serious chain of weaknesses.
- Automated tools like Gobuster and Hydra do at scale what could otherwise only be tested by hand.
- The purpose of this work is always to find and report weaknesses so they can be fixed, not to cause damage.

## Full forms
- **CLI:** Command-Line Interface
- **HTTP:** HyperText Transfer Protocol
