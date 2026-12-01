# SSH Configuration Lab: SW2 Console and Remote Access

A Cisco IOS lab covering initial switch setup, console line security, and SSH-only remote access restricted to a single host.

## Scenario

SW2 has been newly added to the network but has not yet been configured.

## Tasks

### 1. Initial configuration (via Laptop1 console connection to SW2)

| Setting | Value |
|---|---|
| Host name | SW2 |
| Enable secret | ccna |
| Username / password | jeremy / ccna |
| VLAN 1 SVI | 192.168.2.253/24 |
| Default gateway | R2 |

### 2. Console line security

| Setting | Value |
|---|---|
| Authentication | Local user |
| Exec timeout | 5 minutes |

### 3. Remote access via SSH

| Setting | Value |
|---|---|
| Domain name | jeremysitlab.com |
| RSA key size | 2048 bits |
| Authentication | Local user |
| Exec timeout | 5 minutes |
| Protocols | SSH only |
| Access restriction | PC1 only |

## Configuration

```
! ---- Task 1: Initial configuration ----
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# enable secret ccna
SW2(config)# username jeremy secret ccna
SW2(config)# interface vlan 1
SW2(config-if)# ip address 192.168.2.253 255.255.255.0
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# ip default-gateway <R2-IP-ADDRESS>

! ---- Task 2: Console line security ----
SW2(config)# line console 0
SW2(config-line)# login local
SW2(config-line)# exec-timeout 5 0
SW2(config-line)# exit

! ---- Task 3: SSH ----
SW2(config)# ip domain-name jeremysitlab.com
SW2(config)# crypto key generate rsa modulus 2048
SW2(config)# ip ssh version 2

! Limit access to PC1 only
SW2(config)# ip access-list standard SSH-PC1-ONLY
SW2(config-std-nacl)# permit host <PC1-IP-ADDRESS>
SW2(config-std-nacl)# exit

SW2(config)# line vty 0 15
SW2(config-line)# login local
SW2(config-line)# transport input ssh
SW2(config-line)# exec-timeout 5 0
SW2(config-line)# access-class SSH-PC1-ONLY in
SW2(config-line)# end

SW2# write memory
```

> Replace `<R2-IP-ADDRESS>` with R2's address on the 192.168.2.0/24 network and `<PC1-IP-ADDRESS>` with PC1's IP address from your topology.

## Verification

```
SW2# show running-config
SW2# show ip ssh
SW2# show ssh
SW2# show ip access-lists
SW2# show interfaces vlan 1
```

From PC1:

```
PC1> ssh -l jeremy 192.168.2.253
```

## Key Concepts

- `login local` makes the line authenticate against the local username database.
- `transport input ssh` disables Telnet on the VTY lines.
- SSH requires a hostname, a domain name and an RSA key pair.
- `access-class` applies an ACL to VTY lines to restrict who can connect.
- `exec-timeout 5 0` logs out idle sessions after 5 minutes.

## Tools

- Cisco Packet Tracer
