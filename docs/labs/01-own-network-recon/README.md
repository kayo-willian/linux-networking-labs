# Lab 01 · Linux network discovery

[Português (Brasil)](../../../pt-BR/docs/laboratorios/01-descoberta-de-rede/README.md) · [Lab index](../../README.md) · [Home](../../../README.md) · [Next lab](../02-wi-fi-troubleshooting/README.md)

## Objective
Learn to "read" the network configuration of my own Ubuntu machine using
terminal commands, without changing anything yet, just observing and
understanding what's already there. This is the first step before
configuring anything on a real Linux system, and a companion to the
Packet Tracer labs, this time on a real machine instead of a simulator.

## Environment
- Machine: Ubuntu, user `kayo`
- Interface: `enp2s0` (wired, ethernet), managed by `netplan`
- Network: `192.168.1.0/24` (home network)

## Commands run

### `ip addr show`
Lists all network interfaces on the machine and their assigned addresses.

```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:e0:4c:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    altname enxXXXXXXXXXXXX
    inet 192.168.1.230/24 brd 192.168.1.255 scope global dynamic noprefixroute enp2s0
       valid_lft 81216sec preferred_lft 81216sec
    inet6 2xxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx/64 scope global dynamic noprefixroute
       valid_lft 259028sec preferred_lft 172628sec
    inet6 fe80::xxxx:xxxx:xxxx:xxxx/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

**Observation:** `lo` is the loopback interface, every machine has one, it's
not a physical card, it just talks to itself (`127.0.0.1`). The real
interface here is `enp2s0`, with IP `192.168.1.230/24`, marked `dynamic`,
meaning it came from DHCP, same idea as the PCs in Packet Tracer getting
their address automatically from the router. There's also an IPv6 address
assigned automatically, which never came up in the Packet Tracer labs.

I'd use this command when I need to quickly check what IP a machine
currently has and which interface it's using.

### `ip route show`
Shows the machine's routing table, including the default gateway.

```
default via 192.168.1.1 dev enp2s0 proto dhcp src 192.168.1.230 metric 100
192.168.1.0/24 dev enp2s0 proto kernel scope link src 192.168.1.230 metric 100
```

**Observation:** The `default via 192.168.1.1` line is the equivalent of
the gateway I used to configure manually on PCs in Packet Tracer, except
here it also came from DHCP (`proto dhcp`). This is the Linux version of
`show ip route` on the Cisco routers, just from a host's point of view
instead of a router's.

I'd use this command when I need to confirm what gateway a machine is
using, or troubleshoot why it can't reach outside its own network.

### `ip neigh show`
Shows cached IPv4 (ARP) and IPv6 (NDP) neighbor entries for devices on
the local network. Hardware identifiers in the captured output are partially masked.

```
192.168.1.1 dev enp2s0 lladdr 48:ed:e6:xx:xx:xx STALE
192.168.1.37 dev enp2s0 lladdr 4c:57:39:xx:xx:xx STALE
fe80::xxxx:xxxx:xxxx:xxxx dev enp2s0 lladdr 48:ed:e6:xx:xx:xx router REACHABLE
```

**Observation:** This is exactly the ARP table concept from the network
labs, IP addresses mapped to MAC addresses. `192.168.1.1` is the router
(marked as `router` on the IPv6 line), `192.168.1.37` is some other device
on the LAN. `STALE` means the entry is still cached but hasn't been
confirmed recently, not necessarily a problem.

I'd use this command when I need to check if a machine has already
discovered another device on the same network, or to grab a device's MAC
address without opening its settings.

### `cat /etc/resolv.conf`
Shows which DNS server the machine is configured to use.

```
nameserver 127.0.0.53
options edns0 trust-ad
search home
```

**Observation:** This one confused me at first, `127.0.0.53` isn't a remote
DNS server, it's a local stub resolver managed by `systemd-resolved`. My
actual upstream DNS (probably assigned by the router through DHCP) is
hidden behind it. To see the real DNS server I'd need to run
`resolvectl status` instead, which the file itself mentions.

I'd use this command when I want to check DNS configuration, but now I
know that on modern Ubuntu I might need `resolvectl status` to get the
real answer.

### `hostname -i` and `hostname -I`

The transcript records the lowercase `-i` lookup, which resolves the hostname. Uppercase `-I` lists configured addresses.

```
kayo@ubuntu:~$ hostname -l
hostname: invalid option -- 'l'
Usage: hostname [-b] {hostname|-F file} ...
```

I typed `-l` by mistake (lowercase L instead of uppercase i). Ran
`hostname -i` instead:

```
kayo@ubuntu:~$ hostname -i
192.168.1.230
```

**Observation:** In this session the result matched the IP shown by `ip addr show`.
For scripts or quick checks, remember that `hostname -i` resolves the hostname,
whereas `hostname -I` lists configured addresses.

### `nmcli device status`
Shows the status of each network interface in a friendlier, more
summarized view than `ip addr`.

```
DEVICE  TYPE      STATE                   CONNECTION
enp2s0  ethernet  conectado               netplan-enp2s0
lo      loopback  connected (externally)  lo
```

**Observation:** Confirms `enp2s0` is connected and managed by a
`netplan` connection profile. This is the tool I'd reach for first if I
just wanted a quick "is this interface up and connected" answer, without
reading through the full `ip addr` output.

## Problem found and how I solved it
The only hiccup was typing `hostname -l` (lowercase L) instead of
`hostname -I` (uppercase i), which threw an "invalid option" error and
printed the full usage help for the command. Not a real networking
problem, just a typo, but it's a good reminder that Linux flags are
case-sensitive: `-i` and `-I` do different things (`-i` resolves the hostname,
`-I` lists configured addresses). Running `hostname -i` worked and returned the
expected address.

## What I learned
- `ip addr show`, `ip route show`, and `ip neigh show` map directly to
  concepts already learned in the Packet Tracer labs: interface
  addressing, the default gateway, and the ARP table, just seen from a
  real host instead of a simulated router or PC.
- DNS on modern Ubuntu isn't as simple as reading one file: `/etc/resolv.conf`
  usually just points to a local stub resolver (`127.0.0.53`) managed by
  `systemd-resolved`, and the actual upstream DNS server needs
  `resolvectl status` to see.
- `nmcli device status` is a faster way to check if an interface is up
  and connected, without parsing the full `ip addr` output.
- Command flags are case-sensitive, `hostname -i` and `hostname -I` are
  not the same thing.

## Technical note and record limits

This is a historical observation record, not a new test. `ip neigh show` displays IPv4 (ARP) and IPv6 (NDP) neighbors. The result of `hostname -i` depends on hostname resolution; it is not a substitute for listing interface addresses. No `resolvectl status` output was recorded in this session.

[Lab index](../../README.md) · [Home](../../../README.md) · [Next lab](../02-wi-fi-troubleshooting/README.md)
