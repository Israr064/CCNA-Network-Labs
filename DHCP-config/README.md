
# Configure DHCPv4 – Cisco Packet Tracer

## Project Overview

This project demonstrates the configuration of **DHCPv4 (Dynamic Host Configuration Protocol)** in a Cisco Packet Tracer network.

The lab focuses on configuring a Cisco router as a DHCP server, implementing DHCP relay agents, and configuring a router interface as a DHCP client.

The main goal is to provide automatic IP addressing to end devices across multiple LAN networks.

## Objectives

- Configure a router as a DHCPv4 server.
- Exclude reserved IP addresses from DHCP pools.
- Create and configure DHCP address pools.
- Configure DHCP Relay using `ip helper-address`.
- Configure a router interface as a DHCP client.
- Verify DHCP bindings and network connectivity.

## Network Topology

The network consists of three routers:

- **R1:** LAN gateway and DHCP relay agent.
- **R2:** Central DHCP server and DHCP client.
- **R3:** LAN gateway and DHCP relay agent.
- **PC1 and PC2:** DHCP clients.
- **DNS Server:** Provides DNS services.

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1 | S0/0/0 | 10.1.1.1 | 255.255.255.252 |
| R2 | G0/0 | 192.168.20.1 | 255.255.255.0 |
| R2 | G0/1 | DHCP Assigned | DHCP Assigned |
| R2 | S0/0/0 | 10.1.1.2 | 255.255.255.252 |
| R2 | S0/0/1 | 10.2.2.2 | 255.255.255.252 |
| R3 | G0/0 | 192.168.30.1 | 255.255.255.0 |
| R3 | S0/0/1 | 10.2.2.1 | 255.255.255.252 |
| DNS Server | NIC | 192.168.20.254 | 255.255.255.0 |

## Part 1: Configure R2 as a DHCP Server

### Step 1: Exclude Reserved IP Addresses

```bash
R2(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.10
```

### Step 2: Create DHCP Pool for R1 LAN

```bash
R2(config)# ip dhcp pool R1-LAN
R2(dhcp-config)# network 192.168.10.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.10.1
R2(dhcp-config)# dns-server 192.168.20.254
```

### Step 3: Create DHCP Pool for R3 LAN

```bash
R2(config)# ip dhcp pool R3-LAN
R2(dhcp-config)# network 192.168.30.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.30.1
R2(dhcp-config)# dns-server 192.168.20.254
```

## Part 2: Configure DHCP Relay

DHCP Relay allows clients in different networks to communicate with a DHCP server located on another network.

### Step 1: Configure R1

```bash
R1(config)# interface g0/0
R1(config-if)# ip helper-address 10.1.1.2
```

### Step 2: Configure R3

```bash
R3(config)# interface g0/0
R3(config-if)# ip helper-address 10.2.2.2
```

## Part 3: Configure R2 as a DHCP Client

Configure R2's Gigabit Ethernet 0/1 interface to receive its IP address dynamically from the ISP router.

```bash
R2(config)# interface g0/1
R2(config-if)# ip address dhcp
R2(config-if)# no shutdown
```

## Part 4: Verification and Connectivity

### Step 1: Verify DHCP Bindings

On R2, execute:

```bash
R2# show ip dhcp binding
```

This command displays the IP addresses assigned to DHCP clients.

### Step 2: Verify Interface Configuration

```bash
R2# show ip interface brief
```

Check that R2's G0/1 interface has received an IP address through DHCP.

### Step 3: Test Network Connectivity

- Verify that PC1 and PC2 receive IP addresses automatically.
- Check the assigned IP address, subnet mask, and default gateway.
- Ping between PC1 and PC2.
- Verify connectivity with other network devices.

## Key Commands Learned

| Command | Purpose |
|---|---|
| `ip dhcp excluded-address` | Reserves IP addresses |
| `ip dhcp pool` | Creates a DHCP pool |
| `network` | Defines the DHCP network |
| `default-router` | Specifies the default gateway |
| `dns-server` | Specifies the DNS server |
| `ip helper-address` | Forwards DHCP requests to another network |
| `ip address dhcp` | Obtains an IP address dynamically |
| `show ip dhcp binding` | Displays DHCP leases |
| `show ip interface brief` | Checks interface status and IP addresses |

## Conclusion

Successfully configured DHCPv4 services in a multi-router network using Cisco Packet Tracer.

This lab provided practical experience with DHCP server configuration, DHCP relay agents, dynamic IP addressing, and network connectivity verification.

---

**Tools Used:** Cisco Packet Tracer  
**Technology:** DHCPv4, DHCP Relay, IPv4 Networking  
**Platform:** Cisco Networking Academy
