# Module 19 — Linux Networking and Servers

![Level](https://img.shields.io/badge/Level-04-334155) ![Platform](https://img.shields.io/badge/Platform-Linux-2563eb) ![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-0f766e)

> **Learning objective:** Configure, inspect, monitor and troubleshoot Linux network connectivity using modern administration tools and a systematic diagnostic workflow.

**Prerequisites:** Module 18 — Networking Fundamentals; basic shell usage; IPv4, IPv6, CIDR, DNS and routing concepts.

**Lab environment:** A Linux virtual machine with console access. Use your own VM or an authorized lab network. Configuration changes can disconnect remote sessions; take a snapshot before changing addresses, routes or interface profiles.

## Table of contents

1. [`ip` command](#01-ip-command)
2. [`ping` and `traceroute`](#02-ping-and-traceroute)
3. [`ss` and `netstat`](#03-ss-and-netstat)
4. [`dig` and `nslookup`](#04-dig-and-nslookup)
5. [`curl` and `wget`](#05-curl-and-wget)
6. [`nmcli` and `nmtui`](#06-nmcli-and-nmtui)
7. [Netplan configuration](#07-netplan-configuration)
8. [Static and dynamic IP addresses](#08-static-and-dynamic-ip-addresses)
9. [Routing tables](#09-routing-tables)
10. [Network bonding and bridging](#10-network-bonding-and-bridging)
11. [Packet analysis using tcpdump](#11-packet-analysis-using-tcpdump)
12. [Network troubleshooting](#12-network-troubleshooting)
13. [Practical lab](#13-practical-lab)
14. [Command cheat sheet](#14-command-cheat-sheet)
15. [Interview and revision questions](#15-interview-and-revision-questions)
16. [Presentation outline and completion checklist](#16-presentation-outline-and-completion-checklist)
17. [References](#17-references)

## Administration architecture

```mermaid
flowchart TD
    A[Applications] --> B[TCP and UDP sockets]
    B --> C[Linux kernel networking stack]
    C --> D[Routing and neighbor tables]
    D --> E[Network interfaces]
    E --> F[Local network and gateway]
    G[NetworkManager or systemd-networkd] --> C
    H[Netplan on supported systems] --> G
    I[ip / ss / tcpdump] -. Inspect .-> C
```

The kernel implements networking. User-space tools inspect or modify kernel state, while network management services apply persistent configuration. Netplan generates configuration for a supported backend; it is not itself a network daemon.

### Tool availability

| Purpose | Debian / Ubuntu package | Fedora package |
|---|---|---|
| `ip`, `ss` | iproute2 | iproute |
| `ping` | iputils-ping | iputils |
| `traceroute` | traceroute | traceroute |
| `netstat` | net-tools | net-tools |
| `dig`, `nslookup` | dnsutils | bind-utils |
| `curl`, `wget` | curl, wget | curl, wget |
| `nmcli`, `nmtui` | network-manager | NetworkManager, NetworkManager-tui |
| `tcpdump` | tcpdump | tcpdump |

Package names and default tools may differ by release. Netplan is common on Ubuntu; do not install a second network manager merely to follow an example.

---

## 01. ip command

The `ip` utility from iproute2 is the modern interface for inspecting and managing Linux addresses, links, routes and neighbors. It replaces many uses of `ifconfig`, `route` and `arp`.

### Syntax

```bash
ip [OPTIONS] OBJECT COMMAND
```

| Object | Function |
|---|---|
| `link` | Interface state, MTU and link-layer properties |
| `address` | IPv4 and IPv6 addresses |
| `route` | Routing tables |
| `neigh` | IPv4 ARP and IPv6 neighbor cache |
| `rule` | Policy routing rules |

### Read-only inspection

```bash
ip -br link
ip -br addr
ip -4 addr show
ip -6 addr show
ip -s link show
ip route show
ip neigh show
```

Illustrative output:

```text
lo       UNKNOWN  127.0.0.1/8 ::1/128
ens33    UP       192.168.56.10/24 fe80::20c:29ff:fe12:3456/64
```

`UP` indicates administrative state in link output; `LOWER_UP` indicates the driver reports lower-layer connectivity. Loopback can legitimately show `UNKNOWN` operational state. `ip -s link` displays counters, including errors and drops.

### Temporary address configuration (isolated lab)

Use a dummy interface to avoid changing your real network connection:

```bash
sudo ip link add lab0 type dummy
sudo ip link set lab0 up
sudo ip addr add 192.0.2.10/24 dev lab0
ip addr show dev lab0
sudo ip addr del 192.0.2.10/24 dev lab0
sudo ip link del lab0
```

These changes affect runtime kernel state and normally do not survive reboot. `192.0.2.0/24` is reserved for documentation.

**Key takeaway:** Inspect with `ip` first; use the system's network manager for persistent changes.

---

## 02. ping and traceroute

### ping

`ping` sends ICMP Echo Requests and measures replies, round-trip time and packet loss.

```bash
ping -c 4 127.0.0.1
ping -c 4 example.com
ping -6 -c 4 ::1
```

Illustrative summary:

```text
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max/mdev = 12.1/14.2/17.0/1.8 ms
```

| Observation | Interpretation |
|---|---|
| Replies received | ICMP communication succeeded |
| Packet loss | Possible congestion, filtering or link problems |
| High RTT | Possible distance, queuing or congestion |
| Name resolution error | Investigate DNS or local resolver settings |

A failed ping does not prove a host is offline; ICMP may be filtered. A successful ping does not prove an application is healthy.

### traceroute

Traceroute uses increasing IPv4 TTL or IPv6 Hop Limit values to discover responding routers along a path.

```bash
traceroute -n example.com
traceroute -6 example.com
```

```mermaid
flowchart LR
    A[Linux host] --> B[Hop 1: Gateway] --> C[Hop 2: Router] --> D[Hop 3: Destination]
```

Asterisks indicate missing probe responses, not necessarily a broken path. Routes may be asymmetric or vary between probes. Linux traceroute commonly uses UDP probes by default; implementations differ.

**Key takeaway:** Ping tests reachability; traceroute provides clues about the path.

---

## 03. ss and netstat

`ss` queries socket information and is the preferred modern replacement for many `netstat` operations.

```bash
ss -s
ss -lnt
ss -lnu
ss -tan
sudo ss -lntup
```

| Flag | Meaning |
|---|---|
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-t` | TCP |
| `-u` | UDP |
| `-p` | Associated processes, when permitted |
| `-a` | All sockets of selected types |

Illustrative output:

```text
State   Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN  0      128    127.0.0.1:8080     0.0.0.0:*
```

A service bound to `127.0.0.1` accepts local IPv4 connections only. `0.0.0.0` means all local IPv4 addresses; firewall policy still applies. IPv6 wildcard binding behavior can depend on socket settings.

| TCP state | Meaning |
|---|---|
| LISTEN | Waiting for incoming connections |
| ESTAB | Established connection |
| SYN-SENT | Connection initiation underway |
| TIME-WAIT | Waiting after connection closure |

### Legacy netstat equivalents

| Legacy | Modern |
|---|---|
| `netstat -tuln` | `ss -tuln` |
| `netstat -ant` | `ss -ant` |
| `netstat -rn` | `ip route` |
| `netstat -i` | `ip -s link` |

**Key takeaway:** Check whether a service is listening on the expected address and port before diagnosing remote connectivity.

---

## 04. dig and nslookup

DNS resolves names and provides other resource records. `dig` offers detailed diagnostic output; `nslookup` provides straightforward queries.

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig +short example.com
dig -x 192.0.2.10
nslookup example.com
```

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias |
| MX | Mail exchange |
| NS | Authoritative name server |
| PTR | Reverse lookup |
| TXT | Text metadata |

### Reading dig output

- `status: NOERROR`: query completed without a DNS protocol error; the answer may still be empty.
- `NXDOMAIN`: queried name does not exist.
- `SERVFAIL`: resolver could not complete the query.
- `TTL`: remaining cache lifetime in seconds.
- `SERVER`: DNS server that answered the query.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Recursive resolver
    participant A as Authoritative DNS
    C->>R: Query example.com
    R->>A: Resolve if not cached (simplified)
    A-->>R: Record and TTL
    R-->>C: DNS response
```

Compare DNS with the system's normal name resolution path:

```bash
getent ahosts example.com
cat /etc/resolv.conf
resolvectl status  # if systemd-resolved is available
```

`getent` follows the system name service configuration, which may include `/etc/hosts`; `dig` queries DNS directly. Avoid editing generated resolver files without understanding their owner.

---

## 05. curl and wget

Both utilities transfer data over network protocols. `curl` is particularly useful for HTTP diagnostics and APIs; `wget` is commonly used for file retrieval.

```bash
curl -I https://example.com
curl -v --max-time 15 https://example.com/
curl -L -o example.html https://example.com/
wget -O example-wget.html https://example.com/
```

| Option | Purpose |
|---|---|
| `curl -I` | Request HTTP headers using HEAD |
| `curl -v` | Show connection and protocol diagnostics |
| `curl -L` | Follow redirects |
| `curl -o FILE` | Save response to a file |
| `wget -O FILE` | Write to a named output file |
| `wget -c URL` | Attempt to resume a partial download |

| HTTP status | Meaning |
|---|---|
| 200 | OK |
| 301 / 302 | Redirect |
| 401 / 403 | Authentication required / forbidden |
| 404 | Resource not found |
| 500 / 503 | Server error / service unavailable |

Measure request phases:

```bash
curl -sS -o /dev/null --max-time 15 \
  -w 'DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTotal: %{time_total}s\n' \
  https://example.com/
```

Times are cumulative from the start of the transfer. Keep TLS certificate verification enabled. Do not execute downloaded scripts without reviewing their source and integrity.

---

## 06. nmcli and nmtui

NetworkManager manages devices and persistent connection profiles. A device is a network interface; a connection is a configuration profile that may be activated on a device.

```bash
nmcli general status
nmcli device status
nmcli connection show
nmcli connection show --active
nmcli device show
```

### Profile configuration example

The following template is for a disposable VM with NetworkManager. Replace the profile name and addresses with values assigned to your lab. Apply from the VM console, not a remote SSH session.

```bash
sudo nmcli connection modify 'Lab Ethernet' \
  ipv4.method manual ipv4.addresses 192.168.56.10/24 \
  ipv4.gateway 192.168.56.1 ipv4.dns 192.168.56.1
sudo nmcli connection up 'Lab Ethernet'
```

Return that example profile to DHCP (assuming DHCP was its original configuration):

```bash
sudo nmcli connection modify 'Lab Ethernet' \
  ipv4.method auto ipv4.addresses '' ipv4.gateway '' ipv4.dns ''
sudo nmcli connection up 'Lab Ethernet'
```

### nmtui

```bash
nmtui
```

The text interface offers Edit a connection, Activate a connection and Set system hostname. It is useful when a graphical desktop is unavailable. Changes to an active profile may require reactivation.

**Key takeaway:** `nmcli` is script-friendly; `nmtui` is menu-driven. Both manage NetworkManager profiles.

---

## 07. Netplan configuration

Netplan uses YAML files, typically in `/etc/netplan/`, to describe network configuration and generate backend settings for `systemd-networkd` or NetworkManager.

```mermaid
flowchart TD
    A[Netplan YAML] --> B[netplan generate]
    B --> C[systemd-networkd or NetworkManager]
    C --> D[Kernel interfaces and routes]
```

### DHCP example

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: true
```

### Static IPv4 example

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
      routes:
        - to: default
          via: 192.168.56.1
      nameservers:
        addresses: [192.168.56.1]
```

These are alternative example configurations, not files to combine blindly. The interface, gateway and DNS server must match your lab. IPv6 behavior is not explicitly configured in these examples. Preserve the existing renderer and account for merged YAML files or cloud-init ownership.

### Validate and apply

```bash
ls -l /etc/netplan/
sudo netplan get
sudo netplan generate
sudo netplan try
ip -br addr
ip route
```

Use `netplan try` from a console to test and confirm a change with a rollback timeout. Rollback has limitations; keep a backup and console access. `sudo netplan apply` applies configuration directly. YAML uses spaces, not tabs; configuration files should have restrictive permissions.

---

## 08. Static and dynamic IP addresses

| Property | Static | Dynamic (DHCP) |
|---|---|---|
| Assignment | Manually configured | Automatically leased |
| Address stability | Stable unless changed | May change |
| Administration | More manual effort | Centrally managed |
| Typical use | Infrastructure, servers | Client devices, general hosts |
| Risk | Duplicate or incorrect configuration | DHCP availability or lease issues |

```mermaid
sequenceDiagram
    participant C as DHCPv4 client
    participant S as DHCP server
    C->>S: Discover
    S-->>C: Offer
    C->>S: Request
    S-->>C: Acknowledge
```

A DHCP reservation can provide a predictable address while keeping centralized administration. IPv6 may use SLAAC, DHCPv6 or both; IPv6 default routers are normally learned through Router Advertisements.

### Worked example

| Parameter | Example lab value |
|---|---|
| Address | 192.168.56.10 |
| Prefix | /24 |
| Subnet mask | 255.255.255.0 |
| Network | 192.168.56.0 |
| Broadcast | 192.168.56.255 |
| Gateway | 192.168.56.1 |

Confirm the address is assigned to your VM and not already in use. Do not assume a gateway or DNS server exists at the example address.

---

## 09. Routing tables

The kernel chooses a route using policy rules and routing tables. Within a selected table, the longest matching prefix generally wins; metrics help choose between comparable routes.

```bash
ip route show
ip -6 route show
ip rule show
ip route get 192.168.56.20
ip route get 203.0.113.20
```

Illustrative routing table:

```text
default via 192.168.56.1 dev ens33 metric 100
192.168.56.0/24 dev ens33 proto kernel scope link src 192.168.56.10
```

| Destination | Selected route |
|---|---|
| 192.168.56.20 | Directly connected /24 |
| 203.0.113.20 | Default route, if no more specific route exists |

`ip route get` reports a route lookup without sending a packet to the destination.

### Route management syntax

```text
ip route add PREFIX via NEXT_HOP dev INTERFACE
ip route del PREFIX via NEXT_HOP dev INTERFACE
```

These are syntax templates, not literal commands. Route modifications require administrative privileges and can disrupt connectivity. Persist routes through the active network manager rather than relying on runtime commands.

---

## 10. Network bonding and bridging

### Bonding

Bonding combines multiple interfaces into one logical interface for redundancy or traffic distribution.

```mermaid
flowchart TD
    A[IP configuration on bond0] --> B[bond0]
    B --> C[Physical NIC 1]
    B --> D[Physical NIC 2]
```

| Mode | Purpose | Switch consideration |
|---|---|---|
| active-backup (1) | Failover | Usually no aggregation configuration |
| balance-rr (0) | Round-robin transmission | Often requires compatible switch setup |
| 802.3ad (4) | LACP aggregation | Requires compatible LACP switch configuration |
| balance-xor (2) | Hash-based distribution | Typically static aggregation configuration |

LACP does not guarantee that a single flow can use the combined bandwidth of all links.

```bash
ip -d link show type bond
# If bond0 exists:
cat /proc/net/bonding/bond0
```

### Bridging

A Linux bridge acts like a software Layer 2 switch. It is widely used to connect virtual machines and virtual interfaces.

```mermaid
flowchart TD
    A[VM 1 virtual NIC] --> B[br0 Linux bridge]
    C[VM 2 virtual NIC] --> B
    B --> D[Optional physical uplink]
```

```bash
ip -d link show type bridge
bridge link show
bridge fdb show
```

A host IP address is normally configured on the bridge rather than its enslaved physical interface. Spanning Tree Protocol can help prevent Layer 2 loops when appropriately configured.

### Isolated bridge demonstration

```bash
sudo ip link add labbr0 type bridge
sudo ip link set labbr0 up
ip -d link show labbr0
sudo ip link del labbr0
```

This creates an empty bridge without attaching real interfaces. Production bonding and bridging require topology-specific planning, compatible drivers and switch settings.

---

## 11. Packet analysis using tcpdump

`tcpdump` captures and summarizes packets visible to a selected interface. Capture only traffic you own or are authorized to inspect. Packet captures may contain sensitive information.

### Local loopback lab

Terminal 1:

```bash
sudo tcpdump -i lo -nn -c 8 icmp
```

Terminal 2:

```bash
ping -c 4 127.0.0.1
```

Illustrative output:

```text
IP 127.0.0.1 > 127.0.0.1: ICMP echo request, id 42, seq 1
IP 127.0.0.1 > 127.0.0.1: ICMP echo reply, id 42, seq 1
```

| Option | Meaning |
|---|---|
| `-D` | List capture interfaces |
| `-i lo` | Capture on loopback |
| `-nn` | Disable host and port name resolution |
| `-c 8` | Stop after eight matching packets |
| `-w FILE` | Write capture to a file |
| `-r FILE` | Read a saved capture |

### Save and read a local capture

```bash
# Start capture, then run the loopback ping in another terminal.
sudo tcpdump -i lo -nn -c 8 -w lab-icmp.pcap icmp
sudo tcpdump -nn -r lab-icmp.pcap
```

Capture filters such as `icmp`, `tcp port 8080` and `udp port 53` restrict which packets are collected. Use these only in an authorized lab. Encrypted application payloads are not ordinarily readable from a packet capture. Avoid sharing captures containing private data.

---

## 12. Network troubleshooting

Diagnose from the lower layers upward rather than changing multiple settings at once.

```mermaid
flowchart TD
    A[Connectivity issue] --> B{Interface and link healthy?}
    B -->|No| C[Inspect interface and virtual or physical link]
    B -->|Yes| D{Correct IP and prefix?}
    D -->|No| E[Inspect address configuration]
    D -->|Yes| F{Route to destination exists?}
    F -->|No| G[Inspect routes and gateway]
    F -->|Yes| H{Name resolution works?}
    H -->|No| I[Inspect DNS configuration]
    H -->|Yes| J{Application responds?}
    J -->|No| K[Inspect sockets, service logs and firewall policy]
    J -->|Yes| L[Verify original issue is resolved]
```

| Symptom | Diagnostic command | What to inspect |
|---|---|---|
| Interface unavailable | `ip -br link` | Administrative and operational state |
| Missing address | `ip -br addr` | Address, prefix, DHCP profile |
| No route | `ip route` | Gateway and destination routes |
| Neighbor unresolved | `ip neigh` | Local link and neighbor state |
| DNS failure | `getent ahosts example.com` | Resolver configuration |
| Connection refused | `ss -lnt` | Listener on the destination host |
| HTTP error | `curl -I https://example.com` | Application response |
| Packet loss | `ip -s link` | Drops and errors |

### Service logs and firewall inspection

```bash
journalctl -u NetworkManager -b --no-pager -n 50
journalctl -u systemd-networkd -b --no-pager -n 50
sudo nft list ruleset
```

Use the journal command corresponding to the installed manager. Firewall inspection may require privileges and nftables may not be installed. Do not disable a firewall as a routine diagnostic step.

### Example incident: names fail but IP connectivity works

1. Confirm the interface has the expected address and route.
2. Verify connectivity to a known authorized endpoint by IP.
3. Compare `getent ahosts example.com` with `dig example.com`.
4. Inspect the configured resolver and relevant network manager logs.
5. Correct the underlying configuration through its owner, then repeat the original test.

**Key takeaway:** Observe, isolate, correct one cause, verify and document.

---

## 13. Practical lab

Use a disposable VM and record commands, observations and conclusions. Example outputs in this README are illustrative, not captured from a live machine.

| Exercise | Task | Success criterion |
|---|---|---|
| 1 | Inspect links, addresses and counters | Identify loopback and active interface |
| 2 | Ping loopback and trace example.com | Explain RTT and missing hop responses |
| 3 | Inspect TCP and UDP sockets | Identify listening addresses and ports |
| 4 | Query A and AAAA records | Explain DNS status and TTL |
| 5 | Retrieve example.com with curl and wget | Compare response and saved file |
| 6 | Inspect active network profiles | Identify the current manager and IP method |
| 7 | Review a Netplan example | Explain addresses, routes and nameservers |
| 8 | Compare route lookups | Identify direct versus default routing |
| 9 | Create and remove an isolated bridge | Verify bridge state and cleanup |
| 10 | Capture loopback ICMP | Match request and reply packets |

### Integrated local service lab

Terminal 1:

```bash
mkdir -p /tmp/module19-http
cd /tmp/module19-http
printf 'Module 19 local lab\n' > index.html
python3 -m http.server 8080 --bind 127.0.0.1
```

Terminal 2:

```bash
ss -lnt 'sport = :8080'
curl -I http://127.0.0.1:8080/
curl http://127.0.0.1:8080/
```

Expected: a local listening socket, HTTP 200 and the lab message. If port 8080 is occupied, choose another unused local port in both terminals. Stop the server with Ctrl+C. This demonstration binds only to loopback and serves a dedicated directory.

### Lab report template

| Field | Observation |
|---|---|
| Objective | |
| Environment and interface | |
| Command executed | |
| Observed result | |
| Interpretation | |
| Corrective action, if needed | |
| Verification | |

---

## 14. Command cheat sheet

| Task | Command |
|---|---|
| List interfaces | `ip -br link` |
| List addresses | `ip -br addr` |
| Interface counters | `ip -s link` |
| IPv4 routes | `ip route` |
| IPv6 routes | `ip -6 route` |
| Neighbor cache | `ip neigh` |
| Test loopback | `ping -c 4 127.0.0.1` |
| Trace route | `traceroute -n example.com` |
| Listening TCP/UDP sockets | `ss -tuln` |
| Socket summary | `ss -s` |
| DNS query | `dig example.com A` |
| System name lookup | `getent ahosts example.com` |
| HTTP headers | `curl -I https://example.com` |
| Download page | `wget https://example.com/` |
| NetworkManager devices | `nmcli device status` |
| Text configuration UI | `nmtui` |
| Inspect Netplan | `sudo netplan get` |
| Bridge ports | `bridge link` |
| Capture interfaces | `tcpdump -D` |

---

## 15. Interview and revision questions

<details><summary>1. Why is ip preferred over ifconfig?</summary>

It supports modern Linux networking objects, including policy routing, multiple addresses and detailed link configuration.
</details>

<details><summary>2. Can ping succeed while a web service fails?</summary>

Yes. ICMP reachability does not establish that TCP, TLS or HTTP is working.
</details>

<details><summary>3. Why might traceroute show asterisks?</summary>

Routers may filter or rate-limit responses, or a probe or reply may be lost.
</details>

<details><summary>4. What is the difference between ss and netstat?</summary>

Both inspect network state, but ss is the modern socket inspection utility and is commonly more efficient.
</details>

<details><summary>5. What is the difference between dig and getent?</summary>

Dig queries DNS; getent follows the configured system name service lookup path.
</details>

<details><summary>6. What does a socket bound to 127.0.0.1 mean?</summary>

It accepts connections addressed to the local IPv4 loopback interface, not direct remote connections.
</details>

<details><summary>7. What is the difference between curl and wget?</summary>

Curl is a versatile transfer and protocol diagnostic tool; wget emphasizes file retrieval.
</details>

<details><summary>8. What is a NetworkManager profile?</summary>

A saved collection of settings that can be activated on a compatible device.
</details>

<details><summary>9. What does Netplan do?</summary>

It translates declarative YAML into configuration for a supported network backend.
</details>

<details><summary>10. What is a DHCP reservation?</summary>

A server-side assignment that provides a predictable leased address to a particular client identity.
</details>

<details><summary>11. Which route wins: /24 or /0?</summary>

The /24 normally wins for a matching destination within the selected routing table because it is more specific.
</details>

<details><summary>12. What is the difference between bonding and bridging?</summary>

Bonding combines links into a logical interface; bridging forwards Layer 2 frames between ports.
</details>

<details><summary>13. Does LACP double every connection's speed?</summary>

No. Distribution is commonly based on a flow hash, so a single flow may remain on one member link.
</details>

<details><summary>14. What does tcpdump -nn do?</summary>

It prevents address and port name resolution, making output numeric and easier to interpret consistently.
</details>

<details><summary>15. How do you troubleshoot a service that cannot be reached?</summary>

Check link state, addresses, routing, name resolution, listener binding, firewall policy and service logs, then verify the original request.
</details>

---

## 16. Presentation outline and completion checklist

### Suggested 45-minute presentation

| Time | Topic | Demonstration |
|---|---|---|
| 5 min | Linux networking architecture | ip link and addr |
| 7 min | Reachability and sockets | ping, traceroute, ss |
| 6 min | DNS and HTTP | dig and curl |
| 9 min | Persistent configuration | nmcli, Netplan, DHCP |
| 6 min | Routing, bonding and bridging | Route lookup and topology diagrams |
| 7 min | Packet analysis and troubleshooting | Loopback capture and diagnostic workflow |
| 5 min | Review | Interview questions |

### Completion checklist

- [ ] Explain runtime versus persistent configuration.
- [ ] Inspect addresses, links, routes and neighbors using ip.
- [ ] Interpret ping and traceroute results.
- [ ] Identify listening sockets using ss and recognize netstat equivalents.
- [ ] Diagnose DNS and HTTP connectivity.
- [ ] Explain NetworkManager profiles and Netplan YAML.
- [ ] Compare static addressing, DHCP and reservations.
- [ ] Explain longest-prefix route selection.
- [ ] Distinguish bonding from bridging.
- [ ] Capture and interpret authorized local packets.
- [ ] Follow a systematic troubleshooting workflow.
- [ ] Document lab findings and verify cleanup.

---

## 17. References

- [Linux ip manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux ss manual](https://man7.org/linux/man-pages/man8/ss.8.html)
- [NetworkManager documentation](https://networkmanager.dev/docs/)
- [Netplan documentation](https://netplan.readthedocs.io/)
- [Linux kernel bonding documentation](https://docs.kernel.org/networking/bonding.html)
- [Linux kernel bridge documentation](https://docs.kernel.org/networking/bridge.html)
- [tcpdump manual](https://www.tcpdump.org/manpages/tcpdump.1.html)
- [curl documentation](https://curl.se/docs/)
- [GNU Wget manual](https://www.gnu.org/software/wget/manual/wget.html)
- [RFC 2131 — DHCP](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 8200 — IPv6](https://www.rfc-editor.org/rfc/rfc8200)

---

**Module summary:** Effective Linux network administration combines knowledge of the kernel networking stack, persistent configuration, diagnostic tools and disciplined troubleshooting. Inspect before changing, test in a controlled environment, and verify every corrective action.

---

**Next Module: [20 - SSH and Remote Administration](../3_Linux_networking_and_servers/20_SSH_and_Remote_Administration.md)**