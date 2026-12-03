# Web App Pentest Methodology

## Recon

### Nmap
```
# service + default scripts
nmap -sV -sC <target>

# full port scan
nmap -p- -v <target>
```
- After `-p-`, re-run `-sVC` against only the found ports
- Take notes of all open ports. If unusual, research functionality + ways to interact with it

### Tech stack fingerprinting (for dir search)
- `whatweb http://<target>`, Wappalyzer, view-source, response headers (`Server`, `X-Powered-By`)
- `nikto -h http://<target>` for quick server/known-file issues

**Standard stack**
```
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 200 -u target/FUZZ -fs 0
```
**PHP stack**
```
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/raft-large-directories.txt -u http://target/FUZZ -e .php,.php.bak,.html,.txt,.log,.js,.zip -t 100 -fc 404 -mc 200,204,301,302,307,401,403,405 -ic -recursion -recursion-depth 2
```
**VHost**
```
gobuster vhost -u http://<target> -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt --append-domain
```

## Site mapping / enumeration
Manually visit each page and directory, note:
- status codes
- options (GET, POST, HEAD, etc)
- content length
- visit each through browser AND Burp
- analyze source code, hunt for JS files
- crawl website functionality
- any injectable parameters or fields

## Testing application
- Test all website fields and functionality
- Map out all data flows, endpoints, and directories

## Vulnerabilities to test
- **XSS** — any field viewed by 3rd party; check session theft; first test callback to local server
- **SSRF** — localhost manipulation (`127.0.0.1:80`, `file:///etc/passwd`); pull info as the server
- **CSRF** — state-changing requests lacking anti-CSRF token
- **SSTI** — check for templates, test with code execution (`{{7*7}}`, `${7*7}`)
- **SQLi** — if DB-indicative, test for odd server behavior (500 internal)
- **OS command injection** — input into system calls; `;` `|` `` ` `` `$( )`; confirm blind with `;sleep 5`
- **XXE**
- **LFI / path traversal** — `?page=/etc/passwd`, Burp request tampering, PHP wrappers (`php://filter`)
- **IDOR** — check low-entropy parameters
- **Business logic** — think from biz-operation view: staff vs user, what's the objective, how can it be altered
- **Race condition**
- **Info disclosure**
- **Broken access control**

## Getting a shell
- SSH private key (`.id_rsa`) for auth
- FTP file upload → shell
- SSTI → shell
- Code execution → shell
- Ping/other utility command injection
- **File upload bypass** 
- **Reverse shell** — build from revshells.com;
- **Stabilize TTY**: `python3 -c 'import pty;pty.spawn("/bin/bash")'` → `Ctrl+Z` → `stty raw -echo; fg` → `export TERM=xterm`

## Privilege escalation
- `sudo -l` — check first
- `pspy64` to monitor running processes
- check current permissions
- `/etc/passwd`
- auth logs `/var/log`
- SUID: `find / -perm -4000 -type f 2>/dev/null`
- Capabilities: `getcap -r / 2>/dev/null`
- Cron: `/etc/crontab`, `/etc/cron.*` (writable scripts, PATH hijack)
- `linpeas.sh` for a broad sweep
- Run pspy / binary findings through Claude, cross-ref with **GTFOBins**

## Network (pivoting)
- Once access gained, scan internal host for internal ports
- Interact with internal ports for shell pivoting
- Map all subnets your current host can reach
- Tunnel tools: `proxychains` + SOCKS, `chisel`, `ligolo-ng`, `sshuttle` (confirm flags with `-h` — syntax varies by version)

## Active Directory
- Thoroughly interact with ports
- SMB enumeration (`enum4linux-ng`, `smbclient`, `netexec/nxc smb`)
- Find first set of credentials
- User enum: `kerbrute userenum`
- Map attack paths: BloodHound (+ SharpHound collector)
- Credential attacks: Kerberoast / AS-REP roast (`impacket GetUserSPNs`), password spray, pass-the-hash
- DCSync (`impacket-secretsdump`) once privileged
- Get user → repeat until Domain Admin
