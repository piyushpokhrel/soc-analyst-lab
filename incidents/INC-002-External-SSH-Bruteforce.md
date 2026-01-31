# INC-002: External SSH Brute Force

## Summary
Multiple failed SSH authentication attempts detected from external IP 192.168.15.130.

## Timeline
- 14:22 – Initial invalid user attempt detected
- 14:23 – Multiple failed password attempts observed
- 14:24 – Fail2Ban triggered automated ban

## Indicators of Compromise
- Source IP: 192.168.15.130
- Username attempted: fakeuser
- Log entries: "Failed password for invalid user"

## Detection Method
Log monitoring via systemd journal and Fail2Ban sshd jail.

## Response
IP address automatically banned via nftables.

## Verification
Subsequent SSH attempts from attacker resulted in connection timeout.

## Lessons Learned
- nftables backend used instead of legacy iptables
- Rapid detection and containment workflow validated

