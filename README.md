### Darryl Briggs · SOC Analyst

I don't trust a quiet SIEM. I check that the telemetry is actually arriving, triage what fires, and write up the verdict so anyone can follow it.

**CompTIA CySA+ · Security+ · Network+ · A+ · PMP · MBA** · M.S. Cybersecurity & Information Assurance (WGU, in progress)

---

#### 🔭 Two labs, one approach: build it, verify it, write it down

| Project | What it is | Highlights |
|---|---|---|
| **[Home SOC Lab](https://github.com/Darryl3390/soc-homelab)** | Virtual detection lab: AD domain, attacker and defender zones | Splunk · Wazuh + Sysmon · Suricata · MITRE ATT&CK triage · Nessus → NIST CSF risk register · 30+ build-log entries |
| **[Physical Home Lab](https://github.com/Darryl3390/home-lab-physical-build)** | Rack-mounted network on used enterprise hardware | OPNsense on Sophos XGS 136 · Aruba 2530 + AP-505 · Proxmox · 5 VLANs, default deny, 8/8 zone tests · incident report · risk register · sanitized config baselines |

#### 📌 Start with these write-ups

- **My IDS was running and detecting nothing.** Only 386 Suricata rules were loaded, and HOME_NET treated the attack segment as internal. *([Build log](https://github.com/Darryl3390/soc-homelab/blob/main/build-log.md), Phase 2 Entry 009)*
- **A config command that reported success and did nothing.** I traced a broken Wazuh → Splunk pipeline hop by hop to a forwarder input that was never written to disk. *([Build log](https://github.com/Darryl3390/soc-homelab/blob/main/build-log.md), Entry 008)*
- **Closing a level-12 alert as a false positive.** Wazuh rule 92058, application shimming (T1546.011): alert → context → evidence → verdict. *([INV-001](https://github.com/Darryl3390/soc-homelab/blob/main/investigations/INV-001-wazuh-92058-appshim.md))*
- **IR-2026-002: an outage traced to one coax cable.** Household speeds collapsed after a MoCA reset. Single-variable isolation found the adapters interfering with the cable modem. Full timeline, root cause and fix. *([Incident report](https://github.com/Darryl3390/home-lab-physical-build/blob/main/docs/incidents/IR-2026-002-moca-modem-interference.md))*
- **A used switch that remembered its last owner.** A factory reset cleared the passwords but not the login history, and the factory-default SNMP community still had read-write access. *([Switch setup](https://github.com/Darryl3390/home-lab-physical-build/blob/main/docs/switch-setup.md))*

#### 🛠️ Currently

- Moving the virtual lab onto the Proxmox host and rebuilding the SOC stack (Splunk, Wazuh, Security Onion on a mirror port)
- Studying for CompTIA PenTest+ so I understand the other side of the alerts

---

[LinkedIn](https://www.linkedin.com/in/darryl-briggs-mba-pmp-5893b5139) · darryl.briggs3390@gmail.com · NY metro · Open to SOC Analyst roles (remote/hybrid)
