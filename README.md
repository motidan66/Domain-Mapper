
# Checker

Controlled attack simulation and logging script in Bash built for the SOC Analyst (NX220) final project at Cyberium Simulator.

## What It Does

- Scans a target lab network range and lists discovered live hosts.
- Lets the user select a target host and attack module—or pick randomly—with validation and error handling.
- Supports three attack modules:
  - SYN Flood (DoS) via `hping3`
  - ARP Poisoning (MITM) via `arpspoof` (restoring/disabling IP forwarding and re-arping on cleanup)
  - Ping Flood (DoS) via `hping3`
- Logs each run to `/var/log` (`syn.log`, `ping.log`, etc.) with attack type, timestamp, target IP, and tool output, and offers an option to view the log.

## Tools & Stack

- Bash
- Nmap
- hping3
- arpspoof

## Usage

bash
sudo ./checker.sh

Provide the lab subnet, choose or randomize the host and attack type, and optionally inspect the generated log.

Project Report & Scope
Full write-up and sanitized screenshots: Checker.pdf (script access per repo/course rules).

Intended strictly for authorized, isolated lab networks to test SOC detection and logging.
