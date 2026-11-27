# Lab 02 · Linux Wi-Fi troubleshooting with the Realtek RTL8188FU (RTL8188FTV)

[Português (Brasil)](../../../pt-BR/docs/laboratorios/02-diagnostico-de-wi-fi/README.md) · [Lab index](../../README.md) · [Home](../../../README.md) · [Previous lab](../01-own-network-recon/README.md)

## Overview

This lab documents a real Wi-Fi troubleshooting case on Ubuntu, involving a Realtek RTL8188FTV USB adapter that was recognized by the system and could list available networks, but could not associate with any network. The case was resolved by identifying the generic driver in use (`rtl8xxxu`), building a chipset-specific driver (`rtl8188fu`) via DKMS, and validating connectivity in the recorded tests.

> **Privacy note:** all SSIDs, MAC addresses, IP addresses, passwords, UUIDs and other identifiers in this README have been sanitized. Values were replaced with fictitious examples, kept technically coherent with each other so the troubleshooting logic stays intact.
>
> Terminal command output below is shown as it actually appeared, including system messages in Portuguese (the OS locale used in the lab). The surrounding narrative and explanations are in English.

## Lab Objective

Diagnose and fix a Wi-Fi connection failure on a USB Realtek adapter running Ubuntu, determine whether the root cause was the driver, the NetworkManager configuration, credentials, or the network environment, and validate that Internet traffic in the recorded tests was flowing exclusively through the Wi-Fi interface.

## Environment

| Item | Detail |
|---|---|
| Operating system | Ubuntu (kernel `7.0.0-29-generic`) |
| Network manager | NetworkManager (`nmcli`) |
| Wi-Fi USB adapter | Realtek RTL8188FTV 802.11b/g/n 1T1R 2.4G (USB ID `0bda:f179`) |
| Ethernet interface | `enp2s0` |
| Wi-Fi interface | `wlan0` (renamed in this document, see note below) |
| Original driver | `rtl8xxxu` (generic, built into the kernel) |
| Final driver | `rtl8188fu` (built via DKMS) |
| Tools | `git`, `dkms`, `build-essential`, `linux-headers` |

> The interface's real name in the original environment followed the `wlx<MAC>` pattern, meaning it embedded the adapter's physical MAC address in the name itself. To avoid exposing that address, the interface was renamed to `wlan0` consistently throughout this document.

## Initial Problem

The USB adapter was correctly detected by the kernel, and the Wi-Fi interface could scan and list nearby networks normally. However, every connection attempt failed, including attempts against the home network and against a dedicated test network created specifically to isolate the problem.

This behavior is a classic Wi-Fi troubleshooting signal on Linux: **seeing a network is not the same as being able to associate with it**. The physical interface works (scanning works), but the authentication/association layer fails, which usually points to a driver or firmware issue rather than a user configuration mistake.

## Hardware Identification

```
$ lsusb

Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 002 Device 029: ID 05e3:0606 Genesys Logic, Inc. USB 2.0 Hub
Bus 002 Device 030: ID 0bda:f179 Realtek Semiconductor Corp. RTL8188FTV 802.11b/g/n 1T1R 2.4G WLAN Adapter
Bus 002 Device 031: ID 0a12:0001 Cambridge Silicon Radio, Ltd Bluetooth Dongle (HCI mode)
```

`lsusb` confirmed the adapter's exact chipset: Realtek RTL8188FTV (ID `0bda:f179`), essential for finding the correct driver later on.

## Network Interface Identification

```
$ ip link

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00

2: enp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 02:00:00:00:00:02 brd ff:ff:ff:ff:ff:ff

14: wlan0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DORMANT
    link/ether 02:00:00:00:00:01 brd ff:ff:ff:ff:ff:ff
```

The Wi-Fi interface (`wlan0`) showed as `UP`, but in a `DORMANT` state with no carrier (`NO-CARRIER`), meaning the physical link existed but there was no active association with any access point.

## NetworkManager Investigation

```
$ nmcli device status

DEVICE   TYPE      STATE                   CONNECTION
enp2s0   ethernet  connected               netplan-enp2s0
lo       loopback  connected (externally)  lo
wlan0    wifi      disconnected            --
```

```
$ nmcli device wifi list

IN-USE  BSSID              SSID              MODE   CHAN  RATE        SIGNAL
        02:AA:BB:CC:DD:01  HomeNetwork       Infra  4     130 Mbit/s  100
        02:AA:BB:CC:DD:02  NeighborNetwork1  Infra  7     130 Mbit/s  74
        02:AA:BB:CC:DD:03  --                Infra  4     130 Mbit/s  54
        02:AA:BB:CC:DD:04  NeighborNetwork2  Infra  4     130 Mbit/s  50
        02:AA:BB:CC:DD:05  NeighborNetwork3  Infra  1     1170 Mbit/s 47
        02:AA:BB:CC:DD:06  --                Infra  1     1170 Mbit/s 47
        02:AA:BB:CC:DD:07  NeighborNetwork4  Infra  7     270 Mbit/s  47
```

The scan confirmed the target network (`HomeNetwork`) was visible with maximum signal strength (100), making insufficient range or antenna issues less likely in this case, but not ruling them out by itself.

## Connection Attempts

The first direct attempt failed due to a missing security parameter:

```
$ nmcli device wifi connect "HomeNetwork" password "<REDACTED_WIFI_PASSWORD>"

Erro: 802-11-wireless-security.key-mgmt: propriedade está faltando.
```

The second approach was to create the connection profile manually, explicitly setting `key-mgmt` and the password:

```
$ nmcli connection add type wifi ifname wlan0 con-name "HomeNetwork" ssid "HomeNetwork"
$ nmcli connection modify "HomeNetwork" wifi-sec.key-mgmt wpa-psk
$ nmcli connection modify "HomeNetwork" wifi-sec.psk "<REDACTED_WIFI_PASSWORD>"
$ nmcli connection up "HomeNetwork"

Erro: Ativação da conexão falhou: Não foi possível encontrar a rede Wi-Fi
Dica: use "journalctl -xe NM_CONNECTION=<uuid> + NM_DEVICE=wlan0" para obter mais detalhes.
```

To rule out a credentials issue, a personal test network (`TestHotspot`) was created and used as a control:

```
$ nmcli device wifi connect "TestHotspot" password "<EXAMPLE_WIFI_PASSWORD>" ifname wlan0

Erro: nenhuma rede com SSID "TestHotspot" foi encontrada.
```

```
$ nmcli connection add type wifi ifname wlan0 con-name "TestHotspot" ssid "TestHotspot"
$ nmcli connection modify "TestHotspot" wifi-sec.key-mgmt wpa-psk
$ nmcli connection modify "TestHotspot" wifi-sec.psk "<EXAMPLE_WIFI_PASSWORD>"
$ nmcli connection modify "TestHotspot" 802-11-wireless.bssid "02:AA:BB:CC:DD:10"
$ nmcli connection up "TestHotspot"

Erro: Ativação da conexão falhou: Não foi possível encontrar a rede Wi-Fi
```

The same error repeated even against a test network fully controlled by me, which made a wrong password/network configuration less likely and pointed to a lower-level issue in the stack (driver/firmware).

## BSSID Investigation

To eliminate the hypothesis of ambiguity between multiple access points sharing the same SSID, the connection was pinned to a specific BSSID:

```
$ nmcli connection modify "HomeNetwork" 802-11-wireless.bssid "02:AA:BB:CC:DD:01"
$ nmcli connection up "HomeNetwork"

Erro: Ativação da conexão falhou: Não foi possível encontrar a rede Wi-Fi
```

The error persisted identically even when pinned to the exact BSSID, which made AP roaming/ambiguity less likely as the cause and reinforced the hypothesis of a driver-level authentication/association failure.

## NetworkManager Logs

```
$ sudo journalctl -u NetworkManager -b --no-pager | tail -100

device (wlan0): Activation: (wifi) access point 'HomeNetwork' has security, but secrets are required.
device (wlan0): state change: config -> need-auth
device (wlan0): Activation: (wifi) connection 'HomeNetwork' has security, and secrets exist. No new secrets needed.
Config: added 'key_mgmt' value 'WPA-PSK WPA-PSK-SHA256 FT-PSK SAE FT-SAE'
Config: added 'psk' value '<hidden>'
device (wlan0): supplicant interface state: disconnected -> authenticating
device (wlan0): supplicant interface state: authenticating -> disconnected
device (wlan0): supplicant interface state: disconnected -> scanning
device (wlan0): supplicant interface state: scanning -> authenticating
device (wlan0): supplicant interface state: authenticating -> disconnected
...
device (wlan0): Activation: (wifi) association took too long, failing activation
device (wlan0): state change: config -> failed (reason 'ssid-not-found')
device (wlan0): Activation: failed for connection 'HomeNetwork'
device (wlan0): state change: failed -> disconnected
```

The pattern repeated cyclically: `disconnected → scanning → authenticating → disconnected`, never advancing to `configuring`/`ip-config`, until it hit the timeout and failed with reason `ssid-not-found`. This is the key symptom: the supplicant recognizes the network during scanning, but never completes the authentication handshake, a behavior typical of a driver with partial chipset support.

## Driver Identification

```
$ sudo ethtool -i wlan0

driver: rtl8xxxu
version: 7.0.0-29-generic
firmware-version: N/A
bus-info: 2-1.6.2:1.0
supports-statistics: yes
```

The active driver was `rtl8xxxu`, a generic driver built into the kernel for several Realtek chipsets. It recognized the hardware and allowed scanning; the diagnosis indicated incomplete support for the RTL8188FTV in this environment, explaining the recurring association failure.

## Kernel Identification

```
$ uname -r

7.0.0-29-generic
```

Identifying the running kernel matters because DKMS builds the module specifically against the headers of the active version. A module built for a different kernel will not load.

## Module Investigation

```
$ lsmod | grep -E 'rtl8xxxu|rtl8188fu|r8188eu'

rtl8xxxu    315392  0
mac80211   1933312  1 rtl8xxxu
cfg80211   1536000  2 mac80211,rtl8xxxu
```

Confirmed that of the three checked drivers only `rtl8xxxu` was loaded. This output does not establish whether alternative modules (`rtl8188fu`, `r8188eu`) were available but unloaded.

## Driver Installation

```
$ apt policy rtl8188fu-dkms

Nota: Não é possível encontrar o pacote rtl8188fu-dkms
```

The package `rtl8188fu-dkms` was not found in the Ubuntu repositories configured on the test host, so the replacement driver was built manually via DKMS from source.

```
$ sudo apt update
$ sudo apt install -y git dkms build-essential linux-headers-$(uname -r)

git já é a versão mais nova (1:2.53.0-1ubuntu1).
dkms já é a versão mais nova (3.2.2-1ubuntu1).
build-essential já é a versão mais nova (12.12ubuntu2.26.04.2).
linux-headers-7.0.0-29-generic já é a versão mais nova (7.0.0-29.29).
Resumo: Atualizando: 0, Instalando: 0, Removendo: 0, Não atualizando: 4
```

All required dependencies (`git`, `dkms`, `build-essential`, headers for the active kernel) were already present on the system.

## Driver Source

The driver was obtained from the **rtl8188fu** open-source project (kelebek333), maintained specifically for the RTL8188FU/RTL8188FTV chipset.

```
$ git clone https://github.com/kelebek333/rtl8188fu.git

Cloning into 'rtl8188fu'...
Receiving objects: 100% (997/997), 9.21 MiB
Resolving deltas: 100% (512/512), done.
```

## DKMS

**DKMS (Dynamic Kernel Module Support)** is a framework that automates rebuilding third-party kernel modules whenever the kernel is updated, avoiding the need to manually recompile the driver on every new kernel version.

The process took a few attempts before working correctly (see [Errors Encountered](#errors-encountered)):

```
$ cd rtl8188fu
$ sudo dkms status

rtl8188fu/1.0: added
```

```
$ sudo dkms build rtl8188fu/1.0

Sign command: /usr/bin/kmodsign
Signing key: /var/lib/shim-signed/mok/MOK.priv
Public certificate (MOK): /var/lib/shim-signed/mok/MOK.der
Building module(s).................................. done.
Signing module /var/lib/dkms/rtl8188fu/1.0/build/rtl8188fu.ko
```

```
$ sudo dkms install rtl8188fu/1.0

Installing /lib/modules/7.0.0-29-generic/updates/dkms/rtl8188fu.ko.zst
Running depmod.... done.
```

```
$ sudo dkms status

rtl8188fu/1.0, 7.0.0-29-generic, x86_64: installed
```

## Errors Encountered

The troubleshooting wasn't linear, and the errors below are part of the real process:

| Error | Cause | Resolution |
|---|---|---|
| `sudo: './dkms-install.sh': command not found` | The project doesn't ship an install script by that name | Use the standard `dkms` workflow directly (`dkms install`) |
| `Error! Could not find module source directory` | `dkms install ./rtl8188fu` was run from inside the module's own directory, producing an invalid relative path | Go back to the home directory (`cd ~`) and reference `./rtl8188fu` from there |
| Build interrupted with `Ctrl+C` (`^C`) | Manual interruption during the initial build | Needed to check the state with `dkms status` before retrying |
| `Error! DKMS tree already contains: rtl8188fu/1.0` | A new `dkms install` attempt after the module was already registered (even though the previous build had been interrupted) | Check the actual state with `dkms status` instead of reinstalling from scratch |
| `added` state (not `built`/`installed`) in `dkms status` | Module registration happens before compilation; the interruption left the module "registered but not built" | Explicitly run `dkms build` and then `dkms install` for the already-registered module |

These errors are exactly why `dkms status` is a central tool: it shows precisely which stage of the lifecycle (`added` → `built` → `installed`) the module is in, allowing you to resume from the right point instead of starting over.

## Driver Replacement

With `rtl8188fu` built and installed, the generic `rtl8xxxu` driver was blacklisted to avoid a conflict between the two modules competing for the same hardware:

```
$ echo "blacklist rtl8xxxu" | sudo tee /etc/modprobe.d/rtl8xxxu.conf

blacklist rtl8xxxu
```

```
$ sudo update-initramfs -u

update-initramfs: Generating /boot/initrd.img-7.0.0-29-generic
```

```
$ sudo reboot
```

## Reboot and Validation

After the reboot, the driver active on the interface was `rtl8188fu`:

```
$ sudo ethtool -i wlan0

driver: rtl8188fu
version: 7.0.0-29-generic
firmware-version:
bus-info: 2-1.6.2:1.0
supports-statistics: no
```

## Wi-Fi Validation

```
$ nmcli device status

DEVICE  TYPE      STATE                   CONNECTION
enp2s0  ethernet  connected               netplan-enp2s0
wlan0   wifi      connected               HomeNetwork
lo      loopback  connected (externally)  lo
```

```
$ nmcli device wifi list

IN-USE  BSSID              SSID              MODE   CHAN  RATE        SIGNAL
   *    02:AA:BB:CC:DD:01  HomeNetwork       Infra  4     130 Mbit/s  94
        02:AA:BB:CC:DD:02  NeighborNetwork1  Infra  7     130 Mbit/s  84
        02:AA:BB:CC:DD:04  NeighborNetwork2  Infra  4     130 Mbit/s  50
```

With the new driver, the same network that consistently failed (`HomeNetwork`) associated and connected normally, with no change to the password, SSID, or NetworkManager configuration. This supports the diagnosis that the driver was responsible in the tested environment, rather than the network configuration.

## IP Configuration

```
$ ip addr show wlan0

2: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP
    link/ether 02:00:00:00:00:01 brd ff:ff:ff:ff:ff:ff
    inet 192.168.50.222/24 brd 192.168.50.255 scope global dynamic noprefixroute wlan0
       valid_lft 86123sec preferred_lft 86123sec
    inet6 <IPv6_REDACTED>/64 scope global temporary dynamic
    inet6 <IPv6_REDACTED>/64 scope global dynamic mngtmpaddr noprefixroute
    inet6 <IPv6_REDACTED>/64 scope link noprefixroute
```

The interface received an IPv4 address via DHCP normally (`192.168.50.222/24`). IPv6 addresses were omitted from this document for privacy.

## Routing Validation

```
$ ip route

default via 192.168.50.1 dev enp2s0 proto dhcp src 192.168.50.230 metric 100
default via 192.168.50.1 dev wlan0 proto dhcp src 192.168.50.222 metric 600
192.168.50.0/24 dev enp2s0 proto kernel scope link src 192.168.50.230 metric 100
192.168.50.0/24 dev wlan0 proto kernel scope link src 192.168.50.222 metric 600
```

With both interfaces active, there were two simultaneous default routes, with Ethernet prioritized by a lower metric (100 vs 600). This matters for the isolation test below: with Ethernet still connected, a working `ping` alone doesn't prove traffic is going through Wi-Fi.

## Connectivity Testing

```
$ ping -c 4 8.8.8.8

PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=109 time=72.3 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=109 time=179 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=109 time=95.0 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=109 time=73.8 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
```

```
$ ping -c 4 google.com

PING google.com (<IPv6_REDACTED>) 56 data bytes
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 43.929/44.369/44.747/0.304 ms
```

Direct IPv4 connectivity and DNS resolution confirmed. The IPv6 address returned by the `google.com` lookup was omitted for privacy.

## Ethernet Isolation Test

To validate that the recorded Internet test traffic was going through Wi-Fi, and not "hidden" behind Ethernet (which had a lower metric and therefore priority), the Ethernet interface was manually disconnected:

```
$ nmcli device disconnect enp2s0

Dispositivo "enp2s0" desconectado com sucesso.
```

```
$ nmcli device status

DEVICE  TYPE      STATE                   CONNECTION
wlan0   wifi      connected               HomeNetwork
lo      loopback  connected (externally)  lo
enp2s0  ethernet  disconnected            --
```

```
$ ip route

default via 192.168.50.1 dev wlan0 proto dhcp src 192.168.50.222 metric 600
192.168.50.0/24 dev wlan0 proto kernel scope link src 192.168.50.222 metric 600
```

With Ethernet completely out of the picture, only the `wlan0` route remained:

```
$ ping -c 4 8.8.8.8

PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=109 time=106 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=109 time=73.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=109 time=72.6 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=109 time=72.9 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
```

```
$ ping -c 4 google.com

PING google.com (<IPv6_REDACTED>) 56 data bytes
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 45.409/45.924/46.136/0.300 ms
```

With Ethernet disconnected, IPv4 connectivity and DNS resolution continued to work, demonstrating that the recorded Internet test traffic was going **exclusively through Wi-Fi**, now running the `rtl8188fu` driver.

## Final Validation

| Test | Result |
|---|---|
| USB adapter detected | PASS |
| Wi-Fi interface detected | PASS |
| Networks detected | PASS |
| Initial connection (driver `rtl8xxxu`) | FAIL |
| Driver identified | PASS |
| Specific driver installed (`rtl8188fu` via DKMS) | PASS |
| `rtl8188fu` loaded | PASS |
| Wi-Fi connection | PASS |
| IPv4 address obtained | PASS |
| Default route through Wi-Fi | PASS |
| Internet connectivity | PASS |
| DNS resolution | PASS |
| Ethernet disconnected | PASS |
| Internet through Wi-Fi only | PASS |

## Troubleshooting Lessons

1. Hardware detection does not mean driver functionality.
2. Seeing a Wi-Fi network does not guarantee successful association.
3. Logs are essential for diagnosing NetworkManager issues; in this case `ssid-not-found` after a full scan was consistent with an authentication/association failure, but the message alone does not exclude signal or configuration problems.
4. Identifying the active kernel module (`ethtool -i`) is a critical early diagnostic step.
5. DKMS allows external kernel modules to be built and tracked for the currently running kernel.
6. A successful ping while Ethernet is connected does not prove Wi-Fi is carrying traffic; routing metrics can hide the real path.
7. Disconnecting Ethernet provides a stronger validation of Wi-Fi connectivity in the tested scenario.
8. Troubleshooting should be evidence-driven: pinning the BSSID, creating a controlled test network, and reading `dkms status` between attempts were all steps that helped narrow hypotheses one by one instead of guessing.

## Skills Demonstrated

- Linux troubleshooting
- NetworkManager
- `nmcli`
- `iproute2`
- `ethtool`
- `journalctl`
- Kernel modules
- DKMS
- Wi-Fi troubleshooting
- Driver management
- Routing
- Connectivity testing
- DNS testing
- Command-line troubleshooting

## Conclusion

The initial problem, a Wi-Fi adapter that was detected but unable to associate with any network, was resolved by correctly identifying the active driver (`rtl8xxxu`), replacing it with a chipset-specific driver (`rtl8188fu`, built via DKMS), and validating connectivity, including an isolation test that demonstrated the recorded Internet test traffic was flowing exclusively through the Wi-Fi interface. This case reinforces the importance of diagnosing at the right layer (the driver) instead of insisting on configuration tweaks when the symptoms (scanning works, association fails) already point elsewhere.

## Technical note and record limits

This is a historical record, not a compatibility guarantee for current kernels or other adapters. Strong signal, the `ssid-not-found` message, or a module appearing in `lsmod` do not independently establish the cause of a failure or the availability of other modules. The conclusion rests on the evidence sequence in this case, particularly driver replacement and the isolation test. The blacklist, initramfs update and reboot commands change the host; check compatibility and keep an alternative access path before repeating them. The external driver's security and future compatibility were not assessed in this record.

[Development credits](../../../README.md#development-credits) · [Lab index](../../README.md) · [Home](../../../README.md) · [Previous lab](../01-own-network-recon/README.md)
