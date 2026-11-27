# Linux Networking Labs

A growing collection of hands-on networking labs exploring real Linux
systems, moving from the simulated environments of Cisco Packet Tracer to
actual network configuration on Linux.

Each lab documents the commands run, the real output collected, the
problems I ran into along the way, and what I actually learned from
solving them, not just the final result.

## Labs

| Lab | What the record covers |
| --- | --- |
| [01 · Linux network discovery](01-own-network-recon/README.md) | Read a wired Ubuntu host's interface, DHCP route, neighbor cache and local DNS resolver. |
| [02 · Realtek USB Wi-Fi troubleshooting](02-wi-fi-troubleshooting/README.md) | Follow the association failure, DKMS build errors and driver replacement, then see how disconnecting Ethernet isolated the Wi-Fi test. |

## Development credits

For Lab 02, ChatGPT (GPT-5.6 Luna) assisted with interpreting command output and NetworkManager logs, forming hypotheses about association failures, identifying the driver issue, working through the DKMS installation and its errors, reviewing the Ethernet isolation test and organizing the write-up. I ran and validated the commands on my own Ubuntu machine.
