# Day 48 - 2026-12-30

## Networking Essentials (TryHackMe)
Room completed: 100%
Time spent: 1 hour

This room is the second in a series of four on computer networking, following Networking Concepts. It explores how devices automatically configure their network settings, discover routes to a destination, and share a single public IP address among many devices.

## DHCP: automatic network configuration
To access a network, a device needs at minimum: an IP address with subnet mask, a router (gateway), and a DNS server. Manually configuring these works well for servers, which don't change networks, but is impractical for mobile devices that connect to many different networks.

Dynamic Host Configuration Protocol (DHCP) automates this process. DHCP is an application-level protocol relying on UDP, with the server listening on UDP port 67 and the client sending from UDP port 68.

DHCP follows four steps, known as DORA:
1. DHCP Discover: the client broadcasts a DHCPDISCOVER message seeking a local DHCP server.
2. DHCP Offer: the server responds with a DHCPOFFER message containing an available IP address.
3. DHCP Request: the client responds with a DHCPREQUEST message accepting the offered IP.
4. DHCP Acknowledge: the server responds with a DHCPACK message confirming the IP is now assigned.

During this exchange, the client starts with no IP configuration, only a MAC address. In the Discover and Request packets, the client sends from IP address 0.0.0.0 to the broadcast address 255.255.255.255, since it has no address of its own yet. At the link layer, these packets are sent to the broadcast MAC address ff:ff:ff:ff:ff:ff.

By the end of the process, the device has received: a leased IP address, the gateway for routing outside the local network, and a DNS server for resolving domain names.

## ARP: bridging layer 3 to layer 2 addressing
When two hosts communicate on the same Ethernet or WiFi network, an IP packet must be encapsulated within a data link layer frame. Although a host knows the target's IP address, it needs the target's MAC address to build the proper data link header.

Devices don't need to know each other's MAC addresses constantly, only while actively communicating. A DHCP exchange tells a device the IP addresses of its gateway and DNS server, but not their MAC addresses, since the DHCP exchange only carries the client's own MAC address.

Address Resolution Protocol (ARP) resolves this: it finds the MAC address of another device on the same Ethernet network given its IP address.

The process:
1. ARP Request: a host broadcasts a request asking "who has this IP address?", sent to the broadcast MAC address ff:ff:ff:ff:ff:ff.
2. ARP Reply: the host with that IP address responds with its own MAC address, sent directly to the requester.

An ARP Request or Reply is encapsulated directly within an Ethernet frame, not within a UDP or IP packet. ARP is sometimes considered layer 2 (since it deals with MAC addresses) and sometimes layer 3 (since it supports IP operations); what matters is that it translates layer 3 (IP) addressing into layer 2 (MAC) addressing.

## ICMP: troubleshooting networks
Internet Control Message Protocol (ICMP) is used for network diagnostics and error reporting. Two key commands rely on it:

### Ping
ping tests connectivity to a target and measures round-trip time (RTT). It sends an ICMP Echo Request (ICMP Type 8), and the receiving system responds with an ICMP Echo Reply (ICMP Type 0).

A lack of reply could mean the target is offline, or that a firewall along the path is blocking the necessary packets.

Ping output reports packet loss and the minimum, average, maximum, and standard deviation of the round-trip time. Default payload sizes vary by operating system and tool (for example, 56 bytes of data by default on Linux, resulting in 64 bytes of ICMP and 84 bytes total with the IP header; 32 bytes by default on Windows), so the exact size should always be checked in the specific capture being examined rather than assumed.

### Traceroute
traceroute (Linux/UNIX) or tracert (Windows) discovers the route packets take to a target, revealing each router along the way.

This works using the Time-to-Live (TTL) field in the IP header, which limits how many routers (hops) a packet can pass through before being dropped. Each router decrements the TTL by one before forwarding a packet; when TTL reaches zero, the router drops the packet and sends back an ICMP Time Exceeded message (ICMP Type 11).

traceroute exploits this by sending its first probe with TTL set to 1, causing the first router to drop it and reveal itself via the Time Exceeded message. It then sends a probe with TTL 2, revealing the second router, and so on, incrementing TTL until the packet reaches the target. Each responding router becomes one line of traceroute output.

Some routers may not respond at all (dropping packets silently), some reveal private IP addresses (such as ISP routers), and some reveal public IP addresses that can be looked up for domain name and geographic information. ICMP Time Exceeded messages can also be blocked, meaning they never reach the originating host. The traversed route can also change between runs of the command.

## Routing
With potentially millions of routers and billions of devices on the Internet, a routing algorithm is needed to determine how to deliver packets from one network to another, since more than one possible path usually exists between any two points.

Common routing protocols:
- OSPF (Open Shortest Path First): routers exchange information about network topology and connected links, building a complete map of the network to calculate the most efficient paths.
- EIGRP (Enhanced Interior Gateway Routing Protocol): a Cisco proprietary protocol combining aspects of different routing algorithms, where routers share reachability information along with associated costs (such as bandwidth or delay) to choose efficient paths.
- BGP (Border Gateway Protocol): the primary routing protocol of the Internet itself, allowing different networks (such as those of various ISPs) to exchange routing information and establish paths across multiple networks.
- RIP (Routing Information Protocol): a simple protocol often used in small networks, where routers share reachable networks and hop counts, building routing tables that favor the fewest hops to each destination.

## NAT: Network Address Translation
IPv4 supports a maximum of about four billion addresses, which was clearly insufficient as internet-connected devices multiplied. Network Address Translation (NAT) is one solution: it allows one public IP address to provide internet access to many devices using private IP addresses.

NAT-supporting routers maintain a translation table mapping internal IP addresses and port numbers to an external IP address and port number, tracking ongoing connections. Internally, devices typically use private IP address ranges, while externally the router presents a single public IP address.

For example, a laptop might initiate a connection from its private IP address and a source TCP port, but the destination server sees the connection coming from the router's public IP address and a different, translated port number. This translation happens seamlessly from the perspective of both the internal device and the external server.

A more precise terminology note: what's commonly called NAT in home routers, where many private devices share one public address differentiated by port numbers, is technically Port Address Translation (PAT) or NAT overload. Plain one-to-one NAT simply swaps one private address for one public address without touching ports. Most home routers actually do the port-based version, though people commonly just call it NAT.

A practical limit follows from this: since a TCP or UDP port number is a 16-bit value, a single public IP address offers at most 65,535 usable ports, meaning roughly 65 thousand simultaneous connections can be tracked through one public IP address, regardless of the router's processing speed.

## Key points
- DHCP (via the four-step DORA process) automates assigning an IP address, gateway, and DNS server to a device joining a network, without any manual configuration.
- ARP resolves an IP address to its corresponding MAC address on the same local network, bridging layer 3 addressing to layer 2.
- ICMP underlies two essential troubleshooting tools: ping (tests reachability and measures round-trip time) and traceroute (reveals the path of routers to a destination by exploiting the TTL field).
- Routing protocols such as OSPF, EIGRP, BGP, and RIP allow routers across the Internet to determine the most efficient paths for delivering packets between networks.
- NAT (technically often PAT) allows many devices with private IP addresses to share a single public IP address, conserving the limited IPv4 address space, though it is limited to roughly 65,000 simultaneous connections per public IP due to the 16-bit port number space.

## Full forms
- DHCP: Dynamic Host Configuration Protocol
- DORA: Discover, Offer, Request, Acknowledge
- ARP: Address Resolution Protocol
- ICMP: Internet Control Message Protocol
- TTL: Time-to-Live
- RTT: Round-Trip Time
- NAT: Network Address Translation
- PAT: Port Address Translation
- OSPF: Open Shortest Path First
- EIGRP: Enhanced Interior Gateway Routing Protocol
- BGP: Border Gateway Protocol
- RIP: Routing Information Protocol
- ISP: Internet Service Provider
