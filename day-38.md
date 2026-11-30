# Day 38 - 2026-11-30

## How Websites Work (TryHackMe)
Room completed: 100% (all 5 tasks)

## The idea
To find weaknesses in a website, I first need to know how websites are built. When I visit a site, my browser sends a **request** to a web server (a dedicated computer somewhere else), and the server sends back a **response** that the browser turns into the page I see.

## What I learned

### How websites work
A website has two main parts:
| Part | Also called | What it is |
|------|-------------|------------|
| **Front end** | Client side | What my browser receives and renders (what I see and click) |
| **Back end** | Server side | The server that processes my request and builds the response |
- Many other steps happen in between, such as DNS and the TCP connection, but the core idea is request, then response.

### The three building blocks
- **HTML:** builds the page and defines its structure.
- **CSS:** styles the page (colours, layout, fonts).
- **JavaScript:** makes the page interactive and dynamic.
- Simple comparison: HTML is the skeleton, CSS is the clothes, JavaScript is the movement.

### HTML
- **HTML** (HyperText Markup Language) is built from **elements**, also called **tags**, that tell the browser how to show content.
- Basic page structure:
  | Element | Purpose |
  |---------|---------|
  | `<!DOCTYPE html>` | Says the page is an HTML5 document |
  | `<html>` | The root element that holds everything |
  | `<head>` | Information about the page, such as the title |
  | `<body>` | The content that is shown in the browser |
  | `<h1>` | A large heading |
  | `<p>` | A paragraph |
  | `<img>` | An image |
  | `<button>` | A button |
- **Attributes** add extra information to a tag. Examples: `class` (used for styling, can be shared by many elements), `id` (must be unique to one element), and `src` (where an image is located).
- I can see a page's HTML by right-clicking and choosing **View Page Source**.
- **Practical:** I edited HTML in a box to fix a broken image and add another image, and saw the page change right away.

### JavaScript on a page
- JavaScript lets a page change in real time without reloading, for example changing text when a button is clicked.
- It is added in `<script>` tags, or loaded from a separate file with the `src` attribute.
- JavaScript can find an element by its `id` and change its content.
- **Events** such as `onclick` run JavaScript when something happens (a click, for example).
- **Practical:** I added JavaScript to change an element's text and a button that does it when clicked.

### Sensitive data exposure
- This happens when a site does not properly protect or remove sensitive information that is visible to the user, usually in the **front-end source code** (HTML or JavaScript).
- Developers can forget to remove: **login credentials**, **hidden links** to private areas, **comments with temporary passwords**, or other secrets.
- Anything sent to my browser can be read by me, so the browser is never a safe place for secrets.
- Attackers use what they find to go deeper into the application. So a first step when reviewing a web application is to **read the page source** for exposed credentials or hidden links.
- **Practical:** I viewed the source of a lab site and found a secret that should not have been there.

### HTML injection
- **HTML injection** happens when a website displays **unfiltered user input** on the page. A user can then enter HTML, and the browser treats it as part of the page.
- Example: a "what's your name" form that puts the typed text straight into the page. If the text contains a tag, the browser uses it, so the attacker controls how the page looks.
- This is a **client-side** problem. It can be used to add fake content or misleading links to a trusted page.
- **Never trust user input.** The fix is **input sanitisation**: remove or neutralise unwanted characters and tags before using the input (and encode output).
- **Practical:** in a lab I used it to show a link of my choice on a page.

## Added by me (not in the room)
- **Cross-site scripting (XSS)** is the more serious relative of HTML injection. Instead of only HTML, the attacker gets **JavaScript** to run in other users' browsers, which can steal session cookies or act as the user. The HttpOnly cookie flag and a content security policy help reduce the damage.
- **Output encoding:** converting special characters (like `<` and `>`) to harmless text when showing user input is the standard defence, together with validating input on the **server**.
- **Client-side checks are not security.** A user can change anything in their own browser, so the server must check everything again.
- **Browser developer tools (F12)** show the HTML, the JavaScript, and the network requests, so they are a core tool for web analysis.
- **Secrets belong on the server,** never in front-end code or comments, and never in a public repository like GitHub.

## Connection to what I already know
- **HTTP requests and responses, and status codes:** the request and response here are exactly those.
- **DNS:** the browser first finds the server's IP address.
- **Client-server model:** front end is the client side, and back end is the server side.
- **JavaScript basics:** variables, conditions and events are the same ideas used on the page.
- **Cookies and HttpOnly:** JavaScript can read cookies unless HttpOnly is set.
- **SQL and databases:** the back end often talks to a database, and the room mentions database injection as the next kind of weakness.
- **CIA Triad:** sensitive data exposure hits confidentiality, and injection can hit integrity.
- **OSINT:** page source, comments and hidden links are public information that anyone can collect.

## Why this matters for security
- **Anything in front-end code is public.** Developers who leave comments, keys or links in it give attackers a free start.
- **Reviewing the page source** is one of the first steps when assessing a web application, and it is allowed on pages I am authorised to test.
- **Injection** problems come from trusting user input. Sanitising input and encoding output are basic defences, and they are the same idea behind SQL injection and XSS.
- **For a SOC analyst:** web server logs show strange input in requests (tags, quotes, long strings), and recognising it helps identify attacks.
- **For a developer or reviewer:** a quick checklist is: no secrets in source, validate on the server, encode output, and use HTTPS.
- I only test websites that I own, lab sites, or sites I am authorised to test. Trying injections on real sites without permission is illegal.

## Full forms
- **HTML:** HyperText Markup Language
- **CSS:** Cascading Style Sheets
- **JS:** JavaScript
- **HTTP / HTTPS:** HyperText Transfer Protocol / Secure
- **DOM:** Document Object Model (the page structure that JavaScript works with)
- **XSS:** Cross-Site Scripting
- **SQL:** Structured Query Language
- **URL:** Uniform Resource Locator
- **DNS:** Domain Name System
- **CIA:** Confidentiality, Integrity, Availability

## Time and completion
- Time spent: 30 minutes
- Room completed: 100%
