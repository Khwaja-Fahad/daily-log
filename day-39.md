# Day 39 - 2026-12-01

## Putting It All Together (TryHackMe)
Room completed: 100%
Time spent: 15 minutes

## Putting it all together
When I request a website, a lot happens behind the scenes:
- My computer needs the IP address of the server it has to talk to, so it uses DNS.
- It then talks to the web server using the HTTP protocol, a special set of commands.
- The web server returns HTML, JavaScript, CSS, images and other files, which my browser uses to format and display the website.

A few other components help the web run more efficiently and provide extra features.

## Load balancers
When a website's traffic gets large, or an application needs high availability, one web server may no longer be enough. Load balancers give two main features:
- They let high-traffic websites handle the load.
- They provide a failover if a server stops responding.

How it works:
- The load balancer receives my request first, then forwards it to one of several servers behind it.
- It uses algorithms to decide which server should handle the request. **Round-robin** sends requests to each server in turn. **Weighted** sends the request to the least busy server.
- It performs periodic **health checks** on each server. If a server does not respond properly, the load balancer stops sending traffic to it until it responds properly again.

## CDN (Content Delivery Network)
A CDN cuts down the traffic to a busy website.
- It hosts static files such as JavaScript, CSS, images and videos on thousands of servers all over the world.
- When a user requests one of these files, the CDN finds the nearest server physically and sends the request there, instead of to a server on the other side of the world.

## Databases
Websites often need to store information about their users. Web servers communicate with databases to store and recall data.
- A database can be as simple as a plain text file, or a complex cluster of several servers that provides speed and resilience.
- Common databases: MySQL, MSSQL, MongoDB and Postgres. Each has its own features.

## WAF (Web Application Firewall)
A WAF sits between the web request and the web server. Its main purpose is to protect the web server from hacking and denial of service attacks.
- It analyses web requests for common attack techniques.
- It checks whether the request comes from a real browser and not a bot.
- It uses **rate limiting**, which allows only a certain number of requests per second from one IP address.
- If a request looks like a possible attack, it is dropped and never reaches the web server.

## How web servers work
A web server is software that listens for incoming connections and uses the HTTP protocol to deliver web content to its clients.
- Common web server software: Apache, Nginx, IIS and NodeJS.
- A web server delivers files from its **root directory**, which is set in the software settings.
  - Nginx and Apache default to `/var/www/html` on Linux.
  - IIS uses `C:\inetpub\wwwroot` on Windows.
  - Example: a request for `http://www.example.com/picture.jpg` makes the server send the file `/var/www/html/picture.jpg` from its local hard drive.

### Virtual hosts
- Web servers can host several websites with different domain names by using virtual hosts, which are text-based configuration files.
- The web server checks the hostname in the HTTP headers and matches it against its virtual hosts. If it finds a match, it provides the correct website. If not, it provides the default website.
- Each virtual host can have its root directory in a different location, for example `one.com` mapped to `/var/www/website_one` and `two.com` mapped to `/var/www/website_two`.
- There is no limit to the number of websites a web server can host.

### Static vs dynamic content
- **Static content** never changes. Examples are pictures, JavaScript, CSS and HTML that never changes. These files are served directly with no changes.
- **Dynamic content** can change with different requests. Examples are a blog homepage that shows the latest entries, or a search page that shows different results for different words.
- Dynamic changes are made in the **back end** using programming and scripting languages. The back end works behind the scenes, so I cannot see it in the HTML source. The HTML is the result of the back-end processing. Everything I see in the browser is the **front end**.

### Scripting and back-end languages
- Back-end languages make a website interactive. Examples: PHP, Python, Ruby, NodeJS and Perl.
- They can interact with databases, call external services and process data from the user.
- Example: a request for `http://example.com/index.php?name=adam` to a PHP page that says "Hello" followed by the name value returns the HTML `Hello adam`. The client never sees the PHP code, because it stays on the back end.
- This interactivity opens up more security issues for web applications that are not built securely.

## Full forms
- **DNS:** Domain Name System
- **HTTP:** HyperText Transfer Protocol
- **HTML:** HyperText Markup Language
- **CSS:** Cascading Style Sheets
- **CDN:** Content Delivery Network
- **WAF:** Web Application Firewall
- **IIS:** Internet Information Services
- **PHP:** PHP: Hypertext Preprocessor
