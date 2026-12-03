# Level 4 — Linux Networking and Servers

## Module 18: Networking Fundamentals

> Understand how devices communicate, how packets travel across networks, and how Linux manages network connectivity.

**Level:** Beginner to intermediate | **Prerequisites:** Basic Linux CLI | **Environment:** Linux workstation or virtual machine

---

## Table of Contents

1. [Learning objectives](#learning-objectives)
2. [OSI and TCP/IP models](#1-osi-and-tcpip-models)
3. [IPv4 and IPv6](#2-ipv4-and-ipv6)
4. [MAC addresses](#3-mac-addresses)
5. [Subnetting and CIDR](#4-subnetting-and-cidr)
6. [TCP and UDP](#5-tcp-and-udp)
7. [Ports and protocols](#6-ports-and-protocols)
8. [DNS and DHCP](#7-dns-and-dhcp)
9. [Default gateway](#8-default-gateway)
10. [Routing and NAT](#9-routing-and-nat)
11. [Network interfaces](#10-network-interfaces)
12. [End-to-end packet journey](#end-to-end-packet-journey)
13. [Linux practical lab](#linux-practical-lab)
14. [Troubleshooting](#troubleshooting)
15. [Command cheat sheet](#command-cheat-sheet)
16. [Interview and revision questions](#interview-and-revision-questions)
17. [Module summary](#module-summary)
18. [References](#references)

## Learning objectives

By the end of this module, you should be able to:

- Explain network layers and encapsulation.
- Distinguish IP addresses, MAC addresses and transport ports.
- Calculate IPv4 network ranges using CIDR notation.
- Compare TCP and UDP and identify common application protocols.
- Explain DNS, DHCP, gateways, routing and NAT.
- Inspect Linux interfaces, addresses, routes and sockets.
- Diagnose common connectivity problems systematically.

A **network** is a collection of connected devices that exchange data using agreed rules called protocols. A LAN connects devices within a limited area; a WAN connects networks across larger distances. The Internet is a global interconnection of networks.

---

## 1. OSI and TCP/IP models

Network models divide communication into layers so that each layer has a defined responsibility. The OSI model is a seven-layer reference model; TCP/IP describes the protocol architecture commonly used on the Internet.

| OSI layer | Name | Responsibility | Examples | TCP/IP layer |
|---|---|---|---|---|
| 7 | Application | Network services for applications | HTTP, DNS, SSH | Application |
| 6 | Presentation | Representation, encoding, encryption | UTF-8, serialization | Application |
| 5 | Session | Managing communication sessions | Session management | Application |
| 4 | Transport | Process-to-process delivery | TCP, UDP | Transport |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP | Internet |
| 2 | Data link | Local-link delivery and framing | Ethernet, Wi-Fi MAC | Link |
| 1 | Physical | Transmission of signals | Copper, fiber, radio | Link |

The mapping is conceptual: real protocols do not always fit neatly into one OSI layer. Some teaching models separate the TCP/IP link layer into physical and data-link layers.

### Encapsulation and decapsulation

```mermaid
flowchart TD
    A[Application data] --> B[TCP segment or UDP datagram]
    B --> C[IP packet]
    C --> D[Link-layer frame]
    D --> E[Bits and signals]
```

The sender adds protocol headers as data moves down the stack. The receiver processes those headers in reverse order. Ethernet also normally adds a frame-check trailer.

**Example:** An HTTP request may be carried inside a TCP segment, inside an IP packet, inside an Ethernet frame. HTTPS additionally protects application data using TLS; HTTP/3 uses QUIC over UDP instead of TCP.

**Presentation takeaway:** Layers separate application communication, transport, routing and local delivery.

---

## 2. IPv4 and IPv6

An IP address identifies a network-layer interface for packet delivery. A device may have multiple interfaces and multiple IP addresses.

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Representation | Dotted decimal | Colon-separated hexadecimal |
| Example | `192.168.1.10` | `2001:db8::10` |
| Address space | 2^32 | 2^128 |
| Local neighbor discovery | ARP | ICMPv6 Neighbor Discovery |
| Broadcast | Supported | No broadcast; uses multicast where appropriate |
| Configuration | Manual or DHCP | Manual, SLAAC and/or DHCPv6 |
| Loopback | `127.0.0.1` | `::1` |

### IPv4 address ranges

| Range | Purpose |
|---|---|
| `10.0.0.0/8` | Private |
| `172.16.0.0/12` | Private |
| `192.168.0.0/16` | Private |
| `127.0.0.0/8` | Loopback |
| `169.254.0.0/16` | Link-local |
| `192.0.2.0/24` | Documentation |

Private IPv4 addresses are not globally routed on the public Internet. Public addresses may be globally routable, subject to routing and policy.

### IPv6 notation and scope

- Leading zeros within each hexadecimal group can be omitted.
- One consecutive run of zero groups can be compressed using `::` once per address.
- `2001:0db8:0000:0000:0000:0000:0000:0010` becomes `2001:db8::10`.
- `fe80::/10` identifies link-local addresses; `fc00::/7` is unique-local space; `2001:db8::/32` is reserved for documentation.
- `/64` is the normal subnet prefix length for SLAAC on ordinary LANs.

```bash
ip -4 addr show
ip -6 addr show
```

**Presentation takeaway:** IPv6 expands address capacity and changes several local-network mechanisms, while both versions provide logical addressing and packet routing.

---

## 3. MAC addresses

A Media Access Control (MAC) address identifies a link-layer interface on technologies such as Ethernet. A typical Ethernet MAC address is 48 bits, represented as six hexadecimal octets, for example `02:00:00:00:00:10`.

| MAC address | IP address |
|---|---|
| Data-link layer | Network layer |
| Used for local-link frame delivery | Used for packet delivery across networks |
| Typically 48 bits on Ethernet | 32 or 128 bits |
| Can be changed or randomized | Can be assigned dynamically or manually |

Switches learn source MAC addresses and use forwarding tables to deliver Ethernet frames. IPv4 uses Address Resolution Protocol (ARP) to resolve a local next-hop IPv4 address to a MAC address. IPv6 uses Neighbor Discovery instead.

```bash
ip link show
ip neigh show
```

When traffic crosses a router, the link-layer frame is normally replaced for the next link. The end-to-end IP addresses generally remain unchanged unless a mechanism such as NAT modifies them.

**Presentation takeaway:** MAC addresses deliver frames locally; IP addresses enable delivery across networks.

---

## 4. Subnetting and CIDR

Subnetting divides address space into smaller logical networks. Classless Inter-Domain Routing (CIDR) expresses the number of leading network-prefix bits using `/n` notation.

For IPv4, a `/24` prefix leaves 8 host bits. The subnet mask is `255.255.255.0`.

- Total addresses = `2^(32 - prefix length)`.
- Conventional usable host addresses = total addresses minus 2 (network and broadcast addresses).
- `/31` point-to-point links and `/32` single-address routes are exceptions to the conventional host formula.

| CIDR | Subnet mask | Total addresses | Conventional usable hosts |
|---|---|---:|---:|
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |

### Worked example: `192.168.1.70/26`

1. Host bits = 32 − 26 = 6.
2. Total addresses = 2^6 = 64.
3. Subnet boundaries in the last octet are 0, 64, 128 and 192.
4. Address 70 belongs to the 64–127 block.

| Property | Result |
|---|---|
| Network address | `192.168.1.64` |
| Subnet mask | `255.255.255.192` |
| First usable host | `192.168.1.65` |
| Last usable host | `192.168.1.126` |
| Broadcast address | `192.168.1.127` |
| Usable hosts | 62 |

### Dividing a /24 into four /26 subnets

| Network | Host range (last octet) | Broadcast (last octet) |
|---|---|---:|
| `192.168.1.0/26` | 1–62 | 63 |
| `192.168.1.64/26` | 65–126 | 127 |
| `192.168.1.128/26` | 129–190 | 191 |
| `192.168.1.192/26` | 193–254 | 255 |

Optional verification using Python's standard library:

```bash
python3 -c 'import ipaddress; n=ipaddress.ip_interface("192.168.1.70/26").network; print(n, n.netmask, n.broadcast_address, n.num_addresses)'
```

IPv6 also uses CIDR prefixes, but does not reserve an IPv4-style broadcast address. A `/64` has 2^64 possible address values.

**Presentation takeaway:** A larger prefix length means a smaller address block.

---

## 5. TCP and UDP

TCP and UDP are transport-layer protocols. Both use port numbers to identify application endpoints.

| Feature | TCP | UDP |
|---|---|---|
| Connection setup | Required | No transport handshake |
| Delivery | Reliable, ordered byte stream | Best-effort datagrams |
| Retransmission | Built in | Not built in |
| Flow and congestion control | Built in | Application responsibility where needed |
| Minimum header | 20 bytes | 8 bytes |
| Typical uses | SSH, HTTP/1.1, HTTP/2 | DNS, real-time media, QUIC |

### TCP three-way handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: Connection established
```

TCP uses sequence numbers, acknowledgments and retransmissions to provide reliable ordered delivery. UDP preserves datagram boundaries but does not itself guarantee arrival, ordering or duplicate prevention. UDP is not automatically faster in every situation; applications such as QUIC implement additional transport features over UDP.

```bash
ss -tan
ss -uan
```

**Presentation takeaway:** Choose the transport based on application requirements, not simply speed.

---

## 6. Ports and protocols

A port is a 16-bit transport-layer identifier (0–65535). TCP and UDP have separate port spaces. A socket endpoint combines a transport protocol, IP address and port; a TCP connection is identified by its local and remote endpoints.

| Port | Transport | Protocol | Purpose |
|---:|---|---|---|
| 20, 21 | TCP | FTP | Active-mode data, control; passive data uses other ports |
| 22 | TCP | SSH | Secure remote administration |
| 23 | TCP | Telnet | Legacy unencrypted remote terminal |
| 25 | TCP | SMTP | Mail transfer |
| 53 | UDP/TCP | DNS | Name resolution |
| 67, 68 | UDP | DHCPv4 | Server and client configuration |
| 80 | TCP | HTTP | Web traffic |
| 123 | UDP | NTP | Time synchronization |
| 143 | TCP | IMAP | Mail access |
| 443 | TCP/UDP | HTTPS | TLS-based web traffic; HTTP/3 over QUIC/UDP |
| 587 | TCP | SMTP submission | Client mail submission |
| 993 | TCP | IMAPS | TLS-protected mail access |
| 546, 547 | UDP | DHCPv6 | Client and server configuration |

IANA ranges: system ports 0–1023, user ports 1024–49151, dynamic/private ports 49152–65535. Operating systems may choose a different ephemeral-port range. These service ports are defaults, not guarantees.

```bash
ss -tuln
cat /proc/sys/net/ipv4/ip_local_port_range
```

A listening socket does not necessarily mean a service is reachable remotely; binding address, firewall and routing also matter. Prefer encrypted protocols such as SSH and HTTPS over legacy plaintext alternatives.

---

## 7. DNS and DHCP

### DNS — Domain Name System

DNS is a distributed naming system that resolves names and publishes other resource records.

```mermaid
flowchart LR
    C[Client] --> R[Recursive resolver]
    R --> A[Root server]
    R --> B[TLD server]
    R --> D[Authoritative server]
    R --> C
```

On a cache miss, a recursive resolver may consult root, top-level domain and authoritative servers. Cached records can eliminate some or all of these queries. TTL controls how long records may normally be cached.

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another DNS name |
| MX | Mail exchanger |
| NS | Authoritative name server |
| TXT | Text and policy information |
| PTR | Reverse DNS mapping |

```bash
getent ahosts example.com
dig example.com A
dig example.com AAAA
cat /etc/resolv.conf
```

`getent` follows the system's configured name-service lookup rules; `dig` performs DNS queries directly. `dig` may require the `dnsutils` or `bind-utils` package. On systems using systemd-resolved, `resolvectl status` shows resolver configuration.

### DHCP — Dynamic Host Configuration Protocol

DHCP automatically supplies network configuration such as IP address, subnet mask, default gateway, DNS servers and lease duration.

```mermaid
sequenceDiagram
    participant C as DHCPv4 client
    participant S as DHCPv4 server
    C->>S: Discover
    S->>C: Offer
    C->>S: Request
    S->>C: Acknowledge
```

This initial DHCPv4 exchange is commonly called **DORA**. DHCP relay agents can forward requests between subnets. DHCPv6 uses different messages; IPv6 default routers are normally learned from Router Advertisements, not DHCPv6.

**Presentation takeaway:** DNS answers naming questions; DHCP supplies network configuration.

---

## 8. Default gateway

A default gateway is the next-hop router used when no more specific route matches a destination.

```mermaid
flowchart LR
    A[Linux host: 192.168.1.10/24] --- B[LAN switch]
    B --- C[Router: 192.168.1.1]
    C --- D[Other networks / Internet]
```

A host with `192.168.1.10/24` can normally reach `192.168.1.20` directly on its local link. To reach an external destination, it typically sends a frame to its gateway's MAC address while keeping the external destination IP in the packet.

```bash
ip route show default
ip -6 route show default
```

Illustrative output:

```text
default via 192.168.1.1 dev eth0
```

The default route is `0.0.0.0/0` for IPv4 and `::/0` for IPv6. A gateway must normally be reachable through the associated interface.

---

## 9. Routing and NAT

### Routing

Routing determines the next hop and outgoing interface for an IP packet. Routers connect different networks. Linux can act as a router when forwarding is configured appropriately.

```bash
ip route show
ip -6 route show
ip route get 192.0.2.10
```

Illustrative routing table:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
10.20.0.0/16 via 192.168.1.254 dev eth0
```

Within a selected routing table, the longest matching prefix takes precedence. Metrics can help choose among otherwise comparable routes; policy routing may select different tables.

| Destination | Selected route |
|---|---|
| 192.168.1.20 | Directly connected /24 |
| 10.20.5.10 | Via 192.168.1.254 |
| 192.0.2.10 | Default via 192.168.1.1 |

Static routes are configured manually. Dynamic routing protocols such as OSPF and BGP exchange reachability information.

### NAT — Network Address Translation

NAT modifies IP address information, and in many deployments transport ports, as traffic crosses a translating device.

```mermaid
flowchart LR
    A[192.168.1.10:51000] --> R[Router / NAT]
    B[192.168.1.20:51000] --> R
    R -->|203.0.113.5:40001| S[External server]
    R -->|203.0.113.5:40002| S
```

The addresses and ports above are illustrative; `203.0.113.0/24` is documentation space.

| Type | Function |
|---|---|
| SNAT | Changes source address |
| DNAT | Changes destination address |
| PAT / NAPT | Translates addresses and ports, allowing shared addresses |
| Masquerading | Source NAT using the outgoing interface's address |

NAT state allows return traffic to be translated back to the original endpoint. NAT and routing are different functions. NAT is not a substitute for a firewall; IPv6 generally does not require address sharing through NAT.

Read-only forwarding inspection:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
```

**Presentation takeaway:** Routing chooses the path; NAT changes addressing information.

---

## 10. Network interfaces

A network interface is the operating system's representation of a network connection, whether physical or virtual.

| Example name | Interface type |
|---|---|
| `lo` | Loopback |
| `eth0`, `enp0s3`, `ens33` | Ethernet |
| `wlan0`, `wlp2s0` | Wireless |
| `br0` | Software bridge |
| `veth0` | Virtual Ethernet endpoint |
| `tun0` | Layer-3 tunnel |
| `eth0.100` | Example VLAN interface |

Names depend on distribution, hardware and configuration.

```bash
ip -br link
ip -br addr
ip -s link
```

Important properties include administrative state (`UP`), lower-layer connectivity (`LOWER_UP`), MAC address, MTU (maximum transmission unit), assigned IP prefixes, and packet/error counters. An administratively up interface is not necessarily connected.

Linux networking may be managed by NetworkManager, systemd-networkd, Netplan or distribution-specific tools. `ip` is the modern replacement for many uses of legacy `ifconfig` and `route`.

---

## End-to-end packet journey

Consider a Linux client opening `https://example.com` using HTTPS over TCP.

```mermaid
flowchart TD
    A[Application requests a URL] --> B[Resolve hostname using DNS or cache]
    B --> C[Select route and next hop]
    C --> D[Resolve next-hop link address if needed]
    D --> E[Establish TCP connection to port 443]
    E --> F[Establish TLS security]
    F --> G[Exchange HTTP request and response]
```

Each outgoing packet is encapsulated in a local-link frame. Routers forward packets toward the server, and a NAT device may translate the source address and port. The return traffic follows a valid reverse path, not necessarily the same physical route. This is a simplified fresh-connection example; caches, connection reuse and HTTP/3 can change the sequence.

## Linux practical lab

**Goal:** Inspect and explain the network configuration of your own Linux machine or authorized VM without changing it. Commands are read-only or ordinary connectivity tests; no root privileges are required for the core exercises. Optional commands may need packages installed.

| Exercise | Command | What to observe |
|---|---|---|
| 1. Interfaces | `ip -br link` | Names and link state |
| 2. Addresses | `ip -br addr` | IPv4/IPv6 addresses and prefixes |
| 3. Loopback | `ping -c 3 127.0.0.1` | Local IP stack response |
| 4. Routing | `ip route` | Connected and default routes |
| 5. Neighbors | `ip neigh` | Cached local neighbors |
| 6. DNS | `getent ahosts example.com` | Resolved addresses |
| 7. Sockets | `ss -tuln` | Local listening TCP and UDP sockets |
| 8. HTTPS | `curl -I --max-time 10 https://example.com` | HTTP response headers or error |

### Lab report template

Record the active interface, assigned prefix, calculated network address, default gateway, DNS resolver configuration, and one listening socket if present. Explain whether the socket is bound to loopback or a broader address. Note any failed commands and your diagnosis. Avoid publishing real public IPs or sensitive internal network details in a public repository.

**Expected outcome:** You can explain how your machine identifies its network, selects a next hop, resolves names and communicates with a service. Actual output depends on your environment; Internet tests require connectivity.

## Troubleshooting

Work from local connectivity toward application-level behavior.

```mermaid
flowchart TD
    A[Connectivity problem] --> B{Interface and link available?}
    B -->|No| C[Inspect adapter and connection]
    B -->|Yes| D{Valid IP and route?}
    D -->|No| E[Inspect addressing and network configuration]
    D -->|Yes| F{Name resolves?}
    F -->|No| G[Inspect DNS configuration]
    F -->|Yes| H{Application responds?}
    H -->|No| I[Inspect service, firewall, TLS and routing]
    H -->|Yes| J[Connectivity verified for this service]
```

| Symptom | Possible cause | First check |
|---|---|---|
| Interface down | Adapter or link problem | `ip -br link` |
| No expected address | DHCP or configuration issue | `ip -br addr` |
| Network unreachable | Missing or unsuitable route | `ip route` |
| Names fail but IP connectivity works | Resolver issue | `getent ahosts example.com` |
| Connection refused | No listener or active rejection | `ss -tuln` on the server |
| Connection timeout | Filtering, path or service issue | Routes and authorized service checks |
| TLS certificate error | Trust, hostname or clock problem | System time and certificate configuration |

A failed ping alone does not prove that a host is offline: ICMP may be filtered. A successful ping does not prove that an application service works.

## Command cheat sheet

| Command | Purpose |
|---|---|
| `ip addr` | Inspect IP addresses |
| `ip link` | Inspect interfaces and MAC addresses |
| `ip -s link` | Inspect interface counters |
| `ip route` | Display IPv4 routes |
| `ip -6 route` | Display IPv6 routes |
| `ip neigh` | Display neighbor cache |
| `ss -tuln` | Display listening sockets numerically |
| `ss -tan` | Display TCP sockets |
| `ping -c 3 127.0.0.1` | Test local loopback |
| `getent ahosts example.com` | Test system name resolution |
| `dig example.com` | Query DNS (optional utility) |
| `resolvectl status` | Inspect systemd-resolved configuration, if used |
| `curl -I https://example.com` | Request HTTP response headers |
| `man ip` / `man ss` | Read local command documentation |

## Interview and revision questions

<details>
<summary>1. What is the difference between OSI and TCP/IP?</summary>

OSI is a seven-layer conceptual reference model; TCP/IP is the Internet protocol architecture, commonly described with four layers.
</details>
<details>
<summary>2. Why are both MAC and IP addresses needed?</summary>

MAC addresses support local-link delivery; IP addresses support logical addressing and routing between networks.
</details>
<details>
<summary>3. How many conventional usable IPv4 hosts are in a /27?</summary>

32 total addresses minus network and broadcast addresses = 30 usable hosts.
</details>
<details>
<summary>4. What are the network and broadcast addresses of 192.168.10.130/26?</summary>

Network: 192.168.10.128. Broadcast: 192.168.10.191. Conventional usable range: .129–.190.
</details>
<details>
<summary>5. What is the TCP three-way handshake?</summary>

SYN, SYN-ACK, ACK.
</details>
<details>
<summary>6. Why does DNS use both UDP and TCP?</summary>

Ordinary queries often use UDP; TCP supports cases such as truncated responses and zone transfers, and can also carry ordinary queries.
</details>
<details>
<summary>7. What is DORA?</summary>

Discover, Offer, Request, Acknowledge — a common initial DHCPv4 lease exchange.
</details>
<details>
<summary>8. What happens if there is no default gateway?</summary>

Directly connected destinations and destinations with explicit routes may still be reachable; unmatched remote destinations normally are not.
</details>
<details>
<summary>9. How do routing and NAT differ?</summary>

Routing selects a forwarding path; NAT translates addresses and sometimes ports.
</details>
<details>
<summary>10. How do you inspect listening ports in Linux?</summary>

Use `ss -tuln` to display listening TCP and UDP sockets with numeric addresses and ports.
</details>
<details>
<summary>11. Does IPv6 use ARP or broadcast?</summary>

No. IPv6 uses ICMPv6 Neighbor Discovery and multicast for relevant local-link functions.
</details>
<details>
<summary>12. What is the difference between a switch and a router?</summary>

A conventional Layer-2 switch forwards frames within a link-layer network; a router forwards IP packets between networks. Some devices perform both functions.
</details>

## Module summary

| Concept | Key idea |
|---|---|
| OSI / TCP/IP | Layered communication |
| IPv4 / IPv6 | Logical addressing |
| MAC | Local-link identification |
| CIDR | Prefix-based address allocation |
| TCP / UDP | Transport services |
| Ports | Application endpoint identification |
| DNS / DHCP | Naming and automatic configuration |
| Gateway | Next hop for unmatched destinations |
| Routing / NAT | Path selection and address translation |
| Interfaces | Physical and virtual network connections |

### Completion checklist

- [ ] Explain all OSI layers and their TCP/IP mapping.
- [ ] Distinguish MAC, IPv4, IPv6 and port identifiers.
- [ ] Solve IPv4 CIDR problems independently.
- [ ] Explain TCP handshake, DNS resolution and DHCP DORA.
- [ ] Interpret a Linux routing table and default gateway.
- [ ] Explain NAT and its distinction from firewalling.
- [ ] Complete the Linux practical lab and revision questions.

## References

Further reading from primary technical documentation (links provided for study; not live-verified):

- [RFC 1122 — Internet host communication layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 8200 — IPv6 specification](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 1918 — Private IPv4 address space](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632 — CIDR](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 9293 — TCP](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 — UDP](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 1034 — DNS concepts](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 2131 — DHCP](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 4861 — IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc4861)
- [RFC 3022 — Traditional NAT](https://www.rfc-editor.org/rfc/rfc3022)
- [IANA service names and port numbers](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [Linux ip manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux ss manual](https://man7.org/linux/man-pages/man8/ss.8.html)

---

**End of Module 18 — Networking Fundamentals**
