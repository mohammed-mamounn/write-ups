# write-ups

Write-ups of machines and challenges I solve on security training platforms. Each one follows the same structure (see [TEMPLATE.md](./TEMPLATE.md)): introduction, methodology, privilege escalation where relevant, what I learned, a recap of the full chain, and remediation, so every write-up ends with how the issue would be fixed.

## HackTheBox

### Machines

| Machine | OS | Difficulty | Key technique |
|---|---|---|---|
| [Doubletake](./HackTheBox/Machines/Doubletake) | Linux | Easy | SSH auth bypass on password-disabled accounts (CVE-2026-123158 / SSHole), Firefox `logins.json` credential recovery |
| [Vaccine](./HackTheBox/Machines/Vaccine) | Linux | Very Easy | SQL injection, `sqlmap --os-shell` for RCE, then GTFOBins sudo `vi` privilege escalation |
| [Redeemer](./HackTheBox/Machines/Redeemer) | Linux | Very Easy | Unauthenticated Redis access |
| [Fawn](./HackTheBox/Machines/Fawn) | Linux | Very Easy | Anonymous FTP login |
| [Oopsie](./HackTheBox/Machines/Oopsie) | Linux | Very Easy | Cookie value manipulation (`user_id`), PHP webshell upload, PATH hijack on a SUID binary |

### Challenges

| Challenge | Category | Difficulty | Key technique |
|---|---|---|---|
| [Untrusted Node](./HackTheBox/Challenges/Untrusted_Node) | Quantum | Medium | Photon Number Splitting attack on BB84 QKD, with a custom `pwntools` exploit that recovers the shared key |

## Ground rules

- Only retired machines and challenges are published, in line with HackTheBox's rules.
- Flags and credentials are never included.
- Everything here was done in my own Linux virtual machine.

## About me

Cybersecurity Engineering student at Abu Dhabi University, graduating February 2027. See my [profile](https://github.com/mohammed-mamounn) or [LinkedIn](https://www.linkedin.com/in/mohammed-mamoun-91422a37b).
