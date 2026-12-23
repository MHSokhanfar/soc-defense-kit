# SOC Defense Kit

Sanitized, vendor-neutral defensive engineering starter library maintained by **Mohammad Hossein Sokhanfar** — combining detection rules (`Sigma`, `Splunk SPL`, `Suricata`) with executive SOC/GRC readiness checklists aligned with **NIST CSF 2.0** and **ISO/IEC 27001:2022**.

> **Important:** All rules and queries here are sanitized baseline templates intended for lab validation and tuning. Always backtest against your own telemetry, review exclusions, and validate syntax (`suricata -T -S`, `sigma check`, or SIEM replay) before enabling production alerting.

## Repository Structure

| Path | Content |
| :--- | :--- |
| `sigma/` | Detection rules in Sigma YAML format (Windows process creation, MITRE ATT&CK tags) |
| `splunk/` | Modular Splunk SPL hunting & anomaly queries |
| `suricata/` | Suricata 8 sticky-buffer NSM templates (`tls.sni`, `dns.query`) |
| `grc/` | Executive SOC & ISMS readiness checklists mapped to NIST CSF 2.0 and ISO/IEC 27001:2022 |
| `.github/workflows/` | Automated CI validation for Sigma YAML structure and UUIDv4 integrity |

## Related Projects

- **[SoVaEye](https://github.com/MHSokhanfar/SoVaEye)** — Self-hosted enterprise defensive security assessment & posture governance platform
- **[SoTI](https://github.com/MHSokhanfar/SoTI)** — Full-stack threat intelligence enrichment & IOC triage CLI + SOC web workbench
