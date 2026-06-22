# SOC Detection Lab: Detect Your Own Attacks

This project runs the full offensive-to-defensive loop in one lab. I execute real attacks from a Kali machine, then write the Wazuh detection rules that catch them. Each rule maps to a MITRE ATT&CK technique and fires on telemetry from a live Windows domain.

## Lab architecture

Four VMs sit on an isolated VMware NAT network (192.168.26.0/24):

| Host | Role | OS |
|------|------|-----|
| rosensec | Wazuh 4.14 all-in-one SIEM | Ubuntu 22.04 |
| TZOMET-DC | Domain controller (TZOMET.LOCAL) with Sysmon | Windows Server 2019 |
| Kali | Attacker | Kali Linux |
| suricata-ids | Network IDS sensor | Ubuntu Server |

## Detections

Four rules are confirmed firing against live attack traffic:

| Rule ID | Detection | Tool | MITRE |
|---------|-----------|------|-------|
| 100100 | RDP brute force | Hydra | T1110 |
| SID 1000001 | SYN scan | nmap | T1046 |
| 100200 | Kerberos user enumeration | krb5-enum-users | T1087.002 |
| 100201 | Kerberos password spray | krb5-enum-users | T1110.003 |

## Contents

- [`soc-detection-lab-presentation.pptx`](soc-detection-lab-presentation.pptx) — the full deck
- [`soc-detection-lab-presentation.pdf`](soc-detection-lab-presentation.pdf) — PDF export, renders inline on GitHub
- [`SOC_Lab_Report.md`](SOC_Lab_Report.md) — the lab report
- [`local_rules.xml`](local_rules.xml) — the Wazuh detection rules

## Future work

LSASS credential dump detection (Sysmon Event 10, T1003.001), AD CS certificate infrastructure, custom Sigma rules, and a honeypot deployment.
