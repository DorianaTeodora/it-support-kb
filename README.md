# IT Support Knowledge Base

This project documents typical IT support problems and shows how to diagnose and fix them step by step. The guides are based on a self-built network lab in Cisco Packet Tracer. Each guide follows the same structure: Problem, Possible Causes, Solution Step by Step, When to Escalate.

## Contents

- `kb/` – troubleshooting guides
- `images/` – screenshots

## Network Lab

![Network topology of the lab](images/topology.png)

The lab consists of a router (Cisco 2911), a switch (Cisco 2960), a server (DHCP + DNS), two PCs, a printer, and an access point with a laptop. The network is divided into four VLANs. The router connects the VLANs using subinterfaces (router-on-a-stick). The DHCP server in the Infrastructure VLAN serves all VLANs through a DHCP relay (`ip helper-address`).

### VLAN Plan

| VLAN | Name | Network | Gateway | Devices |
|---|---|---|---|---|
| 10 | Infrastructure | 192.168.1.0/24 | 192.168.1.1 | Server (192.168.1.10), Printer (192.168.1.50, static) |
| 20 | Administration | 192.168.20.0/24 | 192.168.20.1 | PC2 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 | PC0 |
| 40 | WLAN | 192.168.40.0/24 | 192.168.40.1 | AP1, Laptop1 |

### Tests

Routing between the VLANs was verified with `ping`:

| From | To | Result |
|---|---|---|
| PC0 (IT) | Gateway 192.168.30.1 | reachable |
| PC0 (IT) | Server 192.168.1.10 | reachable |
| PC2 (Administration) | PC0 (192.168.30.100) | reachable (TTL 127 = one router hop) |
| Laptop1 (WLAN) | PC2 (192.168.20.100) | reachable |

There are currently no access restrictions between the VLANs. Planned: securing the network with ACLs (access control lists) to isolate the VLANs from each other.

### Troubleshooting Approach

Diagnosis always goes from local to remote:

| Step | Command | Checks |
|---|---|---|
| 1 | `ipconfig /all` | Does the PC have an IP address, a gateway and a DNS server? |
| 2 | `ping` the gateway | Is the gateway reachable? |
| 3 | `ping 192.168.1.10` | Is the server reachable? |
| 4 | `nslookup www.firma.local` | Does name resolution (DNS) work? |

## Guides (Knowledge Base)

Nine faults are simulated in the lab, ordered from easy to hard. Each one is reproduced, diagnosed and fixed. The first two guides were created in an earlier stage of the lab (flat network 192.168.1.0/24).

| # | Fault | Difficulty | Skills | Status |
|---|---|---|---|---|
| 1 | [No IP address from the DHCP server](kb/no-internet-dhcp.md) | Easy | `ipconfig`, DHCP | Done |
| 2 | [Names are not resolved (DNS)](kb/no-internet-dns.md) | Easy | `nslookup`, DNS | Done |
| 3 | [Port shut down](kb/port-shut-down.md) | Easy | link status, `shutdown` | Done |
| 4 | [Printer not reachable](kb/printer-not-reachable.md) | Medium | wrong IP address, `ping` | Done |
| 5 | [PC in the wrong VLAN](kb/pc-in-wrong-vlan.md) | Medium | VLANs, access ports | Done |
| 6 | [WLAN does not connect](kb/wlan-does-not-connect.md) | Medium | Wi-Fi password, access point | Done |
| 7 | [No DHCP in one VLAN](kb/no-dhcp-in-one-vlan.md) | Hard | DHCP relay, router | Done |
| 8 | [Wrong default gateway](kb/wrong-default-gateway.md) | Hard | gateway, different networks | Done |
| 9 | [Trunk port misconfigured](kb/trunk-port-misconfigured.md) | Hard | trunk, 802.1Q | Done |
