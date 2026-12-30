### Domain-Mapper

# Domain-Mapper

Automated Active Directory network mapping, enumeration, and assessment workflow built for the Network Security (ZX305) final project at Cyberium Simulator.

## What It Does

- Validates target network input, domain name, optional AD credentials, wordlist selection (with `rockyou.txt` fallback), and operation level (`Basic`, `Intermediate`, `Advanced`), where each higher level includes lower-level checks.
- Scanning: Nmap `-Pn` host/port discovery, full TCP (`-p-`) at Intermediate, and UDP coverage at Advanced.
- Enumeration: Service detection (`-sV`), Domain Controller and DHCP discovery, key service/share checks and NSE scripts, plus AD users, groups, shares, password policy, disabled/non-expiring accounts, and Domain Admins when credentials are supplied.
- Assessment/Exploitation: Nmap `vuln` NSE scripts, password spraying, and Kerberos ticket extraction/cracking workflows.
- Compiles a key findings summary and exports run outputs to a PDF report.

## Tools & Stack

- Bash
- Nmap (and NSE scripts)
- NetExec / CrackMapExec
- Impacket
- John the Ripper
- enscript / ps2pdf

## Usage

bash
sudo ./ns.sh

Enter the lab CIDR range, domain name, optional AD credentials, and operation level (1, 2, or 3).

Project Report & Scope
Full write-up and sanitized screenshots: Domain-Mapper.pdf (script access per repo/course rules).

Sanitize all lab IPs, hostnames, usernames, and credentials before publishing; run only on authorized lab networks.
