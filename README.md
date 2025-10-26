# Task 4: Setup and Use Firewall

## Objective
Configure and test firewall rules to allow or block network traffic, improving system security.

## Planning
- Block insecure ports (Telnet: 23) 
- Allow required services (SSH: 22, HTTP/HTTPS: 80/443)
- Restrict access to critical services
- Enable logging for auditing

## Firewall Rules Table
| Port | Protocol | Direction | Action | Justification |
|------|---------|-----------|--------|---------------|
| 22   | TCP     | Inbound   | Allow  | SSH for admin access |
| 23   | TCP     | Inbound   | Deny   | Telnet is insecure |
| 80   | TCP     | Inbound   | Allow  | Web server HTTP traffic |
| 443  | TCP     | Inbound   | Allow  | Web server HTTPS traffic |

## Commands / Steps

### Linux (UFW)
```bash
sudo apt install ufw
sudo ufw enable
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw deny 23/tcp
sudo ufw allow from 192.168.1.10 to any port 22
sudo ufw status verbose
sudo ufw logging high
sudo ufw delete deny 23/tcp
```

### Windows Firewall
- Open `Windows Defender Firewall with Advanced Security`
- Inbound Rule → New Rule → Port → TCP → Port 23 → Block
- Allow SSH for admin IP (22)
- Remove test rule after verification
- PowerShell commands (optional):
```powershell
New-NetFirewallRule -DisplayName "Block Telnet" -Direction Inbound -LocalPort 23 -Protocol TCP -Action Block
New-NetFirewallRule -DisplayName "Allow SSH Admin" -Direction Inbound -LocalPort 22 -Protocol TCP -RemoteAddress 192.168.1.10 -Action Allow
```

## Testing
1. Attempt connection to blocked port (23) using `telnet <IP> 23` → Should fail
2. Attempt connection to allowed port (22) using `ssh <IP>` → Should succeed
3. Document screenshots under `/screenshots`

## Outcome
- Firewall rules applied successfully
- Insecure services blocked
- SSH access restricted to admin IP
- Logging enabled for audit purposes
