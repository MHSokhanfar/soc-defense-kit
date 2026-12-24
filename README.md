<div align="center">

# SOC Defense Kit

Sanitized, vendor-neutral defensive engineering starter library maintained by **Mohammad Hossein Sokhanfar** — combining detection rules (`Sigma`, `Splunk SPL`, `Suricata`) with executive SOC/GRC readiness checklists aligned with **NIST CSF 2.0** and **ISO/IEC 27001:2022**.

<p>
  <a href="https://github.com/MHSokhanfar/soc-defense-kit/actions/workflows/validate.yml">
    <img src="https://github.com/MHSokhanfar/soc-defense-kit/actions/workflows/validate.yml/badge.svg" alt="CI Validation" />
  </a>
  <img src="https://img.shields.io/badge/Detections-Sigma_%7C_SPL_%7C_Suricata-0284C7?style=flat-square" alt="Detections" />
  <img src="https://img.shields.io/badge/GRC-ISO_27001_%7C_NIST_CSF_2.0-1E293B?style=flat-square" alt="GRC Frameworks" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" alt="License" />
</p>

</div>

> **Important:** All rules and queries here are sanitized baseline templates intended for lab validation and tuning. Always backtest against your own telemetry, review exclusions, and validate syntax (`suricata -T -S`, `sigma check`, or SIEM replay) before enabling production alerting.

---

## Repository Structure

| Path | Content |
| :--- | :--- |
| `sigma/` | Detection rules in Sigma YAML format (Windows process creation, MITRE ATT&CK tags) |
| `splunk/` | Modular Splunk SPL hunting & anomaly queries |
| `suricata/` | Suricata 8 sticky-buffer NSM templates (`tls.sni`, `dns.query`) |
| `grc/` | Executive SOC & ISMS readiness checklists mapped to NIST CSF 2.0 and ISO/IEC 27001:2022 |
| `.github/workflows/` | Automated CI validation for Sigma YAML structure and UUIDv4 integrity |

---

## Included Content & MITRE ATT&CK Mapping

| Artifact | Platform / Format | Focus | MITRE ATT&CK |
| :--- | :--- | :--- | :--- |
| `sigma/win_susp_encoded_powershell.yml` | Sigma (YAML) | Suspicious encoded PowerShell execution | `T1059.001` (Execution) |
| `splunk/dns_tunneling_beacon.spl` | Splunk SPL | DNS tunneling & beaconing anomaly hunting | `T1071.004` (C2) |
| `suricata/local_hunting.rules` | Suricata 8 | Sticky-buffer NSM hunting (`tls.sni`, `dns.query`) | Network Telemetry |
| `grc/iso27001_nist_csf2_soc_readiness.md` | Markdown | Executive SOC & ISMS readiness checklist | ISO 27001:2022 / NIST CSF 2.0 |

---

## Quick Start & Validation

```bash
# Validate Suricata rules syntax
suricata -T -S suricata/local_hunting.rules

# Check Sigma rule structure (requires sigma-cli)
sigma check sigma/win_susp_encoded_powershell.yml

# Convert Sigma rule to Splunk SPL (requires pySigma + Splunk backend)
sigma convert -t splunk -p sysmon sigma/win_susp_encoded_powershell.yml
> ```

---

## Related Projects

- **[SoVaEye](https://github.com/MHSokhanfar/SoVaEye)** — Self-hosted enterprise defensive security assessment & posture governance platform
- **[SoTI](https://github.com/MHSokhanfar/SoTI)** — Full-stack threat intelligence enrichment & IOC triage CLI + SOC web workbench
