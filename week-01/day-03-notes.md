# Week 1, Day 3: Networking Basics

**Date:** 14 December 2026

## What is a network?
A network is a connection of two or more devices so they can share data and resources.

## LAN vs WAN
- **LAN (Local Area Network):** devices connected in a small area, such as my church Wi-Fi, a home, or a school lab.
- **WAN (Wide Area Network):** networks connected across long distances. Example: UBA's Kano branch connecting to its servers in Lagos. The internet is the biggest WAN.

## Network devices
- **NIC:** lets a device connect to a network.
- **Switch:** connects devices inside one LAN and sends data only to the device that needs it.
- **Router:** connects different networks, such as my LAN to the internet, and decides where traffic goes.
- **Modem:** connects my network to my internet provider.
- **Access point:** lets devices connect by Wi-Fi.
- **Firewall:** allows or blocks traffic based on rules.

## Client-server model
- The **client** is the device that sends a request.
- The **server** sends back the response.
- Example: I search on Google. My phone is the client, and Google's server responds.

## IP address vs MAC address

| | IP address | MAC address |
|---|---|---|
| Type | Logical address | Physical address |
| Used for | Finding a device across networks | Identifying the hardware inside the local network |
| Changes? | Often | Normally fixed (but can be faked) |

- **Private IPs** are used inside a LAN. The common ranges start with `10.`, `172.16` to `172.31`, and `192.168.`.
- **Public IP:** the address the internet sees.

## Special addresses
- **127.0.0.1 (loopback):** the computer itself. Pinging it tests that my own network software works.
- **Default gateway:** the router's address. Traffic going outside the LAN is sent to it.

## DNS
DNS converts a **name** (like `google.com`) into an **IP address**, like a phone book. It has nothing to do with binary.

## IP addresses and binary
An IPv4 address is four bytes, and each byte is 8 bits (0 to 255). My own address, converted:

| Number | Binary | Check |
|---|---|---|
| 192 | 11000000 | 128 + 64 |
| 168 | 10101000 | 128 + 32 + 8 |
| 18 | 00010010 | 16 + 2 |
| 13 | 00001101 | 8 + 4 + 1 |

So my address in binary is `11000000.10101000.00010010.00001101`.

## My network results (`ipconfig /all`)

| Item | Value | Meaning |
|---|---|---|
| Active adapter | Wi-Fi | Ethernet shows "media disconnected" (no cable) |
| IPv4 address | 192.168.18.13 | A private address inside my LAN |
| Subnet mask | 255.255.255.0 | The first three numbers identify the network (to study in Week 3) |
| Default gateway | 192.168.18.1 | My router |
| DHCP server | 192.168.18.1 | The router gives out addresses automatically |
| DNS server | 192.168.18.1 | The router handles my name lookups |
| Lease | 24 hours | My address is borrowed and may change |

## Commands I ran

| Command | Result | What I learned |
|---|---|---|
| `ping 127.0.0.1` | 0% loss, under 1 ms | My own network software works |
| `ping 192.168.18.1` | 25% loss, 2 to 16 ms | Even my own router loses a packet |
| `ping 8.8.8.8` | 0% loss, 77 to 312 ms | I have internet, but it is slow |
| `ping google.com` | 25% loss, one reply took 2000 ms | DNS worked, but the connection is unstable |
| `nslookup google.com` | Answer came from my router's DNS (192.168.18.1) | DNS turned the name into IP addresses |
| `tracert google.com` | 7 hops | Hop 1 is my router, hops 2 to 5 are private addresses inside my ISP, and hop 7 is Google |

**My conclusion:** the packet loss to my own router suggests the weak point is the **Wi-Fi link between my laptop and the router** (signal, distance or interference), not the internet beyond it. To test this, I will move closer to the router and ping again.

**How an analyst thinks:** test closer first, then further out, to find where a problem starts.

## Security link
- Every device on a network is a possible entry point.
- Public Wi-Fi is risky because I share the network with strangers.
- Attackers can fake IP and MAC addresses, which is why logs record both.

## Revision: Days 1 and 2
- **CIA triad:** Confidentiality (only authorized people can see the data), **Integrity** (data stays accurate and unaltered), **Availability** (systems and data are usable by all authorized users when needed).
- **Threat:** something that can cause harm. **Vulnerability:** a weakness.
- **RAM** loses its data when power is cut, so investigators capture it first. **Storage** keeps its data.
- A byte is exactly **8 bits**. Put the place values (128 64 32 16 8 4 2 1) above the bits and read straight down.
- `salary.pdf.exe` is dangerous because Windows reads only the last extension, so it runs as a program, and Windows hides known extensions by default.

## Mistakes I fixed today
- A network connects **devices**, not "data".
- DNS turns names into IPs, not binary.
- Availability is for **all** authorized users, not only the owner.
- I wrote one binary number with 9 digits. A byte is 8.
