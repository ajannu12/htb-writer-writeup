# Hack The Box Writeups

Penetration testing writeups from a black-box assessment against three retired Hack The Box machines, completed as the final assessment for a university penetration testing course. Testing followed a standard methodology: reconnaissance → vulnerability identification → exploitation → privilege escalation → evidence collection.

All testing was performed against retired HTB machines from an isolated attack VM connected via HTB VPN. Flags are redacted per HTB's terms of service.

## Machines

| Machine | OS | Difficulty | Key Technique |
|---|---|---|---|
| [Tenet](./tenet) | Linux | Medium | PHP deserialization RCE → SSH race condition for root |
| [Jeeves](./jeeves) | Windows | Medium | Unauthenticated Jenkins RCE → KeePass crack → Pass-the-Hash |
| [Writer](./writer) | Linux | Medium | SQL injection auth bypass → 5-stage privilege escalation chain |

## Skills Demonstrated

- **Web exploitation:** SQL injection (auth bypass, UNION-based file disclosure), PHP object deserialization, filename/command injection
- **Windows exploitation:** Unauthenticated CI/CD (Jenkins) RCE, Pass-the-Hash, credential store attacks (KeePass)
- **Linux privilege escalation:** race conditions, service misconfiguration abuse (Postfix content filters), APT hook abuse, SUID exploitation
- **Credential attacks:** offline hash cracking (John the Ripper, Hashcat), password reuse identification across services
- **Tooling:** Nmap, sqlmap, Metasploit, Impacket suite, Netcat, Gobuster, keepass2john/hashcat

## Notes

Each machine folder contains a full walkthrough with commands, vulnerability analysis, and defensive recommendations. Screenshots are included where they add clarity to the exploit chain.
