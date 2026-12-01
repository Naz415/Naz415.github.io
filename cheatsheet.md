---
layout: page
title: Cisco IOS cheat sheet
permalink: /cheatsheet/
---
A quick reference for the Cisco IOS commands used across the Packet Tracer labs, in the order you type them. Prompts show which mode you need to be in.

## The mode ladder

| Prompt | Mode | Get there with |
|---|---|---|
| `Switch>` | User EXEC | where you start |
| `Switch#` | Privileged EXEC | `enable` |
| `Switch(config)#` | Global config | `configure terminal` |
| `Switch(config-if)#` | Interface config | `interface vlan 1` |
| `Switch(config-line)#` | Line config | `line console 0` |

`exit` goes back one level. `end` (or Ctrl+Z) goes straight to `#`. `do show run` runs a `#` command from inside config mode.

## Identity and passwords (global config)

```
hostname S1
banner motd #Authorized access only#
enable secret class
line console 0
 password cisco
 login
line vty 0 15
 password cisco
 login
service password-encryption
```

`enable secret` is hashed and wins over `enable password`. `login` is what turns a line password on. `service password-encryption` is type 7: it hides, it doesn't protect.

## Switch management address

```
interface vlan 1
 ip address 10.10.20.2 255.255.255.0
 no shutdown
exit
ip default-gateway 10.10.20.1
```

Vlan1 starts administratively down. The gateway is global, takes no mask, and must be on the same subnet as the switch.

## VLANs and trunking

```
vlan 10
 name Sales
exit
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit
interface GigabitEthernet0/1
 switchport mode trunk
```

An access port carries one VLAN down to an end device; a trunk carries many VLANs between switches. `switchport mode access` pins a port to its device VLAN; `switchport mode trunk` turns an uplink into a VLAN highway. Name a VLAN in global config with `vlan <id>`.

## Router interface

```
interface g0/0/0
 description Link to S1
 ip address 10.10.20.1 255.255.255.0
 no shutdown
```

Router ports start shut down; switch ports start up. Routers don't use `ip default-gateway`.

## Static routing

```
ip route 192.168.2.0 255.255.255.0 10.0.0.2
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

A static route is `ip route <destination> <mask> <next-hop>` — you tell the router where to send traffic for a network it isn't directly connected to. The all-zeros route (`0.0.0.0 0.0.0.0`) is the default route, the gateway of last resort for anything a more specific route doesn't match. When two routes match, the longest prefix wins.

## IPv6 addressing

```
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address 2001:db8:1:1::1/64
 ipv6 address fe80::1 link-local
 no shutdown
```

`ipv6 unicast-routing` turns on IPv6 routing — it's off by default. Each interface takes two addresses: a global one (the routable `2001:db8` address) and a link-local `fe80::` address, which is the gateway hosts point at. Watch out: a mistyped IPv6 address is *added*, not replaced — clear the bad one with `no ipv6 address <address>`.

## Check and save

```
show ip interface brief
show running-config
copy running-config startup-config
show startup-config
reload
```

`show ip interface brief` is the one-line table (Status / Protocol). `show interfaces` is the long report. "startup-config is not present" means you never saved.

## Testing connectivity

```
ping 192.168.0.1
ping 2001:db8:1:1::1
show ipv6 interface brief
```

`ping` proves reachability end to end, for both IPv4 and IPv6. `show ipv6 interface brief` is the IPv6 version of the status table; `up/up` means the interface and its protocol are both ready.

## The errors

| Message | Means |
|---|---|
| `% Invalid input detected at '^' marker.` | wrong mode, or a typo at the `^` |
| `% Incomplete command.` | the command needs more words |
| `% Ambiguous command:` | your abbreviation matches more than one command |
| `% Bad secrets` | wrong enable secret three times |
