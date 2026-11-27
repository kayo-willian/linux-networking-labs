# Linux Networking Labs

<div align="center">

[![Leia em português](https://img.shields.io/badge/LEIA%20EM%20PORTUGU%C3%8AS-009C3B?style=for-the-badge)](pt-BR/README.md)
[![Technical documentation](https://img.shields.io/badge/TECHNICAL%20DOCS-1E293B?style=for-the-badge)](docs/README.md)

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-2563EB?style=flat-square)
![NetworkManager](https://img.shields.io/badge/NetworkManager-475569?style=flat-square)
[![License MIT](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)](LICENSE)

**Real Linux hosts, real terminal output, evidence-driven networking.**

</div>

A growing collection of hands-on networking labs exploring real Linux
systems, moving from the simulated environments of Cisco Packet Tracer to
actual network configuration on Linux.

Each lab documents the commands run, the real output collected, the
problems I ran into along the way, and what I actually learned from
solving them, not just the final result.

## Labs

| Lab | What the record covers |
| --- | --- |
| [01 · Linux network discovery](docs/labs/01-own-network-recon/README.md) | Read a wired Ubuntu host's interface, DHCP route, neighbor cache and local DNS resolver. |
| [02 · Realtek USB Wi-Fi troubleshooting](docs/labs/02-wi-fi-troubleshooting/README.md) | Follow the association failure, DKMS build errors and driver replacement, then see how disconnecting Ethernet isolated the Wi-Fi test. |

## Technical scope

| Area | Recorded evidence |
| --- | --- |
| Interfaces and addressing | Interface state, IPv4/IPv6 addresses, DHCP |
| Routing and neighbor discovery | Default gateway, route metrics, ARP/NDP entries |
| Name resolution | Local DNS stub configuration and DNS connectivity checks |
| Wireless troubleshooting | USB identification, NetworkManager logs, kernel module identification and DKMS |
| Validation | Driver change, association, DHCP, routing and Ethernet isolation |

## Documentation

- [Technical documentation index](docs/README.md)
- [Portuguese documentation index](pt-BR/docs/README.md)
- [Related Packet Tracer labs](https://github.com/kayo-willian/packet-tracer-labs)

The numbered labs are under `docs/labs/`; complete Brazilian Portuguese counterparts are under `pt-BR/docs/laboratorios/`. Each language links to the other. Terminal transcripts, errors and recorded outcomes are preserved; these are historical observations, not newly executed tests or universal compatibility guarantees.

## Development credits

For Lab 02, ChatGPT (GPT-5.6 Luna) assisted with interpreting command output and NetworkManager logs, forming hypotheses about association failures, identifying the driver issue, working through the DKMS installation and its errors, reviewing the Ethernet isolation test and organizing the write-up. I ran and validated the commands on my own Ubuntu machine.

## License

[MIT](LICENSE).
