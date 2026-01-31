# SOC Analyst Home Lab

## Overview
This project simulates real-world SOC detection and response workflows using:
- Ubuntu (Victim)
- Kali Linux (Attacker)
- SSH brute-force simulation
- Fail2Ban automated response

---

## Lab Architecture

- Ubuntu VM (192.168.15.128) – Monitored host
- Kali VM (192.168.15.130) – Attacker
- Network: VMware NAT

---

## Incident Simulated
External SSH brute-force attack.

---

## Detection
Authentication failures logged in:
`/var/log/auth.log`

Fail2Ban jail: `sshd`

---

## Response
Automated IP ban using nftables.

---

## Verification
- Confirmed banned IP via:
  `sudo fail2ban-client status sshd`
- Confirmed enforcement via:
  `sudo nft list ruleset`
- Verified attacker unable to reconnect.

---

## Skills Demonstrated
- Log analysis
- Attack detection
- Firewall inspection
- Automated containment
- Incident documentation
