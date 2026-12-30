
### 2. Domain-Mapper — Active Directory & Network Audit
```markdown
# Domain-Mapper — Tiered Active Directory & Network Audit

An interactive Bash automation tool for mapping Active Directory networks, enumerating domain services and accounts, testing weak credentials, and compiling run results into a PDF report across three progressive operation levels.

## What It Does
1. **Scope & Credential Input:** Validates the target CIDR range, records the domain name and optional AD credentials, and selects a password list (falling back to `rockyou.txt`).
2. **Tiered Network Scanning (`nmap`):** Progresses from a baseline scan to full TCP (`-p-`) and UDP port discovery, with each level executing all lower tiers automatically.
3. **Service & AD Enumeration:** Identifies key services, locates the Domain Controller and DHCP server (`dhcp-discover`), lists SMB shares and NSE findings, and—when AD credentials are provided—enumerates users, groups, password policy, disabled/`PasswordNeverExpires` accounts, and Domain Admins.
4. **Credential & Vulnerability Checks:** Runs Nmap NSE vulnerability scripts, password spraying (built-in or custom lists), and Kerberos AS-REP roasting with cracking via John the Ripper.
5. **Summary & PDF Reporting:** Prints a **KEY FINDINGS** summary at the end of each run and exports the collected output into a PDF report (`enscript`, `ps2pdf`).

## Tools & Technologies
* **Core:** Bash, PowerShell (via CrackMapExec `-X`)
* **Scanning & Enumeration:** `nmap` (NSE scripts), `crackmapexec` / `netexec`
* **Credential Auditing:** `john` (John the Ripper), Kerberos AS-REP roasting
* **Reporting & Utilities:** `enscript`, `ps2pdf`, `figlet`

## Usage
```bash
sudo ./ns.sh
