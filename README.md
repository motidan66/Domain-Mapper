### 2. `Domain-Mapper` — Active Directory & Network Mapping
```markdown
# Domain-Mapper — Tiered Active Directory & Network Audit Tool

A modular Bash automation script that scans a domain network, enumerates Active Directory infrastructure and accounts, tests for weak credentials, and compiles a unified PDF report across three progressive operation levels.

## Operation Levels
Each level automatically includes everything from the levels below it:

| Level | Scanning | Enumeration | Exploitation |
| :--- | :--- | :--- | :--- |
| **[1] Basic** | Basic Nmap scan | Identify services, locate the Domain Controller (Kerberos/LDAP) & DHCP server (`dhcp-discover`) | Run Nmap NSE `--script vuln` checks (e.g., MS17-010 / CVE-2017-0143) |
| **[2] Intermediate** | Full TCP port scan (`-p-`) | List hosts running FTP, SSH, SMB, WinRM, LDAP, and RDP; enumerate SMB shares (`smb-enum-shares`) + 3 domain NSE scripts | Password spraying against domain users via CrackMapExec/NetExec (built-in or custom user/password lists) |
| **[3] Advanced** | Full TCP + UDP port scan | Enumerate Domain Users, Groups, Shares, Password Policy, Disabled accounts, `PasswordNeverExpires` accounts, and Domain Admins | AS-REP roasting to extract Kerberos hashes and crack them with John the Ripper (built-in list or `rockyou.txt`) |

## Tools & Technologies
* **Core:** Bash, PowerShell (via CrackMapExec `-X`)
* **Scanning & Enumeration:** `nmap` (NSE scripts), `crackmapexec` / `netexec`
* **Credential Auditing:** `john` (John the Ripper), Kerberos AS-REP roasting
* **Reporting:** Text-to-PDF export (`enscript`, `ps2pdf`)

## Usage
```bash
sudo ./ns.sh
Enter the target CIDR range (e.g., 192.168.202.0/24), domain name (e.g., netsec.local), and optional AD credentials.

Select an operation level: 1 (Basic), 2 (Intermediate), or 3 (Advanced).

Select the target host from the discovered list.

Review the terminal KEY FINDINGS summary and the generated PDF report inside reports_<HH:MM>/.

Sample Output Highlights
Automatic Key Findings executive summary at the end of every run

Full PDF report combining scan logs, enumerated AD tables, password policy, and credential audit findings

Project Report
See Domain-Mapper.pdf for full demonstrations of Basic, Intermediate, and Advanced runs.

Disclaimer & Scope
Created strictly for authorized, isolated lab networks. Never run against networks or domains without explicit written permission.
