# Day 37 - 2026-11-29

## Extending Your Network (TryHackMe)
Room completed: 100% (all 6 tasks)

## The idea
A private network is normally reachable only from inside. This room covers how networks are extended to the internet (port forwarding), how traffic is controlled (firewalls), how remote networks are joined securely (VPNs), and what the main devices inside a network do (routers and switches).

## What I learned

### Port forwarding
- Without port forwarding, a service such as a web server is only reachable by devices on the same network (an **intranet**).
- **Port forwarding** opens a specific port on the network's **public IP address** and passes the traffic to a chosen device inside, so people on the internet can reach that service.
- It is configured on the **router**.
- Port forwarding vs firewall: forwarding **opens** a path for a specific port, and the firewall **decides** whether traffic may use it.

### Firewalls
- A **firewall** decides what traffic may enter or leave a network, like border security.
- Rules are based on:
  - Where the traffic comes from
  - Where it is going
  - Which port it is for
  - Which protocol it uses (TCP, UDP or both)
- Firewalls inspect packets to answer these questions. They come as dedicated hardware, as part of a home router, or as software.
- **Stateless firewall:** checks each packet on its own against a fixed list of rules.
  - Uses few resources and copes well with huge floods of traffic
  - "Dumb": only as good as its rules, and a packet that matches no rule is not handled well
- **Stateful firewall:** tracks the whole connection, not just single packets.
  - Smarter, because it knows whether a packet belongs to a real, established connection
  - Uses more resources
- **Practical:** I set up a firewall rule to block the malicious (red) packets, while keeping the legitimate (green) ones, from reaching a web server.

### VPNs (Virtual Private Networks)
- A **VPN** creates a secure, private path (a **tunnel**) across the internet between devices or networks. The devices inside it behave like one private network.
- **Benefits:**
  | Benefit | Meaning |
  |---------|---------|
  | Connect locations | Offices in different places share servers and resources |
  | Privacy | Data is encrypted, so it cannot be sniffed, which helps on public Wi-Fi |
  | Anonymity | Hides traffic from the ISP, but only as much as the VPN provider respects privacy (a provider that logs everything gives little anonymity) |
- The lab platform itself uses a VPN, so lab machines are not exposed to the open internet and I do not appear to be attacking real systems.
- **VPN technologies:**
  | Technology | Notes |
  |------------|-------|
  | **PPP** (Point-to-Point Protocol) | Provides authentication and encryption of data, but cannot leave a network on its own |
  | **PPTP** (Point-to-Point Tunneling Protocol) | Lets PPP traffic travel out of a network. Easy to set up and widely supported, but weakly encrypted |
  | **IPSec** (Internet Protocol Security) | Encrypts data using the existing IP framework. Harder to set up, but strong and widely supported |

### Routers and switches
- **Router:**
  - Connects networks and passes data between them using **routing** (choosing a path)
  - Works at Layer 3 and uses IP addresses
  - Path choice depends on shortest, most reliable and fastest medium (copper vs fibre)
  - Often has an interface for settings such as port forwarding and firewall rules
- **Switch:**
  - Connects many devices on a local network with Ethernet cables
  - **Layer 2 switch:** forwards frames to the correct device using **MAC addresses**
  - **Layer 3 switch:** does that and can also route packets using IP addresses, so it takes over some router jobs
  - A switch is not a router. They are separate devices with separate jobs.
- **VLAN** (Virtual Local Area Network): splits one physical switch into separate virtual networks. Example: two departments both reach the internet but cannot talk to each other. This separation improves security.
- **Practical:** in a network simulator I sent a TCP packet between computers and read the log to see each step, including the handshake.

## Added by me (not in the room)
- **NAT (Network Address Translation):** a router lets many private devices share one public IP address by translating addresses. Port forwarding is a NAT rule that sends a chosen port to one inside device.
- **Private vs public IP:** private addresses (such as 192.168.x.x) work only inside a network, and the public address is what the internet sees.
- **Default deny:** a good firewall blocks everything and allows only what is needed.
- **Modern VPNs:** IPsec (often with IKEv2), OpenVPN and WireGuard. **PPTP is considered outdated and insecure today**, so I should not use it.
- **Remote access:** companies use a VPN (often with multi-factor authentication) so staff can reach internal systems safely from outside.

## Connection to what I already know
- **OSI model:** firewalls work with addresses, ports and protocols, which sit at the network and transport layers. Routers work at the network layer, and layer 2 switches at the data link layer.
- **IP, MAC, ARP and DHCP:** switches use MAC addresses and routers use IP addresses.
- **TCP handshake and ports:** firewall rules use ports and protocols. A stateful firewall understands the handshake.
- **Client-server and open ports:** forwarding a port exposes a server to the internet.
- **Public Wi-Fi, HTTPS and encryption:** a VPN adds another layer of protection.
- **Cloud and virtualisation:** cloud networks use the same ideas (firewall rules, private networks, VPNs).
- **Subnetting and segmentation:** VLANs separate networks to limit damage.

## Why this matters for security
- **Port forwarding exposes services.** Every forwarded port is a possible way in, so only forward what is needed and keep the service patched.
- **Firewall rules are a security control.** Rules that are too open, old rules nobody removed and "allow all" entries are common weaknesses. Reviewing them is part of security work.
- **Stateless vs stateful** matters when choosing how to handle floods of traffic (denial of service) and how to detect odd connections.
- **VPNs protect data in transit,** but they only secure the tunnel. A compromised device or stolen VPN login still gives an attacker access, so strong authentication and monitoring matter.
- **Weak VPN protocols** (like PPTP) are a finding in a security review.
- **Segmentation with VLANs** limits how far an attacker can move after compromising one device.
- **Logs:** firewalls and VPN gateways produce logs that a SOC analyst reads (blocked connections, repeated failed VPN logins, traffic from unusual countries).
- I only change network settings or test devices that I own or am authorised to manage.

## Full forms
- **NAT:** Network Address Translation
- **VPN:** Virtual Private Network
- **VLAN:** Virtual Local Area Network
- **LAN / WAN:** Local / Wide Area Network
- **PPP:** Point-to-Point Protocol
- **PPTP:** Point-to-Point Tunneling Protocol
- **IPSec:** Internet Protocol Security
- **ISP:** Internet Service Provider
- **DoS / DDoS:** Denial of Service / Distributed Denial of Service
- **TCP / UDP:** Transmission Control Protocol / User Datagram Protocol
- **MAC / IP:** Media Access Control / Internet Protocol
- **MFA:** Multi-Factor Authentication
- **ACL:** Access Control List

## Practice (from memory, out loud)
1. Explain port forwarding in one sentence, and say where it is configured.
2. Explain the difference between a stateless and a stateful firewall.
3. List what a firewall rule can be based on.
4. Explain what a VPN does and name three technologies.
5. Say the difference between a router, a layer 2 switch and a layer 3 switch.
6. Explain what a VLAN is and why it improves security.
7. Say why a firewall and port forwarding are not the same thing.

## Time and completion
- Time spent: 30 minutes
- Room completed: 100%
