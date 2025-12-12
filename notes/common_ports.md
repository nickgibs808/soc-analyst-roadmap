# Common Network Ports (SOC Reference)

| Port | Protocol | Service | Why SOC Cares |
|-----|--------|--------|--------------|
| 22 | TCP | SSH | Brute force attempts, remote access abuse |
| 53 | UDP/TCP | DNS | Data exfiltration, DNS tunneling |
| 80 | TCP | HTTP | Web attacks, malware downloads |
| 443 | TCP | HTTPS | Encrypted C2 traffic |
| 3389 | TCP | RDP | Common target for brute force |
| 445 | TCP | SMB | Lateral movement, ransomware |


