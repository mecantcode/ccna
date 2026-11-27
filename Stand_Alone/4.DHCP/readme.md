# Lab 4 – Router-Based DHCP Services & DHCP Relay

## Objective

Configure R2 as a central DHCP server providing automatic IP addressing to two separate LANs. R1 acts as a DHCP Relay Agent, forwarding DHCP requests from PC1 to R2 using the `ip helper-address` command.

Both PCs automatically receive their IP addresses, subnet masks, default gateways, DNS settings and domain name.

R1 also obtains its transit interface address dynamically from R2 using DHCP client configuration.

## Topology

lab4_dhcp.png

## IP Addressing

| Network        | IP Address     |
|----------------|----------------|
| LAN 1          | 192.168.1.0/24 |
| LAN 2          | 192.168.2.0/24 |
| Router Transit | 203.0.113.0/30 |

**Transit Interfaces:**
- R2: `203.0.113.1`
- R1: `203.0.113.2`

## DHCP Configuration

Configured three DHCP pools on R2:

| Setting          | POOL1          | POOL2          | POOL3          |
|------------------|----------------|----------------|----------------|
| Network          | 192.168.1.0/24 | 192.168.2.0/24 | 203.0.113.0/30 |
| Default Gateway  | 192.168.1.1    | 192.168.2.1    | —              |
| Excluded Address | .1–.10         | .1–.10         | .1             |
| DNS Server       | 8.8.8.8        | 8.8.8.8        | —              | 
| Domain Name      | ccna.com       | ccna.com       | —              |

## Implementation

- Configured three DHCP pools on R2.
- Excluded infrastructure addresses from DHCP allocation.
- Configured default gateways, DNS and domain name options.
- Configured R1's G0/0 interface as a DHCP client to obtain its IP address dynamically from R2.
- Configured R1 as a DHCP Relay Agent using `ip helper-address`.
- Configured static routing between R1 and R2 to establish network reachability.
- Configured both PCs to obtain their network settings automatically through DHCP.

## Verification & Testing

- Verified automatic IP address allocation on both PCs.
- Checked DHCP bindings on R2.
- Verified subnet masks, default gateways and DNS settings.
- Tested connectivity between network devices.
- Confirmed DHCP relay functionality across different networks.

## Troubleshooting

During testing, PC1 initially failed to obtain an IP address.

The issue was traced to missing routing information for R1's LAN (`192.168.1.0/24`) on R2.

Although the DHCP pools and relay configuration were correct, R2 lacked a route back to PC1's network. After correcting the routing configuration, DHCP allocation worked successfully.

## Key Learning

This lab demonstrated the three DHCP roles: DHCP Server, DHCP Relay Agent and DHCP Client.

DHCP Discover messages are broadcasts and are not forwarded by routers by default. The `ip helper-address` command allows a router to relay DHCP requests to a DHCP server on another network.

This lab demonstrated the importance of correct routing and return-path connectivity, ensuring that DHCP requests and responses can successfully travel between different networks.
